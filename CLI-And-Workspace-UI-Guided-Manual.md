# Pillar 16 — Declarative Drive-JSON Control Plane (`GUI == CLI == JSON`) & 5-Tab Workspace Manual

> [!IMPORTANT]
> **Supreme Isomorphism Law (`M8DeclarativeDriveJSONControlBusCourt`, `Gate -32906`):** Neither the native SwiftUI apps (`AffyStudioPro.app`, `AffyiOSApp`) nor `00-Affine-Workspace.html` can perform any action that the `affy` CLI cannot perform. Both read `/00-Control-Plane/workspace.ui.json` and write deterministic `/00-Control-Plane/intents/*.intent.json` files carrying a verbatim `equivalentAffyCLICommand`.

## 1. Five Stateless Workspace Tabs (`M8UnifiedWorkspaceGUIAndWikiGuideCourt`, `-32903..-32905`)
1. **Chat & Cobot** — Renders the live `LocAvatar 3D Plate` (`129b PASS`) and `/00-Control-Plane/chat.thread.jsonl` · CLI: `affy -p "..." --json`
2. **Mirror & Queues** — Manages 1:1 tarball-free mirrors (`-32847`), `Auto-Affinizer`, scoped `Minis/`, and legacy pipes · CLI: `affy vault mount && affy queue status`
3. **Wallets** — Displays PQ auto-rolling public receive hashes and exact `Int128` atomic balances (`0` private keys `-32862`, `0` float literals `-32863`) · CLI: `affy drive wallets`
4. **Team & FDA** — Governs `/affine.team.json`, bilateral 6-level `affine.share.json`, `/09-FDA-Clinical-Trials/portfolio.fda.json`, and `/10-Regulator-Inspection-Room/` · CLI: `affy clinical compile-all-fda-ind && affy team verify`
5. **Wiki & Apps** — Exposes the CoW Central Proof Wiki and all 7 OS client packages in `/00-Apps-And-Clients/` · CLI: `affy drive clients`

## 2. Intent Spool & Receipt Verification (`Gates -32906 .. -32910`)
- `affy intent submit --id seq-000042 --cli "affy clinical compile-all-fda-ind --stage-gate32231"` writes `/00-Control-Plane/intents/seq-000042.intent.json` and seals `/00-Control-Plane/receipts/seq-000042.receipt.json` with an `AMB-128` receipt.
- `affy intent verify <path-to-intent.json>` validates any dropped JSON file from a GUI click, Zed, or legacy ERP/LIMS script and rejects GUI-only RPCs (`-32906`), float/secret leaks (`-32907`), replayed sequences (`-32908`), missing hardware signatures (`-32909`), or missing local Wiki guides (`-32910`).
- `affy status --json` prints the exact `/00-Control-Plane/workspace.ui.json` view-model.

See also: [[15. FDA 21 CFR Part 11, S4 Team Sharing & Regulator Room|FDA-21CFR-Part11-eTMF-And-eCTD-Clinical-Trial-Architecture]] · [[13. Unified affy / vqzip CLI & Zed ACP v1|Affy-CLI-Text-Cobot-VQZip-And-ACP-IDE-Matrix]] · [[Home|Home]]
