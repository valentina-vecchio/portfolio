# A video content engine

**Replaces:** a content team and a data analyst

![The channel board, channel name blurred](images/vv-channel-board-v2.jpg)
*The real board. Channel name blurred.*

## The problem

Every video passes through about a dozen stages, from research and script to publishing on several platforms. Status lived in my head, and mistakes were only found after going live.

## What I built

- A board that reads the project files and works out where every video really is.
- A to-do list I can talk to in plain words, like ‘move video 8 a week later’, and it updates itself.
- The numbers from all three platforms, collected twice a day, and a check every morning that what is live matches the plan.
- A weekly list of what to improve, written from the numbers.

## How it works

```mermaid
flowchart LR
    F[Project files] --> B[(Board)]
    N[Platform numbers<br/>twice a day] --> B
    A[Morning check<br/>live vs plan] --> B
    B --> W[Weekly list of<br/>what to improve]
    T[To-do list you talk to] --> B
```

## Result

One page instead of status checks and memory. Mistakes are caught the morning they happen.

## Your version

The videos you’ve always wanted to make, produced and published on schedule, with a weekly report on what works.

## A short excerpt

Part of the morning audit: for each planned video it compares what is really on YouTube with the plan, and turns every difference into a plain-English to-do.

```python
        if st["privacyStatus"] == "private" and not st.get("publishAt"):
            add(n, "Video is private, not scheduled", "it will never go live on its own")
        if abs((lv["_when"].date() - pub).days) > 1:
            add(n, "Publish date differs from the board", f"YouTube {lv['_when'].date()} vs board {b['publish']}")
        if len(s.get("tags", [])) < 5:
            add(n, "Video has no tags", "paste the tags from the Upload guide")
        if s.get("categoryId") != "27":
            add(n, "Category is not Education", f"category id {s.get('categoryId')}")
        if st.get("selfDeclaredMadeForKids"):
            add(n, "Marked 'made for kids'", "comments and notifications get switched off")
```

*A few lines from the real code, to show how I think. The full system is private.*

---

© 2026 Valentina Vecchio. All rights reserved. Shown for portfolio viewing only: no permission is given to copy, reuse or redistribute any part of this repository.
