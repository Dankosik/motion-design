# Production and review

## Prove hard seconds cheaply first

When master renders are slow or complex, prove the riskiest moments on short clips or key frames before committing to a full render:

- **The opening and hardest transition.** Verify the opening and hardest transition handoff at target cadence before building around them. Fix visual clarity before adding optical polish; when comparing two treatments A/B, hold timing, framing, and audio constant.
- **Color conversion, alpha, and compression.** Convert full-range RGB pixels explicitly into the delivery color matrix and range (such as limited-range Rec.709) upstream of tagging — metadata flags alone do not change pixel values. On a short encoded proof, verify that both the container color box and elementary bitstream headers agree against source neutrals and brand hues, and check alpha matte fringes, gradients for banding, and fine strokes for compression shimmer.
- **Workstation headroom and chunked renders.** Check available memory, CPU/GPU load, and disk space before heavy renders. Serialize competing encodes, cache static layers or shaped text, use lower-resolution previews while iterating, and preserve the last known-good export until its replacement passes review. When splitting long renders into chunks, render video segments silent at scene boundaries (checking PTS/DTS and grain/quality continuity across joins) and mux one continuous 48 kHz audio track aligned to picture start time so AAC priming delays never cause A/V drift or seam clicks.

## Verify the decoded export

Code passing type-checks or exiting zero is not visual proof. Inspect the actual decoded output file with native tools (such as `ffmpeg`/`ffprobe` frame extraction, loudness/stream inspection, and direct visual inspection of rendered images):

- **Playback compatibility and stream parity.** Confirm target-player compatibility (for standard web/QuickTime MP4: 8-bit `yuv420p` H.264, even dimensions, standard AAC audio, and `+faststart`, unless an alpha or mezzanine codec is requested), exact duration, matching video and audio stream start times and lengths, decoded frame count, constant target frame rate, container and bitstream color metadata, clean seeking, and audible synced audio (or intentional silence when muted is requested).
- **Multi-scale visual and timeline scans.** Review an overview contact sheet for arc and variety, full-size stills for UI detail and clean crops, **consecutive frames** across every demanding transition, mask, or contact, and target viewing sizes (including phone width unless the brief is large-screen-only). Beyond container fps metadata, check frame-to-frame deltas during continuous movement for unintended repeated-frame cadence judder, scan the full timeline for single-frame diff spikes (glitches between overview samples) and repeated high-contrast flashes, and inspect shimmer or stepping on 1:1 native crops or stacked consecutive scanlines rather than downscaled previews or imprecise browser seeks. When isolating geometric, seating, anchor, or shader defects, temporarily disable bloom and motion blur so optical effects cannot mask the fault.
- **Pace and boundaries.** Compare the quietest stretches against the busiest ones to separate intentional breathing room from accidental dead waits. Inspect the opening frames (no unintended black flash or frozen start) and the closing hold (clean optical balance, no stray caret, late drift, or clipped tail). For seamless loops, compare the last frame, frame 0, and frame 1 side by side.
- **Independent first-look test.** Author context masks ambiguity. Test whether the opening promise and central change read under the target sound mode with no prior explanation — when dispatching a review subagent, start it with a **fresh context window** so it judges the decoded frames and brief without inheriting your reasoning.

## Reviewing or revising an existing cut

Watch and inspect the existing export before recommending changes, and preserve parts that already work. Report concrete findings with timestamps or frame numbers, the perceptual or technical issue, and a targeted fix. Edit the source only when asked, and after any local fix re-inspect the entire neighboring transition window on the newly decoded export so a repair never introduces an adjacent pop.
