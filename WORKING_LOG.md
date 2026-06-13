---
title: Working Log
created: 2026-06-09
last_updated: 2026-06-09
---

# Working Log

Chronological record of sessions, decisions made, and current state. Not a mirror of other documents — only capture decisions and context that would otherwise be lost.

---

## 2026-06-12 — Imported Research Synthesis Pass (Sections 2 and 3 Refinement)

**Sources synthesized:**
- `imported_research/agentic_coding_frameworks.json` → 2.1, 2.2, 2.3, 2.4, 2.5
- `imported_research/agentic_best_practices1.json` + `agentic_best_practices2.json` → 2.4, 2.5, 3.4

**Key additions and corrections:**

*Section 2:*
- CE now includes the four assumptions the framework is built on, and the five codification surfaces (instruction files, skills, hooks, subagents, tests)
- CE garbage collection failure case added as empirical grounding: 200 contradictory rules + 40 stale skills = negative returns — this is the strongest evidence against naive codification
- GSD expanded from 4 phases to 6 (Initialize, Discuss, Plan, Execute, Verify, Ship); state files named (`PROJECT.md`, `REQUIREMENTS.md`, `ROADMAP.md`, `STATE.md`, `CONTEXT.md`)
- Three theoretical foundations for GSD added: meta-prompting, context engineering, spec-driven development
- PEVC cost data added: 850K tokens / 900s vs 100K tokens / 165s baseline (5-8x overhead) — honest cost alongside the benefit
- Agent-First empirical data added to 2-1: +36.25% commits / +76.59% lines added (Agarwal et al., CMU 2025), with the quality caveat (+18% warnings, +39% complexity)
- Evidence gap explicitly noted: no controlled experiments compare frameworks; all evidence is case-study or self-reported
- Framework comparison table added to 2-4 (Superpowers, GStack, Spec Kit, OMX, etc.)
- GSD-as-strategic / CE-as-architectural framing added to 2-5 (the clearest integration framing from the research)

*Section 3:*
- Garbage collection → knowledge base connection added to 3-4: codification without pruning = compounding liability
- The CE failure case provides the clearest empirical argument for active KB maintenance

**Decision:** The imported_research files are now synthesized. Not marking them as `status: synthesized` in their frontmatter since they are JSON (not frontmatter-tagged), but the content has been incorporated.

---

## 2026-06-12 — Sections 2 and 3 Presentation Artifacts Created

**What was done:**
- Created presentation files for Section 2: `2-1-framework-philosophy.md` through `2-6-demo.md`
- Created presentation files for Section 3: `3-1-knowledge-base-concept.md` through `3-5-demo.md`
- Fleshed out OUTLINE.md Section 3 from stubs to full content (matching the level of Sections 1 and 2)
- Marked `knowledge-base-strategies.md` and `tier3-knowledge-base-strategies.md` as `status: synthesized`

**Sources synthesized into Section 3:**
- `raw_research_lookups/knowledge-base-strategies.md` → 3.1, 3.2, 3.3, 3.4, 3.5
- `raw_research_lookups/tier3-knowledge-base-strategies.md` → 3.1, 3.2 (three-layer model, MCP as T3 pattern)
- `questions_and_subjects/knowledge-base.md` → used as question guide for coverage check

**Thin areas flagged (in each presentation file under "Thin Areas"):**

*Section 2 gaps:*
- GSD's `/gsd:quick` mode is mentioned but not defined
- No concrete example of `.planning/STATE.md` content
- GSD's discuss phase "ambiguity map" described but no worked example
- CE `docs/solutions/` at maturity (6 months, real team) — no concrete example
- CE adoption data (36 skills, 51 agents) unverified as actual production use vs. aspirational
- Combined GSD+CE worked example not yet written

*Section 3 gaps:*
- LLM-powered lint: what does the actual lint prompt/script look like?
- Typed edges in flat Markdown (vs. graph DBs): not specified
- Confidence scoring format: no concrete example of what a 0.6 vs. 0.9 confidence claim looks like
- KNOWLEDGE_INDEX.md: described but no example exists
- Team-scale KB examples (20+ people, 2+ years) absent from research
- Ingestion for dynamic/frequently-updated sources not covered

**No blockers. All files clean.**

---

## 2026-06-12 — Plugin Section Added to 1.4

**Change:** Expanded OUTLINE.md section 1.4 with plugin-as-bundle content.

**What was added:**
- Plugin anatomy: installable bundles of skills + agents + hooks + rules + MCP servers
- Namespaced command format (`plugin-name:skill-name`) and why it exists
- CE and GSD as the flagship plugin examples (CE: 36 skills, 51 agents)
- `strictPluginOnlyCustomization` enterprise setting
- Framing: plugins are the *distribution format* that turns manual per-project assembly into a shared team toolkit

**Why this matters for the presentation:**
- Section 1.4 previously used "plugin system" as a vague one-liner then moved straight to architecture layers; the concept was unexplained
- The segue to Section 2 was weak — CE and GSD felt abstract; now the connection is concrete: these are installable plugins with real slash commands and enforced hooks
- The progression is now: individual components (CLAUDE.md, skills, hooks, MCPs) → plugins package them → CE/GSD are the canonical plugin frameworks → Section 2 explains how to use them

**Sources used:** `raw_research_lookups/claude-code-skills-loading-and-best-practices.md` (plugin namespacing, plugin root SKILL.md), `raw_research_lookups/compound-engineering-framework.md` (36 skills, 51 agents), `raw_research_lookups/claude-code-config-scope-hierarchy.md` (Via plugins column, strictPluginOnlyCustomization), `raw_research_lookups/mcp-best-practices.md` (CLAUDE_PLUGIN_ROOT, CLAUDE_PLUGIN_DATA).

---

## 2026-06-09 — End of Session / Pickup Point

**Current state:**
- Sections 1 and 2 of OUTLINE.md are fully fleshed out with real presentation content
- Section 3 (Self-Maintaining Knowledge Base) is still stub-only — this is the next area of work
- The Conceptual Throughline (at bottom of OUTLINE.md) is complete

**What's done:**
- Section 1 (1.1–1.8): fully synthesized from 7 raw research files + imported research + three-tier architecture article
- Section 2 (2.1–2.6): fully synthesized from 3 new research files + agentic_best_practices2.json
- Conceptual Throughline: both "What Better Models Enable" and "What Better Models Don't Enable" are complete
- All raw research files are marked `status: synthesized`

**Next session — Section 3:**
1. Read `questions_and_subjects/knowledge-base.md` to understand open questions
2. Check `imported_research/` and `raw_research_lookups/` for anything relevant to knowledge base structure, drift prevention, ingestion patterns
3. Launch bsearch agents for open areas (self-maintaining knowledge bases, drift prevention, structure/organization patterns, Claude Code as a KB tool)
4. Run synthesis pass into OUTLINE.md 3.1–3.5
5. After Section 3 is complete, do a full outline review pass for consistency and demo flow

**No blockers.** Clean repo state, all agents finished, no pending research.

---

## 2026-06-09 — Section 2 Synthesis Pass

**Files synthesized (all marked `status: synthesized`):**
- `raw_research_lookups/gsd-framework.md` → 2.3 GSD Framework + 2.1 Framework Philosophy
- `raw_research_lookups/compound-engineering-framework.md` → 2.2 Compound Engineering Framework + 2.1, 2.5
- `raw_research_lookups/what-better-models-enable.md` → Conceptual Throughline (both halves)

**Also used:**
- `imported_research/agentic_best_practices2.json` (`design_methodology_comparison` field) → 2.4 Other Patterns + 2.5 Integration framing
  - Key insight from that field: GSD provides the strategic "why" (goal decomposition, verifiable sub-goals), CE provides the architectural "how" (modular specialized agents); the PEVC loop implements GSD principles in practice

**Key framing decisions:**
- GSD and CE presented as complementary, not competing — GSD for spec clarity and context isolation within a task, CE for compounding institutional knowledge across tasks
- "Thin orchestrator pattern" and "router-first hybrid" called out as primitives that underlie both frameworks, not as separate frameworks to choose between
- Conceptual Throughline grounded in the 91%/94%/79% failure statistics from the what-better-models-enable research; these numbers make the "intent clarity is non-negotiable" point empirically concrete
- CE's 14-agent parallel code review used as the worked example of what the compound engineering pattern produces — concrete, specific, memorable

---

## 2026-06-09 — Project Setup

**Decisions:**
- This is a presentation project, not a product — declined product-strategy framing in favor of a simple PROJECT.md (now merged into CLAUDE.md)
- Maintenance model: intentional review cycles, not automated
- Three-section structure: Claude Code Basics, Frameworks, Self-Maintaining KB — each with a live demo
- Memory mechanism deferred; WORKING_LOG.md is the continuity record for now

**Established:**
- Project anchor, outline, and research areas defined
- Knowledge base pipeline: questions → raw research → synthesis → outline
- `questions_and_subjects/` as raw idea dump; `raw_research_lookups/` as unedited agent output
- MCP best practices researched and saved to `raw_research_lookups/mcp-best-practices.md` (status: raw)
- `imported_research/` added for vetted prior work; treat as higher trust than agent lookups

## 2026-06-09 — Parallel bsearch Orchestration [PRESENTATION EXAMPLE]

**What happened:**
- Reviewed `questions_and_subjects/claude-code-mechanics.md` to identify open research areas
- Skipped 5 topics already covered in `claude-code-agent-best-practices.md` (Commands/Skills/Subagents, Model Choice, Context Length, Permission Rules, Hooks)
- Launched 5 Haiku subagents in parallel, one per genuinely open area, each writing to its own file in `raw_research_lookups/`

**Why this is worth highlighting in the presentation:**
- Demonstrates the full orchestration pattern: read existing knowledge → identify gaps → parallelize independent work → let agents write structured output
- The skip step is non-obvious and important — don't re-research what you already have
- Each agent gets a focused, scoped query (not a dump of all questions) — good prompt design matters even for subagents
- Background agents + structured output files = non-blocking; main context stays clean
- This is what Tier 2 (warm) agent orchestration looks like in practice

**Candidate demo moment for Section 1.8 or Section 2 frameworks discussion.**

---

## 2026-06-09 — Section 1 Content Synthesized

**Decisions:**
- Fleshed out all Section 1 subsections (1.1–1.8) with actual presentation content, not just topic labels
- Synthesized `claude-code-agent-best-practices.md` and `mcp-best-practices.md` into OUTLINE.md — both marked `status: synthesized`
- Added content from general knowledge for areas with no raw research: 1.1 (intro framing), 1.2 (CLAUDE.md conventions), 1.4 (plugin architecture + config scope hierarchy)
- Identified 1.4 (Plugins & Architecture) as still thin — no raw research exists; what's there is synthesized from general knowledge only; may want a dedicated research pass

**New content added on top of existing research:**
- CLAUDE.md vs AGENTS.md distinction (1.2)
- Config scope hierarchy — session > project > user > system defaults (1.4)
- Context construction priority order with explicit items (1.6)
- Specific demo flow for Section 1.8 tied to this repo
- "Context = the real resource" framing for model capability vs. token budget

**Still raw (Section 2/3 research):**
- `imported_research/agentic_best_practices1.json` and `2.json` — not yet synthesized; relevant to Section 2 frameworks

---

## 2026-06-09 — Section 1 Synthesis Pass

**Files synthesized (all marked `status: synthesized`):**
- `raw_research_lookups/claude-md-conventions.md` → 1.2 CLAUDE.md
- `raw_research_lookups/claude-code-essential-commands.md` → 1.7 Essential Commands
- `raw_research_lookups/claude-code-config-scope-hierarchy.md` → 1.4 Plugins & Architecture
- `raw_research_lookups/claude-code-agents-md-rules.md` → 1.2 CLAUDE.md (AGENTS.md rules as soft constraints)
- `raw_research_lookups/claude-code-context-construction.md` → 1.6 Context Construction

**Key decisions and corrections:**
- Config scope hierarchy corrected from 4 tiers to 5: Managed > CLI args > Local project > Project > User; previous outline had "session overrides" and "system defaults" but missed the Managed tier entirely and didn't name CLI args separately
- Added deny-rule behavior: permission arrays merge across scopes; deny from any scope beats allow/ask at any level
- CLAUDE.md is injected into the messages array (not the system prompt) — architectural explanation now in 1.6; this is why it doesn't break cross-user prompt caching
- Degradation threshold is ~147k–152k tokens, not at the advertised 200k ceiling; effective usable space ~176k after fixed overhead
- Output tokens cost ~5x more than input tokens — worth surfacing explicitly for the audience
- AGENTS.md rules degrade past ~15 tool calls; positive framing cuts violations ~50%; hooks are the only hard enforcement mechanism
- `/rewind` / double-Escape behavior clarified: checkpoint revert covers only Claude's changes, not external process side effects (bash commands, API calls)
- New commands added to 1.7: `/rewind`, `/branch`, `/btw`, `/goal`, `/effort`, `/doctor`, `/status`, `/context`

---

## 2026-06-09 — Structure Simplification

**Decisions:**
- Merged RESEARCH_AREAS.md into `questions_and_subjects/` — no need for a separate formalized checklist layer; files organized by subject area serve the same purpose more simply
- Deleted PROJECT.md — fully redundant with CLAUDE.md; scope boundaries and maintenance model folded into CLAUDE.md
- Deleted PRACTICAL_NOTES.md — too thin to justify; practical setup notes belong in raw_research_lookups or inline where needed
- WORKING_LOG.md is now a decision log and session trace only, not a mirror of file contents

**Current state:**
- `questions_and_subjects/`: three files — `claude-code-mechanics.md`, `frameworks.md`, `knowledge-base.md`
- `raw_research_lookups/`: two files — `mcp-best-practices.md`, `claude-code-agent-best-practices.md` (both status: raw)
- `imported_research/`: two JSON files — agentic best practices (vetted prior research)
- No synthesis has happened yet — nothing has been formally distilled for the presentation
