---
title: "Using V2rayA as a MikroTik / RouterOS Upstream Gateway"
category: networking
tags: [mikrotik, routeros, v2raya, pbr, side-router, gateway, nftables]
symptoms:
  - "Planning a MikroTik side-router using V2rayA"
  - "LAN-wide DNS breakage when forwarding DNS to V2rayA"
  - "Choosing between dedicated SBC side-router, laptop, and RouterOS container"
---

# Using V2rayA as a MikroTik / RouterOS Upstream Gateway

A Linux host running V2rayA installs a `prerouting` netfilter hook (`chain tp_pre` in `table inet v2raya`), so it can operate as a transparent proxy side-router for a MikroTik / RouterOS network.

## Packet Flow

```mermaid
flowchart LR
    C["LAN Client"] --> M["MikroTik (mangle PBR)"]
    M -->|"gateway = v2raya-lan-ip"| R["Linux V2rayA Host (tp_pre)"]
    R --> W["Upstream Proxy / Direct WAN"]
```

For a copy-pasteable RouterOS 7.24 setup (same subnet with `srcnat` masquerade and Netwatch failover), see [routeros-pbr-example.md](routeros-pbr-example.md). For UDP/QUIC forwarding, see [v2raya-tproxy-and-udp.md](../proxy/v2raya-tproxy-and-udp.md).

## Deployment Options

| Approach | Pros | Cons / Risks |
| :--- | :--- | :--- |
| **Dedicated SBC / Linux side-router** *(Recommended)* | Always on; isolated from dev workstation; easy to place on its own VLAN/subnet | Extra device to power and maintain |
| **Dev laptop running V2rayA** | Zero extra hardware; fast for short-term testing | LAN drops when laptop sleeps, reboots, or changes Wi-Fi; exposes workstation |
| **RouterOS container (`sing-box` / `xray`)** | No external host or asymmetric routing | Constrained by router RAM/storage; harder to manage than V2rayA Web UI |

Use a dedicated, Ethernet-connected Linux box on its own VLAN/subnet for anything beyond short-term testing.

## Host & Router Prerequisites

### Linux V2rayA Host

1. Enable IPv4 forwarding:
   ```bash
   sudo sysctl -w net.ipv4.ip_forward=1
   # Persist via /etc/sysctl.d/99-ip-forward.conf
   ```
2. In the V2rayA Web UI, enable **Share in LAN / Transparent Proxy**.
3. Ensure firewall rules permit `FORWARD` traffic from the LAN subnet and apply `MASQUERADE` if required by your subnet design.
4. Restrict LAN access to the V2rayA Web UI (`:2017`), explicit proxy ports (`:10808` / `:20171`), and the transparent redirect port (`:52345`).

### MikroTik / RouterOS

1. Use Policy-Based Routing (PBR): match selected LAN clients or destination address-lists in `/ip firewall mangle` (`action=mark-routing`) and route them via a dedicated routing table whose gateway is `<v2raya-lan-ip>`.
2. **Exclude** `<v2raya-lan-ip>` (and upstream proxy server IPs) from the routing mark so V2rayA's own outbound connections bypass the PBR table.
3. Configure `check-gateway=ping` or Netwatch failover back to the primary WAN gateway so a host outage does not blackhole routed clients.

## Risks & Mitigations

| Risk | Impact | Mitigation |
| :--- | :--- | :--- |
| **Routing loops** | Instant total outage when V2rayA's own traffic loops back to `<v2raya-lan-ip>` until TTL expires | Exempt `<v2raya-lan-ip>` and upstream proxy server IPs in MikroTik mangle rules |
| **Asymmetric routing** | On a flat L2 subnet, packets go `client -> MikroTik -> V2rayA -> client`; MikroTik conntrack drops return traffic or sends ICMP redirects | Put the V2rayA host in a dedicated VLAN/subnet, or SNAT traffic directed to `<v2raya-lan-ip>` |
| **Single point of failure** | Laptop sleep, reboot, or V2rayA crash blackholes all PBR-routed clients | Run on a dedicated always-on host and configure `check-gateway=ping` / Netwatch failover |
| **UDP / QUIC / VPN breakage** | V2rayA `redirect` mode handles TCP (and port `53` DNS) only; UDP (QUIC/HTTP3, VoIP, gaming, WireGuard, Tailscale DERP/STUN) bypasses or breaks | Switch V2rayA to `tproxy` mode where kernel/routing support allows |
| **LAN-wide DNS breakage** | Forwarding LAN DNS to V2rayA `:52353` propagates any split-DNS or upstream resolver failure to every device | Validate upstream resolvers and keep internal/VPN domains off hijack paths (see [v2raya-dns-and-tailscale.md](v2raya-dns-and-tailscale.md)) |
| **Security exposure** | Exposing `:2017` and local proxy ports lets any LAN host reconfigure V2rayA or pivot through it | Firewall `:2017` and explicit proxy ports to admin/trusted IPs only |
