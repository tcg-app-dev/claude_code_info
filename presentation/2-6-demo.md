---
section: 2.6
title: "Demo: Section 2 in Action"
type: demo
---

# Demo: Section 2 in Action

## Core Message
Show the framework choice as a real decision, not an abstract concept. The audience should see what it looks like to reach for GSD vs. CE — and why it matters.

---

## Choose One Demo Track

**Track A — GSD spec-writing** (recommended if the audience is less technical or if time < 10 min)
Demonstrate how a GSD spec changes what you hand to the agent — concrete, visible, immediately applicable.

**Track B — `/ce-plan` or `/ce-work` on this repo** (recommended if the audience is practitioners or wants to see a full autonomous run)
Show CE's planning skill on a real task in this repo — demonstrates the framework reading the codebase before planning, not just generating generic steps.

---

## Track A: GSD Spec-Writing (8–10 min)

### Setup
Pick a real task from this repo — e.g., "add a synthesis skill that converts raw research files to outline sections."

### Beat 1: Direct prompt (2 min)
Type the unstructured version: `"Add a synthesis skill to the knowledge pipeline"`
- Show the output — vague, probably wrong in some dimension
- Ask: "What's missing?"

### Beat 2: Build the GSD spec live (4–5 min)
Walk through the six areas out loud while typing:

```
## Commands
# Run the skill:
/bsearch <topic>
# Verify synthesis happened:
grep -r "status: synthesized" raw_research_lookups/

## Testing
No automated tests for this — manual verification only (document explicitly)

## Project Structure
raw_research_lookups/<topic>.md  → input
OUTLINE.md                       → output (append to relevant section)
WORKING_LOG.md                   → log the synthesis decision

## Success Criteria
- raw_research_lookups/<topic>.md has status: synthesized
- OUTLINE.md section X contains at least 3 new bullet points from the research
- WORKING_LOG.md records what was synthesized and why

## Edge Cases
- What if the research overlaps with an existing section?
- What if the research contradicts existing outline content?

## Verification Criteria
grep "status: synthesized" raw_research_lookups/<topic>.md
diff OUTLINE.md OUTLINE.md.bak | wc -l  # at least 10 lines changed
```

### Beat 3: Hand the spec to Claude (1–2 min)
Run the spec version of the prompt. Show how the output changes.
Key point: "The spec didn't add more capability — it added clarity. The model could have done this the first time. It just didn't know what you wanted."

---

## Track B: `/ce-plan` or `/ce-work` (8–12 min)

### Beat 1: Show the starting point (1 min)
Open this repo's `CLAUDE.md` and `OUTLINE.md`. Show the current state of Section 3 (stub).
"We're going to ask CE to plan the work for Section 3."

### Beat 2: Run `/ce-brainstorm` or `/ce-plan` (5–7 min)
```
/ce-plan "Flesh out Section 3 of the presentation outline on self-maintaining knowledge bases"
```
- Watch CE read `CLAUDE.md`, `OUTLINE.md`, and `questions_and_subjects/knowledge-base.md` before generating the plan
- Show that the plan references actual file paths and existing content — not generic advice
- Point out the guardrails structure: what's bounded, what the executor decides

### Beat 3: Contrast with a generic response (1–2 min)
Show what a plain prompt produces: `"Help me flesh out Section 3 on self-maintaining knowledge bases"`
Generic output — no reference to this repo's structure, no guardrails, no specificity.
"Same model. Same task. Different structure."

### Beat 4: Highlight the compounding part (1–2 min)
After the plan runs, show what a `/ce-compound` invocation would add to `docs/solutions/`.
"The plan that just ran? CE would capture its approach as a reusable pattern. Next time someone asks CE to plan a presentation section, this plan is in the knowledge base."

---

## The Closing Point for Section 2

The framework choice is itself a decision that belongs in a spec. And it changes the entire shape of what the agent can do autonomously:
- No framework: Claude does something. Quality varies.
- GSD: Claude executes against verifiable criteria. Context stays clean.
- CE: Claude gets better each cycle. The codebase compounds.

---

## Pre-Demo Checklist

- [ ] CE plugin installed and all skills available (`/compound-engineering:ce-plan` fires cleanly)
- [ ] Task for Track A ready — picked and understood before the talk
- [ ] For Track B: `OUTLINE.md` Section 3 is in stub-only state (don't pre-fill it)
- [ ] Terminal font readable from the back of the room
- [ ] Have fallback recording if live CE run takes too long

---

## Contingency

If the CE run hangs or produces bad output:
- Fall back to Track A — spec-writing is faster, more controllable, and arguably more practical for the audience
- Track A failure mode: have a pre-written spec ready to paste rather than typing live

---

## Visual / Layout Suggestion

No slides — full terminal. Consider split screen for Track B: left = Claude Code session, right = the files being updated in real time.
