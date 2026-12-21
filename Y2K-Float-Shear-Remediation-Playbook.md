# Pillar 5b — Y2K Float-Shear Remediation Playbook (`F1..F5`)

`AffyStudioPro.app` and `M8FloatShearRepoRemediationCourt` scan any repository in `O(1)` RAM, isolate smoking-gun IEEE-754 failure witnesses, and emit mechanical zero-float PRs wiring in the matching Affine.Earth SDK across all 10 ecosystems:

- **`F1` Conservation Leak:** Penny/basis-point rounding drift (`100/3 * 3 == 99.99`) -> replaced with `BigRat` + Split-Sweep (`Residual == 0`).
- **`F2` `NaN` Singularity:** `0.0/0.0` or `sqrt(-1.0)` poisoning downstream aggregates -> replaced with exact rational/projective poles and Gate `-32501`.
- **`F3` Matrix Inversion Shear:** Singular/near-singular float determinants collapsing to `0.0` -> replaced with exact integer CRT Gram solver (`det == -1`).
- **`F4` Non-Associative Reduction Drift:** `(10^16 + 1) - 10^16 == 0` and thread-order sum drift -> replaced with associative `BigInt`/`BigRat`.
- **`F5` Epsilon Band-Aids:** Fragile `abs(a - b) < 1e-9` masks hiding structural failure -> replaced with exact ordinal `<` / `>` and `Residual == 0` `AMB-128` receipts.

Verified across all 10 languages inside Lima `debian13-trixie` (`Y2K_10_LANGUAGE_FLOAT_REMEDIATION_SHOWCASE_LIMA=OK`).

See also: [Study 135: OpenAI ATG vs Affine UUM-8D](Study-135-OpenAI-ATG-vs-Affine-UUM8D) · [SDK and SQL Master Reference](SDK-And-SQL-Master-Reference)
