---
section: 2.2
title: Compound Engineering
type: framework
---

# Compound Engineering

## Core Message
Each unit of engineering work should make subsequent units easier — not harder. CE is the framework that inverts the normal trajectory of a codebase.

---

## The Problem It Solves

Traditional codebases compound *negatively*: complexity grows, velocity drops, institutional knowledge lives in people's heads. The longer you work in a codebase, the harder each feature becomes.

CE inverts this:
- Bug fixes document categories
- Patterns become reusable tools
- Reviews teach the system
- Each cycle starts richer than the last

**The four assumptions CE is built on:**
1. Sessions are stateless by default — learned context evaporates unless explicitly codified
2. Knowledge is repo-local — the repository is the natural boundary for what accumulates
3. Codification feels like a tax — developers resist it, since benefits accrue to future sessions, not the current one
4. Codified knowledge naturally rots — without maintenance, rules become contradictory and stale, turning the asset into a liability

---

## Slide Content

**The four-phase loop** — the ratio matters as much as the order:

| Phase | Ratio | Key skill | What happens |
|---|---|---|---|
| Brainstorm / Plan | 40% | `/ce-brainstorm`, `/ce-plan` | Surfaces edge cases, builds codebase-grounded plan with guardrails |
| Work / Execute | 20% | `/ce-work` | Executes against the plan; bounded scope |
| Review | 20% | `/ce-code-review` | 14 specialized agents run simultaneously |
| Compound | 20% | `/ce-compound` | Extracts learnings; codifies patterns; next cycle starts richer |

**The 40% on planning is intentional.** Most teams invert this and spend 80% executing against a vague spec, then fix downstream.

**The parallel review pipeline — what "review" means in CE:**
- 14 specialized agents fire simultaneously: architecture, security, performance, testing, accessibility, docs, framework conventions, database, integration, API contracts, maintainability, correctness, and more
- Some agents are always-on; others trigger conditionally (security reviewer fires only on auth-related diffs)
- Not a single pass — a parallel specialist team
- Installed via plugin; arrives with CE

**The five codification surfaces** — where knowledge lands:

| Surface | What it holds | Example |
|---|---|---|
| **Instruction files** | General directives, conventions | `CLAUDE.md`, `AGENTS.md` |
| **Skills** | Workflow packages with embedded expertise | `/ce-review`, `/ce-debug` |
| **Hooks** | Deterministic enforcement | Pre-commit formatters, file guards |
| **Subagents** | Specialized review lenses | Security agent, performance agent |
| **Tests / evals** | Intent encoded as executable criteria | Unit tests, acceptance conditions |

**Knowledge compounding mechanism — where the "compound" actually lives:**
- `CLAUDE.md` / `AGENTS.md`: patterns extracted from reviews become agent defaults; your feedback becomes permanent
- `docs/solutions/`: searchable solution library with YAML frontmatter; agents check this before searching the web
- `STRATEGY.md`: product anchor; planning agents read it so features trace to goals — not just "what works" but "what fits"

**The "Ship, Codify, Move On" methodology:**
- Codification is the closing condition for every unit of work, not an optional afterward
- Heuristic: "three corrections from three developers" — when a lesson has been re-learned three times, encode it
- The pattern's failure mode is real: one team accumulated 200 contradictory rules and 40 stale skills by skipping garbage collection — developers spent more time arguing with rules than building, producing **negative returns**
- **Garbage collection is non-negotiable**: a disciplined pruning cadence (quarterly minimum) prevents codification from becoming a liability

---

## When CE Earns Its Setup Cost

| Earns ROI | Wrong fit |
|---|---|
| Complex, long-lived codebases | Greenfield throwaway work |
| Team stability (knowledge accumulates) | Hackathons, short-lived MVPs |
| High-cost mistake environments | Solo experiments |
| Ongoing iterative product work | Single-feature deliveries |

CE as a plugin: 36 skills, 51 agents — installed once, available across all projects. "Adopting CE" is `npm install`, not months of process change.

---

## Speaker Notes

- The 40/20/20/20 ratio is the non-obvious insight — most developers spend the inverse
- The 14-agent review is the most concrete demonstration of what "compound engineering philosophy" looks like in practice: parallel specialized feedback vs. single-pass sequential review
- Emphasize: `docs/solutions/` is the compounding mechanism made tangible — show a real example if the repo has one
- Good pause point: "Notice that the work phase is 20%. Most people treat execution as the main event. In CE, it's the smallest phase."

---

## Evidence

Case studies (n=2 teams): ~60 rules added over 6 months reduced marginal feature cost. Solo developer: 18 rules + 3 skills + 1 hook over a quarter reduced steering needs. Counter-case: team that skipped garbage collection — 200 contradictory rules + 40 stale skills = negative returns. **No controlled experiments exist** — treat these as directional, not empirically proven.

## Thin Areas (Research Gaps)

- **`docs/solutions/` in practice**: What does a mature solutions library look like at 6 months? No concrete example in current research.
- **STRATEGY.md content**: What makes a good STRATEGY.md? The concept is clear but the contents are underspecified.
- **Framework vs. model isolation**: Case studies measure CE + agent together; impossible to isolate the framework's contribution from the model's capability.

---

## Visual / Layout Suggestion

The four-phase loop as a circular diagram with ratio labels (40/20/20/20).
Callout on the right: the compounding artifacts — where each phase outputs (CLAUDE.md, docs/solutions/, STRATEGY.md).
