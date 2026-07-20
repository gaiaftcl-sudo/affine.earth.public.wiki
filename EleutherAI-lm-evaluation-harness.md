# EleutherAI `lm-evaluation-harness`

Upstream: <https://github.com/EleutherAI/lm-evaluation-harness>  
Pinned package: `lm-eval==0.4.7`

Install it in a virtual environment:

```bash
python3 -m venv .venv/lm-eval
. .venv/lm-eval/bin/activate
python -m pip install --upgrade pip
python -m pip install "lm-eval==0.4.7"
```

Copy `configs/third-party-harnesses.env.example` to
`.env.third-party-harnesses`, set a reachable OpenAI-compatible `/v1` endpoint,
the model ID exposed by `/v1/models`, and valid credentials. Then run:

```bash
AFFINE_HARNESS_ENV_FILE=.env.third-party-harnesses \
  ./bin/run-official-leaderboard-harnesses.sh --harness lm-eval
```

The wrapper invokes the upstream `lm_eval` CLI with
`local-chat-completions`, `mmlu,gsm8k`, and `--log_samples`. Upstream-native
outputs are retained at `reports/upstream/lm-eval/`.

No score is claimed by this page. A result is only attributable to a run when
its matching upstream artifact and command configuration are retained.

See [Third Party Harness Reproduction](Third-Party-Harness-Reproduction) and
`docs/THIRD_PARTY_HARNESSES.md` for full details.
