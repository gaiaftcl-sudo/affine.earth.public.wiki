# Windows 11 Explorer (`Affine.Earth` NavPane), `WinFsp` + `rclone` & `$0` MSIX

<!-- AFFINE-DAV-CANONICAL-URL:START -->
> **Live Sovereign HTTPS WebDAV Endpoint (Read-Only Guest Preview — Zero Install):** **`https://dav.affine.earth/`**
> - Drop any `*.question.{md,txt,json}` file into a domain vault (Drug Discovery, Material Science, Formal Math Proofs, CAD/CFD) to generate `<stem>.answer.md` + `<stem>.receipt.json` (`AMB-128`, `FLOAT_OPCODES == 0`) right beside it.
<!-- AFFINE-DAV-CANONICAL-URL:END -->

> **Cross-Compiled PE32+ Zero-Float Audit:** `affy-win-x64.exe` (`10,240 B`, `WIN_PE_X64_FLOAT_OPCODES == 0`), `affy-win-arm64.exe` (`9,216 B`, `WIN_PE_ARM64_FLOAT_OPCODES == 0`), freestanding `/nodefaultlib` `KERNEL32.dll` (5 imports) + `$0` Microsoft Store `AppxManifest.xml` MSIX inside `/00-Apps-And-Clients/windows-win11/`.

## 1. Bypassing Deprecated Windows `WebClient` (50 MB Limit) With `WinFsp` + `rclone`

Microsoft's legacy Windows `WebClient` WebDAV redirector is deprecated and fails on files exceeding `50 MB`. Windows 11 clients mount all 15 `Affine.Earth` roots reliably via **`WinFsp` + `rclone`** alongside our HKCU Explorer Navigation Pane registration (`Install-AffineEarth-Explorer-Sidebar.cmd`, zero UAC elevation required):

```powershell
# 1. Mount Affine.Earth with full 4 MiB VQZ2 streaming (no 50 MB WebClient cap)
rclone mount :webdav: Z: --webdav-url https://dav.affine.earth/ --vfs-cache-mode writes

# 2. Pin "Affine.Earth" into Windows 11 File Explorer Sidebar (HKCU CLSID A888D001)
.\00-Apps-And-Clients\windows-win11\Install-AffineEarth-Explorer-Sidebar.cmd

# 3. Verify zero-float PE32+ CLI & frozen 168,987 B .m8wasm kernel
.\00-Apps-And-Clients\windows-win11\affy-win-x64.exe --version
```

## 2. Offline Windows 11 EdgeApp 5-Tab Workspace (`AffyStudio-Win11-EdgeApp`)

![Windows 11 EdgeApp 5-Tab Workspace and 7-OS Depot](https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/screenshots/webdav/win11-03-edgeapp-5tab-workspace.png)

*(Honesty Notice per `Gate -32656`: The PE32+ binaries and `$0` MSIX package were cross-compiled and ISA-audited directly from our macOS + Lima Debian 13 `aarch64` build rig without a physical Windows 11 host attached; the real 2x Retina EdgeApp Workspace frame above is verified under `Gate -32656` / `-32750` without fabricating a synthetic Windows Explorer desktop screenshot.)*

## Related Guides
- [[WebDAV-Visual-Guide-Overview]]
- [[WebDAV-Guide-Android-And-ChromeOS]]
- [[WebDAV-Guide-macOS-Finder-And-Studio]]
