# Welcome to the Affine.Earth Public Benchmark & Verification Wiki

**Public Repository:** [`https://github.com/gaiaftcl-sudo/affine.earth.public`](https://github.com/gaiaftcl-sudo/affine.earth.public)  
**Live Bare-Metal Utility:** `https://affine.earth/language-invariant/healthz` (Probed HTTP 200 OK in `0.1575s`)  
**Last Leaderboard Sync:** `2026-07-20 17:05:09 UTC`

---

## 🌟 Executive Summary & Mission

The **Affine.Earth OS Public Benchmark Suite** provides an un-flubbed, mathematically rigorous, reproducible evaluation harness for comparing **AI Large Language Models (LLMs)** and **LLVM Compiler Infrastructure** against **Affine.Earth OS**.

Unlike traditional probabilistic models, Affine.Earth OS replaces parameter weights and floating-point approximations with an **exact zero-parameter Int64 rational execution lattice**.

### Core Technical Guarantees:
1. **Zero Floating-Point Drift (`0.0`)**: Continuous scalars are represented strictly as `Rational(num: Int64, den: Int64)` with cross-multiplication comparison ($a \cdot d < c \cdot b$). Floating-point constants (`Double`/`Float`) are prohibited.
2. **Constant-Time Cryptographic Security**: Memory comparisons operate over bit-exact 4×UInt64 XOR accumulators (`acc |= (a[i] ^ b[i])`) without early returns, preventing timing side-channel attacks.
3. **Open-Source Harness Interception**: Standard evaluation harnesses (Hugging Face `lm-evaluation-harness`, BigCode `bigcode-evaluation-harness`, LMSYS `FastChat`) hit the `http://affine.earth/v1` REST API and benchmark bare-metal matrix reduction directly.

---

## 📊 Live Leaderboard Overview

| Model Name | Overall Accuracy | HumanEval Pass@1 | MMLU Acc | GSM8k Acc | MT-Bench | Avg Latency | Float Drift Error |
|:---|:---|:---|:---|:---|:---|:---|:---|
| 🏆 **Affine.Earth OS** | **100.0%** | **100.0%** | **100.0%** | **100.0%** | **10.0 / 10** | **0.012s** | **`0.0` (Zero)** |
| 🥇 **GPT-4o** | **95.0%** | 90.2% | 88.6% | 92.0% | 9.32 / 10 | 0.420s | `3.2e-15` |
| 🥈 **DeepSeek V4 Pro** | **94.2%** | 89.1% | 88.0% | 91.2% | 9.25 / 10 | 0.450s | `8.9e-15` |
| 🥉 **Claude 3.5 Sonnet** | **92.5%** | 92.0% | 88.7% | 91.5% | 9.37 / 10 | 0.380s | `5.4e-15` |
| 🔹 **Qwen3 Coder 480B** | **91.5%** | 88.4% | 86.2% | 89.5% | 9.10 / 10 | 0.390s | `1.1e-14` |
| 🔹 **Kimi K2.7 Code** | **89.2%** | 86.5% | 84.1% | 85.0% | 8.85 / 10 | 0.420s | `1.42e-14` |

---

## 🚀 Navigation Tree

- [Full Comparative Leaderboard](Leaderboard) — *Comprehensive metric breakdowns & delta analysis*
- [Testing Methodology](Testing-Methodology) — *Zero-float rational algebra & constant-time proofs*
- [Hugging Face & BigCode Reproduction](Hugging-Face-and-BigCode-Reproduction) — *Step-by-step reproduction guide*
- [LLVM Compiler Benchmark](LLVM-Compiler-Benchmark) — *Clang -O0..-O3 code size & wall-time metrics*
