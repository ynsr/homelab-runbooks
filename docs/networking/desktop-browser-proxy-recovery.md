---
title: "Desktop Browser Proxy Lockout & Port Migration"
category: networking
tags: [gnome, browser, proxy, v2rayn, v2raya, ports, desktop]
symptoms:
  - "Browser hangs on http://localhost:2017/ after leaving v2rayN"
  - "GNOME system proxy ignore-hosts malformed after v2rayN"
  - "Moving local proxy ports (e.g., 20172 <-> 10808)"
---

# Desktop Browser Proxy Lockout & Port Migration

## Browser Hangs on `http://localhost:2017/` After Leaving `v2rayN`

When switching from `v2rayN` to V2rayA transparent proxy, `v2rayN` can leave GNOME configured with `mode 'manual'` and a malformed single-string semicolon-delimited `ignore-hosts` list (`['localhost;127.*;...']`). Chromium/Brave parses this incorrectly and attempts to proxy even `localhost`.

### Reset GNOME Proxy State

```bash
# Inspect current settings
gsettings list-recursively org.gnome.system.proxy

# Reset to direct mode with valid ignore-hosts array
gsettings set org.gnome.system.proxy mode 'none'
gsettings set org.gnome.system.proxy ignore-hosts "['localhost', '127.0.0.0/8', '::1']"

# Restart Brave cleanly (use -x, NOT -f which can match the shell command itself)
pkill -x brave
```

If `http://127.0.0.1:2017/` still hangs, check browser proxy extensions (e.g., SwitchyOmega / Proxy Switcher) and disable stale profiles pointing at the old port.

## Proxy Port Migration Checklist

When changing local proxy ports (for example, `20172` ↔ `10808`), update **both** user-owned and root-owned configs:

- **User-owned configs**:
  - `~/.config/systemd/user/` (service drop-ins and units)
  - Application env files (exclude log directories when grepping)
  - `~/.gitconfig`
  - `~/.bashrc` (or shell rc files)
  - `~/.local/bin/` wrapper scripts
- **Root-owned systemd drop-ins**:
  - `/etc/systemd/system/tailscaled.service.d/proxy.conf`
  - `/etc/systemd/system/docker.service.d/proxy.conf`

After updating:

```bash
systemctl --user daemon-reload
sudo systemctl daemon-reload
sudo systemctl restart tailscaled
tailscale status
```

Restart any affected user services so they pick up the new environment variables.
