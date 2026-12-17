---
title: "Release checklist template with rollback steps"
niv:
  version: 1
  icon: ph:rocket-launch:fill:blue
  cover:
    type: image
    url: Attachments/academy/cover-pack-app-docs.png
  properties:
    - id: title
      label: Title
      type: text
      value: "Release checklist template with rollback steps"
---

> [!tip] How to use this note (delete this box)
> Copy the list below for each release, tick it off in the same note with whoever releases with you, and keep the ticked copy. If a step keeps failing, fix the step, not just the release.
> **Done when:** every box is ticked, or the release was rolled back and the reason is in Decisions.
> **Common mistake:** writing the rollback steps during the incident. Write them now, while nothing is broken.

Owner: [name]

The setup this checks is in [[Setup]]. Changes go in the [[Changelog]]. Decisions go in [[Decisions]].

Version: [number]
Date: [date]
Released by: [names]

## Before

- [ ] The steps in [[Setup]] still work on a clean machine
- [ ] Every change is in the [[Changelog]]
- [ ] Decisions made since the last release are in [[Decisions]]
- [ ] [Your tests or checks]

## Release

- [ ] [How you build and publish]

## After

- [ ] [Check that the released version works, from the released build, not your own machine]
- [ ] Tell [who] it's out

## Roll back

If the release breaks something you can't fix quickly:

1. [How to put the previous version back: command or exact action]
2. [How to check the previous version is live]
3. Tell [who] it was rolled back.
4. Write what broke and why in [[Decisions]].
