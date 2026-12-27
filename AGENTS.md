# AGENTS.md

Repository instructions for AI coding agents working in `homelab-runbooks`.

## How Agents Should Search This Repo

1. Start with `README.md` — check the hierarchical **Contents** and **Quick Symptom Lookup** table.
2. Search `docs/` with `rg` for exact error strings, commands, or YAML frontmatter tags/symptoms (e.g., `rg -n "local-fs|autosuspend" docs/`).
3. Follow relative Markdown links between related runbooks instead of assuming flat filenames.

## Repository Layout

- `docs/00-networking-glossary.md` — shared terminology
- `docs/networking/` — routing, MikroTik/RouterOS, Tailscale, browser proxy
- `docs/proxy/` — V2rayA `tproxy`, core/DNS/DPI troubleshooting, proxy comparisons
- `docs/linux-sbc/` — Armbian/Linux SBC boot, storage, USB, SSH recovery

## Git Workflow

- Pushing directly to `main` is **allowed** for this repository for now.
- Pull requests are **not** required.
- Never force-push (`--force` / `--force-with-lease`) or rewrite published history.

## Public Repository Safety

This is a **public** repository. Never commit:
- Real VPS / proxy server IPs or personal LAN IPs
- Personal Tailscale hostnames (`*.ts.net` with real node names) or real Tailscale IPs
- Real disk UUIDs, MAC addresses, usernames, company/VPN names, or internal tool paths
- Tokens, passwords, keys, or secrets

Use placeholders (`<YOUR_VPS_IP>`, `<host>.ts.net`, `<ts-ip>`, `<uuid>`, `<iface>`, `tun*`) or standard RFC 1918 / RFC 6598 examples (`192.168.88.0/24`, `100.64.0.0/10`).

## Documentation Style

- Include compact YAML frontmatter (`title`, `category`, `tags`, `symptoms`) on new runbooks so agents can match them quickly.
- Keep docs minimal, direct, and scannable (no marketing language).
- Check that relative Markdown links resolve before committing.
- This repo is an Obsidian vault configured for relative Markdown links (`useMarkdownLinks: true`); keep standard `[text](relative/path.md)` links (avoid `[[wikilinks]]`) and do not commit `.obsidian/workspace*.json`.
- Quote Mermaid node labels that contain parentheses, brackets, or special characters, and avoid raw `<angle-bracket>` tags inside labels.
