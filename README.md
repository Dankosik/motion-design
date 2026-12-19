# motion-design

A lightweight, renderer-agnostic skill for directing, building, scoring, and reviewing rendered motion-design videos with modern coding agents.

**Give the agent clear visual intent, a shared vocabulary, tight feedback gates, and independent decoded-output review. Leave the renderer and implementation choices to the agent.**

## Why this exists

Heavy motion-design kits ship hundreds of kilobytes of rigid checklists, banned-cliche lists, and bespoke wrapper scripts. Modern models do not need a hardcoded font ban or a lecture on physics they already know; they fail for sharper, operational reasons:

- jumping straight to code on the first generic opener instead of exploring structurally distinct visual spines;
- building an entire timeline before proving the opening and hardest transition on a short decoded render;
- losing **eye-trace** across cuts, leaking alpha/encoding artifacts (`4:2:0`, non-isolated fades, `elst` gaps), or aligning SFX to file start instead of the **perceived attack**;
- fabricating product UI, brand marks, or factual claims instead of grounding in primary sources;
- signing off from exit codes or authoring-session bias instead of running mechanical `ffprobe`/`ffmpeg` gates and a fresh-context, two-axis review on decoded frames.

`motion-design` distills those failure modes into a compact, branch-disclosed skill (zero bundled runtime scripts) that works with Remotion, HTML/Canvas/WebGL, Skia, Three.js, Manim, FFmpeg, or native editors.

## Quick start

Install globally with the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add Dankosik/motion-design -g
```

Or clone directly into your local skills directory:

```bash
git clone https://github.com/Dankosik/motion-design ~/.agents/skills/motion-design
```

Try a brief in your agent:

```text
Make a 20-second feature film for our translation tool showing how the same
invitation changes when switching from a new client to a close friend. Deliver
an editable project and a playable 1080p60 MP4 that reads clearly on mute.
```

## What's inside

- [SKILL.md](SKILL.md): branch router (concept/storyboard, build, cut review), shared leading-word vocabulary, 4 build phases with binary completion criteria, non-negotiable truthfulness/privacy/rights rules, and branch pointers.
- [Direction and Taste](references/direction-and-taste.md): Design-It-Twice visual spines, copy/picture split, **eye-trace**, **logo-swap test**, **poster frame**, **alive holds**, pacing contrast, and earned endings.
- [Formats](references/formats.md): co-located rules per format: launch, product walkthrough and real UI, explainer, seamless loop (motion, GOP, audio, and `N-1/0/1` check in one home), logo sting, vertical/square, series, and storyboard gate.
- [Editing, Motion, and Typography](references/editing-and-type.md): cut priority hierarchy, continuity, asymmetric exits, directional motion blur, spatiotemporal aliasing, frame/runtime determinism, and kinetic typography.
- [Code Graphics, Math, and Compositing](references/code-graphics.md): phase integration, fixed-step damping, arc-length splines, coupled 2D pan/zoom, linear light and `Oklab`/`Oklch`, associated alpha and isolated groups, low-ringing resampling, and vector morph topology.
- [3D and Shaders](references/3d-and-shaders.md): exponential dollies, bounding-axis FOV, reversed-Z depth, quaternion SLERP and parallel-transport rails, and shader/SDF/MSAA guards.
- [Sound](references/sound.md): music structure, silence, selective **synchresis**, **perceived attack** and `ITU-R BT.1359` sync, 48 kHz clocks, perceptual fades, full-mix vs. short/sparse loudness, 100 ms mono checks, and rights.
- [Encoding and Delivery](references/encoding.md): Display P3 to Rec.709 conversion, `1-1-1` tagging, alpha parity, `4:2:0` luminance contrast, >8-bit dithering, quality-targeted scene-cut GOPs, and silent chunked renders.
- [Verification and Cut Review](references/review.md): red/green `ffprobe`/`ffmpeg` mechanical gate, multi-scale decoded frame extraction, and independent fresh-context two-axis review (`Story & First-Look` vs. `Craft & Decoded Quality`).

## It's working if

- On an open brief, the agent gathers local facts itself, proposes 2 to 3 structurally different visual spines, and stops on a **tight proof** before building the full timeline.
- On a pure 2D film, the agent never loads `3d-and-shaders.md`.
- On a seamless loop, every motion, GOP, `elst`, and `N-1/0/1` check comes from one file (`formats.md`).
- On final delivery or cut review, the agent runs mechanical `ffprobe`/`ffmpeg` checks on the decoded file and reports `Story & First-Look` and `Craft & Decoded Quality` separately from a fresh context.

## Credits and inspiration

Inspired by the motion-design craft in Leonxlnx's [cinetic](https://github.com/Leonxlnx/cinetic), structured using the [intent-first-instructions](https://github.com/Dankosik/intent-first-instructions) and [mattpocock/skills (`writing-for-agents`)](https://github.com/mattpocock/skills) philosophies.

## License

[MIT](LICENSE)
