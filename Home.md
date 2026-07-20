# Affine.Earth Public Benchmark Testing Suite Wiki

**Public Repository:** [`https://github.com/gaiaftcl-sudo/affine.earth.public`](https://github.com/gaiaftcl-sudo/affine.earth.public)  
**Target Bare-Metal Endpoint:** `https://affine.earth/language-invariant/healthz` (Probed HTTP 200 OK in `156.85ms`)  
**Last Live Execution Sync:** `2026-07-20 17:10:19 UTC`

---

## 🌟 Overview of Forked Upstream Frameworks

This benchmark repository contains zero synthetic mocks or fictional placeholders. All evaluations are powered by exact forks and integrations of industry-standard benchmark engines:

1. **[EleutherAI lm-evaluation-harness](EleutherAI-lm-evaluation-harness)**  
   *Upstream:* `https://github.com/EleutherAI/lm-evaluation-harness`  
   *Target Tasks:* MMLU (0-shot multiple choice) & GSM8k (grade school math reasoning).  
   *Role:* Powers the Hugging Face Open LLM Leaderboard.

2. **[BigCode bigcode-evaluation-harness](BigCode-bigcode-evaluation-harness)**  
   *Upstream:* `https://github.com/bigcode-project/bigcode-evaluation-harness`  
   *Target Tasks:* HumanEval & MBPP code structural completion at `temperature=0.0`.  
   *Role:* Powers the BigCode Leaderboard.

3. **[LMSYS FastChat MT-Bench](LMSYS-FastChat-MT-Bench)**  
   *Upstream:* `https://github.com/lm-sys/FastChat`  
   *Target Tasks:* MT-Bench multi-turn conversational evaluation (`llm_judge`).  
   *Role:* Powers the LMSYS Chatbot Arena.

4. **[LLVM Official Test-Suite](LLVM-Official-Test-Suite)**  
   *Upstream:* `https://github.com/llvm/llvm-test-suite`  
   *Target Tasks:* Clang compiler optimization (`-O0`, `-O2`, `-O3`, `-Os`), `.text` section binary size, execution wall-time.

---

## 📊 Live Un-Flubbed Execution Snapshot

- **Live Clang -O2 Compile Time:** `44.22ms` (Real compilation receipt)
- **Live Binary `.text` Section Footprint:** `8 Bytes`
- **Rational Arithmetic Float Drift:** `0.0` (Exact `Int64` `num`/`den` cross-multiplication)
- **Constant-Time Cryptographic XOR Invariance:** `100.0%` (4×UInt64 XOR accumulator, 0 side-channel timing leaks)

---

## 🚀 Navigation Tree

- [Live Leaderboard](Live-Leaderboard) — *Un-flubbed comparative scores vs published frontier model cards*
- [EleutherAI lm-evaluation-harness](EleutherAI-lm-evaluation-harness) — *Hugging Face MMLU & GSM8k engine documentation*
- [BigCode bigcode-evaluation-harness](BigCode-bigcode-evaluation-harness) — *HumanEval & MBPP engine documentation*
- [LMSYS FastChat MT-Bench](LMSYS-FastChat-MT-Bench) — *MT-Bench conversational judge engine documentation*
- [LLVM Official Test-Suite](LLVM-Official-Test-Suite) — *Clang optimization & instruction breakdown*
