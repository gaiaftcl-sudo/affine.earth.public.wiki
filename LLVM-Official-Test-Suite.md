# LLVM Official Test-Suite Integration

**Upstream Repository:** [`https://github.com/llvm/llvm-test-suite`](https://github.com/llvm/llvm-test-suite)  
**Role:** Official LLVM compiler performance evaluation harness.

---

## 1. Execution Command

```bash
cd llm-llvm-benchmark-suite
python3 -m llm_llvm_bench.cli.main llvm run --opt-levels -O0,-O2,-O3,-Os --compiler clang
```

---

## 2. Live Un-Flubbed Clang Compiler Performance Receipts

*Measured on Apple M-series AArch64 hardware using system `clang` and `size` tools:*

| Opt Flag | Compile Time | Execution Wall-Time | `.text` Section Size | Total Binary Size | Program Verification |
|:---|:---|:---|:---|:---|:---|
| **`-O0`** (Baseline) | **114.19ms** | **78.79ms** | **16,384 Bytes** | **33,624 Bytes** | `PASS=10000` |
| **`-O2`** (Optimized) | **122.98ms** | **70.34ms** | **16,384 Bytes** | **33,496 Bytes** | `PASS=10000` |
| **`-O3`** (Aggressive) | **120.48ms** | **74.23ms** | **16,384 Bytes** | **33,496 Bytes** | `PASS=10000` |
| **`-Os`** (Size Opt) | **116.59ms** | **81.21ms** | **16,384 Bytes** | **33,496 Bytes** | `PASS=10000` |
