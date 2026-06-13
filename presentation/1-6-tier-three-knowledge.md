---
section: 1.6
title: "T3: Knowledge on Demand"
type: feature
tier: 3
---

# T3: Knowledge on Demand (Never Pre-Loaded)

## Core Message
T3 is where your company's proprietary knowledge lives — structured so Claude can reach for it when needed, without burning context every session.

---

## Slide Content

**The problem T3 solves:**
- The model's training data has a cutoff and doesn't include your internal APIs, schemas, runbooks, compliance rules, or institutional decisions
- Putting it all in CLAUDE.md (T1) costs tokens every session — whether or not the task needs it
- T3 lets you maintain rich, queryable knowledge that stays off the context window until it's actually relevant

**T3 comes in three forms:**

### Form 1: MCP Servers
Standardized protocol ("USB-C for AI") connecting Claude to external systems on demand:
- **Cloud-hosted**: Notion, Confluence, GitHub, Slack, Salesforce — query your existing knowledge platforms
- **Local/disk-based**: Minimal MCP server that reads your `docs/` directory — point it at markdown files, get searchable docs
- **Internal APIs**: Wrap your internal services — staging databases, log aggregators, customer data schemas
- MCP content is **queried**, never loaded — each tool call fetches only what's needed for the current task

### Form 2: On-Disk Documentation
Structured files Claude reads when the task requires them:
```
docs/
├── adr/               ← Architecture Decision Records (the "why" behind decisions)
├── runbooks/          ← Operational procedures, incident response
├── solutions/         ← Solved problems (Compound Engineering pattern)
├── schemas/           ← Data schemas, API specs
└── CONTEXT.md         ← Workflow and pipeline documentation
```
- Key insight: on-disk docs for agents differ from human docs — **frontmatter matters**
- YAML frontmatter with tags, status, and topic makes docs discoverable without loading them all
- `docs/solutions/` pattern: every solved problem becomes a searchable asset for future tasks

### Form 3: Retrieval Systems
For larger knowledge bases where direct reading doesn't scale:
- **Grep-based** (zero cost): keyword search over docs — 2026 consensus is this covers >90% of RAG performance for structured knowledge. Start here.
- **Index files**: `KNOWLEDGE_INDEX.md` mapping topics to doc files — lightweight, human-maintainable, no infrastructure
- **Hybrid RAG** (for large unstructured collections): keyword + semantic rerank — the sweet spot when grep isn't enough
- **Full RAG** ($5–10k/month): embedding-based retrieval — justified only for very large document collections where semantic similarity matters

**Cost/tradeoff quick-reference:**

| Approach | Cost | Maintenance | Best for |
|---|---|---|---|
| Grep / direct read | $0 | Zero | Code, small structured docs |
| Frontmatter-indexed docs | $0 | Low | Internal wikis, runbooks |
| Lightweight MCP (disk) | Low | Low | Medium-sized knowledge bases |
| Cloud MCP (Notion, Confluence) | Medium | Low | Teams already using these platforms |
| Hybrid RAG | $500–1k/mo | Moderate | Large unstructured document collections |

---

## Talking Points

- "You already have the knowledge. The question is whether it's structured so your agent can find it, or buried where it never gets used."
- The on-disk pattern is often underestimated — a well-organized `docs/` with frontmatter can behave like a queryable knowledge base without any infrastructure.
- Enterprise framing: fintech teams put compliance docs in T3. Healthcare teams put HIPAA-sensitive schemas with sensitivity markers in T3. The agent reads them when relevant, ignores them otherwise.
- The "grep beats RAG" finding is real and 2026-current — don't over-engineer. Build the index first, add embedding search only when you can measure it's needed.
- This repo demonstrates T3: `raw_research_lookups/` and `imported_research/` are T3 — indexed by frontmatter, read on demand, never pre-loaded into context.

---

## Speaker Notes

- Show the demo repo structure as a live T3 example — the knowledge pipeline IS a T3 pattern
- MCP slide pivot: the original OUTLINE.md had MCP as its own full section; here it's one form of T3. Worth acknowledging the reframe — MCP is powerful but it's the mechanism, not the concept. The concept is "cold knowledge."
- Good line: "The difference between T1 and T3 is simple: T1 is what every session needs. T3 is what specific tasks need. The better you get at this distinction, the cheaper and faster your agent runs."

---

## Visual / Layout Suggestion

Three-column layout for the three forms (MCP / On-Disk Docs / Retrieval Systems), with the cost table below. Or: a simple diagram showing the knowledge base on the right, Claude on the left, an arrow labeled "queries only what's needed" — contrasting with a T1 arrow labeled "loads everything every session."
