# ARC Prize 2026 — Kaggle live execution

Competition: [ARC Prize 2026 — ARC-AGI-3](https://www.kaggle.com/competitions/arc-prize-2026-arc-agi-3)

## Status — BLOCKED BY KAGGLE COMPETITION ACCESS

Captured 2026-07-21 with valid Kaggle CLI authentication:

- Competition listing succeeded and reported `userHasEntered=false`.
- Official data download returned HTTP 403.
- The air-gapped Kaggle notebook package was pushed with `enable_internet=false`; Kaggle rejected its competition input because the account has not accepted the competition rules.
- No official grids were mounted, so `submission.json` was not generated and no score exists.

This page does not report an ARC score.

## Evidence

- [Kaggle notebook push log](https://github.com/gaiaftcl-sudo/affine.earth.public/blob/main/evidence/arc-prize-2026/kaggle-notebook-push.log) — records the rule-acceptance rejection.
- [Local producer preflight log](https://github.com/gaiaftcl-sudo/affine.earth.public/blob/main/evidence/arc-prize-2026/local-producer.log) — records the absence of official mounted challenge JSON.
- [Reproducible package](https://github.com/gaiaftcl-sudo/affine.earth.public/tree/main/kaggle/arc-prize-2026) — notebook metadata has `enable_internet: false`.

No run video or GIF exists because Kaggle rejected the notebook before execution. Existing signup media remains exclusively on [Create account (once)](Create-Account-Signup).

## Submission contract

The package writes one file, exactly `submission.json`. For every official test input it writes:

```json
{
  "<task_id>": [
    {
      "attempt_1": [[0]],
      "attempt_2": [[0]]
    }
  ]
}
```

The grids above illustrate only the JSON shape; they are not competition predictions. The producer rejects absent official challenge data, validates both required attempt keys, and runs offline once Kaggle has mounted the competition input.

## Reproduce after accepting rules

```bash
git clone https://github.com/gaiaftcl-sudo/affine.earth.public.git
cd affine.earth.public
cp configs/arc-prize-kaggle.env.example /secure/path/arc-prize-kaggle.env
# Set KAGGLE_API_TOKEN only in the shell or secure untracked env file.
./bin/run-arc-prize-kaggle.sh --push-notebook
```

Kaggle must show the notebook as running with internet disabled. After it completes, retrieve the generated `submission.json` from the notebook output and submit from the competition notebook flow. Only publish a score returned by Kaggle.
