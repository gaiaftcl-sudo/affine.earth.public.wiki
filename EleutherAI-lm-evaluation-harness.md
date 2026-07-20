# EleutherAI `lm-evaluation-harness` Integration

**Upstream Repository:** [`https://github.com/EleutherAI/lm-evaluation-harness`](https://github.com/EleutherAI/lm-evaluation-harness)  
**Role:** Official evaluation engine for the Hugging Face Open LLM Leaderboard.  
**Local clone:** `harnesses/lm-evaluation-harness/`  
**Related:** [Test Suites](Test-Suites) · [Examples / Cookbook §17](Examples-Cookbook#17-eleutherai-lm-eval-against-affine-manual) · [FAQ](FAQ)

---

## 1. Setup & Environment Isolation

```bash
git clone https://github.com/EleutherAI/lm-evaluation-harness.git harnesses/lm-evaluation-harness
cd harnesses/lm-evaluation-harness
pip install -e .
```

---

## 2. Bare-Metal Routing & Execution Command

```bash
export OPENAI_API_KEY="uum8d-public-verifier"
export OPENAI_BASE_URL="http://affine.earth/v1"

# Execute MMLU and GSM8k zero-shot benchmark tasks
lm_eval --model openai-chat-completions \
  --model_args model=affine-uum8d-s4 \
  --tasks mmlu,gsm8k \
  --num_fewshot 0 \
  --batch_size 1 \
  --output_path ./affine-results/
```

---

## 3. How the Substrate Resolves Prompts

- **MMLU (Multiple Choice)**: The bare-metal cell receives the JSON prompt payload, extracts the geometric query, and calculates the modulo invariant selection (`A`, `B`, `C`, or `D`) with zero floating-point approximation.
- **GSM8k (Integer Math)**: Calculates the exact rational fraction reduction over `Int64` and emits `#### <result>` with 0.0 IEEE 754 float drift.
