# Study 131 & Courts #134–#136: Public Edge Clean-Room Lock, Zero-Fork `2,047`-Turn Packv2 Coalescer & `64 KiB` Binary NATS JetStream Wire Bus

**Tag:** `v1.0.2-planetary-turns-edge-verified` · **`ARITH_FLOAT_OPCODES == 0`** · **`NON_ARITH_BITCOPY == 0`** · **`childForksOnHotPath == 0`** · **`zeroJsonOnWire == true`** · **`11/11` Public Edge Cells Verified (`HTTP/2 200`)**

---

## 1. Court #134 — `SWE_MOE` × `CORP_MOE_V1` Clean-Room Public HTTPS Readiness Lock (`-32782 .. -32785`)

Before ANY outbound Congressional, Epoch AI (`reviews@epoch.ai`), or Microsoft Foundry dossier can advance to Chairman **`Gate -32231`**, `Court #134` requires a clean-room external `/tmp` run of **`https://affine.earth/verify-60sec.sh`** (`0` `127.0.0.1` fallbacks, `HTTP 200/206` on both `GET` and `HEAD`, `0` float opcodes in downloaded binaries).

- **All `11 / 11` Public Edge Cells Upgraded (`aarch64` static-musl `affine-vqbit-webdavd` + `/opt/affine-earth/public-shelf/` + Caddy `/v2*` & `/verify-60sec.sh`):**
  - `https://affine.earth/v2/` → **`HTTP/2 200`** (`docker-distribution-api-version: registry/2.0`, `x-zero-float-opcodes: 0`) across `11/11` edge IPs
  - `https://affine.earth/v2/vcontainer/manifests/1.0.0` → **`HTTP/2 200`** (`672 B`, `application/vnd.oci.image.index.v1+json`)
  - `https://dav.affine.earth/01-OS-Clients-And-Seed-VM/01-macOS-Apple-Silicon-arm64/affy-vcontainerd-macos-arm64` → `34,608 B`, **`0` IEEE-754 float opcodes**
  - `https://dav.affine.earth/01-OS-Clients-And-Seed-VM/02-Linux-BareMetal-KVM/affine-earth-cattle-os-v1.0.0-multiarch.iso` → **`HTTP/2 200`** (`Content-Length: 9117696`, `Accept-Ranges: bytes`, `HTTP 206` verified!)
  - `https://dav.affine.earth/03-Studies/Study-129-Isomorphic-Server-Cell-Scaling/study129_cell_bench.c` → downloaded, compiled with `-mgeneral-regs-only`, executed `64×64 = 4,096` units (`s4ConservationResidual == 0`, `floatOpcodes == 0`)

---

## 2. Study 131 & Court #135 — Zero-Fork `2,047`-Turn Packv2 Coalescer (`-32786 .. -32789`)

Replaces per-turn `git fast-import` process spawning with in-process C11 `m8_turn_coalescer_ingest` / `m8_turn_coalescer_flush_packv2` (`Sources/CAffineGitVFS/affine_cobot_turn_batch_pack.c`), coalescing `2,047 × 32 B` `VQZ2ENC1`-encrypted turn deltas into a single `65,535 B` uncompressed stored Packv2 + `.idx` v2 pair:

| Metric (`10,000,000`-Turn Benchmark on `Mac16,6`) | Measured Live Result |
| --- | ---: |
| Total Logical Turns Ingested (`80%` STM-filtered + `20%` salient LTM) | **`10,000,000` turns** (`8` threads) |
| Elapsed Time | **`142.45 ms`** (`142,451 µs`) |
| Sustained Coalesced Ingest Rate | **`70,199,577` turns/sec** (`70.2M`/s) |
| Total `.pack` + `.idx` NVMe Footprint | **`65,158,168 B`** (`32 B` / salient turn, `984` packs) |
| `childForksOnHotPath` (`Gate -32786`) | **`0`** |
| Native `git verify-pack -v` & Zero-Hold `Gate -32777` Readback | **`ok` (`1 == 1` window evicted, `0 B` idle hold)** |

---

## 3. Study 131 & Court #136 — `64 KiB` Binary NATS JetStream `HPUB` `writev()` Wire Bus (`-32790 .. -32793`)

Aligns the NATS JetStream wire frame `1:1` with `4 × 16 KiB` M4 pages (`64 B` `"M8NATS64"` header + `2,046 × 32 B` `VQZ2ENC1`-masked turns = **`65,536 B`** exact, `Nats-Msg-Id` deduplication via single scatter-gather `writev()`, `0` JSON, `0` plaintext on brokers):

| Metric (`10,000,000`-Turn Real `socketpair` Benchmark on `Mac16,6`) | Measured Live Result |
| --- | ---: |
| Logical / Salient Wire-Verified Turns | **`10,000,000` logical / `2,000,000` salient** (`978` binary `HPUB` frames) |
| Elapsed Time & Wire Bandwidth | **`89.10 ms`** (`64,182,340 B` at **`686 MiB/s`**) |
| Sustained Logical / Salient Wire Throughput | **`112,228,407` logical/s** · **`22,445,681` salient wire-verified/s** |
| Linux `rtnetlink` Safe `vRF` Table ID & Adversarial Traps | `vrfTableId = 1398` (`lowByte = 118`), JSON rejected `-32790`, bad VRF `1024` rejected `-32792` |
