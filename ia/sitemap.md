# Sitemap

Four sections, in this order: **Entities · Screens · Navigation · Traceability**.
Job numbers refer to `people/jtbd.md`.

---

## Entities

| Entity | Fields and parts it contains | Which job produces it (`jtbd.md` reference) | Related to |
|---|---|---|---|
| Person | name, title, one-sentence summary, skills, country, work format, languages, past experience tied to the role | 1, S1 | Cases, Contact |
| Case | outcome sentence, client, product type, role, period, status, link to the live result | main, 1, 2 | Person, Decisions |
| Decision | the decision as a heading, why, what was rejected, what changed | 2 | Case, Evidence |
| Evidence | research, diagram, wireframe, before/after, measurement; source and date | 3, E1 | Decision |
| Difficulty | what went wrong or resisted, how it was resolved | 3 | Case |
| AI note | where AI helped, what was decided by hand | E1 | Case |
| Contact | email, LinkedIn | 5 | Person |

### Questionable

- Client quote: `[?]` assumed as evidence for LM; the owner is arranging it. Becomes a kind of Evidence once it exists.
- Smaller graphic works (logos, certificates, workbooks): no job claims them yet; the brief leaves them out of launch.

---

## Screens

`[P]` the primary persona needs it, `[S]` secondary.

```
Home (main job, 1, 5, S1)                                   [P]
├── Case: LM Accounting Services (main job, 2, 3, E1)       [P]
├── Case: This portfolio (main job, 2, 3, E1)               [P]
└── About (1, S1)                                           [S]
```

- **One case template, many cases.** A new case adds a page, not a new kind of screen.
- **Not screens:** opened evidence is a state of a case; page not found is an error state of the site;
  contacts are a part of every screen.
- **About exists** because the CV is not on the site: this is where background, education and languages live.
