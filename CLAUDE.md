# Working on Technology Through the Ages

- Owner: Jakes. He gives taste notes; Claude does the build. Keep replies short: what changed, how to check it, what you need from him.
- One static `index.html`, no build step and no dependencies; it must keep working when opened from any static host. Same engine as Astronomy Through the Ages.
- Stages are the `S` array (text, chip, clock lines); each has a drawing in `SH` with the same `id`. A drawing maps a particle's fraction `f` and randoms `a b c d` to a point via `set`, `blob`, `ring`, `seg`, `disc`, `box`, `line`/`mk` (paths). Keep `ERAS` and `TICK` the same length.
- Label every stage with a chip and say in `drawn` what is simplified. Never invent facts, figures or quotes; mark disputed dates and stories as debated.
- Sound: modulate amplitude only, never filter frequencies at audio rate; schedule notes ahead of the audio clock.
- To look at a stage: open `index.html?time=7#<id>` in headless Chrome (`?time` freezes the animation clock).
- Do not add Claude session links (`Claude-Session:` lines) to commit messages or PRs. Owner's request.
- Also published as a claude.ai artifact (https://claude.ai/artifact/J9KmiE8LSJQQdUqoWMnJ7t). Republish `index.html` after changes. It is private (owner only).
