# Rootless Containers (`Podman 6.2.1` / `BuildKit`) & Kubernetes `v1.38` GitOps Admission Oracle (`Court #211`)

Affine OS eliminates privileged root `dockerd` daemons (`docker -> podman` alias) and enforces zero-float `:6443` Kubernetes & OCI supply-chain admission via `Sources/CAffineWorkstationOS/affy_swe_k8s_container_oracle.c` (`Gates -33053..-33058`):

- **Daemonless Rootless OCI Pipeline:** `Podman 6.2.1` + `Podman Desktop 1.31.0` (`podman kube play` + `Quadlet`), `Buildah 1.45+`, `Moby BuildKit v0.35.2` (multi-arch `FROM scratch` `604 KiB – 1.75 MiB` `vContainers`), `Skopeo`, `Crane`, `oras`, and `crun`.
- **Kubernetes `v1.38.0` & GitOps:** `kubectl 1.38.0`, `k9s`, `Headlamp`, `Helm`, `Kustomize`, `Argo CD 3.6.7`, `Flux`, `OpenTofu` (MPL-2.0 Terraform replacement previewing plans inside `< 500 µs` CoW Ghost Branches), `NATS CLI`, `Cilium/Hubble`, `Stern`, and `grpcurl`.
- **Slot-7 Supply-Chain Admission Red-Team (`Trivy v0.77.0` + `Syft` + `Cosign`):** Hard-blocks root `dockerd` and `privileged`/`hostPID`/`hostNetwork` pods (`-33053`), mandates `seccompProfile` + `Court #177` `FOT` capability leases (`-33057`), requires CycloneDX SBOM + `Cosign`/`SHA256Exact` signature + `0` critical CVEs (`-33054`), and mirrors base OCI layers air-gapped into `/Volumes/AffineMicroSD`'s opaque `*.m8s` VFS slabs via `Skopeo` (`-33058`).

![Affine OS Rootless Podman 5.4/6.2, Kubernetes v1.38 :6443 & Trivy/Cosign Supply-Chain Console](images/gamp5/06-AffineOS-Podman-K8s-SWE-Workspace.png)
