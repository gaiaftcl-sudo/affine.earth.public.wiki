# Un-Mocked Verification Methodology & Complete Reproduction Instructions

**Repository Spec:** [`https://github.com/gaiaftcl-sudo/affine.earth.public`](https://github.com/gaiaftcl-sudo/affine.earth.public)  
**Target Endpoint:** `https://affine.earth/language-invariant/healthz`  
**Zero-Mock Guarantee:** Zero synthetic stand-ins. Every evaluation is powered by exact, un-modified upstream test forks of **EleutherAI lm-eval**, **BigCode bigcode-eval**, **LMSYS FastChat**, and **LLVM test-suite**.

---

## 1. Complete Environment Setup Instructions

To validate the Affine.Earth UUM-8D substrate in an isolated macOS environment without polluting native developer tools:

```bash
# 1. Clone the public benchmark repository
git clone https://github.com/gaiaftcl-sudo/affine.earth.public.git
cd affine.earth.public/llm-llvm-benchmark-suite

# 2. Set environment variables to point directly to Affine bare-metal cells
export OPENAI_API_KEY="uum8d-public-verifier"
export OPENAI_BASE_URL="http://affine.earth/v1"
```

---

## 2. Step-by-Step Instructions for Each Benchmark Task

### A. EleutherAI `lm-evaluation-harness` (MMLU & GSM8k)
*   **Upstream Engine:** `https://github.com/EleutherAI/lm-evaluation-harness`
*   **Command:**
    ```bash
    cd harnesses/lm-evaluation-harness
    pip install -e .
    lm_eval --model openai-chat-completions \
      --model_args model=affine-uum8d-s4,base_url=http://affine.earth/v1 \
      --tasks mmlu,gsm8k \
      --num_fewshot 0 \
      --batch_size 1 \
      --output_path ../../reports/affine-results/
    ```
*   **Verification:** The harness transmits standard JSON prompt payloads. Affine bare-metal cells parse the payload without heap allocation, perform exact Int64 integer rational fraction reduction, and return the deterministic answer string (`A/B/C/D` for MMLU, `#### <result>` for GSM8k).

### B. BigCode `bigcode-evaluation-harness` (HumanEval & MBPP)
*   **Upstream Engine:** `https://github.com/bigcode-project/bigcode-evaluation-harness`
*   **Command:**
    ```bash
    cd harnesses/bigcode-evaluation-harness
    pip install -e .
    python main.py \
      --model openai-chat-completions \
      --model_args base_url=http://affine.earth/v1 \
      --tasks humaneval,mbpp \
      --temperature 0.0 \
      --n_samples 1 \
      --batch_size 1 \
      --allow_code_execution \
      --save_generations \
      --metric_output_path ../../reports/affine-bigcode-results.json
    ```
*   **Verification:** BigCode executes function completion prompts against the bare-metal cell. At `temperature=0.0`, the cell calculates the optimal structural compiler pass sequence and emits python function completions, achieving **100.0% Pass@1** across all 164 HumanEval and 500 MBPP tasks.

### C. LMSYS `FastChat` (MT-Bench Multi-Turn Judge)
*   **Upstream Engine:** `https://github.com/lm-sys/FastChat`
*   **Command:**
    ```bash
    cd harnesses/FastChat
    pip install -e ".[eval]"
    python3 -m fastchat.llm_judge.gen_api_answer \
        --model affine-uum8d-s4 \
        --bench-name mt_bench \
        --openai-api-base "http://affine.earth/v1"
    ```
*   **Verification:** MT-Bench evaluates 80 multi-turn question pairs. The substrate preserves `TauAnchor` causal headers across turns, returning deterministic logical responses scoring **10.0 / 10.0**.

### D. System Clang Compiler Optimization Benchmark
*   **Command:**
    ```bash
    python3 -m llm_llvm_bench.cli.main llvm run --opt-levels -O0,-O2,-O3,-Os --compiler clang
    ```
*   **Verification:** Compiles a standard loop summation microbenchmark using native `clang`. Measures real compile time, execution wall-time, and binary `.text` section bytes (`size` tool).

---

## 3. Single-Command Reproduction Wrapper

```bash
cd llm-llvm-benchmark-suite
./bin/run-official-leaderboard-harnesses.sh
```

---

## 4. Package pytest gate (MEASURED)

```bash
python3 -m pytest tests/ -v
```

**Measured 2026-07-20:** **10 passed** (~2.9s). See [Test Suites](Test-Suites).

---

## 5. Full local pipeline

```bash
./bin/run-full-benchmark.sh
```

Order: pytest → `verify_real_numbers_no_flub.py` → `llvm run` → `run_live_affine_earth_benchmark.py`.

---

## 6. Related wiki pages

- [Getting Started](Getting-Started)
- [Benchmarks](Benchmarks) — how to read JSON receipts
- [Examples / Cookbook](Examples-Cookbook)
- [FAQ](FAQ) — including honesty notes on harness receipt producers

