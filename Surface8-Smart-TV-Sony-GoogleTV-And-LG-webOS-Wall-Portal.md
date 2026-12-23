# Surface 8: Living-Room & Command-Wall Smart-TV Thin-Client Projection (`Courts #193–#194`)

> **Release:** `v1.2.2-complete-204courts-contiguous-with-surface8-smart-tv-portal` (**All `204/204` Statutory Courts Contiguous `#1..#204`, Zero Gaps**)  
> **Hardware Register Law:** `ARITH_FLOAT_OPCODES == 0` · `NON_ARITH_BITCOPY == 0` across `arm64`, `x86_64`, and `wasm32`  
> **Deconflicted Statutory Traps:** `-33031 .. -33034`

---

## 1. Sony Google TV & LG webOS Rollout Architecture

| Target | Packaging / Delivery | Key Hardware & Security Guarantees |
| --- | --- | --- |
| **Day-One Zero-Install Browser** | `https://affine.earth/portal/` (`PublicStatic/portal/index.html`) | `https://` + `wss://` mandatory (`-33032`), `3840×2160` Just-Scan safe title (`-33034`), `2.4 GHz` USB mouse/keyboard + Game/PC Picture Mode. |
| **Sony Google TV / Bravia Pro** | `affy tv-pack sony-apk` (FAT32 USB Leanback `.apk`: `ANativeWindow` + `AAudio S16`) or `/sony/` Bravia Pro USB | Normalizes `AKEYCODE_DPAD_*` (`19..23`) & `AKEYCODE_BACK` (`4`) without dropping VM session. |
| **LG webOS (`3840×2160`)** | `affy tv-pack lg-ipk` (`ares-install` port `9922` + `PublicStatic/portal/webos-appinfo.json`) | Declares `"resolution": "3840x2160"`, traps `keyCode 461` (`Back`, `-33033`), maps Color Pills (`403..406`) to 1-frame `mac | win11 | cobot` skin toggle. |
| **Shared Living-Room / Tumor Board Security** | Ephemeral iPhone/Workstation QR Pair Lease (`Gate -32231`, `affy tv revoke-all`) | **Zero Persisted TV Vault Secrets (`-33031`):** `0` `VQZ2ENC1` keys stored on TV flash/cookies/localStorage; RAM-only lease evaporates on close. |

Verify standalone locally via Starter `#15`: [`examples/15-smart-tv-sony-lg-wall-portal`](https://github.com/gaiaftcl-sudo/affine.earth.public/tree/main/examples/15-smart-tv-sony-lg-wall-portal) · CLI: `affy tv-pack sony-apk`, `affy tv-pack lg-ipk`, `affy tv revoke-all`.
