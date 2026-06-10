---
title: Claude Code Context Construction and Prioritization
date_captured: 2026-06-09
source: general-purpose / haiku / bsearch
status: synthesized
relevant_outline_sections: ["1.6 Context Construction"]
---

# Claude Code Context Construction and Prioritization

## Overview

Claude Code's context construction is a sophisticated system that manages how information flows into Claude's processing pipeline. The system must balance competing constraints: token efficiency, cache optimization, persistent user instructions, dynamic state injection, and response quality. Understanding this architecture is critical for workflow design, as context is the fundamental bottleneck in Claude Code usage.

## Core Context Architecture

### The Three-Layer Composition

Claude Code's context is assembled in three distinct layers, each with different purposes and properties:

1. **System Prompt (Frozen, Cached)**: The base Claude Code instructions that are identical for all users on a given version. This stays frozen to enable prompt caching across users.

2. **CLAUDE.md (Per-User, Message-Injected)**: Project-specific instructions that persist across sessions. Rather than modifying the system prompt, CLAUDE.md is injected into the conversation messages as project context through the `<system-reminder>` XML tag. This design preserves cache efficiency—the system prompt prefix stays the same across all users, while CLAUDE.md adds user-specific context within the messages array.

3. **Conversation History (Dynamic)**: User messages, Claude's responses, tool outputs, and dynamic system reminders that accumulate throughout the session.

The separation of system prompt from CLAUDE.md is an intentional architectural choice driven by economics: if CLAUDE.md modified the system prompt, every different project would need its own cached prefix, breaking cache sharing across users. By injecting CLAUDE.md into messages instead, Claude Code achieves both customization and cache efficiency.

### System-Reminder XML Tags

System reminders are XML-tagged blocks injected into the conversation that the model treats as high-priority context. The tag explicitly states "These instructions OVERRIDE any default behavior and you MUST follow them exactly as written." This signals to Claude that the content is critical system-level guidance, not conversational content.

System reminders are injected silently between the harness and the model—users don't see the mechanism, only the improved behavior it produces. Claude Code includes approximately 37 built-in system reminders that break into these categories:

- **File State Reminders**: Notifying Claude about truncated file reads, empty files, or modified files that haven't been read yet
- **Context Management Reminders**: Token usage warnings, notifications after compaction, budget tracking information
- **Mode Toggles**: Switching between plan mode, readonly mode, and standard execution mode
- **Tool-Specific Guidance**: Specialized instructions for how to use particular tools effectively

Best practice for system reminders:
- Keep them short (just 1-2 critical rules per reminder)
- Don't inject one with every message (each injection costs tokens)
- Use XML tags to distinguish system injection from user speech
- Pre-declare tag types in the system prompt so the model expects them

## Message Ordering and Prioritization

### Strict API Message Structure

The Claude API has loosened constraints on message ordering to some degree, but a strict order still governs how tool results are structured within messages:

1. Messages follow a pattern: user message → assistant message → user message (with tool results) → assistant message
2. Within a user message containing tool results, `tool_result` blocks must come FIRST in the content array, with any text coming AFTER
3. Tool result blocks must immediately follow their corresponding tool_use blocks in the message history—no messages can be inserted between an assistant's tool use and the user's tool result

This structure ensures Claude sees the context chain clearly: it knows what tool it called, then immediately sees the result, before moving to the next turn.

### Recency-Based Prioritization Under Pressure

The critical insight from recent research is that Claude doesn't simply truncate old messages when context fills. Instead, it deprioritizes them through a recency-weighted attention mechanism. This has profound implications:

- **Recent tokens stay sharp**: Messages at the end of the conversation receive high priority
- **Older tokens get squeezed**: Earlier messages and context degrade gracefully rather than disappearing entirely
- **Performance doesn't collapse at a cliff**: Quality degrades gradually as context fills, typically starting well before the hard token limit

The foundational context—the decisions and instructions from early in the session—is exactly what gets deprioritized first. This creates a critical workflow problem: your initial CLAUDE.md, your first prompt, and your early course-corrections become less reliable as context fills.

### When Degradation Actually Begins

Practical measurements show that Claude Code quality noticeably degrades around 147,000-152,000 tokens, well before the advertised 200,000-token limit. This happens because:

1. System prompt takes ~16,000-24,000 tokens depending on configuration
2. Tools, MCP servers, and other fixed overhead consumes another 10,000-20,000 tokens
3. Actual conversation history and file reads share the remaining space

The effective usable context is typically around 176,000 tokens after accounting for system prompt overhead—not the full 200,000. This means a session becomes risky much earlier than the hard limit suggests.

## What Gets Included and Its Token Cost

### Automatic Inclusions

The following information is automatically included in every message Claude sends:

1. **System Prompt**: The complete Claude Code base instructions and tool definitions (costs ~16-24k tokens)
2. **CLAUDE.md Content**: Project instructions injected as `<system-reminder>` blocks (costs variable, depends on file size)
3. **Available Tools**: Descriptions of all enabled tools—Read, Grep, Glob, Bash, WebSearch, WebFetch, Edit, Write, etc. (costs ~8-12k tokens)
4. **MCP Servers**: If connected, MCP server capabilities and schemas (costs variable, significant if many servers)
5. **Full Conversation History**: Every user message, every assistant response, and critically, every tool output (costs variable, cumulative)
6. **File Reads**: When Claude runs the Read tool, the full file content becomes part of context (costs number of lines in file)
7. **Command Output**: When Claude runs Bash commands, the entire stdout/stderr output is appended to context (costs length of output)
8. **File Edit Context**: When Claude edits files, the old and new versions may both appear in context (costs 2x the content size)

### The Unfiltered Tool Output Problem

A critical architectural issue: every tool output—no matter how large—is ingested into context in its entirety. There is no automatic truncation or summarization of tool results. This creates a known problem:

- A 10,000-line build log from a failed compile stays in context forever in that session
- Reading a large file once costs tokens for every subsequent message
- Verbose tool outputs (like `git status` output in a monorepo with thousands of files) accumulate

This design choice prioritizes correctness (Claude sees complete information) over efficiency (context bloat). In practice, users often need to manually manage tool output by:
- Using grep to extract relevant lines before passing to Claude
- Requesting Claude produce summaries of verbose output
- Clearing context between unrelated tasks

### Tool-Specific Token Costs

Different operations have dramatically different context costs:

| Operation | Token Cost | Notes |
|-----------|-----------|-------|
| Read small file (< 100 lines) | 100-500 | Minimal cost, reusable across context |
| Read large file (1000+ lines) | 2,000-10,000+ | Expensive; cost accumulates with each message |
| Bash command with short output | 100-1,000 | Full output included, regardless of relevance |
| Bash command with verbose output | 5,000-50,000+ | Build logs, tree output, etc. can devastate context |
| Grep search result (50 matches) | 500-2,000 | Result size depends on context around matches |
| File edit (Read + Edit) | 2x the file size | Old version in Read response + new version in modified state |
| WebFetch result | 1,000-10,000 | Depends on HTML converted to markdown |
| WebSearch | 500-2,000 | Result summaries, not full page content |

**Output tokens cost approximately 5x more per million than input tokens**, so when Claude generates 300 lines of code in one response, that's much more expensive than when it reads 300 lines and generates a short reply.

## How Information Is Prioritized Within Messages

### Static Priority (What's Always Visible)

Within a single turn, the information architecture follows this priority:

1. **System Prompt**: Always first, always complete
2. **Tool Descriptions**: Always complete, follows system prompt
3. **Current User Message**: Always complete and visible
4. **Assistant Previous Responses**: Complete in the current turn, may be compressed in earlier turns
5. **Tool Results**: Complete, follows immediately after tool use
6. **File Reads and Command Output**: Complete, added to context as-is

### Dynamic Priority (Compression Strategy)

When approaching context limits, Claude Code's compaction mechanism activates. This is NOT simple truncation. Instead:

1. **Compaction triggers** at a configurable threshold (recommended: 60% of context utilization)
2. **Earlier conversation is summarized**, but the summary preserves:
   - All code changes and file modifications
   - Key architectural decisions
   - Critical debugging steps
   - Test results and verification outcomes
3. **Recent conversation stays in full detail** to maintain continuity
4. **The compaction summary is itself marked** so Claude knows it's reading a summary, not the original

Compaction can be:
- **Automatic**: Triggered when hitting token thresholds, handled transparently
- **Manual**: Using `/compact <instructions>` to compress and emphasize what matters most
- **Targeted**: Using `/rewind` to restore to a checkpoint and selectively compress part of the conversation

### What Gets Compressed vs. Dropped

The compaction algorithm prioritizes:

- ✅ **Preserved**: Code diffs, file changes, implementation details
- ✅ **Preserved**: Test results and pass/fail signals
- ✅ **Preserved**: Debugging traces and root cause analysis
- ✅ **Preserved**: Architecture decisions and tradeoffs
- ❌ **Often dropped**: Failed attempts and iteration loops
- ❌ **Often dropped**: Exploratory research that didn't lead anywhere
- ❌ **Often dropped**: Repetitive confirmations and debugging dead ends
- ❌ **At risk**: CLAUDE.md rules (if not re-injected)
- ❌ **At risk**: Early course corrections (deprioritized, not removed)

The compaction preserves signal and removes noise, but imperfectly. If your CLAUDE.md contained rules Claude was following, those rules may become weaker after compaction because the original CLAUDE.md context is compressed into a summary.

## Context Construction Workflow

### At Session Start

1. **System prompt loads** (frozen, pre-cached)
2. **CLAUDE.md is read** and injected as `<system-reminder>` content
3. **Tools are enumerated** and descriptions added
4. **MCP servers connect** and capabilities are indexed
5. **First user message arrives** and conversation history begins

Total overhead before any user input: ~24-35k tokens (system prompt 16-24k + tools 8-12k + optional MCP)

### With Each User Message

1. **System prompt** (unchanged)
2. **Tool descriptions** (unchanged)
3. **Conversation history** (appended)
4. **New user message** (appended)
5. **All previous file reads and command output** (remain in context)

The entire prior conversation is part of every subsequent request—no pruning happens except through compaction.

### With Tool Execution

When Claude calls a tool:

1. Claude's message including `tool_use` blocks is added to history
2. Tool executes on the user's system
3. Tool output (entire, unfiltered) is wrapped in `tool_result` blocks
4. User message with tool results is added to conversation
5. All of this becomes part of context for subsequent messages

If a tool output is large (e.g., a 50,000-line log), every subsequent message in the session pays the token cost of including that output.

## Implications for Workflow Design

### The CLAUDE.md Paradox

CLAUDE.md is the most persistent form of context—it loads at session start before any user message. Yet it's also vulnerable to degradation through compaction. Best practice:

- **Make CLAUDE.md concise** (under 100 lines): If CLAUDE.md is too long, Claude ignores half of it because rules get lost in noise
- **Focus on rules Claude can't infer**: Code style, testing preferences, project etiquette—not information Claude can read from the code
- **Avoid listing every rule**: Ask "Would removing this cause Claude to make mistakes?" If not, cut it
- **Use the removal test**: If Claude keeps doing something wrong despite a rule in CLAUDE.md, the file is probably too long and the rule is being deprioritized

The compaction algorithm treats CLAUDE.md as established context and compresses it away, but the original CLAUDE.md isn't re-injected. This means after compaction, CLAUDE.md rules may need to be restated by the user if they're critical to subsequent work.

### Planning Before Exploration

Because tool outputs consume context permanently, the cost of exploration is high. Best practice:

1. **Use plan mode** to let Claude scope its investigation without executing it
2. **Ask Claude to list files it will read** before it reads them
3. **Set a file read budget** (e.g., "explore this, reading at most 5 files")
4. **Use subagents for investigation** so exploration happens in separate context and returns only summaries

This prevents a debugging session from consuming 100,000 tokens reading every log file and test result.

### Verification as a Context Strategy

Providing verification criteria to Claude helps it work efficiently despite context constraints:

- **Tests as stopping conditions**: Claude knows when to stop (tests pass), not when things "look done"
- **Screenshots as verification**: Visual comparison provides concrete pass/fail signals
- **Check scripts**: A script that returns 0 or 1 tells Claude clearly whether the task succeeded

Without verification, Claude becomes uncertain as context fills, making more guesses about whether it's done.

### Tool Selection Affects Context Efficiency

Not all tools cost the same:

- **Bash is context-heavy**: Full output always included. Use `grep` or pipes to reduce output before showing Claude
- **Read is less efficient than Grep for search**: Reading a 1,000-line file costs more than grepping for 10 matching lines
- **WebSearch is efficient**: Returns summaries, not full page content
- **Bash alternatives**: Using `gh` CLI instead of GitHub API is context-efficient (Claude knows the output format) but output still gets included

Strategic tool choice—using grep instead of read, using `gh` for structured output, using pipes to filter output—reduces context bloat substantially.

### The Cost of Output Tokens

Since output tokens cost ~5x more than input tokens, sessions where Claude writes a lot of code are expensive relative to sessions where Claude reads files and answers questions. Implications:

- **Code generation is expensive**: Writing 1,000 lines of code is 1,000 output tokens = expensive
- **Code reading is cheap**: Claude reading 1,000 lines costs 1,000 input tokens = 5x cheaper
- **Optimize for plan-first workflows**: Have Claude write a plan (expensive but catches errors early), then implement (expensive but reduces iteration)
- **Use external editors**: Have Claude read code you edited, rather than always having Claude write it

## Common Patterns and Antipatterns

### Antipattern: The Kitchen Sink Session

**Problem**: Starting with one task, adding unrelated work, going back to the first task. Context fills with irrelevant information.

**Solution**: Use `/clear` between unrelated tasks to reset the context window entirely. The time cost of restarting is often less than the performance degradation from context bloat.

### Antipattern: Repeated Corrections

**Problem**: Claude does something wrong, you correct it, it's still wrong, you correct again. Context is polluted with failed approaches.

**Solution**: After two failed corrections in the same direction, stop. Run `/clear` and write a better initial prompt incorporating what you learned. A fresh session with a better prompt almost always outperforms a long session with accumulated corrections.

### Antipattern: Infinite Exploration

**Problem**: Asking Claude to "investigate" something without scoping it. Claude reads hundreds of files, filling the context.

**Solution**: Scope investigations narrowly ("investigate @src/auth/ and summarize, reading at most 5 files") or use subagents so exploration happens in separate context.

### Antipattern: Bloated CLAUDE.md

**Problem**: CLAUDE.md grows to 200+ lines with every rule and convention. Claude ignores half of it.

**Solution**: Ruthlessly prune. Keep only things that would cause mistakes if removed. Move domain-specific knowledge to skills instead of CLAUDE.md.

### Antipattern: Missing Verification

**Problem**: Claude produces plausible-looking code that doesn't handle edge cases. Without verification, Claude stops when it "looks done."

**Solution**: Always provide verification (tests, scripts, screenshots). If you can't verify it, don't ship it. Verification gives Claude a concrete stopping condition.

### Pattern: Subagents for Investigation

**Good**: When you need research without polluting main context, tell Claude: "Use subagents to investigate how our auth system handles token refresh."

The subagent explores in separate context and returns summaries, keeping your main conversation clean for implementation.

### Pattern: Plan Mode Before Execution

**Good**: Ask Claude to create a detailed plan without executing it. This lets you catch misunderstandings early (e.g., Claude plans to read 6 files when you only need 2 touched).

Plan mode adds overhead but saves context significantly if it prevents wrong explorations.

### Pattern: Checkpointing for Safety

**Good**: Every prompt creates a checkpoint. Use `/rewind` to restore conversation and code to any previous state, or to selectively compress parts of the conversation while keeping others in full detail.

This makes it safe to ask Claude to "try something risky"—if it doesn't work, rewind and try a different approach.

## Technical Details on Compaction

### How Compaction Works

When compaction triggers (either automatically or manually):

1. **Input threshold exceeded**: Session reaches a configured token count (recommended: 60% of 200k = 120k)
2. **Summarization runs**: Older turns are analyzed and summarized, extracting key decisions, code changes, and outcomes
3. **Compaction block created**: The summary is placed in a special `<compaction>` block, replacing the original turns
4. **Recent turns preserved**: The last N turns remain in full detail
5. **Conversation continues**: Claude continues working with the compacted context

The compaction summary explicitly states "This is a summary created by context compaction" so Claude knows it's reading compressed information, not the original turn-by-turn context.

### What Compaction Preserves

Compaction preserves:
- All file modifications and code diffs
- Test results and pass/fail outcomes
- Debugging traces and root cause findings
- Architecture decisions and tradeoffs
- Recent turns in full detail

Compaction compresses or summarizes:
- Failed attempts and iteration loops (if not directly relevant to current work)
- Exploratory research (unless it led to the current implementation)
- Debugging dead ends
- Repetitive confirmations

### Manual Compaction Strategy

Users can manually compact and control what's emphasized:

```
/compact Focus on the authentication flow changes, tests, and why we chose Clerk instead of Auth0
```

This tells compaction to emphasize those topics when summarizing earlier context.

## Prompt Caching and Its Role

Claude Code uses prompt caching to reduce costs and latency. The caching strategy directly influences context construction:

- **System prompt is cached** across all users on the same version (frozen to enable sharing)
- **Tool descriptions are cached** (static, same for all users)
- **CLAUDE.md is NOT cached** per se, but it's injected consistently, allowing the cache to remain stable
- **Conversation history is never cached** (unique per user per session)

The caching architecture is why CLAUDE.md must be injected into messages rather than modifying the system prompt: if project-specific instructions changed the system prompt, each project would need its own cache entry, destroying cache sharing economics.

## Performance Implications

### Quality Degradation Points

- **0-60% context**: Full quality, all rules followed reliably
- **60-80% context**: Performance intact, but start using `/compact` or `/clear` to prevent further filling
- **80-100% context**: Noticeable degradation; earlier instructions forgotten or misapplied, more mistakes
- **100%+ attempted**: Automatic compaction triggers, conversation continues but with compressed history

### Specific Degradation Patterns

As context fills beyond 80%, Claude tends to:

- Forget CLAUDE.md rules and revert to defaults
- Misremember earlier architectural decisions
- Revert to verbose output (more tokens per response)
- Make more mistakes on edge cases
- Take longer to respond (processing larger context)

These aren't bugs—they're the natural behavior of attention mechanisms under pressure. The model is genuinely working harder to find relevant information in a larger context.

## Best Practices Summary

### For CLAUDE.md

1. **Keep it under 100 lines**: Every line must answer "would removing this cause mistakes?"
2. **Prioritize rules over information**: Code style, testing commands, project etiquette—not lists of files or detailed docs
3. **Use imports for lengthy information**: `@README.md`, `@docs/architecture.md` instead of inline content
4. **Test your rules**: Observe if Claude follows them; if not, the file is too long

### For Session Management

1. **Clear between unrelated tasks**: `/clear` to reset context
2. **Use plan mode for uncertainty**: Plan before executing to catch misunderstandings
3. **Use subagents for exploration**: Investigation happens in separate context
4. **Provide verification**: Tests, scripts, screenshots—give Claude concrete stopping conditions
5. **Compact proactively**: Run `/compact` at 60% context utilization, not 90%

### For Prompt Design

1. **Be specific**: Reference files, constraints, and example patterns
2. **Provide rich context**: Use `@` to reference files, paste images, give URLs
3. **Scope investigations**: "Read at most 5 files", "investigate only the auth module"
4. **Ask for plans first**: For complex tasks, request a plan before implementation

### For Tool Usage

1. **Use grep before read**: `grep` is more efficient for finding code
2. **Pipe command output**: `ls | grep pattern` instead of showing full output
3. **Prefer structured tools**: `gh` CLI for GitHub, `jq` for JSON
4. **Summarize verbose output**: Before showing Claude large logs, ask for summaries or excerpts

## Sources and Further Reading

- [Claude Code Best Practices Documentation](https://code.claude.com/docs/en/best-practices)
- [Context Window Optimization Guide](https://code.claude.com/docs/en/costs)
- [How Claude Code Builds a System Prompt](https://www.dbreunig.com/2026/04/04/how-claude-code-builds-a-system-prompt.html)
- [Anthropic's Compaction Documentation](https://platform.claude.com/cookbook/tool-use-automatic-context-compaction)
- [System Reminders: How Claude Code Steers Itself](https://michaellivs.com/blog/system-reminders-steering-agents/)
- [Inside Claude Code's System Prompt](https://www.claudecodecamp.com/p/inside-claude-code-s-system-prompt)
- [Claude Code System Prompts Repository](https://github.com/Piebald-AI/claude-code-system-prompts)
- [Messages API Documentation](https://platform.claude.com/docs/en/build-with-claude/working-with-messages)
- [Context Windows Documentation](https://platform.claude.com/docs/en/build-with-claude/context-windows)
- [Token Management and Cost Optimization](https://shipyard.build/blog/claude-code-tokens/)
