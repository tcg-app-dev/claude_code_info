---
title: Three-Tier Knowledge Architecture for AI Coding Agents
date_captured: 2026-06-09
source: https://codex.danielvaughan.com/2026/04/07/codified-context-three-tier-knowledge-architecture/
status: synthesized
relevant_outline_sections: ["1.6 Context Construction", "1.7 Essential Commands & Workflow Tips", "1.2 CLAUDE.md", "1.3 Skills System", "1.5 MCP Integrations"]
---

# Three-Tier Knowledge Architecture for AI Coding Agents

## The Core Model

Organizes AI agent context by **temperature** — how frequently it's loaded:

| Tier | Temperature | Role | Claude Code mapping |
|------|-------------|------|---------------------|
| T1 | Hot | Always loaded every session | `CLAUDE.md` / `AGENTS.md` |
| T2 | Warm | Task-specific expertise invoked per task | Skills / specialist subagents |
| T3 | Cold | Reference data queried on demand | MCP servers |

**The problem it solves:** Context wall that emerges as codebases grow — prevents loading everything into every session.

---

## Tier 1: Constitution (Hot Memory)

- Core system rules loaded every session
- Coding standards, architectural boundaries, forbidden patterns
- Routing table — which specialist to invoke for which task type
- Non-negotiable constraints

**Efficiency data:** Well-structured AGENTS.md files correlate with 29% reduction in median runtime and 17% reduction in output token consumption.

---

## Tier 2: Specialist Agents (Warm Memory)

- Domain-focused expertise invoked per task type
- Each specialist gets focused context without bloating the constitution
- In real-world testing: 57% of agent invocations went to project-specific specialists (432/757 classifiable invocations)

**Key insight:** Specialists aren't just faster — they prevent general context pollution. A network protocol specialist doesn't need to know about UI conventions.

---

## Tier 3: Knowledge Servers (Cold Memory)

- Reference data queried on demand via MCP
- Spec docs, API references, wire format definitions, protocol schemas
- Tools: `find_relevant_context(task)`, `suggest_agent(task)`

**Key insight:** MCP isn't just integration — it's the cold memory layer of the architecture. Don't load reference docs into context; query them when needed.

---

## Real-World Distribution (108,000-line C# codebase)

| Tier | Files | Lines | % of Codebase |
|------|-------|-------|---------------|
| T1 Constitution | 1 | ~660 | 0.6% |
| T2 Specialists | 19 | ~9,300 | 8.6% |
| T3 Knowledge | 34 | ~16,250 | 15.0% |
| **Total** | **54** | **~26,200** | **24.2%** |

Note: 24.2% is project-specific, not a universal target.

---

## Practical Implications

- Maintenance: ~1–2 hours/week (two 30–45 min review passes)
- Over 80% of human prompts were 100 words or fewer — robust context engineering reduces prompt engineering burden
- Meta-infrastructure overhead: only 4.3% of prompts addressed the knowledge architecture itself
