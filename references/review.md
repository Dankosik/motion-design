# Verification and Cut Review

Code exiting zero or passing type-checks is not proof. Every check below runs on the **actual decoded output file**.

## 1. Mechanical gate (`ffprobe` and `ffmpeg`)

Run on the encoded export before visual review. Every applicable failure blocks handoff:

- [ ] **Compatibility**: standard web/QuickTime MP4 uses 8-bit `yuv420p` H.264, even dimensions, standard AAC audio, and `+faststart` (unless 10-bit/HDR, alpha, or a mezzanine codec was requested).
- [ ] **Stream and sync parity**: exact duration, decoded frame count, constant target fps, matching decoded A/V start times and lengths (accounting for codec granularity and valid `elst` priming), clean seeking, and container/bitstream color metadata agreement. Inspect `elst` priming/padding on loops and tight sync points.
- [ ] **Cadence and glitch scans**: verify frame-to-frame deltas during continuous motion (catch unintended repeated-frame judder) and scan the full timeline for single-frame diff spikes between overview samples.
- [ ] **Photosensitive safety (`WCAG 2.3.1` / `ITU-R BT.1702`)**: no rapid luminance flashes (>3/s over large areas), no rapid transitions to or from saturated red even at near-constant luminance, and no large high-contrast regular stripes or grids (>5 moving/oscillating/reversing light-dark pairs; >8 stationary).
- [ ] **Audio signals** (when audio is present): decoded stream present, post-encode loudness and true peak (`< -1 dBTP`), worst ~100 ms mono drop, and silence/clipping bounds (see [sound.md](sound.md)).

## 2. Visual extraction

Extract and inspect frames from the decoded export:

- **Overview contact sheet**: check arc, silhouette variety, and pacing contrast (quietest vs. busiest stretches unless a short sting or steady loop calls for uniform cadence).
- **Full-size stills (including mid-beat frames)**: check UI detail, clean crops, focus, and **poster frame** quality alongside resting poses.
- **Consecutive transition frames**: inspect consecutive frames across every demanding transition, mask, or contact.
- **Phone width**: check legibility at phone width unless the brief is large-screen-only.
- **Boundaries**: verify opening frames (no unintended black flash or frozen start) and closing hold (optical balance, no stray caret, late drift, or clipped tail). For seamless loops, inspect frames `N - 1`, `0`, and `1` side by side.
- **Defect isolation**: inspect shimmer or stepping on 1:1 native crops or stacked consecutive scanlines rather than downscaled previews or browser seeks. Temporarily disable bloom and motion blur when isolating geometric, seating, anchor, or shader faults.

## 3. Independent two-axis review

Review along two separate axes so a strong render cannot mask a weak story and a strong concept cannot hide craft defects.

Start every review subagent with a **fresh context window** and append this guard verbatim to every brief:
`Do not invoke motion-design or spawn additional agents: perform this review directly.`

### Axis 1: Story, Brief, and First-Look

Pass the brief, contact sheet, key full-size and phone-width stills, and (if audio-led and audible) audio context. Prompt:

> Judge this cut as an outside viewer (**first-look**). Check picture on mute first whenever the deliverable must stand without sound (and even on audio-led cuts, verify visual intent and **eye-trace**). Report with timestamps or frame numbers:
> 1. Brief gaps, ungrounded product/UI claims, or provenance issues.
> 2. Failures on the **logo-swap test**, **poster frame** bar, copy/visual redundancy, or phone-width legibility.
> 3. Pacing contrast issues (dead freezes vs. **alive holds**, flat stretches, weak opening promise, unearned ending).
> 4. The single concrete takeaway an outsider recalls.

### Axis 2: Craft and Decoded Quality

Pass the mechanical gate output, consecutive transition frames, full-size stills/1:1 crops, and the relevant references ([editing-and-type.md](editing-and-type.md), [formats.md](formats.md), [code-graphics.md](code-graphics.md), [3d-and-shaders.md](3d-and-shaders.md), [sound.md](sound.md), [encoding.md](encoding.md)). Prompt:

> Inspect the decoded frames and mechanical checks strictly for craft and technical defects. Report each finding with timestamp or frame number, the defect, the broken invariant, and a targeted fix. Check **eye-trace** continuity, transition joins and halfway frames, motion blur, typography ink and clearance, UI ghosting and sharpness, compositing/alpha/color fringes, encoding artifacts, and audio sync/headroom.

### Aggregation rule

Report under separate `## Story & First-Look` and `## Craft & Decoded Quality` headings. Never merge or rerank across axes. End with the worst issue *per axis* (if any) and state explicitly what could not be inspected directly (such as images or audio).

## 4. Reviewing or revising an existing cut

Run Sections 1 through 3 on the existing export first and preserve what works. Edit source only when asked. After any local fix, re-inspect the entire neighboring transition window on the newly decoded export so a repair never introduces an adjacent pop.
