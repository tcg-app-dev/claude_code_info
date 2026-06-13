---
section: 2.5
title: Using GSD and CE Together
type: synthesis
---

# Using GSD and CE Together

## Core Message
GSD and CE answer different questions. GSD: how do I execute this task well? CE: how do I get better at tasks over time?

---

## Slide Content

**The complementary split:**

| | GSD | Compound Engineering |
|---|---|---|
| Scope | Current task | Across tasks |
| State | Stateless per phase (fresh contexts) | Stateful (context accumulates deliberately) |
| Core question | What am I building and how do I verify it? | What did I learn and how do I keep it? |
| Time horizon | This feature | This codebase, over months |
| Output artifact | Working, verified feature | Richer knowledge base, faster next cycle |

**Using them together — the practical pattern:**

1. **Before the project**: Use CE to establish `CLAUDE.md` conventions, `STRATEGY.md` anchor, and initial `docs/solutions/` from any prior work
2. **Per feature**: Run GSD's Discuss → Plan → Execute → Verify — spec quality, context isolation, verifiable output
3. **After the feature**: Run `/ce-compound` to extract what was learned — patterns, edge cases, constraints — into `docs/solutions/`
4. **Next feature starts richer**: CE's knowledge base means GSD's Execute agent has project-specific context to draw on

**The three-tier model ties them together:**
- T1 (`CLAUDE.md` / `AGENTS.md`): CE codifies patterns here; GSD's locked decisions live here
- T2 (skills, subagents): GSD's specialist phases and CE's skill set are both T2 patterns
- T3 (`docs/solutions/`, MCP servers): CE's solution library is a T3 knowledge store; GSD's research subagents query it

---

## The Signal for Which to Reach For

- **One-shot delivery with a clear success criteria** → GSD; overhead justified by phase isolation and spec rigor
- **Ongoing work where institutional knowledge accumulates** → CE; compounding ROI grows with each cycle
- **Most real product work** → both; GSD's execute/verify discipline inside CE's plan/compound loop

---

## The Clearest Framing

**GSD is the strategic layer** — decomposes what to build into verifiable, observable sub-goals; top-down clarity.
**CE is the architectural layer** — composes specialized agents to implement each sub-goal; modular, accumulated expertise.
**Hybrid is most robust** — GSD governs the mission and acceptance criteria; CE delivers the work and captures what was learned; `/ce-compound` closes the loop.

The distinction in one sentence: *GSD optimizes the intra-session quality curve (hour N = hour 1 quality); CE optimizes the inter-session cost curve (feature N cheaper than feature N-1).*

---

## Speaker Notes

- The "stateless vs. stateful" contrast is the clearest single-sentence way to explain the difference
- This is also a natural place to call back to the three-tier model from Section 1 — it unifies the whole talk
- If time is short, this slide can be cut or condensed — the audience has enough with the individual framework slides to understand the combination

---

## Thin Areas (Research Gaps)

- **Worked example of the combined pattern**: The theory is clear; a concrete "we ran GSD for feature X, then ran /ce-compound, and here's what the docs/solutions/ entry looked like" would make this much more memorable.
- **Friction points**: Are there known cases where GSD and CE conflict (e.g., GSD's fresh context vs. CE's stateful accumulation)? Understanding the failure modes of combining them would strengthen this section.

---

## Visual / Layout Suggestion

Timeline diagram: CE sets up the base → GSD handles feature A → /ce-compound extracts → GSD handles feature B (richer context) → repeat.
Shows the asymmetry: CE is the longitudinal layer; GSD is the per-task layer.
