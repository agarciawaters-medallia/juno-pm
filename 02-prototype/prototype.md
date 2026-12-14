# Prototype · Juno

> Module 2 · Prototype. The working build that tests your idea, made with your build tool of choice.

## Prototype link

**PRD-to-stories review screen:** [`02-prototype/prd-to-stories-review.html`](02-prototype/prd-to-stories-review.html)

GitHub shows the HTML source, not the rendered page. To use it, download the file and open it in a browser. It is one self-contained page with no backend and no network calls. Its content is fictional.

## What it demonstrates

The **PRD-to-stories** stage of Juno, the `juno-prd-to-stories` skill. A digital analyst's fictional PRD (Juno Insights) sits beside AI-drafted epics and stories, traced by requirement ID. The reviewing PM can accept, edit, or reject each story, and a coverage banner flags requirements with no story.

The prototype tests one assumption: a PM will accept at least 70% of the drafts with only minor edits, and will catch the planted errors instead of rewriting from scratch or approving everything. The planted errors are:

1. **Orphan requirement:** R4 (every figure shows its source and date range) has no story.
2. **Non-goal conflict:** E1-S6 follows one visitor across sessions, which non-goal NG1 rules out.
3. **Missing security flag:** E2-S2 handles personal data but lacks the "Security review required" flag.

Status: built and reviewed in the browser. Not yet run in moderated sessions.

## Debrief

Not run yet. Fill this in after the sessions.

- **What worked:** _not tested yet_
- **What broke / felt like a toy:** _not tested yet_
- **What I'd change next pass:** _not tested yet_
