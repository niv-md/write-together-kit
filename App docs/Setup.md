---
title: "App setup guide template for a shared codebase"
niv:
  version: 1
  icon: ph:wrench:fill:blue
  cover:
    type: image
    url: Attachments/academy/cover-pack-app-docs.png
  properties:
    - id: title
      label: Title
      type: text
      value: "App setup guide template for a shared codebase"
---

> [!tip] How to use this note (delete this box)
> How someone gets the app running on a clean machine, step by step. Write each step as a command or an exact action. When a step changes, change it here first, then run the Release checklist.
> **Done when:** someone who has never run the app follows this note on a clean machine without asking you anything.
> **Common mistake:** writing secrets into the note. Say which file holds them and who gives access, never the values.

Owner: [name]

Why things are set up this way: [[Decisions]]. What changed in each version: [[Changelog]]. Before a release: [[Release checklist]].

## What you need

- [Language or runtime, with version]
- [Other tools]

## Run it locally

1. [Get the code: command]
2. [Install the dependencies: command]
3. [Set up the environment: which file, which values, never the secrets themselves]
4. [Start the app: command]

> Example: Start the app with `npm run dev`, then open the address it prints.

## When it breaks

| Symptom | Fix |
|---|---|
| [What you see] | [What to do] |
