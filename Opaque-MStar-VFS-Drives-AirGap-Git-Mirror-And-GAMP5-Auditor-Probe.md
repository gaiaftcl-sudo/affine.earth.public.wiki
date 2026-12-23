# Opaque Compressed `M*` (`*.m8s`) Hardware VFS Storage

> **Verification Status:** **Bucket-A Hardware Verified** on physical removable media (`/Volumes/AffineMicroSD`).

## 1. Physical On-Disk Layout (Zero Plaintext Host Metadata)
When inspected from macOS Finder, Linux `ls`, or Windows Explorer, the physical volume exposes **zero** plaintext repository names, `.git` directories, `.bundle` archives, or `.erofs` filenames:

- `M8_SUPER.A` (`89 B`) & `M8_SUPER.B` (`89 B`): Dual redundant encrypted superblocks.
- `m8/<2-hex>/<8-hex>.m8s`: Uniform `64 MiB` (`67,108,864 B`) content-addressed encrypted slab files (`5 × 64 MiB = 320 MiB` verified on `/Volumes/AffineMicroSD`).

## 2. Standalone Zero-Float C11 Verifier
Run [`examples/16-opaque-mstar-vfs-airgap-auditor-probe`](https://github.com/gaiaftcl-sudo/affine.earth.public/tree/main/examples/16-opaque-mstar-vfs-airgap-auditor-probe) to verify opaque `<8-hex>.m8s` naming and AppleDouble `._*` leak rejection with `-mgeneral-regs-only` (`ARITH_FLOAT_OPCODES == 0`).
