# Flows

Screen names match `ia/sitemap.md`. Parts of Home are written as "Home: part".

---

## Flow 1 — does she think the way we need (main job, the Scanner)

```mermaid
flowchart TD
    Start(["Opens the link from a pile"]) --> Load["Loading: text first, images after"]
    Load --> Works{"Page opened?"}
    Works -->|no| Err["Error: page not found"]
    Err --> Left(["Dead end: closes the tab"])
    Works -->|yes| Home["Home"]
    Home --> Fit{"Title and summary fit the role?"}
    Fit -->|no| Left
    Fit -->|yes| Work["Home: Work"]
    Work --> Near{"A case close to the role?"}
    Near -->|no| Empty["Empty: only two cases, none in this field"]
    Empty --> Left
    Near -->|yes| Case["Case: LM Accounting Services"]
    Case --> Seen{"Decisions clear while scrolling?"}
    Seen -->|no| Left
    Seen -->|yes| More{"Wants a second proof?"}
    More -->|yes| Second["Case: This portfolio"]
    More -->|no| Contact["Home: Contact"]
    Second --> Contact
    Contact --> Win(["Invites her to talk"])
```

| Decision | Yes branch | No branch |
|---|---|---|
| Page opened? | Home | error, leaves |
| Title and summary fit the role? | Work | leaves; an honest mismatch is a fine ending |
| A case close to the role? | Case | empty state |
| Decisions clear while scrolling? | second proof or contact | leaves |

| State | What triggers it | The way out |
|---|---|---|
| Loading | slow connection, phone on the go | text is readable before images arrive |
| Empty | none of the two cases matches the field | `[?]` none yet |
| Error | wrong or old address | `[?]` none yet |

**Endings:** success, an invitation · dead end, a closed tab

---

## Flow 2 — match at a glance (job 1, the Messenger)

```mermaid
flowchart TD
    Start(["Has a vacancy or was asked for a designer"]) --> Home["Home"]
    Home --> Load["Loading: summary readable first"]
    Load --> Words{"Title, skills, country, work format match?"}
    Words -->|no| Stop(["Dead end: not this role"])
    Words -->|yes| CV{"Already has the CV?"}
    CV -->|no| About["Home: About"]
    CV -->|yes| Forward{"Easy to pass on?"}
    About --> Known{"Background answers the question?"}
    Known -->|no| Empty["Empty: something is missing, no CV here"]
    Empty --> Contact["Home: Contact"]
    Known -->|yes| Forward
    Forward -->|yes| Win(["Sends the link to the hiring manager"])
    Forward -->|no| Error["Error: a bare link says nothing about her"]
    Error --> Stop
    Contact --> Asked(["Asks her for the CV"])
```

**Decisions in words:** match of words · CV already read or not · background enough or not · link easy to forward or not
**States in words:** loading, the summary appears first · empty, a missing fact leads to Contact · error, the link has no meaningful preview
**Endings:** success, the link is passed on or the CV is requested · dead end, wrong role or a link nobody opens

---

## Flow 3 — what stands behind it and what was hers (job 3, the Checker)

```mermaid
flowchart TD
    Start(["Prepares for the interview"]) --> Case["Case: LM Accounting Services"]
    Case --> Role{"Her part is clear?"}
    Role -->|no| Doubt(["Dead end: doubts whose work it is"])
    Role -->|yes| Open["Opens evidence under a decision"]
    Open --> Load["Loading: diagram or image"]
    Load --> Shown{"Evidence loaded?"}
    Shown -->|no| Err["Error: image missing, caption still tells the point"]
    Err --> Case
    Shown -->|yes| Proof{"Explains why and what was rejected?"}
    Proof -->|no| Empty["Empty: no artifact, marked honestly"]
    Empty --> Case
    Proof -->|yes| Live{"Opens the live site?"}
    Live -->|yes| Site["Client site, outside this portfolio"]
    Live -->|no| Win(["Comes to the interview with real questions"])
    Site --> Up{"Client site works?"}
    Up -->|yes| Win
    Up -->|no| Doubt
```

**Decisions in words:** role clear or not · evidence loaded or not · explains the reason or not · live site opened and working or not
**States in words:** loading, the diagram's place is reserved · error, the caption carries the point · empty, a missing artifact is named
**Endings:** success, concrete interview questions · dead end, doubt

---

## Flow 4 — reach her (job 5)

```mermaid
flowchart TD
    Start(["Decided to write"]) --> Contact["Home: Contact"]
    Contact --> How{"Email or LinkedIn?"}
    How -->|LinkedIn| Li["LinkedIn profile, new tab"]
    How -->|email| Mail["Loading: mail program opens"]
    Mail --> Ok{"Mail program set up?"}
    Ok -->|yes| Win(["Message sent"])
    Ok -->|no| Err["Error: nothing happens after the click"]
    Err --> Stop(["Dead end: gives up"])
    Li --> Win
```

**Endings:** success, a message · dead end, a click that does nothing

---

## Coverage

| Flow | Job | Screen nodes | States present | Both endings? |
|---|---|---|---|---|
| 1 | main | Home, both cases | empty · error · loading | yes |
| 2 | 1, S1 | Home | empty · error · loading | yes |
| 3 | 3, E1 | Case: LM Accounting Services | empty · error · loading | yes |
| 4 | 5 | Home | error · loading; empty does not apply | yes |

**Nodes added to `ia/sitemap.md` while drawing these flows:** none.
