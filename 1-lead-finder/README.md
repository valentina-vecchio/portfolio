# A system that finds my customers

**Replaces:** a lead-generation freelancer

![The lead dashboard, private details blurred](images/vv-lead-dashboard-v2.jpg)
*The real dashboard. Business names, emails and message text blurred.*

## The problem

Finding the right businesses, checking their emails and following up took hours every day, and nobody noticed when a step quietly stopped working.

## What I built

- A lead finder that works through 134 cities in 10 countries on its own, visits each website and scores every lead.
- Every email address is checked before anything is sent.
- A separate email system sends the follow-ups, joined to the finder in one dashboard.
- A health check every morning that says what is broken and fixes the common faults itself.

## How it works

```mermaid
flowchart LR
    Q[City queue<br/>134 cities, 10 countries] --> S[Find businesses]
    S --> V[Check every email is real]
    V --> E[Email system<br/>follow-ups]
    H[Morning health check] -.watches and repairs.-> S & V & E
```

## Result

6,000+ businesses found and checked, running unattended.

## Your version

New customers found while you get on with the work, and a morning report that tells you if anything needs you.

## A short excerpt

The morning health check sorts everything it finds into four lists, so the report reads like a status update rather than a log.

```javascript
function runMasterHealthCheck() {
  var ownerEmail = Session.getEffectiveUser().getEmail();
  var props      = PropertiesService.getScriptProperties();
  var ss         = SpreadsheetApp.getActiveSpreadsheet();
  var now        = new Date();
  var issues     = []; // 🔴 broken: needs action
  var warnings   = []; // ⚠️  degraded: watch it
  var ok         = []; // ✅ fine
  var autoFixed  = []; // 🔧 found and fixed silently
```

*A few lines from the real code, to show how I think. The full system is private.*

---

© 2026 Valentina Vecchio. All rights reserved. Shown for portfolio viewing only: no permission is given to copy, reuse or redistribute any part of this repository.
