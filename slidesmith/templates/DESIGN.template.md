# Design System: <!-- Two-word codename, e.g. "Copper Signal" -->

## Intent
<!-- 2 sentences: the visual arc of the deck, and the line "the interface must
look designed FROM the {subject}, not themed after it." -->

## Color
- Background: <!-- oklch -->        · Raised: <!-- oklch -->
- Primary ink: <!-- oklch -->       · Muted ink: <!-- oklch -->  · Faint: <!-- oklch -->
- {Accent name}: <!-- oklch -->     · {Accent}-bright / -deep: <!-- oklch -->  · -wash: <!-- accent @ 8–10% -->
- {Second color name}: <!-- oklch --> <!-- omit if none; state its meaning -->
- Semantic: --warn / --good <!-- only if failures/successes appear -->
- Hairline: <!-- oklch / alpha -->

<!-- One paragraph assigning MEANING to each color: "X identifies …, Y
identifies …, ink keeps projector legibility." -->

## Typography
- Display: <!-- family -->, weights <!-- … -->, short huge titles only
- Body/data: <!-- family -->, weights <!-- … -->
- Numeric/labels: <!-- mono family -->, only for axes, units, values, eyebrows, tags
- Body never below 18px at 1600×900 logical; technical labels never below 14px.

## Layout
- Fixed 16:9 stage (1600×900 logical) scaled to viewport.
- Optical margins 72–92px.
- One dominant visual thesis per slide.
- Asymmetric compositions; motif elements may bleed to the edge.
- No repeated card grids; grouping via fields, bands, axes, annotations.

## Motif
<!-- Name it. One sentence of meaning. Its three scales — hero / furniture /
texture — each with how it's drawn (CSS/SVG technique). -->

## Motion
- Entrances: opacity + transform, cubic-bezier(.16,1,.3,1).
- <!-- topic-specific reveals: charts via stroke-dash, deposits via clip-path… -->
- Ordinary duration 450–800ms, per-slide orchestration, 80–90ms stagger.
- prefers-reduced-motion disables transforms and progressive draws.

## Components
<!-- 5–8 named components with one-line jobs, e.g.
- plot-stage: large SVG chart with integrated callouts.
- takeaway: closing imperative box on argument slides. -->

## Voice
<!-- Short declarative sentences. Titles expose the result, not the chapter.
Language/terminology rules. -->
