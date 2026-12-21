# Android (`AffyEarthDocumentsProvider` + APK) & ChromeOS (`FileSystemProvider` PWA)

> **Client Depot Paths:** `/00-Apps-And-Clients/android-arm64/AffyPA-Sovereign-arm64-v8a.apk` & `/00-Apps-And-Clients/chromeos-pwa-crostini/chromeos-pwa-bundle.zip` · **Frozen Core Kernel:** `168,987 B` (`ca810c32...`, `WASM_FLOAT_OPCODES == 0`)

## 1. Android `arm64` — `AffyEarthDocumentsProvider` & Mobile Sovereign Workspace

`AffyPA-Sovereign-arm64-v8a.apk` registers `AffyEarthDocumentsProvider` inside Android's Storage Access Framework (`Files` sidebar) and bundles both `affine-hologram-client.m8wasm` and `affine-world-studio.m8wasm` for zero-float offline execution.

![Android Affy PA Mobile Workspace](https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/screenshots/webdav/android-02-affypa-mobile-workspace.png)

## 2. ChromeOS — Offline PWA + `chrome.fileSystemProvider` Sidebar & Crostini `.deb`

ChromeOS users mount `Affine.Earth` directly into the Files app via `chromeos-fsp-extension.zip`, launch the offline `chromeos-pwa-bundle.zip` studio, and install `affy-cobot_1.0.0_arm64.deb` inside Crostini Linux for full CLI/ACP parity.

![ChromeOS Offline PWA and FileSystemProvider Studio](https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/screenshots/webdav/chromeos-01-pwa-fsp-offline-studio.png)

## Related Guides
- [[WebDAV-Visual-Guide-Overview]]
- [[WebDAV-Guide-iOS-Files-And-AffyPA]]
- [[WebDAV-Guide-Windows-11-Explorer-And-WinFsp]]
