# motion-design

A lightweight, renderer-agnostic skill for directing, building, scoring, and reviewing motion-design videos with modern coding agents.

**Give the agent clear visual intent, honest boundaries, and real decoded-output verification. Leave the renderer, aesthetic choices, and internal workflow to the agent.**

## Why this exists

Heavy motion-design kits often ship hundreds of kilobytes of rigid checklists, banned color lists, forced step orders, and bespoke helper scripts. Strong models do not need a 20-point rubric or a hardcoded font ban to design good motion — they fail for sharper, more specific reasons:

- defaulting to static slide decks and generic AI/SaaS templates instead of a concrete visual transformation;
- losing the viewer's eye across cuts or masking weak continuity with crossfades and camera drift;
- fabricating product UI, brand marks, or claims instead of grounding in primary sources;
- treating sound as an afterthought or aligning SFX to file start rather than the audible attack;
- signing off from code instead of inspecting actual decoded frames, consecutive transition frames, phone-width legibility, and media integrity.

`motion-design` distills those failure modes into a compact, intent-first skill (seven Markdown files, zero bundled runtime scripts) that works with whichever stack fits the brief — Remotion, HTML/Canvas/WebGL, Skia, Three.js, Manim, FFmpeg, or native editors.

## Quick start

Install globally with the [skills CLI](https://github.com/vercel-labs/skills).

```bash
npx skills add Dankosik/motion-design -g
```

Or clone directly into your local skills directory.

```bash
git clone https://github.com/Dankosik/motion-design ~/.agents/skills/motion-design
```

Try a brief in your agent.

```text
Make a 20-second feature film for our translation tool showing how the same
invitation changes when switching from a new client to a close friend. Deliver
an editable project and a playable 1080p60 MP4 that reads clearly on mute.
```

## What's inside

- [SKILL.md](SKILL.md) — Core deliverable bar, truthfulness/privacy/rights boundaries, and progressive-disclosure pointers.
- [Taste](references/taste.md) — Visual judgment separating crafted motion design from both AI slop and sterile minimalism: concept-to-form fit, poster-frame bar, motivated motion, silhouette variety, pacing contrast, color/material honesty, tonal and metaphor restraint, and earned endings.
- [Direction and formats](references/direction-and-formats.md) — Narrative spines, on-screen copy and gaze craft, working with or without references, and format-specific rules (launch, walkthrough, explainer, seamless loop, logo sting, vertical teaser, series, storyboard).
- [Craft and transitions](references/craft-and-transitions.md) — Cut priority hierarchy, primary-subject continuity, asymmetric exits, speed-ramp integration, arc-length splines, spatiotemporal aliasing, frame and host-runtime determinism, kinetic typography, and real product UI.
- [Compositing, vectors, and 3D](references/compositing-vectors-and-3d.md) — Linear-light and perceptual (`Oklab`/`Oklch`) color pipelines, hue-preserving display transforms, associated alpha and isolated group opacity, low-ringing resampling, 3D camera/depth/orientation math, shaders, and vector morph topology.
- [Sound](references/sound.md) — Music phrasing, designed silence, perceptual fades and correlation-matched crossfades, selective synchresis over generic SFX, perceived-attack and `ITU-R BT.1359` sync alignment, audio-reactive discipline, full-mix vs. short/sparse loudness, short-window mono checks, honest audio verification, and rights.
- [Production and review](references/production-and-review.md) — Cheap early proofs, wide-gamut/`4:2:0` color conversion, dithering, rate control and GOP alignment, silent chunked renders, photosensitive safety, decoded-export verification, independent fresh-context review, and cut critique.

## Credits and inspiration

Inspired by the motion-design craft in Leonxlnx's [cinetic](https://github.com/Leonxlnx/cinetic), rewritten from scratch using the [intent-first-instructions](https://github.com/Dankosik/intent-first-instructions) philosophy.

## License

[MIT](LICENSE)
