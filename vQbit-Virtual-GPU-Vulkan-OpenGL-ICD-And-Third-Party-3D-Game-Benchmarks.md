# `vQbit` Virtual-GPU (`libvqbit-glvk.so`) Vulkan/OpenGL ICD & Third-Party 3D Game Benchmarks (`Courts #221–#222`)

Unmodified OpenGL and Vulkan 3D games and commercial benchmarks run through `/usr/share/vulkan/icd.d/affine_vqbit_icd.json` and `libvqbit-glvk.so` with hardware `/dev/dri/renderD*`, CUDA, and floating-point Mesa `llvmpipe` disabled (`Gate -33091`).

- **`1.5 KiB` L1D-Resident `16×16` Tile Rasterizer:** `1,024 B` `BGRA8` color + `512 B` `Z16` depth with exact integer Pineda `Q4` edge functions, 1-cycle Early-Z occlusion rejection, perspective-exact `(U/W)/(1/W)` texturing, and `AMB-64` static tile skip.
- **7 Pre-Loaded FOSS 3D Games (`Court #222`):** `SuperTuxKart`, `0 A.D.`, `Xonotic`, `Luanti 5.18.1`, `Veloren`, `Freedoom`, `OpenTTD` & `The Battle for Wesnoth`.
- **EULA-Clean 1-Click Official Trial/Benchmark Fetcher (`affy game-fetch`):** `UNIGINE Valley`, `UNIGINE Superposition`, `Factorio Demo`, and native Linux F2P hooks (`iso_bundled_proprietary_trial8 == 0`, `Gate -33093`).

![Affine OS vQbit vGPU 3D Game + F11 HUD](images/gamp5/07-AffineOS-vQbit-vGPU-3DGame-HUD.png)
