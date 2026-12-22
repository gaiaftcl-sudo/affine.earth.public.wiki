# Linux Debian 13 (`trixie` `aarch64`) FUSE3, `rclone`, Polkit & `affy` CLI

<!-- AFFINE-DAV-CANONICAL-URL:START -->
> **Live Sovereign HTTPS WebDAV Endpoint (Read-Only Guest Preview — Zero Install):** **`https://dav.affine.earth/`**
> - Drop any `*.question.{md,txt,json}` file into a domain vault (Drug Discovery, Material Science, Formal Math Proofs, CAD/CFD) to generate `<stem>.answer.md` + `<stem>.receipt.json` (`AMB-128`, `FLOAT_OPCODES == 0`) right beside it.
<!-- AFFINE-DAV-CANONICAL-URL:END -->

> **Binary Audit (Debian 13 `aarch64`):** `/opt/affine-earth/bin/affy` (`LIMA_DEBIAN13_AFFY_ARITH_FLOAT_OPCODES == 0`) · **Package:** `/00-Apps-And-Clients/linux-debian13/affy-cobot_1.0.0_arm64.deb` · **Zero Background Daemons (`Gate -32826`)**

## 1. On-Demand `rclone` + `fusermount3` Mount (Zero `systemd` / Cron Timers)

```bash
# Install signed zero-float Debian 13 package
sudo dpkg -i /Volumes/Affine.Earth/00-Apps-And-Clients/linux-debian13/affy-cobot_1.0.0_arm64.deb

# Mount all 15 Affine.Earth roots on demand over FUSE3
mkdir -p ~/Affine.Earth
rclone mount :webdav: ~/Affine.Earth \
  --webdav-url http://host.lima.internal:8085/dav \
  --vfs-cache-mode writes --daemon-wait 0
```

## 2. Verified Debian 13 `aarch64` `affy` CLI & `VQZ2` Scrub Output

- **25-Language Invariance Check (`Gate -32941` / `-32942`):**
  ```bash
  affy --version
  affy lang verify-invariance
  affy vault scrub --repair-from-s3
  ```
- **Native Wayland / Headless SSH Parity:** Desktop sessions route folder grants through `xdg-desktop-portal` FileChooser v2 and `polkitd`; headless bare-metal Debian cells (`cell-01..cell-11`) execute deterministic non-interactive CLI flows strictly under Chairman `Gate -32231`.
- **Workspace Reference Capture:**

![Linux and Cross-OS 15-Root Workspace Console](https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/screenshots/webdav/web-01-5tab-workspace-console.png)

*(Note: Headless Lima `debian13-trixie` runs minimal CLI-only `rclone` + `fusermount3` without `Xvfb`/`xterm` installed; no synthetic Linux desktop frame is fabricated per `Gate -32656`.)*

## Related Guides
- [[WebDAV-Visual-Guide-Overview]]
- [[Affy-CLI-Text-Cobot-VQZip-And-ACP-IDE-Matrix]]
- [[Sovereign-vQbit-WebDAV-And-Live-Recovery]]
