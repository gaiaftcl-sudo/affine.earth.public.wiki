# Pillar 4 — Sovereign vQbit 3-Root WebDAV Drive, iOS Files.app & Live Recovery

<p align="center"><img alt="3-Root vQbit WebDAV and iOS Files.app Architecture" src="https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/vqbit-3root-webdav-and-ios-files-architecture.svg" width="860"></p>

- **RFC 4918 Class-1 & Class-2 WebDAV Virtual Filesystem (`M8VQbitWebDAVLiveDriveCourt`):** Serves `http://127.0.0.1:8085/dav/` directly from zero-float Swift 6.4 (`OPTIONS DAV: 1, 2`, `PROPFIND 207 Multi-Status`, `PROPPATCH`, `GET/HEAD` with `O(1)` `HTTP 206` `4 MiB` `VQZ2` chunk seeking, `PUT` Copy-on-Write chunk sealing, `MKCOL`, `COPY`, `MOVE`, `DELETE`, `LOCK/UNLOCK` timed strictly in `705.6 MHz` Flicks).
- **3-Root Sovereign Namespace (`M8VQbitFleetAndIOSFileProviderCourt`):**
  1. **`/dav/live/`** — Mutable Copy-on-Write workspace; macOS Finder `._*` / `.DS_Store` probes absorb ephemerally in RAM so `VQZ2` commits stay pristine.
  2. **`/dav/snapshots/<epoch>/`** — Immutable Read-Only time-travel browsing (`Gate -32763`); drag any single historical file back to `/dav/live/` without a full restore.
  3. **`/dav/fleet/cell-01..cell-11/`** — Live read-only mount of all 11 `hel1` (`01..06`) & `nbg1` (`07..11`) bare-metal Linux backups (`Gate -32765`; patches require physical Chairman `Gate -32231`).
- **Native iOS `Files.app` Location (`AffyVQZipFileProvider`):** Implements `NSFileProviderReplicatedExtension` + `NSFileProviderPartialContentFetching` with `16 KiB` APFS page alignment and **`<= 4.5 MiB` peak working RAM** (`Gate -32792`, well below iOS's 15 MiB extension Jetsam limit) plus instant hardware signer-locus revocation (`Gate -32632`).

See also: [[Mount Affine vQbit Drive|HowTo-Mount-Affine-vQbit-Drive-Mac-Linux-iPhone]] · [[Home|Home]]
