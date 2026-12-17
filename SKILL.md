---
name: motion-design
description: >-
  Motion-design videos (MP4/MOV/WebM): direct, build, score, and review
  rendered films from code or video pipelines — launch and brand films,
  product demos, feature updates, visual explainers, kinetic typography,
  seamless loops, logo stings, storyboards, and video cut reviews. Not for live
  interactive web or app UI animations.
license: MIT
---

# What changes on screen, and why does it matter?

Deliver a playable video and rebuildable source outside this skill folder, or stop at the requested gate (concept, storyboard, or edit review). Unless the brief targets an audio-led or large-screen-only destination, make the central point clear on mute and at phone width, with the motion itself carrying the idea rather than decorating static slides.

Honor the brief's audience, tone, duration, aspect ratio, destination, sound needs, and approval gates. When format is left open, pick a clean standard for the destination (such as 1920x1080 at 60 progressive fps for landscape web) and compose natively for portrait or square when requested. Choose the renderer that fits the visual ambition and environment — Remotion, HTML/Canvas/WebGL, Skia, Three.js, Manim, FFmpeg, or a native editor.

## Open only what the task needs

| When working on | Read |
| --- | --- |
| What makes a cut feel crafted rather than generated — concept-to-form fit, visual hierarchy, silhouette variety, color/material honesty, motivated motion, pacing contrast, tonal/metaphor restraint, and earned endings | [Taste](references/taste.md) |
| Story spine, on-screen copy, gaze/cut pacing, working with or without references, series, and format rules (launch, walkthrough, explainer, loop, sting, vertical, storyboard) | [Direction and formats](references/direction-and-formats.md) |
| Cut priority, continuity, transitions, motion physics, speed/path math, frame & runtime determinism, kinetic typography, and real product UI | [Craft and transitions](references/craft-and-transitions.md) |
| Gradients and color transitions, multi-layer fades and alpha compositing, bloom or display transforms, downscaling UI or imagery, SVG/Canvas strokes and morphs, or 3D/shaders | [Compositing, vectors, and 3D](references/compositing-vectors-and-3d.md) |
| Music structure, silence, perceptual fades/crossfades, SFX synchresis, attack & A/V sync alignment, audio-reactive motion, short vs. full-mix loudness, mono translation, and audio rights | [Sound](references/sound.md) |
| Before rendering, exporting, or reviewing — early proofs, `4:2:0` luminance contrast, wide-gamut/dithering, rate control/GOPs, chunked renders, photosensitive safety, decoded export verification, and editorial/taste cut critique | [Production and review](references/production-and-review.md) |

## What must stay true

- **Ground real products in primary evidence.** Use actual assets, current UI states, and the specific product's real mark rather than approximating known brands or confusing a parent brand or integration with the product itself. Verify factual claims, names, and numbers; never fabricate customer proof or metrics. When required brand marks, current UI, or factual proof are unavailable, ask for them or get approval for a clearly labeled stand-in or storyboard rather than redrawing known marks from memory or guessing product behavior.
- **Label provenance honestly.** Distinguish real captures, reconstructed interfaces, artistic visualizations, fictional concepts, and licensed recordings versus synthesized, AI-generated, or placeholder audio in the handoff.
- **Protect privacy and rights.** Keep real accounts, secrets, personal data, private reference clips, and unlicensed media out of frames and redistributable packages, and keep third-party licensed source files out of redistributable packages where license terms restrict redistribution. Confirm license terms for third-party music, SFX, fonts, marks, and footage, and include concise credits (author/artist, title, source, license, and material edits).

## Done when

For rendered deliverables, visually inspect frames decoded from the final encoded file (not just code, logs, pixel stats, or pre-encode previews; see [Production and review](references/production-and-review.md)). State clearly what was verified directly versus what remains for human review, including visual or audio inspection whenever your environment cannot view images or listen. Lead the handoff with the requested deliverable (playable video, boards, or timestamped critique), followed by rebuildable source or commands and credits where applicable.
