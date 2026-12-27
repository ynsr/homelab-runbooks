---
title: "NanoPi R6S (Armbian) Proxy Client Comparison & Safety Limits"
category: proxy
tags: [nanopi-r6s, armbian, proxy, v2raya, mihomo, sing-box, dae, passwall, tproxy, tun]
symptoms:
  - "Choosing a proxy client (v2rayA vs mihomo vs sing-box vs dae vs PassWall)"
  - "Comparing tproxy vs tun for split routing on ARM64"
  - "Preventing ARM CPU stalls on NanoPi R6S"
---

# NanoPi R6S (Armbian) Proxy Client Comparison & Safety Limits

Decision notes for running a single headless proxy client on a **NanoPi R6S** as a MikroTik Policy-Based Routing (PBR) side-router.

- **Target OS:** `Armbian_26.8.1_Nanopi-r6s_trixie_vendor_6.1.115-omv_minimal` (Debian Trixie, Rockchip vendor kernel `6.1.115`)
- **Hardware:** RK3588S (8-core ARM64), 8 GB RAM
- **Requirement:** Split routing — private and domestic traffic (DNS, UDP, HTTP, and other protocols) bypass the VPN; everything else goes through the proxy.

---

## 1. `tproxy` vs `tun` for Split Routing

**Recommendation: `tproxy`**

| Mode | How split routing works | Tradeoffs |
| :--- | :--- | :--- |
| **`tproxy` (Recommended)** | `nftables`/`iptables` bypasses private and domestic IPs **in the kernel** before traffic reaches the proxy; only non-domestic TCP/UDP hits the proxy socket. | Wire-speed domestic/private traffic, lower CPU, and domestic traffic keeps working even if the proxy crashes. Matches MikroTik PBR cleanly. |
| **`tun`** | Virtual NIC captures **all** routed traffic into userspace first, then the proxy decides direct vs proxy. | Simpler firewall rules, but higher CPU/latency; if the proxy stalls, domestic traffic stalls with it. |

---

## 2. Single-App Proxy Client Comparison

### Armbian / Debian Options (NanoPi R6S)

| Client | Core | Split-Routing Approach | Pros | Cons / Risks |
| :--- | :--- | :--- | :--- | :--- |
| **`v2rayA` (pinned pre-`2.5.18`)** | `v2raya_core` | `tproxy` + `dns_module` | Easiest Web UI for `vless://` links; supports legacy plain VLESS when pinned pre-`xray 26.10.31`. | Must hold package version (`apt-mark hold`); `v2raya_core` version-lock; no native TLS `fragment` UI. |
| **`v2rayA` (latest) + TLS/Reality** | `v2raya_core` | `tproxy` + `dns_module` | Single app, stays up to date, better DPI resistance. | Requires server-side TLS/Reality/VLESS encryption; plain VLESS nodes exit 23. |
| **`mihomo` + MetacubeXD** | `mihomo` (Clash Meta) | `nftables` `tproxy` + `.mrs` rule-sets | Single lightweight headless binary; native TLS `fragment`; clean DNS routing (`nameserver-policy`, `redir-host`); Web UI for switching nodes. | YAML config curve; no built-in "paste `vless://` link" UI; slightly behind bleeding-edge `xray`-only transports. |
| **`sing-box`** | `sing-box` | Native `tproxy`/`tun` + rule-sets | Modern, fast, multi-protocol, clean routing/DNS model. | JSON config; needs an external dashboard or CLI for management. |
| **`dae` / `daed`** | `dae` (eBPF) | **In-kernel eBPF** split routing & sniffing | Lowest CPU/latency of all options; supports VLESS/VMess/Trojan/SS. | Requires kernel BTF (`CONFIG_DEBUG_INFO_BTF=y`) — Rockchip vendor `6.1.115` kernels may lack it. Verify with `ls /sys/kernel/btf/vmlinux` before choosing. |

### OpenWrt / FriendlyWrt Reference (for comparison)

| Client | Core | Split-Routing Approach | Tradeoffs |
| :--- | :--- | :--- | :--- |
| **PassWall v1** | Xray / sing-box | Kernel `nftables`/`ipset` + `chinadns-ng` bypasses domestic traffic before core | Lighter than v2 and strong for split routing; dense LuCI UI. |
| **PassWall v2** | Xray / sing-box | Sends almost all traffic into Xray/sing-box internal router | Cleaner rule model, heavier on weak routers (all traffic enters userspace). |
| **HomeProxy** | `sing-box` | `sing-box` native `tproxy`/`tun` + rule-sets | Clean, modern, lightweight LuCI app; `sing-box` only (no Xray). |
| **Nikki** (or OpenClash) | `mihomo` | `nftables` `tproxy`/`tun` + `.mrs` rule-sets | `Nikki` is the cleaner modern `nftables` replacement for OpenClash; uses Clash YAML. |

### Why NOT `v2rayA` → `V2rayN` Chaining on a Router

Chaining `v2rayA` to `V2rayN` (`http://127.0.0.1:10808`) works as a temporary **laptop** workaround to keep unencrypted VLESS profiles working alongside `v2rayA`'s transparent proxy. It is a poor fit for a headless router: GUI dependency, double loopback/proxy hop, two processes to supervise, and two layers where DNS or routing can fail.

---

## 3. Preventing `xray-core` High-CPU / Router Stalls

Common causes of CPU spikes and router freezes on ARM boards:
- **Busy-spin / connection-churn loops:** Heavy DPI resets, UDP NAT timeouts, or a missing `fwmark`/`so_mark` bypass causing a `tproxy` loop.
- **Go GC thrashing on low RAM:** Loading full `geosite.dat` + `geoip.dat` + regex rules on 128–512 MB routers forces constant garbage collection. *(Much less likely on the 8 GB NanoPi R6S, though a routing loop or core bug can still peg a core.)*

### Systemd Safety Limits

Apply to whichever proxy service you run (`/etc/systemd/system/<service>.service.d/limits.conf` — works for `v2raya`, `xray`, `mihomo`, or `sing-box`) so a runaway core can never freeze SSH or the router:

```ini
[Service]
Environment="GOMEMLIMIT=512MiB"
MemoryMax=768M
CPUQuota=200%
Restart=on-failure
RestartSec=3s
```

Apply and verify:
```bash
sudo systemctl daemon-reload && sudo systemctl restart <service>
systemctl show <service> -p Environment -p MemoryMax -p CPUQuotaPerSecUSec
```

---

## 4. Reference Starter: Minimal `mihomo` `tproxy` Config

Kept as a reference option when comparing Armbian clients:

```yaml
mode: rule
allow-lan: true
tproxy-port: 7893
routing-mark: 255
external-controller: 0.0.0.0:9090

dns:
  enable: true
  listen: 0.0.0.0:1053
  enhanced-mode: redir-host          # safer than fake-ip with Tailscale (*.ts.net)
  default-nameserver: [217.218.155.155]
  nameserver:
    - https://1.1.1.1/dns-query#PROXY
    - https://8.8.8.8/dns-query#PROXY
  nameserver-policy:
    "+.ir": [217.218.155.155]
    "+.ts.net": [100.100.100.100]

proxies:
  - name: "node-1"
    type: vless
    server: "<server-ip-or-host>"
    port: 2053
    uuid: "<your-uuid>"
    tls: true
    servername: "<your-sni>"
    network: ws
    ws-opts:
      path: "/"
      headers: { Host: "<your-sni>" }

proxy-groups:
  - name: "PROXY"
    type: select
    proxies: ["node-1", "DIRECT"]

rules:
  - IP-CIDR,127.0.0.0/8,DIRECT,no-resolve
  - IP-CIDR,10.0.0.0/8,DIRECT,no-resolve
  - IP-CIDR,172.16.0.0/12,DIRECT,no-resolve
  - IP-CIDR,192.168.0.0/16,DIRECT,no-resolve
  - IP-CIDR,100.64.0.0/10,DIRECT,no-resolve   # Tailscale CGNAT
  - DOMAIN-SUFFIX,ir,DIRECT
  - GEOIP,IR,DIRECT
  - MATCH,PROXY
```
