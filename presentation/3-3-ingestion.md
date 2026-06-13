---
section: 3.3
title: Ingestion — How New Information Enters
type: feature
---

# Ingestion — How New Information Enters

## Core Message
A good ingestion pattern closes the loop — misses become questions, questions become research, research becomes knowledge.

---

## Slide Content

**Three ingestion modes:**

| Mode | Speed | Coherence | When to use |
|---|---|---|---|
| **Supervised** (one source at a time) | Slow | High | High-stakes or ambiguous sources |
| **Batch** | Fast | Requires lint | Large volumes of low-ambiguity material |
| **Hybrid (recommended)** | Fast | High | Default — batch + immediate lint + escalation for ambiguities |

**The supervised ingestion pattern in this repo:**
1. Question surfaces in `questions_and_subjects/<area>.md`
2. Research agent runs (`/bsearch`), writes to `raw_research_lookups/<topic>.md` with frontmatter
3. Synthesis pass: check existing files for overlap → synthesize from higher-trust sources first → update output layer (OUTLINE.md)
4. Mark raw file `status: synthesized`
5. Log decision in WORKING_LOG.md

Each step is a deliberate gate — not automation for its own sake, but controlled flow.

**One source → multiple pages:**
A single research file should update *multiple* output pages, not one:
- A raw file on "hooks patterns" updates: the hooks section, the enforcement section, and backlinks to MCP and skills sections
- Prevents fragmentation: topic A living across 3 partial pages instead of one canonical page

**Closing the feedback loop:**
```
Query miss → logged gap → research question → new ingestion → future query succeeds
```
The feedback loop is what makes a KB self-improving rather than just growing. Without it:
- Known gaps accumulate
- Agents repeat the same searches and find the same holes
- The KB grows but doesn't improve

**Preventing fragmentation:**
- Canonical pages for each concept — one authoritative page, not many partial ones
- Before creating a new file: check for an existing page on this topic
- The schema doc (CLAUDE.md) should encode this rule: "check existing files before running new research"

---

## What This Looks Like With Claude Code

The `questions_and_subjects/` → `raw_research_lookups/` → `OUTLINE.md` pipeline in this repo is a supervised ingestion pattern:
- Questions are the open-question layer (cheap to add, no structure required)
- `/bsearch` is the research agent (Haiku subagent, isolated context, writes structured output)
- Synthesis pass is supervised — a human (or Claude with explicit instructions) synthesizes from the raw file into the output layer

The agent doesn't ingest autonomously — the schema rules require supervised synthesis decisions.

---

## Speaker Notes

- This is the "how new information enters" talk — make it feel mechanical and specific, not theoretical
- The feedback loop diagram is worth drawing live: gap → question → research → knowledge → future queries work
- If you showed the `/bsearch` demo in Section 1, call it back here: "Remember the bsearch skill? That's the ingestion step in this pipeline."
- The supervised vs. batch tradeoff is a real judgment call — don't oversell supervision; acknowledge that batch works fine for low-stakes material

---

## Thin Areas (Research Gaps)

- **Batch ingestion with lint in practice**: What does the automated lint step look like? What tool / script runs it? This is described conceptually but no concrete implementation exists in the research.
- **Multi-agent ingestion**: What does a CE-style multi-agent ingestion pipeline look like? `/bsearch` handles one query at a time — how do you parallelize ingestion safely without creating contradictions?
- **Ingestion for dynamic sources**: All current patterns assume static research dumps. How do you handle ingesting from frequently-updated sources (docs, APIs, wikis)?

---

## Visual / Layout Suggestion

The ingestion flow as a pipeline diagram: questions_and_subjects → /bsearch → raw_research_lookups → synthesis → OUTLINE.md.
Below: the feedback loop as a cycle — miss → gap → question → ingestion → hit.
