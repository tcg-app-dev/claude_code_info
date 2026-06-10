---
title: Claude Code Essential Commands and Workflow Tips
date_captured: 2026-06-09
source: general-purpose / haiku / bsearch
status: synthesized
relevant_outline_sections: ["1.7 Essential Commands & Workflow Tips"]
---

# Claude Code Essential Commands and Workflow Tips

## Overview

Claude Code provides 60+ built-in slash commands and bundled skills that control the agentic environment from inside a session. Commands are recognized when they appear at the start of a message and can accept arguments. Type `/` to see all available commands, or type `/` followed by characters to filter autocomplete.

---

## Context Management Commands

### /clear

**What it does:** Wipes the entire conversation history and frees up virtually all context window space that was being consumed by the chat thread.

**What persists:** File edits made during the session remain; only the conversation history is erased.

**Best use cases:**
- Between unrelated tasks when you don't need any prior context
- When starting genuinely new work and want a fresh context window
- After accumulating too many corrections or failed approaches in one conversation

**How to use:**
```
/clear
```

**Key principle:** Use /clear when switching to completely different work. Do not use it when you want to preserve context about the codebase or decisions made earlier.

---

### /compact

**What it does:** Uses the model to generate a summary of everything discussed, then replaces the full message history with that condensed version. A 70,000-token conversation might compress down to around 4,000 tokens while preserving intent and direction.

**Preservation:** Key information survives compaction—API changes, code patterns, modified file lists, and test commands remain intact if properly specified in CLAUDE.md compaction instructions.

**Command syntax:**
```
/compact                          # Summarize with default instructions
/compact Focus on the API changes # Summarize with custom focus instructions
```

**Best use cases:**
- After each discrete task to free up token budget
- When you want Claude to remember context from earlier in the session but need space for more work
- When context usage reaches 60% capacity (before the ~80% threshold where auto-compact activates)

**Timing recommendation:** Run /compact every 30-45 minutes of active work or after each major milestone. Target 60% context utilization, not 95%.

**Auto-compaction:** Claude Code automatically compacts conversation history when approaching context limits, preserving important code and decisions while freeing space.

**Custom preservation:** Add instructions to CLAUDE.md like `"When compacting, always preserve the full list of modified files and any test commands"` to ensure critical context survives summarization.

---

### /context

**What it does:** Shows a visualization of context usage, revealing where the context window is being consumed (conversation history, file contents, command outputs, etc.).

**Best use cases:**
- Understanding where tokens are being spent in a long session
- Identifying bloated conversation history or large file reads
- Making decisions about when to /clear or /compact

---

### /branch

**What it does:** Forks the conversation into a separate branch, allowing you to explore parallel approaches without affecting the main conversation thread.

**Best use cases:**
- Exploring multiple implementation strategies
- Keeping experimental work separate from main progress
- Comparing different solutions side-by-side

---

## Rewind and Checkpoint Commands

### /rewind (or double-press Escape)

**What it does:** Opens the rewind menu to restore conversation state, code state, or both to any previous checkpoint. Every prompt you send creates an automatic checkpoint with a snapshot of files.

**Menu options:**
- Restore conversation only (keep code changes, revert to earlier conversation)
- Restore code only (keep conversation, revert to earlier code)
- Restore both (revert everything to that point)
- Summarize from here (condense messages from that point forward, keeping earlier context)
- Summarize up to here (condense earlier messages, keeping recent context in full)

**Activation methods:**
```
Esc + Esc              # Double-press Escape
/rewind                # Use the slash command
```

**Key limitation:** Checkpoints only track changes made by Claude, not external processes. This is not a replacement for git—use git for definitive version control.

**Network operations:** API calls, database queries, and time-sensitive operations cannot be undone through checkpoints.

**Persistence:** Checkpoints persist across sessions, so you can close your terminal and still rewind later.

---

## Planning and Exploration Commands

### /plan (or Shift+Tab twice)

**What it does:** Activates plan mode, a read-only permission state where Claude can analyze, search files, and create detailed plans, but cannot modify files until approval.

**Activation methods:**
```
/plan                    # Switch into plan mode for the next prompt
Shift+Tab Shift+Tab      # Toggle plan mode on/off
```

**What Claude can do in plan mode:**
- Read files and view directory listings
- Run Bash commands (query/analysis only, no state changes)
- Research architecture and understand codebase
- Create numbered implementation plans
- Ask clarifying questions

**What Claude cannot do in plan mode:**
- Edit or write files
- Run shell commands that modify state
- Commit or push changes
- Execute tools with side effects

**Workflow:**
1. Enter plan mode
2. Ask Claude to read files and answer questions without making changes
3. Claude reads files and provides analysis without touching code
4. Ask Claude to create a detailed implementation plan
5. Exit plan mode and switch to default mode for implementation
6. Claude codes, verifies against its plan

**When to use plan mode:**
- For changes affecting 3+ files or architecture
- When uncertain about the approach
- When unfamiliar with the code being modified
- For large-scale changes with multiple decision points

**When to skip plan mode:**
- If you can describe the exact diff in one sentence
- For small, obvious fixes (typos, renaming, adding a log line)
- When scope is already clear and approach is straightforward

**Planning principle:** Planning before implementation reduces errors significantly. If a 20-decision task has 80% success rate per decision, doing them without planning yields ~1% success rate overall. Planning collapses ambiguity into a reviewed spec where each decision lands near 100%.

---

### /goal

**What it does:** Sets a completion condition that Claude works toward autonomously without you prompting each step. After each turn, a small fast model checks whether the condition holds and guides Claude's next action.

**Command syntax:**
```
/goal Compile successfully and pass all tests
/goal show                 # Show current goal status
/goal clear               # Clear the active goal (aliases: stop, off, reset, none, cancel)
```

**Activation modes:**
- `/goal <condition>` sets or replaces the active goal and starts a turn immediately

**How it evaluates:**
- After each turn, a fast evaluation model checks: Does the goal hold?
- "Yes" clears the goal and records an achieved entry in transcript
- "No" tells Claude to keep working and includes the reason as guidance for the next turn

**Effective condition structure:**
A condition that holds up across many turns usually includes:
- One measurable end state (test result, build exit code, file count, empty queue)
- A stated check (how Claude should prove it: "npm test exits 0", "git status is clean")
- Constraints that must not change on the way there (which test files must not be modified)

**Best use cases:**
- Migrating a module to a new API until every call site compiles and tests pass
- Implementing a design doc until all acceptance criteria hold
- Splitting a large file into focused modules until each is under a size budget
- Working through a labeled issue backlog until the queue is empty

**Example conditions:**
```
/goal The test suite passes, no files are deleted, and git diff shows only new features
/goal All TypeScript errors are resolved and code builds without warnings
/goal The refactor is complete, test coverage is above 80%, and no new console errors
```

---

## Side Questions Without Interruption

### /btw (By The Way)

**What it does:** Creates a side-chain conversation where you can ask questions while Claude is working. The answer appears in a dismissible overlay, your main task keeps running, and the conversation history stays clean.

**Key characteristics:**
- Side questions have full visibility into the current conversation
- Questions appear in an overlay, not in main conversation history
- No tool access: /btw cannot run commands or edit files
- Does not bloat conversation history

**Inverse of subagents:** /btw sees your full conversation but has no tools; a subagent has full tools but starts with empty context.

**When to use /btw vs subagents:**
- Use /btw to ask about what Claude already knows from this session
- Use a subagent to go find out something new

**Example use cases:**
- Quick clarifications while Claude is implementing
- Asking about context from earlier in the session
- Checking quick details without interrupting main flow

---

## Model and Performance Commands

### /model

**What it does:** Switches the AI model or adjusts settings for the current session.

**Use cases:**
- Switching between models for different task complexity
- Adjusting performance characteristics
- Managing token usage by choosing appropriate model variants

---

### /effort

**What it does:** Sets the reasoning level or effort Claude applies to the current task.

**Use cases:**
- Adjusting how much computational effort Claude spends
- Trading off speed vs. quality for different task types
- Managing token usage for different workload types

---

### /fast

**What it does:** Enables fast mode for quicker responses. Fast mode uses the same Claude Opus 4.6 model but with faster output characteristics.

**Trade-off:** Faster responses at the potential cost of slightly reduced response quality.

**When to use:**
- Exploration and investigation phases
- When you need quick feedback loops
- Early iterations before finalizing work

---

## Memory and Configuration Commands

### /memory

**What it does:** Opens your CLAUDE.md memory file for editing in your default editor.

**Purpose:** CLAUDE.md files store project conventions, coding standards, build commands, and preferences that persist across all sessions.

**Scope of memory files:**
- System-wide CLAUDE.md at `~/.claude/CLAUDE.md` applies to all sessions
- Project-level CLAUDE.md at `./CLAUDE.md` is version-controlled with the project
- Personal project notes at `./CLAUDE.local.md` (add to .gitignore) for private instructions
- Child CLAUDE.md files in subdirectories are pulled in when reading files in those directories

**When Claude reads CLAUDE.md:**
- Every session startup loads project-level and system-wide memory
- CLAUDE.md is loaded automatically at the start of every conversation

**Guidelines for CLAUDE.md:**
- Include: Bash commands Claude can't guess, code style rules differing from defaults, testing instructions, repository etiquette, architectural decisions, developer environment quirks, common gotchas
- Exclude: Things Claude can figure out by reading code, standard language conventions, detailed API documentation (link instead), information that changes frequently, long explanations or tutorials, file-by-file codebase descriptions, things that are self-evident

**Quality principle:** If Claude keeps ignoring a rule despite it being in CLAUDE.md, the file is too long and the rule is getting lost. Ruthlessly prune. If Claude already does something correctly without the instruction, delete it or convert it to a hook.

**Markdown imports in CLAUDE.md:**
Use `@path/to/import` syntax to include other files:
```markdown
See @README.md for project overview and @package.json for available npm commands.

# Additional Instructions
- Git workflow: @docs/git-instructions.md
- Personal overrides: @~/.claude/my-project-instructions.md
```

---

### /init

**What it does:** Initializes a new project with a CLAUDE.md guide. Should be run in every new repository.

**How it works:**
- Analyzes your codebase to detect build systems, test frameworks, and code patterns
- Generates a starter CLAUDE.md file with foundational project documentation
- Establishes project conventions and guidelines
- Sets up the foundation for context persistence across sessions

**When to use:** At the beginning of working with a new codebase in Claude Code.

---

## Skill and Workflow Commands

### /skills

**What it does:** Lists and manages bundled and custom skills. Skills teach Claude new commands and reusable workflows.

**Skill structure:** A single SKILL.md file in `.claude/skills/` directory defines "do this task this way."

**Bundled skills (examples):**
- /batch: Handles large-scale codebase changes in parallel by decomposing work into independent units, implementing each in isolated git worktrees, and opening PRs
- /code-review: Reviews the current diff for bugs and cleanups with adjustable effort levels
- /code-review ultra: Scales code review to cloud multi-agent review

**How skills work:** Claude applies them automatically when relevant, or you can invoke them directly with `/skill-name`.

**Custom skill example:**
```markdown .claude/skills/fix-issue/SKILL.md
---
name: fix-issue
description: Fix a GitHub issue
disable-model-invocation: true
---
Analyze and fix the GitHub issue: $ARGUMENTS.

1. Use `gh issue view` to get the issue details
2. Understand the problem described in the issue
3. Search the codebase for relevant files
4. Implement the necessary changes to fix the issue
5. Write and run tests to verify the fix
6. Ensure code passes linting and type checking
7. Create a descriptive commit message
8. Push and create a PR
```

Invoke with: `/fix-issue 1234`

---

## Help and Documentation Commands

### /help

**What it does:** Lists all available commands with descriptions specific to your environment.

**Important:** Not every command appears for every user. Availability depends on:
- Your platform (Darwin, Linux, Windows)
- Your plan (free, pro, enterprise)
- Your environment (CLI vs. desktop vs. web)

**Scope:** Provides a complete reference for all commands available in your specific Claude Code instance.

---

## Additional Useful Commands

### /mcp

**What it does:** Manages MCP (Model Context Protocol) servers that connect external tools like Notion, Figma, databases, monitoring systems, and issue trackers.

**Use cases:** Implementing features from issue trackers, querying databases, analyzing monitoring data, integrating designs from Figma, automating workflows.

**Activation:** Run `claude mcp add` to connect external tools.

---

### /agents

**What it does:** Opens the manager for subagents—Claude can delegate side tasks to specialized assistants running in their own context.

**Benefits:** Exploration happens in separate context windows, keeping your main conversation clean for implementation.

**When to use subagents:**
- Use `/agents` to manage subagents for investigation and verification
- Delegate research with: "use subagents to investigate X"
- Use for code review: "use a subagent to review this code for edge cases"

**Subagent custom definitions:** Create specialized assistants in `.claude/agents/` with their own tools and models.

---

### /permissions

**What it does:** Manages tool permissions and approval rules for the session.

**Permission modes:**
- Default mode: Requests permission for actions that might modify your system
- Auto mode: A classifier model reviews commands and blocks only risky actions (scope escalation, unknown infrastructure, hostile content)
- Sandboxing: OS-level isolation that restricts filesystem and network access

**Use cases:**
- Allowlist specific safe commands like `npm run lint` or `git commit`
- Set up auto mode for uninterrupted execution
- Configure sandbox restrictions for isolated work

---

### /cost or /tokens

**What it does:** Views token usage and cost information for the current session.

**Use cases:**
- Understanding where tokens are being spent
- Tracking costs across sessions
- Making decisions about when to compact or clear context

---

### /doctor

**What it does:** Diagnoses Claude Code installation and configuration issues.

**Use cases:** Troubleshooting setup problems, verifying tool availability, checking environment configuration.

---

### /batch

**What it does:** Decomposes large changes into independent units and runs each in its own git worktree in parallel.

**Workflow:**
1. You describe the large-scale change
2. /batch automatically breaks it into independent tasks
3. Each task runs in its own worktree with its own session
4. Each opens a PR when complete
5. You review the PRs without conflicts

---

### /tasks

**What it does:** Lists work running in the background of the current session, allowing you to monitor parallel execution.

---

### /background

**What it does:** Detaches the whole session to keep running as a background agent and frees your terminal.

**Use cases:** Starting long-running tasks and continuing other work without waiting for completion.

---

## Keyboard Shortcuts and Quick Actions

### Single Escape (Esc)

**What it does:** Stops Claude's current response/action mid-execution.

**Result:** Context is preserved, so you can redirect Claude with a new prompt.

**Distinction from double-escape:** Single Escape is a brake; double Escape is reverse.

---

### Double Escape (Esc + Esc)

**What it does:** Opens the rewind menu to restore to previous checkpoints.

**Same as:** Running `/rewind` command.

---

### Ctrl+G

**What it does:** Opens the plan in your text editor for direct editing before Claude proceeds.

**Use case:** When in plan mode, edit the plan directly without having Claude regenerate it.

---

### Shift+Tab (twice)

**What it does:** Toggles plan mode on/off.

**Equivalent to:** Using the `/plan` command.

---

## Workflow Patterns and Best Practices

### Context Management Strategy

**Aggressive context management is essential** because LLM performance degrades as context fills. Context holds your entire conversation (every message, file read, and command output), and this fills up fast.

**Recommended practices:**
- /clear between unrelated tasks to reset context entirely
- /compact after each discrete task to free up token budget while preserving key info
- Target 60% context utilization, well before the ~80% auto-compact threshold
- Run /context to see where the window is going
- Use /btw for quick questions that shouldn't bloat history
- Use subagents for investigation so exploration doesn't consume main context
- Track context continuously with custom status line

---

### Exploration → Planning → Implementation → Commit

**Four-phase recommended workflow:**

1. **Explore (Plan Mode):** Enter plan mode and ask Claude to read files and answer questions without making changes
   ```
   read /src/auth and understand how we handle sessions
   ```

2. **Plan (Plan Mode):** Ask Claude to create a detailed implementation plan
   ```
   I want to add Google OAuth. What files need to change? Create a plan.
   ```
   Optionally edit the plan with Ctrl+G before proceeding.

3. **Implement (Default Mode):** Switch out of plan mode and let Claude code, verifying against the plan
   ```
   implement the OAuth flow from your plan. write tests and fix any failures.
   ```

4. **Commit (Default Mode):** Ask Claude to commit with a descriptive message and create a PR
   ```
   commit with a descriptive message and open a PR
   ```

---

### Verification Loop

**Give Claude a way to verify its work—this is the single most impactful practice:**

**Without verification:** Claude stops when work "looks done." You become the verification loop. Every mistake waits for you to notice it.

**With verification:** Claude runs a check (tests, build, linter, screenshot comparison), reads the result, and iterates until it passes. The loop closes on its own.

**Verification types:**
- Test suite with pass/fail signal
- Build exit code (0 = success, non-zero = failure)
- Linter output
- Custom scripts that diff output against fixtures
- Browser screenshots compared against designs

**Implementation strategies:**
- **In one prompt:** Ask Claude to run the check and iterate in the same message
- **Across a session:** Set the check as a `/goal` condition
- **Deterministic gate:** Use a Stop hook that blocks turns until the check passes
- **Second opinion:** Use a verification subagent in fresh context to review results

---

### Session Hygiene and Common Pitfalls

**The kitchen sink session:** You start with one task, ask something unrelated, go back to the first task. Context fills with irrelevant information.
- Fix: `/clear` between unrelated tasks

**Correcting over and over:** Claude does something wrong, you correct it, it's still wrong, you correct again. Context pollutes with failed approaches.
- Fix: After two failed corrections, `/clear` and write a better initial prompt

**Overly long CLAUDE.md:** File is too long, Claude ignores half of it because important rules get lost in noise.
- Fix: Ruthlessly prune. If Claude already does something correctly without the instruction, delete it

**Trust-then-verify gap:** Claude produces plausible-looking implementation that doesn't handle edge cases.
- Fix: Always provide verification (tests, scripts, screenshots)

**Infinite exploration:** You ask Claude to "investigate" something without scoping it. Claude reads hundreds of files, filling context.
- Fix: Scope investigations narrowly or use subagents so exploration doesn't consume main context

---

### Using External Tools Effectively

**CLI tools are the most context-efficient way to interact with external services:**

**Recommended tools:**
- `gh` (GitHub): Creating issues, opening PRs, reading comments
- `aws`, `gcloud`: Cloud service interactions
- `sentry-cli`: Error tracking and monitoring
- Custom domain-specific CLIs

**Tell Claude to use CLI tools:** "Use the 'gh' CLI to create a pull request" or "Use 'foo-cli-tool --help' to learn about foo tool, then use it to solve A, B, C."

**Without CLI tools:** Claude can use API endpoints but faces rate limits and context inefficiency.

---

## Multi-Session and Parallel Workflows

### Running Multiple Claude Sessions

**Approaches for parallelization:**

**Worktrees:** Run separate CLI sessions in isolated git checkouts so edits don't collide. Each change happens in its own worktree.

**Desktop app:** Manage multiple local sessions visually, each in its own worktree.

**Claude Code on the web:** Run sessions on Anthropic-managed cloud infrastructure in isolated VMs.

**Agent teams:** Automated coordination of multiple sessions with shared tasks, messaging, and a team lead.

### Writer/Reviewer Pattern

Use two sessions for quality-focused code review:

| Session A (Writer)                              | Session B (Reviewer)                                                                   |
|------------------------------------------------|----------------------------------------------------------------------------------------|
| `Implement a rate limiter for our API`        |                                                                                        |
|                                                | `Review the rate limiter implementation. Look for edge cases, race conditions.`         |
| `Here's the feedback: [output]. Address them.` |                                                                                        |

---

### Non-Interactive Mode for Automation

**Use `claude -p "prompt"` to run Claude non-interactively without a session:**

```bash
# One-off queries
claude -p "Explain what this project does"

# Structured output for scripts
claude -p "List all API endpoints" --output-format json

# Streaming for real-time processing
claude -p "Analyze this log file" --output-format stream-json --verbose
```

**Integrations:** CI pipelines, pre-commit hooks, automated workflows.

**Permission control:** Use `--allowedTools` to restrict what Claude can do in unattended runs.

---

## Design Philosophy

**Claude Code is agentic, not chatbot-like:** Unlike a chatbot that answers questions and waits, Claude Code can read files, run commands, make changes, and autonomously work through problems while you watch, redirect, or step away entirely.

**Central constraint is context:** Context window fills up fast. A single debugging session or codebase exploration might generate tens of thousands of tokens. LLM performance degrades as context fills. The context window is the most important resource to manage.

**Autonomy with control:** Commands and modes (plan mode, goal, auto mode) let you dial up or down Claude's autonomy depending on task size and your confidence in the approach.

---

## Related Concepts and Tools

- **CLAUDE.md:** Project memory file that persists across sessions
- **SKILL.md:** Reusable domain knowledge and workflows
- **Hooks:** Scripts that run automatically at specific points in Claude's workflow
- **MCP servers:** External tool integrations (Notion, Figma, databases, etc.)
- **Subagents:** Specialized assistants running in separate contexts
- **Plugins:** Bundled skills, hooks, subagents, and MCP servers from community/Anthropic
- **Sandboxing:** OS-level isolation for restricted filesystem and network access

---

## Sources and References

- [Best practices for Claude Code - Claude Code Docs](https://code.claude.com/docs/en/best-practices)
- [Commands - Claude Code Docs](https://code.claude.com/docs/en/commands)
- [How to Use the /compact Command in Claude Code to Prevent Context Rot | MindStudio](https://www.mindstudio.ai/blog/claude-code-compact-command-context-management)
- [Managing Your Context Window: Clear vs. Compact in Claude Code | Medium](https://medium.com/@nustianrwp/managing-your-context-window-clear-vs-compact-in-claude-code-8b00ae2ed91b)
- [Claude Code Commands Cheat Sheet (2026)](https://www.scriptbyai.com/claude-code-commands-cheat-sheet/)
- [Claude Code Cheat Sheet - Shortcuts, Commands, Tips [2026]](https://computingforgeeks.com/claude-code-cheat-sheet/)
- [Getting More Out of Claude Code in the Terminal](https://marmelab.com/blog/2026/05/12/claude-code-hidden-commands.html)
- [Claude Code Context Management: /clear, /compact, and ...](https://blink.new/blog/claude-code-context-management)
- [How Context Compounding Works in Claude Code (And How to Stop It) | MindStudio](https://www.mindstudio.ai/blog/claude-code-context-compounding-explained)
- [Claude Code Context Management Guide - Long-Running Sessions](https://www.sitepoint.com/claude-code-context-management/)
- [Managing Claude Code Context - Reduce Usage & Maximize Limits | MCPcat](https://mcpcat.io/guides/managing-claude-code-context/)
- [Your Time Machine for Code: Double Esc to Rewind When Things Go Wrong - DEV Community](https://dev.to/rajeshroyal/your-time-machine-for-code-double-esc-to-rewind-when-things-go-wrong-53pa)
- [How to edit your previous prompt in Claude Code | @kentgigger](https://kentgigger.com/posts/claude-code-escape-escape-shortcut)
- [ClaudeLog - Claude Code Docs, Guides, Tutorials & Best Practices](https://claudelog.com/mechanics/rewind/)
- [The Essential Claude Code Shortcuts | egghead.io](https://egghead.io/the-essential-claude-code-shortcuts~dgsee)
- [Claude Code: Tips and Tricks [AI Tinkerers - Post-Training]](https://post-training.aitinkerers.org/p/claude-code-tips-and-tricks)
- [Claude Code Rewind: Undo Changes Instantly with Checkpoints | wmedia.es](https://wmedia.es/en/tips/rewind-changes-instantly-with-checkpoints)
- [Claude Code Complete Command Reference | CLI, Slash Commands & Shortcuts Cheat Sheet [2026 Edition] - SmartScope](https://smartscope.blog/en/generative-ai/claude/claude-code-reference-guide/)
- [claude-howto/01-slash-commands/README.md at main · luongnv89/claude-howto](https://github.com/luongnv89/claude-howto/blob/main/01-slash-commands/README.md)
- [Claude Code Slash Commands - prg.sh](https://prg.sh/notes/Claude-Code-Slash-Commands)
- [Shipyard | Claude Code CLI Cheatsheet: config, commands, prompts, + best practices](https://shipyard.build/blog/claude-code-cheat-sheet/)
- [50 Claude Code Tips and Best Practices For Daily Use](https://www.builder.io/blog/claude-code-tips-best-practices)
- [GitHub - shanraisshan/claude-code-best-practice: from vibe coding to agentic engineering](https://github.com/shanraisshan/claude-code-best-practice)
- [Claude Code: Workflows and Best Practices 2026](https://smart-webtech.com/blog/claude-code-workflows-and-best-practices/)
- [Claude Code Workflow: How It Works and How to Use It in Production](https://www.truefoundry.com/blog/claude-code-workflow-guide)
- [Claude Code Best Practices: Inside the Creator's 100-Line Workflow](https://mindwiredai.com/2026/03/25/claude-code-creator-workflow-claudemd/)
- [Claude Code power user tips | Claude Help Center](https://support.claude.com/en/articles/14554000-claude-code-power-user-tips)
- [Claude Code in Real Workflows: The Honest Guide to What Actually Works | Medium](https://medium.com/@iquantumdigital/claude-code-in-real-workflows-the-honest-guide-to-what-actually-works-10b8479c7200)
- [Keep Claude working toward a goal - Claude Code Docs](https://code.claude.com/docs/en/goal)
- [Claude Code /goal: A Field Guide with Games | Medium](https://medium.com/@jason.croucher/claude-code-goal-a-field-guide-with-games-f6f3b617ce5b)
- [Introduction to Claude Code goal mode: 6 key points](https://help.apiyi.com/en/claude-code-goal-mode-keep-working-until-done-guide-en.html)
- [What Is the /goal Command in Claude Code? Autonomous Long-Running Tasks Explained | MindStudio](https://www.mindstudio.ai/blog/claude-code-goal-command-autonomous-tasks)
- [Mastering Claude Code /goal: The Ultimate 2026 Guide](https://amitray.com/claude-code-goal-command-guide-2026/)
- [Claude Code: The Autonomous Commands That Finish Work While You Sleep | Medium](https://medium.com/@richardhightower/claude-code-the-autonomous-commands-that-finish-work-while-you-sleep-goal-loop-batch-etc-7acb82bf46b1)
- [Claude Code's /goal Command - by Avi Chawla](https://blog.dailydoseofds.com/p/claude-codes-goal-command)
- [How to build a Claude Code/goal Better than 99% of People](https://gaodalie.substack.com/p/how-to-build-a-claude-codegoal-better)
- [The Complete Claude /goal Guide for AI Agents (2026)](https://linas.substack.com/p/the-complete-claude-goal-guide)
- [How to Use the Claude Code /btw Command to Save Tokens | MindStudio](https://www.mindstudio.ai/blog/claude-code-btw-command-save-tokens)
- [I Tried (New) Claude Code /btw Command | Medium](https://medium.com/@joe.njenga/i-tried-new-claude-code-btw-command-now-you-can-chat-as-you-code-fbcbd80de7c6)
- [Claude Code /btw Command — Ask Quick Questions Without Wasting Tokens](https://www.howdoiuseai.com/blog/2026-03-12-the-simple-btw-command-that-cuts-claude-code-costs)
- [What is Claude Code's /btw Command? Quick Guide | BSWEN](https://docs.bswen.com/blog/2026-03-12-claude-code-btw-command-explained/)
- [Claude Code /btw: Ask a Side Question Without Losing Context — Vincent's Blog](https://blog.vincentqiao.com/en/posts/claude-code-btw/)
- [Mastering Claude Code's /btw, /fork, and /rewind: The Context Hygiene Toolkit | Medium](https://pub.towardsai.net/mastering-claude-codes-btw-fork-and-rewind-the-context-hygiene-toolkit-5ceefa59623d?gi=49697b2c5651)
- [Ask Questions While Claude Code Is Working with /btw | wmedia.es](https://wmedia.es/en/tips/claude-code-btw-side-question)
- [ClaudeLog - Claude Code Docs, Guides, Tutorials & Best Practices (Plan Mode)](https://claudelog.com/mechanics/plan-mode/)
- [Claude Code Plan Mode: The Complete Guide (2026)](https://www.vibecodingacademy.ai/blog/claude-code-plan-mode-complete-guide)
- [Common workflows - Claude Code Docs](https://code.claude.com/docs/en/common-workflows)
- [Claude Code Plan Mode: The Complete 2026 Guide](https://www.anyonebuilds.com/guides/claude-code-plan-mode)
- [Claude Code Plan Mode (2026): When to Use It and How to Get Real Value](https://www.claudedirectory.org/blog/claude-code-plan-mode-guide)
- [Claude Code Plan Mode: Design Review-First Refactoring Loops | DataCamp](https://www.datacamp.com/tutorial/claude-code-plan-mode)
- [How to Use Plan Mode in Claude Code (VS Code)? | Medium](https://medium.com/@automateandtweak/how-to-use-plan-mode-in-claude-code-vs-code-the-smart-way-to-code-with-ai-by-automate-and-tweak-4b3d4f3e5e3d)
- [Claude Code Memory: CLAUDE.md, Auto Memory & Context Management (2026 Guide)](https://skillsplayground.com/guides/claude-code-memory/)
- [Getting More Out of Claude Code (1) — Memory, Skills, and Hooks](https://rhcwlq89.github.io/en/blog/claude-code-advanced-guide-1/)
- [How Claude remembers your project - Claude Code Docs](https://code.claude.com/docs/en/memory)
- [claude-howto/02-memory/README.md at main · luongnv89/claude-howto](https://github.com/luongnv89/claude-howto/blob/main/02-memory/README.md)
- [Claude Code: Memory — Teaching Claude Your Project's DNA | Medium](https://medium.com/@luongnv89/claude-code-memory-teaching-claude-your-projects-dna-45c4beca6121)
