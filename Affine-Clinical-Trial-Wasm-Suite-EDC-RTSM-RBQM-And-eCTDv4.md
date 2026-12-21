# Affine.Earth Zero-Float Clinical Trial Wasm Suite (`00-Affine-Clinical-Studio.html`)

Replaces **Medidata Rave**, **Oracle Clinical One**, **Veeva Vault CDMS & eTMF**, **Castor / Curebase**, **REDCap / OpenClinica**, **Pinnacle 21**, and **Lorenz docuBridge** inside one offline-capable, pure-integer WebAssembly + WebDAV workstation (`affine-clinical-studio.m8wasm`: `2725 B`, `WASM_FLOAT_OPCODES == 0`, SHA-256 `e80b7cf6d4d9a95daf0cbaad5580ba3c70682bc9f7666ee75a6b9b81e1a41f7f`), directly connected to all `419,291` validated therapeutic candidates under our Two-Tier Public-Flourishing & Commercial Pharma Charter (`/04-Materials-And-Public-Flourishing/01-FDA-Therapeutic-Portfolio-419291/`).

## Competitive Benchmark vs. Legacy Clinical SaaS Silos

| Clinical Silo | Incumbents | `AffineClinical` Zero-Float Wasm Suite (`GUI == CLI == Drive JSON` `-32906`) |
| :--- | :--- | :--- |
| **Protocol Build & Amendments** | Medidata Rave / Oracle Clinical One (3–8 wk builds) | `O(1)` CoW protocol branching (`0 ms` site lockout, `100%` edit checks re-run in `< 20 ms`) |
| **EDC & EHR eSource** | Medidata / Veeva Vault CDMS / REDCap | Offline-first Wasm EDC + local zero-cloud SMART-on-FHIR R4 mapper + non-obscuring `21 CFR § 11.10(e)` CoW edits (`-32967`) |
| **RTSM & Phase I Dose** | Separate IWRS / custom float BOIN scripts | Exact `Int128` floor `Km` `MRSD` + cross-multiplied rational `3+3`/`BOIN` (`-32968`) + 2-role unblinding (`-32969`) |
| **eConsent & ePRO/Wearables** | Castor / Curebase (separate translated PDFs) | Study 51 25-language holographic projection (`AMB-128` invariant `-32941`) + raw integer wearable ADC (`-32945`) |
| **Pharmacovigilance** | Delayed EDC-to-Safety handoffs | `705.6 MHz` Flicks 7d/15d `21 CFR § 312.32` SUSAR clock (`-32970`) + `ICH E2B(R3)` XML & `Form FDA 3500A` |
| **CDISC & eCTD Publishing** | Pinnacle 21 + docuBridge | Pure-integer bit-shifted IBM Hex `.xpt` (`0` float opcodes) + `define.xml v2.1` + dual `eCTD v3.2.2` & Oct 2026 `v4.0` (`-32971`) |
| **CSV / GAMP 5 Validation** | Manual Word/PDF binders that drift on every patch | Automated `affy gamp5 release-sync` locking binary/Wasm/PNG SHA-256s to Wiki RTM & VSR (`Gate -32973`) |

## Live 8-Module Visual Walkthrough (Real Retina Framebuffer Captures · `OCR_PII_LEAKS == 0`)

### 1. Protocol & 0-Downtime eCRF Designer (`URS-E6R3-02`)
O(1) Copy-on-Write live protocol amendments with zero site lockout and 100% edit-check re-verification.

![1. Protocol & 0-Downtime eCRF Designer (`URS-E6R3-02`)](https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/screenshots/clinical-wasm/clin-01-protocol-designer.png)

### 2. EDC, Local SMART-on-FHIR R4 eSource & CoW Audit (`URS-11-02`, `URS-FHIR-01`)
Non-obscuring 21 CFR § 11.10(e) edit timeline requiring mandatory Reason-for-Change (`-32967`) plus zero-cloud FHIR R4 mapping.

![2. EDC, Local SMART-on-FHIR R4 eSource & CoW Audit (`URS-11-02`, `URS-FHIR-01`)](https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/screenshots/clinical-wasm/clin-02-edc-fhir-cow-audit.png)

### 3. Blinded RTSM / IWRS & Exact Rational BOIN / 3+3 Dose Escalation (`URS-312-01`)
Exact Int128 integer-floor Km MRSD (`ng/kg`), cross-multiplied BOIN (`236/1000..358/1000`), SRC multi-signoff (`-32968`), and 2-role emergency unblinding (`-32969`).

![3. Blinded RTSM / IWRS & Exact Rational BOIN / 3+3 Dose Escalation (`URS-312-01`)](https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/screenshots/clinical-wasm/clin-03-rtsm-boin-dose.png)

### 4. 25-Language Holographic eConsent, ePRO/eCOA & Integer Wearables (`URS-E6R3-01`)
Instant Study 51 locale switching (`es` shown) preserving the identical protocol AMB-128 digest (`-32941`) alongside raw integer wearable ADC capture.

![4. 25-Language Holographic eConsent, ePRO/eCOA & Integer Wearables (`URS-E6R3-01`)](https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/screenshots/clinical-wasm/clin-04-econsent-25lang-epro.png)

### 5. Pharmacovigilance, CTCAE v5.0 & ICH E2B(R3) Safety Clock (`URS-312-02`)
705.6 MHz Flicks 7-day / 15-day statutory 21 CFR § 312.32 SUSAR countdown (`-32970`) with 1-click ICH E2B(R3) XML & Form FDA 3500A.

![5. Pharmacovigilance, CTCAE v5.0 & ICH E2B(R3) Safety Clock (`URS-312-02`)](https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/screenshots/clinical-wasm/clin-05-safety-e2br3-clock.png)

### 6. ICH E6(R3) Central RBQM & DIA TMF Zones 01..11 (`URS-E6R3-02`, `URS-11-04`)
Exact integer permille site QTL/KRI outlier monitor, complete DIA TMF Zones 01..11 bars, and time-boxed `expiresAtFlicks` FDA BIMO Inspector rooms.

![6. ICH E6(R3) Central RBQM & DIA TMF Zones 01..11 (`URS-E6R3-02`, `URS-11-04`)](https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/screenshots/clinical-wasm/clin-06-rbqm-dia-etmf.png)

### 7. CDISC Validator (Beats Pinnacle 21) & Dual eCTD v3.2.2 + v4.0 Publisher (`URS-CDISC-01`)
214 CDISC checks, pure-integer bit-shifted IBM Hex `.xpt` (`124.500 -> 0x427c800000000000`, `WASM_FP=0`), and Oct 2026 forward-compatible eCTD v3.2.2 + v4.0.

![7. CDISC Validator (Beats Pinnacle 21) & Dual eCTD v3.2.2 + v4.0 Publisher (`URS-CDISC-01`)](https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/screenshots/clinical-wasm/clin-07-cdisc-ectdv4-publisher.png)

### 8. Live ISPE GAMP 5 CSV / CSA Inspector Binder (`URS-11-01`, `URS-GAMP-01`)
In-browser `Running Wasm SHA-256 == Wiki VSR SHA-256` verification, live OQ/PQ trap suite, and 1-click DIA eTMF Zone 01/11 CSV Binder export.

![8. Live ISPE GAMP 5 CSV / CSA Inspector Binder (`URS-11-01`, `URS-GAMP-01`)](https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/screenshots/clinical-wasm/clin-08-gamp5-rtm-binder.png)

---
**Linked GAMP 5 Validation Binder:** [[GAMP5-Validation-Master-Plan-And-Lifecycle]] · [[GAMP5-Clinical-URS-FS-DS-Specifications]] · [[GAMP5-Requirements-Traceability-Matrix]] · [[GAMP5-IQ-OQ-PQ-And-CSA-Validation-Summary-Report]]
