---
section: 2.3
title: GSD — Getting Shit Done
type: framework
---

# GSD — Getting Shit Done

## Core Message
Specs are prompts. A GSD spec isn't documentation — it's a structured context injection that determines what the agent can do autonomously.

---

## The Problem It Solves

**Context rot**: output quality degrades silently as context windows fill — well before token limits hit.
- At 50%+ context utilization: agents begin cutting corners
- At 70%+: hallucinations increase, requirements get forgotten
- The symptom: work that was "going great" suddenly starts going sideways

GSD solves this with phase isolation — each phase gets a fresh 200k context window.

**Three theoretical foundations:**
1. **Meta-prompting**: Using structured prompts to orchestrate other prompts, not raw instructions
2. **Context engineering**: Deliberately managing what's in the agent's context at each phase; externalizing state to files
3. **Spec-driven development**: Define what to build in structured specs before any implementation begins

---

## Slide Content

**The six phases — state externalizes between each:**

| Phase | Role | Key output |
|---|---|---|
| **Initialize** | Transform questions into requirements | `REQUIREMENTS.md`, `ROADMAP.md` |
| **Discuss** | Socratic clarification; captures implementation decisions | API shapes, layouts, technical choices locked; ambiguity map |
| **Plan** | Researcher + planner + plan checker subagents | 2–3 atomic, executable tasks per phase |
| **Execute** | Fresh 200k context per executor; parallel waves | Atomic git commit per task |
| **Verify** | Does what was built match the plan? | Pass/fail against measurable success criteria |
| **Ship** | Create PRs, complete milestones | Final integration |

**State that persists across phases (externalized to files, not conversation):**
`PROJECT.md` · `REQUIREMENTS.md` · `ROADMAP.md` · `STATE.md` · `CONTEXT.md`

**What makes this different from just prompting carefully:**
- Execute phase: completely fresh 200k window — no accumulated conversation history
- Tasks run in parallel waves where independent, sequentially where dependent
- Fail-fast in Plan: if the spec is still unclear, it surfaces there — not mid-execution
- Verify answers one question: does this match the spec?
- Spec-first enables parallel execution — specs provide the contract that lets multiple executors run independently

**Six things a good GSD spec covers:**

1. **Commands**: `npm test -- --coverage --watchAll=false` — not "run the tests"
2. **Testing**: framework, what to run, coverage expectations
3. **Project structure**: where source lives, where tests go
4. **Success criteria**: "form validates email format" not "user-friendly form"
5. **Edge cases and constraints**: known failure modes, performance bounds
6. **Verification criteria**: commands the agent runs to *prove* it's done

**Ambiguity handling:**
- Discuss phase scores each area: clear / ambiguous / blocked
- Decision per ambiguous area: clarify now, proceed with documented assumption, or defer to v2
- Planning fails fast rather than hiding confusion until execution

---

## When GSD Earns Its Overhead

| Use | Skip it |
|---|---|
| 5+ features / subsystems | Single-file changes |
| Multi-day sessions | Quick scripts |
| Cross-session collaboration | Well-understood boilerplate |
| Verification complexity | "/gsd:quick" exists for smaller tasks |

---

## Spec Quality Is the Leverage

The spec quality → output quality relationship is linear, not exponential.
- A clear spec with Claude Haiku often outperforms a vague spec with Claude Opus
- Better models amplify good specs — they don't substitute for them
- The return on specification investment vs. model capability investment: likely 10:1 or higher

---

## Speaker Notes

- The context rot framing is underused but resonates with anyone who's had a session go sideways "for no reason" — the reason is usually context degradation
- The six-area spec is the most immediately applicable takeaway — give people something they can use today
- The "better model doesn't fix a bad spec" point connects back to the Conceptual Throughline (91% of failures are interactional, not capability)
- Transition: "So GSD is for the current task. CE is for getting better over time. What happens when you need both?"

---

## Thin Areas (Research Gaps)

- **`/gsd:quick` pattern**: Mentioned as a lighter mode but not well-defined. What does it look like? When does it trigger?
- **State management between phases**: Where does `.planning/STATE.md` live? What's in it? A concrete example file would help.
- **Real example of ambiguity scoring**: The Discuss phase concept is clear; what does the actual output look like? A worked example of an ambiguity map would make this concrete.

---

## Visual / Layout Suggestion

Four-phase pipeline as a horizontal flow with the "fresh context window" emphasis on the Execute box.
Below: the six-area spec as a checklist — something the audience can screenshot and use.
