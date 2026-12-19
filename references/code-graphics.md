# Code Graphics, Math, and Compositing

## Procedural motion math

- **Integrate varying rates into cumulative phase.** For speed ramps, scrolling tickers, audio-driven phase, or shader waves, integrate instantaneous rate into cumulative phase (analytical antiderivative or deterministic pre-integrated lookup table) instead of `t * rate(t)`, which reverses motion and jumps phase on deceleration.
- **Evaluate damping analytically or on a fixed sub-step.** Compute stateless exponential damping analytically (`1 - exp(-λ·Δt)`). Step stateful followers and physics at a fixed fine internal timestep (symplectic Euler, velocity Verlet, or RK4) and interpolate to output and subframe timestamps so motion matches across preview fps, master fps, and subsamples. Retire asymptotic tails cleanly before cuts, static holds, and loop boundaries.
- **Arc-length paths and smooth splines.** Reparameterize curved paths, stroke trims, and splines by Euclidean arc length before easing. Use centripetal parameterization (such as centripetal Catmull-Rom) for uneven waypoints to prevent cusps and loops, and preserve curvature or acceleration continuity across stitched camera rails.
- **Couple 2D pan and zoom.** Use constant-ratio zooms, and derive camera translation from an off-center target's desired screen position at each instant's zoom factor instead of easing pan and zoom independently.

## Color, alpha, and resampling

- **Linear light and hue-preserving display transforms.** Accumulate shutter exposures, light spill, and bloom in linear light. Compress linear highlights and emissives through a hue-preserving display transform rather than `[0, 1]` clamping or per-channel curves: use a neutral transform (Khronos PBR Neutral) for faithful brand and product colors, and filmic transforms (AgX or ACES 2.0) for cinematic look development.
- **Perceptual gradients.** Interpolate stylistic palettes and gradients in `Oklab` or `Oklch`. In polar spaces, carry the chromatic endpoint's hue across achromatic neutrals (powerless hue) and gamut-map intermediates by reducing chroma rather than channel clamping.
- **Associated alpha and isolated groups.** Keep translucent layers in premultiplied (associated) alpha before scaling, rotation, mipmapping, or blur; fade straight-alpha gradients to matching-RGB zero-alpha rather than `rgba(0,0,0,0)`. Composite multi-layer cards, overlapping vectors, or 3D assemblies offscreen as an isolated group before scaling group opacity so occluded layers never bleed through.
- **Consistent filters and tight masks.** Keep filter color-interpolation spaces consistent, apply soft masks once (never double-multiplying premultiplied alpha), and bound offscreen masks and blurs to tight crops padded for antialiasing, overshoot, blur radius, and travel.
- **Linear-light, low-ringing resampling.** Decode gamma-encoded photos and textures into linear light before downscaling, mipmapping, or optical blur (keeping sRGB-authored UI opacity overlays in their intended blending space). Use area-filtered, mipmapped, or anisotropic sampling on downscaled or tilted imagery, and prefer low-ringing or exact area-averaging filters over sharp negative-lobe kernels (such as sharp Lanczos) on crisp text, flat vectors, and UI captures.

## Vector paths, strokes, and morphs

- **Preserve contours and continuous contact paths.** Keep brand contours undistorted (holes, counter loops, clean rest states). Derive fast drawn marks and their moving tool from one continuous contact path, unwrap angles across `±π`, and match curved handoffs along bends (inspecting mid-frames for self-intersections).
- **Normalize topology and rotation before morphing.** Before morphing closed paths or glyphs, normalize contour winding (`glyf` vs `CFF`/`CFF2` vs SVG) and align subpath order and cyclic start-point correspondence to minimize travel. For large rotations, factor out rigid rotation or blend intrinsic edge lengths and turning angles instead of raw Cartesian coordinates.
- **Guard acute joins and hairlines.** Use round or beveled joins (or guard vertex angles against the miter limit) on animated polylines and morphing corners. Keep animated stroke widths wide enough in final rendered pixels (or compensate under scaling) so hairlines do not pulse against the pixel grid.
