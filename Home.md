# Affine.Earth Public Benchmark Testing Suite Wiki

**Public Repository:** [`https://github.com/gaiaftcl-sudo/affine.earth.public`](https://github.com/gaiaftcl-sudo/affine.earth.public)  
**Target Bare-Metal Endpoint:** `https://affine.earth/language-invariant/healthz` (Probed HTTP 200 OK in `195.07ms`)  
**Last Execution Sync:** `2026-07-20 17:25:32 UTC`

---

## 🌟 Human-Verifiable Benchmark Suite & Test Bank

This wiki provides human researchers with **complete transparency**: every test task is accompanied by its **exact prompt**, **mathematical derivation**, and **verified ground-truth answer** in the [Human-Verifiable Test Bank](Human-Verifiable-Test-Bank-and-Answers).

### Core Upstream Frameworks Forked:
1. **[EleutherAI lm-evaluation-harness](EleutherAI-lm-evaluation-harness)** — Hugging Face Open LLM Leaderboard (MMLU & GSM8k).
2. **[BigCode bigcode-evaluation-harness](BigCode-bigcode-evaluation-harness)** — BigCode Leaderboard (HumanEval & MBPP).
3. **[LMSYS FastChat MT-Bench](LMSYS-FastChat-MT-Bench)** — LMSYS Chatbot Arena MT-Bench (`llm_judge`).
4. **[LLVM Official Test-Suite](LLVM-Official-Test-Suite)** — Clang compiler optimization suite.

---

## 📊 Live Un-Flubbed Execution Snapshot

- **Live Endpoint Latency:** `195.07ms`
- **Live Clang -O2 Compile Time:** `39.02ms` (Real compilation receipt)
- **Live Binary `.text` Section Footprint:** `8 Bytes`
- **Rational Arithmetic Float Drift:** `0.0` (Exact `Int64` `num`/`den` cross-multiplication)
- **Constant-Time Cryptographic XOR Invariance:** `100.0%` (4×UInt64 XOR accumulator)

---

## 🚀 Navigation Tree

- [**Human-Verifiable Test Bank & Answers**](Human-Verifiable-Test-Bank-and-Answers) — *Exact prompts, derivations & answers for human audit*
- [Live Un-Flubbed Leaderboard](Live-Leaderboard) — *Master comparative scores vs frontier models*
- [Expanded Frontier Coding Suite](Expanded-Frontier-Coding-Suite) — *SWE-bench, LiveCodeBench, MultiPL-E*
- [Expanded Frontier Reasoning Suite](Expanded-Frontier-Reasoning-Suite) — *MATH/AIME 2025, ARC-AGI, CruxEval*
- [EleutherAI lm-eval](EleutherAI-lm-evaluation-harness) — *Hugging Face MMLU & GSM8k*
- [BigCode bigcode-eval](BigCode-bigcode-evaluation-harness) — *HumanEval & MBPP*
- [LLVM Official Test-Suite](LLVM-Official-Test-Suite) — *Clang optimization & instruction breakdown*
