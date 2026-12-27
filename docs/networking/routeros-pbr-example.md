---
title: "RouterOS 7.24 PBR Example: NanoPi R6S Same-Subnet Side-Router"
category: networking
tags: [mikrotik, routeros, pbr, nanopi-r6s, v2raya, srcnat, netwatch, failover]
symptoms:
  - "Copy-pasteable RouterOS 7.24 PBR config (same subnet + failover)"
  - "Asymmetric routing or conntrack drops with same-subnet side-router"
  - "Automatic failover when NanoPi R6S is detached"
---

# RouterOS 7.24 PBR Example: NanoPi R6S Same-Subnet Side-Router

Copy-pasteable MikroTik RouterOS 7.24 configuration for routing selected LAN clients through a NanoPi R6S running V2rayA on the **same L2 subnet** (`192.168.88.0/24`), without changing V2rayA's DNS settings and with automatic failover when the R6S is detached.

## Topology

```mermaid
flowchart LR
    C["LAN Client (192.168.88.50)"] --> M["MikroTik (192.168.88.1, bridge)"]
    M -->|"PBR + srcnat masquerade"| R["NanoPi R6S (192.168.88.110, V2rayA)"]
    R -->|"src=192.168.88.110 bypasses PBR"| M
    M --> W["WAN / Upstream VPS"]
```

## Design Goals & Tradeoffs

- **Same subnet without a VLAN:** Uses MikroTik `srcnat` masquerade + `send-redirects=no` so return traffic always passes back through MikroTik (prevents asymmetric routing and conntrack drops).
  - *Tradeoff:* V2rayA sees `192.168.88.1` as the client source IP instead of individual LAN client IPs. To see real client IPs in V2rayA logs later, move the R6S to a dedicated VLAN/subnet and remove the same-subnet masquerade rule.
- **V2rayA DNS left untouched:** MikroTik keeps handling LAN DNS normally; mangle rules exempt port `53` (UDP/TCP) so DNS never redirects to V2rayA `:52353`.
- **Safe while R6S is detached:** `check-gateway=ping` + Netwatch automatically disable the `mark-routing` rule when `192.168.88.110` is offline, falling back cleanly to the `main` WAN table.

## RouterOS 7.24 Configuration

### 1. Disable ICMP Redirects

```rsc
/ip/settings/set send-redirects=no
```

### 2. Create PBR Routing Table & Default Route

```rsc
/routing/table/add name=via-v2raya fib
/ip/route/add dst-address=0.0.0.0/0 gateway=192.168.88.110 routing-table=via-v2raya check-gateway=ping comment="V2rayA side-router (NanoPi R6S)"
```

### 3. Define Address Lists

Replace `<YOUR_VPS_IP>` with your upstream proxy server IP(s) and add your opted-in LAN hosts to `proxy-clients`:

```rsc
/ip/firewall/address-list
add list=local-bypass address=10.0.0.0/8
add list=local-bypass address=172.16.0.0/12
add list=local-bypass address=192.168.0.0/16
add list=local-bypass address=100.64.0.0/10
add list=proxy-clients address=192.168.88.50 comment="Example LAN client"
add list=proxy-servers address=<YOUR_VPS_IP> comment="Upstream proxy server"
```

### 4. Mangle Rules (Order Matters)

The loop-guard rules (`src-address=192.168.88.110`, `local-bypass`, `proxy-servers`) and DNS exemptions (`dst-port=53`) **must** appear before `mark-connection` and `mark-routing`:

```rsc
/ip/firewall/mangle
add chain=prerouting src-address=192.168.88.110 action=accept comment="Loop guard: never PBR side-router itself"
add chain=prerouting dst-address-list=local-bypass action=accept comment="Bypass LAN/RFC1918/CGNAT"
add chain=prerouting dst-address-list=proxy-servers action=accept comment="Loop guard: bypass upstream VPS"
add chain=prerouting protocol=udp dst-port=53 action=accept comment="Keep MikroTik DNS (do not send to V2rayA DNS)"
add chain=prerouting protocol=tcp dst-port=53 action=accept comment="Keep MikroTik DNS (TCP)"
add chain=prerouting in-interface=bridge src-address-list=proxy-clients dst-address-type=!local connection-state=new action=mark-connection new-connection-mark=to-v2raya passthrough=yes comment="Mark proxy-client connections"
add chain=prerouting in-interface=bridge connection-mark=to-v2raya action=mark-routing new-routing-mark=via-v2raya passthrough=no comment="Route marked connections to V2rayA"
```

### 5. FastTrack Compatibility (Required in RouterOS v7)

Default RouterOS firewall configs FastTrack established connections, which bypasses mangle/PBR routing marks. Restrict FastTrack to unmarked connections:

```rsc
/ip/firewall/filter/print where action=fasttrack-connection
/ip/firewall/filter/set [find action=fasttrack-connection] connection-mark=no-mark
```

### 6. Same-Subnet Asymmetric-Routing Fix (`srcnat` Masquerade)

```rsc
/ip/firewall/nat/add chain=srcnat out-interface=bridge connection-mark=to-v2raya action=masquerade comment="Fix same-subnet asymmetric routing to V2rayA"
```

### 7. Auto-Failover While R6S Is Detached (Netwatch)

Safe to apply while the R6S is disconnected—Netwatch keeps the `mark-routing` rule disabled until `192.168.88.110` replies to ICMP:

```rsc
/tool/netwatch/add host=192.168.88.110 type=icmp interval=10s timeout=2s \
  up-script="/ip/firewall/mangle/enable [find comment=\"Route marked connections to V2rayA\"]" \
  down-script="/ip/firewall/mangle/disable [find comment=\"Route marked connections to V2rayA\"]" \
  comment="Toggle V2rayA PBR when NanoPi R6S is online/offline"
```

## NanoPi R6S Linux Prerequisites

1. Configure static IP `192.168.88.110/24` with default gateway `192.168.88.1`.
2. Enable IPv4 forwarding and loose reverse-path filtering via `/etc/sysctl.d/99-v2raya-router.conf`:
   ```ini
   net.ipv4.ip_forward=1
   net.ipv4.conf.all.rp_filter=2
   net.ipv4.conf.default.rp_filter=2
   ```
   Apply immediately:
   ```bash
   sudo sysctl --system
   ```
3. In the V2rayA Web UI:
   - Enable **Share in LAN / Transparent Proxy**.
   - Leave DNS settings untouched.
   - Exclude `tailscale*`, `wg*`, and `tun*` interfaces if used on the R6S (see [tailscale-funnel-debugging.md](tailscale-funnel-debugging.md)).
   - For UDP/QUIC forwarding, see [v2raya-tproxy-and-udp.md](../proxy/v2raya-tproxy-and-udp.md).

## Bring-Up & Verification Checklist

Once the NanoPi R6S is reattached to the LAN:

1. From MikroTik:
   ```rsc
   /ping 192.168.88.110 count=3
   /tool/netwatch/print where host=192.168.88.110
   /ip/route/print where routing-table=via-v2raya
   ```
   Confirm Netwatch shows `status=up` and the `via-v2raya` route is active (`A`).
2. From one host listed in `proxy-clients`:
   ```bash
   curl -sS https://ifconfig.me
   traceroute -n -m 5 1.1.1.1
   ```
   Confirm egress IP matches your upstream proxy and hop 2 passes through `192.168.88.110`.
3. Confirm DNS still resolves LAN hosts and `*.ts.net` via MikroTik without touching V2rayA DNS.
4. Test failover: unplug or stop V2rayA on the R6S, wait ~10–15s, confirm Netwatch marks `down`, and confirm the client falls back to normal WAN.
