# Fault Gate Troubleshooting (`-32110` .. `-32792`)

| Fault Code | Gate Name | Root Cause & Deterministic Resolution |
|---:|---|---|
| `-32110` / `-32501` | Zero-Float Ban | IEEE-754 float literal or FP opcode detected; replace with `BigRat` / `Int64` / `VQbit`. |
| `-32231` | Chairman Ratification Hold | Public registry push or production fleet write requires physical human ratification. |
| `-32520` | LLM Virus Quarantine | External/local float LLM socket (`:1234`, `:11434`, cloud API) blocked by airlock. |
| `-32625` | `AMB-128` Chunk Tamper | `VQZ2` 4 MiB chunk digest mismatch; refuse hydration immediately. |
| `-32632` | Signer-Locus Kill-Switch | Hardware signer lease revoked; unmount WebDAV & iOS `Files.app` with `0 B` plaintext on flash. |
| `-32642` | Gollum Wiki Link Integrity | `.md` suffix detected in internal wiki link; strip extension or use `[[Label|Slug]]`. |
| `-32654` | Sovereign Asset Provenance | Unauthorized diffusion PNG/asset or bilabial mandible leak detected. |
| `-32750` | Private Patent / PII Airlock | Unpublished serial, confirmation code, or personal address blocked from public push. |
| `-32763` | Immutable Snapshot Write | Attempted mutation under `/dav/snapshots/`; copy file to `/dav/live/` instead. |
| `-32764` | RFC 4918 `HTTP 423 Locked` | Exclusive Flicks write lock held by another token; present matching `opaquelocktoken`. |
| `-32765` | Fleet Cell Write Guard | Production `/dav/fleet/cell-01..11/` is read-only without `Gate -32231` patch grant. |
| `-32785` | `ExploitBench-17` / NaN-Box | Surviving `T3..T0` exploit primitive or `Float64` NaN-box pointer detected. |
| `-32790` | Anti-Cartoon Avatar Gate | Rendered avatar had `< 64` luma gradient buckets; route through `64B` LLVM `IOSurface`. |
| `-32792` | iOS FileProvider Jetsam Gate | Partial fetch exceeded `4.5 MiB` working RAM or missed `16 KiB` page alignment. |

See also: [[Home|Home]] · [[Canonical Golden Vectors|Canonical-Golden-Test-Vectors]]
