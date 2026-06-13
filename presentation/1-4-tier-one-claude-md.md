---
section: 1.4
title: "T1: CLAUDE.md, AGENTS.md, and Rules"
type: feature
tier: 1
---

# T1: The Constitution (Always Loaded)

## Core Message
CLAUDE.md is what Claude knows about your project before you say a word. It's not documentation — it's a behavioral contract. Get it right and every session starts smarter.

---

## Slide Content

### What It Is

- Markdown file(s) loaded at the start of every session as project context
- Reloads **every turn** — changes take effect immediately, no session restart needed
- Hierarchical: root `CLAUDE.md` applies everywhere; per-directory files add scoped context when Claude enters that directory
- Positioned near the end of the messages array (recency advantage) — not the system prompt, but read fresh every turn

### What Belongs Here

✓ Project overview (one sentence — prevents misaligned suggestions)
✓ Tech stack with specific versions ("Next.js 14, TypeScript 5.4 strict, Prisma 5.x" — not "modern React stack")
✓ Key file map (path → purpose table)
✓ Hard constraints ("never modify migration files", "no new npm deps without updating lockfile")
✓ Architecture decisions and the *why* behind them
✓ Workflow expectations ("run tests before committing", "use the logging library, not console.log")

✗ Long procedural workflows → Skills (T2)
✗ Reference docs, API specs, large context → MCP or on-disk T3
✗ Code style / formatting rules → use a linter; don't pay tokens for what a tool enforces free
✗ Abstract instructions → "write clean code" consumes tokens and changes nothing

### Sizing

- **Sweet spot: 50–100 lines**
- Past ~200 lines: rules start getting silently dropped (attention dilutes)
- Every token in CLAUDE.md is paid every session — it's a constant baseline, not amortized
- The system prompt already uses ~50 instruction slots; your CLAUDE.md gets what's left of a ~150-instruction reliable budget

### Layers and Extensions

**Nested CLAUDE.md** — add per-directory context that only loads when Claude works in that area:
```
CLAUDE.md              ← always loaded
src/api/CLAUDE.md      ← loaded when Claude touches src/api/
src/db/CLAUDE.md       ← loaded when Claude touches src/db/
```
Caveat: nested files don't reload after `/compact` — they reload the next time Claude reads a file in that subdirectory.

**`@import` syntax** — reference other files without duplicating them:
```markdown
@AGENTS.md
@docs/architecture.md
```
Imported files still count toward context cost — this is about avoiding duplication, not avoiding cost.

**`.claude/rules/`** — modular rule files loaded alongside CLAUDE.md:
```
.claude/rules/
  testing.md        ← always loaded (no frontmatter)
  security.md       ← always loaded
  migrations.md     ← path-scoped via frontmatter (see below)
  frontend.md       ← path-scoped via frontmatter
```
All files in `.claude/rules/` load at the same priority as CLAUDE.md. Add YAML frontmatter to scope a rule to specific paths — it only enters context when Claude reads a matching file:
```yaml
---
paths:
  - "prisma/migrations/**"   ← globs MUST be quoted; unquoted = silent failure
---
Never modify migration files. Create new migrations instead.
```
- Use `.claude/rules/` to break up a bloated CLAUDE.md — topic-specific files scale better than one monolith
- Reported 60–70% context reduction in large projects vs. loading all rules always
- Known gotcha: path-scoped rules fire on file *read*, not file *creation* — a new file in `migrations/` won't trigger the rule until Claude opens it
- `globs:` is an undocumented alternative to `paths:` that works more reliably in some edge cases

**`CLAUDE.local.md`** — gitignored personal override file for local paths, personal MCP configs, dev preferences. Add it to `.gitignore` on day one.

**`CLAUDE.md` vs `AGENTS.md`:**
- `AGENTS.md`: open multi-tool standard — works with Cursor, Copilot, Codex, and Claude Code
- `CLAUDE.md`: Claude Code-specific additions
- Best practice: maintain `AGENTS.md` as the shared source of truth; `CLAUDE.md` imports it with `@AGENTS.md` and adds Claude-specific overrides

### Why Rules Are Soft (and What to Do About It)

Rules are advisory — loaded into context, not enforced by code. Two things cause them to fail:
1. **Attention dilution**: rules from early in a session fade after ~15 tool calls as context fills
2. **Position decay**: content in the middle of a long CLAUDE.md gets less attention than the top and bottom (U-shaped attention bias from Section 1.2)

Mitigations:
- Put critical rules **first and last** in the file (primacy and recency)
- **Positive framing** ("use the logging library") reduces violations ~50% vs. negative framing ("don't use console.log") — the model encodes what to do, not what to avoid
- Every instruction must produce **observable behavior** — if you can't imagine Claude violating it, it's not doing anything
- For rules that must never break: **hooks** (1-7) are the hard enforcement layer

---

## Bad vs. Good: A Concrete Contrast

**Bad CLAUDE.md** (abstract, bloated, unstructured):
```markdown
# Project Guidelines

This project uses a modern tech stack. Write clean, maintainable code.
Follow best practices and be consistent. Use descriptive variable names.
Make sure tests pass. Don't break anything. Be careful with the database.
We use React and Node.js. Make sure to handle errors properly.
Use TypeScript where possible. Comment your code well.
```
Problems: ~100 tokens, zero observable behavior, everything here is what Claude does by default anyway.

**Good CLAUDE.md** (lean, explicit, constraining):
```markdown
# Auth Service

Node.js 20 + TypeScript 5.4 (strict), Prisma 5.x / PostgreSQL 15, Jest.

## Key Files
| Path | Purpose |
|---|---|
| src/auth/ | JWT issue/validate logic |
| prisma/migrations/ | Schema history — NEVER modify |
| src/types/api.ts | Shared API types — breaking changes = major version bump |

## Hard Constraints
- Never modify files in prisma/migrations/ — create new migrations instead
- Use the logger (src/lib/logger.ts), never console.log
- All new API routes require integration tests in __tests__/api/

## Stack Decisions
- tRPC for all API routes — avoid adding REST endpoints
- Zustand for client state — no Redux
```
~80 tokens. Every line produces observable behavior. Claude cannot misunderstand the constraints.

---

## Talking Points

- "CLAUDE.md isn't documentation — it's the behavioral contract for your AI agent. Your README explains the project to humans. CLAUDE.md tells Claude how to behave in it."
- The reload-every-turn fact is underappreciated: "You can improve CLAUDE.md mid-session and it takes effect on your next message. No restart needed."
- The bad example: "Every one of those lines is what Claude does by default. You're spending tokens to ask for behavior you already get."
- The observable behavior test: "For every line in your CLAUDE.md, ask: could I see Claude violate this if it wanted to? If no — delete it."
- The size constraint is real, not theoretical: "The system prompt consumes ~50 of your ~150-instruction reliable budget. A 300-line CLAUDE.md isn't just wasteful — rules at the bottom stop being followed."
- Positive vs. negative framing: "Don't say 'don't use console.log.' Say 'use the logger at src/lib/logger.ts.' The model encodes what to do, not a list of prohibitions."

---

## Speaker Notes

- This is a good place to open the repo's own CLAUDE.md as a live example — show the key files table, the workflow section, the knowledge pipeline. "This is what Claude reads before I start working in this repo."
- The bad-vs-good contrast lands well as a split slide — don't read it aloud, let the audience read it. Give them 10 seconds.
- The "observable behavior" test is the most actionable thing on this slide — worth pausing on
- Transition to T2: "CLAUDE.md is what every session needs. But not every task needs everything — and some tasks need expertise that would bloat your CLAUDE.md if you tried to put it there. That's what Skills are for."

---

## Visual / Layout Suggestion

**Option A**: Side-by-side bad vs. good CLAUDE.md (the concrete contrast). Let the difference speak for itself.

**Option B**: The layers diagram — CLAUDE.md at root, per-directory files underneath, rules/ directory, CLAUDE.local.md as a personal override. Shows how the hierarchy builds up.

The bad-vs-good contrast is probably more memorable for a general audience. Save the hierarchy diagram for the speaker notes or a follow-up question.
