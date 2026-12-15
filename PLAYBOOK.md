# VPS 自建代理 · 部署 Playbook

> **给 AI 读的文档**，不是给小白看的教程。
> 目标：拿到一台新 VPS + 一个新网络环境，能在 30 分钟内判断出「该走哪条路」，并避开已知的 8 个坑。
>
> 本文档基于 2026-11-20 的一次真实部署（CloudCone 洛杉矶 / Ubuntu 24.04 / 中国移动家宽）总结。
> 配套脚本：`vps-probe.sh`（只读状态探针）。

---

## 0. 第一步永远是「判断环境」，不是「装软件」

**90% 的失败源于选错路线，而不是命令敲错。**

装 sing-box 之前，必须先回答三个问题：

| 问题 | 怎么测 | 意义 |
|---|---|---|
| 1. 主机活着吗 | `ping <IP>` | ICMP 都不通 = 主机没起来 / IP 错了，别往下走 |
| 2. TCP 通吗 | 境外节点测 `IP:22`（check-host）；本地测 `IP:22` | 本地不通 + 境外通 = **你这条线路封了** |
| 3. UDP 通吗 | 装 Tailscale 看能否 `direct` 直连；或用 UDP 探针 | **决定你能不能自救** |

用 `check-host.net` 从境外测端口：

```
https://check-host.net/check-tcp?host=<IP>:<PORT>&max_nodes=5
```

如果境外全 OPEN、本地全 TIMEOUT —— **封锁在你这一侧，服务器无辜，别浪费时间查服务器。**

---

## 1. 决策树

```
买完 VPS，拿到 IP / root 密码
│
├─ A. ping 不通？
│   └─ 等 3-5 分钟（cloud-init 还在跑）→ 仍不通看面板状态
│
├─ B. ping 通，SSH 连不上
│   │
│   ├─ B1. 境外节点测 <IP>:22
│   │   ├─ 境外也不通 → sshd 没起 / 云防火墙 → 用面板 VNC 进去
│   │   └─ 境外通     → 你这条线路封了 → 继续 B2
│   │
│   └─ B2. 测 UDP 是否存活
│       ├─ UDP 通 → 【路线 ②】IP 级 TCP 封锁（本次情况）
│       └─ UDP 也不通 → 【路线 ③】全阻断，必须中继
│
└─ C. 能 SSH → 【路线 ①】直接按标准流程装
```

---

## 2. 三条路线

### ① IP 干净，直连可用
- 直接 `ssh root@IP`，端口 22
- 协议随便选（vless-reality 最快最稳）
- 不需要 Tailscale

### ② IP 级 TCP 全封，UDP 放行（**本次情况**）
**症状**：ICMP 通（延迟偏高 400ms+）；该 IP 的**所有 TCP 端口** SYN 无响应（22/443/8443/8080 全 TIMEOUT）；UDP 正常。

**判断依据**：TCP 换端口无效 → 不是端口封锁，是 IP 级丢弃。

**对策**：
1. **保命通道**：装 Tailscale（走 UDP 41641 打洞，能穿透）
2. **协议选型**：只选 **UDP 协议** —— hysteria2、TUIC
3. **端口跳跃**：给 hysteria2 加 UDP 端口范围 DNAT（对抗 UDP QoS）
4. **补一条 TCP 出路**：Cloudflare Tunnel（走 443 到 CF，CF 的 IP 国内可达）
5. **放弃**：vless-reality、vmess-ws 直连、anytls —— 全是 TCP，无解

### ③ 全阻断（TCP + UDP 都不通）
- 只能走中继：Cloudflare Tunnel、或一台没被封的中转机
- 或换机房 / 换 IP

---

## 3. 标准流程（按顺序，每步验证）

### 3.1 首次登录
```bash
# 面板 VNC 或直接 ssh
cat /etc/os-release          # 确认发行版，决定后续服务名（ssh vs sshd）
ip -br addr                  # 确认网卡和 IP
```

### 3.2 保命通道（**优先于一切**）
路线 ② 的情况下，这一步决定你后面会不会锁死自己。

```bash
curl -fsSL https://tailscale.com/install.sh | sh
tailscale up --authkey=tskey-auth-xxxxx --hostname=<name> --accept-dns=false
tailscale set --ssh=false          # 关掉 Tailscale SSH，用标准 sshd + 密钥
```

**然后立刻验证**：从客户端 `ssh root@100.x.y.z` 能进，再继续下一步。

### 3.3 装 sing-box
```bash
bash <(wget -qO- https://raw.githubusercontent.com/yonggekkk/sing-box-yg/main/sb.sh)
```
装完后**立刻做 3.2 的密钥登录验证**，别急着改配置。

### 3.4 证书（acme.sh）
```bash
/root/.acme.sh/acme.sh --issue -d <域名> --standalone --keylength ec-256 --server letsencrypt
```

**关键判断**：`--standalone`（HTTP-01）**不需要 80 端口能从中国访问**，只需要能从 **Let's Encrypt 的验证节点（美国/欧洲）** 访问。中国线路封锁是出站方向，不影响 LE 入站验证。

### 3.5 端口跳跃（对抗 UDP QoS）
```bash
# 选一个不含已占用端口的 UDP 段，先查冲突
ss -lntup | awk '{print $5}' | grep -oE ':[0-9]+$' | tr -d ':' | sort -n | uniq

iptables  -t nat -A PREROUTING -i eth0 -p udp --dport 30000:35000 -j DNAT --to-destination :22047
ip6tables -t nat -A PREROUTING -i eth0 -p udp --dport 30000:35000 -j DNAT --to-destination :22047
```
节点链接加 `mport=30000-35000`，Clash 配置加 `ports: "30000-35000"`。

### 3.6 安全加固（顺序不能错）
```
密钥登录验证成功 → 才禁用密码
```

```bash
# Ubuntu 24.04 专属：改 sshd_config.d，不是 sshd_config
ls /etc/ssh/sshd_config.d/          # 先看有没有覆盖文件
cat > /etc/ssh/sshd_config.d/50-cloud-init.conf <<'EOF'
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin prohibit-password
MaxAuthTries 3
LoginGraceTime 30
X11Forwarding no
EOF
sshd -t && systemctl restart ssh
sshd -T | grep -iE 'passwordauthentication|permitrootlogin'   # 看最终生效值，不看文件
```

**iptables 三条铁律**：
1. **必须放行 `-i tailscale0`**，否则 Tailscale 被自己的防火墙切断
2. **放行全部业务端口**（TCP 和 UDP 分别列）
3. **不要 `iptables -t nat -F`**，会毁掉端口跳跃 DNAT

```bash
iptables -A INPUT -i tailscale0 -j ACCEPT
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
# ... 业务端口 ...
iptables -A INPUT -j DROP
netfilter-persistent save
```

### 3.7 订阅服务（不要用 busybox httpd）
默认的 busybox httpd 是明文 HTTP、无密码、随机端口，扫到就能拿全部节点。

```bash
apt install -y nginx apache2-utils
htpasswd -cb /etc/nginx/auth/.htpasswd <user> <pass>
chmod 711 /root && chmod -R 755 /root/websbox     # nginx worker 要能遍历
# nginx: 80→301 → 443 SSL + auth_basic → root /root/websbox
```

**路线 ② 的关键补充**：公网 443 也被封，所以额外加一个**只绑 Tailscale IP** 的入口：

```nginx
server {
    listen 100.x.y.z:8080;      # 只监听 Tailscale 网段
    auth_basic "Subscription";
    auth_basic_user_file /etc/nginx/auth/.htpasswd;
    root /root/websbox;
}
```

这样国内客户端在**还没连上代理时**也能拉到订阅（前提：Tailscale 已连通）。

⚠️ **开机竞态（2026-12-15 实际踩到，必须同时装 drop-in）**：`listen <TailscaleIP>:8080` 在开机时可能早于 tailscaled 就绪 → `nginx: [emerg] bind() to 100.x.y.z:8080 failed (99: Cannot assign requested address)` → nginx 整个进程 failed，**公网 443 和 8080 两个订阅入口一起挂**（不是被封、不是密码错、不是证书过期）。用 systemd drop-in 等 `tailscale0` 拿到 IPv4 地址后再启动：见 §10.1；`vps-bootstrap.sh subscription` 已内置。

### 3.8 Cloudflare Tunnel（路线 ② 的 TCP 出路）
```bash
cloudflared service install <TOKEN>
```

**隧道本身健康 ≠ 能用**，必须核对三件事：

| 检查项 | 正确值 | 错误症状 |
|---|---|---|
| ingress 的 origin 协议 | `http://localhost:2082` | 写成 `https://` → 日志报 `tls: first record does not look like a TLS handshake` |
| 节点 SNI | 真实域名（如 `argo.example.com`） | 用 server 域名当 SNI → 403 |
| 节点 server | `cloudflare-ech.com`（或 CF 优选 IP） | 用真实域名 → 解析到的 IP 可能不通 |

**验证方法**（必须用完整 WS 头 + `--http1.1`）：
```bash
curl -s -o /dev/null -w "%{http_code}\n" --http1.1 \
  --resolve <域名>:443:<CF_IP> -H "Host: <域名>" \
  -H "Connection: Upgrade" -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Version: 13" -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  "https://<域名>/<ws-path>"
# 期望 HTTP 101
```

---

## 4. 踩坑清单（本次真实踩到的）

| # | 坑 | 症状 | 判据 / 解法 |
|---|---|---|---|
| 1 | **误判为端口封锁** | 换 443/8443/2222 都不通 | 一次测 5 个端口全 TIMEOUT → 是 IP 级封锁，不是端口 |
| 2 | **Ubuntu 24.04 的 `sshd_config.d` 覆盖** | 改 `sshd_config` 里的 PasswordAuthentication 无效 | 必须改 `sshd_config.d/*.conf`，用 `sshd -T` 看最终值 |
| 3 | **`ssh.socket` 激活让 Port 失效** | 改了 sshd_config 的 Port，新端口不监听 | `systemctl is-active ssh.socket`；改 `/etc/systemd/system/ssh.socket.d/*.conf` 的 `ListenStream` |
| 4 | **改完 iptables 把自己锁死** | SSH 断开且无法重连 | 必须 `-i tailscale0 -j ACCEPT`；`-m conntrack ESTABLISHED` 保留当前连接 |
| 5 | **warp-go 接管出站导致全断** | 装完 warp 后 SSH 断、出站全废、能 ping 不能 SSH | `ip rule` 里 WARP 的规则优先级高于 Tailscale 的表 52；`WARP` 接口 RX=0 TX 持续增长 = 隧道单向死 |
| 6 | **acme-yg 的 `ca.log` 与 sb 脚本不同步** | acme-yg 说有证书，sb 说没有 | sb 只认 `/root/ygkkkca/ca.log` 是否存在；补上这个文件即可 |
| 7 | **sed 替换含 `&` 的字符串** | 行被写成一坨乱码 | `&` 在 sed 替换串里代表整个匹配；改用 Python 按行重写 |
| 8 | **Cloudflare Tunnel ingress 协议错** | 隧道 HEALTHY，但访问 502/403 | origin 写成 `https://localhost:2082`，而 2082 是明文；改成 `http://` |
| 9 | **境外 DoH 的 443 被阻断** | 国内网站加载卡几十秒；`nameserver` 写了 `https://1.1.1.1/dns-query` | UDP 53 通（65–221ms），但 DoH over 443 超时。DNS 一律改国内：`223.5.5.5` / `doh.pub` / `114.114.114.114` |
| 10 | **「ping 通节点 ≠ 能用」** | 节点延迟正常，客户端却打不开境外网站 | ping 只证明能到达服务器。DNS 解析失败的表现与「节点不通」完全一样，但排查方向相反。先查客户端 DNS，再怀疑节点 |

### 附加：协议可用性速查（路线 ②）

| 协议 | 传输层 | 国内可用 | 备注 |
|---|---|---|---|
| hysteria2 | UDP/QUIC | ✅ | 最快，配合端口跳跃 |
| TUIC v5 | UDP/QUIC | ✅ | 同 hysteria2 |
| vless-reality | TCP | ❌ | 不能套 CDN |
| vmess-ws（直连） | TCP | ❌ | 但可套 CDN |
| vmess-ws（Cloudflare） | TCP 443→CF | ⚠️ 需 ingress 配对 | 最稳的 TCP 出路 |
| anytls | TCP | ❌ | 无 UDP 变体，不能套 CDN，**无解** |

---

## 5. 状态探针

任何时候怀疑配置有问题，先在服务器跑：

```bash
bash vps-probe.sh              # 人类可读，带 ✓/✗ 标记和异常汇总
bash vps-probe.sh --json       # 机器可读，直接贴给 AI
```

输出覆盖：服务状态 / 端口监听 / 防火墙规则 / 证书有效期 / 隧道回源配置 / 订阅完整性 / **异常汇总**。

**给 AI 的用法**：把 `--json` 的输出原样贴过来，AI 不需要再问一轮"你装了什么、端口多少、防火墙怎么配的"。

---

## 6. 回滚

每次改动前都留备份，命名 `<file>.bak-<YYYYmmdd-HHMMSS>`：

| 改动 | 备份位置 | 回滚 |
|---|---|---|
| sshd 配置 | `/root/backup-*/50-cloud-init.conf` | `cp` 回去 + `systemctl restart ssh` |
| iptables | `/root/backup-*/iptables.v4.before` | `iptables-restore < ...` |
| Clash 订阅 | `/root/clmi.yaml.bak-*` | `cp` 回去 |
| nginx 站点 | `/etc/nginx/sites-available/sub.bak-*` | `cp` 回去 + `nginx -t && systemctl reload nginx` |

**保命原则**：动网络配置前，先确认至少两条通道可用（如 Tailscale IP + 公网 22 经代理）。

---

## 7. 环境清单模板（部署完成后应达到的状态）

对照自己的机器填写，用来判断「是不是少了一步」：

```
机房/系统     : <机房> / Ubuntu 24.04 / 1C1G / 55G
IPv4          : <公网 IP>            ← 若 TCP 全封，标记「仅 UDP 可用」
IPv6          : <公网 IPv6>          ← 可选，有则优先用于 SSR / 直连测试

服务          : sing-box / nginx / cloudflared / tailscaled / fail2ban
协议端口      : vless:30424  vmess-ws:2082  hysteria2:22047(跳跃 30000-35000)
                tuic:27567   anytls:51548
隧道          : cloudflared token 模式，ingress <argo.example.com> → http://localhost:2082
订阅          : nginx 443(Basic Auth) + <tailscale-ip>:8080(内网) + acme.sh 自动续期
加固          : 密码登录禁用 / fail2ban(sshd) / iptables INPUT DROP + tailscale0 放行
```

**自查要点**：
- [ ] 5 个协议端口全部在 LISTEN
- [ ] `iptables -S INPUT` 里能看到 `-i tailscale0 -j ACCEPT`
- [ ] `iptables -t nat -S PREROUTING` 里能看到端口跳跃 DNAT
- [ ] `sshd -T | grep passwordauthentication` 为 `no`
- [ ] 证书 `openssl x509 -enddate` 剩余 > 30 天，且续期 cron 存在
- [ ] 订阅三种格式都能返回 200

---

## 8. 环境漂移：网络条件会变，上次的结论不能沿用

**最容易犯的错**：把上一次会话的封锁结论当事实。运营商换一个 CGNAT 出口，整套策略就反转。

### 8.1 每次复诊的第一条命令：确认「现在的」出口 IP

```powershell
# 必须不走代理，否则查到的是代理 IP，会误判
(Invoke-RestMethod 'https://api.ipify.org?format=json').ip
```

记进环境清单。**IP 段变了 → 上一轮所有「什么被封 / 什么能通」的结论全部作废，重测。**

### 8.2 三段探测：分清「IP 被封 / 端口被封 / 域名被封」

| 层 | 命令 | 判读 |
|---|---|---|
| L3 ICMP | `ping -n 4 <IP>` | 通 ≠ 业务通，只说明路由可达 |
| L4 TCP | `Test-NetConnection <IP> -Port 443` | OPEN = 没被丢；TIMEOUT = 端口级或整 IP 丢弃 |
| L7 TLS | `curl -sv https://<域名>/` | **TCP 通但 `Recv failure: Connection was reset` = SNI 域名词黑名单** |

**SNI 对照法**（定位「域名被墙」唯一可靠的办法）：同一个 CF IP，只换 SNI 看 TLS 是否成功。

```powershell
foreach ($sni in 'cloudflare-ech.com','www.baidu.com','<你的argo域名>') {
  & curl.exe -s -o NUL -w "code=%{http_code} tls=%{time_appconnect}s" --max-time 10 --http1.1 `
    --resolve "$sni:443:104.18.10.118" "https://$sni/"
}
```

| 结果组合 | 结论 |
|---|---|
| 正常域名成功、你的域名 RST | **域名进了 SNI 黑名单** → 换域名，不是换 IP |
| 所有 SNI 都 RST | IP 被干扰 → 换 IP / 换 CDN 出口 |
| 所有 SNI 都超时 | TCP 被封 → 走 CDN 或 UDP |

### 8.3 Argo 域名被 SNI 阻断的完整修复（实测约 12 分钟）

1. Cloudflare 后台 → **Zero Trust → Networks → Tunnels** → 该隧道 → **Public Hostname** → Add a public hostname
2. 新子域填 `www.<你的域>`（或任意没用过的名字），Service 保持 `HTTP` → `localhost:2082`
3. 旧 hostname 留着无害，但订阅**必须全部改指向新域名**
4. 服务器上替换（**四处都要改，漏一个就是半失效**）：

```bash
cd /etc/s-box && TS=$(date +%Y%m%d-%H%M%S)
for f in sbox.json clmi.yaml sbargoym.log; do
  cp "$f" "$f.bak-$TS"
  python3 - "$f" '<旧域名>' '<新域名>' <<'PY'
import sys
p, old, new = sys.argv[1], sys.argv[2], sys.argv[3]
s = open(p, encoding='utf-8', errors='surrogateescape').read()
print(f"  {p}: {s.count(old)} 处")
open(p, 'w', encoding='utf-8', errors='surrogateescape').write(s.replace(old, new))
PY
done
grep -c '<旧域名>' sbox.json clmi.yaml    # 应为 0
```

5. 验证（**必须是 101，不是 200**）：

```bash
curl -s -o /dev/null -w "%{http_code}\n" --http1.1 \
  -H "Host: <新域名>" -H "Upgrade: websocket" -H "Connection: Upgrade" \
  -H "Sec-WebSocket-Version: 13" -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  "https://<新域名>/<ws-path>"
```

6. 客户端拉一次订阅，用**内核实测**延迟，不要只看客户端 UI 的红绿

**别试 domain fronting**：SNI 填 `cloudflare-ech.com` + `Host: <argo域名>` → Cloudflare 直接 **403**（实测），这条路在 CF 上封死。

### 8.4 UDP 到底有没有到达服务器（tcpdump 判据）

```bash
# 服务器端先起，窗口 10 秒
timeout 10 tcpdump -i eth0 -n "udp and (port 22047 or port 27567 or port 41641)" | head -40
```

```powershell
# 本机另开窗口同时发包
$u = New-Object System.Net.Sockets.UdpClient
$ep = New-Object System.Net.IPEndPoint([System.Net.IPAddress]::Parse('<IP>'), 22047)
$b = [Text.Encoding]::ASCII.GetBytes('probe-' + ('x' * 40)); $u.Send($b, $b.Length, $ep)
```

判读要点：

- **tcpdump 在 AF_PACKET 层，早于 iptables**：看到入站包 = 网络真的送到了；看不到 = 中间被丢
- QUIC 服务端对乱码包**不一定回包**（hy2 不回、tuic 会回 Version Negotiation）→ 别用「没回包」判定不通
- 实测同一出口可以一个端口通、一个端口丢（27567 通，22047 与 41641 丢）→ UDP 策略按端口/五元组做，不是全封

### 8.5 Tailscale 的坏状态

| 症状 | 原因 | 处理 |
|---|---|---|
| `unexpected state: NoState` / "Tailscale is starting" | 客户端状态机没起来（服务在跑但没登录态） | 重启客户端 GUI / 服务；仍不行 `tailscale up --accept-dns=false` 重走一次 |
| `Relay=hkg` ↔ `Relay=lax`，`CurAddr` 空 | **打洞失败，走 DERP 中继** | UDP 41641 被丢必然如此；能连但慢，只当管理通道 |
| 完全连不上 | 出口 UDP 全封 | 放弃 Tailscale，用公网 SSH（22 若通） |

### 8.6 2026-11-24 复盘：封锁整体反转

| 项 | 11-20 | 11-24 |
|---|---|---|
| 本机出口 IP | `<old-egress-IP>` | `<new-egress-IP>`（移动重新分配 CGNAT） |
| VPS TCP 22/443/2082/30424/51548 | 全部 TIMEOUT | **全部 OPEN** |
| UDP 22047 / 41641 | 通 | 丢包（探测包 0 到达） |
| UDP 27567 | 通 | 仍通 |
| 实测延迟 | hy2/tuic 快 | hy2 2.1s / tuic 1.3s / vless 1.8s（都在 1–3 秒） |
| 唯一坏的 | — | **Argo 域名 `aaa.aptic.cc.cd` 被 SNI 阻断** |

教训：

1. **「封 TCP」和「封 UDP」都可能，取决于当前出口 IP**，不是 VPS 的属性
2. 上次标「❌ 不可用」的协议，下次可能全绿；反之亦然。**协议可用性表必须带日期 + 出口 IP**
3. 用户说「某些节点报错」时，先用**内核实测**（Clash API `/proxies/<name>/delay`）复现，别凭客户端 UI 的红字下结论
4. 修完把新域名写回 `/root/.vps-bootstrap/state.env` 的 `R_ARGO_DOMAIN`，否则下一个接手的 AI 会按旧域名排查

---

## 9. 订阅入口：为什么留两条、怎么查、怎么用

这是整套部署**最后交付给用户的那个东西**。前面所有工作做对了，如果这里给错了链接，用户看到的仍然是「用不了」。

### 9.1 两条入口，互补，不是冗余

同一份订阅内容，挂两个 listener：

| 入口 | 监听 | 走什么 | 什么时候能用 |
|---|---|---|---|
| **公网 443** | nginx `0.0.0.0:443`，LE 证书 | 公网 TCP + TLS | 运营商没封这个 IP 的 443 |
| **Tailscale 8080** | nginx `100.x.x.x:8080` | Tailscale 中继（DERP） | 本机装了 Tailscale 且在线 |

**为什么两个都要留**：

- 2026-11-20 那次，中国移动对该 IP 做了**整 IP 的 TCP 丢弃**（22/80/443 全超时），但 Tailscale 走 UDP 打洞/中继，照样能拉订阅 → 8080 是那条命
- 反过来 2026-11-24 那次，UDP 按端口被丢（22047/41641 探测包一个都没到），Tailscale 掉到 DERP 中继（能用但慢），而公网 443 完全通畅 → 443 是那条命
- **两者依赖不同的网络层，一起被封的概率远低于单独一个**

实测（2026-11-24，同一台机器、同一份 clmi.yaml）：

| 入口 | 3 次平均 | 说明 |
|---|---|---|
| `http://100.x.y.z:8080` | **0.84s** | 省掉 TLS 握手，反而更快 |
| `https://sub.example.com` | 1.30s | 慢的 0.46s 全在 TLS |

结论：**「公网一定更快」是错的**。别为了速度去做偏好设置，两个都留着、谁通谁的用。

### 9.2 一条命令交出全部链接

```bash
bash /root/show-links.sh            # 人读：分组 + 可用性徽标 + 怎么选
bash /root/show-links.sh --bare     # 只吐 URL，一行一条，方便复制
bash /root/show-links.sh --json     # 机器可读
bash /root/show-links.sh --no-check # 跳过探测，快 1~2 秒
```

也可以走编排器转发（效果相同）：

```bash
bash /root/vps-bootstrap.sh links [--bare|--json|--no-check]
```

输出长这样（真实回显，只把密码和 UUID 打了星；你自己跑会看到真值）：

```
==============================================================================
 CloudCone VPS  订阅链接一览
 2026-11-24 11:45   UUID <uuid-前8位>-****-****-****-************
==============================================================================

 [OK] 入口 A · 公网 443
------------------------------------------------------------------------------
  [1] clmi.yaml        Clash Verge / ClashX / FlClash / mihomo
  https://sub:****@sub.example.com/<UUID>/clmi.yaml

  [2] jhsub.txt        v2rayN / Karing / Shadowrocket / NekoBox
  https://sub:****@sub.example.com/<UUID>/jhsub.txt

  [3] jhsub-lite.txt   同上，但去掉了端口跳跃（老版本客户端）
  https://sub:****@sub.example.com/<UUID>/jhsub-lite.txt

  [4] sbox.json        sing-box 原生（SFA / SFI / Karing 内核）
  https://sub:****@sub.example.com/<UUID>/sbox.json

 [OK] 入口 B · Tailscale 内网 8080
------------------------------------------------------------------------------
  （同样 4 条，域名段换成 http://sub:****@100.x.y.z:8080/<UUID>/...）
```

排版上有三条硬规矩，改脚本时别破坏：

| 规矩 | 为什么 |
|---|---|
| **徽标放行首**（`[OK] 入口 A · 公网 443`） | 放行尾时，中文标题一长，状态就往右飘，多行参差不齐 |
| **表头用英文/文件名，不用中文字段名** | 中文占 2 列宽，`printf %-16s` 按字节补齐必然错位；只让中文出现在**行尾说明**位置 |
| **宽度跟随窗口**（`tput cols`，夹在 46–78） | 固定 84 列在 MobaXterm 默认窗口会折行；窄窗口自动换短标签（`Clash 系` / `老客户端`） |

`--save` 会写一份纯 URL 清单，方便整份拖选或 SFTP 下载：

```bash
bash /root/show-links.sh --save
# → /root/subscription-links.txt（权限 600，8 条，一行一条，无任何装饰字符）
```

从服务器拿回本机：Tabby / MobaXterm 的 SFTP 面板，路径填 `/root/subscription-links.txt` 直接下载。

脚本干的事，全部从 `state.env` 取，**零硬编码**：

1. 读 `R_CERT` / `R_TAILSCALE` / `R_SUB_UUID` / `R_SUBSCRIPTION`（缺失时回落到 `/root/sub-auth.txt`、`/etc/s-box/subtoken.log`、`websbox/*/` 目录名）
2. 找到 UUID 后**自动回填** `R_SUB_UUID` 到 `state.env`（下次不必再猜）
3. 扫 `websbox/<UUID>/` 下**实际存在且未断链**的文件，只列真的能拉的那些
4. 本机自测每个入口的 `clmi.yaml` 是否 200（`curl --resolve ... 127.0.0.1`），给 `● 本机可用 / ● 连不上 / ● 401 账号密码不对`
5. 认证已**内嵌进 URL**（`sub:密码@域名`），复制粘贴即用，不用另填账号

### 9.3 客户端该粘哪一条

| 客户端 | 粘这个文件 |
|---|---|
| Clash Verge / ClashX / FlClash / mihomo 系 | `clmi.yaml` |
| v2rayN / Karing / Shadowrocket / NekoBox | `jhsub.txt` |
| 上面但**不支持 port-hopping 语法**（老版本） | `jhsub-lite.txt`（已去掉 `mport`） |
| sing-box 原生（SFA / SFI） | `sbox.json` |

规则：**同一时间只填一条入口**。拉不动时换另一条，不要指望客户端自动切换（见 9.4）。

### 9.4 为什么不做「自动择优」

用户会问「能不能两个都填、自动挑快的」。做不到，且不该做：

- **协议层不支持**：Clash / mihomo / Verge 的订阅 URL 是单一字段，没有多 URL 竞速。Cloudflare Worker 之类的中转也救不了——它访问不到 `100.x` 的 Tailscale 网段
- **代价与收益不成比例**：能硬做的只有双 `proxy-providers`（两个 URL 各拉一份），代价是节点重复、要加前缀区分、Verge 每次更新订阅会覆盖（得养 `Merge.yaml`），换来的是「省一次手点重试」
- **真正该自动的层已经自动了**：节点选择（订阅里的 `♻️ 自动选择` = url-test，每 5 分钟测延迟选最快）。**订阅拉取一天几次，节点选择每分钟都在生效**

所以正确做法就是：两个入口都留着，用户手动选，文档写清「哪条挂了换哪条」。

### 9.5 重新搭建时怎么保证这一步不丢

`show-links.sh` 是**独立自包含脚本**，不在 `vps-bootstrap.sh` 里内联——因为它要在「订阅已经配好、但编排器可能没装」的情况下也能用。

部署时要放到**两个**位置（`vps-bootstrap.sh links` 会按顺序找）：

```bash
/root/show-links.sh                 # 主位置，用户直接跑这个
/root/.vps-bootstrap/show-links.sh  # 备份位置，跟着状态目录走
```

`state.env` 里为此需要的字段（`subscription` 步骤会自动写入，手工搭建时别忘）：

```bash
R_CERT=cloudcone.example.com        # 公网入口域名
R_TAILSCALE=100.x.x.x               # Tailscale 入口 IP
R_SUB_UUID=<uuid>                   # 订阅路径里的 UUID（缺了脚本会自己找并回填）
R_SUBSCRIPTION="user:pass"          # Basic Auth
```

---

## 10. 2026-12-15 复盘：订阅双入口全挂（nginx 开机竞态）+ hy2 速率波浪

### 10.1 订阅两个入口一起挂：nginx 开机竞态

**症状**：公网 443 与 Tailscale 8080 两个订阅入口同时拉不动；`systemctl status nginx` 显示**自开机起 failed**（不是我们重启后才坏的）。

```bash
journalctl -u nginx -b --no-pager | grep -Ei 'bind|emerg'
# nginx: [emerg] bind() to 100.x.y.z:8080 failed (99: Cannot assign requested address)
```

**根因**：nginx 站点里有 `listen <TailscaleIP>:8080`。开机时 nginx 先启动，tailscaled 几秒后才把 IP 配到 `tailscale0` 上 → bind 失败 → nginx 进程退出（**443 也一起哑**）。本机实测：2026-12-10 00:37:16 UTC nginx 启动，00:37:32 UTC tailscaled 才起。

**修复**（要开机生效，不能只手动 `start` 一次）：

```bash
mkdir -p /etc/systemd/system/nginx.service.d
cat > /etc/systemd/system/nginx.service.d/10-tailscale-wait.conf <<'EOF'
[Unit]
After=tailscaled.service network-online.target
Wants=network-online.target tailscaled.service

[Service]
Restart=on-failure
RestartSec=3
ExecStartPre=/bin/sh -c 'for i in $(seq 1 90); do ip -4 addr show dev tailscale0 2>/dev/null | grep -q "inet " && exit 0; sleep 1; done; echo "tailscale0 address not ready" >&2; exit 1'
EOF
systemctl daemon-reload
systemctl reset-failed nginx
systemctl restart nginx
systemctl is-active nginx
ss -lntp | grep -E ':(443|8080)\b'
```

**验证两个入口**（带 Basic Auth 拉 `clmi.yaml` 应 200；无密码应 401）：

```bash
curl -sk -o /dev/null -w 'https443=%{http_code}\n' -u "$R_SUBSCRIPTION" \
  --resolve <域名>:443:127.0.0.1 "https://<域名>/<UUID>/clmi.yaml"
curl -s -o /dev/null -w 'tailscale8080=%{http_code}\n' -u "$R_SUBSCRIPTION" \
  "http://100.x.y.z:8080/<UUID>/clmi.yaml"
```

**已落地**：`vps-bootstrap.sh subscription` 现在会自动写这个 drop-in（有 `R_TAILSCALE` 才装）；老部署按上面步骤补装。备份：`/root/.vps-bootstrap/backups/nginx-systemd-<ts>.tgz`、`/etc/nginx/sites-available/sub.bak-<ts>`。

**教训**：只要订阅站点监听了 Tailscale IP，nginx 就依赖 tailscaled 的启动顺序；「两个入口一起 401/超时」先看 nginx 是不是 failed——别往「被运营商封了」方向猜。

### 10.2 hy2 节点流量波浪：不是出口限流

**用户描述**：hy2 用一会儿就停、过一会儿恢复，流量图规则波浪，高峰很短（怀疑出口/流量配额限速）。

**2026-12-15 18:10–19:15 CST 实测**（中国移动家宽 → CloudCone 洛杉矶 VPS，真实 IP 略）：

| 测项 | 结果 |
|---|---|
| 服务器直连下载（proof.ovh.net 1GB，不走代理） | 1073.7MB / 48.7s ≈ **228 Mbps 持续**，无骤停 |
| 本机→VPS ICMP（40 包） | RTT 395–420ms（均 414ms），**10% 丢包** |
| hy2 BBR + 端口跳跃（75s） | 350.3MB，均 **37.2 Mbps**，min 0.6 / max 66.6，<10Mbps 4/56 秒（明显锯齿） |
| hy2 去掉端口跳跃（60s） | 均 34.6 Mbps → **端口跳跃无关** |
| hy2 Brutal down 50 / 100 Mbps（各 60s） | 均 32.8 / 34.6 Mbps → **不是带宽填错** |
| TUIC BBR（75s / 240s） | 均 **57.8 / 63.5 Mbps**，240s 拉 1907.6MB 无「达量停机/限速」 |
| VLESS REALITY（75s） | 均 7.9 Mbps → 这条路径 TCP 极差 |
| 服务器 CPU（hy2 120s 压测中） | sing-box 6.4–9.6%（1C1G），非瓶颈 |
| `/proc/net/snmp` Udp RcvbufErrors | 压测期间 27782→27782 不增；SndbufErrors 8762→9215 |

> ⚠️ 读 `/proc/net/snmp` 的坑：第二行第 1 字段是 `Udp:`，所以 InDatagrams=$2、InErrors=$4、**OutDatagrams=$5、RcvbufErrors=$6**、SndbufErrors=$7。把 $5 当 RcvbufErrors 会误判「缓冲丢包」。

**2026-12-15 19:35 CST 晚高峰复测**（同一台机器、同一份订阅，7 个节点各测 20s）：所有节点都返回 HTTP 200，但吞吐严重分层——TCP 系：vless **0.9**、vmess-ws **0.7**、anytls **1.2**、argo-tls **3.2**、argo-http **1.4** Mbps；UDP 系：hy2 **22.9**、tuic **22.2** Mbps。同时服务器直连出口仍有 **140–228 Mbps**、ICMP 仍 10% 丢包 / 415ms。→ 其他节点不是坏了，是跨境路径丢包对 TCP 的惩罚；晚高峰 TCP 只剩 1–3 Mbps，UDP 协议才可用。

**结论**：不是服务器出口限流、不是 CPU、不是端口跳跃、不是服务端流量配额；是 **中国移动→洛杉矶 ~414ms RTT + ~10% 丢包路径下，hy2 的拥塞控制（BBR/Brutal）产生锯齿**（同一路径 TUIC BBR 约 2 倍且更平滑，TCP VLESS 只有 8 Mbps）。用户看到的「冲高→停一会→恢复」就是 hy2 的锯齿。

**已做的修复/缓解**：

1. **客户端主节点**：Clash Verge 的 `🌍 选择代理节点` 从 `hysteria2-server1` 切到 `tuic5-server1`（Verge UI 里选，或内核 API `PUT /proxies/<组名>` 改；同时把 `profiles.yaml` 里该 profile 的 `selected.now` 同步改掉，防 Verge 下次写回旧值）。
2. **`profiles/Merge.yaml` 的 `🇺🇸 VPS-HY2` 去掉 `up: "50 Mbps"` / `down: "200 Mbps"`**：200Mbps 远超该路径 ~35Mbps 的实际承载，选到它就是持续过冲丢包；不设即 BBR。（订阅规则末尾 `MATCH,🌍 选择代理节点` 用的其实是订阅内 `hysteria2-server1`，`我的VPS` 组默认不参与）
   - ⚠️ **先确认改的文件真的生效**（2026-12-15 实测）：Clash Verge 新版对每个 remote profile 有独立的 `option.merge / option.script / option.groups` 扩展文件；全局 `profiles/Merge.yaml` 里的 `prepend-proxies` 可能根本没有进入 live 配置。改完用内核 API `GET /proxies` 看目标组是否真的出现；没出现就改 profile 级扩展（本机当前用的是 profile 级 Script 扩展），不要只看文件内容。
3. **服务器**：`/etc/sysctl.d/99-hysteria-udp-buffers.conf` → `net.core.rmem_max=16777216`、`net.core.wmem_max=16777216`；`/etc/s-box/sb.json` 的 hysteria2 inbound 设 `ignore_client_bandwidth: true`（无视客户端自报带宽，强制 BBR），`sing-box check -c /etc/s-box/sb.json` 通过后 `systemctl restart sing-box`。备份：`/root/.vps-bootstrap/backups/sb.json.bak-20261215T110612Z`。
4. 服务器有每日 **UTC 01:00（CST 09:00）cron 重启 sing-box**（`0 1 * * * systemctl restart sing-box;rc-service sing-box restart`）——早上若正好看到短暂断流是它。

**复测命令**：

```bash
# 服务器测直连出口（不走代理；cloudflare speed 接口会 403，用 proof.ovh.net）
python3 /root/measure_net.py https://proof.ovh.net/files/1Gb.dat 60
# 本机经某个 SOCKS 入口逐秒测速（socks_speed.py 的 SOCKS5 握手后要先做 TLS 再发 GET）
python socks_speed.py <socks_port> proof.ovh.net 443 /files/1Gb.dat 60
```

**教训**：
- **同一路径上换协议 > 调参数**：TUIC 在这条 10% 丢包链路上明显优于 hy2；hy2 的 BBR/Brutal 参数都试过（nohop / 50 / 100），没有改善。
- **先分离「服务器出口」和「客户端路径」**：服务器直连 228 Mbps 稳定、CPU <10%、无 tc/iptables 限速，就别再往「服务商达量断网」猜。
- **hy2 的「冲高→掉到底」是拥塞控制行为，不是被运营商「达量断网」**：TUIC 连续 4 分钟拉 1.9GB 无停机。
- **晚高峰单次 speedtest 不能下结论**：19:00 CST 之后 TCP 只剩几 Mbps，同一时段服务器直连出口正常。

### 10.3 客户端选路模式：吞吐优先（2026-12-15 晚，v2）

**原则**：这条路径只有两个 UDP 节点值得用——`hysteria2-server1` 和 `tuic5-server1`；TCP 节点（vless / vmess / anytls / argo）只能手动兜底。视频/Telegram/下载更看重**填满缓存的速度**（即使有锯齿，突发快、总时间短也能流畅播放），不是“稳定但慢”。fallback 只在节点挂掉时切换，节点变慢不会切，所以**视频/大文件不要用“稳定优先”**。

- **不要用订阅自带的「负载均衡」**：它在 7 个节点间轮询，包含 1–3Mbps 的 TCP 慢节点。
- **不要用订阅自带的「自动选择」**：它把 7 个节点一起 url-test。
- 推荐在 Clash Verge 的 **profile 级 Script 扩展**（或等价配置）里建立三组，只包含两个 UDP 节点：

| 模式 | 类型 | 参数 | 适用场景 |
|---|---|---|---|
| ♻️ 自动选择 | `url-test` | 60s 测一次，tolerance 0，hy2/tuic 中取当前响应更快的 | **默认**；YouTube、Telegram 视频、4K、大文件下载、普通浏览 |
| ⚡ 双线并发 | `load-balance` | 60s，`round-robin`，仅两个 UDP 节点 | 可选；多连接下载/并行请求可能更快，**单条视频流不叠加带宽**，可能分散会话 |
| 🔁 连接保持 | `fallback` | 60s，hy2 优先、挂了才切 tuic | 仅用于 SSH/远程长连接等怕切换的场景；**不用于视频/下载** |

> 原来的 `🎮 低延迟` 已合并进 `♻️ 自动选择`（现在自动选择就是 60s / tolerance 0）。游戏/语音直接用自动即可，但这条路径 RTT 基线 ~415ms（洛杉矶），国外游戏仍高延迟；国内游戏应走 `DIRECT`（规则已有 `GEOSITE,CN` / `GEOIP,CN,DIRECT`）。

主组 `🌍 选择代理节点` 默认选 `♻️ 自动选择`；`🤖 AI服务`、`🎬 流媒体`、`💬 社交` 也已默认选自动。任何时段都没有硬编码的时间表，每 60s 健康检查自动跟随当前更快的 UDP 节点。

**场景建议**：

- **早上/刷 Telegram 视频/刷短视频**：`♻️ 自动选择`，让它选当前更快的 hy2/tuic。
- **中午/晚上看 YouTube/4K、大文件/压缩包下载**：同样用 `♻️ 自动选择`（速度优先）；晚高峰若两个节点都只有 ~22Mbps 导致 4K 缓冲，手动切 hy2/tuic 或降清晰度，别用“连接保持”。多线程下载可试 `⚡ 双线并发`，单流下载不叠加。
- **打游戏/语音**：`♻️ 自动选择`；国外游戏注意 415ms RTT，国内游戏走 DIRECT。
- **SSH/远程桌面/长连接**：`🔁 连接保持`，避免中途换节点断线；它不保证速度。

**验证方式**：在 Clash Verge 里重载 profile 后，API `GET /proxies` 应看到 `♻️ 自动选择`、`⚡ 双线并发`、`🔁 连接保持` 三组，成员都只有两个 UDP 节点；主组当前选中 `♻️ 自动选择`。配置脚本修改后必须重载 profile 才会加载。

### 10.4 订阅文件侧同步（2026-12-15 20:07 CST）

**之前的坑**：三组模式最初只写在本机 Clash Verge 的 profile 级 Script 扩展里；局域网另一台电脑更新订阅后拿不到组，因为服务端 `/etc/s-box/clmi.yaml`（webroot 里对应 `clmi.yaml` 的软链接）还是旧的 7 节点自动选择/负载均衡。

**已同步到服务端订阅源**：

- `/etc/s-box/clmi.yaml`：`proxy-groups` 重建为三组——`♻️ 自动选择`（url-test，60s，tolerance 0，仅 hy2/tuic）、`⚡ 双线并发`（load-balance round-robin，仅 hy2/tuic）、`🔁 连接保持`（fallback，hy2→tuic）；分类组默认首项改为自动；主组默认自动。移除旧的 `🔯 负载均衡`。
- `/etc/s-box/sbox.json`：`auto`(urltest) 也改为仅 `hy2-server1` / `tuic5-server1`（60s，tolerance 0），`proxy` selector 默认 `auto` 并把两个 UDP 节点排前。
- `jhsub.txt` / `jhsub-lite.txt` 是节点 URI 列表，没有代理组概念，不需要也不能写三组模式；Clash 系请用 `clmi.yaml`。
- 入口 A（公网 443）与入口 B（Tailscale 8080）指向同一个 `/root/websbox/<UUID>/`，两边的 `clmi.yaml` 等文件是同一组软链接；改服务端文件两边同时生效。验证两入口下载的 `clmi.yaml` SHA256 一致，`mihomo -t` 通过，`sing-box check` 通过。
- 备份：`/root/.vps-bootstrap/backups/clmi.yaml.bak-20261215T120728Z`、`/root/.vps-bootstrap/backups/sbox.json.bak-20261215T120828Z`。
