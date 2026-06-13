---
section: 2.4
title: The Primitives — Patterns Under Both Frameworks
type: concept
---

# The Primitives — Patterns Under Both Frameworks

## Core Message
GSD and CE both implement three underlying patterns. Understanding the primitives makes both frameworks easier to adapt, combine, and debug when they break.

---

## Slide Content

**Pattern 1: Plan → Execute → Verify → Critique (PEVC)**
- The industry-consensus primitive for agentic work
- GSD's Discuss→Plan→Execute→Verify *is* PEVC
- CE's Brainstorm→Work→Review→Compound *is* PEVC
- LangGraph implements it as an explicit cyclical graph; conditional edges route back to Plan/Execute based on Verify output
- Why it matters: without the loop, autonomous agents ship broken output — one-shot execution has no correction mechanism

**The honest cost of PEVC:**
- PEVC adds real overhead — empirically measured at 5–8x increase in tokens and latency vs. single-pass
- Baseline (single agent): ~100k tokens, ~165 seconds per task
- PEVC loop: ~850k tokens, ~900 seconds per task
- The payoff: substantially higher success rate on complex multi-step tasks where single-pass fails
- **Decision rule**: apply PEVC when task complexity justifies the overhead; not every task needs it

**Pattern 2: Thin Orchestrator**
- Main context stays lightweight; delegates to specialized subagents with clean contexts
- GSD: the orchestrator coordinates phases but never edits source files directly
- CE: parallel specialist agents each handle their review domain and report back
- The failure mode: a polluted orchestrator context — once it fills, quality degrades for everything it coordinates
- This is why GSD's Execute phase uses a fresh context, and why CE fires 14 agents rather than one big one

**Pattern 3: Router-First Hybrid**
- Lightweight model for routine tasks; escalate to capable model for complexity
- Haiku handles planning, research, drafting, and routine tasks (35–85% cost reduction)
- Complex or failed tasks escalate to Opus
- Real-world baseline: coding agents spend ~60% of time searching/reading, not writing — context retrieval is the bottleneck, not raw model capability

---

## The Broader Framework Landscape

GSD and CE aren't the only frameworks — they're the ones worth knowing for this context. For reference:

| Framework | Best for | Key trade-off |
|---|---|---|
| **Compound Engineering** | Long-lived codebases, quality-obsessed teams | Thoroughness adds latency |
| **GSD** | Multi-day projects, large parallel features | Structured artifact overhead |
| **Superpowers** | Solo devs needing TDD discipline | Strict TDD slows prototyping |
| **GStack** | Founder-engineers wanting multi-perspective review | 23-role model may be overkill |
| **Spec Kit** | Regulated/contract work requiring auditable specs | Sequential, lacks parallelism |
| **OMX** | Multi-agent Codex CLI teams, mixed providers | Codex-specific, more infrastructure |

**Note**: All framework evidence is case-study or self-reported. No controlled experiments compare frameworks to each other. The strongest empirical result (Agarwal et al., CMU 2025) validates the *autonomous agent paradigm* — Agent-First repos saw +36.25% commits and +76.59% lines added vs. IDE-first repos at +4.01% and +1.01%. But it says nothing about which framework to use. Treat framework selection as a judgment call, not an empirically proven choice.

## Why This Slide Exists

These three patterns appear in every serious agentic framework:
- If you read about a framework you haven't heard of before, you'll recognize which PEVC variant it implements
- If GSD or CE isn't working for your situation, the primitives tell you what to replace
- "The orchestrator is getting too big" → thin orchestrator violation → time for subagents
- "The agent is cycling on the same problem" → the critique loop isn't closing → PEVC repair needed

---

## Speaker Notes

- Keep this slide brief — it's connective tissue, not a main event
- The key payoff: "these aren't two competing frameworks — they're two implementations of the same primitives for different time horizons"
- Good moment to say: "if you walk away with one thing from Section 2, make it the PEVC loop — everything else is an application of it"

---

## Thin Areas (Research Gaps)

- **PEVC in practice without a framework**: What does PEVC look like with plain Claude Code (no GSD/CE plugin)? A minimal example would make this more accessible for people who aren't adopting a full framework.
- **Router-first hybrid mechanics**: The 35–85% cost reduction claim needs a source. Is this measured on CE specifically or a general agentic workflow pattern?

---

## Visual / Layout Suggestion

Three cards side by side:
1. PEVC loop as a cycle diagram
2. Thin Orchestrator as a hub-and-spoke (orchestrator in center, specialists around it)
3. Router-First as a simple decision tree (routine → Haiku, complex → Opus)

Footer: "GSD and CE are applications of these three patterns — not competing frameworks."
