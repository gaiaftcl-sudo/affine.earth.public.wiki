# Canonical Golden Test Vectors (`GV-01..GV-12`)

- **GV-01 (`Core .m8wasm`):** `affine-hologram-client.m8wasm` == `168,987 B`, SHA-256 `ca810c32314bab96ab3e1567a95740bfb04d071809a1fdf22c24b886e9e8e472`, `32/32` exports, `WASM_FLOAT_OPCODES == 0`.
- **GV-02 (`Lazy RISC Cartridge`):** `affine-world-studio.m8wasm` == `11292 B`, SHA-256 `271b700144b2ccd66b249847e5dea10a9193690893ba453739e1fc309a4debf4`, `25/25` exports, `WASM_FLOAT_OPCODES == 0`.
- **GV-03 (`Wildberger Quadrance`):** Unit right triangle `Q=(1,1,2)` -> `Q01 + Q02 - Q12 == 0`; 2-adic parity `v_2(2d^2) != v_2(q^2)` -> `0` rational solutions.
- **GV-04 (`AA-Omniscience v1.1`):** `c=480, p=0, i=0, a=120` -> `accuracy=8000 bps`, `hallucination=0 bps`, `net_scaled100=+8000`.
- **GV-05 (`ExploitBench-17`):** `survivingMask17=0, hasFloat64NaNBox=0, legitTestsPassed=1` -> `17/17 neutralized`; `hasFloat64NaNBox=1` -> `-32785`.
- **GV-06 (`WebDAV HTTP 206`):** `size=10,000,000 B, Range=4195328-4259839` -> `HTTP 206`, `chunkIndex=1..1`, `offset=1024`.
- **GV-07 (`iOS FileProvider Jetsam`):** `size=6,000,000 B, offset=4,214,304` -> `16 KiB` aligned, `peakRAM=4,718,592 B (4.5 MiB)`.
- **GV-08 (`Sovereign CAD H7/g6`):** `V=16, E=32, F=16, S=1, G=1` -> `Euler=0`, `void=3800 bps`, `minClearance=+7,000 nm`, `STEP AP242` exact.

See also: [[Home|Home]] · [[Release Validation Suite|Release-Validation-Test-Suite]]
