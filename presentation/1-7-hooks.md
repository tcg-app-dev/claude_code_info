---
section: 1.7
title: Hooks — Hard Enforcement
type: feature
---

# Hooks — Hard Enforcement

## Core Message
Hooks are the only constraint that can't be reasoned around, forgotten, or attention-diluted. Most people don't need them — until they really do.

---

## Honest Framing

Hooks get a lot of hype for what they *could* do. The practical reality: most individual developers, most of the time, get by fine without them. CLAUDE.md rules + good prompting covers the majority of use cases.

Where hooks actually earn their setup cost is a narrower set of scenarios:
- **Rules that must never break** — not "should usually follow" but "the consequences of violating this once are serious"
- **Teams** — where you need behavioral consistency across multiple developers using CC, not just yourself
- **Long sessions** — where model attention degrades and rules in CLAUDE.md genuinely do get "forgotten"
- **High-risk environments** — financial systems, compliance, security-critical code, shared production infrastructure

---

## Slide Content

**What hooks are:**
- Shell commands (or subagents) that fire at specific lifecycle points — guaranteed, every time
- Run at the infrastructure level: the model cannot skip them, reason around them, or forget them
- The distinction from CLAUDE.md rules: rules are advisory (attention-diluted over long sessions); hooks are enforced

**The lifecycle events that actually get used:**

| Event | Fires when | Most common use |
|---|---|---|
| `PreToolUse` | Before any tool call | Block protected files/paths, security gates |
| `PostToolUse` | After tool call completes | Auto-format, type-check, run linter |
| `Stop` | After each response | Run test suite, validate end state |
| `SessionStart` | Session opens | Load env check, surface recent errors |

**Exit codes (the most important thing to get right):**
- Exit 0 → pass, proceed
- Exit 1 → warn Claude, **non-blocking** ← #1 gotcha; most developers get this wrong
- Exit 2 → block, Claude sees the reason and must change approach

---

## What People Actually Use Hooks For

The patterns that show up repeatedly in production (not just blog posts):

**1. Auto-format on every file write** (PostToolUse)
The most universally useful hook. Run prettier, eslint, ruff, rubocop after every edit — Claude never commits unformatted code. Zero maintenance once set up.
```json
{ "event": "PostToolUse", "tool": "Write", "run": "prettier --write {file}" }
```

**2. File protection** (PreToolUse, exit 2)
The nuclear option for rules that must never break. Migrations, generated files, lockfiles, secrets — block writes with a clear explanation. This is where hooks beat CLAUDE.md hands-down: the rule *cannot* be forgotten.
```json
{ "event": "PreToolUse", "tool": "Write",
  "run": "echo $TOOL_INPUT | grep -q 'migrations/' && echo 'BLOCKED: migration files are immutable' && exit 2 || exit 0" }
```

**3. Tests after each response** (Stop)
Forces a feedback loop: Claude writes code, hook runs tests, if tests fail Claude can't move on without addressing them. High-value on projects where test discipline matters.

**4. Type-checking after edits** (PostToolUse)
Run `tsc --noEmit` or `mypy` after any `.ts` / `.py` change. Surfaces type errors immediately rather than at commit time.

**What teams add beyond solo use:**
- **Audit logging**: PostToolUse logs every tool call with timestamp, user, parameters — compliance trail without human effort
- **Security injection detection**: Teams building tooling where external inputs reach the agent use hooks to scan for prompt injection patterns before execution
- **Telemetry**: Log hook events to observability platforms (SigNoz, Datadog) — shows model usage, cost per session, adoption patterns across a team

---

## When Hooks Are Overkill

For most individual developers on typical projects:
- CLAUDE.md rules + positive framing ("use the logging library") handles the majority of consistency needs
- The setup overhead of hooks isn't worth it for rules that are "important but not catastrophic to occasionally miss"
- If a rule is important enough to hook, ask whether the project *design* should make the violation impossible instead

**Signal that you need a hook:** You've had a session where Claude violated an important rule because it "forgot" it from early in the session, and the consequence was real work to undo.

---

## Gotchas Worth Knowing

- **Exit 1 doesn't block** — exit 2 does. This is the #1 mistake.
- **Shell profile pollution**: `.bashrc` / `.zshrc` writing to stdout corrupts JSON-RPC. Use `bash --noprofile --norc` for hook scripts.
- **Performance**: PreToolUse hooks are on the critical path — keep them under 200ms. PostToolUse and Stop hooks can be slower.
- **Hooks can't enforce below the app layer**: the model can find alternative tools to work around a blocked one; hooks enforce tools, not goals.

---

## Speaker Notes

- Lead with the honest framing — the audience will trust you more for it
- The formatter hook is the "if you do nothing else, do this" recommendation — concrete, zero maintenance, immediate value
- The file protection example is the cleanest illustration of hooks vs. rules: a CLAUDE.md rule saying "don't modify migrations" has failed in the wild; a PreToolUse hook with exit 2 has not
- The team framing is where hooks really shine — behavioral consistency across developers is something CLAUDE.md can't enforce
- Good transition to 1-8: "Hooks enforce the guardrails. Commands and workflow habits are what make the day-to-day feel smooth."

---

## Visual / Layout Suggestion

**Left column**: The comparison table (hooks vs. CLAUDE.md rules vs. permissions) — the "enforcement" row is the key differentiator.
**Right column**: The three events that actually get used with their most common use case.
**Bottom**: The honest framing box — "most developers don't need hooks until they do" — as a callout or aside.
