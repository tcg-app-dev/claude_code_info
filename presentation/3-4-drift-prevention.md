---
section: 3.4
title: Drift Prevention — Keeping It Coherent
type: feature
---

# Drift Prevention — Keeping It Coherent

## Core Message
Drift is entropy — it happens by default. Coherence requires active maintenance. The question is whether that maintenance is lightweight and systematic, or heavy and reactive.

---

## Slide Content

**What drift looks like:**
- Two files claim incompatible things about the same topic
- A page references a decision that was reversed three months ago
- An agent cites research that's been superseded by newer work
- Orphan pages accumulate — files with no inbound or outbound links

**The drift prevention tools:**

**1. Lint passes** (the most scalable mechanism)

LLMs can do in seconds what humans cannot do manually at scale — check every page for:

| Check | What it catches |
|---|---|
| **Contradictions** | Two pages claiming incompatible facts |
| **Stale claims** | Assertions not re-verified past a freshness window |
| **Orphan pages** | No inbound or outbound links |
| **Schema drift** | Missing required frontmatter, wrong status values |
| **Data gaps** | Known questions with no documented answers |

**2. Typed relationship edges** (structural drift detection)

Rather than just linking A → B, typed edges enable automated reasoning:

| Edge | Meaning |
|---|---|
| `extends` | B builds on A without contradiction |
| `contradicts` | Flag for resolution |
| `supersedes` | Archive A, redirect references to B |
| `supports` | B provides evidence for A |
| `deprecates` | Lower A's confidence, warn readers |

**3. Provenance tracking** (per-claim traceability)

Every claim should have:
- Source URL / file
- Date captured
- Confidence level (0–1)
- Last re-verification timestamp

This makes errors traceable: if a claim is wrong, you know exactly which source it came from and when it was ingested.

**4. Confidence-gated automation**

Three tiers:
- **High confidence (≥0.8)**: Auto-deploy to the output layer
- **Medium (0.5–0.8)**: Queue for human review before integration
- **Low (<0.5)**: Halt — do not integrate without explicit approval

---

## Maintenance Cadence

**Weekly**: Lint for contradictions, stale claims
**Monthly**: Orphan detection, ownership review
**Quarterly**: Full schema audit, archiving deprecated content

For small/solo KBs (like this repo): a pre-synthesis check is sufficient — "before adding new material, check for existing content that would conflict or overlap."

---

## The Garbage Collection Principle (From CE's Failure Case)

Compound Engineering provides the clearest empirical illustration of drift in action:
- One team accumulated 200 contradictory rules and 40 stale skills by skipping garbage collection
- Result: developers spent more time arguing with the rules than building → **negative returns**
- The lesson applies directly to knowledge bases: a KB without active pruning becomes a friction generator, not a knowledge asset
- **Codification without garbage collection is compounding liability, not compounding value**

The same principle applies to this repo:
- Raw files marked `status: synthesized` are effectively archived — never re-edit them
- OUTLINE.md sections that contradict each other need reconciliation, not just appending
- WORKING_LOG.md entries that record superseded decisions should be noted as superseded

---

## In This Repo Specifically

The drift prevention mechanisms here are lightweight but explicit:
- **One-way gate**: `raw → synthesized` status transition; once synthesized, the raw file is the source of record
- **WORKING_LOG.md**: every synthesis decision is logged — if a contradiction is later found, the log shows when it was introduced
- **Coherence check protocol**: before adding new content, check `imported_research/` first (higher trust), then `raw_research_lookups/`, note overlaps
- **No automated lint**: at this scale, manual adherence to CLAUDE.md rules is sufficient — but as the KB grows, a Claude-powered lint pass becomes the natural next step

---

## Speaker Notes

- The 18–24 month failure timeline from 3.1 connects here: the reason KBs fail isn't poor initial content — it's that drift accumulates without detection mechanisms
- The lint pass concept is where Claude Code becomes the tool — not just for writing, but for maintaining. An LLM lint pass is a genuinely new capability (humans can't check 200 pages for contradictions manually)
- Be honest about what's actually implemented in this repo vs. what's aspirational tooling

---

## Thin Areas (Research Gaps)

- **LLM-powered lint in practice**: What does the actual lint prompt look like? What tools or commands run it? This is the most valuable missing piece — a concrete script or skill that runs drift detection would make this immediately actionable.
- **Typed edges in Markdown**: The research describes typed relationship edges but all examples are in graph DB / knowledge graph contexts. How do you implement typed edges in a flat Markdown KB? YAML frontmatter with `extends: [file.md]`? Not specified.
- **Confidence scoring in practice**: The 0–1 confidence scale is well-described conceptually but there's no example of what a page with confidence 0.6 looks like vs. 0.9.

---

## Visual / Layout Suggestion

Two columns: left = "Drift mechanisms" (how drift happens), right = "Prevention mechanisms" (what counteracts each). Matched pairs.
Bottom: the maintenance cadence as a simple calendar — weekly / monthly / quarterly with what runs at each level.
