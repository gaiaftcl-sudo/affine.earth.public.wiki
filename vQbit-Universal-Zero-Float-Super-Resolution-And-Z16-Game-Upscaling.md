# `vQbit` Universal Zero-Float L1-Tile Super-Resolution & `Z16` Game Upscaling (`Court #223`)

Unlike per-game neural GPU upscalers (`DLSS 4`, `FSR 4`, `XeSS 2.1`) that require game-specific SDK hooks, vendor tensor cores, and float motion vectors, **`affy_vqbit_upscale_tile_8x8_to_16x16_l1`** (`Sources/CAffineWorkstationOS/affy_vqbit_universal_upscaler.c`) runs universally inside CPU L1 Data Cache across **every** 3D game (`libvqbit-glvk.so`), Wayland surface, X11 (`Xwayland`) window, `.exe`, and `.dmg` app with **`ARITH_FLOAT_OPCODES == 0`**:

- **`Z16` Depth-Bilateral Silhouette Guard (`Gate -33099`):** Snaps 3D foreground/background edges cleanly across `|dz| > 512` depth cliffs with zero halo bleed.
- **4-Axis Integer Gradient Contour Interpolation + Clamped `vqCAS` (`Gate -33097`):** Hard-clamped strictly inside `[lo, hi]` of the local `2×2` source quad — mathematically incapable of hallucinating pixels or temporal ghost trails.
- **`AMB-64` Static Tile Upscale Skip (`Gate -33100`):** Unchanged `8×8` source tiles cost `0` upscale cycles and `0` 4K/5K DRAM writes.

## Live `F10` 50/50 Split-Lens Comparison (`540p Raw Nearest` vs `vQbit Z16 + Contour 2x Super-Res`)
![Affine OS vQbit Universal 4K Upscaler F10 Split Comparison](images/gamp5/08-AffineOS-vQbit-Universal-4K-Upscaler-SplitComparison.png)
