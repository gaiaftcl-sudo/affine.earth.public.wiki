# Pillar 5 — Study 135: OpenAI Arithmetic Tensor Geometry (ATG) vs Affine.Earth UUM-8D

> **Priority Anchor:** January 27, 2026 US Non-Provisional Utility Patent Filing Priority Date (**319 calendar days / ~10.5 months prior** to OpenAI's December 11–14, 2026 `github.com/openai/math` preprints) · `FLOAT_OPCODES == 0` · Core `.m8wasm` `168,987 B` (`ca810c32314bab96ab3e1567a95740bfb04d071809a1fdf22c24b886e9e8e472`).

- **Pure-Integer Unit Right-Triangle Proof (`S = {(0,0), (1,0), (0,1)}`):** OpenAI ATG's planar convex-hull half-perimeter yields `w(S) = 1 + 1/sqrt(2) not-in Q`. Assuming `1 + 1/sqrt(2) = p/q` gives `2*(p - q)^2 == q^2`, which has ZERO integer solutions because the 2-adic valuation `v_2(2*(p - q)^2)` is always odd while `v_2(q^2)` is always even. Affine `M8 = S4 x C4` closes `S` identically via exact Wildberger integer Quadrances `Q01 = 1, Q02 = 1, Q12 = 2` (`Q01 + Q02 - Q12 == 0`, `0` `sqrt`, `0` `log2` over `C`, `0` dual approximation error).
- **Five Structural Defects vs. Production Affine.Earth:** Flat `R^2` irrational perimeter (`D1`), transcendental `log-sum-exp` over `C` (`D2`), institutionalized dual approximation error (`D3`), linear dilation without `S4 x C4` group/Flicks closure (`D4`), and asymptotic paperware without a runtime kernel (`D5`) vs. live 10-SDK, 4-SQL, 11-cell AArch64 production execution.
- **Runnable Proof:** `GET /v1/studies/135` · `affine wiki verify-study-135` · Wasm export `m8_cartridge_study135_atg_quadrance_proof`.
- **IP Hygiene (`Gate -32750`):** Public proof establishes the priority date and algebraic/binary disassembly proof without disclosing confidential unpublished application serial numbers or claim text.

See also: [Y2K Float-Shear Remediation Playbook](Y2K-Float-Shear-Remediation-Playbook) · [Home](Home)
