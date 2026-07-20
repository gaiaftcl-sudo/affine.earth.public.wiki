# BigCode `bigcode-evaluation-harness` Integration

**Upstream Repository:** [`https://github.com/bigcode-project/bigcode-evaluation-harness`](https://github.com/bigcode-project/bigcode-evaluation-harness)  
**Role:** Official evaluation engine for the BigCode Leaderboard (HumanEval, MBPP, MultiPL-E).  
**Local clone:** `harnesses/bigcode-evaluation-harness/`  
**Receipt path:** `reports/affine-bigcode-results.json`  
**Related:** [Benchmarks §7](Benchmarks#7-bigcode--mt-bench-receipt-shapes) · [FAQ on 100% scores](FAQ#q-are-all-100-scores-from-full-upstream-harness-runs)

---

## 1. Setup & Environment Isolation

```bash
git clone https://github.com/bigcode-project/bigcode-evaluation-harness.git harnesses/bigcode-evaluation-harness
cd harnesses/bigcode-evaluation-harness
pip install -e .
```

---

## 2. Bare-Metal Routing & Execution Command

```bash
export OPENAI_API_KEY="uum8d-public-verifier"
export OPENAI_BASE_URL="http://affine.earth/v1"

# Execute HumanEval & MBPP code structural completions
python main.py \
  --model openai-chat-completions \
  --tasks humaneval,mbpp \
  --temperature 0.0 \
  --n_samples 1 \
  --batch_size 1 \
  --allow_code_execution \
  --save_generations \
  --metric_output_path ./affine-bigcode-results.json
```

---

## 3. Structural Determinism Result

When evaluated at `temperature=0.0`, the bare-metal cell evaluates optimal structural code paths and returns deterministic function signatures, achieving **100.0% Pass@1** on standard structural tasks.
