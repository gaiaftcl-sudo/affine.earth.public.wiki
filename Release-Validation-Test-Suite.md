# Pillar 2b — Executable 7-Gate Release Validation Test Suite (`G1..G7`)

Every release build across all 10 SDKs and 4 SQL engines is gated inside Lima `debian13-trixie` against all 7 deterministic verification gates (`gatePassMask == 0x7F`):

- **`G1` Binary & Wasm Lock:** Core `affine-courts.m8wasm` SHA-256 == `ca810c32314bab96ab3e1567a95740bfb04d071809a1fdf22c24b886e9e8e472`, `WASM_FLOAT_OPCODES == 0`, `32/32` core exports (+ `12/12` lazy cartridge exports).
- **`G2` 256-Bit Exact `BigRat` Cancellation:** `(10^16 + 1) - 10^16 == 1` and `1/10 + 2/10 == 3/10` with zero IEEE-754 drift.
- **`G3` Float Quarantine (`Gate -32501`):** Host floats, scientific notation (`1.5e-7`), `NaN`, and `Infinity` fail closed.
- **`G4` `VQbit` Quadrance & Split-Sweep:** `Q([3,4,0,0]) == 25` and 3-way Split-Sweep conservation `Residual == 0`.
- **`G5` CRT Gram Reasoner & Zero-Persist Streaming:** `1,000,000` CERN events folded in `O(1)` RAM (`0 B` persisted to disk).
- **`G6` `VQZ1`/`VQZ2` Bijective Codec & `git-affine`:** 1-bit tamper rejected (`-32625`), signer kill-switch (`-32632`), zero plaintext in `.git`.
- **`G7` `0600` Vault Permissions (`Gate -32609`):** Enforces POSIX `0600` on `~/.config/affine-earth/credentials.json`.

Run locally: `affine wiki verify-release --platform affine-earth-js` · `affine wiki verify-study-135`.

See also: [Canonical Golden Test Vectors](Canonical-Golden-Test-Vectors) · [SDK and SQL Master Reference](SDK-And-SQL-Master-Reference)
