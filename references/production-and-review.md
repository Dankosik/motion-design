# Production and review

## Prove hard seconds cheaply first

When master renders are slow or complex, prove the riskiest moments on short clips or key frames before committing to a full render:

- **The opening and hardest transition.** Verify the opening and hardest transition handoff at target cadence before building around them.
- **Color, alpha, and compression.** On a short encoded proof, check color space tags (such as Rec.709 metadata for H.264), alpha matte fringes, gradients for banding, and fine strokes for compression shimmer.
- **Workstation headroom.** Check available memory, CPU/GPU load, and disk space before heavy renders. Serialize competing encodes, cache static layers or shaped text, use lower-resolution previews while iterating, and preserve the last known-good export until its replacement passes review.

## Verify the decoded export

Code passing type-checks or exiting zero is not visual proof. Inspect the actual decoded output file with native tools (such as `ffmpeg`/`ffprobe` frame extraction, loudness/stream inspection, and direct visual inspection of rendered images):

- **Playback compatibility and technical integrity.** Confirm target-player compatibility (for standard web/QuickTime MP4: 8-bit `yuv420p` H.264, even dimensions, standard AAC audio, and `+faststart`, unless an alpha or mezzanine codec is requested), exact duration, matching video and audio stream lengths, decoded frame count, constant target frame rate, color metadata, clean seeking, and audible synced audio (or intentional silence when muted is requested).
- **Multi-scale visual check.** Review an overview contact sheet for arc and variety, full-size stills for UI detail and clean crops, **consecutive frames** across every demanding transition, mask, or contact (sparse sheets miss 1–2 frame kicks, overlaps, and pops), and target viewing sizes (including phone width unless the brief is large-screen-only).
- **Pace and boundaries.** Compare the quietest stretches against the busiest ones to separate intentional breathing room from accidental dead waits. Inspect the opening frames (no black flash or frozen start) and the closing hold (clean optical balance, no stray caret, late drift, or clipped tail). For seamless loops, compare the last frame, frame 0, and frame 1 side by side.
- **Independent first-look test.** Author context masks ambiguity. Test whether the opening promise and central change read under the target sound mode with no prior explanation — when dispatching a review subagent, start it with a **fresh context window** so it judges the decoded frames and brief without inheriting your reasoning.

## Reviewing or revising an existing cut

Watch and inspect the existing export before recommending changes, and preserve parts that already work. Report concrete findings with timestamps or frame numbers, the perceptual or technical issue, and a targeted fix. Edit the source only when asked, and re-verify fixes on the newly decoded export rather than assuming they took.
