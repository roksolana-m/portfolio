# Decisions

The project's decision log. Every human gate answer, every "keep it", every spec contradiction
resolved under constitution rule 12, and every change request lands here as one entry.

**Append-only.** Newest entry at the bottom. Nothing is edited after the fact and nothing is
deleted — a decision that was later reversed stays, and the reversal is a new entry that names
it. The log is the project's memory of *why*; rewriting it is how a repo starts lying about
itself.

**Written by** any `/dsf:*` command at its gates, and by the rule-12 guard whenever a request
contradicts something written. **Read by** `/dsf:status` (what has been decided so far) and
`/dsf:change` (whether this request has already been settled once).

## Entry format

One heading plus four fields per entry, nothing else:

```md
## YYYY-MM-DD · <trigger>

**Decided:** what was decided — the human's own words, verbatim, wherever they said it.
**Contradicts:** `file:line` + the line quoted — or `nothing`.
**Option:** spec-update | exception | withdrawn | n/a
**Propagated:** every file touched as a result — or `none`.
```

- **trigger** is one of: `gate` (a mandatory gate answer), `keep-it` (an experiment promoted to
  a rule), `contradiction` (the rule-12 guard fired), `change-request` (`/dsf:change`).
- **Option** is `n/a` for a plain gate answer that contradicted nothing.
- **Verbatim matters.** "Warmer, less corporate — like the second one" is a decision. "The human
  approved the palette direction" is a summary of one, and summaries are what drift is made of.
- Keep an entry to five lines. If the reasoning needs more, it belongs in the artifact; link it.

---

## 2026-12-22 · gate

**Decided:** toolbox and hosting: "1. ставимо, немаю 2. ще не знаю, чи можна це вирішити наступним кроком 3. публічний, немаає файлів нда". Install Playwright and impeccable, no Refero; icon set deferred to phase 5; public GitHub repo with Pages.
**Contradicts:** nothing
**Option:** n/a
**Propagated:** `.design/memory/toolbox.md`, `CLAUDE.md`, `README.md`, `index.html`, `.mcp.json`, `.claude/settings.json`

## 2026-12-22 · gate

**Decided:** phase 0 sign-off: "фаза 0 готова"
**Contradicts:** nothing
**Option:** n/a
**Propagated:** `.design/checklists/results/phase-0.md`, `index.html`, tag `phase-0-init`

## 2026-12-22 · gate

**Decided:** brief approval: "ок, додай що сайт має чіпляти в перші 30секунд. потрібно беде додати багато діаграм і досліджень, анімованих"
**Contradicts:** nothing
**Option:** n/a
**Propagated:** `CLAUDE.md`, `README.md`, `index.html`

## 2026-12-22 · gate

**Decided:** phase 1 sign-off: "ок", in reply to the brief and the stated next steps (write it, scaffold, close phase 1, start research)
**Contradicts:** nothing
**Option:** n/a
**Propagated:** `.design/checklists/results/phase-1.md`, `index.html`, tag `phase-1-brief`

## 2026-12-22 · gate

**Decided:** competitor set: "ок, junior-портфоліо знайди сам". Hard: Lola Jiang, David Bornfriend, 2–3 junior portfolios to be found by the agent. Soft: LinkedIn, Behance, Notion portfolios. Aspirational: Adham Dannaway, Simon Pan, Rauno Freiberg.
**Contradicts:** nothing
**Option:** n/a
**Propagated:** `.design/progress/phase-2.md`

## 2026-12-22 · gate

**Decided:** competitor set completed: "ок". Added Matt Fredette, Juliann Mapletoft, Shelby Kho; Simon Pan (site down) replaced by Chofi Chang.
**Contradicts:** nothing
**Option:** n/a
**Propagated:** `research/research.md` (when assembled)

## 2026-12-22 · contradiction

**Decided:** explanatory motion only: "приймаю, мені теж не подобається коли сайт важкий"
**Contradicts:** `CLAUDE.md` Brief, "many diagrams and research visuals, animated". The UXfolio 2026 survey reports 35% of reviewers stop at heavy animation: https://blog.uxfol.io/how-hiring-managers-review-ux-portfolios/
**Option:** spec-update
**Propagated:** `CLAUDE.md`

## 2026-12-22 · gate

**Decided:** benchmark dimension, how quickly the reasoning is visible to someone who only scrolls: "погоджую тему, про рішення в LM напишу пізніше"
**Contradicts:** nothing
**Option:** n/a
**Propagated:** `research/research.md`, `index.html`

## 2026-12-22 · gate

**Decided:** case pattern: "обираю шари, погоджую". Layers, with one or two reader-driven diagrams per case; step cards as the fallback.
**Contradicts:** nothing
**Option:** n/a
**Propagated:** `research/research.md`, `CLAUDE.md`

## 2026-12-22 · gate

**Decided:** personas confirmed, Scanner primary, Messenger and Checker secondary; vacancies to be collected by the agent: "ок, вакансії підбери сам"
**Contradicts:** nothing
**Option:** n/a
**Propagated:** `people/personas.md`

## 2026-12-22 · gate

**Decided:** MVP core, decisions without reading, match at a glance, what stands behind it and what was hers. Cut: intro animation, skill bars, blog, contact form, case filter and search, playful widgets. "погоджую, завершуй фазу 2 і переходь до структури"
**Contradicts:** nothing
**Option:** n/a
**Propagated:** `people/jtbd.md`, `CLAUDE.md`

## 2026-12-22 · gate

**Decided:** phase 2 sign-off: "погоджую, завершуй фазу 2 і переходь до структури"
**Contradicts:** nothing
**Option:** n/a
**Propagated:** `.design/checklists/results/phase-2.md`, `index.html`, tag `phase-2-discover`

## 2026-12-22 · change-request

**Decided:** country only, no city on the site: "місто не пишу, лише країна"
**Contradicts:** `people/jtbd.md`, matrix row 1: "first screen with title, skills, city, work format"
**Option:** spec-update
**Propagated:** `people/jtbd.md`, `people/personas.md`, `people/personas.html`, `ia/sitemap.md`

## 2026-12-22 · gate

**Decided:** sitemap, Home and two cases, About as a part of Home, RISO and Gryga left out: "Екрани погоджую, про мене варіант б, рісо і грига - без них"
**Contradicts:** nothing
**Option:** n/a
**Propagated:** `ia/sitemap.md`
