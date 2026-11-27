# Research and fact-checking done by AI

**Replaces:** a research team

## The problem

A well-researched video takes days of reading and checking, and the same mistakes kept coming back at every stage.

## What I built

- One AI gathers the research and grades every claim for how reliable it is.
- The important claims are checked against published research.
- A second AI reviews every stage against my written rules before I see anything.
- Every correction I give becomes a new rule, so I never repeat a note.

## How it works

```mermaid
flowchart LR
    R[Research<br/>claims graded] --> F[Fact-check]
    F --> C[Second AI checks<br/>against written rules]
    C -->|fail| R
    C -->|pass| H[One human review]
```

## Result

Two touchpoints per video for me, the recording and the final review, instead of constant hand-offs.

## Your version

Every report, offer or claim checked before it goes out.

## A short excerpt

A small check added after a real failure: a search for one creator quietly returned somebody else, and the research looked complete when it was not.

```python
def check_creator_match(query, uploader):
    """
    Warn when a search for a named creator returns somebody else entirely.

    This is the failure that went unnoticed on an early research run: searches for three
    different roster creators each returned a different person, and the research doc
    implied those creators had been checked when they had not. A search returning
    someone else is a real finding (that creator has nothing on the topic), but only
    if you notice it.
    """
    if query.startswith('http'):
        return None  # direct URL, nothing to match against
    q_words = {w.lower().strip('.,()') for w in query.split() if len(w) > 3}
    q_words -= STOPWORDS
    if not q_words:
        return None
    up_low = uploader.lower()
    if any(w in up_low for w in q_words):
        return None
    return uploader

```

*A few lines from the real code, to show how I think. The full system is private.*

---

© 2026 Valentina Vecchio. All rights reserved. Shown for portfolio viewing only: no permission is given to copy, reuse or redistribute any part of this repository.
