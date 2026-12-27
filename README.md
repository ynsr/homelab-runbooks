# Homelab Runbooks

Technical runbooks and troubleshooting notes for Linux SBCs, MikroTik/RouterOS Policy-Based Routing (PBR), V2rayA transparent proxies, and Tailscale.

## Contents

### Foundations
- [Networking Glossary (VPNs, Transparent Proxy & Policy Routing)](docs/00-networking-glossary.md)

### Networking & Routing (`docs/networking/`)
- [Using V2rayA as a MikroTik / RouterOS Upstream Gateway](docs/networking/mikrotik-v2raya-gateway.md)
- [RouterOS 7.24 PBR Example: Same-Subnet Side-Router](docs/networking/routeros-pbr-example.md)
- [Why V2rayA Local DNS Fails to Resolve `*.ts.net`](docs/networking/v2raya-dns-and-tailscale.md)
- [Debugging Tailscale Funnel with V2rayA Transparent Proxy](docs/networking/tailscale-funnel-debugging.md)
- [Desktop Browser Proxy Lockout & Port Migration](docs/networking/desktop-browser-proxy-recovery.md)

### Proxy & Tunneling (`docs/proxy/`)
- [V2rayA `tproxy` Mode for UDP & QUIC Forwarding](docs/proxy/v2raya-tproxy-and-udp.md)
- [V2rayA Core, DNS Module & DPI Troubleshooting](docs/proxy/v2raya-core-dns-and-dpi-troubleshooting.md)
- [NanoPi R6S (Armbian) Proxy Client Comparison & Safety Limits](docs/proxy/nanopi-r6s-proxy-client-comparison.md)

### Linux & SBC Operations (`docs/linux-sbc/`)
- [SBC Boot Hang, USB3 Storage Stability, and SSH Recovery](docs/linux-sbc/sbc-boot-hang-usb-storage-and-ssh-recovery.md)

## Quick Symptom Lookup

| Symptom | Document |
| :--- | :--- |
| Unfamiliar networking terms (`tproxy`, `fwmark`, `rp_filter`, `DERP`, etc.) | [00-networking-glossary.md](docs/00-networking-glossary.md) |
| Planning a MikroTik side-router using V2rayA | [mikrotik-v2raya-gateway.md](docs/networking/mikrotik-v2raya-gateway.md) |
| Copy-pasteable RouterOS 7.24 PBR config (same subnet + failover) | [routeros-pbr-example.md](docs/networking/routeros-pbr-example.md) |
| UDP / QUIC / HTTP3 forwarding with V2rayA `tproxy` | [v2raya-tproxy-and-udp.md](docs/proxy/v2raya-tproxy-and-udp.md) |
| `*.ts.net` fails DNS lookup or returns ~5s `unexpected eof` locally | [v2raya-dns-and-tailscale.md](docs/networking/v2raya-dns-and-tailscale.md) |
| `/etc/resolv.conf` overwritten (`dns-fight`) | [v2raya-dns-and-tailscale.md](docs/networking/v2raya-dns-and-tailscale.md) |
| Remote `DEADLINE_EXCEEDED` / `CONNECTION_CLOSED` on Funnel | [tailscale-funnel-debugging.md](docs/networking/tailscale-funnel-debugging.md) |
| `open-conn-track: timeout (... => 127.0.0.1:52345)` or `ts-input` drops | [tailscale-funnel-debugging.md](docs/networking/tailscale-funnel-debugging.md) |
| Browser hangs on `http://localhost:2017/` after leaving `v2rayN` | [desktop-browser-proxy-recovery.md](docs/networking/desktop-browser-proxy-recovery.md) |
| Moving local proxy ports (e.g., `20172` ↔ `10808`) | [desktop-browser-proxy-recovery.md](docs/networking/desktop-browser-proxy-recovery.md) |
| `v2raya_core` exit 23 (`vless without TLS or other encryption is prohibited`) | [v2raya-core-dns-and-dpi-troubleshooting.md](docs/proxy/v2raya-core-dns-and-dpi-troubleshooting.md) |
| `Core version mismatch` / `127.2.0.17:53: connection refused` with `V2RAYA_V2RAY_BIN` | [v2raya-core-dns-and-dpi-troubleshooting.md](docs/proxy/v2raya-core-dns-and-dpi-troubleshooting.md) |
| `via dispatcher: io: read/write on closed pipe` / DoH `SERVFAIL` (poisoned bootstrap) | [v2raya-core-dns-and-dpi-troubleshooting.md](docs/proxy/v2raya-core-dns-and-dpi-troubleshooting.md) |
| `connection reset by peer` / `first record does not look like a TLS handshake` (DPI) | [v2raya-core-dns-and-dpi-troubleshooting.md](docs/proxy/v2raya-core-dns-and-dpi-troubleshooting.md) |
| Choosing a proxy client (`v2rayA` vs `mihomo` vs `sing-box` vs `dae` vs PassWall) or preventing ARM CPU stalls | [nanopi-r6s-proxy-client-comparison.md](docs/proxy/nanopi-r6s-proxy-client-comparison.md) |
| Ping works, ports `111`/`5355` open, SSH (`22`) refused (`local-fs.target` hang) | [sbc-boot-hang-usb-storage-and-ssh-recovery.md](docs/linux-sbc/sbc-boot-hang-usb-storage-and-ssh-recovery.md) |
| Tiny unreadable console font on a 4K HDMI monitor | [sbc-boot-hang-usb-storage-and-ssh-recovery.md](docs/linux-sbc/sbc-boot-hang-usb-storage-and-ssh-recovery.md) |
| Direct Ethernet SSH without a router (IPv6 link-local `fe80::...%<iface>`) | [sbc-boot-hang-usb-storage-and-ssh-recovery.md](docs/linux-sbc/sbc-boot-hang-usb-storage-and-ssh-recovery.md) |
| USB3 SSD intermittent disconnects (`usbcore.autosuspend=-1`, shared hub power dips) | [sbc-boot-hang-usb-storage-and-ssh-recovery.md](docs/linux-sbc/sbc-boot-hang-usb-storage-and-ssh-recovery.md) |
| `PasswordAuthentication no` in `sshd_config.d/` ignored | [sbc-boot-hang-usb-storage-and-ssh-recovery.md](docs/linux-sbc/sbc-boot-hang-usb-storage-and-ssh-recovery.md) |

## License

[MIT](LICENSE)
