# slidesmith

A Claude Code / agent skill that turns a brief or document into a **striking, presentation-grade HTML slide deck** whose design is derived from *its own topic* — palette, type, and one visual motif bespoke to the subject, never a reused theme. HTML-first and self-contained (but free to pull in `mermaid`, `three.js`, `GSAP`, `d3`, `KaTeX` from a CDN when they serve the content). PPTX export only on request.

## Install

```
npx skills add Bombatomica64/slidesmith
```

Then invoke it in your agent with `/slidesmith` (or "make me a presentation for …").

### Optional: polish skills (Showcase mode)

Showcase mode runs a multi-agent review panel. Install the design lenses it draws on:

```
npx skills add Leonxlnx/taste-skill
npx skills add jamiemill/layers-skills
```

`impeccable` is a built-in Claude Code agent, no install needed.

## What's inside

| Path | Purpose |
|------|---------|
| `SKILL.md` | The skill: workflow, output rules, importance modes (Quick / Showcase). |
| `references/design-methodology.md` | Design philosophy, the bespoke-design procedure, slide archetypes, anti-patterns. |
| `references/deck-skeleton.html` | Working single-file deck skeleton (16:9, keyboard nav, progress, counter, speaker-notes drawer, staggered reveal, reduced-motion, theme via CSS variables, sample data-driven chart). Copy & adapt per deck. |
| `templates/PRODUCT.template.md`, `templates/DESIGN.template.md` | Fill-in briefs (audience/message, and the derived design system). |

## How it works

1. **Intake** — asks the deck language, importance mode, audience, duration, venue.
2. **Narrative spine** — one-line-per-slide *findings* (count follows the time, not a fixed number).
3. **PRODUCT.md** — audience, purpose, per-slide message, anti-references.
4. **DESIGN.md** — palette + type + motif derived from the topic (given a codename).
5. **Build** the HTML from the skeleton.
6. **Self-verify** in a browser.
7. **Showcase only:** parallel review panel (best model) applying impeccable + taste/layers lenses → synthesize → apply → re-verify.

## License

MIT — see `LICENSE`.
