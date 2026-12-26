# AGENTS.md

Repository instructions for AI coding agents working in `v2raya-mikrotik-tailscale-guide`.

## Git Workflow

- Pushing directly to `main` is **allowed** for this repository for now.
- Pull requests are **not** required.
- Never force-push (`--force` / `--force-with-lease`) or rewrite published history.

## Public Repository Safety

This is a **public** repository. Never commit:
- Real VPS / proxy server IPs
- Personal Tailscale hostnames (`*.ts.net` with real node names) or real Tailscale IPs
- Usernames, company/VPN names, or internal tool paths
- Tokens, passwords, keys, or secrets

Use placeholders (`<YOUR_VPS_IP>`, `<host>.ts.net`, `<ts-ip>`, `tun*`) or standard RFC 1918 / RFC 6598 examples (`192.168.88.0/24`, `100.64.0.0/10`).

## Documentation Style

- Keep docs minimal, direct, and scannable (no marketing language).
- Check that relative Markdown links resolve before committing.
- Quote Mermaid node labels that contain parentheses, brackets, or special characters, and avoid raw `<angle-bracket>` tags inside labels.
