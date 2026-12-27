---
title: "Why V2rayA Local DNS Fails to Resolve *.ts.net"
category: networking
tags: [v2raya, dns, tailscale, magicdns, ts-net, resolv-conf, sni]
symptoms:
  - "*.ts.net fails DNS lookup or returns ~5s unexpected eof locally"
  - "/etc/resolv.conf overwritten (dns-fight)"
  - "TLS connect error unexpected eof while reading with curl --resolve"
---

# Why V2rayA Local DNS Fails to Resolve `*.ts.net`

V2rayA intercepts port `53` traffic (`chain dns_redirect` → `:52353`) and points `/etc/resolv.conf` at `127.2.0.17`. Under its default split-DNS configuration, `*.ts.net` lookups frequently fail or trigger misleading TLS errors locally.

## Root Causes

### 1. Split-DNS Upstream Mismatch

- V2rayA routes queries between a **direct/domestic** resolver (by default Chinese public resolvers such as `119.29.29.29` / `223.5.5.5`, or ISP DNS) and a **proxied** resolver.
- Because `*.ts.net` is absent from standard proxy/GFWList rules, V2rayA sends queries to the direct resolver, which may time out, return filtered/poisoned answers, or fail to resolve Tailscale's dynamic Funnel records.
- When **Prevent DNS Spoofing** (`FakeDNS` / `Forward`) is active, lookups can return unroutable synthetic IPs or fail on the proxy exit.

### 2. TLS SNI Sniffing + Hairpin Failure

Even if you bypass DNS with `curl --resolve <host>.ts.net:443:<ip>`, V2rayA/Xray's inbound domain sniffing (`sniffing: tls`) reads `<host>.ts.net` from the TLS ClientHello SNI and **re-resolves it internally**.

The result is a ~5-second false-negative via **both** transparent redirect and explicit `curl -x http://127.0.0.1:<port>`:

```text
HTTP/1.1 200 Connection established
curl: (35) TLS connect error: error:0A000126:SSL routines::unexpected eof while reading
```

## DNS Fight: V2rayA vs. Tailscale MagicDNS

V2rayA (`127.2.0.17`) and Tailscale MagicDNS (`100.100.100.100`) repeatedly overwrite `/etc/resolv.conf`, producing `dns-fight` health warnings in `tailscale status`.

Tailscale Funnel does **not** require MagicDNS. Disable it:

```bash
sudo tailscale set --accept-dns=false
```

## Distinguishing False-Negative Hairpins from Real Outages

Do not treat a local `curl` ~5s `unexpected eof` on `*.ts.net` as proof that Funnel is down. Verify externally:

```bash
# 1. Confirm public DNS resolves your Funnel hostname
curl -sS 'https://dns.google/resolve?name=<host>.ts.net&type=A'

# 2. Probe a nonexistent hostname in the same tailnet
#    Same ~5s unexpected eof confirms V2rayA hairpin/DNS behavior
curl -sS -x http://127.0.0.1:<port> --max-time 8 -i https://bogus.<tailnet>.ts.net/health
```

Confirm actual external ingress with a remote client or by diffing `tailscale debug metrics` (see [tailscale-funnel-debugging.md](tailscale-funnel-debugging.md)).

## Fixing `*.ts.net` Resolution in V2rayA

- In V2rayA Web UI → **Settings → Prevent DNS Spoofing**: replace default resolvers (`119.29.29.29` / `223.5.5.5`) with clean DNS/DoH resolvers (e.g., `1.1.1.1` / `8.8.8.8`).
- Or add an explicit RoutingA bypass rule using a clean direct resolver:
  ```text
  domain(suffix:ts.net)->direct
  ```
