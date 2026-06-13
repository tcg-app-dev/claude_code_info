---
section: 1.8
title: Commands & Workflow Tips
type: tips
---

# Commands & Workflow Tips

## Core Message
Knowing ten commands well beats knowing fifty commands poorly. These are the ones that change how you actually work.

---

## Slide Content

### Context Health

**`/context`** — token usage breakdown by category
Run this before you feel like something's wrong, not after. Shows exactly where your budget is going (tool outputs vs. conversation vs. system prompt).

**`/compact`** — summarizes conversation history, frees token budget
Use at **60% utilization**, not 90%. Quality degrades before you hit limits — proactive compaction keeps sessions sharp. The summary preserves decisions and findings; verbose back-and-forth gets trimmed.

**`/clear`** — wipes conversation, keeps CLAUDE.md
When a session has gone sideways or you're starting a genuinely new task. CLAUDE.md reloads fresh. Use this more than you think you need to.

---

### Recovery

**`/rewind`** (or double-Escape after a response)
Opens a checkpoint menu — restore conversation, code, or both to any prior state. Every prompt creates a checkpoint automatically; they persist across sessions.

**What rewind can't undo:** external side effects — API calls that fired, bash state that changed, database writes. Rewind tracks what Claude changed in files and conversation, not what happened in the world. Git remains the authoritative history for file changes.

---

### Working Modes

**`/plan`** (or Shift+Tab twice) — read-only analysis mode
Claude can explore, reason, and propose — but cannot edit files. Use before handing Claude a complex task to get a plan you can review before execution starts. Cheap way to catch misunderstandings early.

**`/branch`** — fork the conversation
Explores a parallel approach without affecting the main thread. Good for "let me try a different angle" without losing your current state.

**`/goal <condition>`** — set an autonomous completion condition
A lightweight eval model checks after each turn whether the goal is met, then tells Claude to keep going or stop. Lets Claude run longer without babysitting while still having a clear exit condition.

---

### Side-channel Questions

**`/btw <question>`** — overlay conversation with full context, no tool access, no history pollution
The complement to subagents: subagents can act but start empty; `/btw` sees everything but can't act. Use it to ask "is this the right direction?" or "what am I missing?" without spending a full turn or spawning a subagent.

Good for: sanity checks, quick clarifications, checking your own thinking mid-task.

---

### Model Selection

| Model | Use when |
|---|---|
| Haiku | Research, parallel background agents, simple well-defined tasks |
| Sonnet | Default for feature work, code review, most engineering |
| Opus | Novel problems, complex architecture, when Sonnet falls short |

The practical heuristic: if you're about to spawn a subagent to do research or file scanning, use Haiku. You pay less and it's often faster. Save Sonnet/Opus for reasoning, not retrieval.

---

## Talking Points

- **`/compact` at 60%** is the single most underused habit. Most people wait until CC warns them or the session degrades — at that point you've already lost quality for the last 20% of your work.
- **`/plan` before complex tasks** is a force multiplier — 5 minutes of read-only planning catches misunderstandings that would otherwise cost 30 minutes of execution cleanup.
- **`/btw` is underrated** — it's essentially a free "second opinion from yourself" that doesn't cost context. Ask it to critique your approach before committing to it.
- The rewind limitation is worth naming: "It's not git. It tracks the conversation and Claude's file edits. If you ran a bash command that deleted something, rewind won't recover it."
- Model selection as a cost dial: most people are on Sonnet for everything. Haiku subagents for research cuts cost dramatically with minimal quality loss on retrieval tasks.

---

## Speaker Notes

- This slide can be quick — it's a reference, not a concept. Spend 2–3 minutes, don't enumerate every command.
- Lead with the habits that change behavior: `/compact` at 60%, `/plan` before complex tasks, model selection for subagents
- The `/btw` inverse-of-subagents framing is a memorable distinction worth landing
- Transition to the demo: "Let's see several of these in action together."

---

## Visual / Layout Suggestion

Two-column quick-reference card:
- Left: **Context & Recovery** (`/context`, `/compact`, `/clear`, `/rewind`)
- Right: **Working Modes & Questions** (`/plan`, `/branch`, `/goal`, `/btw`)

Model selection as a small table at the bottom. Keep it scannable — this is a reference card, not a paragraph slide.
