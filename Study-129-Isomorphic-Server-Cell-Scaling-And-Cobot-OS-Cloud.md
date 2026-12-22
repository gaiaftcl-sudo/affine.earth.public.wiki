# Study 129 — Isomorphic 4-Tier Server-Cell Scaling (`K8s Pod -> vVM -> vContainer -> vQbit`)

**Verdict:** `PASS (S4 == 0, ARITH_FLOAT_OPCODES == 0)` across **Mac16,6 (`arm64` XNU 16 KiB)**, **Apple M4 EL2 Hardware `Hypervisor.framework` (`hv_vm_create`, `CPACR_EL1.FPEN = 0`)**, and **Lima Debian 13 (`aarch64` Linux `6.12.122+deb13-cloud-arm64` + `CLONE_NEWIPC|CLONE_NEWUTS`)**.

## 1. Empirical Decision Gate Summary

- **Hierarchical Sweet Spot (`64 vVMs x 64 vContainers` = `4,096` active service units inside only `64` Kubernetes Pods `< 110 maxPods`):**
  - **Linux (`Lima Debian 13 aarch64`):** `1.93 ms` wall spawn (`17.9x` faster than `1024 x 4`), `68 MiB` aggregate RSS (`14.2x` smaller than `1024 x 4`), `p50 = 35 ns`, `p99 = 276 ns` (`3.8x` lower tail latency).
  - **macOS (`Mac16,6` M4 Pro):** `33.28 ms` wall spawn (`15.8x` faster than `1024 x 4`), `102 MiB` aggregate RSS (`13.7x` smaller than `1024 x 4`), `p50 = 41 ns`, `p99 = 405 ns` (`5.55x` lower tail latency).
- **Sub-Millisecond Live Boundary Morphism (`L0 vQbit -> L1 vContainer`, `1,088 B` = `64 B` Cell + `1,024 B` STM):**
  - **Linux (`Lima aarch64`):** **`105 us`** (`74,383` Flicks — `< 0.63%` of one `60 Hz` `16.67 ms` frame), `FrameSeqPreserved = 1440`, `S4 = 0`.
  - **macOS (`Mac16,6`):** **`688 us`** (`485,453` Flicks — `4.1%` of one `60 Hz` frame, `< 1,000 us` Court #130 Gate `-32765`), `FrameSeqPreserved = 1440`, `S4 = 0`.
- **Phase-1B Apple M4 EL2 Hardware Stage-2 TLB Curve (`64 MiB` RO DAX Slab, `256 x 16 KiB` Stride Walk, `CPACR_EL1.FPEN = 0`):**
  - `N = 64` concurrent hardware EL2 VMs holds `p50/S2Pg = 2,585 ns` (`2.58 us`), scaling cleanly all the way to XNU's `127`-VMID ceiling (`p50/S2Pg = 2,759 ns`).

## 2. Measured Tables (`ARITH_FLOAT_OPCODES == 0`)

### A. Linux (`Lima Debian 13 aarch64`, Kernel `6.12.122+deb13-cloud-arm64`)

| Cell Topology (`N x M`) | K8s Pod Load | Wall Spawn | p50 Step | p99 Step | Aggregate RSS | Invariant |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| `1 vVM x 4096 vContainers` | 1 | `4,034 us` | `53 ns` | `221 ns` | `21 MiB` | `PASS (S4=0)` |
| `16 vVMs x 256 vContainers` | 16 | `935 us` | `42 ns` | `697 ns` | `33 MiB` | `PASS (S4=0)` |
| `32 vVMs x 128 vContainers` | 32 | `1,173 us` | `39 ns` | `325 ns` | `46 MiB` | `PASS (S4=0)` |
| **`64 vVMs x 64 vContainers`** | **64** | **`1,928 us`** | **`35 ns`** | **`276 ns`** | **`68 MiB`** | **`PASS (S4=0)`** |
| `128 vVMs x 32 vContainers` | 128 | `3,627 us` | `38 ns` | `433 ns` | `120 MiB` | `PASS (S4=0)` |
| `256 vVMs x 16 vContainers` | 256 | `8,351 us` | `42 ns` | `1,014 ns` | `241 MiB` | `PASS (S4=0)` |
| `1024 vVMs x 4 vContainers` | 1,024 | `34,496 us` | `75 ns` | `1,051 ns` | `964 MiB` | `PASS (S4=0)` |

### B. macOS (`Mac16,6` M4 Pro, XNU 16 KiB Pages)

| Cell Topology (`N x M`) | K8s Pod Load | Wall Spawn | p50 Step | p99 Step | Aggregate RSS | Invariant |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| `1 vVM x 4096 vContainers` | 1 | `3,606 us` | `36 ns` | `160 ns` | `17 MiB` | `PASS (S4=0)` |
| `16 vVMs x 256 vContainers` | 16 | `9,195 us` | `38 ns` | `187 ns` | `37 MiB` | `PASS (S4=0)` |
| `32 vVMs x 128 vContainers` | 32 | `16,726 us` | `41 ns` | `287 ns` | `59 MiB` | `PASS (S4=0)` |
| **`64 vVMs x 64 vContainers`** | **64** | **`33,277 us`** | **`41 ns`** | **`405 ns`** | **`102 MiB`** | **`PASS (S4=0)`** |
| `128 vVMs x 32 vContainers` | 128 | `65,245 us` | `46 ns` | `530 ns` | `189 MiB` | `PASS (S4=0)` |
| `256 vVMs x 16 vContainers` | 256 | `133,675 us` | `53 ns` | `1,250 ns` | `363 MiB` | `PASS (S4=0)` |
| `1024 vVMs x 4 vContainers` | 1,024 | `524,737 us` | `93 ns` | `2,249 ns` | `1,393 MiB` | `PASS (S4=0)` |

### C. Phase-1B Hardware EL2 Stage-2 TLB Curve (`Mac16,6`, `hv_vm_create`, `CPACR_EL1.FPEN = 0`)

| Concurrent EL2 HVF vVMs | Wall Time | p50 / S2 Page | p99 / S2 Page | Avg RSS / vVM | Hardware Gate |
| ---: | ---: | ---: | ---: | ---: | --- |
| `1` | `12,881 us` | `1,139 ns` | `1,210 ns` | `67,552 KiB` | `PASS (EL2 S2+FPEN=0)` |
| `8` | `12,920 us` | `1,695 ns` | `2,160 ns` | `67,558 KiB` | `PASS (EL2 S2+FPEN=0)` |
| `16` | `21,352 us` | `2,369 ns` | `6,531 ns` | `67,562 KiB` | `PASS (EL2 S2+FPEN=0)` |
| `32` | `37,863 us` | `2,498 ns` | `13,460 ns` | `67,567 KiB` | `PASS (EL2 S2+FPEN=0)` |
| **`64`** | **`72,836 us`** | **`2,585 ns`** | **`15,972 ns`** | **`67,570 KiB`** | **`PASS (EL2 S2+FPEN=0)`** |
| `127` | `142,023 us` | `2,759 ns` | `17,562 ns` | `67,576 KiB` | `PASS (EL2 S2+FPEN=0)` |

---

## 3. Courts `#123–#130` & Debian-Free Self-Hosting Forge (`v1.0.0-cobot-os-cloud`)

- **All-6-Platform Micro-Cell VMM & Symmetric `vContainer` Suite (`Courts #123–#128`, `100.00%` `llvm-cov`, `ARITH_FLOAT_OPCODES == 0`):**
  - `Mac16,6` M4 Pro `affy-microvmm-macos-arm64`: `N=127` EL2 hardware VMs at **`6.02 MiB/VM`** (`765 MiB` total, **`43.2x` smaller** than QEMU `128M` at `260 MiB/VM`), **`1.07 ms`** cold boot, silicon **`CPACR_EL1.FPEN=0` trap (`ec=7, gate=-32745`)**.
  - `Mac16,6` `affy-vcontainerd-macos-arm64`: `N=500` concurrent `vContainers` at **`1.75 MiB/vContainer`** (`875 MiB` total, `31.25x` vCPU oversubscription, `0 B` cloned disk, `100/100` `HTTP 207`, `p50=157 us`, `p99=354 us`).
  - `100,000` concurrent `M8EntityObject` `$S^4$`-private cells: **`4.96M turns/sec`**, **`1,458 B/entity`**, **`p99 = 2.0 us`**.
  - Zero-Dockerfile dual Docker (`manifest.json`) + OCI v1.1 (`index.json`) `FROM scratch` multi-arch tarball (`619,008 B` / `604 KiB`) + live `/v2/` OCI Registry (`docker pull affine.earth/vcontainer:1.0.0`) + OCI v1.3 / Containerd v2 shim / CNI v1.1.0 (`vrfTableId=31944`) / WebDAV HTTP-206 CSI verified live on BOTH Lima Debian 13 and Hetzner Cloud (`gaiaftcl-hcloud-hel1-01`).
- **Hermetic Debian-Free Self-Hosting Forge & Multi-Zone `affy-cloud-node` (`Court #130`, `100.00%` `llvm-cov`):**
  - `affine-forge-toolchain-v1.erofs`: `38,707,200 B` (`4 KiB` DAX blocks, `libm.a == 0`, `dm-verity` root `599d5ee8480b06e45b49868db166316432d0b94484bd3a5d99f32cca6f382be1`).
  - 100% Lima-free 6-target native cross-compilation on `Mac16,6` via `scripts/affy-zerofloat-cc` achieved **`crossZoneBuildXor32 == 0`** (`merkle: 72affbe8952bccb3819f4bf797b329cb240ac72571cede02bae29e60302c969b`).
  - Live `affy-cloud-node` verified on Zone 1 (`us-east-norwich-01`, `64 vVMs x 4,096 vContainers`, `warmPoolInit=20 us`) and Zone 2 (`eu-central-hel-01`, `64 vVMs x 4,096 vContainers`, `warmPoolInit=182 us`).
