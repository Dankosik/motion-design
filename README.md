# motion-design

Direct, build, score and review rendered motion-design videos with a coding agent. The test is what a viewer can follow or feel without hearing the pitch.

A stalled clock can look broken in a still. To make someone feel relief when it starts again, the film has to give them time to expect a tick, miss it and trust the rhythm again. That decision belongs to the director, whatever renders the frames.

## When to use it

Invoke `motion-design` by name or let your agent choose it for a rendered video task. Use your app's animation workflow for interactive UI.

| Ask for | Expect |
| --- | --- |
| A concept | A visual idea that fits the audience and the material. Production waits for approval. |
| A storyboard | Timed key poses, real copy where needed and a path for the eye to follow. Production waits for approval. |
| A finished film | A playable file, editable source, rebuild instructions, credits and an account of what was actually checked. |
| A cut review | Separate story and craft findings tied to moments in the export. Your original stays untouched. |
| A revision | An inspection of the original, a scoped change and a fresh check of the result. |

## Quick start

Install globally with the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add Dankosik/motion-design -g
```

Or clone directly into your local skills directory:

```bash
git clone https://github.com/Dankosik/motion-design ~/.agents/skills/motion-design
```

Try a brief in your agent:

```text
Make a 20-second feature film for our translation tool showing how the same
invitation changes when switching from a new client to a close friend. Deliver
an editable project and a playable 1080p60 MP4 that reads clearly on mute.
```

For real products, provide access to the current screens, approved mark, evidence for claims and cleared media. Say which decisions you have already made and where you want approval. Leave the rest to the agent.

## Common questions

**Do I need a particular renderer?**

Choose one that suits your pipeline or let the agent choose. The [skill](SKILL.md) includes guidance for code and video pipelines. It ships no renderer, assets or runtime scripts.

**What does verification cover?**

The [review](references/review.md) uses FFmpeg and ffprobe on the export, direct visual inspection and separate reviewers in fresh contexts. Full verification depends on what the host can decode, show, play and delegate. A waveform can locate an attack. Someone still needs to hear how it sits against the picture. The handoff should make any such limits clear.

**Can a silent or almost motionless film work?**

Yes. A pause can give you time to read, anticipate a change or notice that something expected never happens. A continuous loop can hold one rhythm throughout.

## It's working if

- You can point to the moment the idea lands and what led your eye there.
- A real product behaves as it does in the supplied evidence. Missing proof leads to a specific request.
- A reviewer can identify what to keep as well as what to change, and show you where a problem occurs.
- You can rebuild the delivered cut from the source and identified inputs.

## Credits and inspiration

Inspired by the motion-design craft in Leonxlnx's [cinetic](https://github.com/Leonxlnx/cinetic), structured using the [intent-first-instructions](https://github.com/Dankosik/intent-first-instructions) and [mattpocock/skills (`writing-for-agents`)](https://github.com/mattpocock/skills) philosophies.

## License

[MIT](LICENSE)
