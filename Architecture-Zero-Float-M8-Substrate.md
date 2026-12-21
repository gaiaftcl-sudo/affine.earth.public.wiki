# Pillar 1 — Zero-Float M8 Substrate & Sovereign ZDR Topology

<p align="center"><img alt="Dual Cartridge Fan-Out" src="https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/dual-cartridge-10sdk-4sql-fanout.svg" width="860"></p>

- **Algebraic Foundation:** `M8 = S4 x C4` exact integer & rational lattice (`Int64`, `Int128`, `BigRat`, `@frozen` 32-byte `VQbit`, Wildberger Quadrance) compiled with Swift 6.4 and audited via `otool -tv` / `llvm-objdump -d` for **`FLOAT_OPCODES == 0`**.
- **Bit-Frozen Core `.m8wasm` Kernel:** `168,987 B <= 169,984 B`, `32/32` C-ABI exports, `WASM_FLOAT_OPCODES == 0`, SHA-256 `ca810c32314bab96ab3e1567a95740bfb04d071809a1fdf22c24b886e9e8e472`.
- **Secondary Lazy RISC Cartridge (`affine-world-studio.m8wasm`):** `6324 B`, `15/15` exports, `WASM_FLOAT_OPCODES == 0`, SHA-256 `616f355c7692027e3c14b6944f5e5e959065d10bd23e8da4347ef16084cb3c01`.
- **Unified 64B LLVM `IOSurface` Passthrough (`@_cdecl("m8_llvm_nuplex_passthrough_forge_60hz")`):** Drives bit-identical 3D `LocAvatar` + 4-axis `S^4` RGBA8 frames into ping-pong double-buffered unified `IOSurface` memory across macOS `AffyStudioPro.app`, iOS `AffyiOSApp` (`Gate -32790` anti-cartoon verification), and Debian 13 Wayland.
- **11-Cell Bare-Metal ARM64 ZDR Residency Pool:** `cell-01..06` (`hel1` Helsinki) + `cell-07..11` (`nbg1` Nuremberg) + US ARM64 nodes, zero external GPU cloud leakage, zero tracking cookies, `LicenseRef-Affine-Earth-Sovereign-1.0`.

See also: [[Home|Home]] · [[2. 10-SDK, MCP & 4-SQL Matrix|SDK-And-SQL-Master-Reference]]
