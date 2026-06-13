---
section: 1.5
title: "T2: Skills and Subagents"
type: feature
tier: 2
---

# T2: Specialists (On Demand)

## Core Message
Skills encode expertise. Subagents isolate work. Both protect your main context — and together they're what separates a basic Claude Code setup from a serious one.

---

## Slide Content

### Skills — Expertise You Invoke

**What a skill is:**
A markdown file Claude reads in full when invoked — but only metadata until then.

```
.claude/skills/my-skill/SKILL.md   ← new canonical location (v2.1.3+)
.claude/commands/my-skill.md       ← still works; simpler single-file format
```

Both create `/my-skill`. Use `skills/` for complex workflows with supporting files; `commands/` for simple single-file prompts.

**How discovery works — two phases:**

| Phase | What loads | When |
|---|---|---|
| Startup | Frontmatter only (`name` + `description`, ~100 tokens per skill) | Every session |
| Invocation | Full skill body | When explicitly called or auto-matched |

The `description` field is the **only mechanism Claude uses to auto-discover** which skill applies. Write it in third person, be specific, include when-to-use context. Without a description, the skill still works via explicit `/skill-name` — Claude just won't route to it automatically.

**Frontmatter fields that actually matter:**
```yaml
---
name: My Skill              # display name; falls back to directory name
description: >              # discovery signal — write this well
  Runs X when the user needs Y. Use when Z.
context: fork               # ← runs the skill in an isolated subagent context
model: sonnet               # which model to use (if forked)
allowed-tools: [Read, Grep] # restrict tool access for security
paths: ["src/**/*.ts"]      # auto-activate only on matching file types
---
```

**`context: fork`** is the key field for T2 context isolation — it tells CC to run this skill in a fresh subagent, keeping the full skill execution out of the main context window. Works for heavy workflows; ignored when invoked via the API.

**Arguments:**
- `$ARGUMENTS` — the full argument string as typed
- `$0`, `$1`, `$2` — positional args
- If `$ARGUMENTS` doesn't appear in the body, CC appends `ARGUMENTS: <value>` automatically

**Writing good skills:**
- Keep under ~500 lines; use progressive disclosure (link to reference files, don't inline everything)
- The description is what routes traffic to your skill — vague descriptions cause missed or wrong triggers
- Encode **decision trees**, not just steps: what to do *when*, not just what to do
- What belongs in a skill (not CLAUDE.md): reusable multi-step workflows, domain expertise, judgment-heavy procedures

---

### Subagents — Isolation and Parallelism

**What a subagent is:**
A completely separate Claude instance with its own context window — no shared history with the parent.

- Parent sends an instruction → subagent runs, accumulates its own context, returns a result
- Main context only pays for the **summary**, not the intermediate work
- Each subagent gets its own tool access set and can run a different model

**Why this matters for context:**
- Every tool call in the subagent — file reads, bash outputs, web searches — stays in *the subagent's* context
- Subagent-heavy workflows effectively multiply usable context ~7x
- A research task run in main context fills your budget; the same task as a subagent costs you a 100-token summary

**Foreground vs. background:**
- **Foreground** — parent waits, result returned inline; use when you need the result before continuing
- **Background** — parent continues immediately; notification when complete; use for parallel independent work (like `/bsearch` in this repo)

**Model selection changes the economics:**
- Haiku for parallel research, file scanning, simple tasks — fast, cheap, run 4–6 simultaneously
- Sonnet for implementation or complex reasoning
- Multiple Haiku agents running in parallel often beat one Sonnet running serially

---

### The Thin Orchestrator Principle

The main agent should **coordinate, not execute**. Once the main context fills, everything it coordinates degrades:

- Main agent → holds the plan, routes work, synthesizes results
- Skills → bring in expertise for specific task types (`context: fork` keeps even that isolated)
- Subagents → do heavy lifting in clean isolated contexts

A polluted orchestrator is a failure mode. The art is knowing when to delegate.

---

## Decision Tree

```
What do I need?
│
├─ Simple state change (switch model, clear context, check status)
│   └─ Command  →  /clear  /model  /mcp  /doctor
│
├─ Complex workflow with best-practice judgment
│   └─ Skill  →  /commit  /review-pr  /ce-work  /bsearch
│       └─ Add context: fork to isolate from main context
│
└─ Needs specialized tools, isolation, or parallel execution
    └─ Subagent  →  Task tool (foreground or background)
        ├─ Independent tasks?  →  Launch in parallel
        └─ Dependent tasks?    →  Chain sequentially
```

---

## Talking Points

- "The `description` field is the routing mechanism — it's how Claude decides which skill applies to your request. A vague description means the skill gets ignored. A precise one means it fires automatically."
- Live demo: `/bsearch` in this repo — a markdown file becomes a skill, launches a background Haiku subagent, saves to `raw_research_lookups/`, main session stays unblocked. All three T2 concepts visible at once.
- "You don't need Opus to grep files. A Haiku background subagent for research is faster *and* cheaper than running the same search serially in your main Sonnet window."
- The `context: fork` field is underused — it's the built-in way to get skill-invoked subagent isolation without writing any orchestration code.

---

## Speaker Notes

- The `.claude/commands/` vs `.claude/skills/` distinction can be mentioned briefly — they work the same, `skills/` adds features for complex cases
- Don't get into the full frontmatter schema — show the 3-4 fields that matter and move on
- The thin orchestrator principle is the conceptual link to Section 2 (GSD and CE both implement it explicitly — come back to it there)
- Confirmed fact: `context: fork` is ignored when skills are invoked via the API (not the CLI) — flag as a gotcha for developers building on top of CC

---

## Visual / Layout Suggestion

**Decision tree as a diagram** — branching from "what do I need?" into three paths with examples at each leaf.

**Or:** Two-column layout: "Skills" (invoke expertise) left, "Subagents" (isolate work) right, with thin orchestrator principle as a unifying footer. Show the context cost contrast — main context filling up vs. subagent summary landing cleanly.
