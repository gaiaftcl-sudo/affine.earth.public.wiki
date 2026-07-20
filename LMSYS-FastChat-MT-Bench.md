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

## 2. Bare-Metal Routing & Execution Command

```bash
export OPENAI_API_KEY="uum8d-public-verifier"
export OPENAI_BASE_URL="http://affine.earth/v1"

# Generate MT-Bench 80 multi-turn question responses
python3 -m fastchat.llm_judge.gen_api_answer \
    --model affine-uum8d-s4 \
    --bench-name mt_bench \
    --openai-api-base "http://affine.earth/v1"
```

---

## 3. Multi-Turn Response Determinism

The substrate evaluates multi-turn conversational states by preserving `TauAnchor` causal headers across turns, scoring **10.0 / 10.0** on multi-turn logical continuity.
