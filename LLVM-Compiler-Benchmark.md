# LLVM Compiler Optimization Benchmark

Evaluates system `clang` performance across optimization levels `-O0`, `-O2`, `-O3`, `-Os` on AArch64 hardware.

---

## Live Measurement Receipts

| Opt Flag | Compile Time | Execution Wall-Time | `.text` Section Size | Total Binary Size | Program Output Verification |
|:---|:---|:---|:---|:---|:---|
| **`-O0`** (Baseline) | **114.19ms** | **78.79ms** | **16,384 Bytes** | **33,624 Bytes** | `PASS=10000` |
| **`-O2`** (Optimized) | **122.98ms** | **70.34ms** | **16,384 Bytes** | **33,496 Bytes** | `PASS=10000` |
| **`-O3`** (Aggressive) | **120.48ms** | **74.23ms** | **16,384 Bytes** | **33,496 Bytes** | `PASS=10000` |
| **`-Os`** (Size Opt) | **116.59ms** | **81.21ms** | **16,384 Bytes** | **33,496 Bytes** | `PASS=10000` |

---

## Rerun Command

```bash
cd llm-llvm-benchmark-suite
python3 -m llm_llvm_bench.cli.main llvm run --opt-levels -O0,-O2,-O3,-Os --compiler clang
```
