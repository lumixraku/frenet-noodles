# three-noodles

A WebGL noodle-flow splash effect — **80 bioluminescent strands** sliding
along parametric closed curves, repelled by the cursor, switchable between
five path shapes, and reactive to your microphone (flow speed scales with
audio level).

Inspired by [this Omma preview](https://omma.build/8v3u6ygbu3s) — a
Three.js WebGPU + TSL (GPU compute shaders) demo on
[omma.build](https://omma.build/). This version ports the same algorithm
to plain WebGL so it runs in every modern browser, no WebGPU required.

![Hero](screenshots/hero.png)

Move the cursor over the centre crossing and the strands part around it:

![Interaction](screenshots/interaction.png)

## Shapes

Click any entry in the right-side **Shape** panel — strands smoothly morph
into the new path over ~0.7 s (each frame lerps between the old and new
sample buffers with a smoothstep blend).

| | | |
|---|---|---|
| **Infinity** (Gerono lemniscate) | **Ellipses** (random orbits) | **Torus knot** (random p,q) |
| ![Infinity](screenshots/shape-infinity.png) | ![Ellipses](screenshots/shape-ellipses.png) | ![Torus knot](screenshots/shape-torus.png) |
| **Lissajous** (integer ratios) | **Rose** (k=3 or 5) | |
| ![Lissajous](screenshots/shape-lissajous.png) | ![Rose](screenshots/shape-rose.png) | |

## Microphone reaction

On load the page requests microphone access via `getUserMedia`. If you
grant it, an `AnalyserNode` samples the FFT every frame and feeds a
warped clock that speeds up the flow when sound is loud:

```js
audioTime += dt * (1 + audioOverall * AUDIO_SPEED_GAIN)  // gain = 10
tStart    = fract(audioTime * speed + phase)             // per-strand phase
```

- Silent → `1×` (identical to no-mic)
- Normal speech (`overall ≈ 0.2`) → ~`3×` speedup
- Yelling (`overall ≈ 0.5`) → ~`6×`

Path geometry is untouched — only the **velocity** at which each strand's
visible window slides along its loop reacts. Deny permission, or open in a
browser without mic, and everything else still works.

For live inspection, open DevTools and read `window.__audio`:

```js
__audio.state        // 'running' | 'suspended' | 'closed' | 'no-ctx'
__audio.overall      // 0..1 mean level right now
__audio.multiplier   // current flow-speed multiplier (1 + overall*GAIN)
__audio.bars         // 32-element Float32Array of per-bin levels
```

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

## Key techniques

A few ideas do the heavy lifting:

**Spine + radial sweep — that's a tube.**
Each strand is a *spine* (centerline) of 41 sampled 3D points. At each
spine point we lay 9 radial vertices in a ring, then stitch consecutive
rings into a tube. Every physics force acts on the spine; the surface
mesh follows for free.

**Parallel-transport frames, not textbook Frenet.**
To place those radial rings perpendicular to the spine you need a local
2D basis `(N, B)` at every point. Classical Frenet defines them from
curvature, which explodes on straight sections and flips 180° when the
curve switches its sense of bending — visible as a hard twist in the
tube. The pipeline uses parallel transport instead: seed `(N, B)` at the
head with Frisvad's branchless orthonormal-basis formula, then for every
next point project the previous `N` onto the new tangent plane. No
flips, no singularities, smooth tubes always.

**Closed `CatmullRomCurve3` as the path source.**
Each shape generator drops a handful of control points (24 for ∞, 64
for a torus knot, etc.) into a closed Catmull–Rom curve. We sample 320
points per curve once at startup and store them as `Float32Array`s.
Per-frame work along a path is a single linear interpolation between
two stored samples — cheap. Swapping shapes = swapping arrays.

**Force pipeline borrowed from soft-body physics.**
The cursor interactivity is a tiny spring-mass system per strand:
mouse repulsion + neighbour separation + spring-back-to-zero + velocity
damping, integrated forward each frame. The mouse push has two tiers —
a strong force on the strand's centroid (whole noodle drifts) and a
weaker, decaying force on each individual spine point (the local dent
you see right under the cursor).

**FFT envelope follower for audio.**
Mic stream → `AnalyserNode` → 32 smoothed frequency bins → mean level.
That noisy mean is fed into a warped clock used for path traversal so
flow speed scales with audio level (1× when silent, ~3× at normal
speech, ~6× yelling). Path geometry never changes — only velocity along
the path reacts.

## What it does

Each frame, per noodle:

1. **Sample** the noodle's pre-computed `CatmullRomCurve3` closed loop. Path
   shape is interchangeable — `SHAPES.infinity()`, `SHAPES.torus()` etc. each
   build the control points for a closed curve with per-strand scale / centre
   variation. The runtime keeps two sample buffers (old + new) during a shape
   change and lerps between them with smoothstep over 0.7 s. Only a ~9 % slice
   of each loop is visible at any moment and that slice slides along the loop.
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
| `noodleCount` | 80 | Number of strands |
| `tubeSegments` | 40 | Spine resolution per strand |
| `radialSegments` | 8 | Sides around the tube |
| `pathFraction` | 0.09 | Visible fraction of each closed loop |
| `tubeRadius` | 0.45 | Tube thickness |
| `cameraDistance` | 54 | Pulled back so both ∞ lobes are framed |
| `mouseRadius` | 20 | Repulsion sphere radius around the cursor |
| `mouseForce` | 140 | Centroid push strength |
| `mouseBodyForce` | 5 | Per-spine-point push strength |
| `separationRadius` | 4.5 | Neighbour-avoidance distance |
| `returnSpring` / `damping` | 5 / 2.5 | Restoring force + decay |
| `parallaxAmountX` / `Y` | 4 / 2.8 | Camera follow strength |
| `AUDIO_SPEED_GAIN` | 10 | How aggressively mic level boosts flow speed |
| `AUDIO_NOISE_FLOOR` | 0.04 | Per-bin subtraction to kill mic hiss |
| `SHAPE_BLEND_DURATION` | 0.7 s | Smoothstep duration when switching shapes |

## Differences from the original

- **Compute**: original runs 5 TSL compute passes on the GPU, this version
  runs the same algorithm on the CPU and uploads positions / normals each
  frame.
- **Material**: `MeshPhysicalMaterial` (WebGL) instead of
  `MeshPhysicalNodeMaterial` (WebGPU TSL). Identical clearcoat behaviour.
- **Title**: original had a 3D extruded `FLUX` title via `TextGeometry`. This
  version leaves only a small divider + tagline so the ∞ silhouette reads
  cleanly.
- **Paths**: original randomised an elliptical loop per noodle. This version
  defaults to a Gerono lemniscate (recognisable ∞) and adds a right-side
  picker for four alternatives.
- **Audio**: original had no microphone reaction. This version requests
  mic on load and uses the level to scale flow speed.
- **No GUI**: no lil-gui panel; tweak params inline.

CPU cost at the default 80 × 40 × 8 settings is roughly 37 K vertex updates
per frame — comfortable 60 fps on a 2020-era laptop.
