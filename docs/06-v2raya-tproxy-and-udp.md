# V2rayA `tproxy` Mode for UDP & QUIC Forwarding

V2rayA's default `redirect` mode handles TCP (plus port `53` DNS) only. On a side-router such as a NanoPi R6S, switching to `tproxy` mode lets V2rayA transparently proxy both TCP and UDP traffic (QUIC/HTTP3, VoIP, gaming, STUN).

## `redirect` vs. `tproxy`

| Capability | `redirect` Mode | `tproxy` Mode |
| :--- | :--- | :--- |
| TCP forwarding | Yes | Yes |
| UDP / QUIC / HTTP3 | No (bypasses or breaks) | Yes |
| Kernel / routing requirements | NAT `REDIRECT` only | `nft_tproxy` / `xt_TPROXY` + policy routing (`ip rule` + `lo` table) |
| Tailscale / WireGuard risk | Redirects TCP & DNS `:53` | Also intercepts UDP (e.g., WireGuard `:41641`, STUN/DERP) unless excluded |

## Packet Flow (`tproxy`)

```mermaid
flowchart TD
    A["Forwarded TCP/UDP packet on prerouting"] --> B["inet v2raya: match non-excluded traffic"]
    B --> C["tproxy to :PORT + set fwmark"]
    C --> D["ip rule matches fwmark -> lookup local table"]
    D --> E["local 0.0.0.0/0 dev lo"]
    E --> F["Xray / v2ray inbound (tproxy)"]
```

## NanoPi R6S Prerequisites

1. **Check kernel support for TPROXY:**
   ```bash
   modprobe -n --show-depends nft_tproxy
   lsmod | grep -i tproxy
   ```
   *(If `nft_tproxy` is unavailable, keep V2rayA in `redirect` mode or verify your Armbian/Debian kernel config.)*
2. **Ensure forwarding and loose reverse-path filtering are enabled** (`/etc/sysctl.d/99-v2raya-router.conf`):
   ```ini
   net.ipv4.ip_forward=1
   net.ipv4.conf.all.rp_filter=2
   net.ipv4.conf.default.rp_filter=2
   ```
   Apply with `sudo sysctl --system`.
3. **Exclude VPN / Tailscale interfaces BEFORE switching:**
   In the V2rayA Web UI, ensure `tailscale*`, `wg*`, and `tun*` are excluded. Because `tproxy` intercepts UDP, forgetting this breaks WireGuard UDP (`:41641`) and Tailscale STUN/DERP.
4. **Enable `tproxy` in V2rayA Web UI:**
   **Settings → Transparent Proxy → Implementation: `tproxy`** (instead of `redirect`), then save and restart the V2rayA core.

## Verification Commands

On the NanoPi R6S:

```bash
# 1. Confirm tproxy rules and fwmark exist in inet v2raya
sudo nft list table inet v2raya

# 2. Confirm policy routing delivers marked packets to lo
ip rule list
ip route show table local
```

From a LAN client routed through the R6S (see [05-routeros-pbr-example.md](05-routeros-pbr-example.md)):

```bash
# Test HTTP/3 (QUIC over UDP 443) if your curl supports --http3-only
curl --http3-only -sS -I https://cloudflare-quic.com | head -n 5

# Test UDP DNS reachability (if testing UDP 53 forwarding)
dig @1.1.1.1 +short example.com
```

If HTTP/3 times out while TCP HTTPS works, check that your upstream proxy node supports UDP forwarding (e.g., Xray/VLESS/Trojan UDP relay enabled) and that no firewall rule drops UDP `443`.
