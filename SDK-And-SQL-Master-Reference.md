# Pillar 2 — 10-Language SDKs, 4-SQL Engines & MCP (`earth.affine/language-invariant-mcp`)

All 10 public repositories live under `https://github.com/gaiaftcl-sudo/` and lock bit-for-bit to core `affine-courts.m8wasm` SHA-256 `ca810c32314bab96ab3e1567a95740bfb04d071809a1fdf22c24b886e9e8e472` (`WASM_FLOAT_OPCODES == 0`):

| # | Repository | Ecosystem / Enforcement |
|---:|---|---|
| 1 | [affine-earth-py](https://github.com/gaiaftcl-sudo/affine-earth-py) | Python `>= 3.11` wheel, Gate `-32501` float veto, `vqbit_zip`, shared `0600` vault |
| 2 | [affine-earth-r](https://github.com/gaiaftcl-sudo/affine-earth-r) | R 4.x CRAN package + zero-float C/Wasm bridge (`ARM64 FP == 0`) |
| 3 | [affine-earth-excel](https://github.com/gaiaftcl-sudo/affine-earth-excel) | Office.js Shared Runtime `EntityCellValue` custom functions + `.m8wasm` |
| 4 | [affine-earth-js](https://github.com/gaiaftcl-sudo/affine-earth-js) | Node `>= 20` ESM `BigRat`/`VQbit`, `git-affine`, `affine wiki`, and `@affine-earth/mcp` |
| 5 | [affine-earth-java](https://github.com/gaiaftcl-sudo/affine-earth-java) | Java 21 Pure-JVM bytecode verified via `javap -c` (`JVM_FP == 0`) |
| 6 | [affine-earth-dotnet](https://github.com/gaiaftcl-sudo/affine-earth-dotnet) | .NET 9.0 + Roslyn `AFF32501` compile-time IEEE-754 rejection analyzer |
| 7 | [affine-earth-go](https://github.com/gaiaftcl-sudo/affine-earth-go) | Go `CGO_ENABLED=0` static binary + shared `0600` vault CLI |
| 8 | [affine-earth-rs](https://github.com/gaiaftcl-sudo/affine-earth-rs) | Rust `#![no_std]` crate + `cargo-affine` + negative `From<f64>` compile proof |
| 9 | [pg-affine-courts](https://github.com/gaiaftcl-sudo/pg-affine-courts) | PostgreSQL PGXS zero-float C extension (`affine_split_sweep`, `bigrat::float8` ban) + DuckDB / T-SQL / Oracle parity |
| 10 | [affine-drift-gate-action](https://github.com/gaiaftcl-sudo/affine-drift-gate-action) | GitHub/GitLab CI V8 Wasm zero-float & `filter=affine-vqz2` index gate (`@v1`) |

See also: [Release Validation Test Suite](Release-Validation-Test-Suite) · [Fault Gate Troubleshooting](Fault-Gate-Troubleshooting)
