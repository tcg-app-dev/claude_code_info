---
title: Claude Code CLAUDE.md Conventions and Best Practices
date_captured: 2026-06-09
source: general-purpose / haiku / bsearch
status: synthesized
relevant_outline_sections: ["1.2 CLAUDE.md — Project Instructions"]
---

# Claude Code CLAUDE.md Conventions and Best Practices

## Overview

CLAUDE.md is a special Markdown file that provides persistent, session-independent instructions to Claude Code. It is automatically loaded into context at the beginning of each session when working in a project directory. Unlike README files (which document projects for humans), CLAUDE.md orchestrates how Claude behaves within the codebase — it answers "How should you work in this codebase?" rather than "What is this project?"

The file serves as a behavioral contract between your team and the AI agent, containing architecture decisions, tech stack specifications, code standards, constraints, and workflow rules that Claude cannot infer from code alone.

## Core Purpose and Scope

CLAUDE.md exists to solve the fundamental problem: Claude has no persistent memory between sessions and no innate knowledge of your project's specific decisions and conventions. Each session starts fresh, so you need a file that captures everything Claude needs to work effectively in your codebase.

The file should communicate:
- What technology stack you're using (and which versions)
- Why you made key architectural decisions
- What patterns are mandatory vs. optional
- What destructive mistakes to absolutely avoid
- Where files and conventions live in your project structure

## Key Principles

### Keep It Lean and Focused

The most critical principle is keeping CLAUDE.md concise. Research indicates that LLMs reliably follow approximately 150-200 total instructions before performance degradation begins. Most system prompts for Claude Code consume around 50 instructions, leaving only 100-150 instructions for your CLAUDE.md.

Recommended sizes:
- **Optimal**: 50-100 lines (under 200 tokens)
- **Acceptable**: Up to 300 lines (300-600 tokens)
- **Warning zone**: 300-600 lines
- **Too large**: Over 2,000 tokens

Every line should earn its place. If you cannot articulate why an instruction exists, delete it. Experienced teams often run with fewer than 60 lines in their root CLAUDE.md.

### Instruction Budget and Token Cost

Your CLAUDE.md loads before Claude reads your code, before it processes your task, before anything. This means:
- A 5,000-token CLAUDE.md costs 5,000 tokens per session, every time
- It is a constant baseline you carry regardless of task scope
- Token-efficient CLAUDE.md files dramatically improve cost efficiency

Enable prompt caching where available to reduce repeated context costs by up to 90%. Cached input tokens typically cost US$0.30 per million versus US$3.00 for uncached input (a 10x reduction).

### Prioritize by Position

Claude attends more closely to content near the beginning of CLAUDE.md. Structure with the most critical rules and constraints first, followed by less urgent context.

## Core Sections and Content

### 1. Project Overview (1-2 Lines)

Start with a one-sentence description of what the project is and who it serves.

Example: "Production video hosting platform serving 50K+ users. Focus on streaming reliability and 4K transcoding."

This prevents Claude from guessing your project's purpose and making misaligned suggestions.

### 2. Tech Stack with Versions

Never write "React" or "modern stack." Be specific:

Good: "Next.js 14 with App Router, TypeScript 5.4 (strict mode), Prisma ORM 5.x with PostgreSQL 15, Tailwind CSS 3.4, Jest for testing"

Bad: "Modern React stack with TypeScript and a database"

Version precision matters because:
- Different versions have different APIs
- Claude might suggest deprecated patterns
- It prevents API mismatches between components

Include technology constraints:
- "No Redux; state managed with Zustand"
- "No class components; functional React only"
- "No CSS modules; use Tailwind exclusively"

### 3. Architecture Decisions

Capture the reasoning behind structural choices. This is one of the highest-value sections.

Examples:
- Why you chose monolithic vs. microservices
- Why database schema uses certain patterns
- Why you have certain directory structures
- Trade-offs you explicitly made and why

Include decision summaries like:
- "We opted for Prisma over raw SQL for schema management to reduce bugs and enable automatic migrations."
- "API routes use tRPC for end-to-end type safety; avoid REST endpoints."

### 4. Project Structure

Provide a brief map of critical directories:

```
src/
  api/          — tRPC routes
  components/   — React components (organized by feature)
  lib/          — Shared utilities
  db/           — Prisma schema and migrations
  types/        — Global TypeScript types
```

Point Claude to actual files when possible rather than explaining patterns.

### 5. Code Standards and Naming

Specify conventions that are not obvious from reading code:
- File naming: "Components use PascalCase; utilities use camelCase"
- Import structure: "Prefer absolute imports from @/ aliases"
- Testing requirements: "All API routes must have integration tests"
- Comment expectations: "Document complex algorithms with // RATIONALE comments"

However, do NOT include styling guidelines that a linter should enforce. Linting is more reliable and cheaper than relying on Claude to follow style rules.

### 6. Critical Constraints

This section is the highest ROI content in CLAUDE.md. Specify what Claude absolutely must not do:

- "Never modify migration files after they're merged to main"
- "Never delete test fixtures; they are loaded by name"
- "Breaking changes to src/types/api.ts require major version bump"
- "Never add new npm dependencies without updating lock files and documenting in DEPENDENCY_RATIONALE.md"

Without explicit constraints, Claude will happily make destructive changes. This is the most common cause of unrecoverable errors.

## What NOT to Include

### Abstract Instructions (Zero Behavioral Impact)

Avoid instructions that describe behavior Claude already follows by default:
- "Write clean code"
- "Follow best practices"
- "Be consistent"
- "Use descriptive variable names"

These consume tokens without changing behavior. Test any instruction by asking: "Could I observe Claude violating this if it wanted to?" If not, it's abstract and should be deleted.

### Code Style Guidelines

Never use CLAUDE.md for code formatting, linting, or style rules. Instead:
- Use a linter (ESLint, Ruff, etc.)
- Use a formatter (Prettier, Black, etc.)
- Claude respects established patterns in code; it will match the style it sees

This is one of the most common mistakes. LLMs are expensive and slow compared to dedicated tools.

### Code Snippets

Code examples in CLAUDE.md become stale quickly. Instead, use @ import syntax or file:line references to point Claude to authoritative examples in your codebase.

Good: "See src/components/Card.tsx for component pattern"
Bad: Including a 20-line component example that will drift from reality

### Redundant Information

Do not repeat information that exists in your codebase. Claude can read your code; providing the same information twice just adds noise.

Example: Don't describe your package.json structure if Claude can read package.json directly.

### Auto-Generated Content

Never auto-generate CLAUDE.md. Files generated from tooling tend to be bloated, contain redundant information, and require significant cleanup to be useful. Hand-craft your CLAUDE.md for precision.

## File Organization Strategies

### Single Root File (Small Projects)

For projects under 50K lines of code, a single CLAUDE.md at the project root is sufficient. Keep it under 150 lines and cover project overview, tech stack, architecture, structure, and critical constraints.

### Layered Hierarchy (Medium Projects)

For larger projects, use a layered strategy:

```
project/
  CLAUDE.md              — Root file: project overview, tech stack, critical constraints
  src/
    api/
      CLAUDE.md          — API-specific patterns and conventions
    components/
      CLAUDE.md          — Component architecture and patterns
    db/
      CLAUDE.md          — Database conventions and migrations
```

Claude discovers and loads these files additively as it accesses code in each directory. The root file survives across all work; subdirectory files load when Claude accesses that specific directory, keeping context clean.

### Multi-File with Rules Directory

For large teams, use `.claude/rules/` with separate topic-focused files:

```
project/
  .claude/
    rules/
      api-design.md           — API patterns and conventions
      database-conventions.md — Schema and migration rules
      testing.md              — Testing frameworks and patterns
      frontend-patterns.md    — Component and state patterns
      team-workflow.md        — Code review and deployment process
  CLAUDE.md                    — Root file with overview and cross-references
```

Each file stays focused and can be owned by the team member responsible for that domain. Files in `.claude/rules/` are auto-discovered and loaded alongside CLAUDE.md.

### Directory Discovery and Loading Order

Claude discovers CLAUDE.md files by walking up the directory tree from your working directory. When you run Claude Code in `foo/bar/`, it loads both `foo/bar/CLAUDE.md` and `foo/CLAUDE.md`, with files closer to the working directory taking precedence.

For nested CLAUDE.md files:
- They are loaded when Claude accesses files in that directory
- They reload on the next session after the working directory changes
- They do not automatically re-inject during a session; you must change directories to trigger reload

## CLAUDE.md vs. AGENTS.md

### Key Differences

**CLAUDE.md** is Claude Code-specific; only Anthropic's Claude Code CLI reads it.

**AGENTS.md** is an open standard that any AI tool can read — OpenAI Codex, Cursor, GitHub Copilot, Gemini CLI, and others.

### When to Use Each

- **Use CLAUDE.md** for: Claude Code-specific features (skill hooks, MCP configurations), team-shared project context, persistent instructions
- **Use AGENTS.md** for: Multi-tool compatibility, standardized schema for non-Claude tools

### Using Both Together

The best approach is to maintain one canonical instruction file and import it into the other. Claude Code supports @import syntax:

```markdown
# CLAUDE.md
@AGENTS.md  — Import the open standard file into CLAUDE.md
```

This ensures consistency across tools without duplication. The @AGENTS.md file contains the standard, and CLAUDE.md extends it with Claude Code-specific additions.

## CLAUDE.local.md (Personal Overrides)

CLAUDE.local.md is a personal, gitignored file for individual preferences that should not be committed to the repository.

### Purpose

Different developers may have:
- Different local paths (macOS vs. Linux vs. Windows)
- Different MCP server configurations
- Personal editor preferences
- Local development tool setups

CLAUDE.local.md captures these without polluting the team CLAUDE.md.

### Gitignore Setup

Add to `.gitignore` on day one:

```
CLAUDE.local.md
.claude/settings.local.json
```

If not gitignored immediately, credentials and local paths will eventually be committed.

### Configuration Hierarchy

- **Committed (team-shared)**: CLAUDE.md (coding standards, architecture, constraints)
- **Gitignored (personal)**: CLAUDE.local.md (your preferences, local paths, MCP configs)

Your project CLAUDE.md must be self-contained since teammates don't have your global skills, agents, or personal files. Global files are your personal toolkit; project files are the team playbook.

## The @import Syntax

### Basic Usage

CLAUDE.md can import additional files using the @ syntax:

```markdown
# CLAUDE.md

@README.md              — Project overview
@docs/architecture.md   — Architecture decisions
@docs/api-guide.md      — API design patterns
```

Imported files are expanded and loaded into context at launch alongside CLAUDE.md.

### How It Works

- **Path resolution**: Both relative and absolute paths are allowed
- **Relative paths**: Resolve relative to the file containing the import, not the working directory
- **Recursive imports**: Imported files can recursively import other files (max 4 hops deep)
- **Token cost**: Imported files count toward context usage
- **Loading timing**: Files are expanded when CLAUDE.md is loaded, at session start

### Use Cases

- Import README for project overview without duplicating in CLAUDE.md
- Import package.json to show available scripts
- Import a separate AGENTS.md for multi-tool compatibility
- Reference style guides or architecture diagrams in separate files

### Best Practices

Use @import to keep CLAUDE.md itself lean. Instead of embedding long documentation, reference external files. This allows you to update documentation without re-triggering the entire CLAUDE.md loading mechanism.

## Memory and Compaction

### How CLAUDE.md Survives /compact

The `/compact` command summarizes conversation history to manage context when approaching token limits (approximately 200,000 tokens with Claude Opus 4.6 in 2026).

Critical behavior:
- **Project-root CLAUDE.md survives compaction**: After `/compact` is executed, Claude re-reads the root CLAUDE.md from disk and re-injects it into the session
- **Subdirectory CLAUDE.md files**: These are NOT re-injected automatically; they reload only when Claude accesses files in that directory

### Practical Workflow

Run `/compact` proactively at 60% context utilization, not reactively when warnings appear. At 60% capacity, the compaction preserves context quality while maintaining instructions.

Recommended workflow for long sessions:
1. Monitor token usage throughout the session
2. Run `/compact` at approximately 60% utilization
3. Continue working; instructions are restored
4. If you change directories significantly, you may need to re-trigger subdirectory CLAUDE.md loading

## Common Mistakes and Pitfalls

### 1. Bloated Files (The Most Common Mistake)

Projects start with a reasonable 30-line CLAUDE.md, then append rules and examples until it reaches 300+ lines. Research shows longer context files increase costs while providing diminishing or negative returns.

Solution: Ruthlessly trim. Delete anything you cannot justify. If you haven't deleted three things this month, your CLAUDE.md is not lean enough.

### 2. Missing Constraints

Detailed conventions without constraints leave the agent free to make destructive mistakes (modifying migrations, deleting test fixtures, refactoring public APIs).

Solution: Add a "Critical Constraints" section listing destructive mistakes to absolutely avoid.

### 3. Abstract Instructions

Instructions describing behavior Claude already exhibits waste tokens. "Write clean code," "be consistent," and "follow best practices" change nothing.

Solution: Test each instruction. Can you observe Claude violating it? If not, delete it.

### 4. Monolithic Organization

Mixing backend conventions, frontend patterns, database procedures, and deployment checklists in one file means Claude gets all of it even when fixing a CSS bug.

Solution: Use subdirectory CLAUDE.md or `.claude/rules/` to organize by domain. Load only relevant context.

### 5. Outdated Code Examples

Snippets in CLAUDE.md become stale. The actual code evolves; the example doesn't.

Solution: Never include code snippets. Use file:line references instead: "See src/components/Card.tsx for component pattern."

### 6. Delegating to CLAUDE.md What Belongs in Tools

Code style, formatting, and linting are cheaper and faster in dedicated tools.

Solution: Use ESLint, Prettier, Ruff, etc. Let Claude match the style it sees in your code.

### 7. Repeating Codebase Information

Auto-generating CLAUDE.md from your codebase produces bloated, redundant files. Claude can read your code; don't repeat it.

Solution: Hand-craft CLAUDE.md. Include only information Claude cannot infer by reading files.

## Practical Examples

### Minimal CLAUDE.md (50 lines)

```markdown
# Project: Analytics Dashboard

Modern React SPA for business intelligence. Users: 200 active daily. Focus on query performance and dashboard responsiveness.

## Tech Stack

- React 18.2 + TypeScript 5.4 (strict mode)
- Vite 5.0 (dev server)
- TailwindCSS 3.4
- Apollo Client 3.8 for GraphQL queries
- Jest + React Testing Library for tests
- PostgreSQL 15 + Supabase for data

## Structure

```
src/
  components/    — React components (organized by feature)
  hooks/         — Custom React hooks
  pages/         — Page-level components
  lib/           — Utilities (API queries, formatters)
  types.ts       — Global TypeScript definitions
```

## Conventions

- Components: PascalCase files
- Utilities: camelCase files
- Prefer functional components and hooks
- All pages must have integration tests in tests/pages/

## Critical Constraints

- Never modify database migrations after merging to main
- All GraphQL queries must use fragments for reusable fields
- Never break the public component API without a major version bump
- Do not add npm dependencies without updating DEPENDENCY_RATIONALE.md
```

### Medium CLAUDE.md (150 lines) with Subdirectories

Root CLAUDE.md:
```markdown
# Project: E-commerce Platform

Production platform serving 5K daily transactions. Focus on reliability, payment security, and conversion optimization.

## Tech Stack

- Next.js 14 with App Router
- TypeScript 5.4 (strict)
- Prisma ORM with PostgreSQL 15
- Stripe for payments
- SWR for client caching
- Jest for testing

## Architecture Decisions

API routes use Next.js middleware for auth. Client state uses Zustand (not Redux). Database schema uses soft deletes for auditing.

## Project Structure

```
app/
  api/           — Next.js API routes
  dashboard/     — Customer dashboard pages
  admin/         — Admin panel
lib/
  db.ts          — Prisma client
  stripe.ts      — Stripe integration
  auth.ts        — Authentication utilities
```

## Key Constraints

- API routes must validate input with Zod
- Never expose .env secrets in client code
- Database migrations are immutable after merge
- All payment operations must have corresponding logs
```

Subdirectory files:

`app/api/CLAUDE.md`:
```markdown
# API Route Conventions

- All routes validate with Zod schemas
- Return JSON with { success, data, error } structure
- Use tRPC for internal communication where possible
- Log all payment operations
```

`app/dashboard/CLAUDE.md`:
```markdown
# Dashboard Component Patterns

- Pages use server components by default
- Client components marked with 'use client'
- Use SWR for real-time data fetching
- All charts use Recharts library
```

## Best Practices Summary

1. **Start minimal**: Create a 50-line CLAUDE.md covering tech stack, structure, and critical constraints only
2. **Iterate deliberately**: Add instructions only when Claude repeatedly fails at something
3. **Use subdirectories for scale**: When root CLAUDE.md exceeds 150 lines, move domain-specific content to subdirectory files
4. **Trim ruthlessly**: Delete anything you cannot justify
5. **Test instructions**: If Claude could ignore it without consequences, it's not necessary
6. **Avoid abstract rules**: Every instruction must change observable behavior
7. **Let tools do their job**: Use linters for style, formatters for formatting, not CLAUDE.md
8. **Keep it current**: Review CLAUDE.md each quarter; it drifts like any documentation
9. **Use @import strategically**: Reference external docs rather than embedding them
10. **Run /compact proactively**: At 60% utilization, before context becomes constrained

## References

- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)
- [Writing a good CLAUDE.md | HumanLayer Blog](https://www.humanlayer.dev/blog/writing-a-good-claude-md)
- [How Claude remembers your project - Claude Code Docs](https://code.claude.com/docs/en/memory)
- [50 Claude Code Tips & Tricks: Ship 10x Faster in 2025 | AgentsRoom](https://agentsroom.dev/claude-code-tips)
- [claude-code-best-practice/CLAUDE.md | GitHub](https://github.com/shanraisshan/claude-code-best-practice/blob/main/CLAUDE.md)
- [How Claude Code works in large codebases: Best practices and where to start | Claude](https://claude.com/blog/how-claude-code-works-in-large-codebases-best-practices-and-where-to-start)
- [CLAUDE.md Best Practices: The Complete Guide to Context Engineering | Blink Blog](https://blink.new/blog/claude-md-best-practices)
- [Codex agents.md vs. Claude Code CLAUDE.md — Which Project Context System Actually Works Better? | MindStudio](https://www.mindstudio.ai/blog/codex-agents-md-vs-claude-code-claude-md-comparison)
- [AGENTS.md vs CLAUDE.md: The Definitive Guide (2026) | Blink Blog](https://blink.new/blog/agents-md-vs-claude-md)
- [Designing CLAUDE.md correctly: The 2026 architecture that finally makes Claude code work](https://www.obviousworks.ch/en/designing-claude-md-right-the-2026-architecture-that-finally-makes-claude-code-work/)
- [10 CLAUDE.md Mistakes That Hurt Your AI Agent | Termdock](https://www.termdock.com/en/blog/claude-md-common-mistakes)
- [How to Properly Include Files in CLAUDE.md with the @import Syntax](https://zenn.dev/rhythmcan/articles/40da82caa3e788?locale=en)
- [Organizing Personal and Project Settings in Claude Code | egghead.io](https://egghead.io/organizing-personal-and-project-settings-in-claude-code~q7qsw)
- [Building the Agent Harness: Subdirectory CLAUDE.md Files - DEV Community](https://dev.to/tacoda/building-the-agent-harness-subdirectory-claudemd-files-dcl)
- [The CLAUDE.md Memory System - Tips | SFEIR Institute](https://institute.sfeir.com/en/claude-code/claude-code-memory-system-claude-md/tips/)
- [CLAUDE.md vs README.md: Why Your AI Agent Needs Its Own Instruction File](https://www.heyuan110.com/posts/ai/2026-01-31-claudemd-vs-readme/)
