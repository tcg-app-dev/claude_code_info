# CLAUDE.md

This file provides guidance to Claude Code when working with code in this repository.

## Project Overview

This repo is a **self-maintaining presentation** about Claude Code best practices, workflows, and frameworks. It is both the presentation artifact AND the knowledge base demonstrating the practices it teaches — the meta-approach is the content itself.

Three sections:
1. **Claude Code Basics**: CLAUDE.md, skills, plugins, MCP
2. **Frameworks**: Compound Engineering, GSD, and how they guide work
3. **Self-Maintaining Knowledge Base**: Structure and patterns for coherent, drift-resistant knowledge management

**Scope:** Claude Code fundamentals, execution frameworks, knowledge base structure, and practical demos. Not general AI theory or unrelated Claude features.

## Key Files

| File/Dir | Purpose |
|---|---|
| `OUTLINE.md` | Canonical presentation structure — the source of truth for what's in the talk |
| `WORKING_LOG.md` | Decisions made and session history — not a mirror of other files |
| `questions_and_subjects/` | Raw subject areas and questions to investigate, organized by topic |
| `raw_research_lookups/` | Unedited agent research dumps; never edit these |
| `imported_research/` | Vetted prior research; higher trust than agent lookups; never edit these |

## Knowledge Base Flow

```
questions_and_subjects/  →  raw_research_lookups/  →  OUTLINE.md
(raw questions by area)      (agent research dumps)     (presentation)
       ↑
imported_research/
(vetted prior work)
```

1. **Questions** (`questions_and_subjects/`): Files organized by subject area. Dump questions, topics, and angles worth exploring — no structure required. Add to an existing file if the area exists; create a new file for genuinely new areas.
2. **Raw Research** (`raw_research_lookups/`): Unfiltered agent output. Files include frontmatter: `title`, `date_captured`, `source`, `status` (`raw` or `synthesized`), `relevant_outline_sections`. Never edit these — they are source records.
3. **Imported Research** (`imported_research/`): Manually curated prior work. Same frontmatter schema, `source: imported`. Higher trust — prioritize during synthesis when topics overlap with raw lookups. Never edit.
4. **Presentation** (`OUTLINE.md`): Canonical structure. Updated as research matures into presentation-ready content.

## How To Work Here

### Investigating a Topic
1. Check `questions_and_subjects/` for open questions in the relevant area
2. Check `imported_research/` first (higher trust), then `raw_research_lookups/` — if a relevant file exists with `status: raw`, synthesize from it before running new research
3. Run a research agent if needed; save output to `raw_research_lookups/<topic>.md` with frontmatter
4. Distill key findings into OUTLINE.md where they fit
5. Mark the raw file `status: synthesized` once captured

### Adding New Questions or Topics
- Drop into the relevant file in `questions_and_subjects/`
- If no file fits, create a new one named after the subject area

### Maintaining Coherence
- Check for contradictions with existing content when adding material
- Link new content to relevant OUTLINE.md sections
- Log decisions and significant state changes in WORKING_LOG.md
- If two raw research files overlap, note it in WORKING_LOG.md before synthesizing

### Updating the Presentation
- OUTLINE.md is the canonical structure — update it as content matures
- Every concept in the presentation should have an applied example

## Presentation Principles

- **Meta-ness**: The repo demonstrates the very practices it teaches
- **Applied examples**: Every concept must have a working demo
- **Consistency over breadth**: Fewer well-organized ideas beat scattered comprehensive content
- **Living document**: Structure and scope evolve as patterns emerge
