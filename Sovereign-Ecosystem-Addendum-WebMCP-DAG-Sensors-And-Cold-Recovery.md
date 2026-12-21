# Sovereign Ecosystem Addendum: WebMCP, DAG Royalties, Edge Sensors & Cold Recovery

> **Core Kernel Lock:** `affine-hologram-client.m8wasm` (`168,987 B`, SHA-256 `ca810c32314bab96ab3e1567a95740bfb04d071809a1fdf22c24b886e9e8e472`, `FLOAT_OPCODES == 0`) · **Core Court:** `M8SovereignEcosystemAddendumCourt` (`Gates -32944..-32948`, `100.00%` `llvm-cov`)

## Overview

Every browser, edge hardware, economic settlement, forensic, and disaster-recovery surface of Affine.Earth mounts directly inside the **`GUI == CLI == Drive JSON`** filesystem (`/Volumes/Affine.Earth`) with zero background daemons (`Gate -32826`) and zero floating-point opcodes (`FLOAT_OPCODES == 0`).

| Addendum Layer | Mounted Drive Path | `affy` CLI Command | Hard Gate |
|---|---|---|---|
| **1. In-Browser `WebMCP` (`navigator.modelContext`) + `AAS-1`** | `/00-Control-Plane/webmcp.manifest.json` + `/js/affine-webmcp-bridge.js` | `affy webmcp verify` | `-32946` / `-32501` |
| **2. Origin-Free Economy & Dependency-DAG Royalties** | `/13-Origin-Free-Economy-And-DAG-Royalties/dependency-dag-ledger.json` | `affy dag settle --gross <atomic>` | `-32944` / `-32948` |
| **3. Embodied Sensors (`Pod-Lite MLX90640` & `Muse S Athena/Opal`)** | `/14-Embodied-Sensors-And-Edge-Pods/` | `affy sensor verify` | `-32945` |
| **4. Civic Shield Unbounded N-Hop Forensics** | `/15-Civic-Shield-And-Forensics/forensic-traceback.jsonl` | `affy shield trace` | `-32929` / `-32931` |
| **5. Air-Gapped Cold-Recovery Kit (Shamir 2-of-3)** | `/00-Apps-And-Clients/08-offline-cold-recovery/` | `affy vault export-cold-kit` | `ca810c32...` |
| **6. On-Demand `VQZ2` Bit-Rot Scrub & Hetzner S3 Self-Heal** | `/00-Control-Plane/scrub.health.json` | `affy vault scrub --repair-from-s3` | `-32947` / `-32826` |
| **7. Regional & Federal Executive Briefs** | `/10-Regulator-Inspection-Room/Regional-And-Federal-Briefs/` | `affy brief export` | `-32897` |

## 1. Exact `Int128` Dependency-DAG Royalty Settlement (`-32944` / `-32948`)

Incoming commercial settlements split across upstream artifact dependency graphs using exact `Int128` basis points (`denominator == 10,000`), sweeping any remainder deterministically to the treasury rollover locus so `SUM(payouts) + treasurySweep == grossPayment` with **exact zero residual** (`-32944`). Every payout enforces one-time post-quantum hash-shielded rollover addresses; reusing any spent PQ address traps immediately at **`Gate -32948`**.

## 2. In-Browser `WebMCP` + `AAS-1` (RFC 9421 / RFC 9530) (`-32946`)

`PublicStatic/js/affine-webmcp-bridge.js` registers zero-float tools into `navigator.modelContext` (`affine_validation_game_play`, `affine_webdav_switch_locale`, `affine_dag_royalty_settle`, `affine_lean_slop_audit`), enforces lexical rejection of IEEE-754 decimal/scientific literals (`-32501`), and attaches RFC 9421 `Signature-Input` + RFC 9530 `Content-Digest` headers bound to the frozen `168,987 B` kernel.

## 3. Embodied Edge Sensors & WebDAV Forensic Bus (`-32945` / `-32929` / `-32931`)

- **Pod-Lite (`MLX90640` LWIR+NIR on Raspberry Pi Zero 2 WH)** and **Muse S Athena/Opal** stream raw integer ADC frames timestamped monotonically on the `705,600,000 Hz` Flicks clock (`-32945` blocks float contamination or clock rollback).
- Every blocked WebDAV XXE (`-32929`) or NFD Unicode (`-32931`) probe is automatically appended with an `AMB-128` seal into `/15-Civic-Shield-And-Forensics/forensic-traceback.jsonl`.

## 4. Zero-Daemon On-Demand Scrub & Air-Gapped Cold Recovery (`-32947`)

- Run `affy vault scrub --repair-from-s3` on demand (zero `cron` or `LaunchAgent` polling daemons) to verify every `4 MiB` `VQZ2` archive chunk against `affine-earth-blob-transit` and write `/00-Control-Plane/scrub.health.json`.
- Run `affy vault export-cold-kit` to stage an air-gapped Shamir 2-of-3 recovery kit containing the frozen `168,987 B` `.m8wasm` kernel and cross-OS zero-float binaries.

## Related Pages
- [[Home]]
- [[Wittgensteinian-Validation-Language-Games-And-25Lang-WebDAV]]
- [[Sovereign-Constructive-Math-Proofs-Vs-Lean-Slop]]
- [[Sovereign-vQbit-WebDAV-And-Live-Recovery]]
