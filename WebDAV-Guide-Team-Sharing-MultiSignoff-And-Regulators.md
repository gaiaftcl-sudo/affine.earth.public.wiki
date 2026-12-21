# Team Sharing (`affine.share.json`), Multi-Signoff (`affine.team.json`), Regulators & PQ Wallets

> **Core Courts:** `M8S4OriginOwnershipAndBilateralShareCourt` (`-32891..-32896`), `M8TeamAdminMultiSignoffAndRegulatorLeaseCourt` (`-32897..-32902`), `M8SovereignEcosystemAddendumCourt` (`-32944..-32948`)

## 1. Bilateral 2-Party `S4` Share & Recursive Child-Cascade Confirmation (`Gate -32892` / `-32893`)

Every share grant across folders, files, or dossiers requires hardware-verified signatures from both Party A (grantor) and Party B (grantee), explicit recursive child confirmation, and automatic Copy-on-Write forking.

![Bilateral 2-Party Share and Child Cascade Confirmation](https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/screenshots/webdav/gov-01-bilateral-2party-share-confirm.png)

## 2. Role-Separated Multi-Signoff & Non-Obscuring `21 CFR § 11.10(e)` CoW Diff (`Gate -32899`)

Single-person self-cosigning is blocked at the ABI level (`Gate -32899`), shared accounts are forbidden (`Gate -32876` / `-32902`), and every promoted edit preserves the prior CoW snapshot non-obscured side-by-side.

![Multi-Signoff 3-Role Stepper and CoW Diff](https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/screenshots/webdav/gov-02-multisignoff-3role-cow-diff.png)

## 3. Time-Boxed `10-Regulator-Inspection-Room/` (`expiresAtFlicks` `Gate -32897`)

Inspectors from FDA, EMA, DoD/CMMC, or SEC mount a strictly read-only Level-2 inspection room whose ephemeral keys auto-zeroize at the exact `705,600,000 Hz` Flicks lease deadline unless bilaterally renewed.

![Regulator Inspection Room and Flicks Lease](https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/screenshots/webdav/gov-03-regulator-expiresatflicks-room.png)

## 4. Post-Quantum 100% Auto-Rolling Wallets & `Int128` DAG Royalties (`Gate -32944` / `-32948`)

Private keys never touch JSON (`Gate -32862`), confirmed balances use quoted exact atomic `Int128` strings (`Gate -32863`), and spending rolls 100% (`10,000 bps`) to a fresh one-time PQ hash-shielded address (`Gate -32948`).

![Post-Quantum Auto-Rolling Wallets and DAG Royalties](https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/screenshots/webdav/gov-04-pq-wallet-100pct-rollover.png)

## Related Guides
- [[FDA-21CFR-Part11-eTMF-And-eCTD-Clinical-Trial-Architecture]]
- [[WebDAV-Guide-Validation-Games-FDA-Materials-Math]]
- [[Sovereign-Ecosystem-Addendum-WebMCP-DAG-Sensors-And-Cold-Recovery]]
