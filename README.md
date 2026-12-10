# Pointillism Lily

A generative pointillist flower animation in Python (`NumPy` + `Pygame`) that grows a swaying stem and four leaves, opens six curved lily petals with stamens and anthers, layers soil mound, drifting dust, and glowing orbital rings, drops falling particles, renders depth-sorted multi-pixel dots (`3`-pixel clusters) with additive bloom, and supports single-frame offline rendering via `--frame`.

## How It Works

### 1. Procedural Point Clouds & Midrib Geometry (`midrib`, `petals`, `leaves`, `stam`)
- Computes curved 2D profiles (`midrib`) using cumulative angle and curvature (`a0`, `curl`) to shape leaf blades, lily petals, and stamens.
- Generates six alternating petals (`NP = 2,300` points each) with pink-to-pale gradients, yellow-cream midribs, dark spots, edge highlights, and bud-like green tinting early in bloom (`e < 1`).
- Builds a swaying stem (`stem_x`, `stem_y`), four alternating leaves, a soil mound (`so_dx`, `so_y`), ambient drifting dust, orbital ring/cluster points (`ang_ring`, `ang_c`), six stamens with orange anthers, and falling golden/pink particles (`f_off`).

### 2. Timeline, Depth Sorting & Glow (`render`, `glow`, `main`)
- Animates stem growth (`T_STEM = 4.0s`), petal reveal (`rev`), flower blooming (`T_B0 = 5.0s` to `T_B1 = 15.0s`), orbital rings, stamens, and falling particles over time `t` at `60 FPS` (`720x1280` canvas).
- Sorts all points by depth `z` (`np.argsort(z, kind='stable')`), clips to the frame buffer, stamps each point onto a `3`-pixel L-cluster (`(x, y)`, `(x + 1, y)`, `(x, y + 1)`), and applies a downscaled/upscaled additive bloom pass (`glow`).
- Supports `--frame <time> <output_path>` in headless/dummy mode to export a single frame directly to disk.

## Controls

- **`Space`**: Pause / resume animation
- **`R`**: Reset elapsed time `t` to `0.0`
- **`Esc`** or **Close window**: Exit cleanly

## Requirements

- Python 3.x
- `numpy`
- `pygame`

pip install numpy pygame

## Usage

python3 Lily.py

# Render a single frame to an image file:
python3 Lily.py --frame 12.0 frame_12s.png

## Aperçu

![Aperçu](Imgs/preview.png)

## Installation

```bash
pip install pygame
python3 Lily.py
```
