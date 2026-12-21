# Pillar 4 — Sovereign vQbit On-Demand WebDAV Vault, macOS 27 TCC & Debian 13 Polkit Live Recovery

<p align="center"><img alt="3-Root vQbit WebDAV and iOS Files.app Architecture" src="https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/vqbit-3root-webdav-and-ios-files-architecture.svg" width="860"></p>

- **100% Cobot-Managed On-Demand 7-Root `Affine.Earth` Cloud Drive (`M8CobotOnDemandVaultControllerCourt`, `M8VQbitLiveMirrorFilesystemCourt`, `M8CloudDriveWorkQueueAndLiveSafetyLogCourt`, Gates `-32826` / `-32833` / `-32847..-32855`):** Zero `LaunchAgents`, zero `cron` jobs, and zero `systemd` `.timer` background polling daemons. Mounts strictly on demand at `/Volumes/Affine.Earth` (Bonjour proxy `Affine.Earth.local`, eliminating `MacBook-Pro.local` & `127.0.0.1` in Finder **Locations** while leaving public `https://affine.earth` untouched) with **Full Disk Recovery ON by default**.
- **7 Sovereign Cloud-Drive Directories (`:8085/Affine.Earth/`, `OBJ_FLOAT_OPCODES == 0`):**
  1. `01-Drive/` — zero-knowledge drag-in & instant copy-out cloud storage (`4 MiB` `VQZ2` chunks),
  2. `02-Work-Queues/` — drop-in Project Auto-Affinizer (`01-Inbox-Auto-Affine/` -> `02-Active-Processing/` -> `03-Completed-Outbox/` preserving `00-Original-Snapshot/`, `01-Affined-Project/` w/ locked `ca810c32...` SDK, and 4-page `02-Generated-Proof-Wiki/`; `04-Quarantine-Abstained/` for `-32675`/`-32042`),
  3. `03-Live-Cobot-Logs/` — append-only `AMB-128`-sealed human-readable `.live.log` streams (`affy-narrative-stream.live.log`, `auto-affine-work-queue.live.log`, `asc10-safety-and-bg02.live.log`, `minis-activity.live.log`, zero monitor evasion `-32796`),
  4. `04-Safety-Gate-32231/` — physical filesystem safety airlock (`Pending-Human-Review/`, `Drag-Here-To-Ratify/` enforcing Keychain signer verification `Gate -32853`, `Drag-Here-To-Reject-And-Wipe/`),
  5. `05-Mac-M4Pro-Mirror/` — 1:1 browseable workstation mirror (`Current/Desktop/`, `Documents/`, `Config/.config/zed/`, `0` synthetic tarballs `Gate -32847`, plus read-only CoW `History/<timestamp>/` `Gate -32850`),
  6. `06-Lima-Debian13-Mirror/` — 1:1 browseable Debian 13 `aarch64` mirror (`/etc/`, `/opt/affine-earth/`, `/build`),
  7. `07-Fleet-11-Cells-Mirror/` — `cell-01..cell-11` (`hel1`/`nbg1`, guarded by `Gate -32765` / `-32231`).
- **macOS 27 TCC Popup & Stable Team Signing (`M8MacOSTCCFolderAuthorizationCourt`, `-32830..-32832`):** Signed with stable Apple Developer ID Team identity (never ad-hoc `-s -`), preserving `9/9` TCC folder grants, `NSOpenPanel` security-scoped bookmarks, and macOS 27.3+ Full Disk Access across rebuilds.
- **Debian 13 (`trixie`) Wayland Portal & Polkit Parity (`M8Debian13PortalAndPolkitAuthorizationCourt`, `-32833..-32835`):** Locks the zero-float `aarch64` helper at canonical `/opt/affine-earth/bin/affy-cobot`, installs declarative `/usr/share/polkit-1/actions/earth.affine.cobot.vault.policy` (`auth_admin_keep`, `allow_gui=true`), mounts unprivileged `fuse3` (`--vfs-cache-mode off`, `0` `/etc/fstab` entries) at `/run/user/$UID/Affine-Sovereign-Compute-Vault`, proves bit-identical clean-room `SHA-256` restore (`0 B` diff), and enforces instant `-32632` unmount + RAM zeroize.
- **Declarative Root Control Plane (`affine.drive.json`) & Default `00-Wiki-And-Licenses/` (`M8DriveMetadataWalletAndWikiSyncCourt`, `-32861..-32866`):** Exposes public PQ hash-shielded wallet addresses, exact `Int128` quoted atomic balances (`0` private keys `-32862`, `0` unquoted float literals `-32863`, `10,000 bps` full-balance PQ sweep conservation `-32864`/`-32866`), standing `instructionsToAll`, `PolyForm Noncommercial 1.0.0` + Zero-Tracking Commercial licenses, and the synced 26-page Proof Wiki by default.
- **One-Stop-Shop 7-Platform Client Depot (`00-Apps-And-Clients/`, `M8OmniClientDepotAndIntegrityCourt`, `-32867..-32871`):** Self-contained offline installers for **macOS `arm64`**, **Android `arm64`** (`AffyEarthDocumentsProvider` SAF sidebar + APK), **ChromeOS** (Offline PWA + `chrome.fileSystemProvider` + Crostini `.deb`), **Linux Debian 13** (`affy-cobot_1.0.0_arm64.deb` + Polkit), **iOS/iPadOS** (TestFlight `#261802+` QR), **10-SDK + 4-SQL Offline Kit**, and **Windows 11 `x64`+`arm64`** (cross-compiled PE32+ `affy-win-x64.exe`/`affy-win-arm64.exe`/`vqzip.exe` with `WIN_PE_FLOAT_OPCODES == 0` + unprivileged `HKCU` File Explorer sidebar CLSID `{A888D001-54C4-4705-6000-AFF14EEAA771}`).
- **Zero-Code Legacy Workflow Interceptors (`M8LegacyWorkflowInterceptorAndMiniSpoolCourt`, `-32856..-32860`):** Scoped per-Mini zero-trust dropboxes (`Minis/<code|cad|finance|clinical|security>-mini/`, `-32856`), exact `Int128` micro-unit CSV/EDI/ACH reconciliation (`Legacy-Batch-Pipes/`), shop-floor `STEP`/`DXF` firewall (`Shop-Floor-Guard/`), `M-of-N` hardware quorum (`Quorum-2of2/`, `-32859`/`-32860`), and `affy vault bind` event-driven legacy folder hooks.
- **Native iOS `Files.app` Location (`AffyVQZipFileProvider`):** `16 KiB` APFS page-aligned single-chunk hydration strictly `<= 4.5 MiB` working RAM (`Gate -32792`) + instant `-32632` revocation.

See also: [[Mount Affine vQbit Drive|HowTo-Mount-Affine-vQbit-Drive-Mac-Linux-iPhone]] · [[13. Unified affy / vqzip CLI & Zed ACP v1|Affy-CLI-Text-Cobot-VQZip-And-ACP-IDE-Matrix]] · [[Home|Home]]

## Visual Platform & Workflow Guides (Gate `-32656` / `-32750` Verified Real PNGs)
- [[WebDAV-Visual-Guide-Overview]]
- [[WebDAV-Guide-macOS-Finder-And-Studio]]
- [[WebDAV-Guide-iOS-Files-And-AffyPA]]
- [[WebDAV-Guide-Linux-Debian-FUSE-And-CLI]]
- [[WebDAV-Guide-Windows-11-Explorer-And-WinFsp]]
- [[WebDAV-Guide-Android-And-ChromeOS]]
- [[WebDAV-Guide-Validation-Games-FDA-Materials-Math]]
- [[WebDAV-Guide-Team-Sharing-MultiSignoff-And-Regulators]]
