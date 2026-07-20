# BigCode `bigcode-evaluation-harness`

Upstream: <https://github.com/bigcode-project/bigcode-evaluation-harness>  
Pinned revision: `v0.1.0`

Install the official release:

```bash
git clone --branch v0.1.0 --depth 1 \
  https://github.com/bigcode-project/bigcode-evaluation-harness.git \
  harnesses/bigcode-evaluation-harness
python3 -m venv .venv/bigcode
. .venv/bigcode/bin/activate
python -m pip install --upgrade pip
python -m pip install -e harnesses/bigcode-evaluation-harness
```

The pinned upstream CLI directly evaluates a Hugging Face checkpoint/local
model path; it does not have a native OpenAI-compatible endpoint backend.
Set `BIGCODE_LOCAL_MODEL` in `.env.third-party-harnesses` and run:

```bash
AFFINE_HARNESS_ENV_FILE=.env.third-party-harnesses \
  ./bin/run-official-leaderboard-harnesses.sh --harness bigcode
```

This invokes upstream `main.py` for `humaneval,mbpp` and writes its metric
output to `reports/upstream/bigcode-results.json`. It enables BigCode's
`--allow_code_execution`; use an isolated sandbox because model completions are
executed by the evaluator.

To score real generations obtained elsewhere, set
`BIGCODE_GENERATIONS_PATH` to an existing file in BigCode's required generation
format. The wrapper passes that file to upstream `--load_generations_path` and
does not generate or alter its contents.

No Pass@k value is asserted until the upstream metric artifact exists.
