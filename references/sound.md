# Sound

Treat music, silence, and sound effects as structural partners to the cut, not polish bolted on after locking picture. When a brief is music-led or relies on rhythmic pacing, establish the score's phrases, rests, and closing cadence early enough to let the edit and recording shape each other.

## Music, phrasing, and dynamic contrast

- **Choose for structure, not just mood.** Audition tracks for phrasing, rhythmic density matching the subject's temperature, contrast, a usable rest or drop, a clear lift for the film's turn, and a real musical ending rather than fading out mid-bar. When direct auditioning or licensed music is unavailable, do not pass off crude procedural synthesis as a finished score — use user-supplied stems, inspect energy and onset structure on vetted recordings while marking track selection as provisional for human audition, or deliver a clean muted or swappable-stem cut.
- **Design silence and musical phrasing on purpose.** Constant energy numbs the viewer. Let the music's breath, drop, or instrumentation shift carry the biggest turns, and let sustained visual motion occasionally cross or lead musical accents rather than quantizing every cut mechanically onto downbeats. Overlap music splice crossfades *before* the incoming downbeat so the beat attack stays crisp, and let the ending resolve or decay cleanly without stray SFX cluttering the final mark.

## Sound effects, alignment, and audio-driven motion

- **Keep effects physical, dry, and subordinate.** Sound events that carry meaning — real contact, state commits, material changes — and leave routine motion, hovers, and repeating series mostly or completely silent. Short, dry, unpitched physical transients integrate cleanly without clashing harmonically with the score; keep UI clicks clearly beneath the film's musical peak, avoid triggering duplicate or competing hits on the same frame, and match texture to material rather than spamming generic chimes or trailer whooshes.
- **Align the perceived attack, not file start.** Many recordings begin with silence, a ramp, or a small initial tick before the main latch or body peak. Measure where the intended audible attack lands *after* any trim, filter, rate change, or reversal and align that moment to the visual event (keeping natural lead-in where it makes contact feel physical, and anticipating a cut by a frame or two only deliberately).
- **Audio-reactive and spatial cues.** Keep constant-power stereo panning bounded inside continuous shots. When driving secondary visual motion from sound, measure an isolated stem or narrow filtered frequency band rather than an unfiltered full mix (unless visualizing the mixed signal itself), compensate for trailing analysis-window lag, and keep oscillation frequencies comfortably below half the frame rate (Nyquist). When the product's own audible change is the proof, hold the picture steady during replay so the listener can hear the difference.

## Mix, delivery, and honest verification

- **Target clean post-encode headroom.** Unless the brief sets another spec, aim around -15 to -14 LUFS integrated with true peak below -1 dBTP for web delivery (keeping music comfortably beneath narration when voiceover is present), and re-measure loudness and true peak *after* lossy audio encoding so codec overshoot never clips. When an important sound gets buried, carve space in the competing voice instead of cranking volume.
- **Check translation.** Inspect or test stereo balance, quiet playback, and worst short-window (~100 ms) mono / bandwidth-limited fold-down drops — not just whole-track averages — so phase cancellation or competing midrange does not swallow individual hits.
- **Be honest about what was heard.** If you cannot directly listen to the export, use objective signal checks (decoded audio stream presence, post-encode loudness and true peak, short-window mono drops, attack timestamps, silence/clipping bounds) and explicitly state that track choice (if un-auditioned), musicality, tone, and final mix balance remain for human listening.

## Rights and attribution

Verify license terms for the specific recording, edits, synchronization, and intended distribution — a public-domain composition does not make a modern performance public domain. Keep licensed third-party source files separate from redistributable packages where terms require it, and record artist, title, source URL, license, and edits in the project's credits.
