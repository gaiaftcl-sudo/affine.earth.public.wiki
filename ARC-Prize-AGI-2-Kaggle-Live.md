# ARC Prize 2026 (ARC-AGI-2) — Kaggle live record

Official competition: [ARC Prize 2026 — ARC-AGI-2](https://www.kaggle.com/competitions/arc-prize-2026-arc-agi-2)

## Recorded 2026-07-21

| Check | Observed result |
|:---|:---|
| Competition entry | **Entered** — Kaggle reports `userHasEntered=True` |
| Official data | **Downloaded** — 240 test tasks, 120 evaluation tasks, and 1,000 training tasks |
| Package | `kaggle/arc-prize-2026-agi-2/` on `main`; uses public-repo code only |
| Submission contract | `submission.json` has `attempt_1` and `attempt_2` for every official test grid |
| Notebook | [Affine ARC Prize 2026 — ARC-AGI-2](https://www.kaggle.com/code/bliztafree/affine-arc-prize-2026-arc-agi-2), version 1, **complete** |
| Notebook network | **Disabled** in `kernel-metadata.json` |
| Competition submission | **Blocked by Kaggle API** — upload returns HTTP 400; submission history remains empty |
| Score | **None** — Kaggle has not accepted a competition submission |

The package is separate from the ARC-AGI-3 notebook and contains no credentials
or private affine.earth OS source.

## Evidence

- Local schema validation completed for all 240 official test tasks.
- The public evaluation set produced 0/172 exact test grids for this initial
  transformation baseline. This is a measured baseline, not a Kaggle score.
- The Kaggle notebook is the air-gapped execution path that produces
  `submission.json`.
- Kaggle returned the generated notebook artifact and it exactly matches the
  locally validated submission.

No signup-video embed is used on this page.
