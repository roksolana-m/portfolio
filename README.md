# Roksolana Mysan · portfolio

The portfolio site of a UI/UX designer: real projects that show thinking, consistency and the
ability to take work from brief to live site. Made for recruiters and hiring managers.

**Current phase:** 3 · Structure

This repo **is** the design file. Research, structure, screens, copy, visual language, the
design system and the handoff all live here as files. No Figma required.

**→ [Open the pipeline page](https://roksolana-m.github.io/portfolio/)** ([local file](./index.html)) — this is your home: current phase, every
step, the success criteria, and links to every viewable page.

Built with [design-spec-framework](https://github.com/denysosadchyi/design-spec-framework) —
spec-driven development for product design. Work is driven by `/dsf:*` commands in Claude
Code; the rules live in `.design/memory/constitution.md`.

---

## Brief

<!-- phase 1 -->
A web portfolio, desktop first with a full mobile version, in English. It has to hook within 30
seconds, then prove the thinking with research and animated diagrams. Launch: two cases, LM
Accounting Services and this portfolio, by 2027-01-31. It is not a site for finding freelance
clients. Full brief, success criteria and open `[?]` questions → `CLAUDE.md`

## Research

<!-- phase 2 · competitors, benchmark, patterns -->
Eleven portfolios and platforms compared and measured, five benchmarks scored on how visible the
reasoning is. The decision: cases are built in layers → [research page](research/research.html),
source in `research/research.md`, captures in `research/screens/`

## People

<!-- phase 2 · personas and jobs -->
Three readers of a portfolio, split by what they do with it: the Scanner (primary), the Messenger and
the Checker. Eight jobs, a coverage matrix and the three the first version stands on →
[people page](people/personas.html), sources in `people/personas.md` and `people/jtbd.md`

## Structure

<!-- phase 3 · sitemap, navigation, flows -->
`[?]` → `ia/ia.html`

## Wireframes

<!-- phase 4 · grey screens with all states -->
`[?]` → `wireframes/index.html`

## Voice

<!-- phase 5 · voice principles and the copy source of truth -->
`[?]` → `voice/voice.html`, `voice/microcopy.md`

## Concept

<!-- phase 5 · chosen visual direction -->
`[?]` → `concept/directions.html`, `concept/concept.html`

## UI

<!-- phase 6 · token audit, tokens, components, kit showcase -->
`[?]` → `ui/kit.html`, `ui/tokens-audit.md`

## Design system

<!-- phase 7 · the system as a product, with live docs -->
`[?]` → `design-system/docs/index.html`

## Responsive

<!-- phase 8 · behavior-based breakpoints, adaptive shell and components, split-view -->
`[?]` → `responsive/width-audit.html`

## Motion

<!-- phase 9 · motion tokens, the three jobs, reduced-motion -->
`[?]` → `animations/motion-inventory.html`

## Handoff

<!-- phase 10 · spec, map, a11y, release -->
`[?]` → `handoff/index.html`

---

## Repo map

| Path | What lives there |
|---|---|
| `.design/` | Constitution, phase table, toolbox, fallback prompts, artifact templates, phase checklists, `checklists/results/` (the `/dsf:check` verdicts), `progress/` (the append-only step ledgers), decision log |
| `.claude/commands/dsf/` | The `/dsf:*` commands |
| `CLAUDE.md` | Agent context — brief plus a block per phase |
| `index.html` | The project's home page — phases, artifacts, links, status |
| `research/` · `people/` | Phase 2 |
| `ia/` | Phase 3 |
| `wireframes/` | Phase 4 — the screens, layered by every later phase |
| `voice/` · `concept/` | Phase 5 |
| `ui/` · `design-system/` · `visuals/` | Phases 6–7 |
| `responsive/` | Phase 8 |
| `animations/` | Phase 9 |
| `handoff/` | Phase 10 |
