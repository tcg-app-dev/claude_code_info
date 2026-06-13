---
section: 1.1
title: What is Claude Code?
type: intro
---

# What is Claude Code?

## Core Message
Claude Code is not a chatbot or a copilot — it's an **agent that takes actions** in your terminal.

---

## Slide Content

**The shift in what it is:**
- Reads and writes files, runs bash commands, executes tests, manages git
- Works with any editor — the terminal is the interface
- Agent loop: **think → act → observe → repeat**

**The shift in what it enables:**
- Copilot: suggests. Claude Code: executes.
- The same model, but execution changes what's possible — and what's risky.

---

## Settings & Permissions

**Because it executes, not just suggests — permissions matter:**
- Tools are grouped by risk: some auto-allowed, some require approval, some blocked
- **Permission modes**: Default (prompts for risky actions), `--dangerouslySkipPermissions` (fully autonomous, use with care)
- Each tool call can be auto-allowed, ask-required, or denied — configured per tool and per scope

**Config scope hierarchy (highest → lowest precedence):**
1. **Managed** — org-deployed via admin console or MDM; cannot be overridden
2. **CLI flags** — `--model`, `--allowedTools` — single session only
3. **Local project** — `.claude/settings.local.json` — gitignored, personal overrides
4. **Project** — `.claude/settings.json` — team-shared, version-controlled
5. **User** — `~/.claude/settings.json` — personal, applies across all repos

**Key behaviors:**
- Rules from multiple scopes **merge**, not override — a `deny` from any scope wins, even against an `allow` elsewhere
- `/doctor` validates all config files; `/status` shows which scopes are active; `/permissions` shows resolved rules with their source
- `CLAUDE.local.md` and `.claude/settings.local.json` should be in `.gitignore` from day one

---

## Why This Matters (Talking Points)

The biggest misunderstanding with Claude Code is treating it like a better Copilot. It's not. When you tell Copilot something, it produces text. When you tell Claude Code something, it does it — writes the file, runs the test, makes the commit.

That shift from suggestion to execution is what unlocks serious leverage. It's also what introduces new failure modes. The rest of this section is about how to wire it up correctly so you get the leverage without the chaos.

**The gap between casual use and serious leverage** is mostly about three things:
1. Giving it the right context (CLAUDE.md)
2. Giving it the right tools (skills, MCP)
3. Understanding its resource model (context window)

That's what Sections 1–3 of this talk are about.

---

## Speaker Notes

- Open with the terminal, not a browser — visual cue that this isn't a chat product
- Mention: "if you've only used it casually, the next 45 minutes will change how you use it"
- The "agent loop" concept is worth drawing out briefly — it's the mental model everything else builds on
- Transition: "Let's start with the most important thing you can do to set up Claude Code correctly."

---

## Visual / Layout Suggestion

Split slide:
- Left: list of what it does (file I/O, bash, git, tests)
- Right: the agent loop as a simple cycle diagram (think → act → observe → repeat)
- Below: one-liner contrast — "Copilot suggests. Claude Code executes."
