---
title: Claude Code AGENTS.md Rules and Behavioral Governance
date_captured: 2026-06-09
source: general-purpose / haiku / bsearch
status: synthesized
relevant_outline_sections: ["1.2 CLAUDE.md — Project Instructions", "1.4 Plugins & Architecture"]
---

# Claude Code AGENTS.md Rules and Behavioral Governance

## Overview

AGENTS.md and CLAUDE.md represent two complementary approaches to governing AI agent behavior in coding projects. While they appear similar on the surface—both are markdown files placed at a repository root—they serve different purposes, follow different discovery rules, have different scope behaviors, and leverage different enforcement mechanisms.

### Core Purpose

Both files function as persistent instructions that tell AI coding agents how to work in a project. They define standing orders, behavioral constraints, code style preferences, architectural rules, and project boundaries that persist across every session without requiring the user to re-explain them.

CLAUDE.md is the project context file specifically for Claude Code, Anthropic's AI coding CLI. Claude reads it before every session automatically, without any user prompting.

AGENTS.md is the open-source, multi-tool standard supported by Codex, Cursor, Copilot, Windsurf, Codeium, Aider, and other coding agents. It was designed to be a single source of truth for agent instructions across disparate tools.

## Key Differences Between CLAUDE.md and AGENTS.md

### Discovery and Scope

The discovery direction is the most consequential difference between the two files:

- **CLAUDE.md (Claude Code)**: Claude walks UP the directory tree from the current file being edited, looking for the closest CLAUDE.md to apply context. This creates a hierarchical scoping system where you can have global project rules and then override or extend them with directory-specific rules. Claude stops at the first CLAUDE.md it finds.

- **AGENTS.md (Multi-tool)**: Agents walk DOWN the directory tree from the repository root, building a layered instruction chain from root to the current directory. This means all AGENTS.md files along the path are composed together, creating a cumulative effect.

### Composition and Reusability

CLAUDE.md supports an `@import` syntax that lets you compose instructions from multiple files, enabling powerful modularization:

```markdown
# Project Rules

@import ../../GLOBAL_RULES.md
@import ./API_RULES.md
@import ../../shared/TESTING_RULES.md
```

This allows large projects to keep documentation in its natural location while making it available to Claude via composition. Imports work recursively up to 5 levels deep.

AGENTS.md does not support @import; instead it relies on the hierarchical discovery mechanism where multiple AGENTS.md files at different directory levels are automatically composed.

### File-Specific Rule Scoping

CLAUDE.md supports conditional rules that activate only when Claude is working with specific files using YAML frontmatter with a `paths` field:

```markdown
---
paths: ["src/components/**/*.tsx", "src/pages/**/*.tsx"]
---

# React Component Rules

When working on React components, always use functional components with hooks.
Never use class components.
Export components as default exports only.
```

These conditional rules only apply when Claude is working with files matching the specified patterns. When Claude works on a Python file in the same project, the React component rules do not consume context.

AGENTS.md has no equivalent to file-specific rules; all instructions apply globally to the agent's work.

### Directory-Specific Rules

For larger CLAUDE.md files in complex projects, the `.claude/rules/` directory pattern provides better organization. You can place markdown files in `.claude/rules/`, each covering one topic, and Claude loads all files in the rules directory automatically, applying each based on their frontmatter paths. This solves the problem of a single bloated CLAUDE.md file that becomes hard to maintain.

### Recommended Multi-Tool Setup

The recommended architecture for teams using multiple tools is:

1. Create AGENTS.md as the shared source of truth with universal rules
2. Create CLAUDE.md as a thin Claude-specific layer that imports AGENTS.md using `@import AGENTS.md`
3. Optionally add Claude-specific enhancements, file-specific rules, or tool-specific configuration

This approach maintains a single source of truth while allowing tool-specific customization.

## What Rules Actually Are: Soft Constraints vs. Hard Enforcement

### The Core Reality: Prompt-Based Rules Are Advisory

AGENTS.md and CLAUDE.md rules are fundamentally advisory. They are read by the model at generation time and shape default behavior in the absence of explicit direction. However, this is not hard enforcement:

- Rules are loaded into the model's context, influencing but not controlling behavior
- The model is more likely to comply with rules than without them, but can still violate them if a task appears to require it
- Instructions that appear later in context (such as explicit chat prompts) generally carry more weight than rules files
- An explicit instruction in a user's prompt can override an AGENTS.md or CLAUDE.md rule, intentionally or unintentionally

### Why Rules Are Breakable

Large language models do not "remember" instructions the way humans do. Every time Claude responds, it reads the entire conversation as one long text document. This creates several challenges:

1. **Attention Dilution at Scale**: Claude agents reliably break system prompt constraints past approximately 15 tool calls due to attention dilution at high context depth. Rules at the beginning of the document fade in importance as the context window fills with tool outputs, errors, and conversation history.

2. **Security Analysis Limits**: There's a hard cap of 50 on security subcommands in Claude Code. When a shell command contains more than 50 subcommands (joined by &&, ||, or ;), Claude Code skips all per-subcommand security analysis, including deny rule enforcement, and falls back to a generic prompt.

3. **Instruction Cap**: Research shows frontier models reliably follow approximately 150-200 discrete instructions total. Claude Code's own system prompt uses roughly 50 of those slots, leaving limited space for user-provided rules.

4. **Rule Violation Rate**: Studies show best models follow less than 30% of instructions perfectly in agent scenarios. Vague rules fare even worse than specific ones.

### The Enforcement Hierarchy

There are two distinct enforcement mechanisms in Claude Code:

**Soft Enforcement (CLAUDE.md / AGENTS.md)**: Advisory rules that shape behavior through the model's decision-making process. Good for guidelines, preferences, and non-critical constraints.

**Hard Enforcement (Hooks)**: Code-level enforcement mechanisms that run outside the model's context window. Hooks enforce via code, not prompts, and work reliably regardless of context depth or conversation length. Examples include:
- PreToolUse hooks that validate commands before execution
- PostToolUse hooks that verify results
- Custom permission systems that block operations at the filesystem or process level

The critical insight: **The only safeguard that reliably works is Hooks, because they enforce via code, not prompts.**

For truly dangerous operations, hard constraints should use:
- execpolicy rule files to define hard allow/block/prompt policies
- Sandbox permission restrictions that prevent certain operations at the system level
- Hooks that intercept and validate operations before they execute

AGENTS.md and CLAUDE.md reduce the probability of accidental violations; hooks and sandbox settings reduce the possibility of them.

## Format and Structure

### Basic Format

Both AGENTS.md and CLAUDE.md are plain markdown files with no required fields and no mandatory structure. There is no special syntax—both are just standard Markdown, and you can use any headings you like. The agent simply parses the text you provide.

AGENTS.md has no YAML frontmatter requirement, though CLAUDE.md uses optional YAML frontmatter to specify file-specific scoping with the `paths` field.

### File Resolution

For CLAUDE.md discovery:
- Claude walks up the directory tree from the currently edited file
- It checks for `.claude/rules/` directory and loads all markdown files there
- The closest CLAUDE.md to the edited file wins
- Explicit user chat prompts override everything

For AGENTS.md discovery:
- The agent checks in each directory along the path for files in this order:
  1. AGENTS.override.md (highest priority)
  2. AGENTS.md
  3. Any fallback names (tool-specific variants)
- All files along the path are composed together

### Content Areas That Matter

Research from over 2,500 repositories shows that the most effective AGENTS.md files cover six core areas, putting projects in the top tier:

1. **Commands**: Build commands, test commands, deployment commands with exact flags and options, not just tool names
2. **Testing**: How to run tests, what testing framework is used, coverage requirements
3. **Project Structure**: Directory organization, where different types of files live
4. **Code Style**: Code style rules that differ from defaults, formatting preferences, naming conventions
5. **Git Workflow**: Branch naming conventions, commit message format, review process
6. **Boundaries**: Files the agent should never touch, directories that are off-limits, operations that require human approval

## Writing Effective Rules: Principles and Patterns

### Core Principle: Positive Over Negative

Language models struggle with negation. When you write "Do NOT use semicolons," the model has to process the concept and apply negation to it. Instead, use positive instructions that tell Claude what TO do.

Empirical result: **Flipping 10 negative rules to positive equivalents cut rule violations by roughly half.**

Examples:
- Instead of: "Never use console.log for debugging"
  Use: "Use proper logging library; console.log is forbidden"
- Instead of: "Don't modify the database schema directly"
  Use: "Always use migration files for schema changes"
- Instead of: "Avoid deeply nested components"
  Use: "Keep component nesting to maximum 3 levels; extract subcomponents if deeper"

### The WHY/WHAT/HOW Pattern

The most effective CLAUDE.md files follow a clear information hierarchy that mirrors how you'd brief a senior engineer joining your team:

```markdown
## Testing Strategy

WHY: We discovered that untested features cause production incidents, which are expensive to fix.
We maintain >80% coverage to catch regressions early.

WHAT: Write tests FIRST, then implement features.
Use Jest for unit tests, Playwright for integration tests.
Test file organization mirrors source structure: src/foo.ts has tests in __tests__/foo.test.ts.

HOW: Run `npm test` before committing.
Use `npm run test:watch` during development.
```

The WHY grounds the rule in reality and helps Claude generalize to situations you didn't anticipate. A rule with a reason ("we hit 8s LCP from over-clienting") generalizes to similar situations. A rule without a reason gets ignored the moment context shifts.

### The Primacy/Recency Strategy

Claude reads CLAUDE.md top-to-bottom and gives more weight to what it sees first and last. Structure your rules strategically:

- **First 5 lines**: Put the most critical rules here. Rules Claude violates most often belong at the very top.
- **Middle section**: Less critical rules, supplementary guidelines, and supporting documentation
- **Last 5 lines**: Second-tier critical rules; Claude re-reads this section before responding

This structure recognizes that:
- Rules at the beginning are fresh when Claude starts analyzing the task
- Rules at the end are fresh when Claude commits to an action
- Rules in the middle get lost in the middle of the file

### Specificity Over Aspiration

Write testable, concrete rules, not aspirational ones:

- Instead of: "Write clean code"
  Use: "Server components by default; add 'use client' only when truly needed"
- Instead of: "Be thorough"
  Use: "Output this checklist table with DONE or MISSING for each row"
- Instead of: "Follow best practices"
  Use: "All functions >5 lines must include a docstring with parameters and return type"

Specific rules can be verified. Aspirational rules are meaningless.

### Numbered, Testable Rules

Each rule should be something you can point to and say "the agent violated rule 3" or "the agent followed rule 3."

Example format:
```
1. Never use var; always use const or let
2. All async functions must have error handling with try/catch
3. Database queries must use parameterized statements; never string concatenation
4. Functions >20 lines require unit tests
5. All public APIs require documentation with @param and @return
```

Vague directives like "be helpful" or "be thorough" don't qualify and will be ignored.

### Brevity and Prioritization

Your CLAUDE.md should be concise:

- **Target**: Under 200 lines
- **Research shows**:
  - Past roughly 80 lines, rules start to be dropped
  - Past 200 lines, large blocks get ignored entirely
  - The sweet spot is 100-150 lines covering the 80/20 essentials

**What to keep**: Commands Claude needs, where things live, and key rules that Claude gets wrong without guidance

**What to delete**: Rules for things Claude already does correctly, aspirational guidance, or anything documented elsewhere in your repo

### The "Canary" Technique for Verification

Add a visible signal at the top of your rules file that proves Claude loaded it:

```markdown
# PROJECT RULES - CANARY: 🦜

[rest of rules...]
```

Or more subtly:

```markdown
# Development Guidelines [v3.2 - June 2026]

[rest of rules...]
```

When Claude acknowledges the canary or mentions the version number, you have confirmation that your rules file was actually loaded. Canaries catch silent failures before they turn into drift.

### Progressive Disclosure: Load Knowledge On Demand

The single most powerful CLAUDE.md technique is progressive disclosure—keeping task-specific knowledge out of CLAUDE.md and loading it only when needed.

Use `@import` syntax to pull in external files on demand:

```markdown
# General Project Rules

[core rules...]

# API Development

@import ./api/API_RULES.md

# Frontend Development

@import ./frontend/FRONTEND_RULES.md

# Database Migrations

@import ./database/MIGRATION_RULES.md
```

This approach keeps CLAUDE.md lean (under 200 lines) while allowing deep knowledge in specific areas.

### Enterprise Layering Strategy

For large organizations, the optimal CLAUDE.md strategy uses clear ownership with three layers:

1. **Layer 1 — Org-wide root** (`/CLAUDE.md`): Security policies, compliance requirements, audit logging, global naming conventions, forbidden packages/libraries

2. **Layer 2 — Service-level** (`/services/api/CLAUDE.md`): Technology choices (which databases, queues, caching layers), testing patterns (mocking strategy, integration test patterns), deployment processes

3. **Layer 3 — Developer-local** (`/CLAUDE.override.md` - never committed): Personal preferences, local environment setup, which files to avoid touching in this session

Each layer imports the one above it, creating a clear hierarchy where global rules can be overridden without editing the source.

## Powerful Rule Patterns

### Example Pattern 1: The Code Style Specification

Instead of describing style in words, show Claude a real code snippet:

```markdown
## Code Style

WRONG:
```typescript
const user = new User();
user.name = "Alice";
user.email = "alice@example.com";
user.save();
```

RIGHT:
```typescript
const user = new User({
  name: "Alice",
  email: "alice@example.com"
});
await user.save();
```

Patterns:
- Use constructor with options object, never separate assignments
- Always await save operations
- Destructure deeply nested objects in function parameters
```

One real code snippet showing your style beats three paragraphs describing it.

### Example Pattern 2: The Verification Output Pattern

Instead of just stating requirements, require Claude to output structured verification:

```markdown
## Commit Checklist

Before committing, Claude must output this table with status for each row:

| Item | Status | Notes |
|------|--------|-------|
| Tests passing | [ ] DONE / [ ] MISSING | |
| Test coverage >85% | [ ] DONE / [ ] MISSING | |
| No console.log in code | [ ] DONE / [ ] MISSING | |
| All TODOs documented | [ ] DONE / [ ] MISSING | |
| API docs updated | [ ] DONE / [ ] MISSING | |

This forces Claude to actually check each item rather than just claiming it's done.
```

### Example Pattern 3: The Constraint With Context Pattern

Always pair constraints with context about why they exist:

```markdown
## Database Constraints

RULE: Never modify the live database directly. Always use migrations.

WHY: We've had three incidents where direct edits were not replicated to other
environments, causing data loss. All data changes must be tracked in version control
and reproducible.

HOW:
1. Create migration file: npx knex migrate:make my_change
2. Define up() and down() functions
3. Test locally: npm run migrate:test
4. Commit migration file
5. Run migrations in deployment: npm run migrate:prod
```

### Example Pattern 4: The File-Specific Rules Pattern

Use YAML frontmatter to apply rules only to specific files:

```markdown
---
paths: ["src/api/routes/**/*.ts"]
---

# API Route Rules

All API routes must:
1. Include input validation using Zod
2. Return consistent error response format
3. Include request/response logging
4. Have >80% test coverage

---
paths: ["src/components/**/*.tsx"]
---

# React Component Rules

Components must:
1. Be functional (no class components)
2. Use hooks exclusively
3. Extract to separate files at >100 lines
4. Include PropTypes or TypeScript types
```

### Example Pattern 5: The Graduated Constraints Pattern

Express hard constraints separately from suggestions:

```markdown
## HARD CONSTRAINTS (Always)
- Never commit credentials or .env files
- Database queries must use prepared statements
- All API responses must be valid JSON Schema

## STRONG SUGGESTIONS (Should)
- Write tests first
- Keep functions under 20 lines
- Use descriptive variable names

## NICE TO HAVE (Could)
- Add JSDoc comments
- Create utility functions for repeated logic
```

This helps Claude understand the priority hierarchy and makes clearer what will break vs. what's aspirational.

## How Rules Affect Decision-Making

### Context Interpretation

When Claude encounters an ambiguous task, CLAUDE.md/AGENTS.md rules help interpret the implicit intent:

- Task: "Add authentication" → CLAUDE.md clarifies whether that means JWT tokens, OAuth, session-based, or multi-factor
- Task: "Optimize performance" → Rules clarify which metrics matter (LCP, FCP, memory, database queries, response time)
- Task: "Improve code quality" → Rules define quality in your context (test coverage %, lint rules, type safety level)

### Default Behavior

Rules establish defaults that Claude applies when the task doesn't specify:

- Default to server components unless specifically asked for client components
- Default to parameterized queries over string concatenation
- Default to async/await over promises
- Default to immutable operations unless mutation is required

### Conflict Resolution

When multiple approaches could work, rules provide the tiebreaker:

- Multiple testing frameworks available? Rules say "use Jest"
- Multiple error handling patterns possible? Rules specify "always use try/catch for async"
- Multiple directory structures valid? Rules specify "tests live in __tests__ directory parallel to source"

### Scope and Applicability

File-specific rules (CLAUDE.md only) let Claude apply different rules to different parts of the codebase:

- React rules apply only to .tsx files
- Database migration rules apply only to migration files
- API rules apply only to route handlers
- This prevents inappropriate rule application and reduces context waste

### Generalization Beyond Explicit Rules

Rules with explanations (the WHY) allow Claude to generalize to situations you didn't anticipate:

- Rule: "We avoid over-clienting because it caused 8s LCP"
  → Claude might generalize to avoiding large client-side computations in other contexts

- Rule: "All database changes go through migrations for reproducibility"
  → Claude might generalize to other stateful changes (configuration files, schemas)

- Rule: "Functions >20 lines need tests to prevent regressions"
  → Claude might apply similar logic to complex calculations or state mutations

Rules without context get applied literally and fail when context shifts.

## Common Pitfalls and How to Avoid Them

### Pitfall 1: The Ignored Long File

If your CLAUDE.md exceeds 200 lines, large blocks get silently ignored. Claude doesn't refuse to read it; it just stops paying attention.

**Fix**: Keep it under 200 lines. Use .claude/rules/ directory for topical organization, or use @import for external files.

### Pitfall 2: The Contradictory Rules

Rules defined in multiple places (CLAUDE.md, .cursorrules, copilot-instructions.md, team docs) inevitably drift apart.

**Fix**: Maintain one source of truth (AGENTS.md) and have tool-specific files import it or reference it, rather than duplicating instructions.

### Pitfall 3: The Negative Rule

"Don't use semicolons" or "Never use console.log" require negation processing and are frequently ignored.

**Fix**: Reframe as positive: "Use colons only in ternary expressions" or "Use proper logging library; console.log is forbidden"

### Pitfall 4: The Aspiration vs. Specification

"Write clean code" or "Be thorough" are aspirational and unmeasurable, so they're ignored or applied inconsistently.

**Fix**: Make rules specific and testable: "Keep functions under 20 lines" or "All functions >5 lines require docstrings"

### Pitfall 5: The Hidden Context Depth Problem

Rules that work for the first 5 tool calls get forgotten by tool call 20 because attention dilutes as context grows.

**Fix**: Use hard constraints (Hooks) for critical rules, not CLAUDE.md. Or structure rules with primacy/recency strategy so critical rules appear first and last.

### Pitfall 6: The Rule Without Reason

Rules without explanations don't generalize. They fail the moment context changes.

**Fix**: Always include the WHY: "Use migrations for schema changes because direct edits don't replicate to other environments"

### Pitfall 7: The Duplicated Knowledge

Skills, agent guides, and CLAUDE.md all contain the same information. When you update one, the others drift.

**Fix**: Use one source of truth. Skills should point to agent guides, not copy content. CLAUDE.md should import or reference shared files.

### Pitfall 8: The Silent Rule Failure

You update CLAUDE.md expecting it to work immediately, but don't verify it loaded correctly.

**Fix**: Use the "canary" technique—add a visible signal that proves the file was loaded, then ask Claude to acknowledge it.

### Pitfall 9: The Conflict With Explicit Prompts

An explicit chat prompt can accidentally override a CLAUDE.md rule if the prompt directly contradicts the file.

**Fix**: Use file-specific rules in CLAUDE.md to prevent rules from applying where they shouldn't. Be aware that explicit prompts take precedence.

### Pitfall 10: The Security Bypass Through Complexity

Commands with more than 50 subcommands bypass security analysis, including deny rules.

**Fix**: For security-critical constraints, use Hooks or execpolicy rule files, not CLAUDE.md. Keep shell commands under 50 subcommands.

## Drift Prevention: Using Rules to Maintain Coherence

Drift is variance in output that emerges across repeated invocations of an agent over time. Well-designed rules prevent drift by providing persistent anchors.

### Key Principles

**Explicit Over Vague**: Frame directives as hard requirements using "Always", "Never", and "Must" to signal constraints. "Should" and "nice to have" get deprioritized and forgotten, which is exactly how drift starts.

**Single Source of Truth**: Do not duplicate content across CLAUDE.md, .cursorrules, copilot-instructions.md, and team documentation. Maintain one AGENTS.md as the source of truth and have other files import or reference it.

**Specific Instructions**: "All functions must include a docstring with parameters and return type" produces consistent results. "Write good code" produces whatever the model felt like doing.

**Avoid Duplication Across Tiers**: Skills point to agent guides; they don't copy content. Agent guides reference AGENTS.md; they don't repeat it. Duplicated content in two places drifts apart over time.

**Use Canaries**: A directive at the top that produces a visible signal when Claude loads the file gives confirmation that rules were actually loaded, catching silent failures before they become drift.

### Monitoring for Drift

After any CLAUDE.md/AGENTS.md change, open a new session and ask Claude to "summarize the rules in CLAUDE.md" or "what are your constraints?"

If the summary misses something significant, the file isn't doing its job. Either:
1. The rules are too obscured in noise and need reorganization
2. The rules need to be moved to more prominent locations (top/bottom)
3. The rules are too vague and need to be made specific
4. The rules conflict with other instructions and need clarification

## Technical Integration: Hooks, Skills, and Rule Composition

### Hooks for Hard Enforcement

While CLAUDE.md/AGENTS.md provide soft constraints, Hooks provide hard enforcement via code:

```bash
# .claude/hooks/PreToolUse.sh
#!/bin/bash
# Validate command before execution

COMMAND="$1"

# Block dangerous commands
if echo "$COMMAND" | grep -E "rm -rf|sudo|truncate|dd"; then
  echo "ERROR: Dangerous command blocked"
  exit 1
fi

# Require confirmation for production operations
if echo "$COMMAND" | grep -E "prod|production|main"; then
  echo "WARN: Production operation detected"
fi

exit 0
```

Hooks execute outside the model's context window and reliably enforce constraints regardless of conversation length or attention dilution.

### Skills and Rules Composition

Claude Code Skills can be paired with rules:

```markdown
# Task Decomposition Skill

When breaking down complex tasks into subagent work:
- Each subagent gets specific, bounded work
- Subagents don't integrate their own work (orchestrator does)
- Spawn prompts include task-specific details
- Context is minimal (only relevant files)
```

Skills define HOW to work; CLAUDE.md defines WHAT constraints apply.

### MCP Servers and Rule Context

MCP servers can provide runtime context that interacts with rules:

- An MCP server providing real-time linting could enforce style rules from CLAUDE.md
- A deployment MCP server could enforce environment-specific rules
- A database MCP server could enforce schema migration rules

Rules in CLAUDE.md point to the constraints; MCP servers enforce them in practice.

## Testing and Validation of Rules

### Verification Techniques

**Summary Test**: Open a new session and ask Claude to summarize the rules in CLAUDE.md. If it misses major rules, reorganize or move them to more prominent positions.

**Checklist Test**: Create a rule that outputs a structured checklist, then verify Claude completes all items:

```markdown
Before committing, output this table:
| Item | Status |
|------|--------|
| Tests passing | |
| Linting passes | |
| Types correct | |
| No console.log | |
```

**Negative Test**: Intentionally ask Claude to violate a rule and see if it refuses or explains the rule. This shows rule comprehension.

**Regression Test**: Periodically perform the same task and compare outputs. Significant variance suggests drift—rules are decaying.

### Measuring Rule Effectiveness

Good metrics for rule effectiveness:

- **Compliance Rate**: What percentage of outputs follow the stated rules?
- **Consistency Across Sessions**: Do multiple invocations produce similar outputs?
- **Explanation Frequency**: Does Claude cite the rules when explaining decisions?
- **Error Rate**: Do mistakes decrease when rules are present?

Research suggests:
- Specific rules → 60-70% compliance
- Vague rules → 20-30% compliance
- Rules with reasoning → 70-80% compliance
- Rules alone (no hooks) → plateaus around 40-50% on critical constraints

### Recovery From Rule Drift

If you notice output becoming inconsistent:

1. Check git history for CLAUDE.md changes (may have been lost)
2. Verify the file is still in the repository root (wrong location = not loaded)
3. Run the canary test (if you have one) to confirm file loading
4. Reorganize rules using primacy/recency strategy
5. Make vague rules more specific
6. Add WHY context to rules
7. For critical constraints, migrate to Hooks

## Relationship to Project Knowledge Management

CLAUDE.md and AGENTS.md fit into the broader knowledge management strategy:

**Questions & Subjects** (questions_and_subjects/): Raw questions and topics to investigate

**Raw Research** (raw_research_lookups/): Unfiltered agent research with frontmatter

**Imported Research** (imported_research/): Vetted, higher-trust prior work

**Project Rules** (CLAUDE.md / AGENTS.md): Synthesized, operational guidance that has been tested and proven effective

**Implementation** (code): The actual application of rules in practice

Rules should be derived from research and documented decisions. If you've learned through research or experience that "server components are more efficient for this project," that finding belongs in raw_research_lookups/ first, then synthesized into CLAUDE.md as a rule.

## Sources and Further Reading

- [GitHub AGENTS.md Specification](https://github.com/agentsmd/agents.md) - The open standard and repository
- [Claude Code Best Practices Documentation](https://code.claude.com/docs/en/best-practices) - Official Anthropic guidance
- [Claude Code Memory and Context Documentation](https://code.claude.com/docs/en/memory) - How CLAUDE.md is loaded
- [How to write a great agents.md - GitHub Blog](https://github.blog/ai-and-ml/github-copilot/how-to-write-a-great-agents-md-lessons-from-over-2500-repositories/) - Research from 2,500+ repositories
- [AGENTS.md vs CLAUDE.md Deep Dive](https://redreamality.com/blog/claude-md-agents-md-deep-dive/) - Comprehensive comparison
- [5 Patterns That Make Claude Code Follow Your Rules](https://dev.to/docat0209/5-patterns-that-make-claude-code-actually-follow-your-rules-44dh) - Practical pattern library
- [Rule Enforcement and Hooks in Claude Code](https://www.datastudios.org/post/claude-code-permissions-explained-safe-command-execution-project-controls-sandboxing-hooks-and-developer-guardrails-for-reliable-ai-coding) - Hard constraint mechanisms
- [AGENTS.md Standard Documentation](https://agents.md/) - Official standard site
- [Using AGENTS.md to Counteract Agent Drift](https://amattn.com/p/using_agentsmd_or_claudemd_to_counteract_agent_drift.html) - Drift prevention strategies
- [I Wrote 500 Lines of Rules — Here's How I Made Them Work](https://dev.to/mikeadolan/i-wrote-500-lines-of-rules-for-claude-code-heres-how-i-made-it-actually-follow-them-3c8) - Practical experience report
