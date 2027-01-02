---
title: Changelog
hide:
  - navigation
---

## 2.14.2

- The server now notifies connected clients when it shuts down, so they can reconnect immediately after a server restart instead of waiting for the idle timeout
- Fixed slow BBR speed ramp-up when a connection starts sending after mostly receiving, e.g. an upload right after a download
- Fixed unnecessary memory allocations for every received packet, introduced in 2.14.0
- Fixed a possible `sendmsg: invalid argument` error on the client after its local IP address changes (e.g. when an IPv6 temporary address rotates), introduced in 2.14.0
- Fixed the client failing to start when [mimic](advanced/Mimic.md) is enabled and `server` is a share link (`hysteria2://` or `hy2://`)
- Improved the accuracy of Chrome QUIC fingerprint parroting: the client no longer sends ECN marks
- Updated quic-go to v0.67.0
- Various dependency updates

## 2.14.1

- The `direct` outbound now reuses the resolved IP address for consecutive UDP packets to the same destination. Repeated DNS lookups could send packets from the same UDP session to different IP addresses
- Fixed unnecessary client reconnects when the QUIC stream limit is reached
- Fixed client connection timeouts on IPv4-only interfaces such as Linux GRE tunnels
- Fixed handling of bracketed IPv6 addresses without an explicit port (e.g. `[2001:db8::1]`) in server addresses, share links, DNS resolvers and HTTP outbounds. The default port is now applied correctly
- Fixed hangs in some applications, including Claude Code on Linux x86-64, when using Hysteria's HTTP proxy
- Fixed [legacy ACL rules](advanced/ACL.md#legacy-syntax) rejecting outbound names containing hyphens
- [Masquerade](advanced/Full-Server-Config.md#masquerade) in `string` and `file` modes now returns `405 Method Not Allowed` for HTTP `CONNECT` requests to avoid false reports of an open proxy
- Fixed resource leaks after failed authentication and when closing port-hopping connections
- Fixed a possible crash when shutting down SOCKS5 and HTTP proxies sharing the same port
- Fixed a possible crash when a UDP message required more than 255 fragments
- Fixed an integer overflow when parsing very large bandwidth limits
- Various dependency updates

## 2.14.0

- Switched [ACL](advanced/ACL.md) to a new engine based on [expr](https://expr-lang.org/)
    - Rules are now expressions, set with `acl.rules` or `acl.rulesFile`. Besides the destination and protocol, they can match on the client's authentication ID and address, e.g. to route each user through a different outbound
    - Added `hysteria acl test` to [check which rule and outbound a request would use](advanced/ACL.md#testing-rules)
    - The [legacy syntax](advanced/ACL.md#legacy-syntax) (`acl.file` and `acl.inline`) still works. Legacy rules can be [mixed into `acl.rules`](advanced/ACL.md#mixing-legacy-rules-into-rules), or converted with [`hysteria acl translate`](advanced/ACL.md#converting-legacy-rules)
    - Fixed legacy port ranges starting at 0 (e.g. `udp/0-100`) matching every port
- Improved UDP forwarding performance by reducing per-packet overhead (about 30% more packets per second for small-packet upload)
- Updated quic-go to v0.65.0

## 2.13.0

- Fixed QUIC [protocol sniffing](advanced/Full-Server-Config.md#protocol-sniffing) for modern browsers and QUIC libraries, whose ClientHello spans multiple packets. Domain-based [ACL](advanced/ACL.md) rules now apply to their QUIC traffic
- `sniff.timeout` now only applies to TCP
- Upgraded [TUN mode](advanced/Full-Client-Config.md#tun) to the latest upstream sing-tun (v0.9.6)
- Removed the TUN `route.strict` option, which no longer had any effect
- Updated Chrome QUIC fingerprint parroting to match Chrome 154
- Fixed the client log reporting ECH as not accepted when Chrome parroting is enabled
- Updated quic-go to v0.63.0

## 2.12.3

- Added `hysteria ech` subcommand to generate [ECH keys and client configuration](advanced/ECH.md#generating-keys)
- Fixed plain HTTP transfers through the HTTP proxy being cut off after 10 seconds
- Fixed Linux [port-hopping](advanced/Port-Hopping.md#built-in-port-range-linux) rules incorrectly redirecting outbound UDP traffic, which could break [Realms](advanced/Realms.md) connections and other UDP traffic on the same machine
- Updated quic-go to v0.62.0

## 2.12.2

- Added a [`quic.disableStatelessReset`](advanced/Full-Server-Config.md#quic-parameters) server option to turn off the QUIC stateless resets introduced in 2.12.1
- [Masquerade](advanced/Full-Server-Config.md#masquerade) proxy mode now supports Unix sockets
- Fixed IPv6 connectivity for [mimic](advanced/Mimic.md)

## 2.12.1

- Added [Porkbun, Namecheap and Njalla](advanced/ACME-DNS-Config.md) as ACME DNS providers
- Fixed slow reconnection after the client has been idle or asleep, most noticeable on mobile devices. The server now sends QUIC stateless resets, so a client holding a stale connection reconnects immediately instead of waiting out its idle timeout
- Fixed [mimic](advanced/Mimic.md) refusing to start when its optional kernel module is not loaded
- Various dependency updates

## 2.12.0

- Added [mimic](advanced/Mimic.md) integration, which disguises the connection as TCP for networks that restrict UDP (Linux only, requires mimic to be installed separately)
- Improved the accuracy of Chrome QUIC fingerprint parroting
- Fixed a BBR panic on paths with a small MTU, introduced in 2.11.0 by Chrome parroting
- Various dependency updates

## 2.11.0

- Added Chrome QUIC fingerprint parroting: the client's QUIC handshake now looks like Google Chrome's. Enabled by default, but can be turned off with the [`quic.disableChromeParrot`](advanced/Full-Client-Config.md#quic-parameters) option
- Modernized the ACME stack (CertMagic, ACMEz and the libdns providers)
- Removed the `namedotcom` [ACME DNS provider](advanced/ACME-DNS-Config.md), as it has not been updated for the new libdns API
- Updated quic-go to v0.61.0

## 2.10.0

- Added [Encrypted Client Hello](advanced/ECH.md) support
- Added a `bandwidth.disableLossCompensation` option for disabling Brutal congestion control's loss compensation mechanism, which can improve stability in some cases
- Various dependency updates and minor bug fixes

## 2.9.3

- Added [Hysteria Realms](advanced/Realms.md) UPnP/NAT-PMP port mapping support for easier NAT traversal
- Added a Hysteria Realms `ipMode` option to restrict connections to IPv4 or IPv6 only
- Updated quic-go to v0.60.0
- Fixed `+` in the authentication credentials being corrupted to a space when parsing `hysteria2://` sharing links
- Fixed the HTTP proxy rejecting valid Basic authentication credentials
- Fixed the HTTPS proxy outbound using `host:port` instead of the hostname as the TLS SNI
- Fixed a data race in the client's HTTP/SOCKS5 listener multiplexer
- Fixed nftables redirect failure when the server binds to a specific IPv6 address
- DNS resolver now limits CNAME chain length to prevent unbounded recursion

## 2.9.2

> This release contains important security fixes and we strongly encourage everyone to upgrade.

- Added [Gecko obfuscation](advanced/Full-Server-Config.md#obfuscation): a new experimental obfuscation layer that fragments QUIC handshake packets
- Fixed a security issue where UDP packets could bypass ACL
- Fixed a potential server OOM caused by incomplete or oversized HTTP requests during sniff
- Fixed an ACL bypass via trailing dots in domain names (e.g. `example.com.`)
- Fixed incorrect destination handling in the SOCKS5 UDP outbound
- Fixed `https://` prefix detection in the DoH resolver
- Outbound rules now reject invalid port values
- Minor performance improvements

## 2.9.1

- Fixed an issue where the client failed to connect to a server behind symmetric NAT, improving hole punching success rate
- The `hysteria cert` command now includes `sniGuard: disable` in its sample server config, so self-signed certs work with Realms out of the box

## 2.9.0

- Added [Hysteria Realms](advanced/Realms.md): No public IP? No problem. Punches through your NAT to let you host a Hysteria server from home, a cellular network, or even a coffee shop. Clients connect directly, peer-to-peer. No port forwarding, no relay.

## 2.8.2

> This release contains important security fixes and we strongly encourage everyone to upgrade.

- Fixed a security issue where, when sniff was enabled, an attacker could craft malicious QUIC packets to cause a server OOM crash
- Fixed a compatibility issue with some older versions of nftables when server port hopping was enabled
- Fixed a potential thread safety issue in salamander obfs
- **Important: Due to changes in how some QUIC handshake parameters are handled, UDP forwarding will not work when v2.8.2 clients connect to older servers (TCP is unaffected). New servers are fully compatible with both new and old clients. We strongly recommend upgrading both servers and clients.**

## 2.8.1

> This release contains important fixes and we strongly encourage everyone to upgrade.

- Fixed an issue where client connections could cause the server to crash when using BBR/Reno as the congestion control algorithm
- Fixed iptables calls potentially failing due to lock contention during server port-range listening
- Added `HYSTERIA_FIREWALL_BACKEND` environment variable to specify the firewall backend (`iptables` or `nftables`) for server port-range listening

## 2.8.0

- Added [configurable congestion control](advanced/Full-Server-Config.md#congestion): select between BBR and Reno, with three BBR profiles (`standard`, `conservative`, `aggressive`) for fine-tuning congestion control behavior
- Added [server-side UDP port range listening](advanced/Port-Hopping.md#built-in-port-range-linux) (Linux only): the server can now listen on a port range and automatically set up nftables/iptables redirect rules
- Added [random port hopping interval](advanced/Port-Hopping.md#client): use `minHopInterval`/`maxHopInterval` for a randomized hopping pattern instead of a fixed interval
- Added `xForwarded` option to [masquerade proxy](advanced/Full-Server-Config.md#masquerade) for setting `X-Forwarded-For`/`Host`/`Proto` headers
- Minor BBR fixes and improvements
- Minor port hopping fixes and improvements

## 2.7.1

- Updated quic-go to v0.59.0, QUIC protocol level improvements
- Speed test now defaults to time-based mode, testing download and upload for 10 seconds each. Use `--duration` to customize. The previous size-based behavior is still available via `--data-size`.
- Minor code cleanup

## 2.7.0

> This release contains important fixes and we strongly encourage everyone to upgrade.

- Updated quic-go to v0.57.1
- Fixed a long-standing bug in BBR that caused the connection to send faster than the available bandwidth in some cases
- Minor performance improvements

## 2.6.5

> This release contains important fixes and we strongly encourage everyone to upgrade.

- Fixed a server-side memory leak issue that accumulates with each client connection

## 2.6.4

> This release contains important fixes and we strongly encourage everyone to upgrade.

- Security fix & behavior change: `tls.pinSHA256` now matches only the fingerprint of the leaf certificate, instead of any certificate in the chain. This change mitigates MITM risks in cases where `insecure=true` by preventing 1) user accidentally pinning a CA certificate, which would allow any certificate issued by that CA to be accepted, and 2) attacker constructing a forged certificate chain by combining their own leaf certificate with the user server's certificate.
- Fix tun mode UDP packet AF corruption
- Updated quic-go to v0.54.0

## 2.6.3

- Added mTLS support for client certificate authentication
- Fixed a memory leak issue in tun mode
- Fixed an issue where DNS resolution failed in tun mode on Linux systems using systemd-resolved
- Fixed a bug in the ACL cache that caused rules with different ports or protocols to be applied to irrelevant connections
- Removed the license-conflicted DoH library and replaced it with an in-house implementation
- Fixed a race condition in UDP session handling

## 2.6.2

- Updated quic-go to v0.52.0
  - ClientHello is now fragmented during TLS handshake, which can bypass some firewalls' SNI filtering.
- The `--qr` option in client mode is deprecated; use the `share` subcommand to generate links and QR codes instead.

## 2.6.1

- The server's direct outbound now supports TCP Fast Open
- Changed `LibVersion` to `Libraries` in the output of the `version` subcommand
- Added support to disable TLS verification (`insecure`) for the masquerade proxy website
- Fixed issues with tun not functioning on Linux when `ipv6.disable=1` is set
- Added support for `LoongArch64`
- Updated quic-go to version 0.49.0
- Made the username in `userpass` authentication case-insensitive

## 2.6.0

> This release contains important fixes and we strongly encourage everyone to upgrade.

- Fixed a bug where the client would freeze on startup if the port hopping range contained 65535
- Added a new `/dump/streams` endpoint to the traffic stats API for retrieving information on active QUIC streams
- Updated quic-go to v0.48.1
- The `version` subcommand now includes the toolchain & quic-go version information
- Added a new `share` subcommand to the client for generating sharing links & QR codes
- The server now validates the `masquerade.proxy.url` field to ensure it's a valid HTTP or HTTPS URL

## 2.5.2

- By default, the server now terminates the TLS handshake if the SNI sent by a client does not match the certificate. A new `sniGuard` option has been added to the `tls` section to control this behavior
- Fixed the issue where sniffing could not recognize fragmented QUIC packets
- Updated quic-go to v0.47.0

## 2.5.1

- Fixed a bug in HTTP sniffing that caused all connections to non-standard ports (non-80) to fail
- Fixed a bug in the client where the authentication password was not escaped when parsing sharing links
- Updated quic-go to v0.46.0

## 2.5.0

- Added support for ACME DNS challenge, including several common providers such as Cloudflare, GoDaddy, and Name.com
- Added server-side protocol sniffing, supporting HTTP, TLS (HTTPS), and QUIC (HTTP/3)
- Fixed the issue with inaccurate unit conversion in the speed test command (1024 -> 1000)

## 2.4.5

- Fixed some logic issues in BBR, and added `HYSTERIA_BBR_DEBUG` environment variable for printing debug information
- Fixed compatibility issues of the HTTP proxy with certain programs
- Updated quic-go to v0.44.0

## 2.4.4

> This release contains important fixes and we strongly encourage everyone to upgrade.

- Fixed a memory leak in quic-go between 2.4.2 and 2.4.3
- Added a new GET `/online` endpoint to the traffic stats API for retrieving current online users and their connection counts
- The client now gracefully closes the QUIC connection when exiting

## 2.4.3

> This release contains important fixes and we strongly encourage everyone to upgrade.

- Fixed a bug introduced in the previous version that caused UDP forwarding to not work properly

## 2.4.2

- Small tweaks to Brutal congestion control to improve performance at high speeds
- When using a local certificate, the server now checks if the files can be accessed on startup. This ensures that access problems are detected immediately, rather than when accepting client connections.
- Updated quic-go to v0.43.0

## 2.4.1

- The client now supports listening to both HTTP and SOCKS5 on a single port by making their `listen` addresses the same
- The client has added a new `sockopts` section to `quic` which allows the user to specify the bind interface, fwmark and FD control socket path for outbound QUIC connections. This is a feature mainly for Android app development.

## 2.4.0

- Added TUN mode to client (supports Windows, Linux & macOS)
- ACL now supports matching port ranges (e.g. `reject(all, udp/40000-50000)`)
- Added a `listenHost` field to the server ACME config to allow specifying the listening address for receiving validation requests
- Updated quic-go to v0.42.0
- Lowered the log level for proxied connection errors from error to warning

## 2.3.0

- Added a built-in speed test subcommand for client & its server-side support
- Automatically try to re-download GeoIP/GeoSite DB files if they fail to load
- Better SOCKS5 outbound error messages
- Fixed a bug where the dual stack listen address was actually only listening for IPv6 on FreeBSD

## 2.2.4

> This release contains important fixes and we strongly encourage everyone to upgrade.

- **[Important]** Fixed a bug where a connection timeout would block other connections from being established
- Updated quic-go to v0.41.0

## 2.2.3

- Fixed a bug where using an IPv4/IPv6 specific listening address like `0.0.0.0:443` or `[::]:443` would still result in listening on both IPv4/IPv6
- Delay server address DNS resolution until connection attempt when lazy mode is enabled
- Local TLS certificates are now read every time a TLS handshake takes place, allowing users to update files without restarting the server

## 2.2.2

- Fixed a bug introduced in the previous version that broke the automatic reconnection of the client
- Added `suffix:` support to ACL for matching a domain and all its subdomains (e.g. `reject(suffix:baidu.com)`)

## 2.2.1

- Added GeoIP & GeoSite auto update (`geoUpdateInterval` field under ACL, default is 1 week)
- Client now shows handshake information after connecting to the server, currently includes UDP forwarding availability & tx rate
- Changed the basis for bandwidth conversion (Kbps/Mbps/Gbps/Tbps) from 1024 to 1000
- Added RISC-V (riscv64) support
- Updated quic-go to v0.40.0

## 2.2.0

- Added GeoSite support to ACL (both GeoIP and GeoSite now use the v2ray "dat" format database)
- Added support for non-English domains (IDN) to ACL (e.g. `v6_only(战狼*.中国)`)
- Added WebSocket support to masquerade proxy mode
- Added secret-based authentication to Traffic Stats API
- Fixed compatibility issues on certain Linux systems

## 2.1.1

> This release contains important fixes and we strongly encourage everyone to upgrade.

- Fixed a bug where a specially crafted UDP message packet could cause the server to crash
- Fixed compatibility issues on FreeBSD
- Windows users can now launch directly by double-clicking the exe file

## 2.1.0

- Fixed a memory leak in BBR
- Minor tweaks to Brutal congestion control
- Added string mode to masquerade
- Added HTTP/HTTPS proxy outbound

## 2.0.4

- Optimized and fixed some issues in Brutal CC
- Fixed problem where BBR could freeze the connection and cause CPU usage to spike under certain conditions
- Fixed two race condition issues
- Added `HYSTERIA_BRUTAL_DEBUG` environment variable. When enabled, it prints information like current RTT, packet loss, MTU, etc.

## 2.0.3

> This release contains important fixes and we strongly encourage everyone to upgrade.

- **[Important]** Fixed the problem where when using BBR (either the client doesn't set bandwidth or the server has `ignoreClientBandwidth` enabled), due to a bug in the BBR implementation, it could not accurately determine the bandwidth and send packets much faster than the limit.
- Fixed the problem where ZeroSSL couldn't acquire certificates due to missing EAB.

## 2.0.2

- Fixed connection issues on some devices due to lack of GSO support
- Added HTTP/HTTPS (TCP) masquerade servers
- Added Android builds

## 2.0.1

- Added TCP redirect mode
- Log HTTP requests handled by masquerade (debug level)
- Added environment variable `HYSTERIA_ACME_DIR` to control ACME data directory location

## 2.0.0

This is the first stable release of Hysteria 2. It's almost a complete rewrite of the original Hysteria, with a new protocol, new features, and various improvements.
