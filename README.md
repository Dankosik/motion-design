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

`motion-design` distills those failure modes into a compact, intent-first skill (five Markdown files, zero bundled runtime scripts) that works with whichever stack fits the brief — Remotion, HTML/Canvas/WebGL, Skia, Three.js, Manim, FFmpeg, or native editors.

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
- [Direction and formats](references/direction-and-formats.md) — Story, copy, visual system, working with or without references, and format-specific rules (launch, walkthrough, explainer, seamless loop, logo sting, vertical teaser, series, storyboard).
- [Craft and transitions](references/craft-and-transitions.md) — Eye guidance, continuity, motion physics, kinetic typography, real product UI/3D fidelity, and visual effects.
- [Sound](references/sound.md) — Music structure, designed silence, physical SFX and attack alignment, loudness/translation, honest audio verification, and rights.
- [Production and review](references/production-and-review.md) — Cheap early proofs, workstation headroom, decoded-export verification, independent fresh-context review, and cut critique.

## Credits and inspiration

Inspired by the motion-design craft in Leonxlnx's [cinetic](https://github.com/Leonxlnx/cinetic), rewritten from scratch using the [intent-first-instructions](https://github.com/Dankosik/intent-first-instructions) philosophy.

## License

[MIT](LICENSE)
