---
name: slidesmith
description: Build a striking, presentation-grade HTML slide deck bespoke to its topic — palette, type, and motif derived from the subject, never a reused theme. HTML-first and self-contained; PPTX export only on request. Use when the user wants to create, design, or build a presentation, slide deck, talk, pitch, keynote, or slides from a brief, document, thesis, or outline. Trigger with /slidesmith or phrasings like make me a presentation, build slides for X, or turn this into a talk.
---

# Slidesmith

Turn a brief or document into a **bespoke, presentation-grade HTML deck**. Every deck gets a design derived from *its* topic — palette, type pairing, and one visual motif that an expert in the subject would recognize. The bar: it must feel *authored*, not templated.

The taste bar and the reusable technical contract live in `references/design-methodology.md` and `references/deck-skeleton.html` — **read both before designing**. If you keep a library of decks you admire, skim those too for calibration; but never copy one deck's palette/fonts/motif into another (see the methodology's anti-patterns).

## Output rules

- **HTML-first, always.** One HTML file, no build step. Self-contained is the *default* (fonts via `<link>` with a system fallback) — but **not a cage**. HTML's whole advantage is motion and live rendering, so pull real JS libraries from a CDN whenever they make the point land: `mermaid` for diagrams, `three.js`/WebGL for 3D or generative visuals, `GSAP` for choreographed animation, `d3`/`Chart.js` for live/interactive data, `KaTeX` for math. Most decks won't need any of these — but reach for them freely when the topic benefits. If the deck must run offline (say so at intake), inline/vendor the libs instead of CDN.
- **PPTX only when explicitly asked.** Then rebuild natively (use the `pptx` skill) from the same DESIGN.md tokens — never screenshot the HTML.
- **Where it lands:** one folder per deck. If the user names a location (or you're already working inside a decks library), use it; otherwise default to `./presentations/<deck-slug>/` under the current directory. Create the dir. Put `PRODUCT.md` + `DESIGN.md` beside the HTML.
- **Language:** always ask which language the deck should be in — **never assume or default**. Write all slide content, notes, and copy in that language (design-methodology terms stay as-is).
- **Importance mode:** always ask Quick vs Showcase (see "Importance modes" below) — it decides whether the multi-agent polish pipeline runs.

## Workflow

1. **Intake (ASK, one round).** Always ask — never assume — the **deck language** and the **importance mode** (Quick vs Showcase). Also collect what's missing: topic + source material, audience, duration, venue (projector vs laptop demo), target slide count, brand constraints. If given a document (thesis, doc, outline), read it fully first.
2. **Narrative spine (show, quick approval).** Compress the content into a spine of one-line slide messages phrased as *findings, not chapters* — **as many as the topic and the allotted time need; there is no fixed count.** Rule of thumb ≈ 1–2 min per slide (sparser for a keynote/pitch, denser is fine for a data walkthrough): a 5-min talk ≈ 4–8 slides, 10-min ≈ 8–13, 20-min ≈ 12–22. Let the material and the clock decide. Show the list; fix structure here — it's the cheapest moment.
3. **Write `PRODUCT.md`** from `templates/PRODUCT.template.md`. Includes honest anti-references naming *this topic's* cliché.
4. **Derive the design → write `DESIGN.md`** from `templates/DESIGN.template.md`, following the Bespoke-Design Procedure in `references/design-methodology.md` (§2). Give the system a two-word codename; tell the user the codename + one-line rationale. Do **not** ask permission per token.
5. **Build the HTML** by adapting `references/deck-skeleton.html`: swap the `:root` tokens for your DESIGN.md palette/fonts, pick one archetype (methodology §6) per slide message, draw every chart from **real data arrays**, add speaker notes (`data-notes*`) to every slide.
6. **Self-verify (see checklist below) before showing.**
7. **Polish & QA — Showcase mode only.** Run the multi-agent polish pipeline ("Importance modes" below). Skip entirely in Quick mode.
8. **Deliver + iterate (ASK).** Give the file path and key bindings (← → space, N notes, T theme if present). Ask for content feedback only.
9. **PPTX** — only if requested.

Ask the user at steps 1, 2, 8. Decide everything visual yourself (3–7). Announcing the design codename is not asking permission.

## Importance modes

Ask at intake; it sets how hard step 7 works.

**Quick (low importance)** — internal draft, throwaway, tight deadline. Build + self-verify (step 6) only. **No external design-skill review.** Ship.

**Showcase (high importance)** — keynote, thesis defense, client pitch, anything that matters. After self-verify, run the **multi-agent polish pipeline**:

1. **Spawn a review panel of parallel subagents on the strongest model** (`opus`; optionally also one on `fable` for creative/taste direction). Send them in a single message so they run concurrently. Each gets the deck's absolute path + `PRODUCT.md` + `DESIGN.md`, applies **one lens**, and returns a ranked, deduplicated list of concrete findings (slide/selector + problem + fix), most-severe first — **critique this deck, do not redesign it.** Each reviewer invokes its skill by name (or reads its `SKILL.md` from the installed skills directory):
   - **impeccable** (skill / agent) — UX, visual hierarchy, craft, micro-interactions.
   - **design-taste-frontend** — anti-slop / generic-template detection.
   - **high-end-visual-design** — agency-grade type, spacing, shadow, detail.
   - **redesign-existing-projects** — audit + concrete upgrade opportunities on the built deck.
   - **layers-surface** — surface coherence vs the message (vocabulary, visual, interaction).
   - **methodology-conformance** — a general-purpose reviewer checking against `references/design-methodology.md`: headers-as-findings, one-idea-per-slide, motif at 3 scales, anti-patterns, contrast/a11y, reduced-motion, no invented data.
2. **Synthesize (main thread).** Merge findings, drop duplicates and anything that fights the `DESIGN.md` intent, keep what raises the ceiling. Rank by impact.
3. **Apply** the surviving fixes to the HTML.
4. **Re-verify** (self-verify gate). If the panel flagged structural issues, run **one more round**. Stop when a round returns only nitpicks — loop-until-clean, max ~3 rounds.

Keep the review parallel and on the best model; keep synthesis + editing in the main thread. The design-taste / layers skills must be installed first (see "Polish skills" below) — if any are missing when Showcase runs, install them, then proceed.

## The non-negotiables (full detail in references/design-methodology.md)

- **One dominant idea per slide.** If it needs two, it's two slides.
- **Headers state the finding, not the chapter.** Read all h1/h2 top-to-bottom: they must summarize the whole talk alone. Section number/name lives in the mono eyebrow.
- **Design derived from the topic.** Palette = the colors the subject *is*; type register matches the field; the motif depicts the topic's material or process and appears at three scales (hero / furniture / texture). Never reuse a prior deck's look — one field's signature palette is the next field's cliché.
- **One accent dominates; a second color must carry a stated meaning.** Never equal-weight palettes.
- **Data is scenery.** Charts large and integrated, annotations inside the plot, real numbers, colors read from CSS variables.
- **Motion clarifies or paces — never decorates.** Crossfade + staggered `.rv` rise only; charts may draw-in when the drawing explains a process. Honor `prefers-reduced-motion` in CSS *and* JS.
- **Projector legibility floor:** body ≥18px logical, labels ≥14px, contrast ≥7:1 primary / ≥4.5:1 muted, no info by color alone, tabular-nums for figures.

## Self-verify gate (run before showing the user)

Open in the browser preview and confirm: every slide reachable via keys/click/wheel/hash · progress bar + counter correct · notes panel opens (N) · reduced-motion works (emulate) · no text overflow at 1280×720 **and** 1920×1080 · charts render from data and redraw on resize/theme · headers read as findings · one idea per slide · motif appears at three scales · PRODUCT.md anti-references respected. Fix before delivery.

## Reference files

- `references/design-methodology.md` — full philosophy, the bespoke-design procedure (with worked example), slide archetype catalog, quality bar & anti-patterns. **Read before designing.**
- `references/deck-skeleton.html` — working single-file deck skeleton implementing the technical contract (16:9 stage, nav, progress, counter, speaker-notes drawer, staggered reveal, reduced-motion, theme via CSS variables, sample data-driven SVG chart). **Copy and adapt per deck.**
- `templates/PRODUCT.template.md`, `templates/DESIGN.template.md` — fill-in briefs.

## Polish skills (Showcase mode)

These are **not bundled** with slidesmith — install them once (project- or user-scoped) before the first Showcase run. If any are missing when Showcase starts, install them first, then proceed:

```
npx skills add pbakaus/impeccable        # → impeccable (frontend design/critique skill; also usable as subagent_type: impeccable)
npx skills add Leonxlnx/taste-skill      # → design-taste-frontend, high-end-visual-design, redesign-existing-projects, full-output-enforcement
npx skills add jamiemill/layers-skills   # → layers-surface, layers-orient, …
```

If a lens can't be installed, the panel still runs with whatever's available (methodology-conformance against `references/design-methodology.md` is always possible with a plain subagent).
