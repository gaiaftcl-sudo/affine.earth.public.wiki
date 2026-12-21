# Pillar 15 — FDA 21 CFR Part 11, 11-Zone eTMF, eCTD v4.0, S4 Bilateral Team Sharing & Time-Boxed Regulator Inspection Rooms

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/fda-part11-team-multisignoff-regulator-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/fda-part11-team-multisignoff-regulator-light.svg">
    <img alt="FDA 21 CFR Part 11, S4 Origin Bilateral Share and Time-Boxed Regulator Inspection Room" src="https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/fda-part11-team-multisignoff-regulator-dark.svg" width="900">
  </picture>
</div>

> [!IMPORTANT]
> **Zero-Float Regulated Governance (`Gates -32876 .. -32902`):** Combines `M8FDAClinicalPart11AndECTDCourt`, `M8FDACandidateBatchSubmissionCompilerCourt`, `M8S4OriginOwnershipAndBilateralShareCourt`, and `M8TeamAdminMultiSignoffAndRegulatorLeaseCourt` (`FLOAT_OPCODES == 0`, `68/68` core courts at `100.00%` `llvm-cov`, bit-frozen `168,987 B` core kernel `ca810c32314b...`).

## 1. FDA 21 CFR Part 11, 11-Zone eTMF & eCTD v3.2.2 / v4.0 (`09-FDA-Clinical-Trials/`)
- **Zero Shared Accounts (`Gate -32876`):** Hard-bans generic logins (`admin`, `shared`, `lab`, `cro`) per `21 CFR § 11.10(d)/(g)`.
- **Non-Obscuring CoW Audit Trail (`Gate -32877`):** Preserves every prior `VQZ2` revision untouched (`§ 11.10(e)`) with mandatory human reason-for-change and `§ 11.50`/`§ 11.70` non-excisable `AMB-128` linked signature manifestations.
- **FDA Technical Rejection Preflight (`Gate -32879`):** Pre-verifies `index.xml` (eCTD v3.2.2), `submissionunit.xml` (Oct 2026+ eCTD v4.0), `ts.xpt`, `define.xml`, and exact `Int128` `Km` `HED`/`MRSD` floor dose math (`Gate -32888`) across all 11 CDISC/DIA eTMF zones and `m1`–`m5` modules.

## 2. S4 Origin Ownership & 6-Level Bilateral `affine.share.json` (`Gates -32891 .. -32896`)
- Every `Affine.Earth` drive anchors to the hardware-signed `S4` coordinate of its opener (`-32891`), with public `t0` resources immediately available at `Level 1: PUBLIC_ORIGIN_READ`.
- Sharing ANY item (folder subtree, single file, work queue, ontology module, or FDA dossier) across Levels `0..6` requires **bilateral 2-person hardware confirmation** (`signerA != signerB`, `-32892`) plus explicit bilateral children-cascade consent when sharing recursively (`-32893`).
- Edits NEVER overwrite public `t0` originals (`-32895`): Level 1/2 edits fork to a personal `S4` overlay; Level 4 edits stage in `04-Safety-Gate-32231/Team-Proposals/`; Level 3/5/6 edits auto-fork CoW `VQZ2` deltas propagated to the Owner and all confirmed peers.

## 3. Declarative `affine.team.json`, Multi-Signoff Engine & `10-Regulator-Inspection-Room/` (`Gates -32897 .. -32902`)
- **Team Admin Lock (`-32898` / `-32902`):** Only `S4_ORIGIN_ADMIN` with verified hardware signature may mutate `affine.team.json`, with zero shared IDs permitted.
- **Role-Separated Multi-Signoff (`-32899` / `-32900`):** Enforces ordered or unordered `M`-of-`N` distinct human role steps (e.g., `SCIENTIFIC_REVIEWER -> SPONSOR_REGULATORY_APPROVER`); a single individual holding multiple roles cannot sign two slots on the same change (`-32899`).
- **Time-Boxed `expiresAtFlicks` Multi-Regulator Leases (`-32897` / `-32901`):** Grants FDA, EMA, DoD/CMMC, SEC/SOX, and ISO/Notified-Body auditors strictly `Level 2` read-only access inside `10-Regulator-Inspection-Room/` with automatic key zeroization at `nowFlicks >= expiresAtFlicks`.
- **CLI Suite:** `affy clinical`, `affy share`, `affy team`, `affy signoff`, and `affy regulator`.

See also: [[14. ISO/IEC 21838-2 BFO, CCO & ODK Ontologies|Ontology-Architecture-ISO21838-BFO-CCO-And-ODK-Standard]] · [[13. Unified affy / vqzip CLI & Zed ACP v1|Affy-CLI-Text-Cobot-VQZip-And-ACP-IDE-Matrix]] · [[Home|Home]]
