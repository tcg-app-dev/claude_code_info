---
section: 3.2
title: Structure — Minimum Viable KB
type: feature
---

# Structure — Minimum Viable KB

## Core Message
The schema is the product. Individual pages are secondary to the structural rules that keep them coherent.

---

## Slide Content

**Minimum viable structure** — the pieces that prevent chaos as content grows:

```
project/
├── raw_sources/          # Immutable. Frontmatter required. Never edited.
├── imported_research/    # Vetted prior work. Same rules as raw_sources.
├── docs/                 # Compiled wiki — synthesized, cross-referenced
│   └── solutions/        # Categorized, searchable solution library
├── CLAUDE.md             # Schema / governance — operating rules for agents
├── WORKING_LOG.md        # Auditable history of ingest operations
└── KNOWLEDGE_INDEX.md    # (optional) Manifest: page titles, owners, status, link counts
```

**Frontmatter is the structural backbone:**
Every raw source file needs it:
```yaml
---
title: <topic>
date_captured: <ISO date>
source: <agent | manual | imported>
status: raw | synthesized | deprecated
relevant_sections: [3.1, 3.2]
---
```
The `status` field is the key — it's a one-way gate. `raw` → `synthesized` → `deprecated` tracks the lifecycle and prevents redundant work.

**Schema / governance document (CLAUDE.md):**
- Defines the layers and their rules
- Specifies who can write where and under what conditions
- Encodes routing logic: "if a topic overlaps with an existing raw file, synthesize from it before running new research"
- Without this, you have files but no KB — structure without rules degrades to chaos

**Index / manifest file:**
Optional but high-value once the KB grows past ~30 pages:
- Page title, owner, last-verified date
- Status (raw / synthesized / deprecated)
- Inbound link count (surfaces orphans and hubs)
- Relevant sections / tags

---

## What Doesn't Scale

**Flat file dumps**: No frontmatter, no status tracking, no structural rules. Works for one person for one month.

**Nested folders without convention**: Deep hierarchies that look organized but have no traversal rules — agents can't navigate them reliably; humans can't either after 6 months.

**"Anyone can write anywhere"**: Without governance rules in the schema doc, contributions don't follow the structure. The schema degrades by drift.

---

## The Organizing Principle

**One canonical page per concept** — not many partial pages on the same topic.
- Fragmentation is the entropy attractor for knowledge bases
- Every time a new file is created for a topic that already has a page, the partial pages accumulate and contradict each other
- Deduplication and canonical routing are functions of the schema, not the content

---

## Speaker Notes

- Show this repo's file structure as the concrete example — audience can map every point to what they see on screen
- The `status` field lifecycle is worth spending time on — it's the single most important structural rule in this repo
- The schema-as-product framing is memorable: "the files are replaceable; the structure that keeps them coherent is the real asset"

---

## Thin Areas (Research Gaps)

- **KNOWLEDGE_INDEX.md in practice**: Described as high-value past 30 pages, but what does it actually look like? No example exists in current research or this repo.
- **Nested CLAUDE.md / AGENTS.md in a KB context**: The nesting pattern from Section 1 (subdirectory-level instructions) applies here too, but the interaction between KB governance and project governance isn't documented.

---

## Visual / Layout Suggestion

File tree diagram (left) + frontmatter example (right). Emphasize the status field as the one-way gate.
Below: the schema document as the glue — arrows from CLAUDE.md to each layer showing what rules govern what.
