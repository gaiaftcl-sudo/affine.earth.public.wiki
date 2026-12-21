# Pillar 4 — Sovereign vQbit 3-Root WebDAV Drive, iOS Files.app & Live Recovery

<p align="center"><img alt="3-Root vQbit WebDAV and iOS Files.app Architecture" src="https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/vqbit-3root-webdav-and-ios-files-architecture.svg" width="860"></p>

- **RFC 4918 Class-1 & Class-2 WebDAV Virtual Filesystem (`M8VQbitWebDAVLiveDriveCourt`):** Serves `http://127.0.0.1:8085/dav/` directly from zero-float Swift 6.4 (`OPTIONS DAV: 1, 2`, `PROPFIND 207 Multi-Status`, `GET/HEAD` with `O(1)` `HTTP 206` `4 MiB` `VQZ2` chunk seeking, `PUT` Copy-on-Write chunk sealing, `LOCK/UNLOCK` timed in `705.6 MHz` Flicks).
- **3-Root Sovereign Namespace (`M8VQbitFleetAndIOSFileProviderCourt`):** `/dav/live/` (CoW R/W, Finder `._*` RAM absorbed), `/dav/snapshots/<epoch>/` (immutable RO `-32763`), and `/dav/fleet/cell-01..cell-11/` (`hel1`/`nbg1` live backups, RO `-32765` unless Chairman `Gate -32231`).
- **Native iOS `Files.app` Location (`AffyVQZipFileProvider`):** `16 KiB` APFS page-aligned single-chunk hydration strictly `<= 4.5 MiB` working RAM (`Gate -32792`) + instant `-32632` kill-switch.

See also: [[Mount Affine vQbit Drive|HowTo-Mount-Affine-vQbit-Drive-Mac-Linux-iPhone]] · [[Home|Home]]
