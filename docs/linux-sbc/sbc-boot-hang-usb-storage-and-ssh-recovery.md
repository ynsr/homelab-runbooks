---
title: SBC Boot Hang, USB3 Storage Stability, and SSH Recovery
category: linux-sbc
tags: [armbian, nanopi-r6s, systemd, fstab, docker, usb3, autosuspend, ssh, ipv6-link-local, console]
symptoms:
  - "Ping succeeds and ports 111/5355 are open, but port 22 (SSH) is refused"
  - "Timed out waiting for device dev-disk-by-uuid-... / boot drops to emergency mode"
  - "Console text on a 4K HDMI monitor is too small to read"
  - "No router available; need direct Ethernet SSH to a Linux host"
  - "USB3 SSD disconnects intermittently on a shared powered USB hub"
  - "PasswordAuthentication no in /etc/ssh/sshd_config.d/ is ignored"
---

# SBC Boot Hang, USB3 Storage Stability, and SSH Recovery

Operational notes for recovering a headless Armbian/Debian SBC (such as a NanoPi R6S) when external USB storage prevents boot, stabilizing USB3 drives, and hardening SSH without losing console access.

## 1. Symptom & Diagnosis: Boot Hung in `local-fs.target`

**Symptom:** Host answers ICMP ping and resolves via LLMNR (TCP `5355`), `rpcbind` (TCP `111`) is open, but SSH (`22`), Tailscale, Docker, and proxy services are all down with connection refused.

**Root cause:** Services that do not depend on `local-fs.target` start normally, while everything gated behind `multi-user.target` never runs because systemd timed out waiting for a missing or failing `/etc/fstab` mount and dropped to emergency mode.

**Console checks (after HDMI/UART login):**

```bash
systemctl --failed
journalctl -b -p err -x | tail -40
lsblk -f
```

Look for:

```text
Timed out waiting for device dev-disk-by-uuid-<uuid>.device
```

Compare against `lsblk -f`. If `/dev/sd*` partitions are absent, check physical cabling/hub power before running `fsck`. Once drives appear with expected UUIDs, test mounting:

```bash
mount -a && df -h | grep srv
```

## 2. Console & Direct-Ethernet Recovery

### Enlarge unreadable console text on a 4K HDMI monitor

Switch the TTY font immediately (no reboot required):

```bash
setfont /usr/share/consolefonts/Uni2-Terminus32x16.psf.gz
```

If that file is missing, list available large fonts:

```bash
ls /usr/share/consolefonts/*32* /usr/share/consolefonts/*28*
```

### Direct laptop-to-SBC SSH over IPv6 link-local

When Ethernet connects directly between a laptop and an SBC without DHCP/router:

```bash
# Discover IPv6 link-local neighbors on the laptop's wired interface
ping -6 -c 2 -W 1 ff02::1%<iface>
ip -6 neigh show dev <iface>

# Connect using the scoped link-local address
ssh root@fe80::<link-local>%<iface>
```

**IPv4 fallback (if `<iface>` has no `fe80::` address):**

Add a temporary unused IP in the SBC's static subnet on the laptop's Ethernet interface:

```bash
sudo ip addr add 192.168.88.250/24 dev <iface>
ssh root@<device-ip>
```

Remove it after reconnecting the SBC to the router:

```bash
sudo ip addr del 192.168.88.250/24 dev <iface>
```

> **Note:** A `169.254.x.x` address shown by `ip addr` on `<iface>` is the **laptop's own** APIPA address, not the SBC's IP. SSHing to it connects to your laptop instead of the SBC.

## 3. Preventing Boot Lockouts (`fstab` + Docker Guard)

### Make external mounts non-blocking in `/etc/fstab`

Add `nofail,x-systemd.device-timeout=15` to external USB data mounts so a disconnected drive does not drop the host into emergency mode or stall boot for 90s per partition:

```fstab
UUID=<uuid> /srv/appdata ext4 rw,noatime,nodiratime,commit=30,errors=remount-ro,nofail,x-systemd.device-timeout=15 0 2
```

Always back up `/etc/fstab` first, then validate and reload:

```bash
findmnt --verify
systemctl daemon-reload
```

### Guard `docker.service` when Docker Root Dir lives on external storage

If `Docker Root Dir` is on `/srv/appdata/docker`, prevent Docker from starting and creating a fresh directory on internal eMMC when `/srv/appdata` is unmounted.

Create `/etc/systemd/system/docker.service.d/require-appdata.conf`:

```ini
[Unit]
After=srv-appdata.mount
ConditionPathIsMountPoint=/srv/appdata
```

Reload systemd and verify ordering:

```bash
systemctl daemon-reload
systemctl show -p After docker.service
```

## 4. USB3 SSD Intermittent Disconnects

Inspect the USB topology, driver (`uas` vs `usb-storage`), and kernel autosuspend setting:

```bash
lsusb
lsusb -t
cat /sys/module/usbcore/parameters/autosuspend
```

### Disable USB autosuspend (common software cause)

Linux defaults `usbcore.autosuspend` to `2` seconds. Some USB-SATA bridges and USB3 hubs fail to wake cleanly and drop off the bus.

- **Persistent (Armbian):** back up `/boot/armbianEnv.txt`, append `usbcore.autosuspend=-1` to `extraargs=`:
  ```text
  extraargs=cma=256M usbcore.autosuspend=-1
  ```
- **Immediate (current boot):**
  ```bash
  echo -1 > /sys/module/usbcore/parameters/autosuspend
  for f in /sys/bus/usb/devices/*/power/control; do
      [ -w "$f" ] && echo on > "$f"
  done
  ```

### Hardware suspects if disconnects continue

1. **Shared powered hub power dips:** A spinning HDD sharing a hub with an SSD can cause brief brown-outs on spin-up. Use a solid PSU or connect the SSD directly to the SBC's USB3 port.
2. **USB-SATA bridge chipset / cable:** Initio bridges (e.g., `13fd:3920`) are often more sensitive to USB3 cable quality/length than ASMedia (`ASM1153E`/`ASM235CM`) or Realtek (`RTL9210`) enclosures.

## 5. OpenSSH Key-Only Hardening Gotcha

OpenSSH evaluates configuration with **first-match-wins** semantics. A drop-in file `/etc/ssh/sshd_config.d/99-key-only.conf` with `PasswordAuthentication no` is silently ignored if `/etc/ssh/sshd_config` sets `PasswordAuthentication yes` earlier in the file.

Check all occurrences and effective runtime settings:

```bash
grep -rn -i "PasswordAuthentication" /etc/ssh/sshd_config /etc/ssh/sshd_config.d/
```

Update `/etc/ssh/sshd_config` (with a backup) if needed, validate syntax, reload, and verify with `sshd -T`:

```bash
sshd -t
systemctl reload ssh || systemctl reload sshd
sshd -T | grep -iE '^(passwordauthentication|kbdinteractiveauthentication|permitrootlogin) '
```

Expected:

```text
passwordauthentication no
kbdinteractiveauthentication no
```

Always confirm key-based login in a **separate** SSH command (`ssh -o BatchMode=yes ... 'echo ok'`) before closing your current session.

### Temporarily re-enabling password authentication

If you need temporary SSH password login (e.g., during local bench recovery):

```bash
sed -i 's/^PasswordAuthentication no$/PasswordAuthentication yes/' /etc/ssh/sshd_config
rm -f /etc/ssh/sshd_config.d/99-key-only.conf
sshd -t && (systemctl reload ssh || systemctl reload sshd)
sshd -T | grep -iE '^(passwordauthentication|kbdinteractiveauthentication|permitrootlogin) '
```

Test with:

```bash
ssh -o PubkeyAuthentication=no root@<device-ip>
```

Re-disable `PasswordAuthentication` afterward if the device uses a simple console password.
