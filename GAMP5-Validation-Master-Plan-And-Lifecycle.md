# ISPE GAMP 5 (2nd Edition) Validation Master Plan & Lifecycle (`VMP`)

> **Automated Doc == Executable Release Lock (`Gate -32973 == PASS`)**
> - **Release Git Commit:** `232292e1c78c7c545168857017fbe89144df01e7` (`232292e`)
> - **Core Kernel `.m8wasm` (Bit-Frozen):** `168,987 B` · SHA-256 `ca810c32314bab96ab3e1567a95740bfb04d071809a1fdf22c24b886e9e8e472` (`WASM_FLOAT_OPCODES == 0`)
> - **Clinical Studio `.m8wasm`:** `2725 B` · SHA-256 `e80b7cf6d4d9a95daf0cbaad5580ba3c70682bc9f7666ee75a6b9b81e1a41f7f` (`12/12` exports, `WASM_FLOAT_OPCODES == 0`)
> - **`affy` CLI Binary (macOS arm64):** SHA-256 `359d118c4a23da290aa2ac40b597612d99dfa13069975f4ed1c8118215374e07` (`ARITH_FLOAT_OPCODES == 0`, `NON_ARITH_BITCOPY == 0`)
> - **`affine-vqbit-webdavd` Daemon:** SHA-256 `84271375dcc53cfa0e166aea14e1ea49539032cfdc384fdf06e5486d60c04c8d` (`ARITH_FLOAT_OPCODES == 0`, `NON_ARITH_BITCOPY == 0`)

## 1. Software Categorization (ISPE GAMP 5 Second Edition)

| GAMP Category | Affine.Earth Component | Lifecycle & Verification Rigor |
| :--- | :--- | :--- |
| **Category 1 — Infrastructure** | macOS 27 / Debian 13 (`trixie`) Linux / Wasm32 runtime | Controlled OS substrate + zero-float ISA verification (`affine-isa-audit`) |
| **Category 3 — Non-Configured Kernel** | `affine-hologram-client.m8wasm` (`168,987 B`, `ca810c32…`) | Bit-frozen cryptographic hash lock (`100%` immutable across clinical releases) |
| **Category 4 — Configured Study** | Declarative `protocol.trial.json`, CDASH Visit-Form matrices, Study 51 25-lang eConsent | `O(1)` Copy-on-Write (`CoW`) protocol branching (`0 ms` site lockout) + `100%` edit-check replay |
| **Category 5 — Bespoke Custom** | `UUM8DCore` (`85/85` courts at `100.00%` `llvm-cov`), `affine-clinical-studio.m8wasm`, `affy clinical`, `affy gamp5` | Full V-Model backward traceability from statutory `MUST`/`SHALL` mandates (`Validation/gamp5-urs-rtm.manifest.json`) |

## 2. Automated Change Control, Backup & Periodic Review
- **Zero Documentation Drift (`Gate -32973`):** Any 1-byte change to a compiled executable, `.m8wasm` module, or real framebuffer PNG without re-running `affy gamp5 release-sync` immediately traps `Gate -32973`.
- **Backup & Disaster Recovery:** Mounted `VQZ2` 4 MiB chunks stream zero-plaintext to Hetzner S3 (`affine-earth-blob-transit`) with continuous integrity scrubbing (`affy vault scrub --repair-from-s3`).
- **Public-Flourishing Therapeutic Charter (`Gate -32981`):** All `419,291` validated therapeutic candidates live in Ring 1 (`/04-Materials-And-Public-Flourishing/01-FDA-Therapeutic-Portfolio-419291/`) under a Dual-Tier Charter (`Level 1` `PolyForm-Noncommercial-1.0.0` civic/academic access + bilateral `affine.share.json` zero-tracking commercial sponsor license `-32920`), while founder hardware mirrors, fleet cells, and treasury controls remain strictly isolated inside `99-Chairman-Sovereign-Vault/` (`HTTP 404` outside verified Chairman lens).

See also: [[GAMP5-Clinical-URS-FS-DS-Specifications]] · [[GAMP5-Requirements-Traceability-Matrix]] · [[GAMP5-IQ-OQ-PQ-And-CSA-Validation-Summary-Report]] · [[Affine-Clinical-Trial-Wasm-Suite-EDC-RTSM-RBQM-And-eCTDv4]]
