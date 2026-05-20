# session-continuity

A global skill for setting up and maintaining session continuity across any project. Creates and manages the four-file system that keeps every session grounded and every decision documented.

---

## When to invoke

- Starting a new project that doesn't have continuity docs yet
- Marcus says "set up the project docs" or "get this project organized"
- At the end of a session: "wrap up", "update the handoff", "end of session"
- When picking up a project after time away and there's no HANDOFF.md

---

## The Four-File System

Every project should have these four files. Each has one job and never duplicates another.

| File | Job | Updated |
|------|-----|---------|
| `CLAUDE.md` | Architecture, stack, routes, conventions — the permanent technical reference | When major features or structure changes |
| `HANDOFF.md` | Current state — what we're working on, last session summary, next 3 priorities | End of every session |
| `docs/BACKLOG.md` | Running queue — features, bugs, decisions pending, ideas to come back to | As items surface |
| `docs/updates/BUILD_LOG.md` | Session history — what shipped, when, what's next | End of every session |

**Optional fifth file (add when architecture is complex or old decisions keep resurfacing):**

`docs/DECISIONS.md` — Settled architectural and product decisions with their rationale. One entry per decision. Prevents relitigating. Add when someone asks "why did we do it this way?" and the answer isn't in CLAUDE.md.

---

## Mode 1 — New Project Setup

When a project has none of these files, create them all.

### HANDOFF.md template

```markdown
# [Project Name] — Session Handoff

> Read this at the start of every session. Update it at the end.
> For architecture → `CLAUDE.md`
> For session history → `docs/updates/BUILD_LOG.md`
> For what's queued → `docs/BACKLOG.md`

---

## Current Focus

[1–2 sentences describing the active workstream]

---

## Last Session ([DATE])

- [Bullet list of what was completed]

---

## Immediate Next Priorities

1. [Most important next thing]
2. [Second priority]
3. [Third priority]
```

### docs/BACKLOG.md template

```markdown
# [Project Name] — Backlog

Running list of what needs to happen, organized by area.

---

## [Area 1]

- [ ] Item
- [ ] Item

## Decisions Needed

- [Open question that needs an answer before work can proceed]
```

### docs/updates/BUILD_LOG.md template

```markdown
# [Project Name] — Build Log

A rolling record of what's been built each session.

---

## Session: [DATE]
**Focus:** [One-line description]

### What we did
- [Bullet list]

### What's flagged for next session
- [Bullet list]
```

### CLAUDE.md

If CLAUDE.md doesn't exist, create a minimal one:

```markdown
# [Project Name] — Project Context

## What this is
[1–2 sentence description]

## Tech stack
[Key technologies]

## Key files / routes
[Where the important things live]

## Session continuity
- **Handoff:** `HANDOFF.md` — read this at session start, update at session end
- **Backlog:** `docs/BACKLOG.md`
- **Build log:** `docs/updates/BUILD_LOG.md`
```

---

## Mode 2 — Session Start

When starting a session in a project that already has HANDOFF.md:

1. Read `HANDOFF.md`
2. Read `CLAUDE.md` (if not already loaded)
3. Announce to the user: current focus + top 3 priorities
4. Ask: "Pick up where we left off on [priority 1], or is there something else?"

---

## Mode 3 — Session End

When the user signals a session is wrapping up ("wrap up", "update the handoff", "end of session", "let's commit and stop"):

### Step 1 — Update HANDOFF.md

Replace the "Last Session" section with a summary of this session. Update "Immediate Next Priorities" based on what's actually next. Keep it to one page.

**Last Session format:**
```
## Last Session ([TODAY'S DATE])

- [What was completed — past tense, specific]
- [What was completed]
```

**Next Priorities format:** Only list things that are actually next — don't carry over items that got resolved. Reorder based on what matters most now.

### Step 2 — Append to BUILD_LOG.md

Add a new entry at the top (most recent first) or bottom (chronological):

```markdown
## Session: [DATE]
**Focus:** [One-line]

### What we did
- [Specific completions]

### What's flagged for next session
- [Specific items still open]
```

### Step 3 — Scan BACKLOG.md

Add any new items that surfaced during the session. Mark completed items with `[x]` or remove them.

### Step 4 — Commit all four files together

```
git add HANDOFF.md docs/BACKLOG.md docs/updates/BUILD_LOG.md
git commit -m "docs: update session continuity files — [one-line summary]"
```

---

## Rules

- **HANDOFF.md stays lean** — one page max. If it grows longer, something belongs in BACKLOG.md instead.
- **BUILD_LOG.md is append-only** — never edit past entries.
- **DECISIONS.md entries are permanent** — add to it, never remove. If a decision changes, add a new entry noting the reversal.
- **CLAUDE.md is the technical source of truth** — when it conflicts with HANDOFF.md, CLAUDE.md wins.
- **BACKLOG.md is not a sprint plan** — it's a parking lot. Items can sit there for months. That's fine.
