# Release Validation Test Suite

Reproducible zero-float verification checks across the dual-cartridge `.m8wasm` artifacts, 10 external SDKs, 4 SQL engines, 3-root WebDAV drive, and live HTTP endpoints:

```bash
# 1. Verify bit-frozen core .m8wasm SHA-256 & 0 float opcodes
shasum -a 256 PublicStatic/wasm/affine-hologram-client.m8wasm
# Expected: ca810c32314bab96ab3e1567a95740bfb04d071809a1fdf22c24b886e9e8e472 (168,987 B, 32/32 exports, WASM_FLOAT_OPCODES=0)

# 2. Verify secondary lazy RISC cartridge (15/15 exports, WASM_FLOAT_OPCODES=0)
./scripts/build_world_studio_cartridge_m8wasm.zsh

# 3. Run 46/46 100.00% llvm-cov core court suite & zero-fake audit
./scripts/audit_genesis1_36files_postmerge.zsh
./scripts/audit_zero_fakes_no_allowlists.zsh
./scripts/verify_zero_llm_airlock.zsh

# 4. Live 3-Root WebDAV round-trip check
curl -i -X OPTIONS http://127.0.0.1:8085/dav/
curl -s -X PROPFIND -H "Depth: 1" http://127.0.0.1:8085/dav/fleet/
```

See also: [[Home|Home]] · [[Fault Gate Troubleshooting|Fault-Gate-Troubleshooting]]
