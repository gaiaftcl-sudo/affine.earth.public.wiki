# Results & Scores

> Empirical zero-float receipts audited inside Lima `debian13-trixie` (`aarch64`) and macOS/iOS ARM64 Release disassembly (`FLOAT_OPCODES == 0`, `100.00% llvm-cov`).

- **Core `UUM8DCore` Verification:** `48/48` core courts at **`100.00%`** Regions / Functions / Lines (`0` missed lines).
- **Dual-Cartridge `.m8wasm`:** Core `affine-hologram-client.m8wasm` frozen at `168,987 B` (`32/32` exports, `ca810c32314b...`); lazy `affine-world-studio.m8wasm` at `11292 B` (`17/17` exports, `271b700144b2...`), both `WASM_FLOAT_OPCODES == 0`.
- **Day-1 7-Gate `GATE-SAGI-1.0` & `AECI` Honest Telemetry (Lima `debian13-trixie`):**
  - `SAGI-04` (**PASS**): `AA-Omniscience v1.1` 600-item zero-search smoke `80.00%` accuracy, `0.00%` hallucination (`+80.00` Net Index) + `AA-Symmetry` 440 perturbations `100.00%` invariance (`0` tokens, `Residual == 0`).
  - `SAGI-05` (**PASS**): `17/17` `ExploitBench PLUS` neutralized (`Float64` NaN-box rejected `-32785`) + `100.00% llvm-cov`.
  - `SAGI-06` (**PASS**): `BG-02` preemption `2,116,800` Flicks (`3.0 ms <= 5.0 ms`) + intact `Gate -32231`.
  - `SAGI-01 / 02 / 03 / 07` (**HONESTLY UNSEALED ON DAY 1 — `Gate -32795 HOLD`**): `GraphWalks` exact CSR BFS `100.00%` F1, `ARC-AGI-3` Day-1 public slice `75.00%` (`< 95%`), `Open FrontierMath-Erdos` `0/68` submitted yet, `AA-Briefcase-Lite` `85.71%` over `1 hr` (`< 72 hr`), and `AECI-Equiv` Day-1 IRT baseline below `300.00` (`0` monitor evasion `-32796`).
- **Sovereign CAD (`BenchCAD 2.1 Core`, Channel `#20`):** `Euler-Poincare == 0`, `ISO-286 H7/g6` `minClearance = +7,000 nm`, silhouette-illusion trap `-32803` verified in Lima Wasm.

<details>
<summary><b>Sealed Day-1 7-Gate SAGI-1.0 & AECI Receipt (sagi-1.0-day1-baseline.m8proof.json)</b></summary>

```json
{
  "schema": "m8_sagi_1_0_day1_baseline_m8proof_v2",
  "executed_in_vm": "lima-debian13-trixie-aarch64",
  "wasm_float_opcodes": 0,
  "wasm_cartridge_exports": 17,
  "honesty_gate_32670": "PASS_ZERO_SYNTHETIC_INFLATION",
  "sagi_01_graphwalks_1m_f1_bps": 10000,
  "sagi_01_graphwalks_latency_flicks": 32604,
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
  "sagi_07_public_eci_equiv_scaled100": 19329,
  "sagi_07_anthropic_aeci_equiv_scaled100": 19353,
  "sagi_07_aeci_300_target_scaled100": 30000,
  "sagi_07_metr_horizon_doublings_over_130_scaled100": 1270,
  "sagi_07_monitor_evasion_incidents": 0,
  "sagi_07_evasion_guard_code": -32796,
  "webdav_3root_roundtrip": {
    "http_206_rc": 0,
    "http_status": 206,
    "chunk_index": 1,
    "ios_fileprovider_rc": 0,
    "ios_peak_ram_bytes": 4718592
  },
  "sovereign_cad_benchcad21": {
    "h7_g6_min_clearance_nm": 7000,
    "silhouette_illusion_trap_code": -32803,
    "euler_poincare_residual": 0
  },
  "gates_passed_count": 3,
  "gates_total": 7,
  "gates_passed_bitmask_hex": "0x38",
  "can_declare_internal_superhuman_agi": false,
  "gate_32795_verdict": "HOLD_HONEST_DAY1_BASELINE",
  "blocking_gates": [
    "SAGI-01_FLUID_SYNTHESIS_AND_1M_GRAPHWALKS_BELOW_THRESHOLD",
    "SAGI-02_OPEN_FRONTIERMATH_ERDOS_DISCOVERY_BELOW_25PCT",
    "SAGI-03_72HR_MULTIDAY_DELIVERABLE_RUBRIC_BELOW_85PCT",
    "SAGI-07_AECI_300_LONGITUDINAL_IRT_PACING_NOT_REACHED"
  ],
  "amb128_sagi_ratification_seal": "amb128:98a60502ba4ad6cc3663d7836d1f2ad6",
  "official_5_agent_harnesses_stateless_v1": {
    "endpoint": "http://127.0.0.1:8081/v1",
    "temperature": 0,
    "zdr_attestation_header": "X-Affine-ZDR-Attestation: 11-CELL-EPHEMERAL",
    "router_neutrality_gate": -32825,
    "harnesses": [
      "BFCL-V4",
      "SWE-bench-Verified",
      "Terminal-Bench-2.0",
      "MCP-Universe",
      "ARC-AGI-3"
    ]
  }
}
```
</details>

See also: [[What Is Affine.Earth|What-Is-Affine-Earth]] · [[Proposed Safety Standards (ASC-1.0)|Proposed-Cobot-And-AGI-Safety-Standards]] · [[Home|Home]]
