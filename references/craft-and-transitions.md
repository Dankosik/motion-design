# Craft and transitions

An effect or transition earns its place when it makes a relationship clearer or transforms source material into what the next shot needs. Before picking a technique, name the last clear outgoing state, the first readable incoming state, and the detail the viewer follows between them.

## Continuity and transitions

- **Carry the eye deliberately.** Anchor a transition on a shared point, edge, silhouette, or motion direction across both sides of the change. When two frames already share clear spatial registration, test a precise hard cut (often at peak motion or brief occlusion) before building an elaborate morph — and test whether removing your cleverest effect makes the product easier to remember.
- **Avoid lazy glue.** Unmotivated crossfades, repetitive slide-wipes, screen flashes, or generic zoom-blurs break spatial continuity and feel templated.
- **Inspect the halfway frame.** Every transformation should make visual sense at peak speed and mid-handoff, not just at its resting poses. When changing coordinate parents or camera spaces across a cut, transform anchors numerically so position, scale, rotation, and velocity match without a one-frame kick.
- **Keep shutter blur inside its shot.** Confine motion blur and temporal subsampling to the current shot; averaging across a hard cut ghosts unrelated frames together. On fast thin strokes or hairlines, check whether discrete shutter samples step or double-image instead of reading as smooth travel.

## Motion, rhythm, and depth

- **Separate the clocks.** Avoid letting every element ease to a full stop before the next begins. Prepare the incoming state while the eye finishes reading the current one, vary beat lengths and scale changes, and break any repeating rhythm before it turns mechanical.
- **Work in real time, latch discrete edits.** Drive continuous motion from real seconds (or musical time) so timing survives frame-rate changes, while latching cuts, state flips, and counters cleanly to integer frames. Match curve character to physical intent — decisive arrivals with graceful settles, constant-ratio zooms, and smooth velocity joins.
- **Build real depth.** Create depth through occlusion, contrasting plane speeds, lighting, focus, and state changes inside the subject rather than drifting a camera across a flat plane.

## Kinetic typography

- **Protect legibility through motion.** Match the product or brand's real typographic voice and measure actual rendered glyphs — including ascenders, descenders, fallback punctuation, and the widest changing values. Use tabular figures or reserved bounds so rolling numbers and timers never jitter horizontally.
- **Keep reading anchors steady.** When adding clauses or swapping values, hold the shared baseline and prefix steady or reserve space before arrival instead of jerking the whole line. Check contrast continuously where a moving edge, highlight, or scene cut crosses behind letters.
- **Check ink clearance across the full path.** Moving elements, masks, cursors, and strokes can clip a descender or overlap a word for a single frame — or between frame centers under motion blur — even when resting poses look clean. Verify clearance along the motion path, not just at rest.

## Real product UI, 3D, and imagery

- **Build from real states and interdependent changes.** Reproduce the recognizable context around an interaction (headers, neighbors, real domain names/data, focus/pressed/committed states) rather than generic disconnected widgets or lorem ipsum; simplify surrounding chrome only deliberately for clarity. Animate real consequences — input changing state, layout reflowing, summary updating — rather than a pointer or camera gliding across a dead screenshot. Rebuild sharp vectors or native UI when zooming past source bitmap resolution.
- **Keep physical cues coherent.** Maintain a consistent light direction, contact shadows that tighten as surfaces meet, clean premultiplied alpha compositing, and undistorted brand marks (preserve holes, proportions, and clean rest state). If a UI or 3D surface changes material or perspective, keep masks, fills, shadows, and reflections bound to the same transform.
- **Guard shader and matte math.** Prevent NaN or negative-power artifacts in shaders before blur or bloom passes, and keep premultiplied alpha consistent across mattes so dark or bright fringes never form at composite edges.
