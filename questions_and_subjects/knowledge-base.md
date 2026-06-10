# Investigation Areas: Self-Maintaining Knowledge Base

Raw questions and topics for understanding how to build and maintain knowledge bases that stay coherent over time.

## Structural Principles
- What makes a knowledge base "self-maintaining" vs. one that drifts?
- How do immutable raw sources function as a single source of truth?
- What is the role of a "compiled" wiki layer — pre-integrated cross-references?
- How do schema documents (CLAUDE.md, AGENTS.md) act as behavioral governance?
- What's the minimum viable structure that prevents chaos as content grows?

## Health-Checking & Maintenance
- How do you run "lint passes" on a knowledge base? (contradictions, stale claims, orphan pages, missing refs)
- What should index and log files contain to provide navigational structure?
- How do you maintain auditable trails of all ingest operations?
- How often should you run maintenance cycles, and what triggers them?

## Ingestion Patterns
- Why is deliberate, supervised ingestion better than batch processing?
- How do you close the loop — filing query results back into the wiki?
- Why should each source update multiple wiki pages rather than one?
- How do you prevent fragmentation across different ingestion events?

## Semantic Integrity & Drift Prevention
- What are typed relationship edges? (contradicts, extends, supersedes) — how do they help?
- How does provenance tracking work — tying claims to sources with timestamps?
- What is confidence-gated automation? High-confidence updates go direct; ambiguous ones get flagged?
- How do you detect when two documents have drifted out of sync with each other?

## This Repo as a Demo
- How does this repository demonstrate self-maintaining KB principles?
- What maintenance workflows and review cycles make sense in practice?
- What would a "lint pass" look like on this repo specifically?
- How does new content integrate here without breaking existing coherence?
- What's the meta-story: showing the audience how the presentation itself is maintained?
