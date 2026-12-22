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
- Smaller graphic works (RISO, Gryga): cut by the owner on 2026-12-22; no job claims them.

---

## Screens

`[P]` the primary persona needs it, `[S]` secondary.

```
Home (main job, 1, 5, S1)                                   [P]
├── Case: LM Accounting Services (main job, 2, 3, E1)       [P]
└── Case: This portfolio (main job, 2, 3, E1)               [P]
```

Parts of Home, in order: who she is · Work · About · Contact.

- **One case template, many cases.** A new case adds a page, not a new kind of screen.
- **About is a part of Home, not a screen.** A recruiter arrives with the CV already read, so a page that
  repeats it has no job. It can grow into a page when there is enough to say.
- **Not screens:** opened evidence is a state of a case; page not found is an error state of the site;
  contacts are a part of every screen.

---

## Navigation

**Global navigation, 3 items.**

| Item | Job cluster it opens | Why it earns a global slot |
|---|---|---|
| Work | main job, 2, 3 | the reason the Scanner came |
| About | 1, S1 | background for someone who was given the link without a CV |
| Contact | 5 | reachable at the moment of deciding, from any page |

All three lead to parts of Home. From a case they return to Home at that part.

**Tap-depth budget**

| Path | Taps | Within budget? |
|---|---|---|
| Home → Case: decisions visible while scrolling | 1 | yes |
| Home → Case → opened evidence | 2 | yes |
| any page → Contact | 1 | yes |

**Trade-off, if over budget:** none, the deepest path is 2 of 3.

**Levels**

| Level | Screens | Why here |
|---|---|---|
| Global, always visible | Work, About, Contact | three jobs that can start anywhere |
| Contextual, inside a flow | cases from Work; the other case at the end of a case | needed only while looking at work |
| Deep, rare actions | opened evidence, live site, source documents | the Checker looks for them, the Scanner should not trip over them |

---

## Traceability

| Job \ Screen | Home | Case: LM Accounting Services | Case: This portfolio |
|---|---|---|---|
| Main: does she think the way we need | ✓ | ✓ | ✓ |
| 1: match at a glance | ✓ | | |
| 2: decisions without reading | | ✓ | ✓ |
| 3: what stands behind it, what was hers | | ✓ | ✓ |
| 4: judge it on the spot, on a phone | ✓ | ✓ | ✓ |
| 5: reach her | ✓ | ✓ | ✓ |
| E1: really her work | | | ✓ |
| S1: bring strong people | | | |

**ORPHAN SCREENS:** none. Each column closes at least five jobs.

**ORPHAN JOBS**

| Job | Where is the person supposed to do this? | Resolution |
|---|---|---|
| S1: bring strong people | nowhere yet: nothing on the site is made for forwarding | see critique, defect 3 |
