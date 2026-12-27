---
title: "Networking Glossary (VPNs, Transparent Proxy & Policy Routing)"
category: foundations
tags: [glossary, networking, tproxy, fwmark, pbr, rp-filter, tailscale, derp, nftables]
symptoms:
  - "Unfamiliar networking terms (tproxy, fwmark, prerouting, rp_filter, DERP)"
  - "Difference between redirect mode and tproxy mode"
  - "Difference between nft_tproxy and xt_TPROXY"
---

# Networking Glossary (VPNs, Transparent Proxy & Policy Routing)

Plain-English definitions for the Linux, MikroTik, V2rayA, and Tailscale terms used across this repository.

## Core Proxy & Kernel Terms

### `tproxy` vs. `nft_tproxy` vs. `xt_TPROXY`

- **Transparent proxy (`tproxy`)**: Intercepts packets inside the Linux kernel automatically—apps do not need `HTTP_PROXY` settings.
  - **`redirect` mode**: Rewrites the destination IP/port of TCP packets to a local port (simple NAT, **TCP only**).
  - **`tproxy` mode**: Hands packets to a local proxy socket **without rewriting destination IP/port**, enabling **both TCP and UDP** (QUIC/HTTP3, VoIP, gaming).
- **`nft_tproxy` vs. `xt_TPROXY`**: Both are Linux kernel modules that implement `tproxy` for different firewall engines:
  - **`nft_tproxy`** → newer **`nftables`** engine (used by modern Linux distros and V2rayA).
  - **`xt_TPROXY`** → older **`iptables`** engine.

### `prerouting`

The first of the 5 netfilter checkpoints (*hooks*) a packet passes through on Linux/MikroTik:

| Hook | When It Fires |
| :--- | :--- |
| **`prerouting`** | Right as a packet arrives, **before** routing decides where it goes. Best place to mark packets or redirect forwarded traffic. |
| `input` | Packet is destined for a process on this machine. |
| `forward` | Packet is passing through this machine to another host. |
| `output` | Packet was created by a process on this machine. |
| `postrouting` | Right before a packet leaves the network card (used for SNAT/masquerade). |

### `fwmark`

An invisible **in-memory integer tag** (never sent over the wire) stamped onto a packet by `nftables`/`iptables` (Linux) so later rules—especially `ip rule`—can recognize it. MikroTik RouterOS uses the same idea with `connection-mark` and `routing-mark`.

### Policy Routing (PBR)

- **Normal routing** checks only the **destination IP** and uses one routing table.
- **Policy-Based Routing (PBR)** routes based on extra criteria: source IP, port, interface, or a `fwmark`/`routing-mark` (e.g., *"Send `192.168.88.50` to the V2rayA side-router instead of the main ISP WAN"*).

### `ip rule`

Linux's priority list that chooses **which routing table** to consult for a packet. Example: *"If a packet carries `fwmark 0x1`, skip `main` and look up table `100`."*

### `local` Table

Linux keeps several built-in routing tables:
- **`main`**: normal routes (LAN subnets, default gateway).
- **`local`**: highest-priority table owned by the kernel for addresses belonging to **this machine** (`127.0.0.1`, local LAN IPs, broadcast). Inspect it with `ip route show table local`.

In `tproxy` mode, V2rayA uses a **separate custom routing table** (pointed to by `ip rule` for `fwmark`ed packets) containing one special local-type route: `local 0.0.0.0/0 dev lo`.

### `local 0.0.0.0/0 dev lo`

Token-by-token breakdown:
- **`local`**: route type telling the kernel *"deliver this packet to a socket on this host instead of forwarding it."*
- **`0.0.0.0/0`**: matches **every** IPv4 destination address.
- **`dev lo`**: send via the **loopback** interface (`lo`), where Xray/V2rayA listens on an `IP_TRANSPARENT` socket.

Together, this delivers a packet addressed to a remote IP (e.g., `1.1.1.1:443`) straight to the local proxy process without rewriting its destination IP.

### `inet v2raya`

In `nftables`, rules live in named tables with an address family:
- **`inet`**: handles **both IPv4 and IPv6** in a single table (`ip` = IPv4 only, `ip6` = IPv6 only).
- **`v2raya`**: V2rayA's table name (keeps rules isolated from Docker/Tailscale), containing chains such as `tp_pre`, `tp_out`, `tp_rule`, and `dns_redirect`.

### `modprobe`

The Linux command to load, inspect, or check kernel modules (drivers built as `.ko` files). Running `modprobe -n --show-depends nft_tproxy` does a dry-run (`-n`) showing whether `nft_tproxy` and its dependencies are installed—without loading or modifying anything.

### `rp_filter`

*Reverse Path Filter* — Linux's anti-spoofing check asking: *"Would I send replies to this packet's source IP back out the same interface it arrived on?"*
- **`0`** = off (no check)
- **`1`** = strict (drops packets if the return path uses a different interface—frequently breaks side-routers and `tproxy`)
- **`2`** = loose (allows the packet if *any* valid return route exists—safe for side-routers and `tproxy`)

## VPN & Tailscale Terms

- **`STUN`** (*Session Traversal Utilities for NAT*): UDP helper that tells peers behind home routers their public IP/port so Tailscale can establish a direct peer-to-peer WireGuard tunnel.
- **`DERP`** (*Designated Encrypted Relay for Packets*): Tailscale's HTTPS/TCP `443` fallback relays when direct UDP fails. Tailscale Funnel also relies on DERP ingress.
- **Port `:41641`**: Default **UDP port** used by Tailscale's WireGuard engine for direct peer-to-peer tunnels. Excluding `tailscale*` in V2rayA prevents `tproxy` from hijacking it.
- **`TUN` interface (`tailscale0`, `wg0`, `tun0`)**: Virtual Layer-3 (IP) network card managed by VPN software. Apps write plain IP packets to it; the VPN encrypts and sends them over the physical NIC.

## Routing, NAT & Firewall Essentials

| Term | Plain-English Meaning |
| :--- | :--- |
| **NAT / SNAT / DNAT / Masquerade** | **NAT** rewrites packet IPs. **SNAT** changes the *source* IP (**Masquerade** is automatic SNAT for dynamic IPs). **DNAT** changes the *destination* IP (port forwarding / `redirect` mode). |
| **`conntrack`** | *Connection Tracking* — tracks active flows so replies are allowed back. Breaks when packets leave and return via different paths. |
| **Asymmetric Routing** | Request goes `Client → Router → Side-router`, reply goes `Side-router → Client`. Router's `conntrack` never sees the reply and drops subsequent packets. |
| **`SNI`** (*Server Name Indication*) | Unencrypted hostname sent at the start of a TLS handshake. Proxies sniff SNI to apply domain-based routing rules. |
| **`RFC 1918` & `CGNAT`** | Non-public IP ranges: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` (LANs), and `100.64.0.0/10` (used by Tailscale). Always bypass proxies for these. |
| **FastTrack (MikroTik)** | RouterOS shortcut that skips firewall/mangle CPU processing for established flows. Restrict with `connection-mark=no-mark` so PBR marks are not ignored. |
