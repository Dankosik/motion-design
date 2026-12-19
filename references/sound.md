# Sound

Treat music, silence, and SFX as structural partners to the cut. On music-led or rhythmic briefs, settle score phrasing, rests, and closing cadence early so picture and sound shape each other.

## Music and silence

- **Choose for structure, not mood alone.** Audition for phrasing, rhythmic density matching the subject's temperament, contrast, a usable rest or drop, a clear lift at the turn, and a real musical ending rather than a mid-bar fade.
- **Handle missing music honestly.** When auditioning or licensed music is unavailable, never pass crude procedural synthesis off as a finished score. Use supplied stems, inspect energy and onsets on vetted recordings (marked provisional for human audition), or deliver a muted or swappable-stem cut.
- **Design silence and phrasing.** Let a breath, drop, or instrumentation shift carry major turns, and let sustained visual motion cross or lead accents rather than quantizing every cut to downbeats. Overlap music splice crossfades *before* the incoming downbeat, and keep the closing decay clear of stray SFX.

## SFX, sync, and audio-reactive motion

- **Selective synchresis**: anchor sound to meaningful events (physical contact, state commits, material changes) so visuals gain weight, leaving routine motion, hovers, and series silent unless playful Mickey Mousing is the brief. Use short, dry, unpitched physical transients matched to material texture, keep UI clicks beneath the music peak, and avoid duplicate hits on one frame.
- **Perceived attack and sync asymmetry**: align the audible impact moment *after* trims, filters, rate changes, or reversals (not file start `t = 0`), preserving physical lead-in. Under `ITU-R BT.1359`, let unavoidable frame-quantization or codec rounding on diegetic impacts err slightly late rather than early; reserve pre-laps for deliberate editorial cuts.
- **Reconcile clock domains**: resample mixed-rate assets (such as 44.1 kHz) to the 48 kHz video standard and honor exact `1000/1001` fractional footage rates.
- **Audio-reactive and spatial discipline**: keep constant-power stereo panning bounded inside continuous shots. Drive reactive motion from an isolated stem or narrow filtered band (unless visualizing the full mix), compensate analysis-window lag, and keep modulation comfortably below Nyquist. Hold the picture steady when the product's own sound is the proof.

## Mix, loudness, and verification

- **Perceptual fades and click-free edits**: shape fades and ducking exponentially in amplitude (linear dB) or as smooth S-curves. Use equal-power crossfades for independent stems and equal-gain for phase-coherent loops. Add micro-ramps at hard trims, mutes, and loop seams, and strip DC offset.
- **Separate full-mix and short/sparse loudness**: target roughly -15 to -14 LUFS integrated with true peak below -1 dBTP on full sustained web mixes (music comfortably beneath narration), re-measuring *after* lossy encoding. On short cuts, stings, and sparse UI tracks dominated by silence, do not normalize gated integrated `ITU-R BS.1770` LUFS up to a full-mix target; govern punch and headroom with short-term/momentary bounds and static gain staging instead. Carve competing frequency space rather than raising volume.
- **Translation checks**: check stereo balance, quiet playback, and worst short-window (~100 ms) mono or bandwidth-limited fold-down drops, not just whole-track averages.
- **Honest verification without ears**: when unable to listen directly, run objective checks (decoded stream presence, post-encode loudness/true peak, ~100 ms mono drops, attack timestamps, silence/clipping bounds) and flag un-auditioned track choice, musicality, tone, and mix balance for human listening.

## Rights

Confirm license terms for the specific recording, edits, synchronization, and distribution. A public-domain composition does not make a modern recording public domain.
