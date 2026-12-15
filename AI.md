VPNGate 原生住宅 IP 极简部署与 AI 链式前置/后置配置指令:

一、常用工具链接
开源项目：

ZJH233-tech/vpngate-clean-mihomo

免费域名：

IPv64.net

Cloudflare 控制台：

dash.cloudflare.com

Mihomo 客户端：

Clash Verge Rev

IP 检测：

ping0.cc / ipinfo.io

二、命令行部署 Cloudflare Worker

git clone https://github.com/ZJH233-tech/vpngate-clean-mihomo.git

cd vpngate-clean-mihomo\worker

copy wrangler.toml.example wrangler.toml

npm install -g wrangler

wrangler login

wrangler deploy

三、发给 AI 的极简配置指令（复制后替换第一行域名即可）

我的节点项目域名：https://【替换成你的域名】
请帮我把「本地已有代理」配置为前置代理，把我部署好的 Cloudflare VPNGate 原生 IP 项目配置为后置代理，生成一份可直接导入 Clash Verge Rev（Mihomo 内核）且经过实测全通的链式配置文件。
请严格按以下 5 步执行，不要做多余操作，绝不修改或覆盖我原有的配置文件：

### 1. 读取并甄别本地前置代理（只读）
- 扫描本机 Clash Verge Rev / Mihomo 配置目录（Windows：%APPDATA%\io.github.clash-verge-rev.clash-verge-rev\；macOS：~/Library/Application Support/io.github.clash-verge-rev.clash-verge-rev/），优先结合 profiles.yaml 识别当前/原有主力配置，自动排除历史链式文件、孤立未登记配置及已有的 openvpn/VPNGate 后置节点。
- 提取可用本地节点并过滤伪节点（排除含“剩余/流量/到期/过期/官网/套餐/重置”的条目），并排除本身已带 dialer-proxy 的节点进入「前置节点」以防循环依赖。
- 优先排前稳定的 TCP/TLS 线路（VLESS-Reality / Trojan / VMess / SS），其次再放 UDP 线路（Hy2 / TUIC）。
- 只列出各候选配置来源、节点名称与协议类型让我确认（严禁输出密码、UUID、私钥、服务器 IP 或订阅链接），暂停等待我确认前置节点范围后再继续第 2 步；若本机无可用配置，同样暂停让我提供。

### 2. 拉取后置原生 IP 节点
- 请求 https://【替换成你的域名】/sub?clean=1&proto=tcp&n=30&sort=clean（若国内直连超时，通过本机现有本地代理端口如 127.0.0.1:7897 拉取）。
- 仅保留 proto: tcp 的干净 OpenVPN 节点，完整保留原始 ca、cert、key、cipher、auth（以及可能存在的 tls-crypt、comp-lzo），严禁编造或改动证书。
- 为每个后置节点强制写入：
  - dialer-proxy: "前置节点 (默认勿动)"
  - remote-dns-resolve: true
  - dns: ["8.8.8.8", "1.1.1.1"]

### 3. 按防断网规范组装链式 YAML
- DNS 与 Sniffer（必须照写，防止 TUN 模式断网 / You're offline）：
  - ipv6: false、unified-delay: true、tcp-concurrent: true
  - dns.enhanced-mode: fake-ip，fake-ip-range: 198.18.0.1/16，fake-ip-filter 必须包含 +.msftconnecttest.com、+.msftncsi.com、*.lan、*.local（并保留原配置的国内网盘过滤条目）
  - default-nameserver 与 direct-nameserver 用 223.5.5.5、119.29.29.29；proxy-server-nameserver 与 nameserver 用 https://doh.pub/dns-query、https://dns.alidns.com/dns-query（禁止只写直连 1.1.1.1/8.8.8.8 或 redir-host）
  - 开启 sniffer（parse-pure-ip: true，嗅探 HTTP 80/8080-8880、TLS 443/8443、QUIC 443/8443）
- 扁平两栏策略组（禁止嵌套 url-test）：
  - PROXIES（select）：放入精选的 8~12 个多国原生住宅节点 + 我原有的主力前置/专用节点（方便一键切回）+ DIRECT
  - 前置节点 (默认勿动)（select）：放入排序后的可用本地前置节点（默认第一项必须为实测通过且最稳的 TCP/TLS 线路）
- 分流规则：继承我原配置里的国内直连与分流规则，目标统一指向 PROXIES，末尾 MATCH,PROXIES。

### 4. 实机拨测并双轮淘汰死节点
- 先用本机 Mihomo 内核（如 verge-mihomo）执行 -t 校验语法通过。
- 用临时空闲端口启动隔离实例（关闭 TUN，不干扰当前联网进程；若宿主机正开 TUN，在临时副本绑定当前物理出网卡如 Windows interface-name: "以太网"/"WLAN"，并将内核日志重定向到文件）：
  1. 先测前置节点：确认默认 TCP/TLS 前置节点连通并记录其出口 IP（后续仅用于比对防泄漏，不要在回复中输出）；若某备用前置超时需标注提醒。
  2. 逐个拨测后置节点：切换 PROXIES 逐一访问 https://ipinfo.io/json（确认返回目标国住宅 ISP IP 且不等于前置节点 IP）和 https://www.google.com/generate_204（返回 HTTP 204）。
  3. 淘汰与补位复测：自动删除超时、握手失败、AUTH_FAILED 或 SSL EOF 的节点；若存活不足 8 个或国家单一，从候选池补位（必要时扩拉 n=60）；对最终筛选保留的节点再跑一轮连续全量复测，确保最终保留列表 100% 实测稳定可用。
- 测完立即关闭隔离 Mihomo 进程并清理所有临时测试文件与日志，再对最终输出文件执行一次 -t 校验。

### 5. 保存与一键导入交付
- 将最终配置保存为独立新文件 vpngate-chained.yaml（不覆写原配置）。
- 在仅限 127.0.0.1 的空闲端口临时起一个只服务该 YAML 的轻量本地 HTTP 服务，直接输出：
  1. Clash Verge Rev「订阅」页可直接粘贴导入的本地链接（http://127.0.0.1:<端口>/vpngate-chained.yaml）
  2. 一键唤醒导入链接（clash://install-config?url=...&name=vpngate-chained）
  3. 离线本地文件绝对路径（并说明导入后勿点“更新”，确认导入后可关闭临时 HTTP 服务）
- 输出一份简洁实测清单（通过节点名 + 国家/地区 + 实测 ISP + generate_204 延迟），并提醒我在 Clash Verge「订阅」页切换重载生效。
