---
title: "Debugging Tailscale Funnel with V2rayA Transparent Proxy"
category: networking
tags: [tailscale, funnel, v2raya, derp, nftables, debugging, proxy]
symptoms:
  - "Remote DEADLINE_EXCEEDED / CONNECTION_CLOSED on Tailscale Funnel"
  - "open-conn-track: timeout (... => 127.0.0.1:52345) or ts-input drops"
  - "tailscaled reports Online: false behind stale proxy port"
---

# Debugging Tailscale Funnel with V2rayA Transparent Proxy

Isolate failures **bottom-up**: local service → local Tailscale Serve → `tailscaled` DERP/proxy → V2rayA `nftables`/DNS.

## 4-Layer Diagnostic Ladder

```bash
# Layer 1: Local service (bypass all proxies)
curl -sS --noproxy '*' http://127.0.0.1:<port>/health
systemctl --user status <service> --no-pager

# Layer 2: Local Tailscale Serve TLS + reverse proxy (targets local <ts-ip>)
curl -sS --noproxy '*' --resolve <host>.ts.net:443:<ts-ip> https://<host>.ts.net/health

# Layer 3: tailscaled online state, DERP relay, and ingress metrics
tailscale status --json | jq '{Online: .Self.Online, Relay: .Self.Relay, Health: .Health}'
tailscale debug metrics | grep -E 'derp_client_recv_keepalive|magicsock_recv_data_derp'

# Layer 4: Listening proxy ports vs. tailscaled systemd drop-in
sudo ss -tlnp | grep -E ':(10808|2017|20172|52345)\b'
cat /etc/systemd/system/tailscaled.service.d/proxy.conf
```

If Layers 1–2 return `200 OK` while Layer 3 reports `Online: false`, update the stale proxy port in `/etc/systemd/system/tailscaled.service.d/proxy.conf`, then reload and restart:

```bash
sudo systemctl daemon-reload && sudo systemctl restart tailscaled
```

## Common V2rayA + Tailscale Symptoms

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| Remote `DEADLINE_EXCEEDED` / `CONNECTION_CLOSED` | `tailscaled` proxy port mismatch or V2rayA `tp_rule` hijack | Check Layers 3–4 and interface exclusions |
| `open-conn-track: timeout (... => 127.0.0.1:52345)` | `tailscale*` traffic redirected into V2rayA | Exclude `tailscale*` in V2rayA Web UI |
| Drops in `ts-input` (`100.64.0.0/10` not via `tailscale0`) | Redirected Tailscale traffic returns off-interface | Exclude `tailscale*` in V2rayA Web UI |
| `/etc/resolv.conf overwritten` / `dns-fight` | V2rayA DNS vs. MagicDNS | See [v2raya-dns-and-tailscale.md](v2raya-dns-and-tailscale.md) |

## Persisting Interface Exclusions

Do **not** edit `nft` or `iptables` chains directly—V2rayA rewrites them on restart/reload.

Configure exclusions in the **V2rayA Web UI** instead:
- **Exclude**: `tailscale*`, `wg*`, and VPN tunnel interfaces (e.g., `tun*`).
- **Optional**: `docker0`, `br-*`.
- **Never exclude**: physical uplinks (`wlp*`, `enp*`).

Verify the generated rules:

```bash
sudo nft list chain inet v2raya tp_rule
```

Confirm `iifname "tailscale*" return` and `oifname "tailscale*" return` appear before `redirect to :52345` (`:52345` is V2rayA's default `redirect`-mode port; it may differ if customized or using `tproxy`).
