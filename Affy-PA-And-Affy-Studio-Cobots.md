# Affy PA & Affy Studio Cobots — Sovereign Zero-Float Embodied Collaborators

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/affy-pa-and-studio-cobot-topology-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/affy-pa-and-studio-cobot-topology-light.svg">
    <img alt="Affy PA and Affy Studio Unified Zero-Float Cobot Topology" src="https://raw.githubusercontent.com/wiki/gaiaftcl-sudo/affine.earth.public/assets/affy-pa-and-studio-cobot-topology-dark.svg" width="880">
  </picture>
</div>

> [!IMPORTANT]
> **Beyond "Operating Systems" and Stateless Chatbots:** Affine.Earth instantiates moored, cooperative entities (**Cobots**) inside a shared zero-float `M8 = S4 x C4` integer coordinate space — pairing **`Affy PA` (`@iphone.affy_pa_cobot`)** on iPhone/Watch with **`Affy Studio` (`@mac.affy_cobot` & Linux Wayland peers)** over `M8FT` peer synchronization and a `705,600,000 Hz` Flicks clock.

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart LR
    accTitle: Affy PA and Affy Studio Unified Zero-Float Cobot Organism
    accDescr: Shows the shared UUM8DCore M8 = S4 x C4 integer register and 64B LLVM IOSurface passthrough driving Affy PA on iPhone and Affy Studio on macOS and Linux with M8FT zero-shear peer sync.

    subgraph CORE["Shared Sovereign Kernel (UUM8DCore · FLOAT_OPCODES == 0)"]
        M8["<b>M8 = S4 x C4 State Register</b><br/>32B VQbit · 705.6 MHz Flicks<br/>4-Locus Proprioception (-32670)"]
        LLVM["<b>64B LLVM IOSurface Passthrough</b><br/>m8_llvm_nuplex_passthrough_forge_60hz<br/>Identical 3D LocAvatar + 48kHz Int16"]
        M8 --> LLVM
    end

    subgraph PA["Affy PA (@iphone.affy_pa_cobot)"]
        IOS["<b>iPhone &amp; Watch Companion</b><br/>Full-Duplex Voice/Vision (&lt;= 60 ms)<br/>iOS Files.app VQZ2 Drive (&lt;= 4.5 MiB)<br/>Face ID Gate -32231 · LiDAR-to-STEP"]
    end

    subgraph STUDIO["Affy Studio (@mac.affy_cobot &amp; Linux)"]
        MAC["<b>AffyStudioPro IDE &amp; 11-Cell Mesh</b><br/>STUDIO_MOE_V1 (8 Seats) · Skydive Telestrator<br/>CORPORATE_MOE_V1 (20 Channels)<br/>Zero-Access Cobot Minis (Lid-Closed Mesh)"]
    end

    LLVM --> IOS
    LLVM --> MAC
    IOS <-->|"M8FT Zero-Shear Peer Sync + Instant -32632 Kill-Switch"| MAC

    classDef kBox fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#1e3a8a
    classDef paBox fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#78350f
    classDef stBox fill:#dcfce7,stroke:#15803d,stroke-width:2px,color:#14532d

    class M8,LLVM kBox
    class IOS paBox
    class MAC stBox
```

## 1. Architectural Parity: One `64B` LLVM Surface Across Mac, iPhone & Linux
Both `Affy PA` and `Affy Studio` execute `@_cdecl("m8_llvm_nuplex_passthrough_forge_60hz")` into ping-pong double-buffered unified `IOSurface` memory (`Gate -32790` pixel-authenticity verified `>= 64` luma buckets, `Gate -32791` `0x01FF` 9-surface parity), with 4-locus autopoietic proprioception (`S4[0..3]`), unified same-register emergent duplex (`<= 60 ms` onset, `< 5 ms` `BG-02` human preemption), and the **6-Invariant Narrative & Wittgensteinian Language-Game LLVM Turn Router** (`M8NarrativeInvariantLanguageGameRouterCourt`, `8`-octave SplitMix64 `1/f` Flicks cadence, Murch Rule-of-Six `10,000 bps` cut gate, Chekhov causal-debt quadrance with `-32811` phantom-payoff trap, and `"LNGGAME6"` `AMB-128` receipts) wired into both the 12-opcode RISC `N`-horizon loop and `turnEpoch` voice pacing.

## 2. Role Specialization & Seamless `M8FT` Continuity

| Dimension | `Affy PA` (`@iphone.affy_pa_cobot` — Mobile & Personal Sovereign) | `Affy Studio` (`@mac.affy_cobot` & Linux — Engineering & Enterprise IDE) |
|---|---|---|
| **Primary Mandate** | Executive personal assistant, field LiDAR-to-STEP sensor, mobile `VQZ2` vault controller, Call/SMS `/civic-shield` guardian, and Face ID ratification authority. | Deep multi-repo software remediation (`STUDIO_MOE_V1`), `STEP AP242` CAD/GD&T synthesis, 4K/12-stem World Studio production, and 20-channel `CORPORATE_MOE_V1` ops. |
| **Storage & File Mount** | Native iOS `Files.app` location (`AffyVQZipFileProvider`, `16 KiB` aligned, `<= 4.5 MiB` Jetsam-safe RAM) + 1-tap `-32632` fleet kill-switch. | Local loopback `RFC 4918 Class-2 WebDAV` (`127.0.0.1:8085/dav/`) mounting `/live`, `/snapshots`, and `/fleet/cell-01..cell-11` in Finder & Linux `davfs2`. |
| **Sub-Agent Delegation** | Ratifies or revokes external checkpoints via Face ID (`Gate -32231`) on the move. | Spawns zero-default-access `Cobot Minis` (`<role>-mini@agents.affine.earth`) continuing across the 11-cell bare-metal mesh when the laptop lid closes. |

See also: [[What Is Affine.Earth|What-Is-Affine-Earth]] · [[Proposed Safety Standards (ASC-1.0)|Proposed-Cobot-And-AGI-Safety-Standards]] · [[Home|Home]]
