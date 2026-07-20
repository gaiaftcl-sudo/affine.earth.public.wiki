# LMSYS `FastChat` (MT-Bench) Integration

**Upstream Repository:** [`https://github.com/lm-sys/FastChat`](https://github.com/lm-sys/FastChat)  
**Role:** Official evaluation engine for the LMSYS Chatbot Arena MT-Bench (Multi-Turn Benchmark).  
**Local clone:** `harnesses/FastChat/`  
**Receipt path:** `reports/affine-mt-bench-results.json`  
**Related:** [Examples / Cookbook §19](Examples-Cookbook#19-fastchat-mt-bench-answer-generation-manual) · [FAQ](FAQ)

---

## 1. Setup & Environment Isolation

```bash
git clone https://github.com/lm-sys/FastChat.git harnesses/FastChat
cd harnesses/FastChat
pip install -e ".[eval]"
```

---

## 2. Direct upstream answer generation

```bash
export OPENAI_API_KEY="uum8d-public-verifier"
export OPENAI_BASE_URL="https://your-compatible-host/v1"
export AFFINE_MODEL_ID="your-model-id"

# This generates answers; it does not judge them.
python3 -m fastchat.llm_judge.gen_api_answer \
    --model "$AFFINE_MODEL_ID" \
    --bench-name mt_bench \
    --openai-api-base "$OPENAI_BASE_URL" \
    2>&1 | tee ../../reports/third_party/fastchat/generate_answers.log
```

---

## 3. Verification boundary

The current wrapper writes `affine-mt-bench-results.json` through a shell
heredoc, so it is not a FastChat judgement artifact. MT-Bench needs a separate
judge invocation and result display using the pinned FastChat revision. Keep
the generated answers, judge configuration, logs, and final result output
together before citing a score.

Full setup and the current integration gap are documented in
[Third-Party Harness Reproduction](Third-Party-Harness-Reproduction).
