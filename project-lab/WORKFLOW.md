# Workflow

The rules of the game. Short on purpose — if this gets heavy, it's not working.

## States

Everything has exactly one `status`:

| status | meaning | lives in |
|---|---|---|
| `inbox` | captured, not yet sorted | `inbox.md` |
| `active` | I'm working on / thinking about it now | `ideas/`, `hypotheses/`, `projects/` |
| `parked` | still interesting, not now | wherever it was |
| `done` | finished / shipped / resolved | wherever it was |
| `killed` | decided against — kept on purpose | wherever it was |

## Transitions

```
inbox ──┬──▶ delete            (most chatter; healthy and expected)
        ├──▶ idea              "this is a thing I might do"
        ├──▶ hypothesis        "this is a claim I could test"
        └──▶ project           "I'm committing to do this"

idea ───┬──▶ hypothesis        "what would make me confident?"
        ├──▶ project           "decided — let's build it"
        └──▶ killed / parked

hypothesis ─┬──▶ project       "confirmed enough to act"
            ├──▶ killed        "tested, false — and that's a result"
            └──▶ parked

project ────┬──▶ done
            └──▶ parked / killed
```

The arrows are permissions, not obligations. Standing still is allowed.

## When to use which folder

- **idea** — a possibility. No commitment, no claim of truth. *"A CLI that does X."*
- **hypothesis** — a belief you can be wrong about, with a way to find out.
  *"Users abandon onboarding because of step 3."* Must have a **test** and a **verdict**.
- **project** — something you've decided to do, with a **goal** and a **next action**.

If you can't write a one-line goal, it's probably still an idea.

## Reviews

- **Daily-ish:** empty the inbox. 2 minutes. Delete freely.
- **Weekly-ish:** open `projects/`, update each `status`, set one **next action** per
  active project, park anything you haven't touched in two weeks.
- **Monthly-ish:** read the `killed` files. Patterns in what you abandon are signal.

## Anti-rules

- Don't pre-categorize at capture time. The inbox exists so you don't have to.
- Don't groom this system for its own sake. It serves the work, not the reverse.
- Don't delete `killed`/`done`. The graveyard is the most honest part of the repo.
