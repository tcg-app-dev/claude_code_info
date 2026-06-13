---
section: 1.9
title: "Demo: Section 1 in Action"
type: demo
---

# Demo: Section 1 in Action

## Core Message
Every concept from Section 1 is live in this repo, right now. The presentation is the demo.

---

## The Meta-Point (State This Up Front)

This repository is a self-maintaining knowledge base about Claude Code best practices — built using Claude Code best practices. The audience isn't watching a toy example. They're watching the actual workflow used to produce this talk.

- **T1**: CLAUDE.md governs the entire pipeline — file purposes, workflow rules, what to do with raw research
- **T2**: `/bsearch` is a skill that launches a Haiku subagent in the background
- **T3**: `raw_research_lookups/` and `imported_research/` are on-disk knowledge, indexed by frontmatter, read on demand
- **The 3-tier model**: visible in the directory structure of this repo

---

## Demo Flow

Target time: **8–10 minutes**. Prefer live over recorded — the spontaneity reinforces that this is a real workflow, not a staged demo.

---

### Beat 1: Open CLAUDE.md (2 min)

**What to show:**
- Open `CLAUDE.md` in the terminal (`cat CLAUDE.md` or editor split)
- Walk the key sections: project overview, key files table, knowledge base flow diagram, "How To Work Here"

**What to say:**
- "This is what Claude reads before I type a single word. Everything else in this session is built on this."
- Point to the knowledge flow diagram: "This isn't documentation about the project — this is the operating manual. Claude can run the entire research-to-outline pipeline from these instructions alone."
- "Notice it's short. Under 100 lines. That's intentional — every line here costs tokens every session."

---

### Beat 2: Run `/bsearch` live (3–4 min)

**What to show:**
1. Open `.claude/commands/bsearch.md` briefly — show that the skill is just a markdown file
2. Run `/bsearch <topic relevant to the talk>` — pick something the audience would find interesting, or use a planted question
3. Show the subagent launch confirmation
4. Continue working while the agent runs in background — **demonstrate that the main session is unblocked**
5. When the notification fires, show the output file in `raw_research_lookups/`

**What to say:**
- "A markdown file in `.claude/commands/` becomes a slash command. That's the entire skill system."
- While subagent runs: "Notice I can keep working. The research is happening in a clean Haiku context — that tool output won't pollute my session budget."
- On notification: "The subagent finished. It wrote its findings to the knowledge base. My main context paid for a 50-token confirmation, not 5,000 tokens of raw research."

**Talking points to weave in:**
- T2 in action: skill invoked, subagent isolated, main context protected
- The `description` field in the frontmatter is what routes Claude to this skill automatically
- This is also a T3 write: the output lands in `raw_research_lookups/` where future sessions can query it

---

### Beat 3: Show context health (1–2 min)

**What to show:**
- Run `/context` — show the token breakdown
- If relevant, show `/compact` behavior or explain the 60% rule

**What to say:**
- "Here's what's actually in my context right now. The system prompt is fixed — I can't change that. CLAUDE.md is the first thing I control. Tool outputs from this session are the fastest-growing part."
- "The habit is to compact at 60%, not 90%. At 90% you've already been working in a degraded state."

---

### Beat 4: Show the 3-tier structure in the repo (1–2 min)

**What to show:**
- Quick `ls` of the repo: `CLAUDE.md`, `raw_research_lookups/`, `imported_research/`, `questions_and_subjects/`, `OUTLINE.md`
- Open one `raw_research_lookups/` file — show the frontmatter (title, date, status, relevant_outline_sections)

**What to say:**
- "T1 is CLAUDE.md. T2 is the `/bsearch` skill and the subagents it spawns. T3 is this directory — a queryable knowledge base, indexed by frontmatter, never pre-loaded."
- "The status field is how Claude knows whether a research file has been synthesized into the outline. This is drift prevention: raw → synthesized is a one-way gate."

---

### Beat 5 (Optional, if time): Config and debugging

**What to show:**
- `/doctor` — quick validation run
- `/status` — show active config scopes

**What to say:**
- "If CC is behaving unexpectedly, these two commands tell you why. `/doctor` validates the config; `/status` shows which scope is winning."

---

## Pre-Demo Checklist

- [ ] `bsearch` skill is working and the subagent launches cleanly
- [ ] Have a good demo topic ready for the live `/bsearch` run (something the audience will recognize)
- [ ] `raw_research_lookups/` has some example files with frontmatter visible
- [ ] `/context` shows a clean-ish session (don't run the demo at the end of a long session)
- [ ] Know your token count going in — don't hit `/compact` unexpectedly during the demo
- [ ] Terminal font size legible from the back of the room

---

## Contingency (If Live Demo Fails)

Have a terminal recording (asciinema or similar) of the full flow ready to play. The key moments to have recorded:
1. Opening CLAUDE.md
2. Running `/bsearch`, watching it dispatch, continuing to work
3. Notification firing, showing output file
4. `/context` breakdown

---

## Visual / Layout Suggestion

No slides needed for this section — the terminal is the visual. Consider:
- Split terminal: left = main session, right = file explorer showing `raw_research_lookups/` updating in real time
- Or: full terminal with clear font, narrate what's happening as you go
