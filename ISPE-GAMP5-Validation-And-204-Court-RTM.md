# ISPE GAMP 5 (2nd Ed.) & FDA CSA ALCOA+ Validation Framework

> **Integrity Mandate (Updated 2026-12-23):** Validation evidence must satisfy **ALCOA+** (Attributable, Legible, Contemporaneous, Original, Accurate, Complete, Consistent, Enduring, Available). Caller-populated host struct checks and synthetic benchmark generators are explicitly prohibited (`CAPA-2026-003`).

## 1. Software Categorization (ISPE GAMP 5 Second Edition)

| GAMP 5 Category | Affine Scope | Required Verification Evidence |
| --- | --- | --- |
| **Category 1 (Infrastructure & Seed Tools)** | Booted `Linux 6.12` `aarch64` kernel (`Virtualization.framework`), `EROFS` kernel module, upstream seed `clang`/`ld.lld`/`musl`/`glibc` packages | Upstream supplier `SHA-256` digests, raw in-guest `uname -a`, `/proc/version`, `/proc/mounts` (`erofs ro`) |
| **Category 5 (Custom Core, Compiler Driver & SDK)** | Zero-float `vQbit` ($M^8 = S^4 \times C^4$) core, `.m8wasm` (`168,987 B`), `affine-vqbit-webdavd`, opaque `*.m8s` VFS cipher, `/usr/bin/affy-cc`, `libaffine_sdk` | Real machine-code disassembly (`ARITH_FLOAT_OPCODES == 0`), positive & negative fault-injection OQ tests (float rejection `-33137`, LGPL static-link block `-33140`, read-only `EROFS` rejection), and reproducible PQ builds |

## 2. Verified Physical & In-Guest Evidence Records
- **Physical Removable Media Opaque `*.m8s` VFS:** Verified directly on mounted `/Volumes/AffineMicroSD` (`M8_SUPER.A/.B` `89 B` + `5 × 64 MiB` opaque `*.m8s` slabs, `0` plaintext host filenames).
- **Stage-0 Native Linux `aarch64` Dual-Libc Compiler Qualification:** Actively executed inside a real booted `Linux 6.12` `VZVirtualMachine` guest with raw contemporaneous serial transcripts archived under `Validation/gamp5/toolchain-qualification/evidence/`.
- **Release Approval Gate:** All production validation summary reports remain held at `AWAITING_CHAIRMAN_GATE_32231` until physical human review and sign-off.
