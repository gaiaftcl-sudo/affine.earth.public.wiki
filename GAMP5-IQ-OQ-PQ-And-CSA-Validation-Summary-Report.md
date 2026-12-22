# ISPE GAMP 5 & FDA CSA (Feb 2026) IQ / OQ / PQ Validation Summary Report (`VSR`)

> **GAMP 5 Release Certificate Seal:** `amb128:800db820777baf455dc918018e3e3645` · **Status:** `VALIDATED_AND_LOCKED (Gate -32973 PASS)`

## 1. Installation Qualification (`IQ`) — Bare-Metal Zero-Float & Zero-Bitcopy Proof
- **Core Wasm (`affine-hologram-client.m8wasm`):** `168,987 B`, SHA-256 `ca810c32314bab96ab3e1567a95740bfb04d071809a1fdf22c24b886e9e8e472`, `32/32` exports, **`WASM_FLOAT_OPCODES = 0`**
- **Clinical Studio Wasm (`affine-clinical-studio.m8wasm`):** `2725 B`, SHA-256 `e80b7cf6d4d9a95daf0cbaad5580ba3c70682bc9f7666ee75a6b9b81e1a41f7f`, `12/12` exports, **`WASM_FLOAT_OPCODES = 0`**
- **Native CLI (`affy`, macOS arm64 & Lima Debian 13 `aarch64`):** `ARITH_FLOAT_OPCODES = 0`, `NON_ARITH_BITCOPY = 0`
- **WebDAV Daemon (`affine-vqbit-webdavd`):** `ARITH_FLOAT_OPCODES = 0`, `NON_ARITH_BITCOPY = 0`

## 2. Operational Qualification (`OQ`) — `103/103` Core Courts at `100.00%` `llvm-cov`
- **Statutory `MUST` / `SHALL` Chains Verified:** `12 / 12` (`0` orphans, `Gate -32974 == PASS`)
- **Negative Boundary Traps Verified:** `-32072`, `-32878`, `-32888`, `-32897`, `-32906`, `-32941`, `-32946`, `-32952`, `-32967..-32982`
- **1-Byte Synthetic Drift Trap (`Gate -32973`):** Verified both in native Swift (`M8GAMP5TraceabilityAndReleaseLockCourt`) and in WebAssembly (`m8_gamp5_lockstep_verify`).

## 3. Performance Qualification (`PQ`) — Real Retina Framebuffer PNG Evidence (`Gate -32656` + `Vision` OCR `-32750`)

| Screenshot Artifact | Resolution | File Size | Luma Bins (`/256`) | Flat Fill (`bps`) | Vision OCR PII Leaks | SHA-256 Prefix |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `clin-01-protocol-designer.png` | `2880x1800` | `1,317,673 B` | `248` (`>= 64`) | `4976` | `0` | `ddcd75c43ce8d939…` |
| `clin-02-edc-fhir-cow-audit.png` | `2880x1800` | `1,325,019 B` | `251` (`>= 64`) | `4715` | `0` | `20c54af7161d6e3e…` |
| `clin-03-rtsm-boin-dose.png` | `2880x1800` | `1,320,558 B` | `248` (`>= 64`) | `5010` | `0` | `0bb5f042c6092ae6…` |
| `clin-04-econsent-25lang-epro.png` | `2880x1800` | `1,218,994 B` | `251` (`>= 64`) | `6158` | `0` | `d714deab1d022eaf…` |
| `clin-05-safety-e2br3-clock.png` | `2880x1800` | `1,282,368 B` | `252` (`>= 64`) | `5152` | `0` | `67237d6ce01f14a0…` |
| `clin-06-rbqm-dia-etmf.png` | `2880x1800` | `1,394,750 B` | `252` (`>= 64`) | `4479` | `0` | `4f5db391835059a7…` |
| `clin-07-cdisc-ectdv4-publisher.png` | `2880x1800` | `1,344,584 B` | `249` (`>= 64`) | `4721` | `0` | `88130df9e4e5b206…` |
| `clin-08-gamp5-rtm-binder.png` | `2880x1800` | `1,356,437 B` | `251` (`>= 64`) | `5286` | `0` | `57959b25a6402cba…` |
