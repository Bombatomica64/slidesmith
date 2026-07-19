# Slidesmith — Design Methodology

Distilled from two exemplars: the "Copper Signal" scientific deck (copper/teal, Fraunces/Space Grotesk/IBM Plex Mono, spinning Cu-disc motif, data-driven SVG charts) and an editorial talk deck (pink/violet, system sans + mono, terminal cards, flow diagrams, speaker-notes drawer). Both are single-file, dark, 16:9, motion-restrained, and feel *authored* because every visual decision traces back to the subject matter.

---

## 1. DESIGN PHILOSOPHY

1. **One dominant idea per slide.** Every slide has exactly one visual thesis. If it needs two, it's two slides. Supporting material (stats, captions, takeaways) orbits the thesis; it never competes.
2. **Headers state the finding, not the chapter.** Never "Results" or "Methodology". Write the claim the audience could repeat afterward. Chapter/section info lives in the mono eyebrow ("02 — Stato dell'arte").
3. **Data is scenery, not attachment.** Charts, terminal cards, micrographs, flow diagrams are large, integrated compositional elements with annotations *inside* the plot. Inline SVG from real data arrays is the default, but **use the medium**: reach for `mermaid` (diagrams), `three.js`/WebGL (3D, generative, spatial topics), `GSAP`/`d3` (choreographed or live-data visuals), `KaTeX` (math) via CDN whenever they make the idea land harder than static SVG would. Never a corner thumbnail, never a decorative sparkline with invented numbers.
4. **The motif is derived from the subject.** It must be something an expert in the topic would *recognize*, not generic geometry.
5. **Typographic hierarchy does the design work.** Three registers on every slide: mono eyebrow (10–12px, letter-spacing .2–.3em, uppercase, accent) → huge display header (clamp ~5–8vw, tracking -0.02/-0.035em, line-height ≤1.05) → muted lede (max-width 32–54ch). The jump is extreme on purpose; middle sizes are rare.
6. **One accent rules; a second accent means something.** Near-black background family, a warm/cool ink pair, ONE dominant accent, at most one semantic counter-color with an assigned meaning. Never equal-weight palettes.
7. **Motion clarifies or paces — never decorates.** Two moves: slide crossfade (~350–450ms) and staggered `.rv` rise (opacity + translateY(10–24px), 500–700ms, `cubic-bezier(.16,1,.3,1)`, 80–90ms steps). Charts may draw in via stroke-dashoffset/clip-path when the drawing explains a process. Everything respects `prefers-reduced-motion`.
8. **Asymmetry over card grids.** Weighted compositions (1.35fr/.9fr), edge bleeds, ghost typography behind content. Group with hairlines, fields, bands, axes — not repeated equal cards.
9. **Projector-grade legibility is a hard floor.** Body ≥18px at 1600×900 logical; technical labels ≥14px (chart labels ≥10–12px mono only inside plots); contrast ≥7:1 body, ≥4.5:1 muted. No information by color alone.
10. **Restraint in chrome.** 3–4px progress bar, mono HUD (title left, `01 / 12` counter + hint right), invisible click zones — faintest ink tier, never competing with content.
11. **Voice is declarative and compressed.** Short sentences. `em`/`b` inside headers highlight the load-bearing word in accent. Takeaway boxes end argument slides with one imperative sentence.
12. **Texture earns its place.** Subtle layers (SVG grain at 4–5%, faint 72px grid, one radial glow) make it material — each must relate to the motif and never reduce text contrast.

### Adjacent inspiration — steal craft, not format

Pull the *craft ceiling* from the best of the web: artistic landing pages, editorial/print layout, motion design, and data-viz. That's where type pairing, committed color, confident whitespace, WebGL/canvas heroes, and micro-interaction polish live — borrow all of it freely for hero slides, section breaks, and data moments.

But a deck and a landing page have opposite jobs, so **reject the landing-page *format***: scroll-jacking, marketing IA (feature-card walls, testimonials, pricing, conversion CTAs), above-the-fold density, long copy, and hero animations that outlast the sentence the speaker is on. Importing those is how a deck slides back into the generic template look — and starts competing with the presenter instead of backing them.

**Litmus test:** borrow anything that raises the craft ceiling; drop anything that assumes a *reader instead of a listener*, or a *screen instead of a room* (self-paced, projector distance, ~3 s per glance, one idea per slide, the speaker carries the words).

---

## 2. THE BESPOKE-DESIGN PROCEDURE

Run this *before* writing HTML. Output = the DESIGN.md tokens.

### Step A — Extract 3 topic anchors
Name: (1) a **material or concept** of the topic (copper, code, cells, cashflow, vineyards); (2) the **native diagram** of the field (voltammogram, terminal, org chart, timeline, map); (3) the **transformation** the talk narrates (rough→smooth, chat→colleague, before→after). These drive palette, components, and motif respectively.

### Step B — Palette (decision rules)
- **Dark vs light:** dark by default for projected talks, demos, science, tech, anything with charts/glow. Light only for print-like registers (legal, academic paper in a bright room, luxury print) or on request. If unsure, build dark and optionally ship a light alternate theme.
- **Background:** never pure black. Tint near-black *toward the topic* (warm brown-black for copper; violet-black for an AI talk). L≈0.13–0.16 oklch, chroma 0.01–0.02, hue from the accent's neighbor/complement. Add a raised tier (~+0.04 L).
- **Accent:** the color the topic *is*. oklch L 0.6–0.78, chroma 0.12–0.15 so it reads on dark. Derive `-bright`, `-deep`/`-dim`, and `-wash` (8–10% alpha).
- **Second color:** only if the content has a real dichotomy. Assign the meaning in DESIGN.md in one sentence. Add semantic `--warn`/`--good` only if failures/successes appear.
- **Ink:** tint white toward the accent's warmth. Two muted tiers (`--muted`, `--faint`) + `--line` hairline at 11–16% ink alpha.

### Step C — Type pairing (decision rules)
- **Display face carries personality; pick by register:** scientific/heritage/craft → high-contrast serif with optical sizing (Fraunces) or condensed grotesque (Barlow Condensed) for engineering density; product/startup/internal → geometric or system sans 700–800 (Space Grotesk, or `system-ui` when the topic *is* "the tools you already have"); editorial/culture → serif display + sans body.
- **Body:** always a workhorse sans (Manrope, Space Grotesk, system-ui). Never the display face below ~18px.
- **Mono is mandatory:** IBM Plex Mono / ui-monospace, reserved for eyebrows, HUD, axes, units, values, code, tags. Mono-uppercase-tracked is the signature "instrument label" register.
- Max 3 families. Italic of the display face is the emphasis voice inside headers.

### Step D — Invent the motif (rules)
ONE drawable idea, stated in a sentence, appearing at three scales: **hero** (title-slide centerpiece), **furniture** (recurring micro-element — e.g. the kicker dot as a radial-gradient "ion"; a `◆` prefix; a plot-grid backdrop), **texture** (environmental layer — grain, graph-paper lines, glow). Rules: depict the topic's material/process, drawable in pure CSS/SVG (no stock images), never an accent stripe/underline/abstract blob. Test: if the motif could move to any other deck unchanged, it's not a motif.

### Step E — Worked example
**Brief:** deck for a fermentation-tech startup pitching yeast-based protein to food-industry investors; 10 min; confident but scientific.
- **Anchors:** material = yeast culture/broth; diagram = growth curve (lag/log/stationary); transformation = sugar→protein, batch→continuous.
- **Palette (dark):** bg `oklch(0.14 0.015 110)`; raised `oklch(0.18 0.016 110)`; ink `oklch(0.93 0.02 95)`; accent amber-gold `oklch(0.75 0.14 85)` (broth/product); second culture-green `oklch(0.68 0.13 150)` = the living process; hairline 12% ink.
- **Type:** Fraunces 500–600 (optical sizing) display; Manrope body; IBM Plex Mono for CFU/pH/yield.
- **Motif "the growth curve":** hero = large gold sigmoid drawn across the title with an animated inflection dot; furniture = kicker dot as a budding-cell pair (two overlapping radial circles); texture = faint field of blurred cells at 4%. Progress bar = the curve's gold gradient.
- **One-line for DESIGN.md:** *"Gold identifies product and results; green identifies the living process; every curve in the deck is a growth curve."*

---

## 3. SLIDE ARCHETYPES

| # | Archetype | Structure | Use when |
|---|-----------|-----------|----------|
| 1 | **Title / hero** | Asymmetric grid (1.35fr/.9fr): eyebrow + h1 with accent `em` + lede + mono byline ‖ hero-scale motif | Slide 1 only. Motif's biggest appearance. |
| 2 | **Statement + lede (+ takeaway)** | Eyebrow → huge h2 (claim) → muted lede ≤32em → optional takeaway box | Pillar/thesis slide; when the sentence IS the content. Default. |
| 3 | **Two-column split** | h2 + prose ‖ one large artifact (terminal card, specimen, code, image) | Claim + evidence side by side. Artifact gets shadow + raised bg. |
| 4 | **Stat callouts row** | 2–4 `.stat` cells, hairline-separated: huge number + mono unit + mono uppercase label | 2–4 numbers that ARE the finding. Never >4; never invented. |
| 5 | **Data-chart slide** | Eyebrow + h2 stating what the chart proves → full-width SVG with in-plot annotations → figure callouts or takeaway | The finding is a curve/relationship. Annotate peak/onset IN the chart. |
| 6 | **Before / after** | `ba-row`s: bad value (warn) ← arrow → good value (good), then a bold `punchline` | Quantified improvement; incident→fix; old vs new. |
| 7 | **Flow / pipeline** | Horizontal nodes + mono arrows; state-colored nodes (drop=warn, fix=good) + storyline | A process, causal chain, or where something breaks. |
| 8 | **Numbered rows / list** | `.rows`: italic-display index or mono name ‖ bold term + muted description, hairline-separated | Taxonomies, 3–5 families/options/tools. Replaces the card grid. |
| 9 | **Comparison grid / matrix** | Compact grid of cells with opacity-fill intensity, mono row/col labels | Experimental matrices, coverage maps, option × criteria. Data-dense only. |
| 10 | **Quote / punchline** | One centered display sentence (~6.5vw), accent `em` on the pivot word | Rhetorical peak; act transitions. |
| 11 | **Findings / conclusions** | `.finding` rows: mono uppercase tag ‖ one-sentence result, accent-highlighted values | Penultimate "what we proved" recap. |
| 12 | **Closing** | Giant two-line close (2nd line muted), mono signature with accent separators | Last slide. End on the ask/the memory, never "Thank you" alone. |

Sequencing: alternate dense (4,5,7,9) and sparse (2,10); never two dense back-to-back; open every act with 2 or 10.

---

## 4. QUALITY BAR & ANTI-PATTERNS

**Always**
- Derive palette + type + motif from the topic BEFORE writing HTML; give the system a codename; state each color's meaning in one sentence.
- Headers = findings; the h1/h2 sequence summarizes the whole talk on its own.
- Real data in charts (JS arrays), annotations inside the plot, axis labels in mono, colors from CSS variables.
- Speaker notes on every slide (`data-notes*`) with timing; `aria-label` on sections; `role="img"` + aria-label on meaningful SVG/cards.
- Body ≥18px logical, labels ≥14px, contrast ≥4.5:1 muted / ≥7:1 primary; tabular-nums for figures; `text-wrap:balance` on headers.
- `prefers-reduced-motion` fully honored (CSS *and* JS draws); keyboard-usable.
- One HTML file, no build step. Self-contained by default, but CDN libraries (`mermaid`, `three.js`, `GSAP`, `d3`, `Chart.js`, `KaTeX`…) are welcome when they serve the content — inline/vendor them only if the deck must run offline. Reach for animation and interactivity freely; that's why it's HTML and not a PDF.

**Never**
- Reuse a previous deck's palette/fonts/motif "because it worked" — one field's signature is the next field's cliché.
- Generic template look: symmetric 3×2 card grids, equal-weight palettes, icon+title+blurb triplets, accent stripes/underlines as the only identity.
- Decorative metrics; charts with invented shapes; sparklines as ornament.
- Tiny fonts, walls of bullets, paragraph-length slide text, chapter-name headers.
- Motion for its own sake: gratuitous parallax, bounces, per-letter animation, slide *entrance* reveals >800ms, anything that doesn't clarify or pace. (Purposeful content animation — an animated diagram building, a WebGL scene that IS the point, a data series drawing in — is encouraged; this ban is about decorative chrome, not substance.)
- Meaningless technical ornament (random crosshairs, fake HUD numbers, unrelated circuit lines) and stock imagery.
- >2 chromatic accents (+semantic warn/good); >3 type families; display face at body sizes.
- PPTX export unrequested; screenshot-based PPTX ever.
