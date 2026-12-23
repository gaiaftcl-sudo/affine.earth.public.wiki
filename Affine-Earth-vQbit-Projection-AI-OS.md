# Affine Earth vQbit Projection AI OS

![Swift 6.4](https://img.shields.io/badge/Core-Swift_6.4_%2B_C11-orange) ![Zero Float](https://img.shields.io/badge/ARITH__FLOAT__OPCODES-0-brightgreen) ![Python](https://img.shields.io/badge/Python_Runtime-0%25-success) ![Core Wasm](https://img.shields.io/badge/Core_Wasm-168%2C987_B-blue)

**Pure Swift 6.4 & C11 · `ARITH_FLOAT_OPCODES == 0` (`-mgeneral-regs-only`) · Bit-Exact Rational `M8 = S4 x C4` Replay Across `ARM64`, `x86_64` & `WebAssembly`**

> **Engineering Integrity Policy (ALCOA+ / Bucket-A Only):** This public Wiki publishes **only** verified, runnable Bucket-A capabilities backed by real machine disassembly, live endpoints, or physical hardware execution. Uninstalled third-party Linux desktop packages, games, and external application suites are not claimed as shipped; our native Linux `aarch64` OS and dual-libc Stage-0 compiler VFS are clearly tracked below as active GAMP 5 Stage-0 qualification work.

---

## 1. Verified Bucket-A Core Capabilities

| Verified Component | What Is Real & Reproducible Today | Verification |
| :--- | :--- | :--- |
| **Zero-Float `vQbit` (`M8 = S4 x C4`) Core & `.m8wasm` (`168,987 B`)** | Pure integer Cayley-Klein / Pythagorean rotor arithmetic, exact rational linear algebra (Bareiss/Simplex), zero IEEE-754 opcodes under `-mgeneral-regs-only`, bit-identical across `arm64`, `x86_64`, and `wasm32`. | [60-Sec Audit](https://affine.earth/verify-60sec.sh) · [RPN Calculator](https://affine.earth/language-game/calculator.html) |
| **Remote MCP Mathematical Verification Court** | Live zero-float mathematical verification & language-game MCP endpoint (`https://affine.earth/language-invariant/mcp`) and OpenAI-compatible inference surface (`/v1/models`). | [Live Models](https://affine.earth/v1/models) |
| **Study 51 Compositional Morphology & Language-Game Core** | Pure integer morphological realization and multi-turn conversational language-game routing without external float LLM dependencies. | [[Architecture|Architecture-Zero-Float-M8-Substrate]] |
| **Sovereign WebDAV Virtual Drive (`https://dav.affine.earth/`)** | Native POSIX TCP/HTTPS WebDAV server (`affine-vqbit-webdavd`) mountable in Finder, Windows Explorer, iOS Files, and Linux `davfs2`, with RFC 7617 Basic Auth partitioning between public and Chairman workspaces. | [[Mount Drive Guide|HowTo-Mount-Affine-vQbit-Drive-Mac-Linux-iPhone]] |
| **Opaque Encrypted `M*` (`*.m8s`) Hardware VFS Storage** | Content-addressed `64 MiB` (`67,108,864 B`) opaque `*.m8s` encrypted slabs + dual `89 B` `M8_SUPER.A/.B` superblocks verified on physical removable media (`/Volumes/AffineMicroSD`) with zero plaintext filenames exposed on host OS inspection. | [[Opaque M* VFS|Opaque-MStar-VFS-Drives-AirGap-Git-Mirror-And-GAMP5-Auditor-Probe]] · [`examples/16`](https://github.com/gaiaftcl-sudo/affine.earth.public/tree/main/examples/16-opaque-mstar-vfs-airgap-auditor-probe) |
| **Runnable Standalone C11 Zero-Float Kernels (`examples/`)** | Cold-laptop verifiable C11 starters for Actuarial Reserve, Clinical GAMP-5 Dosing Guard, Tactical Sensor Fusion, MCP Ledger Gateway, Integer Fusion MHD (`div(B)==0`), Exact `128-bit` GCD Kaplan-Meier (`729/1000`) & `147:160` Audio Resampler, and Opaque `*.m8s` Slab Naming. | [`affine.earth.public/examples`](https://github.com/gaiaftcl-sudo/affine.earth.public/tree/main/examples) |
| **Interactive World-0 Browser Sandbox** | Browser-runnable symplectic integer storm-surge simulation comparing exact integer conservation against IEEE-754 float drift (`[G]`). | [Play Live](https://affine.earth/play/) |

---

## 2. Active Development: Native Linux `aarch64` Stage-0 Dual-Libc Compiler VFS

We are actively bootstrapping and qualifying a native `aarch64` Linux `6.12` (`Virtualization.framework`) Stage-0 dual-libc (`musl` + `glibc`) zero-float compiler `EROFS` sysroot under ISPE GAMP 5 (Second Edition) and FDA CSA ALCOA+ evidence rules:

- **In-Guest Native Linux `ELF64` Toolchain:** `clang` + `ld.lld` + `llvm-objdump` + `affy-cc` (`--abi=musl` static/dynamic zero-float + `--abi=glibc` dynamic-only LGPL fence) running inside a real booted `Linux 6.12` guest kernel.
- **No Unbuilt Distro/App Claims:** Desktop compositors (`wlroots`), IDEs, container runtimes, and third-party open-source applications will be documented as shipped **only** after their native Linux `ELF64` binaries are compiled from upstream source inside the booted guest and verified against raw serial execution transcripts.

---

## 3. Clean-Room Verification in 60 Seconds

```sh
cd /tmp && curl -fsSL https://affine.earth/verify-60sec.sh | sh
```

*Code-Available Sovereignty License. Core `.m8wasm` engine: `168,987 B`. Headquartered in Norwich, Connecticut.*
