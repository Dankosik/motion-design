# Verification and Cut Review

Judge the actual export. A build log, source preview or contact sheet alone cannot establish what survives playback. Work from the brief, the intended viewing conditions and the available primary evidence.

## Mechanical gate

Run applicable checks with `ffprobe` and `ffmpeg` before visual review. Failures block delivery of a finished film. On an existing cut they are findings to report, including anything that prevented further inspection.

- **Playback.** Match the requested container, codec, dimensions and sound. Standard web or QuickTime MP4 uses 8-bit `yuv420p` H.264, even dimensions, fast start and AAC when scored. Respect explicit HDR, 10-bit, alpha and mezzanine targets.
- **Timing.** Verify exact duration, decoded frame count, constant target cadence, clean seeking and matching decoded A/V starts and lengths, allowing for codec granularity and valid edit lists. Check priming and padding at tight sync points. Compare container and bitstream color metadata.
- **Glitches.** Scan frame deltas throughout for one-frame spikes and repeats during continuous motion. Inspect suspects against neighboring frames and intended holds. For seamless loops include the wrap in temporal checks and apply the [loop checks](formats.md#seamless-loop).
- **Photosensitivity.** Check the whole sequence for large-area luminance flashes (more than three in any one second), rapid transitions to or from saturated red even at similar luminance, and large high-contrast regular patterns (over five moving, oscillating or reversing light-dark pairs, over eight stationary). Treat these as hazard screens. A simple frame-difference scan cannot certify [WCAG 2.3.1](https://www.w3.org/WAI/WCAG22/Understanding/three-flashes-or-below-threshold.html) or [ITU-R BT.1702](https://www.itu.int/rec/R-REC-BT.1702/en) compliance.
- **Sound expected or present.** Verify the intended track or silence. Run the [decoded mix checks](sound.md#mix-loudness-and-verification), including true peak below −1 dBTP. Flag missing audio even when the file plays.

## Inspect the decoded cut

- Watch at intended speed and size when possible. Start muted unless sound leads. Check phone width unless the destination is large-screen-only. On sound-led cuts check that the picture still guides attention. Listen for what lands differently with sound.
- Use an overview sheet to locate the arc and compare the quietest and busiest passages. Inspect full-size key poses and mid-action frames for focal hierarchy, UI detail, crops and legibility. Check the opening for stray black or unintended stasis and the ending for drift, carets, imbalance and clipped tails.
- Inspect consecutive frames across every demanding transition, mask and contact. Isolate shimmer or stepping with native crops or consecutive scanlines. During repairs disable bloom or blur temporarily to expose geometry, seating, anchor and shader faults.
- State exactly what you saw, measured or heard. If only frames were available, leave real-time rhythm unverified. If a required check or independent review is unavailable, name it as outstanding. Self-review cannot stand in for a fresh viewer.

## Independent review

Start each review subagent in a separate **fresh context**. Give them access to the export and relevant decoded evidence. Leave out author explanations and the other review. Ask for timestamp or frame, viewer consequence and targeted remedy for each issue. Separate brief violations from taste. Scope both briefs to direct inspection only, without invoking this skill or delegating further.

### Story & First-Look

Give the viewer the destination, sound conditions and cut first. Withhold the intended answer until they report their reading. Then supply the brief, sources and relevant [direction criteria](direction-and-taste.md).

> What drew your eye, what changed and what stayed with you? Where did you have to guess? After seeing the brief, distinguish what came across unaided from what only makes sense in hindsight. Which moment most helped or hurt the intended experience? Consider the opening, pauses, ending, specificity to the subject and what the words add. Flag unsupported claims, UI or provenance gaps against the supplied evidence.

### Craft & Decoded Quality

Give the reviewer the brief, mechanical results, overview, consecutive frames, native crops and the relevant [editorial](../SKILL.md#direction) and [production](../SKILL.md#tight-proof) references.

> Check gaze across cuts, transition joins and halfway poses, typography and clearance, UI sharpness and ghosts, blur, compositing, alpha, color and compression. For camera work, follow a subject and a background landmark through the decisive moment. Did the viewpoint reveal, conceal or distort the relationship the brief depends on? Trace apparent glitches back to their cause. Where audio is present, check sync at perceived attacks, headroom and the relationship between sound and picture. Distinguish an intentional break in continuity from a broken frame.

## Resolve and report

Report under separate `## Story & First-Look` and `## Craft & Decoded Quality` headings, even for a short critique. Name the worst outstanding issue on each axis, if any, and inspection limits. Never merge or rank findings across axes.

For authorized edits, fix the cause of supported findings within scope. If the intended change was missed, locate the first moment attention diverged before adjusting later shots. Check the whole neighboring transition on the new decode and repeat the final checks on the file being handed over.
