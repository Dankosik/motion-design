# Editing, Motion, and Typography

## Cut priority and continuity

Unless unbroken spatial or rhythmic continuity is the premise, prioritize cut criteria from the viewer down, sacrificing mechanical smoothness from the bottom up:

1. Emotional and conceptual shift
2. Rhythm
3. **Eye-trace**
4. 2D screen composition
5. 3D spatial continuity

Before choosing a transition, name the last clear outgoing state, the first readable incoming state, and the tracked detail connecting them.

- **Carry the primary subject.** Anchor transitions on what the viewer is watching (dominant object, active surface, or live phrase) rather than a minor accent while the frame snaps. When two frames share spatial registration, test a hard cut (at peak motion or brief occlusion) before building a morph, and verify whether cutting the cleverest effect makes the product clearer.
- **Keep joins airtight.** Carry full-screen transitions (irises, dives, expanding surfaces) past every edge so old chrome never peeks through. Bring containers in populated rather than as blank slabs. Switch ground color or light/dark polarity cleanly at once for a real state shift instead of drifting early or cross-dissolving into mud.
- **Exits launch the cut.** Decelerate arrivals into legibility. Accelerate exits into a carried cut (passing direction and speed to an incoming shot already in motion) or exit via displacement, occlusion, or transformation rather than easing to rest before cutting.
- **Verify halfway frames and coordinate handoffs.** Inspect transforms at peak speed and mid-handoff. Across parent or camera switches, match projected anchors numerically and verify inverse transforms under non-identity rotation and scale. Place screen-space clips and transition masks outside scaled or tilted camera rigs using projected screen coordinates.

## Directional motion blur

- Align blur with velocity direction instead of isotropic blur, and scale shutter sample density to peak pixel displacement on fine strokes.
- Confine shutter subsampling strictly inside its shot so cuts never ghost unrelated frames.
- At continuous cuts, extrapolate incoming motion half a shutter back (or open the shutter at the cut) instead of clamping onto a static pose.
- When a moving edge inverts text contrast, composite each surface with its matching type inside every shutter sample before temporal averaging.

## Timing, aliasing, and determinism

- **Separate clocks and match boundary velocities.** Prepare incoming elements while the eye finishes reading the current one. Start unforced resting moves from zero velocity (immediate ease-out only for incoming-in-motion elements or direct click/beat impulses). Preserve velocity across intermediate waypoints, and keep precision data (numbers, progress bars, charts, pointers) free of spring overshoot unless playfulness is the brief.
- **Prevent spatiotemporal aliasing and uneven pulldown.** Balance high-contrast pans on zero-shutter renders with frame rate, directional shutter integration, or calmer speed. Keep repeating grids, stripes, or ticks below `0.5` spatial cycles per frame (avoiding counterphase strobe at `0.5`, reversal from `0.5` to `1.0`, or freeze at integer cycles). Choose steady step rates and mixed-fps captures that divide output fps evenly so pulldown never stutters (leaving intentional variable holds deliberate).
- **Work in real time, float transforms, and deterministic frames.** Drive continuous motion from real seconds or musical time with floating-point geometric transforms, latching cuts, state flips, and counters to integer frames. Compute every frame and shutter subsample as a pure function of time or frame (seeded RNG, closed-form math, or pre-baked deterministic simulation, never mutable cross-frame worker state) so parallel workers, retries, seeking, and subsampling agree identically.
- **Isolate renders from host wall-clock subsystems.** Avoid CSS transitions/keyframes, `requestAnimationFrame` delta timers, and unsynced media playback in frame-stepped renders. Gate every captured frame on full async readiness (web fonts, images, decoded video, shaders), and pin bundled font binaries and rendering backends so previews and headless workers match identically.

## Kinetic typography

- **Shape full runs first.** Shape complete text runs in final font, weight, tracking, and OpenType features before splitting words or clusters to preserve kerning, ligatures, combining marks, and joining scripts.
- **Scale cleanly and inspect real ink.** Scale from a canonical size instead of animating `font-size` (which triggers per-frame re-hinting wobble), and verify variable axes and tabular digits on rendered pixels.
- **Use grayscale coverage and check polarity weight.** Rasterize text with grayscale coverage instead of LCD RGB subpixel antialiasing (which bakes color fringes into moving, rotated, or `4:2:0` video). Check optical stroke weight after dark/light polarity flips and compensate if optical irradiation or gamma blooms light type or erodes thin stems.
- **Anchor optically and space by visible edges.** Center titles and lockups by visible ink bounds rather than raw em boxes. On value swaps, hold shared baselines and prefixes steady using the horizontal and vertical union of variant outlines. Space heterogeneous moving shapes by projected visible silhouette edges rather than centers.
- **Guard full-path clearance and contrast.** Verify ink clearance against moving elements, masks, cursors, and strokes along the entire trajectory (including between frame centers under motion blur) and verify continuous contrast whenever a moving edge, highlight, or cut crosses behind letters.
