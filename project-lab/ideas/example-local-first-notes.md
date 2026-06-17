---
status: parked
created: 2026-06-17
tags: [tooling, writing]
---

# Local-first notes app for this exact workflow

## What it is
A tiny local-first app that reads/writes this `project-lab` folder directly —
inbox capture, status changes, and review prompts — without leaving plain Markdown.

## Why it's interesting
Plain files are durable and grep-able, but capture friction is still "open editor,
find file." A 1-keystroke global capture into `inbox.md` might be the whole win.

## What would have to be true
- Capture friction is actually what stops me logging (→ testable hypothesis).
- I'll keep using flat Markdown long enough to justify tooling.

## Rough shape / first version
A global hotkey that appends a timestamped bullet to `inbox.md`. Nothing else.

## Open questions
- Is a hotkey script enough, or do I really want a UI?
- Sync story across machines (git is probably fine).

## Next step (if I pursue it)
Write a 10-line shell/Alfred/Raycast snippet that appends to `inbox.md`. Use it for a week.

## Log
- 2026-06-17 — captured as an example. Parked until the capture-friction hypothesis is tested.
