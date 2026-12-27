---
title: "V2rayA Core, DNS Module & DPI Troubleshooting"
category: proxy
tags: [v2raya, xray-core, vless, dns, doh, dpi, tls, troubleshooting]
symptoms:
  - "v2raya_core exit 23 (vless without TLS or other encryption is prohibited)"
  - "Core version mismatch / 127.2.0.17:53: connection refused with V2RAYA_V2RAY_BIN"
  - "via dispatcher: io: read/write on closed pipe / DoH SERVFAIL"
  - "connection reset by peer / first record does not look like a TLS handshake (DPI)"
---

# V2rayA Core, DNS Module & DPI Troubleshooting

Common failure modes when running `v2rayA 2.5.18` (`v2raya_core` based on `xray-core 26.10.31`) behind ISP DPI and poisoned local DNS.

## 1. `v2raya_core` exits with status 23 (`vless without TLS or other encryption is prohibited`)

**Log:**
```text
Failed to start: main: failed to load config files: [/etc/v2raya/config.json]
  > infra/conf: failed to build outbound config with tag 『<tag>』
  > infra/conf: vless without TLS or other encryption is prohibited unless the server address is a private IP or domain
```

**Cause:**
`v2raya_core 2.5.18` bundles `xray-core 26.10.31`, which strictly rejects unencrypted VLESS (`encryption: "none"` with no TLS) targeting a public IP or domain. Older `xray-core` binaries (such as `26.6.1`) still allow it.

**Fixes:**
- **Server-side (best):** Enable TLS, Reality, or VLESS encryption on the server.
- **Client-side (full v2rayA + transparent DNS):** Downgrade `v2raya` and `v2raya_core` together to a pre-`26.10.31` release and hold the package (e.g., `sudo apt-mark hold v2raya`).
- **Temporary workaround:** Point `v2raya.service` at an older `xray` binary via `V2RAYA_V2RAY_BIN` (see section 2 for the `dns_module` caveat).

---

## 2. `Core version mismatch` & `127.2.0.17:53: connection refused` with `V2RAYA_V2RAY_BIN`

**Symptom:**
- Web UI shows: `core version mismatch: the core reports version "26.6.1" but v2rayA is "2.5.18"; v2rayA needs the v2raya_core binary of the same version, not xray-core or v2ray-core`.
- Proxy outbound works (`curl -I -x socks5h://127.0.0.1:20170 https://1.1.1.1` returns HTTP response).
- Local DNS fails: `dig @127.2.0.17 github.com` returns `connection refused`.

**Cause:**
`v2rayA 2.5.18` serves `127.2.0.17:53` through `v2raya_core`'s custom `dns_module`. Standard `xray` lacks `dns_module`, and `v2rayA` refuses to run it against a mismatched core version.

**Permanent systemd override (persists across reboots and package updates):**
```bash
sudo mkdir -p /etc/systemd/system/v2raya.service.d
sudo tee /etc/systemd/system/v2raya.service.d/override.conf <<'EOF'
[Service]
Environment="V2RAYA_V2RAY_BIN=/path/to/older/xray"
EOF
sudo systemctl daemon-reload && sudo systemctl restart v2raya
```

Verify:
```bash
systemctl show v2raya -p Environment
```

**Tradeoff when using standard `xray`:**
`v2rayA 2.5.18` has no "Prevent DNS Spoofing" toggle in Settings — when using standard `xray`, disable **Transparent Proxy** (use **System Proxy** or direct `socks5h://127.0.0.1:20170` / `http://127.0.0.1:20171`) so the system stops routing DNS to `127.2.0.17:53`. To revert later, remove `/etc/systemd/system/v2raya.service.d/override.conf` and run `sudo systemctl daemon-reload && sudo systemctl restart v2raya`.

---

## 3. `dns read length via dispatcher` / `doh via dispatcher: io: read/write on closed pipe`

**Log:**
```text
[dns] error: 8.8.8.8:53 <domain>: dns read length via dispatcher: io: read/write on closed pipe
[dns] error: https://cloudflare-dns.com/dns-query <domain>: dns upstream: doh via dispatcher: Post "https://cloudflare-dns.com/dns-query": io: read/write on closed pipe
```

**Cause:**
This is usually a **proxy outbound failure**, not a DNS-protocol problem. `dns_module` routes its remote upstream (`upstream-2`) through `proxy_tag: "proxy"`. When the active proxy outbound drops connections or fails to connect, every DNS query through it fails with `closed pipe`.

**How to isolate:**
```bash
# 1. Test the proxy outbound directly (remote DNS resolution via socks5h)
curl -I --max-time 5 -x socks5h://127.0.0.1:20170 https://1.1.1.1

# 2. Test v2rayA's local DNS listener
dig +time=3 @127.2.0.17 github.com
```

**Tip — unmasking hidden core errors:**
v2rayA generates `/etc/v2raya/config.json` with `"log": { "error": "none" }`, hiding outbound dial errors. To see the real error:
1. Copy `/etc/v2raya/config.json` and change `"error": "none"` to `"error": ""`.
2. Stop `v2raya` and run `v2raya_core` manually with `XRAY_LOCATION_ASSET=/etc/v2raya` (required so it finds `geosite.dat` and `geoip.dat`):
   ```bash
   sudo systemctl stop v2raya
   sudo XRAY_LOCATION_ASSET=/etc/v2raya /usr/bin/v2raya_core run --config=/etc/v2raya/config.json
   ```

---

## 4. `connection reset by peer` & `tls: first record does not look like a TLS handshake`

**Log:**
```text
transport/internet/websocket: failed to dial to <host>:<port> > read tcp ...: read: connection reset by peer
transport/internet/websocket: failed to dial to <host>:<port> > tls: first record does not look like a TLS handshake
```

**Cause:**
ISP DPI / SNI filtering killing unfragmented TLS ClientHello handshakes to CDN/TLS nodes. Additionally, advertising `h2`/`h3` ALPN on a `ws` transport can break WebSocket negotiation (`ws` requires `http/1.1`).

**Fix (manual `config.json` test):**
1. Set `"alpn": ["http/1.1"]` on WebSocket+TLS outbounds and move `headers.Host` to top-level `"host"` inside `wsSettings` (avoids deprecation warnings).
2. Switch to a clean CDN IP if the current hostname resolves to a reset IP.
3. Add a `freedom` `fragment` outbound and reference it from `proxy.streamSettings.sockopt`:
   ```json
   {
     "tag": "fragment",
     "protocol": "freedom",
     "settings": {
       "fragment": {
         "packets": "tlshello",
         "length": "10-20",
         "interval": "10-20"
       }
     },
     "streamSettings": {
       "sockopt": {
         "tcpNoDelay": true
       }
     }
   }
   ```
   ```json
   "sockopt": {
     "dialerProxy": "fragment"
   }
   ```

> **Note:** v2rayA overwrites `/etc/v2raya/config.json` whenever it starts or restarts from the UI, so manual edits are lost on restart.

---

## 5. Proxy works, but `dig @127.2.0.17` returns `SERVFAIL` with DoH

**Cause:**
The local `bootstrap_dns` (ISP DNS) poisons the DoH hostname:
```text
$ dig +short @<isp-dns> cloudflare-dns.com
10.10.34.35
```

**Fix:**
- Set the DoH upstream to an **IP-based URL**: `https://1.1.1.1/dns-query` or `https://8.8.8.8/dns-query`.
- In `dns_module`, clear `"bootstrap": []` so the DoH endpoint does not rely on poisoned local bootstrap DNS.

---

## 6. `127.0.0.1:53: connection refused` for `geosite:private`

**Cause:**
`upstream-0` in `dns_module.upstreams` pointed to `127.0.0.1:53`, while `systemd-resolved` listens on `127.0.0.53:53`.

**Fix:**
Point `upstream-0` to `127.0.0.53:53` (or your reachable local resolver).
