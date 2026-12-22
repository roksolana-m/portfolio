# Research

Four sections, nothing else: **COMPETITORS · BENCHMARK · PATTERNS · CONCLUSIONS**.
Every factual claim carries a link or a screenshot path. No source: `[?] unverified` plus the hypothesis.

**How it was measured.** Collected 2026-12-22 with Playwright, one run per page, headless Chrome at
1440×900 and an iPhone 13 profile. "Readable at N s" is the first check (1, 2, 3, 5 or 8 s) where the
first-screen text is visible. One run on one connection is an indication, not a benchmark.

**The hiring survey** cited below is [UXfolio, State of UX Portfolios 2026](https://blog.uxfol.io/how-hiring-managers-review-ux-portfolios/): 100+ hiring
decision-makers and 8 interviews. UXfolio sells portfolio software, so its numbers may lean its way.

---

## COMPETITORS

### Hard — same product, same audience, same market

| Product | Why it belongs here | What specifically to learn from it |
|---|---|---|
| [Lola Jiang](https://lolajiang.com/index.html) | product designer's portfolio, liked by the owner | how a case is told through challenges |
| [David Bornfriend](https://davidbornfriend.com) | designer's portfolio, liked by the owner | restraint, and what an entrance animation costs |
| [Matt Fredette](https://www.mattfredette.com/) | came to design from another field, [Designlab graduate list](https://designlab.com/blog/10-ux-ui-design-portfolios) | how past experience becomes the opening line |
| [Juliann Mapletoft](https://www.juliannmapletoft.com/) | early-career portfolio, same list | work visible on the first screen |
| [Shelby Kho](https://shelbykho.com/) | early-career portfolio, same list | how character and diagrams carry a case |

### Soft — different product, same underlying job

| Product | Why it belongs here | What specifically to learn from it |
|---|---|---|
| LinkedIn | where a recruiter checks a person first `[?] unverified` | what is visible without an account |
| Behance | the default place for design work without a site | why reviewers distrust it for UX |
| Notion portfolio | the fastest way to publish cases | what simplicity wins and loses |

### Aspirational — international benchmarks in the category

| Product | Why it belongs here | What specifically to learn from it |
|---|---|---|
| [Adham Dannaway](https://www.adhamdannaway.com) | liked by the owner | two roles explained by one image |
| [Rauno Freiberg](https://rauno.me) | craft shown through motion | short, single-purpose interaction demos |
| [Chofi Chang](https://chofichang.com/) | senior designer, replaces Simon Pan (site down 2026-12-22) | headings that state the decision |

### Comparison matrix

"Monetization" for a portfolio means what the visitor is asked to do.

| Product | Audience | Product core | Key mechanic | Trust | Monetization | Source |
|---|---|---|---|---|---|---|
| Lola Jiang | senior product roles | 4 cases, 3 behind a password | long case split by challenges, side index | named products, numbers on cards | email, LinkedIn, paid coaching | `screens/lola-jiang-home.jpg`, `screens/lola-jiang-case.jpg` |
| David Bornfriend | consumer and B2B product teams | one-page profile; no case text found on the home page | large type, slow reveal | Apple Pay named as current work | email, resume | `screens/david-bornfriend-home.jpg` |
| Matt Fredette | teams hiring web and UX designers | 4 cases | statement headings, prototype link | role, duration, interviews in the case | resume, LinkedIn | `screens/matt-fredette-home.jpg`, `screens/matt-fredette-case.jpg` |
| Juliann Mapletoft | UI/UX hiring | 4 cases | process told by course stages | timeline, tools, role up front | "Let's connect" | `screens/juliann-mapletoft-home.jpg`, `screens/juliann-mapletoft-case.jpg` |
| Shelby Kho | product design roles in the US | 3 featured cases in a drawn desk | interactive scene, step diagram in the case | interview counts, design awards | contact, "open to design roles" | `screens/shelby-kho-home.jpg`, `screens/shelby-kho-case-mid.jpg` |
| LinkedIn | recruiters | CV as a profile | `access restricted`: sign-up wall without an account | `access restricted` | `access restricted` | [profile URL redirected to sign-up](https://www.linkedin.com/in/juliannmapletoft) |
| Behance | visual designers | gallery of long images | `[no screenshot]`: automated access refused | weak for UX: [reviewers want explained thinking](https://blog.uxfol.io/ux-case-studies) | `[?] unverified` | article link |
| Notion portfolio | designers who need speed | template pages | documents and cards | template look; [seen as less polished](https://uxplanet.org/tionhow-to-choose-the-best-portfolio-platform-415e674abbd4) | links and email | `screens/notion-templates.jpg` |
| Adham Dannaway | product and front-end teams | cases, blog, book | split portrait: designer and coder | dated work, published book | contact page | `screens/adham-dannaway-home.jpg`, `screens/adham-dannaway-case.jpg` |
| Rauno Freiberg | people who value craft | library of small demos | horizontal canvas, 68 videos on the craft page | Vercel named | email, course | `screens/rauno-freiberg-home.jpg`, `screens/rauno-freiberg-craft.jpg` |
| Chofi Chang | product teams | 6 selected works plus playground | headings state the decision | role, scope, problem list before the redesign | "Get in touch", open to work | `screens/chofi-chang-home.jpg`, `screens/chofi-chang-case.jpg` |

### First screen, measured

| Product | Readable at | Data, 8 s | On a phone |
|---|---|---|---|
| Matt Fredette | 1 s | 4.2 MB | fits |
| Juliann Mapletoft | 1 s | 3.2 MB | fits |
| Lola Jiang | 1 s | 5.2 MB | desktop layout shrunk to 980 px, text too small to read |
| Rauno Freiberg | 2 s | 1.2 MB | fits; horizontal canvas |
| Adham Dannaway | intro 5 s | 1.4 MB | fits, work on the first screen |
| Shelby Kho | name 1 s, scene 5 s | 3.5 MB | asks to switch to a bigger screen first |
| David Bornfriend | 5 s | 0.1 MB | fits; text still blurred at 5 s |
| Chofi Chang | 5 s | 2.2 MB | fits |

Phone evidence: `screens/<name>-mobile.jpg`.

### Case pages, measured

| Case | Words | Page height at 1440 | Headings |
|---|---|---|---|
| [Lola Jiang, Teambition](https://lolajiang.com/teambition.html) | 1469 | 16 672 px | mixed: "How to Convince CEO" |
| [Matt Fredette, Anchor](https://www.mattfredette.com/anchor) | 1405 | 16 075 px | statements: "Turning Pain Points into Features" |
| [Juliann Mapletoft, Cooklet](https://www.juliannmapletoft.com/cooklet) | 1295 | 15 890 px | stages: "Empathize", "Define", "Ideate" |
| [Shelby Kho, MoneyTank](https://shelbykho.com/moneytank) | 1356 | 15 910 px | questions: "Why a Fish Tank?" |
| [Adham Dannaway, design system](https://www.adhamdannaway.com/portfolio/creating-a-lean-design-system) | 1479 | 14 669 px | statements: "Use it or lose it" |
| [Chofi Chang, ADDX](https://www.chofichang.com/addx) | 587 | 11 947 px | decisions: "Show enough before sign-up" |

**Three shared market patterns**

1. The first screen says who the person is in one or two sentences. Evidence: `screens/matt-fredette-home.jpg`, `screens/chofi-chang-home.jpg`
2. A case opens with role and timeline facts. Evidence: `screens/matt-fredette-case.jpg`, `screens/juliann-mapletoft-case.jpg`, `screens/shelby-kho-case.jpg`
3. Cases are long: five of six run 1295–1479 words and about 15–17 thousand pixels. Evidence: the table above

**Three real differences**

1. Headings: course stages (Juliann Mapletoft) against decisions (Chofi Chang). Evidence: the table above
2. First screen: readable at once (Matt Fredette) against revealed over 5 s (David Bornfriend, Chofi Chang). Evidence: the table above
3. Phone: designed for it (Adham Dannaway) against not adapted (Lola Jiang) or discouraged (Shelby Kho). Evidence: `screens/adham-dannaway-mobile.jpg`, `screens/lola-jiang-mobile.jpg`, `screens/shelby-kho-mobile.jpg`

**Three open questions** only the product owner can answer:

1. `[?]` Which decisions in LM Accounting changed the result, and what was rejected?
2. `[?]` Is there evidence of an outcome for LM besides Lighthouse: enquiries, a client quote?
3. `[?]` How prominent should the previous career be: the opening line or the About page?

---

## BENCHMARK

**Dimension:** how quickly the reasoning is visible to someone who only scrolls. After a first pass,
can they say what was decided, why, and what changed?

**Why this one (evidence from the matrix):** 64% of surveyed reviewers call a clear explanation of
thinking, decisions and iterations the mark of a strong case, and 65% give a portfolio under four
minutes at first ([UXfolio 2026](https://blog.uxfol.io/how-hiring-managers-review-ux-portfolios/)).
Five of the six cases measured above run 1295–1479 words, so the reasoning is there but slow to reach.

### Criteria — 7, each scored 1–5

| # | Criterion | What a 1 looks like | What a 5 looks like |
|---|---|---|---|
| 1 | Outcome on the first screen | only a topic or product name | a sentence says what changed and for whom |
| 2 | Headings alone tell the story | nouns or stage names | every heading is a decision or a finding |
| 3 | Evidence sits next to the claim | text only | each claim has a visual directly beside it |
| 4 | Rejected options are visible | only the final answer | alternatives named, with the reason for rejecting |
| 5 | The reason has a source | "we decided" | a test, number or user need is linked to the decision |
| 6 | Length of the whole page | over 5000 words | under 700 words |
| 7 | Motion explains and obeys the reader | content waits for an animation | the reader drives it; 3 means no motion |

### Scoring — 5 products, 4 from outside the category

Scored by the agent from the captured pages; a judgement against the criteria, not a user test.

| Product | Category | 1 | 2 | 3 | 4 | 5 | 6 | 7 | Total | Source |
|---|---|---|---|---|---|---|---|---|---|---|
| [GOV.UK Design System, Radios](https://design-system.service.gov.uk/components/radios/) | public-service documentation | 3 | 4 | 5 | 4 | 5 | 3 | 3 | **27** | `screens/bench-govuk.jpg`, `screens/bench-govuk-mid.jpg` |
| [Chofi Chang, ADDX](https://www.chofichang.com/addx) | portfolio | 4 | 5 | 4 | 3 | 3 | 5 | 2 | **26** | `screens/chofi-chang-case.jpg`, `screens/chofi-chang-case-mid.jpg` |
| [Red Blob Games, A*](https://www.redblobgames.com/pathfinding/a-star/introduction.html) | interactive tutorial | 4 | 2 | 5 | 4 | 3 | 2 | 5 | **25** | `screens/bench-red-blob.jpg`, `screens/bench-red-blob-mid.jpg` |
| [Stripe, payments APIs: the first 10 years](https://stripe.com/blog/payment-api-design) | engineering blog | 2 | 2 | 4 | 5 | 4 | 1 | 3 | **21** | `screens/bench-stripe.jpg`, `screens/bench-stripe-mid.jpg` |
| [Bartosz Ciechanowski, Mechanical Watch](https://ciechanow.ski/mechanical-watch/) | visual explainer | 3 | 1 | 5 | 1 | 3 | 1 | 5 | **19** | `screens/bench-ciechanowski.jpg`, `screens/bench-ciechanowski-mid.jpg` |

What the scores stand on: GOV.UK has a "When not to use this component" section and cites its own user
testing. Chofi Chang's case is 587 words, but a block was still empty 1.5 s after scrolling to it.
Red Blob lets the reader move the start and end points. Stripe walks through the abstractions it
outgrew, in 5552 words. Ciechanowski's diagrams have sliders, across 8116 words.

**Three mechanics worth carrying into the MVP:**

1. **Decision block:** the heading is the decision; under it why, what was rejected, what changed.
   From GOV.UK and Stripe, because it puts the reasoning where a scroller looks.
2. **Diagram the reader drives:** a before/after slider or a step control, complete and readable
   without touching it. From Red Blob and Ciechanowski, because motion then explains and never blocks.
3. **Outcome first, short body:** one sentence on what changed, then under about 700 words. From Chofi
   Chang, because first looks are short.

**One that will not work here:** the long continuous explainer (Ciechanowski, 8116 words). It
rewards a reader who came to learn; a reviewer came to decide.

---

## PATTERNS

**The key interaction problem, in one sentence:** a reviewer with a few minutes has to grasp the
decisions without reading, and a reader who stays has to be able to check them.

| # | Pattern | How it works | Where it is used in the wild | When it fits | When it breaks |
|---|---|---|---|---|---|
| 1 | Layers | outcome and key decisions on top, evidence opens on demand | [GOV.UK Design System](https://design-system.service.gov.uk/components/radios/): guidance first, detail below | mixed readers: scanners and checkers | evidence hidden so deep that nobody notices it |
| 2 | Scroll story | scenes change as the page scrolls | [The Pudding](https://pudding.cool/2017/03/film-dialogue/): the chart stays while text moves | one linear story with strong data | heavy pages, phones, readers who jump around |
| 3 | Interactive model | the reader changes inputs and sees the result | [Red Blob Games](https://www.redblobgames.com/pathfinding/a-star/introduction.html) | a decision with clear variables | decisions about tone, trust or priorities |
| 4 | Step cards | one screen, one thought, move forward | [Shelby Kho](https://shelbykho.com/moneytank): stepped "From principle to screen", `screens/shelby-kho-case-mid.jpg` | phones, short sequences | comparing things or seeing the whole |
| 5 | Question index | the reader picks a question and gets answers from every case | searchable help centres `[?] unverified` as a portfolio pattern | many cases, interviews | two cases: too little to search |

- **Chosen:** 1, Layers. Confirmed by the owner on 2026-12-22. Three reasons from `CLAUDE.md`: it serves the
  30-second hook and the wish for many research visuals at once; it stays light, as the motion decision
  requires; it is realistic by 2027-01-31 and new cases reuse the same structure.
- **Borrowed from 3:** one or two reader-driven diagrams per case.
- **Second choice, under this condition:** 4, Step cards, if the site turns out to be opened mostly on phones.
- **Disqualified:** 2, Scroll story, because it contradicts the decision against scroll hijacking and heavy pages.

---

## CONCLUSIONS

| Gap | Hypothesis | Follows from |
|---|---|---|
| Five of six cases hide the reasoning in 1295–1479 words | decision headings plus a short body let a scroller retell the case | COMPETITORS, case pages; BENCHMARK, mechanics 1 and 3 |
| Entrance animation delays the first screen to about 5 s on two sites | a first screen readable at once makes a better hook than a reveal | COMPETITORS, first screen |
| Phone versions are missing or discouraged on two of eight sites | an equal phone version is an advantage, not a formality | COMPETITORS, first screen; 5 of 8 interviewees review on phones, UXfolio 2026 |
| Reviewers prefer 3–4 cases (71%, UXfolio 2026), launch has two | two deep cases can start; a third should follow soon | COMPETITORS; `CLAUDE.md` Brief |
| Reviewers all notice AI in portfolios (UXfolio 2026) | naming where AI helped and what was decided by hand builds trust | the same survey; the portfolio case is built with Claude Code |

**Numbered hypotheses for later phases to test:**

1. `[?]` After 30 seconds on the home page a stranger can say what she does and name one strong point.
2. `[?]` After scrolling a case without reading, a stranger can retell at least two decisions.
3. `[?]` Readers open at least one evidence layer; if not, evidence is hidden too deep.
4. `[?]` The first visit is often on a phone, the careful read on a computer.
5. `[?]` A career change stated in the opening line reads as a strength, as on Matt Fredette's site.

### Re-research after personas

Four real vacancies, read on 2026-12-22. A small sample: two large boards refused automated access,
and the Kraków UX/UI list on [Just Join IT](https://justjoin.it/job-offers/krakow/ux) showed 28 offers and no junior one.

| Vacancy | Work format | What it asks for |
|---|---|---|
| [Modivo Platform, junior UX/UI designer](https://justjoin.it/job-offer/modivo-platform-mlodszy-projektant-ux-ui-k-m--warszawa-ux) | hybrid, Warsaw, permanent | a portfolio that shows the process, not only the result; Figma components, variants, auto layout; design system basics; openness to feedback |
| [Synchronized, junior UI/UX designer](https://djinni.co/jobs/524735-junior-ui-ux-designer/) | remote, worldwide, agency | 6+ months commercial; Figma, responsive layouts, Adobe; AI tools; English B1; works with senior designers; bonus: Claude or Codex with Figma |
| [Capgemini, UX/UI intern with German](https://rocketjobs.pl/oferta-pracy/capgemini-intern-ux-ui-designer-with-german--poznan-design-ux-ui) | hybrid, Poznań, internship | student or recent graduate; responsive design; design systems; low-fi wireframes; English B2+, German B1 |
| [Konexta, UI/UX designer](https://djinni.co/jobs/862911-ui-ux-designer/) | remote, 1.5 years | Figma, Adobe, brand guidelines, landing pages, portfolio; active Upwork account; English B1 |

| Words a recruiter would match | In how many of the 4 |
|---|---|
| Figma | 4 |
| Working with developers | 4 |
| Portfolio, stated in the text | 3 |
| Design system or components | 3 |
| Wireframes and prototypes | 3 |
| Responsive web | 2 |
| Adobe tools | 2 |
| AI tools | 1 |

**Career change.** In the [UX Design Institute 2024 survey](https://www.uxdesigninstitute.com/blog/your-guide-to-landing-ux-jobs/)
of 537 people, 76% of UX professionals came from another field, and hiring managers value transferable
skills most when their relevance to the role is shown. It also says two or three projects are enough for
an entry-level portfolio. The publisher sells UX courses.

**What changed:** hypothesis 5 is supported, with a condition: the past must be tied to the role. The
gap on case count is smaller than the UXfolio figure suggests: 3–4 is the general expectation, 2–3 is
the entry-level one.
