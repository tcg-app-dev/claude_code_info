---
section: 2.1
title: Why Frameworks Matter for Agent Work
type: concept
---

# Why Frameworks Matter for Agent Work

## Core Message
A framework doesn't organize work — it encodes intent clearly enough for autonomous execution.

---

## Slide Content

**The problem without a framework:**
- Vague requests → mid-task pivots → accumulated context rot → unpredictable output
- "Claude helped me" ≠ "Claude shipped it"
- The gap between the two is almost never a model gap — it's a framework gap

**What a framework actually does:**
- Tells the agent what phase it's in
- Defines what success looks like
- Defines what's out of scope
- Survives handoffs, subagents, and context resets

**The decision tree — which framework to reach for:**

| Signal | Point toward |
|---|---|
| One-shot delivery, clear success criteria | GSD |
| Ongoing feature work, team codebase | Compound Engineering |
| Multiple features (5+), multi-day sessions | Both |
| Greenfield throwaway / hackathon | Neither — direct prompting |
| Bottleneck is clarity (what to build) | GSD's Discuss phase |
| Bottleneck is velocity (how fast to build) | CE's Execute + Compound loop |

---

## The Empirical Case for Structure (One Real Number)

Agarwal et al. (CMU, 2025) — the first rigorous causal study on autonomous coding agents:
- **Agent-First repos**: +36.25% commits, +76.59% lines added
- **IDE-First repos**: +4.01% commits, +1.01% lines added

The caveat: both groups showed ~18% increase in static-analysis warnings and ~39% increase in cognitive complexity. **Autonomous agents deliver velocity; they require quality guardrails.** Frameworks are the guardrails.

---

## Three Questions That Point to the Right Framework

1. **What is your primary failure mode?**
   - Output quality / bugs → Compound Engineering
   - Misaligned intent / wrong thing built → GSD
   - Single-dimension optimization (speed only) → consider role-governance approaches

2. **How long are your working sessions?**
   - Single-session feature → direct prompting or light structure
   - Multi-day, context-exhausting → GSD's phase isolation
   - Persistent, cross-session codebase → Compound Engineering's compounding

3. **What is your organizational context?**
   - Solo developer → lighter structure; Compound's rules + skills layer
   - Small team, long-lived software → CE's compounding knowledge
   - Large parallel operations / formal compliance → GSD's specs + verification

---

## Talking Points

- Frame this transition: "Section 1 was about wiring Claude Code up correctly. Section 2 is about what you actually ask it to do once it's wired up."
- The model doesn't know what phase you're in, what success looks like, or what's out of scope — unless you tell it. A framework is that structure.
- "Better model" is almost never the answer to "why isn't this working." Spec quality is.

---

## Speaker Notes

- This slide is brief on purpose — it's a frame, not a lesson. 2 minutes max.
- The decision tree is the useful deliverable here; consider having it visible as a reference during the GSD and CE slides that follow.
- Transition: "There are two frameworks worth knowing. Let's start with the one that scales."

---

## Visual / Layout Suggestion

Simple 2x2 or decision tree:
- One-shot vs. ongoing on one axis
- Clarity bottleneck vs. velocity bottleneck on the other
- GSD, CE, Both, and Neither land in the four quadrants
