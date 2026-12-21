# WebDAV Visual Guide Overview (`127.0.0.1:8085/dav` · `GUI == CLI == Drive JSON`)

> **Core Kernel Lock:** `affine-hologram-client.m8wasm` (`168,987 B`, SHA-256 `ca810c32314bab96ab3e1567a95740bfb04d071809a1fdf22c24b886e9e8e472`, `FLOAT_OPCODES == 0`) · **Daemon Binary Audit:** `affine-vqbit-webdavd` (`ARITH_FLOAT_OPCODES == 0`, `NON_ARITH_BITCOPY == 0`) · **Screenshot Audit:** `Gate -32656` + `Gate -32750` (`OCR_PII_LEAKS == 0`)

## 1. Declarative 5-Tab Workspace Console (`Gate -32906`)

Every visual control in `00-Affine-Workspace.html` (`http://127.0.0.1:8085/workspace`) renders straight from `/00-Control-Plane/workspace.ui.json` and emits sealed `.intent.json` commands with exact 1:1 `affy` CLI parity.

![Affine.Earth 5-Tab Declarative Workspace Console](https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/screenshots/webdav/web-01-5tab-workspace-console.png)

## 2. `RFC 4331` Integer Quota, `HTTP 206` `VQZ2` Seek & `RFC 6578` Collection Sync

`affine-vqbit-webdavd` exposes exact `Int64` quota properties (`<D:quota-available-bytes>`), `HTTP 206` partial reads over `4 MiB` `VQZ2` chunk boundaries, `RFC 6578` `REPORT sync-collection` monotonic tokens (`urn:affine:sync:<epoch>`), and hard `400` blocks on XXE (`Gate -32929`) and NFD Unicode (`Gate -32931`).

![RFC 4331 Integer Quota and HTTP 206 Inspector](https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/screenshots/webdav/web-02-http206-rfc4331-quota-inspector.png)

## 3. In-Browser `WebMCP` (`navigator.modelContext`) & Web Excel Zero-Float Cell

`PublicStatic/js/affine-webmcp-bridge.js` registers zero-float tools into `navigator.modelContext` with RFC 9421/9530 `AAS-1` headers (`Gate -32946`) and lexical float rejection (`Gate -32501`), matching the zero-install Web Excel `.m8wasm` custom-function sandbox.

![WebMCP and Excel Zero-Float Custom Functions](https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/screenshots/webdav/web-03-webmcp-excel-vqzip-cell.png)

## 4. One-Click `affy` CLI Parity Footer & `.intent.json` Receipt Bus

![Cobot Console and Intent Bus CLI Parity](https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/screenshots/webdav/web-04-cli-echo-footer-intent-json.png)

## Related Visual Guides
- [[Home]]
- [[WebDAV-Guide-macOS-Finder-And-Studio]]
- [[WebDAV-Guide-iOS-Files-And-AffyPA]]
- [[WebDAV-Guide-Linux-Debian-FUSE-And-CLI]]
- [[WebDAV-Guide-Windows-11-Explorer-And-WinFsp]]
- [[WebDAV-Guide-Android-And-ChromeOS]]
- [[WebDAV-Guide-Validation-Games-FDA-Materials-Math]]
- [[WebDAV-Guide-Team-Sharing-MultiSignoff-And-Regulators]]
