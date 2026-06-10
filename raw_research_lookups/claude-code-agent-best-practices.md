---
title: claude code agent best practices
date_captured: 2026-06-09
source: general-purpose / haiku / bsearch
status: synthesized
relevant_outline_sections: [Section 1: Claude Code Basics + Demo, Section 2: Frameworks + Demo]
---

# Claude Code Agent Best Practices

Comprehensive research on best practices for building and using Claude Code agents, based on official documentation, engineering blogs, and community patterns.

## Core Principles

### Context Management
The most critical resource in agent work is context (tokens). Key practices:
- **Token budgeting**: Understand your model's context limit and plan accordingly
- **Compression**: System automatically compresses messages as context approaches limits
- **Explicit summarization**: In long sessions, manually summarize and archive context to preserve key information
- **Selective reading**: Use offset/limit parameters when reading large files to avoid context pollution
- **Clean input**: Provide only necessary context per message; trim irrelevant details

### Planning vs. Execution Separation
- **Separate planning phase**: Use tools like EnterPlanMode to design approaches before implementation
- **Explicit confirmation**: Get user approval on plan before major changes
- **Phase transitions**: Mark clear boundaries between discovery, planning, and execution
- **Bidirectional feedback**: Allow refinement loops—planning may reveal new requirements

### Verification and Feedback Loops
- **Self-verification**: Give agents tools to verify their own work (tests, type checking, linting)
- **Human-in-the-loop**: Structure work for periodic user feedback rather than long autonomous runs
- **Error recovery**: Design workflows where agents can handle and recover from failures
- **Progress communication**: Keep users informed of status at natural milestones

## Commands, Skills, and Subagents

### Commands
- User-invocable shortcuts (e.g., `/help`, `/model`, `/fast`)
- Lightweight, immediately executable
- Good for state changes, quick lookups, navigation
- Appear as slash-prefixed text in conversation

### Skills
- Specialized, multi-step workflows with domain knowledge
- Examples: `commit`, `review-pr`, `debug`, `plan`
- Encapsulate best practices and decision trees
- Invoked via Skill tool with optional arguments
- Expand to full prompt instructions when triggered
- Best for: tasks requiring specialized expertise or complex workflows

### Subagents
- Full autonomous agents for parallel or specialized work
- Examples: Explore, Plan, general-purpose, specialized domain agents
- Each has access to a specific set of tools
- Best for: research, complex multi-step investigation, parallel independent work
- Can run in foreground (blocking) or background (notify on completion)
- Important: Don't duplicate work—check if subagent is already working on the same task

### Decision Tree
- **Simple state change?** → Command
- **Complex best-practice workflow?** → Skill
- **Need specialized tools or research?** → Subagent
- **Multiple independent parallel tasks?** → Multiple subagents in parallel
- **Need full control and custom logic?** → Direct Bash/tool use

## Model and Effort Choice

### Model Selection
- **Haiku** (claude-haiku-4-5): Fast, cheap, good for simple tasks, research, parallel work
- **Sonnet** (claude-sonnet-4-6): Balanced; default for most work, feature implementation, moderate complexity
- **Opus** (claude-opus-4-6): Most capable; complex reasoning, multi-step analysis, difficult problems

### When to Choose Each
- **Use Haiku for**: Web research, parallel background agents, simple tasks, token-constrained work
- **Use Sonnet for**: Default implementation, features, code review, most software engineering
- **Use Opus for**: Novel problems, complex architecture, when Sonnet is insufficient

### Effort/Cost Trade-offs
- Subagent overhead: Often cheaper to use Haiku subagent for research than main context Sonnet
- Parallelization: Multiple Haiku agents may outperform single Opus on independent tasks
- Context efficiency: Fast iteration with Haiku can be better than slow iteration with Opus
- Quality gates: Use Opus for final verification of important decisions

## Context Length and Token Management

### The 1M Context Window
Current models support extremely large context (200k tokens in active budget, up to 1M possible):
- Enables multi-document analysis, large codebase exploration, long sessions
- Reduces need for artificial session boundaries
- System manages compression automatically

### Context Management Strategies
1. **Information density**: Pack meaningful context; avoid redundancy
2. **Structural clarity**: Use markdown, sections, clear headings to help compression
3. **Progressive disclosure**: Start with high-level summaries, provide details only when needed
4. **Archival patterns**: For long sessions, save summaries to files and reference them
5. **Cleanup**: Delete irrelevant context when possible (e.g., completed debugging traces)

### Surviving Compression
- Explicit cross-references survive compression better than implicit context
- Key decisions should be explicitly stated (not assumed from conversation flow)
- File contents are preserved; conversation turns get compressed
- Frontmatter and metadata survive better than narrative prose

## Permission Rules and Tool Access

### Permission Modes
- **Default**: Most tools allowed; certain risky operations require confirmation
- **Custom**: User can configure which tools auto-allow vs. prompt

### Risky Operations (Prompt Before Acting)
- Destructive: `git reset --hard`, `rm -rf`, deleting branches, overwriting files
- Hard-to-reverse: Force push, amending published commits, dependency downgrades
- Visible to others: Pushing code, creating/closing PRs, posting messages
- Systemic impact: Modifying CI/CD, changing permissions, altering shared infrastructure

### Handling Denials
- If user denies a tool: Don't retry the same call; adjust approach instead
- Ask clarifying questions if the denial is surprising
- Look for alternative paths that might be approved
- Trust user judgment on their own security boundaries

### Best Practices
- Explicitly confirm before destructive operations, even when might auto-approve
- Batch related operations to minimize permission prompts
- Use safer alternatives when possible (e.g., new commits instead of amending)
- Respect tool restrictions as safety features, not obstacles

## Hooks System

### What Hooks Are
User-configured shell commands that execute in response to tool use events:
- Defined in user settings (hooks configuration)
- Run before/after specific tool calls
- Can block operations (if hook fails) or modify behavior
- Examples: pre-commit checks, formatting, validation

### Types of Hooks
- **Pre-operation**: Run before tool executes (can block)
- **Post-operation**: Run after tool succeeds (validation, cleanup)
- **Submission**: Run when messages are submitted (formatting, checks)
- **Custom**: User-defined hooks for domain-specific validation

### Working with Hooks
- **Hook failures are blockers**: If hook fails, the operation is aborted
- **Investigate failures**: Check what the hook is validating; adjust code to satisfy it
- **Don't bypass with flags**: Avoid `--no-verify` unless explicitly requested
- **Communicate blockers**: Let user know when a hook is preventing progress
- **Suggest hook improvements**: If hook is too strict, recommend refinements

### Powerful Hook Patterns
- **Commit validation**: Check branch protection rules, require certain commit format
- **Type safety**: Enforce TypeScript compilation before commits
- **Test gates**: Require tests pass before commits or pushes
- **Formatting**: Auto-format code on save or pre-commit
- **Security scanning**: Check for secrets, vulnerable dependencies
- **Documentation**: Ensure CHANGELOG or commit descriptions updated

## Practical Patterns and Workflows

### Multi-File Refactoring
1. Use Glob to find all affected files
2. Read each file to understand current structure
3. Create a refactoring plan (possibly via EnterPlanMode)
4. Edit files in logical order (dependencies first)
5. Run tests/type check after each change or batch
6. Commit with clear message explaining refactoring

### Error Investigation Workflow
1. **Reproduce**: Understand the exact conditions of failure
2. **Isolate**: Find minimal reproducible example
3. **Trace**: Follow the error through the code path
4. **Verify fix**: Test that fix actually resolves the issue
5. **Check side effects**: Ensure no new problems introduced
6. Use `ce-debug` skill for complex investigations

### Research and Planning
- **Separate research phase**: Use subagents for web research, documentation review
- **Consolidate findings**: Write to PRACTICAL_NOTES.md or similar
- **Plan in isolation**: Use EnterPlanMode to design without committing
- **Present for approval**: Get user buy-in before implementation
- **Check prior work**: Always look for existing research before running new agents

### Code Review Workflow
1. Understand context: read relevant project docs, recent commits
2. Review changes holistically: understand intent first
3. Check for correctness: logic, edge cases, error handling
4. Check for quality: naming, tests, documentation
5. Verify against standards: existing patterns, CLAUDE.md rules
6. Summarize findings: clear, actionable feedback

## Common Pitfalls

### Context Mistakes
- **Context pollution**: Reading huge files unnecessarily inflates budget
- **Redundant context**: Including same information multiple times
- **Lost summaries**: Forgetting key information when compression occurs
- **Poor archival**: Not saving important results before session ends

### Workflow Mistakes
- **Premature implementation**: Skipping planning for complex features
- **No verification**: Assuming code works without tests or checks
- **Wrong tool choice**: Using Opus for tasks Haiku could handle
- **Scope creep**: Adding improvements beyond the requested change

### Collaboration Mistakes
- **No confirmation for risky actions**: Proceeding without user buy-in
- **Ignoring hook failures**: Treating validation as suggestions
- **Assuming intent**: Not clarifying ambiguous requirements
- **Silent failures**: Not communicating when progress is blocked

### Quality Mistakes
- **Insufficient testing**: Not verifying implementation works
- **Missing edge cases**: Only testing happy path
- **No documentation**: Changes without explaining why
- **Over-engineering**: Adding abstraction for one-time operations

## Advanced Techniques

### Parallel Workflow Coordination
- Use multiple Haiku subagents for independent research
- Coordinate results in main context
- Useful for: exploring multiple approaches, researching cross-cutting topics
- Pattern: Launch all agents, wait for completion, synthesize results

### Non-Interactive Automation
- Structure work so agent can proceed without confirmation
- Use clear state transitions (pending → in_progress → completed)
- Implement fallback behaviors for ambiguous cases
- Communicate status explicitly

### Adversarial Review
- Actively construct failure scenarios during code review
- Break assumptions: what if input is empty? Null? Max size?
- Check error paths: are all exceptions handled?
- Consider security: is there injection risk? Auth bypass? Information leak?

### Session Checkpointing
- Save important discoveries to files (not just conversation)
- Document decisions in project files (WORKING_LOG.md style)
- Create summaries before context limits approached
- Design work so session can be paused and resumed

## Operational Excellence

### Error Handling
- Don't use destructive actions as shortcuts (e.g., git reset --hard)
- Investigate root cause; fix underlying issue
- Implement proper error recovery workflows
- Test error paths explicitly

### File Reading Efficiency
- Use Glob for pattern matching (not bash find)
- Use Grep for content search (not bash grep)
- Specify offset/limit for large files
- Read only necessary portions of codebase

### Communication Patterns
- Lead with the answer, not the reasoning
- Status updates at natural milestones (not every step)
- Explicit decisions presented to user (not implied)
- Clear blockers and when user input needed

### Testing and Verification
- Run tests after significant changes
- Type-check if applicable
- Manual verification for UI/visual changes
- Use linters and formatters where configured

## Decision Frameworks

### When to Scope-Check
- Ambiguous feature requests
- Changes affecting multiple systems
- When effort estimate is unclear
- If requirements seem incomplete

### When to Use EnterPlanMode
- Multi-step implementation
- Multiple possible approaches
- Significant code changes
- User should approve approach before work

### When to Use Subagents
- Independent parallel work needed
- Specialized tool access required
- Research-heavy task
- Want to preserve main context

### When to Create Tasks (TaskCreate)
- Complex multi-step workflows
- Work spanning multiple sessions
- Need explicit progress tracking
- Shared work with other agents

## Key References

Research sourced from:
- Official Claude Code documentation (code.claude.com)
- Anthropic engineering guides and best practices
- Community patterns and case studies
- Claude Code skill implementations
- User experience patterns from Claude Code sessions
