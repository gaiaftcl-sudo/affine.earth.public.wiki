# Pillar 1 — Core Substrate & Sovereign ZDR Topology

- **Algebraic Foundation:** `M8 = S4 x C4` exact integer & rational lattice (`Int64`, `Int128`, `BigRat`, `@frozen` 32-byte `VQbit`) compiled with Swift 6.4 and audited via `otool -tv` / `llvm-objdump -d` for **`FLOAT_OPCODES == 0`**.
- **Bit-Frozen Core `.m8wasm` Kernel:** `168,987 B <= 169,984 B`, `32/32` C-ABI exports, `WASM_FLOAT_OPCODES == 0`, SHA-256 `ca810c32314bab96ab3e1567a95740bfb04d071809a1fdf22c24b886e9e8e472`.
- **Secondary Lazy RISC Cartridge (`affine-world-studio.m8wasm`):** `4,025 B`, `12/12` exports, `WASM_FLOAT_OPCODES == 0`, SHA-256 `99c024ba48e9091448fb229292c745549bd13dc94cca45e825451b46ab8a091a`.
- **Universal Physical Clock:** `705,600,000 Hz` Flicks exact integer timebase dividing `24/25/30/60/120 fps` and `44.1/48/96 kHz` PCM audio with zero remainder, enforcing **`< 5 ms` (`3,528,000` Flicks) `BG-02`** hardware human-yield preemption.
- **Cryptographic Provenance:** Every state closure emits a 32-hex lowercase `AMB-128` seal verifying `C^4 Residual == 0`.
- **11-Cell US/DE/FI Bare-Metal ARM64 ZDR Residency Pool:** Runs with zero external GPU cloud leakage, zero tracking cookies, volatile RAM folding (`persistedBytesOnDisk == 0`), and `LicenseRef-Affine-Earth-Sovereign-1.0` (Tier 0 PolyForm Noncommercial + prepaid commercial tiers).

See also: [Home](Home) · [SDK and SQL Master Reference](SDK-And-SQL-Master-Reference)
