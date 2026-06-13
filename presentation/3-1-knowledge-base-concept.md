---
section: 3.1
title: The Self-Maintaining Knowledge Base
type: concept
---

# The Self-Maintaining Knowledge Base

## Core Message
A knowledge base that isn't actively maintained becomes a liability — not an asset. The goal is a structure where maintenance is built into the workflow, not bolted on after.

---

## The Problem

**Knowledge bases fail in a predictable pattern:**
1. Grows fast initially — team is motivated, content is fresh
2. Maintenance burden outpaces contribution — edits require understanding context
3. Active decay — stale docs accumulate, contradictions go undetected, links break
4. Trust collapses — users stop trusting it, stop updating it, abandon it

Typical failure timeline: **18–24 months after initial build without active governance.**

Critical stat: **67% of users permanently avoid a knowledge source after a single incorrect result.**

**The failure modes that compound:**
- Stale documentation with no ownership or last-verified dates
- Duplicate pages — multiple partial sources on the same topic, none authoritative
- Broken links — no automated health checks
- Orphan pages — no links in or out
- No provenance — who wrote this, when, based on what
- No governance — anyone can write anything anywhere

---

## Slide Content

**What "self-maintaining" actually means:**

Not autonomous — maintenance doesn't disappear. Instead:
- Maintenance decisions are made at **ingestion time**, not retroactively
- Structure makes maintenance **low-effort** rather than high-effort
- Tooling (and agents) handle **mechanical maintenance** — lint passes, orphan detection, link health
- Humans handle **judgment calls** — contradictions, deprecations, scope changes

**The three-layer model:**

| Layer | Role | Example |
|---|---|---|
| **Immutable raw sources** | Permanent record of what was captured and when; never edited | `raw_research_lookups/`, `imported_research/` |
| **Compiled wiki / output layer** | Synthesized, cross-referenced, integrated knowledge | `OUTLINE.md`, `docs/solutions/` |
| **Schema / governance** | Rules embedded in structure; defines what valid content looks like | `CLAUDE.md`, `AGENTS.md` |

**The key invariant:** Raw sources are never modified after ingestion. All synthesis happens downstream. This makes errors traceable and allows re-synthesis from clean sources.

---

## Why This Maps to Claude Code

The three-layer model and the three-tier context model are the same pattern at different scales:
- T1 (CLAUDE.md) = Schema / Governance layer — the operating rules
- T2 (skills, subagents) = the ingestion and synthesis pipeline
- T3 (docs, MCP) = the compiled knowledge layer — queried on demand

Section 3 is about building the T3 layer deliberately — so it stays coherent over time.

---

## Speaker Notes

- The 67% stat is memorable and worth stating aloud — one bad result permanently loses a user
- The failure timeline (18–24 months) helps the audience understand this is a medium-term problem, not a day-one problem
- Good framing: "This isn't a documentation problem — it's a trust problem. A knowledge base that can't be trusted is worse than no knowledge base, because it gives you false confidence."
- Transition: "Let's look at the structure that makes a KB maintainable in the first place."

---

## Thin Areas (Research Gaps)

- **What "self-maintaining" looks like with AI assistance specifically**: The classic KB literature predates LLMs. How does having an LLM-powered lint pass actually change the maintenance economics? This is asserted but not measured.
- **Team-scale examples**: The research covers solo/small-team patterns well. What does a 20-person team's KB look like at the 2-year mark with and without this structure?

---

## Visual / Layout Suggestion

The decay curve: Y-axis = KB trust/utility, X-axis = time. Show the typical trajectory (rises then falls) vs. the governed trajectory (rises slower initially but stays high). The 18–24 month crossover point is the key visual.
