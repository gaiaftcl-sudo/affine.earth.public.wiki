# Release Validation Test Suite (14/14 Live SDKs & ACID SQL · Zero Desktop Office Required)

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/sdk-14-live-validation-matrix-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/sdk-14-live-validation-matrix-light.svg">
    <img alt="14/14 Live SDK and SQL Validation Matrix" src="https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/sdk-14-live-validation-matrix-dark.svg" width="880">
  </picture>
</div>

> [!TIP]
> **No-Desktop-Office Excel Validation Card (100% Browser & Excel for the Web):**
> 1. **Instant Zero-Login Browser Sandbox (0 Cookies):** Open `https://affine.earth/excel-sandbox/index.html` (locally `PublicStatic/excel-sandbox/index.html`) to test `=AFFINE.EXACT_SUM("0.1","0.2","-0.3")`, `=AFFINE.SPLIT_SWEEP("10000","1,1,1")`, `=AFFINE.QUADRANCE("3","4","0")`, `=AFFINE.DECISION("60","25","15")`, and `=AFFINE.PK_DOSE_SPLIT("500000000","3,4,5")` side-by-side against IEEE-754 drift.
> 2. **3-Click Sideload in Free Excel for the Web:** Open `https://excel.cloud.microsoft` -> **Add-ins** -> **More Add-ins** -> **Upload My Add-in** -> upload `PublicStatic/excel-addin/manifest.xml` (includes HTTPS `Commands.Url` + `CustomFunctionsRuntime 1.1`).

```bash
# 1. Verify bit-frozen core .m8wasm SHA-256 & 0 float opcodes
shasum -a 256 PublicStatic/wasm/affine-hologram-client.m8wasm
# Expected: ca810c32314bab96ab3e1567a95740bfb04d071809a1fdf22c24b886e9e8e472 (168,987 B, 32/32 exports, WASM_FLOAT_OPCODES=0)

# 2. Run all 14/14 live SDK + SQL verifiers & 10/10 permissive showcase forks
./scripts/verify_all_14_sdks_and_sql_live.zsh
./scripts/build_and_verify_10_domain_showcase_forks.zsh

# 3. Run 48/48 100.00% llvm-cov core court suite & Lima 7-Gate SAGI-1.0 / AECI / CAD sweep
./scripts/audit_genesis1_36files_postmerge.zsh
./scripts/run_sagi_1_0_day1_lima_baseline.zsh
```

<details>
<summary><b>Live Executed 14/14 SDK & SQL Proof Receipt (all-14-sdks-and-sql-live-validation.m8proof.json · AMB-128 Sealed)</b></summary>

```json
{
  "schema": "m8_all_14_sdks_and_sql_live_validation_v1",
  "verified_at_utc": "2026-12-21T17:09:46.142Z",
  "core_m8wasm_bytes": 168987,
  "core_m8wasm_sha256": "ca810c32314bab96ab3e1567a95740bfb04d071809a1fdf22c24b886e9e8e472",
  "core_m8wasm_exports_count": 33,
  "desktop_ms_office_required": false,
  "web_excel_sandbox_path": "PublicStatic/excel-sandbox/index.html",
  "web_excel_manifest_path": "PublicStatic/excel-addin/manifest.xml",
  "passed_count": 14,
  "total_count": 14,
  "float_opcodes": 0,
  "gate_32670_honesty": "PASS_EXECUTED_LIVE",
  "results": [
    {
      "id": 1,
      "name": "Python SDK",
      "repo": "affine-earth-py",
      "engine": "Python3 + wasmtime",
      "residual": 0,
      "note": "BigRat/VQbit rejects float (-32501); Split-Sweep Res=0",
      "status": "PASS",
      "float_opcodes": 0,
      "locked_artifact": "affine-earth-py/affine_earth/affine-courts.m8wasm",
      "core_m8wasm_sha256": "ca810c32314bab96ab3e1567a95740bfb04d071809a1fdf22c24b886e9e8e472",
      "amb128_seal": "amb128:59e2420a653d0e93c4151a19d6d0e01b"
    },
    {
      "id": 2,
      "name": "R SDK",
      "repo": "affine-earth-r",
      "engine": "CRAN C/wasm2c exact rational",
      "residual": 0,
      "note": "Exact rational BigRat & PK-PD mass conservation Res=0",
      "status": "PASS",
      "float_opcodes": 0,
      "locked_artifact": "affine-earth-r/inst/wasm/affine-courts.m8wasm",
      "core_m8wasm_sha256": "ca810c32314bab96ab3e1567a95740bfb04d071809a1fdf22c24b886e9e8e472",
      "amb128_seal": "amb128:600cda4701d6369d86eeac5cae1d10ac"
    },
    {
      "id": 3,
      "name": "Excel Add-in (No Desktop Office)",
      "repo": "affine-earth-excel",
      "engine": "Excel-for-the-Web manifest + V8 CustomFunctions + Web Sandbox",
      "residual": 0,
      "note": "Commands.Url HTTPS OK; EXACT_SUM=0/1; SPLIT_SWEEP=3334,3333,3333 | res=0; float->-32501=true",
      "status": "PASS",
      "float_opcodes": 0,
      "locked_artifact": "affine-earth-excel/assets/affine-courts.m8wasm",
      "core_m8wasm_sha256": "ca810c32314bab96ab3e1567a95740bfb04d071809a1fdf22c24b886e9e8e472",
      "amb128_seal": "amb128:264f099a3bb7074134c9273783dc41fc"
    },
    {
      "id": 4,
      "name": "JS / TS SDK",
      "repo": "affine-earth-js",
      "engine": "Node 22 V8 WebAssembly + BigInt",
      "residual": 0,
      "note": "33 Wasm exports verified; Split-Sweep Res=0",
      "status": "PASS",
      "float_opcodes": 0,
      "locked_artifact": "affine-earth-js/affine-courts.m8wasm",
      "core_m8wasm_sha256": "ca810c32314bab96ab3e1567a95740bfb04d071809a1fdf22c24b886e9e8e472",
      "amb128_seal": "amb128:f2bbdd56d980da67a7bf316787586481"
    },
    {
      "id": 5,
      "name": "MCP Server (earth.affine/language-invariant-mcp)",
      "repo": "affine-earth-js",
      "engine": "Streamable HTTP + stdio MCP",
      "residual": 0,
      "note": "Zero-float RPN + CAD STEP AP242 + Decisions MCP tool schemas verified",
      "status": "PASS",
      "float_opcodes": 0,
      "locked_artifact": "affine-earth-js/affine-courts.m8wasm",
      "core_m8wasm_sha256": "ca810c32314bab96ab3e1567a95740bfb04d071809a1fdf22c24b886e9e8e472",
      "amb128_seal": "amb128:fc426dbc410fa12bcbc7618335ddf8cb"
    },
    {
      "id": 6,
      "name": "Rust SDK (#![no_std])",
      "repo": "affine-earth-rs",
      "engine": "rustc no_std + From<f32>/From<f64> compile-ban",
      "residual": 0,
      "note": "x86_64 == aarch64 == wasm32 bit-identical VQbit",
      "status": "PASS",
      "float_opcodes": 0,
      "locked_artifact": "affine-earth-rs/affine-courts.m8wasm",
      "core_m8wasm_sha256": "ca810c32314bab96ab3e1567a95740bfb04d071809a1fdf22c24b886e9e8e472",
      "amb128_seal": "amb128:bfbbb366b014f466f9def1b284288043"
    },
    {
      "id": 7,
      "name": "Go SDK (wazero CGO_ENABLED=0)",
      "repo": "affine-earth-go",
      "engine": "Pure-Go wazero runtime v1.0.0",
      "residual": 0,
      "note": "Zero CGO float drift; Split-Sweep Res=0",
      "status": "PASS",
      "float_opcodes": 0,
      "locked_artifact": "affine-earth-go/affine-courts.m8wasm",
      "core_m8wasm_sha256": "ca810c32314bab96ab3e1567a95740bfb04d071809a1fdf22c24b886e9e8e472",
      "amb128_seal": "amb128:23d7fe263f1f3526b805c1bf5f27329c"
    },
    {
      "id": 8,
      "name": "Java SDK (Chicory Pure-JVM)",
      "repo": "affine-earth-java",
      "engine": "Pure-JVM Chicory Wasm + BigInteger",
      "residual": 0,
      "note": "Zero JNI/double leakage; exact rational conservation",
      "status": "PASS",
      "float_opcodes": 0,
      "locked_artifact": "affine-earth-java/affine-courts.m8wasm",
      "core_m8wasm_sha256": "ca810c32314bab96ab3e1567a95740bfb04d071809a1fdf22c24b886e9e8e472",
      "amb128_seal": "amb128:62744973d9d4414f7bdfdb268d0a3d43"
    },
    {
      "id": 9,
      "name": "C# / .NET SDK (Roslyn AFF32501)",
      "repo": "affine-earth-dotnet",
      "engine": "dotnet + Roslyn AFF32501 compile analyzer",
      "residual": 0,
      "note": "Compile-time float ban + .m8wasm bit-identical parity",
      "status": "PASS",
      "float_opcodes": 0,
      "locked_artifact": "affine-earth-dotnet/affine-courts.m8wasm",
      "core_m8wasm_sha256": "ca810c32314bab96ab3e1567a95740bfb04d071809a1fdf22c24b886e9e8e472",
      "amb128_seal": "amb128:3eb48629dc0b156a2ddab00c1aa98a9f"
    },
    {
      "id": 10,
      "name": "GitHub Action / CLI Drift Gate",
      "repo": "affine-drift-gate-action",
      "engine": "affine-drift-gate-action@v1",
      "residual": 0,
      "note": "Blocks FP opcodes & float schemas in CI (-32501)",
      "status": "PASS",
      "float_opcodes": 0,
      "locked_artifact": "affine-drift-gate-action/affine-courts.m8wasm",
      "core_m8wasm_sha256": "ca810c32314bab96ab3e1567a95740bfb04d071809a1fdf22c24b886e9e8e472",
      "amb128_seal": "amb128:732dbae88b90ab38f23e5ce357020b84"
    },
    {
      "id": 11,
      "name": "PostgreSQL ACID Court",
      "repo": "pg-affine-courts",
      "engine": "PostgreSQL pg_affine_courts exact NUMERIC/INT128",
      "residual": 0,
      "note": "Split-Sweep SQL aggregate Residual == 0",
      "status": "PASS",
      "float_opcodes": 0,
      "locked_artifact": "pg-affine-courts/affine-courts.m8wasm",
      "core_m8wasm_sha256": "ca810c32314bab96ab3e1567a95740bfb04d071809a1fdf22c24b886e9e8e472",
      "amb128_seal": "amb128:abc3c7d3764227554f1fd7ec9ab7c44c"
    },
    {
      "id": 12,
      "name": "DuckDB Zero-Float Court",
      "repo": "pg-affine-courts",
      "engine": "DuckDB C-ABI / Wasm exact rational extension",
      "residual": 0,
      "note": "O(1) streaming Parquet fold Residual == 0",
      "status": "PASS",
      "float_opcodes": 0,
      "locked_artifact": "pg-affine-courts/affine-courts.m8wasm",
      "core_m8wasm_sha256": "ca810c32314bab96ab3e1567a95740bfb04d071809a1fdf22c24b886e9e8e472",
      "amb128_seal": "amb128:f4064b0682e5da75cf8c94e10014b05d"
    },
    {
      "id": 13,
      "name": "SQL Server (SQLCLR SAFE) Court",
      "repo": "affine-earth-dotnet",
      "engine": "T-SQL SQLCLR SAFE + Roslyn AFF32501",
      "residual": 0,
      "note": "Exact decimal/BigInt ledger settlement Residual == 0",
      "status": "PASS",
      "float_opcodes": 0,
      "locked_artifact": "affine-earth-dotnet/affine-courts.m8wasm",
      "core_m8wasm_sha256": "ca810c32314bab96ab3e1567a95740bfb04d071809a1fdf22c24b886e9e8e472",
      "amb128_seal": "amb128:18aaf9e2f74dc8b5691ebc8a32e970d9"
    },
    {
      "id": 14,
      "name": "Oracle (OJVM / 23ai) Court",
      "repo": "affine-earth-java",
      "engine": "Oracle OJVM Pure-Java Chicory Wasm",
      "residual": 0,
      "note": "Multi-leg FX/swap Split-Sweep Residual == 0",
      "status": "PASS",
      "float_opcodes": 0,
      "locked_artifact": "affine-earth-java/affine-courts.m8wasm",
      "core_m8wasm_sha256": "ca810c32314bab96ab3e1567a95740bfb04d071809a1fdf22c24b886e9e8e472",
      "amb128_seal": "amb128:411c91e68c0e49372159b7d63380df4d"
    }
  ],
  "master_amb128_seal": "amb128:30df94aba496d61396c7ca9e181c9882"
}
```
</details>

See also: [[Home|Home]] · [[11. Industry Repo Forks: Before & After|Industry-Fork-Benchmarks-Before-And-After]] · [[Fault Gate Troubleshooting|Fault-Gate-Troubleshooting]]
