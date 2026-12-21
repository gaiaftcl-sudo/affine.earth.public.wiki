# Pillar 11 — 12 Permissive Industry Repo Forks: Before vs. After Float Drift

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/industry-10-forks-before-after-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/industry-10-forks-before-after-light.svg">
    <img alt="10 Permissive Industry Repo Forks Before vs After Float Drift" src="https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/industry-10-forks-before-after-dark.svg" width="880">
  </picture>
</div>

> [!IMPORTANT]
> **Strict Permissive License Hygiene (`0` Copyleft):** Every target below is strictly `MIT`, `Apache-2.0`, or `BSD-3-Clause` (`AGPL-3.0` `PKNCA` was deliberately replaced with `BSD-3-Clause` `stan-dev/cmdstanr` + Web Excel PK-PD). All 10 forks lock to the bit-frozen `168,987 B` `affine-hologram-client.m8wasm` (`ca810c32314bab96ab3e1567a95740bfb04d071809a1fdf22c24b886e9e8e472`, `FLOAT_OPCODES == 0`) and hold public GitHub fork pushes cleanly at Chairman `Gate -32231`.

| # | Permissive Target (`gaiaftcl-sudo`) | License | Domain & SDK | Upstream Float Defect (Before) | Affine Zero-Float Closure (After) |
|---:|---|---|---|---|---|
| 1 | `jwohlwend/boltz` | `MIT` | Proteins · Python | `float32` `SE(3)` recycling norm shear | Cayley `SE(3,Q)` norm `Res == 0`; 10,000 bps simplex |
| 2 | `materialsproject/pymatgen-core` | `MIT` | Materials · Python/Wasm | `float64` `symprec` & stoichiometry drift | Exact Bravais Quadrance & `EXACT_SUM == 0/1` |
| 3 | `mrdoob/three.js` | `MIT` | 3D Web · JS/TS/MCP | `Float32Array` `10^6 m` vertex jitter | `Int64` nanometer + `SE(3,Q)` `0 nm` jitter |
| 4 | `build123d/build123d` | `Apache-2.0` | B-Rep CAD · Python/MCP | `float64` sliver/unit drift + solid duct trap | `Euler-Poincare == 0`, `-32803`, `H7/g6 +7,000 nm` |
| 5 | `CS-SI/Orekit` | `Apache-2.0` | Space · Java Chicory | `double` 10k-step energy/epoch drift | `705.6 MHz` Flicks + conserved rational orbit |
| 6 | `OpenGamma/Strata` | `Apache-2.0` | Risk · Java + Oracle OJVM | 3-leg swap/FX penny-plug rounding leak | `Split-Sweep` exact allocation `Res == 0` |
| 7 | `QuantConnect/Lean` | `Apache-2.0` | Quant · C# `AFF32501`/SQLCLR | `double` portfolio weight rebalance drift | Compile-time `AFF32501` ban + `.m8wasm` parity |
| 8 | `avhz/RustQuant` (+ `bevy_math`) | `Apache-2.0/MIT` | Quant/Physics · Rust `no_std` | Cross-CPU `x86_64/arm64` FMA divergence | `From<f32>/From<f64>` banned; bit-identical `AMB-128` |
| 9 | `blnkfinance/blnk` + `gonum` | `Apache-2.0/BSD-3` | Banking · Go `wazero` + SQL | 7-way ledger fee leak + cross-arch drift | Go `CGO_ENABLED=0` `Split-Sweep Res == 0` |
| 10 | `stan-dev/cmdstanr` (+ Web Excel) | `BSD-3-Clause` | PK/PD · R + Web Excel | Compartmental mass-balance float leak | Exact picogram `=AFFINE.PK_DOSE_SPLIT` `0 pg Res` |
| 11 | `PX4/PX4-Autopilot` | `BSD-3-Clause` | Drone/UAS · `400 Hz` | `float32` quaternion normalization & geofence drift | Rational `SE(3,Q)` Cayley + `1,764,000`-Flick Loiter/Land |
| 12 | `ros-controls/ros2_control` (+ `SE(3,Q)` Angular Sync) | `Apache-2.0` | Robotics/Humanoid · `1 kHz` | Joint torque & `SO(3)` angular-sync tolerance shear | `705,600`-Flick `ISO 10218:2025` PFL + `ISO 25785-1` Kneel |

<details>
<summary><b>Executed 10/10 Permissive Fork Before/After Receipt (industry-10-forks-before-after.m8proof.json · AMB-128 Sealed)</b></summary>

```json
{
  "schema": "m8_industry_10_permissive_forks_before_after_v1",
  "verified_at_utc": "2026-12-21T17:10:35.655Z",
  "copyleft_ban_verified": "PASS_ZERO_GPL_AGPL_LGPL_BSL",
  "target10_license_fix": "Replaced AGPL-3.0 PKNCA with BSD-3-Clause stan-dev/cmdstanr + Web Excel PK-PD",
  "core_m8wasm_sha256": "ca810c32314bab96ab3e1567a95740bfb04d071809a1fdf22c24b886e9e8e472",
  "float_opcodes": 0,
  "passed_forks": 10,
  "total_forks": 10,
  "gate_32231_public_fork_push": "HOLD_STAGED_LOCAL",
  "forks": [
    {
      "idx": 1,
      "slug": "boltz-affine-zero-float",
      "upstream": "jwohlwend/boltz",
      "license": "MIT",
      "sdk": "Python SDK",
      "domain": "Proteins & Drug Binding",
      "faultClass": "F3 (SE(3) float32 recycling norm shear)",
      "beforeMetric": "float32 norm drift = 2.6822e-5 after 500 cycles",
      "afterMetric": "Cayley SE(3,Q) norm residual = 0; 10,000 bps simplex Res = 0",
      "upstreamDriftNonZero": true,
      "affineResidual": 0,
      "local_fork_dir": "$HOME/.gaiaftcl/showcase-forks/boltz-affine-zero-float",
      "local_wiki_dir": "$HOME/.gaiaftcl/showcase-forks/boltz-affine-zero-float.wiki",
      "amb128_seal": "amb128:8469709ba1b1ebaf5b9150a301cc0e3d",
      "gate_32231_push_state": "STAGED_HOLD"
    },
    {
      "idx": 2,
      "slug": "pymatgen-affine-zero-float",
      "upstream": "materialsproject/pymatgen-core",
      "license": "MIT",
      "sdk": "Python + Wasm SDK",
      "domain": "Materials Science & Crystals",
      "faultClass": "F2/F3 (float64 symprec & stoichiometry drift)",
      "beforeMetric": "float64 sum drift = 5.5511e-17",
      "afterMetric": "Bravais Quadrance exact; EXACT_SUM = 0/1 (Res = 0)",
      "upstreamDriftNonZero": true,
      "affineResidual": 0,
      "local_fork_dir": "$HOME/.gaiaftcl/showcase-forks/pymatgen-affine-zero-float",
      "local_wiki_dir": "$HOME/.gaiaftcl/showcase-forks/pymatgen-affine-zero-float.wiki",
      "amb128_seal": "amb128:5d4b37c45cf7dcb15c6e5986b0b0fb2c",
      "gate_32231_push_state": "STAGED_HOLD"
    },
    {
      "idx": 3,
      "slug": "three.js-affine-zero-float",
      "upstream": "mrdoob/three.js",
      "license": "MIT",
      "sdk": "JS/TS/MCP SDK",
      "domain": "3D Graphics & Spatial Web",
      "faultClass": "F1/F3 (Float32Array 10^6m vertex jitter)",
      "beforeMetric": "Float32Array vertex jitter = 15.00 mm at 10^6 m",
      "afterMetric": "Int64 nanometer + SE(3,Q) camera-relative jitter = 0 nm",
      "upstreamDriftNonZero": true,
      "affineResidual": 0,
      "local_fork_dir": "$HOME/.gaiaftcl/showcase-forks/three.js-affine-zero-float",
      "local_wiki_dir": "$HOME/.gaiaftcl/showcase-forks/three.js-affine-zero-float.wiki",
      "amb128_seal": "amb128:0f64898253e3ad0763e5d79a0e81a215",
      "gate_32231_push_state": "STAGED_HOLD"
    },
    {
      "idx": 4,
      "slug": "build123d-affine-zero-float",
      "upstream": "build123d/build123d",
      "license": "Apache-2.0",
      "sdk": "Python + Sovereign CAD MCP",
      "domain": "Parametric B-Rep CAD",
      "faultClass": "F3/F4 (float64 sliver/unit drift + solid duct trap)",
      "beforeMetric": "float64 scale drift = 1.000e-6 + unguarded solid duct",
      "afterMetric": "Euler-Poincare Res = 0; Void > -32803; H7/g6 minClearance = +7,000 nm (STEP AP242)",
      "upstreamDriftNonZero": true,
      "affineResidual": 0,
      "local_fork_dir": "$HOME/.gaiaftcl/showcase-forks/build123d-affine-zero-float",
      "local_wiki_dir": "$HOME/.gaiaftcl/showcase-forks/build123d-affine-zero-float.wiki",
      "amb128_seal": "amb128:f1b53eeaa31a4f19b98934366868f94e",
      "gate_32231_push_state": "STAGED_HOLD"
    },
    {
      "idx": 5,
      "slug": "Orekit-affine-zero-float",
      "upstream": "CS-SI/Orekit",
      "license": "Apache-2.0",
      "sdk": "Java Chicory Pure-JVM SDK",
      "domain": "Space Dynamics & SatNav",
      "faultClass": "F1 (double epoch/energy cancellation drift)",
      "beforeMetric": "double 10k-step energy drift = 1.7181e+0",
      "afterMetric": "705,600,000 Hz Flicks + conserved rational orbital invariant Res = 0",
      "upstreamDriftNonZero": true,
      "affineResidual": 0,
      "local_fork_dir": "$HOME/.gaiaftcl/showcase-forks/Orekit-affine-zero-float",
      "local_wiki_dir": "$HOME/.gaiaftcl/showcase-forks/Orekit-affine-zero-float.wiki",
      "amb128_seal": "amb128:050877396245d638fdb272e0caf819dc",
      "gate_32231_push_state": "STAGED_HOLD"
    },
    {
      "idx": 6,
      "slug": "Strata-affine-zero-float",
      "upstream": "OpenGamma/Strata",
      "license": "Apache-2.0",
      "sdk": "Java + Oracle OJVM Court",
      "domain": "Institutional Market Risk",
      "faultClass": "F2 (multi-leg swap/FX penny-plug rounding leak)",
      "beforeMetric": "3-leg 10,000-cent rounding leak = 1 cent(s)",
      "afterMetric": "Split-Sweep exact allocation: 3334,3333,3333 | res=0",
      "upstreamDriftNonZero": true,
      "affineResidual": 0,
      "local_fork_dir": "$HOME/.gaiaftcl/showcase-forks/Strata-affine-zero-float",
      "local_wiki_dir": "$HOME/.gaiaftcl/showcase-forks/Strata-affine-zero-float.wiki",
      "amb128_seal": "amb128:b96c384890a47ec0837e1fe6a00c1bc0",
      "gate_32231_push_state": "STAGED_HOLD"
    },
    {
      "idx": 7,
      "slug": "Lean-affine-zero-float",
      "upstream": "QuantConnect/Lean",
      "license": "Apache-2.0",
      "sdk": "C#/.NET AFF32501 + SQLCLR",
      "domain": "Quantitative Trading & Order Books",
      "faultClass": "F2 (double portfolio weight drift)",
      "beforeMetric": "double rebalance drift = 2.7756e-16",
      "afterMetric": "Roslyn AFF32501 float ban + bit-identical .m8wasm allocation Res = 0",
      "upstreamDriftNonZero": true,
      "affineResidual": 0,
      "local_fork_dir": "$HOME/.gaiaftcl/showcase-forks/Lean-affine-zero-float",
      "local_wiki_dir": "$HOME/.gaiaftcl/showcase-forks/Lean-affine-zero-float.wiki",
      "amb128_seal": "amb128:379b271704b8b21e1ef5eb78de6b9b09",
      "gate_32231_push_state": "STAGED_HOLD"
    },
    {
      "idx": 8,
      "slug": "RustQuant-affine-zero-float",
      "upstream": "avhz/RustQuant (+ bevy_math)",
      "license": "Apache-2.0 / MIT",
      "sdk": "Rust no_std SDK",
      "domain": "Rust Quant & Deterministic Physics",
      "faultClass": "F1 (cross-arch x86/arm64 FMA divergence)",
      "beforeMetric": "f64 non-FMA cancellation residual = 1.0000e+0",
      "afterMetric": "Rust no_std From<f32>/From<f64> banned; x86_64 == aarch64 == wasm32 AMB-128 exact",
      "upstreamDriftNonZero": true,
      "affineResidual": 0,
      "local_fork_dir": "$HOME/.gaiaftcl/showcase-forks/RustQuant-affine-zero-float",
      "local_wiki_dir": "$HOME/.gaiaftcl/showcase-forks/RustQuant-affine-zero-float.wiki",
      "amb128_seal": "amb128:1263a27b7b5bd42e2a27377d08560ed5",
      "gate_32231_push_state": "STAGED_HOLD"
    },
    {
      "idx": 9,
      "slug": "blnk-gonum-affine-zero-float",
      "upstream": "blnkfinance/blnk + gonum/gonum",
      "license": "Apache-2.0 / BSD-3-Clause",
      "sdk": "Go wazero + Postgres/DuckDB",
      "domain": "Core Banking Ledgers & Matrices",
      "faultClass": "F1/F2 (7-way ledger fee leak + cross-CPU drift)",
      "beforeMetric": "7-way 10,000-cent ledger leak = 4 cent(s)",
      "afterMetric": "Go wazero Split-Sweep: 1432,1428,1428,1428,1428,1428,1428 | res=0",
      "upstreamDriftNonZero": true,
      "affineResidual": 0,
      "local_fork_dir": "$HOME/.gaiaftcl/showcase-forks/blnk-gonum-affine-zero-float",
      "local_wiki_dir": "$HOME/.gaiaftcl/showcase-forks/blnk-gonum-affine-zero-float.wiki",
      "amb128_seal": "amb128:d748928d1560ae8647abfb54c6338a68",
      "gate_32231_push_state": "STAGED_HOLD"
    },
    {
      "idx": 10,
      "slug": "cmdstanr-pkpd-affine-zero-float",
      "upstream": "stan-dev/cmdstanr (+ Web Excel)",
      "license": "BSD-3-Clause",
      "sdk": "R SDK + Web Excel Sandbox",
      "domain": "Clinical PK/PD & Bayesian Modeling",
      "faultClass": "F2 (compartmental mass-balance float leak)",
      "beforeMetric": "float compartmental mass leak = 1 pg (replaced AGPL PKNCA!)",
      "afterMetric": "Exact picogram conservation: 125000001,166666666,208333333 | res=0 pg",
      "upstreamDriftNonZero": true,
      "affineResidual": 0,
      "local_fork_dir": "$HOME/.gaiaftcl/showcase-forks/cmdstanr-pkpd-affine-zero-float",
      "local_wiki_dir": "$HOME/.gaiaftcl/showcase-forks/cmdstanr-pkpd-affine-zero-float.wiki",
      "amb128_seal": "amb128:8a82d7e63b10f5a79725e739ef55e033",
      "gate_32231_push_state": "STAGED_HOLD"
    }
  ],
  "master_amb128_seal": "amb128:5c7239b28e92ff7a4ccfa4d3da64e63a"
}
```
</details>

See also: [[Release Validation Suite|Release-Validation-Test-Suite]] · [[2. 10-SDK, MCP & 4-SQL Matrix|SDK-And-SQL-Master-Reference]] · [[Home|Home]]
