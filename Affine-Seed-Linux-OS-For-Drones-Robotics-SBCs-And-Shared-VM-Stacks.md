# Affine.Earth Seed Linux OS (`AffineSeed-UKI`) — Drones, SBCs, Robotics & Shared-VM Stacks (`Court #100`)

> **Core Invariant:** **`100/100` Core Courts at `100.00%` `llvm-cov`** · **`ARITH_FLOAT_OPCODES == 0`** · **`NON_ARITH_BITCOPY == 0`** · **Core SDK `.m8wasm` Bit-Frozen at `168,987 B` (`ca810c32...`)** · **`<= 96 MiB` Immutable `EROFS` + `dm-verity` Seed Root**

**Affine.Earth Seed Linux OS (`M8SeedLinuxOSRoboticsAndVMStackCourt`, Court #100)** packages `/sbin/affine-init` (binding PID 1 directly to the `25,912 B` L1D-resident `M8KernelOSCourt`), `/usr/bin/affy`, `affine-vqbit-webdavd`, and the verified `.m8wasm` cartridges into a single immutable **`<= 96 MiB` `EROFS` + `dm-verity` Unified Kernel Image (`BOOTAA64.EFI` / `BOOTX64.EFI`)** that boots identically on physical ARM64/x86_64/RISC-V hardware *and* across shared-storage VM hypervisor fleets (`Lima/VZ`, `QEMU/KVM`, `Firecracker`, `Hyper-V`).

---

## 1. Three-Partition Immutable Seed + Shared Compressed `VQZ2` Layout

1. **Partition 1 (`ESP`, `FAT32`, Read-Only):** Signed UEFI UKI (`BOOTAA64.EFI` / `BOOTX64.EFI`) + Atomic A/B rollback slot (`seed-slot-B.efi`) on mainline Linux `6.12 LTS` / `6.18+` with `CONFIG_PREEMPT_RT=y`.
2. **Partition 2 (`ROOT-A`, `<= 96 MiB`, `EROFS` + `dm-verity`, Strictly Read-Only):** `/sbin/affine-init` -> `25,912 B` `M8KernelOSCourt`, `/usr/bin/affy`, `.m8wasm` cartridges, and `/etc/modprobe.d/affine-hardening.conf` blacklisting unused attack surface (`dm_integrity`, `mptcp`, `usb_f_hid`).
3. **Partition 3 (`SHARED-VQZ2-WORLDLINE`, `virtiofs` / `EROFS` / `.accv1`):** One deduplicated read-only compressed `VQZ2` commons mounted across all VMs/Cobots (`0` duplicate disk bloat) paired with a strictly isolated per-Cobot writable `/99-Sovereign-Vault/<S4>/` overlay (`Gate -32635`).

---

## 2. Court #100 Hard Enforcement Gates (`-32633 .. -32635`)

| Gate | Invariant Enforced |
|---|---|
| **`-32633`** | Signed UEFI UKI + read-only `<= 96 MiB` (`100,663,296 B`) `EROFS` + `dm-verity` SHA-256 Merkle root hash, A/B rollback watchdog armed, `dm_integrity`/`mptcp`/`usb_f_hid` disabled, and PID 1 bound to `25,912 B` `M8KernelOSCourt`. |
| **`-32634`** | `CONFIG_PREEMPT_RT` active on physical drone/SBC/robot substrates, ARM64 `SMC` blocking RTC writes unbound, `cyclictest` wakeup jitter `<= 352,800` Flicks (`500 us`), and `< 5.0 ms` (`3,528,000` Flicks) hardware `BG-02` RC/E-Stop override heartbeat. |
| **`-32635`** | Shared read-only compressed `VQZ2` commons (`ro,noexec,nosuid,nodev`) across N Cobot VMs with strictly isolated per-Cobot `/99-Sovereign-Vault/<S4>/` writable overlays (`0` cross-Cobot write collisions). |

---

## 3. Native Fixed-Disk Drivers & Somatic Profiles (`/00-Apps-And-Clients/`)
- **Windows 11 (`03-windows-winfsp-fixed-drive/`):** `WinFsp >= 2.2.26323` (`CVE-2026-7162` floor) Session-0 `DRIVE_FIXED` (`"NTFS"`, `4096 B` sectors) WiX v5 `.msi` + chained bootstrapper `AffineEarthDriveSetup.exe` (`Gate -32629`).
- **macOS (`01-macos-fskit-and-fileprovider/`):** Zero-kext `FSKit` (`com.apple.fskit.fsmodule`) unary volume extension mounted via `/sbin/mount -F -t affinefs`.
- **Linux & USB-C Hardware Appliance (`02-linux-fuse3-and-uki-boot/` & `10-usb-hardware-gadget-appliance/`):** Event-driven `FUSE3` mount unit + `configfs` `ro=1` LUN 0 + `ncm.usb0` bridge with hard abort if any `hid.*` descriptor exists (`Gate -32631`).
- **Somatic Profiles (`11-affine-seed-linux-os-robotics-and-vm/somatic-profiles/`):** `drone-mavlink2-canfd.json`, `sbc-cm5-rk3588-orin.json`, and `humanoid-ethercat-bg02.json`.
- **CLI Control Surface (`Gate -32906`):** `affy seed-os <build | verify-verity | stage-shared-vms | audit-rt>`.

---

## Navigation
- [[What Is Affine.Earth OS|What-Is-Affine-Earth-OS]] · [[Home]] · [[WebDAV Visual Guide Overview|WebDAV-Visual-Guide-Overview]]
- [[Study 135: OpenAI ATG vs Affine UUM-8D|Study-135-OpenAI-ATG-vs-Affine-UUM8D]] · [[Proposed Safety Standards (ASC-1.0)|Proposed-Cobot-And-AGI-Safety-Standards]]
