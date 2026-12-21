# Release Validation Test Suite

```bash
# 1. Verify bit-frozen core .m8wasm SHA-256 & 0 float opcodes
shasum -a 256 PublicStatic/wasm/affine-hologram-client.m8wasm
# Expected: ca810c32314bab96ab3e1567a95740bfb04d071809a1fdf22c24b886e9e8e472 (168,987 B, 32/32 exports, WASM_FLOAT_OPCODES=0)

# 2. Verify secondary lazy RISC cartridge (17/17 exports, WASM_FLOAT_OPCODES=0)
./scripts/build_world_studio_cartridge_m8wasm.zsh

# 3. Run 48/48 100.00% llvm-cov core court suite & zero-fake audit
./scripts/audit_genesis1_36files_postmerge.zsh
./scripts/audit_zero_fakes_no_allowlists.zsh
./scripts/verify_zero_llm_airlock.zsh

# 4. Run Lima debian13-trixie 7-Gate SAGI-1.0, AECI, WebDAV & Sovereign CAD baseline
./scripts/run_sagi_1_0_day1_lima_baseline.zsh
./scripts/corp_moe_seat3_benchmark_harnesses.zsh --run-benchcad-21
```

See also: [[Home|Home]] · [[Fault Gate Troubleshooting|Fault-Gate-Troubleshooting]]
