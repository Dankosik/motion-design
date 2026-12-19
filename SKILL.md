---
name: motion-design
description: "Rendered motion-design videos (MP4/MOV/WebM) from code or video pipelines. Use when directing concepts or storyboards, building or scoring videos, loops, or product demos, or critiquing a rendered cut. Not for live interactive web or app UI animation."
license: MIT
---

# Motion Design

Deliver a playable video and rebuildable source outside this skill folder, or stop at the requested gate (concept, storyboard, or cut review). Motion carries the argument rather than decorating static slides. When format is open, use a clean standard for the destination (such as 1920x1080 at 60p for landscape web) and compose natively for portrait or square when requested. Pick whichever renderer fits the brief and environment (Remotion, HTML/Canvas/WebGL, Skia, Three.js, Manim, FFmpeg, or a native editor).

## Pick a branch

- **Concept or storyboard gate**: run Phase 1, deliver boards with real copy, key poses, and **eye-trace** handoffs, then stop for approval.
- **Build or revise a film**: run Phases 1 through 4 in order.
- **Review an existing cut**: read [review.md](references/review.md) directly. Inspect the decoded file and report findings without editing source unless asked.

## Vocabulary

Use these terms consistently across direction, build, and review:

- **Logo-swap test**: covering the mark must not let a competitor drop in unchanged.
- **Poster frame**: a key story beat that holds up as a composed still with real focal craft.
- **Eye-trace**: where the viewer's gaze lands and travels within a shot and across cuts.
- **Alive hold**: a mid-film reading pause kept subtly active via a settle tail, purposeful push, or live product state, never a dead freeze or aimless drift.
- **Tight proof**: a short, cheap render of the opening and hardest transition, decoded and inspected before building the full timeline.
- **First-look**: judging the cut as an outsider without author context, checking picture on mute and at phone width first unless the brief targets an audio-led or large-screen-only destination.

## Build phases

### Phase 1: Ground and align

Read [direction-and-taste.md](references/direction-and-taste.md). Look up facts yourself from the environment (marks, tokens, current UI states, fonts, specs, footage). Ask the user only for decisions or unavailable primary assets, pairing each question with a recommended default. When direction is open, propose 2 to 3 structurally distinct visual spines (different mechanics, not color tweaks) and recommend one.

**Done when**: brief constraints, primary sources, and visual spine are settled. Stop here on a concept or storyboard gate.

### Phase 2: Tight proof

Render a **tight proof** covering the opening and hardest transition or contact at target cadence. Decode and visually inspect the frames before writing the rest of the timeline. Fix clarity before optical polish; hold timing, framing, and audio constant in A/B comparisons.

**Done when**: proof frames are decoded and verified for clarity, **eye-trace**, and target viewing width.

### Phase 3: Build, score, and encode

Build the full timeline and score, opening only the optional branch references below that your film enters. Read [encoding.md](references/encoding.md) before exporting the master.

**Done when**: the final encoded file and rebuildable source exist outside this skill folder.

### Phase 4: Verify and review

Read [review.md](references/review.md) and run both gates on the final decoded file:

1. **Mechanical gate** (`ffprobe`/`ffmpeg`, red/green): every failing check blocks handoff.
2. **Two-axis review** (`Story & First-Look` and `Craft & Decoded Quality`) via fresh-context subagents using the briefs in [review.md](references/review.md). Report both axes separately; never merge them.

**Done when**: mechanical checks pass, decoded frames (including consecutive transition frames) are inspected, and every check left for human sight or hearing is explicitly named.

## Optional branch references

Open a reference only when the work enters that branch:

| When working on | Read |
| --- | --- |
| Specific formats: launch, product walkthrough and real UI, explainer, seamless loop, sting, vertical, series, storyboard | [formats.md](references/formats.md) |
| Cuts, continuity, exits, motion blur, determinism, or kinetic typography | [editing-and-type.md](references/editing-and-type.md) |
| Code-rendered 2D math, speed ramps, splines, linear/perceptual color, alpha compositing, resampling, or vector morphs | [code-graphics.md](references/code-graphics.md) |
| 3D cameras, depth buffers, orientations/rails, shaders, or SDFs | [3d-and-shaders.md](references/3d-and-shaders.md) |
| Music, silence, SFX alignment, audio-reactive motion, loudness, or audio rights | [sound.md](references/sound.md) |

## Non-negotiables

- **Primary evidence**: ground real products in actual assets, current UI states, and the specific product's real mark (never confusing a parent brand or integration with the product). Verify factual claims, names, and numbers; never fabricate proof or metrics. When required marks, UI, or facts are unavailable, ask or get approval for a labeled stand-in or storyboard rather than redrawing marks from memory or guessing behavior.
- **Provenance**: label real captures, reconstructed UI, artistic visualizations, fictional concepts, and licensed recordings versus synthesized, AI-generated, or placeholder audio in the handoff.
- **Privacy and rights**: keep real accounts, secrets, personal data, private clips, and unlicensed media out of frames and packages, and omit third-party source files whose licenses restrict redistribution. Confirm license terms for music, SFX, fonts, marks, and footage, and include concise credits (author/artist, title, source, license, material edits).

## Handoff

Lead with the deliverable (playable video, boards, or two-axis timestamped critique), then what was verified directly versus left for human review, rebuildable source or commands, and credits where applicable.
