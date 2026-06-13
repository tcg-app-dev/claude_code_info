---
section: 1.3
title: Managing Context — The 3-Tier Model
type: framework
---

# Managing Context — The 3-Tier Model

## Core Message
Claude Code's features are context management tools. The 3-tier model is the mental framework that unifies them.

---

## Slide Content

**The problem:** Context is finite and degradable. How you populate it determines what Claude can do.

**The 3 tiers:**

| Tier | Name | What lives here | When it loads |
|---|---|---|---|
| T1 | Constitution (hot) | CLAUDE.md, AGENTS.md, rules | Every session, always |
| T2 | Specialists (warm) | Skills, subagents | Per-task, on demand |
| T3 | Knowledge Servers (cold) | MCP servers, on-disk docs, internal knowledge bases | Queried when needed, never loaded |

**The key insight:** T3 content is never loaded into context — it's queried. T2 is invoked but doesn't pollute the main context. Only T1 burns context every session.

**T3 in practice — two main forms:**
- **MCP servers**: query external systems (Notion, Confluence, GitHub, databases, internal APIs) on demand
- **On-disk documentation**: `docs/`, `docs/solutions/`, `docs/adr/`, `CONTEXT.md` — structured files Claude can read when needed, never pre-loaded. Especially valuable for proprietary company knowledge that isn't in the model's training data.

**Why T3 matters for private knowledge:**
- The model's world knowledge has a cutoff and doesn't include your company's internal APIs, schemas, runbooks, or compliance requirements
- Putting this in T1 (CLAUDE.md) is expensive — you pay for it every session whether or not it's needed
- T3 lets you maintain a rich internal knowledge base that Claude reaches for only when the task requires it
- Patterns: frontmatter-indexed docs with topic tags, `KNOWLEDGE_INDEX.md` maps, MCP servers wrapping internal wikis

**Reported impact:** Well-structured T1 → 29% runtime reduction, 17% fewer output tokens; 57% of invocations routed to T2 specialists.

---

## Talking Points (TBD — expand during iteration)

- Frame this as "hot/warm/cold storage for your agent's brain"
- The goal is to keep T1 lean (only what every session needs), use T2 to bring in expertise on demand, and use T3 to query knowledge rather than load it
- Transition: "Let's walk through each tier."

---

## Visual / Layout Suggestion

Three-row table or stacked diagram showing the tiers. Emphasize "always loaded" vs "on demand" vs "never loaded" as the key distinction. Could animate tier by tier.
