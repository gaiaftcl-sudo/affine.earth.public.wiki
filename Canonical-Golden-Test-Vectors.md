# Canonical Cross-Language Golden Test Vectors (`GV-01..GV-12`)

All 10 SDKs and 4 SQL engines execute these exact integer/rational vectors against core `.m8wasm` SHA-256 `ca810c32314bab96ab3e1567a95740bfb04d071809a1fdf22c24b886e9e8e472` (`FLOAT_OPCODES == 0`):

- **`GV-01` (G1):** `sha256(affine-courts.m8wasm) == ca810c32314bab96ab3e1567a95740bfb04d071809a1fdf22c24b886e9e8e472` & `WASM_FLOAT_OPCODES == 0`
- **`GV-02` (G2):** `BigRat(10^16 + 1) - BigRat(10^16) == 1/1`
- **`GV-03` (G2):** `BigRat(1/10) + BigRat(2/10) == 3/10`
- **`GV-04` (G3):** `BigRat("1.5e-7")` / `BigRat("NaN")` / `BigRat("Infinity")` -> reject `Gate -32501`
- **`GV-05` (G4):** `VQbit([3, 4, 0, 0]).quadrance() == 25`
- **`GV-06` (G4):** `SplitSweep(1_000_000, 3) -> [333334, 333333, 333333], Residual == 0`
- **`GV-07` (G5):** `Gram2x2(4, 1, 3, 9, 8) -> det == 11, Residual == 0`
- **`GV-08` (G5):** `1,000,000` CERN events folded in `O(1)` RAM (`persistedBytesOnDisk == 0`)
- **`GV-09` (G6):** `VQZ1` round-trip bit-exact; 1-bit tamper rejected with `Gate -32625`
- **`GV-10` (G6):** `VQZ2` live queue: blocked `-32631` -> approve `--once` -> replay `-32634` -> kill-switch `-32632`
- **`GV-11` (G7):** `~/.config/affine-earth/credentials.json` mode `0600` (`-32609` on `0644`)
- **`GV-12` (Study 135):** Unit right triangle `Q=(1, 1, 2)`, `Q01 + Q02 - Q12 == 0`, `0` rational solutions to `2*(p-q)^2 == q^2`

See also: [Release Validation Test Suite](Release-Validation-Test-Suite) · [Study 135: OpenAI ATG vs Affine UUM-8D](Study-135-OpenAI-ATG-vs-Affine-UUM8D)
