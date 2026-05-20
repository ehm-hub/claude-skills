# Claude Skills

A collection of skills for Claude Code that work across any project or role.

## What are skills?

Skills are reusable instruction sets that tell Claude Code how to approach specific tasks. Install a skill once, invoke it with a slash command or by name, and Claude follows it precisely every time.

## How to install

1. Find the skill you want (folder name = skill name)
2. Copy the folder into `~/.claude/skills/` on your machine:

```bash
# Example: install session-continuity
cp -r session-continuity ~/.claude/skills/
```

3. In Claude Code, invoke it:

```
Use the session-continuity skill
```

Or at session end:
```
/session-continuity
```

---

## Skills

### `session-continuity`

Keeps every working session grounded and every decision documented. Works for any role — engineering, product, operations, design, anything.

**What it does:**
- Sets up 4 files that give Claude full context at the start of every session (`CLAUDE.md`, `HANDOFF.md`, `docs/BACKLOG.md`, `docs/updates/BUILD_LOG.md`)
- Updates the handoff and build log at the end of every session so nothing is lost between conversations
- Prevents re-explaining context every time you open a new chat

**When to use it:**
- Start of any project — sets up the doc system
- End of any session — updates handoff + build log + backlog
- Picking up after time away — reads context and tells you where you left off

**Install:**
```bash
cp -r session-continuity ~/.claude/skills/
```
