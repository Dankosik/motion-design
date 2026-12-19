# Formats

Each block holds all rules for that format in one home.

## Launch or brand film

Establish the promise early, prove it with one connected transformation (with a midpoint shift when runtime warrants it), and resolve cleanly on the mark.

## Feature update or product walkthrough (Real UI)

Lead with the visible difference. Preserve real UI sequence, context, and state transitions; compress routine navigation and hold results long enough to register.

- **Real context and data**: keep recognizable headers, neighbors, and real focus, pressed, and committed states, simplifying surrounding chrome only deliberately. Use specific, irregular domain data.
- **Consequential interactions**: give every action an approach, contact-frame reaction, interdependent consequences (state change, layout reflow, updated summary), and a held result.
- **Native input**: use touch cues on mobile (never a desktop cursor), aim pointers off active labels, and skip filler spinners or cheated typing bursts (open with a plausible prefix already typed when time is tight).
- **Sharp, ghost-free raster UI**: rebuild sharp vectors or native controls when zooming past bitmap resolution, draw live controls, text, and pointers natively at final resolution, and mask out static base controls so ghosts never peek through. For downscaling and low-ringing resampling, see [code-graphics.md](code-graphics.md).

## Visual article or explainer

Pose one clear question, make the evidence itself move, shift composition when the argument shifts, and credit primary sources.

## Seamless loop

All loop constraints in one place:

- **Frame boundary**: frame `N - 1` sits one normal motion step before frame `0` (never duplicate `0`), with no end card, seam, or flash.
- **Periodic math and tails**: every periodic cycle divides loop length evenly, constant-motion cycles stay steady across the wrap, and damped springs or exponential follower tails retire cleanly before the boundary.
- **Encoding**: close GOPs at the loop boundary (see [encoding.md](encoding.md)).
- **Audio**: use equal-gain crossfades for phase-coherent loops, apply micro-ramps at the wrap seam, and inspect decoded AAC `elst` priming/padding for wrap clicks or gaps (see [sound.md](sound.md)).
- **Verification**: inspect frames `N - 1`, `0`, and `1` side by side on the decoded export.

## Logo sting

Make the mark the subject from frame `0`, resolving into a clean hold or deliberate handoff. Use the short/sparse loudness rule in [sound.md](sound.md).

## Vertical or square teaser

Recompose natively for the frame axis rather than cropping landscape. Keep critical copy and controls clear of top and bottom chrome and the right-edge action rail, and tighten lines for mobile viewing.

## Series

- **Distinct products**: compare sibling films with names swapped; redesign any interchangeable argument, rhythm, or score.
- **Single-brand episodic**: keep deliberate recurring visual or sonic motifs where cohesion serves the brand.

## Storyboard or concept gate

Deliver the requested boards and stop for approval. Show real copy, key poses, and critical transition handoffs marking where **eye-trace** starts and lands.
