---
title: "Technical decision record template (ADR-lite)"
niv:
  version: 1
  icon: ph:scales:fill:blue
  cover:
    type: image
    url: Attachments/academy/cover-pack-app-docs.png
  properties:
    - id: title
      label: Title
      type: text
      value: "Technical decision record template (ADR-lite)"
---

> [!tip] How to use this note (delete this box)
> A short record of each technical decision: the context, what you chose, what you didn't, and what it costs. One section per decision, newest at the top. Write it when you decide, not months later.
> **Done when:** someone new can read why the app works this way without asking the person who built it.
> **Common mistake:** recording only the choice. The alternatives you rejected, and why, are what stop the same debate next month.

Owner: [name]

Decisions show up in [[Setup]] and the [[Changelog]]. The [[Release checklist]] asks that new ones are written here before a release.

## [Number]. [The decision, as one sentence]

- **Date:** [date]
- **Status:** Proposed, Accepted, or Replaced by [number]
- **Decided by:** [names]

**Context.** [What made this decision necessary.]

**Decision.** [What you chose.]

**Alternatives.** [What else you considered, and why not.]

**Consequences.** [What gets easier, what gets harder.]

> Example: Decision. Store dates in UTC and convert them only when showing them.
