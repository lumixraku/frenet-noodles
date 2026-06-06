# three-noodles

A WebGL reimplementation of the **FLUX / Aurora** noodle-flow splash effect —
70 bioluminescent strands swirling around a parallax camera, repelled by the cursor.

Inspired by an [Omma](https://omma.build/) preview that used Three.js WebGPU +
TSL (GPU compute shaders). This version ports the same algorithm to plain
WebGL so it runs in every modern browser, no WebGPU required.

![Hero](screenshots/hero.png)

Move the mouse near the title and the strands part to make room for it:

![Interaction](screenshots/interaction.png)

## Running

It's a single self-contained HTML file. Any static server works:

```bash
python3 -m http.server 8765
# open http://127.0.0.1:8765/
```

Or just open `index.html` directly in a Chromium-based browser (Safari/Firefox
also work — the ES module import map and `MeshPhysicalMaterial` are widely
supported).

No build step. Three.js is loaded from a CDN via an import map.

## What it does

Each frame, per noodle:

1. **Sample** the noodle's pre-computed `CatmullRomCurve3` closed loop — only a
   ~9 % slice is visible at any moment, and that slice slides along the loop.
2. **Compute centroid** = mean spine position + accumulated body offset.
3. **Apply forces** to the centroid:
   - mouse repulsion (smoothstep falloff within `mouseRadius`)
   - neighbour separation against every other noodle's centroid
   - spring back toward the resting offset, plus velocity damping
4. **Push individual spine points** away from the cursor (decaying with
   `mouseBodyForce` / `mouseBodyDecay`) — gives the strands a per-segment dent
   on top of the bulk centroid push.
5. **Build a parallel-transport frame** along the spine (Frisvad-style branchless
   basis at the head, then project the previous normal onto each successive
   tangent plane). Avoids the curvature-singularity flip you get from naive
   Frenet frames.
6. **Emit ring vertices** around each spine point, write into a single shared
   `BufferGeometry`. Tube material is `MeshPhysicalMaterial` with
   `clearcoat: 0.8` for the glassy look.
7. **Caps**: instanced `OctahedronGeometry` at the head and tail.

The camera does a smoothed parallax follow of the mouse, and ACES tone mapping
keeps the highlights from clipping.

## Layout

```
.
├── index.html          # everything — markup, CSS, the Three.js scene
├── screenshots/        # README assets
└── README.md
```

## Tunable params (top of the `<script type="module">` block)

| Param | Default | What it does |
|---|---|---|
| `noodleCount` | 70 | Number of strands |
| `tubeSegments` | 40 | Spine resolution per strand |
| `radialSegments` | 8 | Sides around the tube |
| `pathFraction` | 0.09 | Visible fraction of each closed loop |
| `tubeRadius` | 0.45 | Tube thickness |
| `mouseRadius` | 14 | Repulsion sphere radius around the cursor |
| `mouseForce` | 75 | Centroid push strength |
| `mouseBodyForce` | 3.5 | Per-spine-point push strength |
| `separationRadius` | 5 | Neighbour-avoidance distance |
| `returnSpring` / `damping` | 5 / 2.5 | Restoring force + decay |
| `parallaxAmountX` / `Y` | 2.5 / 1.8 | Camera follow strength |

## Differences from the original

- **Compute**: original runs 5 TSL compute passes on the GPU, this version
  runs the same algorithm on the CPU and uploads positions / normals each
  frame.
- **Material**: `MeshPhysicalMaterial` (WebGL) instead of
  `MeshPhysicalNodeMaterial` (WebGPU TSL). Identical clearcoat behaviour.
- **Title**: a plain HTML `<h1>` instead of an extruded `TextGeometry` —
  cheaper and pixel-sharp.
- **No GUI**: no lil-gui panel; tweak params inline.

CPU cost at the default 70 × 40 × 8 settings is roughly 32 K vertex updates
per frame — comfortable 60 fps on a 2020-era laptop.
