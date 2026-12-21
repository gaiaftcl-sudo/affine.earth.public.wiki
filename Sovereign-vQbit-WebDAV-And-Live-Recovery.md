# Pillar 4 — Sovereign vQbit On-Demand WebDAV Vault, macOS 27 TCC & Debian 13 Polkit Live Recovery

<p align="center"><img alt="3-Root vQbit WebDAV and iOS Files.app Architecture" src="https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/vqbit-3root-webdav-and-ios-files-architecture.svg" width="860"></p>

- **100% Cobot-Managed On-Demand Vault (`M8CobotOnDemandVaultControllerCourt`, `Gate -32826` / `-32833`):** Zero `LaunchAgents`, zero `cron` jobs, and zero `systemd` `.timer` background polling daemons. Mounts strictly on demand under descriptive Bonjour/Avahi label **`Affine Sovereign Compute Vault`** (eliminating raw `127.0.0.1` labels in macOS Finder **Locations** and Debian 13 Files/GVfs/FUSE3) with **Full Disk Recovery ON by default**.
- **5 Federated Live-Compute Roots (`:8085/dav/`, `OBJ_FLOAT_OPCODES == 0`):**
  1. `01-Live-Compute-Mesh/` — active zero-float CAD/workspace & live mesh state,
  2. `02-This-Mac-M4Pro-FullRecovery/` — APFS Data + `1TR` + Keychain-sealed Mac full-disk recovery,
  3. `03-TestRig-Lima-Debian13/` — live `aarch64` Debian 13 (`trixie`, kernel `6.12`) GPT/`sfdisk`/`blkid`/`/boot`/`/etc` snapshots,
  4. `04-Fleet-11-Debian-Cells/` — `cell-01..cell-11` (`hel1`/`nbg1`, guarded by `Gate -32765` / `-32231`),
  5. `05-Immutable-Snapshots/` — read-only sealed snapshots enforcing synchronous `Gate -32763` tamper rejection.
- **macOS 27 TCC Popup & Stable Team Signing (`M8MacOSTCCFolderAuthorizationCourt`, `-32830..-32832`):** Signed with stable Apple Developer ID Team identity (never ad-hoc `-s -`), preserving `9/9` TCC folder grants, `NSOpenPanel` security-scoped bookmarks, and macOS 27.3+ Full Disk Access across rebuilds.
- **Debian 13 (`trixie`) Wayland Portal & Polkit Parity (`M8Debian13PortalAndPolkitAuthorizationCourt`, `-32833..-32835`):** Locks the zero-float `aarch64` helper at canonical `/opt/affine-earth/bin/affy-cobot`, installs declarative `/usr/share/polkit-1/actions/earth.affine.cobot.vault.policy` (`auth_admin_keep`, `allow_gui=true`), mounts unprivileged `fuse3` (`--vfs-cache-mode off`, `0` `/etc/fstab` entries) at `/run/user/$UID/Affine-Sovereign-Compute-Vault`, proves bit-identical clean-room `SHA-256` restore (`0 B` diff), and enforces instant `-32632` unmount + RAM zeroize.
- **Native iOS `Files.app` Location (`AffyVQZipFileProvider`):** `16 KiB` APFS page-aligned single-chunk hydration strictly `<= 4.5 MiB` working RAM (`Gate -32792`) + instant `-32632` revocation.

See also: [[Mount Affine vQbit Drive|HowTo-Mount-Affine-vQbit-Drive-Mac-Linux-iPhone]] · [[13. Unified affy / vqzip CLI & Zed ACP v1|Affy-CLI-Text-Cobot-VQZip-And-ACP-IDE-Matrix]] · [[Home|Home]]
