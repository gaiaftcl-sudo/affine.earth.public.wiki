# How-To: Mount Affine vQbit 3-Root Drive on Mac, Linux & iPhone

<p align="center"><img alt="3-Root vQbit WebDAV Architecture" src="https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/vqbit-3root-webdav-and-ios-files-architecture.svg" width="860"></p>

## 1. macOS Finder (One-Click or Terminal)
- Click **`💾`** inside `AffyStudioPro.app` Observatory Stage, or press **`Cmd+K`** in Finder and connect to:
  `http://127.0.0.1:8085/dav/`
- Or run via CLI: `./scripts/git-affine-webdav.zsh mount`

## 2. Linux Debian 13 (`davfs2` / GNOME GVFS)
```bash
./scripts/git-affine-webdav.zsh mount
# Or directly inspect via curl:
curl -i -X OPTIONS http://127.0.0.1:8085/dav/
curl -s -X PROPFIND -H "Depth: 1" http://127.0.0.1:8085/dav/fleet/
```

## 3. Native iPhone `Files.app` & In-App Explorer (`AffyiOSApp`)
- Open Apple's built-in **`Files.app` -> Locations -> Affine vQbit Drive** (`AffyVQZipFileProvider`, `16 KiB` page-aligned, `<= 4.5 MiB` Jetsam-safe RAM, zero plaintext persisted to flash).
- Or open the **`vQbit Drive`** stage inside `AffyiOSApp` to inspect `/dav/live`, `/dav/snapshots`, and `/dav/fleet/cell-01..11`, or trigger the instant **`-32632` Signer-Locus Kill-Switch** across all devices.

See also: [[4. vQbit WebDAV & iPhone Drive|Sovereign-vQbit-WebDAV-And-Live-Recovery]] · [[Home|Home]]
