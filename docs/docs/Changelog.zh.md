---
title: 更新日志
hide:
  - navigation
---

## 2.14.2

- 服务器关闭时现在会通知已连接的客户端，使其在服务器重启后可以立即重连，而不必等待超时
- 修复使用 BBR 时，连接在以接收为主之后开始发送数据（例如下载后紧接着上传）提速缓慢的问题
- 修复 2.14.0 引入的每收到一个数据包都会产生不必要内存分配的问题
- 修复 2.14.0 引入的客户端本地 IP 变化后（例如 IPv6 临时地址轮换时）可能出现 `sendmsg: invalid argument` 错误的问题
- 修复启用 [mimic](advanced/Mimic.md) 且 `server` 为分享链接（`hysteria2://` 或 `hy2://`）时客户端无法启动的问题
- 改进 Chrome QUIC 指纹模拟的准确性：客户端不再发送 ECN 标记
- quic-go 更新至 v0.67.0
- 若干依赖更新

## 2.14.1

- 修复 `direct` 出站对发往同一目标的每个 UDP 包都重复解析域名的问题。重复解析可能导致同一 UDP 会话的数据包被发送到不同的 IP 地址
- 修复达到 QUIC 并发流数量上限时客户端不必要的重连
- 修复客户端在仅支持 IPv4 的网络接口（如 Linux GRE 隧道）上连接超时的问题
- 修复服务器地址、分享链接、DNS 解析器和 HTTP 出站中，带方括号但未指定端口的 IPv6 地址（如 `[2001:db8::1]`）无法正确使用默认端口的问题
- 修复部分应用（如 Linux x86-64 上的 Claude Code）使用 Hysteria 的 HTTP 代理时可能卡住的问题
- 修复[旧版 ACL 规则](advanced/ACL.md#legacy-syntax)无法使用带连字符的出站名称的问题
- [伪装](advanced/Full-Server-Config.md#masquerade)的 `string` 和 `file` 模式现在对 HTTP `CONNECT` 请求返回 `405 Method Not Allowed`，避免被误判为开放代理
- 修复验证失败以及关闭端口跳跃连接时可能出现的资源泄漏
- 修复关闭共用同一端口的 SOCKS5 和 HTTP 代理时可能发生的崩溃
- 修复单个 UDP 消息需要分成超过 255 个片段时可能发生的崩溃
- 修复解析过大的带宽限制值时可能发生的整数溢出
- 若干依赖更新

## 2.14.0

- [ACL](advanced/ACL.md) 改用基于 [expr](https://expr-lang.org/) 的全新引擎
    - 规则现在以表达式的形式编写，通过 `acl.rules` 或 `acl.rulesFile` 设置。除目标地址和协议外，还可以根据客户端的验证 ID 和地址进行匹配，例如让不同用户走不同出站
    - 新增 `hysteria acl test`，用于[测试某个请求会使用哪条规则和哪个出站](advanced/ACL.md#testing-rules)
    - [旧版语法](advanced/ACL.md#legacy-syntax)（`acl.file` 和 `acl.inline`）仍然可以使用。旧版规则可以[混用在 `acl.rules` 中](advanced/ACL.md#mixing-legacy-rules-into-rules)，也可以用 [`hysteria acl translate`](advanced/ACL.md#converting-legacy-rules) 转换
    - 修复旧版语法中从 0 开始的端口范围（例如 `udp/0-100`）会匹配所有端口的 bug
- 优化 UDP 转发的处理开销，提升性能（小包上传提升约 30%）
- quic-go 更新至 v0.65.0

## 2.13.0

- 修复 QUIC [协议嗅探](advanced/Full-Server-Config.md#sniff)无法识别将 ClientHello 分多个包发送的现代浏览器和 QUIC 库的问题。基于域名的 [ACL](advanced/ACL.md) 规则现可正常作用于这些 QUIC 流量
- `sniff.timeout` 现在仅对 TCP 生效
- [TUN 模式](advanced/Full-Client-Config.md#tun)升级至最新上游 sing-tun (v0.9.6)
- 移除了 TUN 的 `route.strict` 选项，此选项不再有任何作用
- Chrome QUIC 指纹模仿更新至 Chrome 154
- 修复启用 Chrome 指纹模仿时，客户端日志始终显示 ECH 未开启的问题
- quic-go 更新至 v0.63.0

## 2.12.3

- 新增 `hysteria ech` 子命令，用于生成 [ECH 密钥和客户端配置](advanced/ECH.md#_2)
- 修复通过 HTTP 代理模式传输明文 HTTP 连接时，连接会在 10 秒后断开的问题
- 修复 Linux [端口跳跃](advanced/Port-Hopping.md#linux)规则错误重定向出站 UDP 流量的问题。此问题可能导致 [Realms](advanced/Realms.md) 和其他 UDP 连接失败
- quic-go 更新至 v0.62.0

## 2.12.2

- 新增服务端 [`quic.disableStatelessReset`](advanced/Full-Server-Config.md#quic) 选项，可用于关闭 2.12.1 加入的 QUIC stateless reset
- [Masquerade](advanced/Full-Server-Config.md#masquerade) 代理模式现已支持 Unix socket
- 修复 [mimic](advanced/Mimic.md) IPv6 连接问题

## 2.12.1

- 新增 [Porkbun、Namecheap 与 Njalla](advanced/ACME-DNS-Config.md) ACME DNS 服务商支持
- 修复客户端空闲或休眠后重连缓慢的问题，在移动端上尤为明显。服务端现在会发送 QUIC 无状态重置（stateless reset），使持有失效连接的客户端能够立即重连，不再等待超时
- 修复未加载可选内核模块时 [mimic](advanced/Mimic.md) 拒绝启动的问题
- 若干依赖更新

## 2.12.0

- 新增 [mimic](advanced/Mimic.md) 集成，可将连接伪装成 TCP，用于限制 UDP 的网络环境（仅限 Linux，需另行安装 mimic）
- 提升 Chrome QUIC 指纹模仿的准确度
- 修复了小 MTU 下一个 BBR panic 问题，由 2.11.0 的 Chrome 指纹模仿引入
- 若干依赖更新

## 2.11.0

- 新增 Chrome QUIC 指纹模仿：将客户端 QUIC 握手调整至与 Google Chrome 一致。默认启用，可通过 [`quic.disableChromeParrot`](advanced/Full-Client-Config.md#quic) 选项关闭
- 更新 ACME 相关依赖（CertMagic, ACMEz, libdns 等）
- 移除了 `namedotcom` [ACME DNS 服务商](advanced/ACME-DNS-Config.md)，由于其未针对新的 libdns API 进行更新
- quic-go 更新至 v0.61.0

## 2.10.0

- 新增 [Encrypted Client Hello](advanced/ECH.md) 支持
- 新增 `bandwidth.disableLossCompensation` 选项，用于关闭 Brutal 的速率补偿机制，可以在一些情况下提升稳定性
- 若干依赖更新与小修复

## 2.9.3

- 为 [Hysteria Realms](advanced/Realms.md) 新增 UPnP/NAT-PMP 支持以加强 NAT 穿透能力
- 为 Hysteria Realms 新增 `ipMode` 选项，可将连接限制为仅使用 IPv4 或 IPv6
- quic-go 更新至 v0.60.0
- 修复了解析 `hysteria2://` 分享链接时密码中的 `+` 被错误转换为空格的问题
- 修复了 HTTP 代理拒绝有效 Basic 验证凭据的问题
- 修复了 HTTPS 代理出站将 `host:port` 而非主机名用作 TLS SNI 的问题
- 修复了客户端 HTTP/SOCKS5 监听多路复用器中的线程安全问题
- 修复了服务端绑定指定 IPv6 地址时 nftables 重定向失效的问题
- DNS 解析器增加 CNAME 链长度限制，防止无限递归

## 2.9.2

> 此版本包含重要安全修复，强烈建议更新

- 新增 [Gecko](advanced/Full-Server-Config.md#obfuscation)：一种实验性的新混淆实现，会对 QUIC 握手包进行分片处理
- 修复了 UDP 包可绕过 ACL 的安全问题
- 修复了启用 sniff 时，不完整或超大 HTTP 请求可能导致服务端 OOM 的问题
- 修复了通过在域名末尾添加点（如 `example.com.`）绕过 ACL 的问题
- 修复了 SOCKS5 UDP 出站中目标地址处理错误的问题
- 修复了 DoH 解析器对 `https://` 前缀的判断错误
- outbound 规则现在会拒绝无效端口号
- 小幅性能改进

## 2.9.1

- 修复了一个导致服务端位于对称 NAT 后时客户端无法连接的问题，提升打洞成功率
- `hysteria cert` 命令现在会在示例服务端配置中包含 `sniGuard: disable`，让自签名证书在 Realms 模式下能正常使用

## 2.9.0

- 新增 [Hysteria Realms](advanced/Realms.md)：没有公网 IP 也没问题！通过 NAT 打洞，让你从家宽、手机流量甚至咖啡店都能运行 Hysteria 服务端。与客户端 P2P 连接，无需配置端口转发或中转。

## 2.8.2

> 此版本包含重要安全修复，强烈建议更新

- 修复了启用 sniff 时，攻击者可通过构造恶意 QUIC 包导致服务端 OOM 崩溃的安全问题
- 修复了服务端启用端口跳跃时，与部分旧版本 nftables 的兼容性问题
- 修复了 salamander obfs 中潜在的线程安全问题
- **重要提示：本版本由于调整了 QUIC 握手中部分参数的处理方式，v2.8.2 客户端在连接旧版本服务端时 UDP 转发将无法正常工作 (TCP 不受影响)。新版服务端则完全兼容新旧客户端。强烈建议同步升级服务端与客户端。**

## 2.8.1

> 此版本包含重要修复，强烈建议更新

- 修复了在使用 BBR/Reno 作为拥塞控制算法时，客户端连接在一些情况下会导致服务端崩溃的问题
- 修复了服务端端口范围监听时，iptables 调用可能因为竞争条件而失败的问题
- 新增 `HYSTERIA_FIREWALL_BACKEND` 环境变量，用于指定服务端端口范围监听的防火墙后端 (`iptables` 或 `nftables`)

## 2.8.0

- 新增[可配置拥塞控制](advanced/Full-Server-Config.md#_6)：可在 BBR 和 Reno 之间选择，并提供标准、保守、激进三种 BBR 预设（`standard`、`conservative`、`aggressive`）用于精细调节拥塞控制行为
- 新增[服务端 UDP 端口范围监听](advanced/Port-Hopping.md#linux)（仅 Linux）：服务器现在可以监听端口范围并自动设置 nftables/iptables 重定向规则
- 新增[随机端口跳跃间隔](advanced/Port-Hopping.md#_2)：使用 `minHopInterval`/`maxHopInterval` 实现随机化跳跃模式，替代固定间隔
- 伪装代理新增 `xForwarded` 选项，用于设置 `X-Forwarded-For`/`Host`/`Proto` 头
- BBR 小幅修复和改进
- 端口跳跃小幅修复和改进

## 2.7.1

- quic-go 更新到 v0.59.0，一些 QUIC 协议级别改进
- 测速工具现在默认使用时间模式，分别测试下载和上传各 10 秒。可通过 `--duration` 自定义时长。之前基于大小的模式仍可通过 `--data-size` 使用。
- 小幅代码清理

## 2.7.0

> 此版本包含重要修复，强烈建议更新

- quic-go 更新到 v0.57.1
- 修复此前版本 BBR 中一直存在的一个导致连接发送速度超出实际带宽的 bug
- 小幅性能优化

## 2.6.5

> 此版本包含重要修复，强烈建议更新

- 修复一个会随着每个客户端连接而累积的服务端内存泄漏问题

## 2.6.4

> 此版本包含重要修复，强烈建议更新

- 安全修复与行为变更：`tls.pinSHA256` 现在只会匹配叶子证书的指纹，而不是整条链中任意证书。此改动在 `insecure=true` 的情况下避免了中间人攻击风险，特别是以下两种情况： 1) 用户错误地 pin 了 CA 证书，从而导致该 CA 签发的任何证书都能被接受；2) 攻击者伪造证书链，将自己的叶子证书与用户服务器的证书拼接使用。
- 修复 tun 模式下 UDP 包 AF 字段损坏问题
- quic-go 更新到 v0.54.0

## 2.6.3

- 新增 mTLS 客户端证书验证
- 修复 tun 模式下一个内存泄漏问题
- 修复使用 systemd-resolved 的 Linux 设备上 tun 模式 DNS 解析失败的问题
- 修复一个 ACL 中协议/端口不匹配的规则被错误应用到其他连接的 bug
- 移除许可协议不兼容的 DoH 库，改为自行实现
- 修复一个 UDP session 处理的线程安全问题

## 2.6.2

- quic-go 更新到 v0.52.0
  - 现在 TLS 握手时会对 ClientHello 进行分片，可绕过部分防火墙的 SNI 过滤
- 客户端模式的 `--qr` 参数已不推荐使用，可用 share 子命令生成共享链接与二维码

## 2.6.1

- 服务端 direct outbound 支持 TCP Fast Open
- `version` 子命令的输出中将 `LibVersion` 改为 `Libraries`
- 伪装代理网站回源支持禁用 TLS 验证 (`insecure`)
- 修复在 Linux 上 `ipv6.disable=1` 时 tun 无法正常工作的 bug
- 添加对 `LoongArch64` 的支持 (64 位龙芯)
- quic-go 更新到 v0.49.0
- `userpass` 认证中的用户名不再区分大小写

## 2.6.0

> 此版本包含重要修复，强烈建议更新

- 修复一个端口跳跃范围包含 65535 时客户端启动会卡死的 bug
- 流量统计 API 新增 `/dump/streams` 接口，用于获取当前所有 QUIC 流的信息
- quic-go 更新到 v0.48.1
- `version` 子命令新增工具链和 quic-go 版本信息
- 客户端新增 `share` 子命令，用于生成分享链接和二维码
- 服务端现在会验证 `masquerade.proxy.url` 字段是否为有效的 HTTP 或 HTTPS URL

## 2.5.2

- 服务端现在默认会在客户端发送的 SNI 与证书不匹配时终止 TLS 握手，并在 `tls` 中新增了 `sniGuard` 选项用于控制此行为
- 修复了 sniff 无法嗅探分片后的 QUIC 包的问题
- quic-go 更新到 v0.47.0

## 2.5.1

- 修复了 HTTP 嗅探中一个导致所有非标准端口 (非 80) 连接会发生错误的问题
- 修复了客户端解析分享链接时未对认证密码部分进行转义的问题
- quic-go 更新到 v0.46.0

## 2.5.0

- 新增 ACME DNS 验证支持，支持 Cloudflare, GoDaddy, Name.com 等多个常见服务商
- 新增服务端协议嗅探 (Sniff)，支持 HTTP, TLS (HTTPS) 和 QUIC (HTTP/3) 协议
- 修复测速命令中速度显示单位转换不准确的问题 (1024 -> 1000)

## 2.4.5

- 修复 BBR 中的一些逻辑问题，并新增 `HYSTERIA_BBR_DEBUG` 环境变量用于输出 BBR 调试信息
- 修复 HTTP 代理对某些程序的兼容性问题
- quic-go 更新到 v0.44.0

## 2.4.4

> 此版本包含重要修复，强烈建议更新

- 修复 2.4.2-2.4.3 中 quic-go 存在的一个内存泄漏问题
- 流量统计 API 新增 GET `/online` 接口，用于查询当前在线用户与其连接数
- 客户端退出时将优雅关闭 QUIC 连接，服务端无需再等待超时

## 2.4.3

> 此版本包含重要修复，强烈建议更新

- 修复上个版本引入的一个导致 UDP 转发无法正常工作的 bug

## 2.4.2

- 对 Brutal 进行了细微调整，提升在高速下的性能
- 当使用本地证书时，服务端会在启动时检查文件是否能被正常访问，避免访问错误在接受客户端连接时才出现。
- quic-go 更新到 v0.43.0

## 2.4.1

- 客户端现已支持在同一端口上同时监听 HTTP 和 SOCKS5，只需将它们的 `listen` 地址设置为相同即可
- 客户端在 `quic` 下新增了 `sockopts` 部分，允许用户为出站的 QUIC 连接绑定指定网卡、设置 fwmark 和 FD control socket 路径。此功能主要用于 Android 代理应用的开发。

## 2.4.0

- 客户端新增 TUN 模式，支持 Windows, Linux 和 macOS
- ACL 端口匹配支持范围 (如 `reject(all, udp/40000-50000)`)
- 服务端 ACME 配置新增 `listenHost` 字段，用于指定接收验证请求的监听地址
- quic-go 更新到 v0.42.0
- 被代理的连接的错误日志级别由 error 降低到 warning

## 2.3.0

- 客户端新增速度测试子命令，以及对应的服务端支持
- 如果 GeoIP/GeoSite 数据库加载失败，会自动尝试重新下载
- 改进了 SOCKS5 出站错误信息的显示
- 修复了在 FreeBSD 上双栈监听地址实际上只监听 IPv6 的 bug

## 2.2.4

> 此版本包含重要修复，强烈建议更新

- **[重要]** 修复一个连接超时会阻塞其他连接建立的 bug
- quic-go 更新到 v0.41.0

## 2.2.3

- 修复了即使显式使用 IPv4/IPv6 监听地址（如 `0.0.0.0:443` 或 `[::]:443`）仍会同时监听 IPv4/IPv6 的问题
- 开启懒狗模式的情况下，服务器域名解析推迟到需要连接时
- 每次 TLS 握手时都会重新读取本地证书，以便用户能够在不重启服务器的情况下更新文件

## 2.2.2

- 修复了上个版本引入的一个导致客户端无法自动重连的 bug
- ACL 新增 `suffix:` 支持，用来匹配一个域名和其所有子域名 (例如 `reject(suffix:baidu.com)`)

## 2.2.1

- 添加了 GeoIP 和 GeoSite 自动更新功能（ACL 下的 `geoUpdateInterval` 字段，默认为一周）
- 客户端现在在连接到服务器后会显示握手信息，目前包括 UDP 转发是否开启和协商的传输速率
- 带宽单位换算（Kbps/Mbps/Gbps/Tbps）从 1024 改为 1000
- 添加了 RISC-V (riscv64) 支持
- quic-go 更新到 v0.40.0

## 2.2.0

- ACL 新增 GeoSite 支持 (GeoIP 和 GeoSite 现在都使用 v2ray 的 "dat" 格式数据库)
- ACL 新增对非英文域名 (IDN) 的支持 (例如 `v6_only(战狼*.中国)`)
- 伪装 (masquerade) proxy 模式添加 WebSocket 支持
- 流量统计 API 新增基于密钥 (secret) 的认证
- 修复某些 Linux 系统上的兼容性问题

## 2.1.1

> 此版本包含重要修复，强烈建议更新

- 修复一个通过构造特殊的 UDP message 包可以导致服务端崩溃的问题
- 修复 FreeBSD 上的兼容性问题
- Windows 用户现在可以通过双击 exe 文件直接启动程序了

## 2.1.0

- 修复 BBR 内存泄漏问题
- 微调 Brutal 拥塞控制
- 伪装 (masquerade) 新增字符串 (string) 模式
- 出站 (outbound) 新增 HTTP/HTTPS 代理

## 2.0.4

- 优化并修复 Brutal 拥塞控制中的一些问题
- 修复 BBR 在特定条件下导致连接卡死且 CPU 占用飙升的问题
- 修复两个线程安全问题
- 新增 `HYSTERIA_BRUTAL_DEBUG` 环境变量，开启后可输出当前延迟、丢包率、MTU 等信息

## 2.0.3

> 此版本包含重要修复，强烈建议更新

- **[重要]** 修复在使用 BBR (即客户端不写带宽，或服务端开启了 `ignoreClientBandwidth`) 的情况下，由于 BBR 实现的 bug 导致无法准确判断带宽上限，发包速率过快的问题。
- 修复 ZeroSSL 缺少 EAB 无法获取证书的问题

## 2.0.2

- 修复在某些设备上由于不支持 GSO 导致的无法连接/断流问题
- 新增 HTTP/HTTPS (TCP) 伪装服务器
- 新增 Android 构建

## 2.0.1

- 新增 TCP Redirect 模式
- 在日志中输出伪装模式收到的 HTTP 请求 (debug 级别)
- 新增环境变量 `HYSTERIA_ACME_DIR`，用于设置 ACME 目录的位置

## 2.0.0

这是 Hysteria 2 的第一个稳定版本。几乎完全重写了 Hysteria 原有的代码，包括新的协议、新的功能和各种改进。
