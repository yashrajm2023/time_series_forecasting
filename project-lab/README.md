# 🧠 project-lab

My personal workflow + thinking space — a single place to dump mental chatter and
turn it into projects, ideas, and tested hypotheses instead of losing it.

> Built to be portable: this whole folder is self-contained, so it can be lifted
> into its own private repo at any time (see [Make this its own repo](#make-this-its-own-repo)).

## The idea

Thoughts arrive messy and at random. The cost of capturing them should be near
zero, and the structure should come *later*. So everything starts in one place
and graduates only when it earns it:

```
  💬 mental chatter        →  inbox.md            (capture, zero friction)
        │
        ▼
  💡 worth exploring?      →  ideas/              (a thing I might do)
        │
        ▼
  🔬 a testable claim?     →  hypotheses/         (something I believe, to verify)
        │
        ▼
  🚀 committed to doing it →  projects/           (active work with a goal)
        │
        ▼
  📦 done / parked         →  archive (status field, no deletion)
```

Nothing is ever required to move forward. Most chatter dies in the inbox, and
that's the point — the system protects your attention, it doesn't demand it.

## Map

| Folder / file | What lives here |
|---|---|
| [`inbox.md`](inbox.md) | Raw capture. Dump first, sort later. |
| [`WORKFLOW.md`](WORKFLOW.md) | The full process and the rules of the game. |
| [`ideas/`](ideas/) | Things I *might* pursue. One file each. |
| [`hypotheses/`](hypotheses/) | Testable beliefs with a verdict. |
| [`projects/`](projects/) | Things I've committed to, with a goal + status. |
| [`journal/`](journal/) | Dated logs — open-ended thinking and mental chatter. |

Each folder has a `_template.md` to copy and a `README.md` explaining it.

## Daily loop (the only ritual)

1. **Capture** anything, anytime, into [`inbox.md`](inbox.md). No formatting.
2. **Once a day-ish**, skim the inbox and either: delete it, or graduate it to an
   idea / hypothesis / project by copying the relevant `_template.md`.
3. **Weekly-ish**, glance at `projects/` and update statuses. Park what's stale.

## Conventions

- **One thing per file.** Easy to link, move, and grep.
- **Filenames:** `kebab-case.md`, e.g. `ideas/local-first-notes-app.md`.
- **Status** lives in a small front-matter block at the top of every file:
  ```
  status: active        # inbox | active | parked | done | killed
  created: 2026-06-17
  tags: [tooling, writing]
  ```
- **Don't delete, change status.** `killed` and `done` are first-class outcomes
  and the graveyard is useful data.

## Make this its own repo

When you want this to stand alone:

```bash
# from inside project-lab/
git init && git add . && git commit -m "Initial project-lab"
gh repo create project-lab --private --source=. --push   # or create empty repo on github.com first
```

That's it — no path rewrites needed, everything here is relative.
