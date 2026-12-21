# Pillar 6 — Y2K Float-Shear Remediation Playbook (F1..F5)

Automated streaming `O(1)` AST scanner and deterministic codemods inside `AffyStudioPro.app` and `affine-drift-gate-action@v1` targeting the 5 classes of IEEE-754 production defects:

- **F1 (Associativity & Sum Drift):** Ledger/financial totals drifting under parallel reduction -> replace with exact `BigRat` / `Int128` Split-Sweep (`Residual == 0`).
- **F2 (Decimal Representation Error):** `0.1 + 0.2 != 0.3` pricing/tax drift -> replace with exact rational scaling.
- **F3 (Catastrophic Cancellation & Radical Shear):** `sqrt` / `atan2` instability -> replace with Wildberger Quadrance & rational spread.
- **F4 (NaN / Inf Propagation & Silent Corruption):** `NaN` poisoning downstream pipelines -> structurally unrepresentable in `VQbit` (`-32501`).
- **F5 (NaN-Box Pointer Type Confusion):** `Float64` engine exploits -> severed at `T3 -> T0` via zero-float integer encoding (`-32785`).

See also: [[2. 10-SDK, MCP & 4-SQL Matrix|SDK-And-SQL-Master-Reference]] · [[Home|Home]]
