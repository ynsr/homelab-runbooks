# V2rayA, MikroTik/RouterOS & Tailscale Guide

Technical notes on running V2rayA transparent proxy alongside MikroTik/RouterOS Policy-Based Routing (PBR) and Tailscale Funnel on Linux.

## Contents

- [00 — Networking Glossary (VPNs, Transparent Proxy & Policy Routing)](docs/00-networking-glossary.md)
- [01 — Using V2rayA as a MikroTik / RouterOS Upstream Gateway](docs/01-mikrotik-v2raya-gateway.md)
- [02 — Why V2rayA Local DNS Fails to Resolve `*.ts.net`](docs/02-v2raya-dns-and-tailscale.md)
- [03 — Debugging Tailscale Funnel with V2rayA Transparent Proxy](docs/03-tailscale-funnel-debugging.md)
- [04 — Desktop Browser Proxy Lockout & Port Migration](docs/04-desktop-browser-proxy-recovery.md)
- [05 — RouterOS 7.24 PBR Example: NanoPi R6S Same-Subnet Side-Router](docs/05-routeros-pbr-example.md)
- [06 — V2rayA `tproxy` Mode for UDP & QUIC Forwarding](docs/06-v2raya-tproxy-and-udp.md)
- [07 — V2rayA Core, DNS Module & DPI Troubleshooting](docs/07-v2raya-core-dns-and-dpi-troubleshooting.md)

## Quick Symptom Lookup

| Symptom | Document |
| :--- | :--- |
| Unfamiliar networking terms (`tproxy`, `fwmark`, `rp_filter`, `DERP`, etc.) | [00-networking-glossary.md](docs/00-networking-glossary.md) |
| Planning a MikroTik side-router using V2rayA | [01-mikrotik-v2raya-gateway.md](docs/01-mikrotik-v2raya-gateway.md) |
| Copy-pasteable RouterOS 7.24 PBR config (same subnet + failover) | [05-routeros-pbr-example.md](docs/05-routeros-pbr-example.md) |
| UDP / QUIC / HTTP3 forwarding with V2rayA `tproxy` | [06-v2raya-tproxy-and-udp.md](docs/06-v2raya-tproxy-and-udp.md) |
| `*.ts.net` fails DNS lookup or returns ~5s `unexpected eof` locally | [02-v2raya-dns-and-tailscale.md](docs/02-v2raya-dns-and-tailscale.md) |
| `/etc/resolv.conf` overwritten (`dns-fight`) | [02-v2raya-dns-and-tailscale.md](02-v2raya-dns-and-tailscale.md) |
| Remote `DEADLINE_EXCEEDED` / `CONNECTION_CLOSED` on Funnel | [03-tailscale-funnel-debugging.md](docs/03-tailscale-funnel-debugging.md) |
| `open-conn-track: timeout (... => 127.0.0.1:52345)` or `ts-input` drops | [03-tailscale-funnel-debugging.md](docs/03-tailscale-funnel-debugging.md) |
| Browser hangs on `http://localhost:2017/` after leaving `v2rayN` | [04-desktop-browser-proxy-recovery.md](docs/04-desktop-browser-proxy-recovery.md) |
| Moving local proxy ports (e.g., `20172` ↔ `10808`) | [04-desktop-browser-proxy-recovery.md](docs/04-desktop-browser-proxy-recovery.md) |
| `v2raya_core` exit 23 (`vless without TLS or other encryption is prohibited`) | [07-v2raya-core-dns-and-dpi-troubleshooting.md](docs/07-v2raya-core-dns-and-dpi-troubleshooting.md) |
| `Core version mismatch` / `127.2.0.17:53: connection refused` with `V2RAYA_V2RAY_BIN` | [07-v2raya-core-dns-and-dpi-troubleshooting.md](docs/07-v2raya-core-dns-and-dpi-troubleshooting.md) |
| `via dispatcher: io: read/write on closed pipe` / DoH `SERVFAIL` (poisoned bootstrap) | [07-v2raya-core-dns-and-dpi-troubleshooting.md](docs/07-v2raya-core-dns-and-dpi-troubleshooting.md) |
| `connection reset by peer` / `first record does not look like a TLS handshake` (DPI) | [07-v2raya-core-dns-and-dpi-troubleshooting.md](docs/07-v2raya-core-dns-and-dpi-troubleshooting.md) |

## License

[MIT](LICENSE)
