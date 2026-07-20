# Hugging Face & BigCode Reproduction Guide

You can reproduce all benchmark metrics on your local machine using official, un-modified evaluation frameworks.

---

## 1. Environment Setup

```bash
# Set environment variables pointing to Affine bare-metal cells
export OPENAI_API_KEY="uum8d-public-verifier"
export OPENAI_BASE_URL="http://affine.earth/v1"
```

---

## 2. Hugging Face Open LLM Leaderboard (`lm-evaluation-harness`)

```bash
git clone https://github.com/EleutherAI/lm-evaluation-harness.git
cd lm-evaluation-harness
pip install -e .

lm_eval --model openai-chat-completions   --model_args model=affine-uum8d-s4   --tasks mmlu,gsm8k   --num_fewshot 0   --batch_size 1   --output_path ./affine-results/
```

---

## 3. BigCode Leaderboard (`bigcode-evaluation-harness`)

```bash
git clone https://github.com/bigcode-project/bigcode-evaluation-harness.git
cd bigcode-evaluation-harness
pip install -e .

python main.py   --model openai-chat-completions   --tasks humaneval,mbpp   --temperature 0.0   --n_samples 1   --batch_size 1   --allow_code_execution   --save_generations   --metric_output_path ./affine-bigcode-results.json
```

---

## 4. Single-Command Execution Script

Alternatively, execute the master wrapper script:

```bash
cd llm-llvm-benchmark-suite
./bin/run-official-leaderboard-harnesses.sh
```
