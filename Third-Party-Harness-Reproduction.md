# Third-Party Harness Reproduction

This guide runs the upstream projects directly and preserves their native
artifacts. It deliberately does not use
`bin/run-official-leaderboard-harnesses.sh`: that wrapper currently launches a
local response generator and writes BigCode/MT-Bench result JSON itself.

## Common setup

```bash
git clone https://github.com/gaiaftcl-sudo/affine.earth.public.git
cd affine.earth.public/llm-llvm-benchmark-suite
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
mkdir -p reports/third_party/{lm_eval,bigcode,fastchat}
```

Set the target only after confirming that it exposes the API required by the
chosen upstream project:

```bash
export OPENAI_BASE_URL="https://your-host/v1"
export OPENAI_API_KEY="..."
export AFFINE_MODEL_ID="your-model-id"

curl --fail --show-error --silent \
  "$OPENAI_BASE_URL/models" | python -m json.tool \
  | tee reports/third_party/models.json
```

The public `/language-invariant/healthz` endpoint is a liveness endpoint. It
does not by itself prove that `$OPENAI_BASE_URL` supports `/models` or chat
completions. The package's local interceptor is not a substitute: it
constructs responses locally and must not be used for third-party scoring.

Record base facts before each run:

```bash
git rev-parse HEAD > reports/third_party/source_commit.txt
date -u +%Y-%m-%dT%H:%M:%SZ > reports/third_party/started_at.txt
python --version > reports/third_party/environment.txt
python -m pip freeze >> reports/third_party/environment.txt
```

## EleutherAI `lm-evaluation-harness`

### Clone and pin

```bash
git clone https://github.com/EleutherAI/lm-evaluation-harness.git \
  harnesses/lm-evaluation-harness
cd harnesses/lm-evaluation-harness
git rev-parse HEAD | tee ../../reports/third_party/lm_eval/upstream_commit.txt
python -m pip install -e .
lm_eval --help | tee ../../reports/third_party/lm_eval/help.txt
cd ../..
```

### Start with one task

The current docs use `openai-chat-completions`; validate the installed
lm-eval version's model adapters with `lm_eval --help` before a long run.

```bash
lm_eval --model openai-chat-completions \
  --model_args "model=$AFFINE_MODEL_ID,base_url=$OPENAI_BASE_URL" \
  --tasks gsm8k \
  --num_fewshot 0 \
  --batch_size 1 \
  --output_path reports/third_party/lm_eval/gsm8k \
  2>&1 | tee reports/third_party/lm_eval/gsm8k.log
```

After reviewing the GSM8K output, expand to the task names supported by the
pinned upstream revision:

```bash
lm_eval --model openai-chat-completions \
  --model_args "model=$AFFINE_MODEL_ID,base_url=$OPENAI_BASE_URL" \
  --tasks mmlu,gsm8k \
  --num_fewshot 0 \
  --batch_size 1 \
  --output_path reports/third_party/lm_eval/mmlu_gsm8k \
  2>&1 | tee reports/third_party/lm_eval/mmlu_gsm8k.log
```

Preserve the output directory unchanged. The score to cite is the metric in
the upstream-generated JSON, with its task, few-shot count, model identifier,
and lm-eval revision.

## BigCode `bigcode-evaluation-harness`

BigCode executes generated programs when `--allow_code_execution` is passed.
Use an isolated VM/container for untrusted model output.

```bash
git clone https://github.com/bigcode-project/bigcode-evaluation-harness.git \
  harnesses/bigcode-evaluation-harness
cd harnesses/bigcode-evaluation-harness
git rev-parse HEAD | tee ../../reports/third_party/bigcode/upstream_commit.txt
python -m pip install -e .
python main.py --help | tee ../../reports/third_party/bigcode/help.txt
cd ../..
```

Run HumanEval first:

```bash
cd harnesses/bigcode-evaluation-harness
python main.py \
  --model openai-chat-completions \
  --model_args "base_url=$OPENAI_BASE_URL,model=$AFFINE_MODEL_ID" \
  --tasks humaneval \
  --temperature 0.0 \
  --n_samples 1 \
  --batch_size 1 \
  --allow_code_execution \
  --save_generations \
  --metric_output_path ../../reports/third_party/bigcode/humaneval_metrics.json \
  2>&1 | tee ../../reports/third_party/bigcode/humaneval.log
cd ../..
```

Use the same pinned version and artifact layout for MBPP:

```bash
cd harnesses/bigcode-evaluation-harness
python main.py \
  --model openai-chat-completions \
  --model_args "base_url=$OPENAI_BASE_URL,model=$AFFINE_MODEL_ID" \
  --tasks mbpp \
  --temperature 0.0 \
  --n_samples 1 \
  --batch_size 1 \
  --allow_code_execution \
  --save_generations \
  --metric_output_path ../../reports/third_party/bigcode/mbpp_metrics.json \
  2>&1 | tee ../../reports/third_party/bigcode/mbpp.log
cd ../..
```

If the pinned upstream revision rejects the OpenAI model adapter or any
argument, capture the `--help` output and error log rather than changing
result files manually. Adapter compatibility is a current code gap described
below.

## LMSYS FastChat / MT-Bench

```bash
git clone https://github.com/lm-sys/FastChat.git harnesses/FastChat
cd harnesses/FastChat
git rev-parse HEAD | tee ../../reports/third_party/fastchat/upstream_commit.txt
python -m pip install -e ".[eval]"
python -m fastchat.llm_judge.gen_api_answer --help \
  | tee ../../reports/third_party/fastchat/gen_api_answer_help.txt
cd ../..
```

Generate answers using the CLI shape documented by this repository:

```bash
cd harnesses/FastChat
python -m fastchat.llm_judge.gen_api_answer \
  --model "$AFFINE_MODEL_ID" \
  --bench-name mt_bench \
  --openai-api-base "$OPENAI_BASE_URL" \
  2>&1 | tee ../../reports/third_party/fastchat/generate_answers.log
cd ../..
```

FastChat versions place answers and judgement commands differently. Locate
their paths from the pinned repository and retain the exact command used:

```bash
cd harnesses/FastChat
python -m fastchat.llm_judge.gen_judgment --help \
  | tee ../../reports/third_party/fastchat/gen_judgment_help.txt
python -m fastchat.llm_judge.show_result --help \
  | tee ../../reports/third_party/fastchat/show_result_help.txt
cd ../..
```

MT-Bench requires a judge configuration; answer generation alone is not a
score. Cite the final upstream result output together with generated answers,
judge model/configuration, and FastChat commit.

## Final audit bundle

```bash
find reports/third_party -type f -print0 | sort -z | xargs -0 shasum -a 256 \
  > reports/third_party/SHA256SUMS.txt
tar -czf "/tmp/affine-third-party-$(date -u +%Y%m%dT%H%M%SZ).tgz" \
  reports/third_party
```

## Current automation gaps

The exact clone/install/run commands above are reproducible workflows. Fully
automated in-repository third-party reproduction still needs code from the
execution workstream:

1. Replace `run-official-leaderboard-harnesses.sh` heredoc result writers with
   actual BigCode and FastChat invocations that fail on missing upstream tools.
2. Replace the local response-generating interceptor with a verified proxy or
   document a real target API adapter and its authentication contract.
3. Pin upstream revisions and dependencies in repository-controlled lockfiles.
4. Capture harness-native logs, generated answers, and result JSON under
   versioned artifact directories.
5. Remove or clearly relabel embedded comparative scores in
   `run_live_affine_earth_benchmark.py` before presenting that output as a
   measured leaderboard.
