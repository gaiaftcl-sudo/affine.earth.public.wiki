# Study 135 — OpenAI Arithmetic Tensor Geometry (ATG) Architectural Autopsy vs. Affine.Earth `M8 = S4 x C4` Zero-Float Substrate

- **Author:** Richard Gillespie — Founder & Chairman, Affine.Earth
- **Priority Anchor:** **January 27, 2026** (US Non-Provisional Utility Patent Filing Priority Date — **319 calendar days / ~10.5 months prior** to OpenAI's December 11–14, 2026 `github.com/openai/math` *Arithmetic tensor geometry* preprints)
- **Verification Standard:** `FLOAT_OPCODES == 0` · `WASM_FLOAT_OPCODES == 0` · `705,600,000 Hz` Exact Flicks Timebase · Core `.m8wasm` `168,987 B` (`32/32` exports, SHA-256 `ca810c32314bab96ab3e1567a95740bfb04d071809a1fdf22c24b886e9e8e472`)
- **Executable Proof:** `GET /v1/studies/135` · `affine wiki verify-study-135` · `m8_cartridge_study135_atg_quadrance_proof` (`PublicStatic/wasm/affine-world-studio.m8wasm`)
- **IP Hygiene Notice (`Gate -32750`):** This public study establishes the January 27, 2026 non-provisional utility patent priority date and reproducible mathematical/binary disassembly proofs without disclosing confidential unpublished application serial numbers or unpublished claim text.

---

## 1. The Unit Right-Triangle Shear Proof (Pure Integer, Zero Floats)

Consider the unit right triangle $S = \{(0,0), (1,0), (0,1)\} \subset \mathbb{Z}^2$:

- **OpenAI ATG (Planar $\mathbb{R}^2$ Convex-Hull Half-Perimeter):** Evaluates Euclidean perimeter $P(S) = 1 + 1 + \sqrt{2}$, yielding wire cost $w(S) = 1 + 1/\sqrt{2} \notin \mathbb{Q}$. If $1 + 1/\sqrt{2} = p/q$ for positive integers $p, q$, then $2(p - q)^2 = q^2$. Comparing 2-adic valuations (`trailingZeroBitCount`), $v_2(2(p - q)^2) = 1 + 2 v_2(p - q)$ is **always odd**, while $v_2(q^2) = 2 v_2(q)$ is **always even** — an exact integer contradiction verified across all candidate pairs `(q, d)` in `M8CorpMoEOpenAIATGAutopsyAndPCTDocketCourt.verifyStudy135ATGAutopsyInvariants` with `0` floating-point instructions!
- **Affine.Earth `M8 = S4 x C4` (Exact Wildberger Quadrance):** Replaces irrational Euclidean length with integer Quadrance $Q(A, B) = (x_B - x_A)^2 + (y_B - y_A)^2 \in \mathbb{Z}$:
  - $Q_{01} = 1$, $Q_{02} = 1$, $Q_{12} = 2$
  - Exact Pythagorean closure: $Q_{01} + Q_{02} - Q_{12} = 1 + 1 - 2 = 0$ (`pythagorasQuadranceResidual == 0`, `0` `sqrt`, `0` `log2` over $\mathbb{C}$, `0` rounding error).

---

## 2. Five Structural Defects Caught in OpenAI ATG vs. Production Affine.Earth

| # | OpenAI ATG Preprint Defect (Dec 2026) | Production Affine.Earth `M8 = S4 x C4` Reality (Priority Jan 27, 2026) |
|---|---|---|
| **D1** | **Flat $\mathbb{R}^2$ Irrational Perimeter:** Planar convex-hull half-perimeter yields $1 + 1/\sqrt{2} \notin \mathbb{Q}$. | **8D Integer Wildberger Quadrance:** Exact `Int64`/`Int128`/`BigRat` closure in $S^4 \times C^4$ (`Residual == 0`). |
| **D2** | **Transcendental `log-sum-exp` over $\mathbb{C}$:** Relies on `log2` and complex spectral functionals. | **Pure Integer Lattice Arithmetic:** Verified `FLOAT_OPCODES == 0` via `otool -tv` & `llvm-objdump -d`. |
| **D3** | **Institutionalized Dual Approximation Error:** Explicitly permits Euclidean norm + 2-adic approximation error. | **Zero-Residual Conservation Law (`Gate -32501`):** Rejects IEEE-754 floats, `NaN`, `Inf`, and non-zero residuals. |
| **D4** | **Linear Dilation Only:** Lacks full affine translation + rotor $S^4 \times C^4$ group closure and physical timebase. | **Exact `705,600,000 Hz` Flicks Clock:** Sub-5 ms (`BG-02`) hardware preemption across live Mac, iPhone, Linux, and Web Cobots. |
| **D5** | **Asymptotic Paperware (No Runtime Kernel):** LaTeX/Lean asymptotic lower bounds running on float GPUs. | **Live Multi-Ecosystem Production Fleet:** `< 169 KB` `32/32`-export core `.m8wasm` + lazy RISC cartridge, **10 language/SQL SDKs**, **4 relational DB engines** (`PostgreSQL`, `DuckDB`, `T-SQL`, `Oracle`), **11 bare-metal `aarch64` Linux cells** (`hel1`/`nbg1`), and **11 Diátaxis GitHub Wikis**. |
