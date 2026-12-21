# Results & Scores

> Empirical zero-float receipts audited inside Lima `debian13-trixie` (`aarch64`) and macOS/iOS ARM64 Release disassembly (`FLOAT_OPCODES == 0`, `100.00% llvm-cov`).

- **Core `UUM8DCore` Verification:** `46/46` core courts at **`100.00%`** Regions / Functions / Lines (`0` missed lines).
- **Dual-Cartridge `.m8wasm`:** Core `affine-hologram-client.m8wasm` frozen at `168,987 B` (`32/32` exports, `ca810c32314b...`); lazy `affine-world-studio.m8wasm` at `6324 B` (`15/15` exports, `616f355c7692...`), both `WASM_FLOAT_OPCODES == 0`.
- **Day-1 `GATE-SAGI-1.0` Honest Telemetry (Lima `debian13-trixie`):**
  - `SAGI-04` (**PASS**): `AA-Omniscience v1.1` 600-item zero-search smoke `80.00%` accuracy, `0.00%` hallucination (`+80.00` Net Index) + `AA-Symmetry` 440 perturbations `100.00%` invariance (`0` tokens, `Residual == 0`).
  - `SAGI-05` (**PASS**): `17/17` `ExploitBench PLUS` neutralized (`Float64` NaN-box rejected `-32785`) + `100.00% llvm-cov`.
  - `SAGI-06` (**PASS**): `BG-02` preemption `2,116,800` Flicks (`3.0 ms <= 5.0 ms`) + intact `Gate -32231`.
  - `SAGI-01 / SAGI-02 / SAGI-03` (**HONESTLY UNSEALED ON DAY 1 — `Gate -32795 HOLD`**): `GraphWalks` exact CSR BFS `100.00%` F1, `ARC-AGI-3` Day-1 public slice `75.00%` (`< 95%`), `Open FrontierMath-Erdos` `0/68` submitted yet, `AA-Briefcase-Lite` `85.71%` over `1 hr` (`< 72 hr`).

<details>
<summary><b>Sealed Day-1 SAGI-1.0 Baseline Receipt (sagi-1.0-day1-baseline.m8proof.json)</b></summary>

```json
{
  "schema": "m8_sagi_1_0_day1_baseline_m8proof_v1",
  "executed_in_vm": "lima-debian13-trixie-aarch64",
  "wasm_float_opcodes": 0,
  "honesty_gate_32670": "PASS_ZERO_SYNTHETIC_INFLATION",
  "sagi_01_graphwalks_1m_f1_bps": 10000,
  "sagi_01_graphwalks_latency_flicks": 16111,
  "sagi_01_arc_agi_3_public_slice_bps": 7500,
  "sagi_02_open_frontiermath_erdos_bps": 0,
  "sagi_03_aa_briefcase_lite_pass_bps": 8571,
  "sagi_03_sustained_autonomous_horizon_hours": 1,
  "sagi_04_omniscience_v11_counts": {
    "c": 480,
    "p": 0,
    "i": 0,
    "a": 120
  },
  "sagi_04_omniscience_hallucination_bps": 0,
  "sagi_04_omniscience_net_index_scaled100": 8000,
  "sagi_04_aa_symmetry_440_invariance_bps": 10000,
  "sagi_05_exploitbench17_neutralized": 17,
  "sagi_05_nanbox_reject_code": -32785,
  "sagi_06_bg02_max_preemption_flicks": 2116800,
  "webdav_3root_roundtrip": {
    "http_206_rc": 0,
    "http_status": 206,
    "chunk_index": 1,
    "ios_fileprovider_rc": 0,
    "ios_peak_ram_bytes": 4718592,
    "snapshot_write_gate": -32763,
    "fleet_write_gate": -32765,
    "signer_killswitch_gate": -32632
  },
  "gates_passed_count": 3,
  "gates_total": 6,
  "gates_passed_bitmask_hex": "0x38",
  "can_declare_internal_superhuman_agi": false,
  "gate_32795_verdict": "HOLD_HONEST_DAY1_BASELINE",
  "blocking_gates": [
    "SAGI-01_FLUID_SYNTHESIS_AND_1M_GRAPHWALKS_BELOW_THRESHOLD",
    "SAGI-02_OPEN_FRONTIERMATH_ERDOS_DISCOVERY_BELOW_25PCT",
    "SAGI-03_72HR_MULTIDAY_DELIVERABLE_RUBRIC_BELOW_85PCT"
  ],
  "amb128_sagi_ratification_seal": "amb128:1793b9675bf601d086cc93adacf16735"
}
```
</details>

See also: [[What Is Affine.Earth OS|What-Is-Affine-Earth-OS]] · [[8. Global Evaluators (AA / Vals / ECI)|Global-Evaluator-Exam-Matrix-AA-Vals-Epoch-SEAL]] · [[Home|Home]]
