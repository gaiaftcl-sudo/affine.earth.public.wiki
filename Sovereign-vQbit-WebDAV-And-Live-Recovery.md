# Pillar 4 — Sovereign Storage (`vQbit` WebDAV Live Drive & `VQZ2` Bare-Metal Recovery)

- **3-Root Sovereign WebDAV Topology:** Exposes `/dav/live` (active workspace), `/dav/snapshots` (immutable `AMB-128` sealed checkpoints), and `/dav/fleet/cell-01..11` (live 11-cell bare-metal AArch64 fleet mounts) natively to macOS Finder, Linux `davfs2`, and iPhone `Files.app` FileProvider.
- **Origin-Signer-Controlled `VQZ2` Envelopes (`M8VQbitLiveSealedSharingQueueCourt`):** Files carry zero embedded plaintext unlock secret; recipient hydration checks the live NATS JetStream signer queue (`-32631` pending, `--once` capsule replay guard `-32634`, instant global kill-switch `-32632`).
- **Two-Phase Bare-Metal Live System Backup & Disaster Recovery (`M8GitVQZipLiveSystemRecoveryCourt`):** Separates lightweight Git POSIX/xattr/uchg manifests (`git-affine` long-running pkt-line v2 clean/smudge filters, `0` plaintext in `.git`) from `4 MiB` content-addressed `VQZ2` CAS chunks on local NVMe / Hetzner S3 (`affine-earth-blob-transit`), verified bit-exact at Lima `[17/17]`.

See also: [Cobot 4-Locus Autopoiesis, RISC and Minis](Cobot-4Locus-Autopoiesis-RISC-And-Minis) · [Fault Gate Troubleshooting](Fault-Gate-Troubleshooting)
