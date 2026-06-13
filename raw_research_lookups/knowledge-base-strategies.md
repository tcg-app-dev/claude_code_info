---
title: Knowledge Base Strategies and Self-Maintaining Patterns
date_captured: 2026-06-11
source: general-purpose / haiku / bsearch
status: synthesized
relevant_outline_sections: [3.1, 3.2, 3.3, 3.4, 3.5]
---

# Knowledge Base Strategies and Self-Maintaining Patterns

## 1. Structural Principles

### Three-Layer Architecture
- **Layer 1 — Immutable Raw Sources**: Never edited post-ingestion. Single source of truth. Provides foundation for all derived content. Examples: `raw_research_lookups/`, `imported_research/`.
- **Layer 2 — Compiled Wiki**: Synthesized, cross-referenced, integrated content. Built from Layer 1 but maintained separately. The "working knowledge" layer.
- **Layer 3 — Schema / Governance**: Behavioral rules embedded in schema documents (CLAUDE.md, AGENTS.md). Defines what valid content looks like, how it flows, who owns what.

### Schema as Governance
- Schema documents are behavioral — they define routing rules, quality standards, ownership, and allowed relationships.
- Without schema governance, knowledge bases degrade predictably: orphan pages accumulate, contradictions go undetected, provenance is lost.
- The schema IS the product long-term — individual pages are secondary to the structural rules that keep them coherent.

### Minimum Viable Structure (Karpathy-inspired)
- Immutable sources directory with frontmatter tracking (title, date, source, status)
- Compiled wiki or output layer
- Schema/governance doc (CLAUDE.md-equivalent)
- Index or manifest file (navigational structure)
- Change log (auditable history of ingest operations)
- Lint rules (validation criteria for each layer)

### Key Insight: Raw Sources Never Modified
- Once ingested, raw sources are never edited — they're the permanent record of what was captured and when.
- All synthesis and curation happens downstream. This makes errors traceable and allows re-synthesis.

---

## 2. Health-Checking & Maintenance

### Lint Passes
KBs require automated lint passes to stay coherent at scale. Humans cannot manually check 1,000+ pages for contradictions — LLMs do it in seconds.

Lint pass targets:
- **Contradictions**: Two pages claiming incompatible facts
- **Stale claims**: Assertions that haven't been re-verified past a freshness window
- **Orphan pages**: Pages with no inbound or outbound links; likely duplicated or forgotten
- **Missing cross-references**: Topic A discusses topic B but doesn't link to it
- **Schema drift**: Pages that violate structural rules (missing required frontmatter, wrong status values)
- **Broken links**: External URLs that 404 or have drifted content
- **Data gaps**: Known questions with no documented answers

### Index / Manifest Files
Good index files track:
- Page title, owner, last-verified date
- Confidence level (0–1)
- Inbound link count (hubs vs. orphans)
- Status (raw, synthesized, deprecated)
- Relevant sections / tags

### Auditable Trails
Every ingest operation should be logged: what was ingested, from where, when, who triggered it, and what it updated. This enables:
- Tracing back errors to specific ingest events
- Understanding what changed between versions of a knowledge claim
- Auditing who introduced a contradiction

### Maintenance Cadence
- **Weekly**: Lint for contradictions, stale claims, broken links
- **Monthly**: Orphan detection, ownership review
- **Quarterly**: Full schema audit, structural review, archiving deprecated content

---

## 3. Ingestion Patterns

### Supervised vs. Batch
- **Supervised ingestion** (one source at a time): High coherence, slow, doesn't scale. Best for high-stakes or ambiguous sources.
- **Batch ingestion** (many sources at once): Fast, scales, but requires robust lint to catch contradictions introduced in parallel.
- **Hybrid (recommended)**: Batch for speed + immediate automated lint + high-confidence auto-resolution + ambiguous issues escalated to human review.

### Closing the Loop
Query misses → logged gaps → aggregated patterns → research questions filed → new sources ingested → future queries succeed. The feedback loop is what makes a KB self-improving rather than just growing.

### Multiple Wiki Pages per Source
A single source should update multiple pages:
- A blog post about "Knowledge Graphs for Enterprise" should update: concept page (knowledge graphs) + use case page (enterprise KB) + trends page + backlink index
- Prevents fragmentation where a topic lives in 3 different partial documents instead of one authoritative page

### Preventing Fragmentation
- Canonical pages for each concept — one authoritative page per concept, not many partial ones
- Cross-reference discipline — every time concept A is mentioned on page B, link back to A's canonical page
- Deduplication passes — lint step that identifies near-duplicate pages and flags for merge
- Semantic chunking — ingest at the level of coherent concepts, not arbitrary paragraph boundaries

---

## 4. Semantic Integrity & Drift Prevention

### Typed Relationship Edges
Rather than just linking A → B, typed edges carry semantic meaning that allows automated reasoning:

| Edge Type | Meaning | Automated behavior |
|---|---|---|
| `extends` | B builds on A without contradicting it | Safe to merge |
| `contradicts` | A and B claim incompatible things | Flag for resolution |
| `supersedes` | B replaces A | Archive A, redirect references |
| `supports` | B provides evidence for A | Increase A's confidence |
| `depends_on` | A requires B to make sense | Check B before relying on A |
| `deprecates` | A is outdated by B | Lower A's confidence, warn |
| `requires_verification` | Claim needs re-checking | Add to lint queue |

### Provenance Tracking
Every claim requires:
- Source URL
- Date retrieved
- Extraction method (manual, agent, automated scrape)
- Confidence level (0–1)
- Last re-verification timestamp

This makes errors traceable: if a claim is wrong, you know exactly which source misled you and when it was ingested.

### Confidence-Gated Automation
Three tiers based on confidence:
1. **High confidence (≥0.8)**: Auto-deploy to the compiled wiki
2. **Medium confidence (0.5–0.8)**: Batch queue for human review before integration
3. **Low confidence (<0.5)**: Halt + escalate; do not integrate without explicit approval

This prevents cascading errors: low-confidence claims never silently poison the knowledge base.

### Drift Detection Mechanisms
- **Semantic drift**: Embed pages periodically; flag pages with large embedding delta from their last check
- **Temporal drift**: Track source timestamps; flag pages whose sources haven't been re-verified in >X months
- **Schema drift**: Validate pages against schema rules; flag violations
- **Link health drift**: Crawl all links on a schedule; detect broken or significantly-changed references
- **Reconciliation**: When drift is found, trace contradiction to sources → mark loser deprecated → preserve audit trail → update all references

---

## 5. This Repo as a Demo

### Layer Mapping
- **Layer 1 (Immutable Raw Sources)**: `raw_research_lookups/` and `imported_research/` — frontmatter tracks title, date, source, status, relevant_outline_sections; never edited post-creation
- **Layer 2 (Compiled Wiki)**: `OUTLINE.md` — synthesized content, cross-referenced to outline sections; updated as research matures
- **Layer 3 (Schema/Governance)**: `CLAUDE.md` — defines the knowledge pipeline, file purposes, workflow rules, and quality standards

### Index & Log
- `WORKING_LOG.md` provides the auditable trail — decisions made, sessions completed, what changed and why

### Maintenance Workflows
- **Post-research pass**: After each raw research file is created, synthesize into OUTLINE.md and mark `status: synthesized`
- **Post-outline pass**: After outline changes, check for contradictions with existing content, log decisions in WORKING_LOG.md
- **Coherence check**: Before adding new content, check for overlap with existing raw/imported files; note overlaps in WORKING_LOG.md

### Meta-Story for the Audience
This presentation is itself a self-maintaining knowledge base:
- The audience can see the raw research files and trace any claim back to its source
- The CLAUDE.md governs how research flows into the outline
- The WORKING_LOG.md shows every decision that shaped what they're hearing
- Any claim can be tested live: "where did that number come from?" — pull up the raw file, trace the provenance

---

## 6. Beyond the Questions: Advanced Findings

### Real-World KB Systems

**Obsidian**
- Local-first markdown, fast graph visualization
- Risk: orphan pages accumulate without structure
- Improved by: typed-links plugin, consistent tagging, regular graph review
- Sweet spot: personal PKM, small teams, loosely-connected info

**Roam Research**
- Networked thought, serendipitous connections via bidirectional links
- Risk: fragmentation across nested blocks; hard to lint
- Good for: fast capture, connecting disparate ideas

**Logseq**
- Open source, good visualization, block-based
- Risk: schema flexibility → inconsistent tagging over time
- Improved by: validation plugins, enforced tag vocabularies

**Corporate Knowledge Bases (Confluence, Notion, etc.)**
- Anti-patterns that cause degradation:
  - Stale documentation with no ownership or last-verified dates
  - Duplicate pages (multiple sources of truth for same topic)
  - Broken links (no automated link health checks)
  - Orphan pages (no links in or out)
  - No provenance (who wrote this, when, based on what)
  - No governance (anyone can write anything anywhere)
- **Critical stat**: 67% of users permanently avoid a knowledge source after one incorrect result

### Drift Case Studies

**Successful KBs** (long-lived, high-trust):
- Immutable raw sources from the start
- Regular verification cycles with explicit ownership
- Schema enforcement with tooling
- Feedback loops that make every miss improve future coverage
- Example: Atlassian Confluence with strong governance = 95%+ user trust vs. 60% for ungoverned

**Failed/Degraded KBs**:
- Common pattern: grows fast initially, then maintenance burden outpaces contribution, then decay
- Typical failure timeline: 18–24 months after initial build without active governance
- Key failure modes: stale docs with no owners, duplicate pages with conflicting content, lack of provenance, no lint discipline

### Knowledge Graphs vs. Flat Markdown

| | Flat Markdown | Knowledge Graph (RDF/SPARQL) |
|---|---|---|
| Best for | Small teams, high-velocity, loosely-connected | Large KBs (1000+ pages), automation-needing orgs |
| Strengths | Simple, fast, readable, low setup | Powerful queries, typed relationships, semantic reasoning |
| Weaknesses | Hard to lint at scale, no typed edges | High modeling cost, steep learning curve |
| Contradiction detection | Manual or LLM-assisted | Automated via SPARQL constraints |

**Hybrid approach** (recommended for AI-era KBs): Markdown for narrative, structured YAML frontmatter for typed relationships, a compilation layer that builds the graph from markdown.

### Multi-Team Knowledge Sharing

- **Ownership by topic/domain**: Clear accountability, single points of failure (owner leaves → area degrades)
- **Ownership by page**: Distributed, requires clear handoffs when owners change
- **Shared ownership with verification cycles**: Distributes knowledge, prevents single points of failure
- **Federated KBs with consensus**: Team A proposes, Team B cross-reviews, negotiate, approve atomically
- **Key principle**: Shared ownership without explicit cycles degrades to no ownership over time

### Tooling & Automation

- **LLM-powered lint**: Scans pages for contradictions, unclear writing, missing citations; flags for human review
- **Automated index generation**: Manifest listing pages, owners, last-verified, inbound link counts; flags orphans and hubs
- **Ingestion pipelines**: Supervised with auto-conflict detection; batch with async validation; continuous sync from external sources
- **Change log automation**: Every KB change logged with timestamp, author, summary; lint operations tracked; weekly summaries generated

---

## Sources

- [Build Karpathy's Self-Updating AI Knowledge Base](https://startupgtm.substack.com/p/self-updating-ai-wiki-knowledge-base)
- [The Schema Is the Product: Karpathy's LLM Wiki Architecture](https://cozypet.github.io/llm-wiki-schema/)
- [How to Build Karpathy's LLM Wiki](https://blog.starmorph.com/blog/karpathy-llm-wiki-knowledge-base-guide)
- [LLM Wiki v2 Extensions](https://gist.github.com/rohitg00/2067ab416f7bbe447c1977edaaa681e2)
- [Data Provenance and Knowledge Bases](https://truescreen.io/articles/digital-provenance-definition-source-authenticity/)
- [Atlassian Single Source of Truth](https://www.atlassian.com/work-management/knowledge-sharing/documentation/building-a-single-source-of-truth-ssot-for-your-team)
- [Knowledge Graph Typed Relationships](https://github.com/Querulantenkind/obsidian-typed-links-plugin)
- [Why Knowledge Bases Become Outdated](https://startup-house.com/blog/why-knowledge-base-content-becomes-outdated)
- [Self-Learning AI Feedback Loops](https://www.sprinklr.com/blog/building-self-learning-loop-in-agentic-ai/)
- [Wiki vs Knowledge Base Structures](https://plane.so/blog/wiki-vs-knowledge-base-which-should-teams-use)
- [Knowledge Base Ingestion Patterns](https://howaibuildthis.substack.com/p/the-challenging-journey-of-building)
