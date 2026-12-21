# How-To: Mount Affine vQbit 3-Root Drive on Mac, Linux & iPhone

<p align="center"><img alt="3-Root vQbit WebDAV Architecture" src="https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/vqbit-3root-webdav-and-ios-files-architecture.svg" width="860"></p>

- **macOS Finder:** Click `💾` in `AffyStudioPro.app`, press `Cmd+K` -> `http://127.0.0.1:8085/dav/`, or run `./scripts/git-affine-webdav.zsh mount`.
- **Linux Debian 13:** Run `./scripts/git-affine-webdav.zsh mount` (`davfs2` / GVFS) or probe via `curl -X PROPFIND -H "Depth: 1" http://127.0.0.1:8085/dav/fleet/`.
- **iPhone (`Affy PA` / `Files.app`):** Open `Files.app -> Locations -> Affine vQbit Drive` (`<= 4.5 MiB` Jetsam-safe RAM) or open the `vQbit Drive` stage in `AffyiOSApp` for live browsing and 1-tap `-32632` revocation.

See also: [[4. vQbit 3-Root WebDAV & iOS Drive|Sovereign-vQbit-WebDAV-And-Live-Recovery]] · [[Home|Home]]
