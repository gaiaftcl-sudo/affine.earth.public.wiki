# Pillar 14 — ISO/IEC 21838-2 (BFO-2020), CCO, ODK & SSSOM Zero-Float Ontology Folder Standard

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/ontology-iso21838-bfo-cco-odk-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/ontology-iso21838-bfo-cco-odk-light.svg">
    <img alt="ISO/IEC 21838-2 BFO-2020, CCO and ODK Zero-Float Ontology Folder Standard" src="https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/ontology-iso21838-bfo-cco-odk-dark.svg" width="900">
  </picture>
</div>

> [!IMPORTANT]
> **Zero-Float Semantic Interoperability (`M8OntologyStandardFolderAndDatatypeCourt`, Gates `-32872..-32875`):** `Affine.Earth/08-Ontologies/` unifies the **ISO/IEC 21838-2:2021 (`BFO-2020`) + `CCO` / `IOF`** semantic hierarchy with the **Ontology Development Kit (`ODK`) + OASIS `catalog-v001.xml`** on-disk layout so Protégé, `ROBOT`, LinkML, and defense/industrial/clinical pipelines open mounted CoW `VQZ2` folders natively offline with zero internet egress.

## 1. Canonical 3-Tier Directory Hierarchy (`08-Ontologies/`)
1. **`00-top-level-iso21838/` (`owl/`, `common-logic/`, `sparql/`):** Anchors `BFO-2020` *Continuant* entities directly to `S4` spatial registers and *Occurrent* processes to `705,600,000 Hz` Flicks `C4` worldlines (`Gate -32874`).
2. **`01-mid-level-cco/`:** Common Core Ontologies mid-level bridge (`AgentOntology`, `ArtifactOntology`, `EventAndProcessOntology`, `InformationEntityOntology`, `UnitsOfMeasureOntology`).
3. **`02-domains/DOM_01..DOM_10/`:** Full `ODK` directory contract (`catalog-v001.xml`, `<id>-base.ttl`, `<id>-full.ttl`, `src/ontology/<id>-edit.ofn`, `src/ontology/imports/`, `src/ontology/components/`, `src/templates/`, `src/sparql/`, and `m8-court-bindings/`, enforced by `Gate -32873`).
4. **`03-crosswalks-and-mappings/*.sssom.tsv`:** Deterministic tab-separated **SSSOM** mappings from legacy ERP/CAD/LIMS schemas to formal `BFO`/`CCO`/`Affine` IRIs with exact rational confidences (`1/1`).

## 2. Hard Ban on IEEE-754 OWL2 Datatypes (`Gate -32872`)
- Standard OWL2 files frequently type tolerances, measurements, and prices as `xsd:float` or `xsd:double`, injecting IEEE-754 mantissa shear into OWL reasoners.
- `Affine.Earth` hard-rejects `xsd:float`, `xsd:double`, `XMLSchema#float`, and `XMLSchema#double` across all `.ttl`, `.ofn`, `.owl`, and SHACL artifacts (`Gate -32872`) via `forbid_ieee754_float_datatypes.sparql`, mandating **`xsd:integer`**, **`xsd:decimal`**, or W3C **`owl:rational`** (`BigRat`).
- Every shared concept locus carries exact 25-language Study 51 `skos:prefLabel` invariants (`exactly_1_prefLabel_per_lang.sparql`).

## 3. CLI & Auto-Affinizer Integration
- `affy ontology init [dir]` — Scaffolds a compliant ISO/IEC 21838-2 + ODK folder tree.
- `affy ontology verify /Volumes/Affine.Earth/08-Ontologies` — Verifies offline `catalog-v001.xml` + all 10 `DOM_01..DOM_10` ODK domains with zero `xsd:float`/`xsd:double` violations.
- `affy ontology crosswalk <file>` — Strips `xsd:float`/`xsd:double` -> `owl:rational` and emits an `AMB-128`-sealed `.sssom.tsv` crosswalk.

See also: [[13. Unified affy / vqzip CLI & Zed ACP v1|Affy-CLI-Text-Cobot-VQZip-And-ACP-IDE-Matrix]] · [[4. vQbit 3-Root WebDAV & iOS Drive|Sovereign-vQbit-WebDAV-And-Live-Recovery]] · [[Home|Home]]
