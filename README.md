# PETRA v4 · Real-Time Procedural Rock Fracture Lab

> **Live Demo / 在线试玩：** https://enmani.github.io/petra-rock-fracture/

Zero-dependency **WebGPU + WebGL2** procedural geology and physically-based 6-DOF brittle rock fracture simulator running directly in the browser (desktop Ultra 328k-triangle tier + automatic mobile WebGL2 Lite fallback).

![Directional Strike Aiming HUD](docs/preview-aim.png)

## Highlights / 核心特性

- **100% Procedural Geology (6 Rock Species)** — Fractured Gneiss, Red Sandstone, Columnar Basalt, Volcanic Obsidian, River Cobble, and Karst Limestone with 3D mineral veins, bedding foliation, weathering, wetness, and dynamic PCF shadows + HBAO.
- **WYSIWYG Directional Cleavage & Area HUD** — Left-drag on any rock to preview the 1:1 millimeter-scaled contact footprint (`Area r: 4–65 mm`), cleavage guide plane, and directional strike vector; foliation anisotropy naturally produces cleaner planar splits along strata and rugged stepped breaks across grain.
- **Roark Plate-Bending Radial Shattering** — Wide-area / high-energy impacts (`Smash` or large `Area r`) on thin slabs or rock ridges automatically trigger recursive multi-crack radial + chordal shattering into 6–18+ flying wedges and gram-scale crumbs.
- **Exact Topological Watertight Cutting + Seam-Welded Crumb Extraction** — Directed half-edge loop chaining, hole-bridging Ear-Clipping, interior Delaunay refinement (zero T-junctions / zero broken faces), and 51-bit spatial-key Union-Find connected-component extraction so every disconnected island becomes an independent 6-DOF rigid body (`Δm 0.00 g` mass conservation).
- **Production 120 Hz Rigid-Body Physics** — Exact Blow-Binstock 3×3 polyhedral inertia tensors with Jacobi eigendecomposition, 8-octant Compound Convex Hull GJK+EPA narrowphase, Dirk Gregorius Single-Normal 4-point Clipped Manifolds, and Erin Catto Sequential Impulse (PGS) + Split-Impulse position stabilization (up to 128 simultaneous rigid bodies).
- **Cross-Device Ready** — Automatic WebGPU Ultra (desktop) ↔ WebGL2 Lite (mobile / older browsers) fallback with manual `Ultra / Lite` quality toggle.

| Vertical Directional Split | Wide-Area Multi-Piece Shatter |
| :---: | :---: |
| ![Vertical Split](docs/preview-split.png) | ![Radial Shatter](docs/preview-shatter.png) |

## Controls / 操作说明

| Action | Desktop | Mobile / Touch |
| :--- | :--- | :--- |
| **Aim & Strike / 定向劈裂** | Left-click or Left-drag on rock (`Esc` cancels) | Tap or drag on rock |
| **Rotate Camera / 旋转视角** | Middle-drag anywhere (or Left-drag empty backdrop) | Single-finger drag on empty backdrop |
| **Zoom / 缩放 (up to 8× macro)** | Mouse wheel | Two-finger pinch |
| **Pan / 平移** | Right-drag (or `Shift + drag`) | — |
| **Reset View / 重置视角** | Double-click or press `R` | Double-tap |

## Local Run

Just open `index.html` in any modern browser (Chrome / Edge / Safari / Firefox) — no build tools or external dependencies required.

## License

MIT
