# Investigation Areas: Claude Code Mechanics

Raw questions and investigation topics for understanding Claude Code architecture and best practices.

## CLAUDE.md Conventions
- What makes a good CLAUDE.md? What are the conventions?
- File structure and naming patterns for CLAUDE.md
- How does CLAUDE.md differ from AGENTS.md in practice?
- What should go in CLAUDE.md vs. a skill vs. a rule?
- Can you nest or layer CLAUDE.md files per directory?

## Essential Commands
- What do `/clear`, `/compact` actually do to context?
- How does undo work (escape key)? What can and can't be undone?
- What other essential commands are there worth knowing?
- Workflow efficiency tips for day-to-day use

## 3-Tiered Context Management [ANSWERED — see raw_research_lookups/three-tier-context-architecture.md]
- Tiers: Constitution (hot/CLAUDE.md) → Specialists (warm/skills+agents) → Knowledge Servers (cold/MCP)
- Remaining open question: what does double-Escape actually revert — file writes, bash output, conversation state only?

## Context Construction Hierarchy
- What information is included in each message and in what order?
- How are different sources prioritized (CLAUDE.md, system prompt, conversation, etc.)?
- What gets compressed vs. dropped when approaching limits?
- Implications for workflow design — what should be high vs. low in the hierarchy?

## Commands, Skills, and Subagents
- How do commands differ from skills from the user perspective?
- When should I recommend a command vs. a skill vs. a subagent?
- What's the decision tree for choosing between these three?
- How do they compose together?
- Best practices for designing custom tools across these categories

## Model and Effort Choice
- When should I choose Haiku vs. Sonnet vs. Opus?
- What's the relationship between model capability and task success?
- How do I balance cost/speed/quality for different task types?
- When is it worth spawning a subagent vs. doing work in the main context?
- Token budgeting and context management across models

## Context Length and the 1M Context Window
- How to best utilize 200k token budget in current model?
- What gets compressed when approaching context limits?
- Strategies for long-running sessions and knowledge accumulation
- When to manually summarize vs. trusting the system
- How to structure information to survive compression

## Permission Rules and Tool Access
- How do permission modes work?
- When do users get prompted for tool access?
- How should I handle denials and adjust my approach?
- What's the security model here?
- Best practices for respecting user boundaries

## Hooks and User Customization
- What hooks are available and what do they do?
- How do hooks change the interaction model?
- Best practices for working with hook feedback
- When should I suggest hooks to users?
- Examples of powerful hook patterns

## Configuration Scope Hierarchy
- How do settings cascade (system, workspace, project, session)?
- What takes precedence when settings conflict?
- Where are different config files stored and how are they loaded?
- How does CLAUDE.md relate to other configuration?
- How to debug what configuration is actually active?
- Can configuration be overridden per-command or per-tool?

## Rules (AGENTS.md, behavioral governance)
- What are "rules" in the Claude Code context?
- How do AGENTS.md and CLAUDE.md differ?
- What behavioral constraints can be encoded as rules?
- How do rules affect agent behavior and decision-making?
- How to write effective rules that are clear and actionable?
- How do rules interact with skill system and custom agents?
- Examples of powerful rule patterns
