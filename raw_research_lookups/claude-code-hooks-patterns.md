---
title: Claude Code Hooks - Creative Patterns and Industry Examples
date_captured: 2026-06-11
source: general-purpose / haiku / bsearch
status: raw
relevant_outline_sections: [1.4, 1.2]
---

# Claude Code Hooks — Creative Patterns and Industry Examples

## 1. Hook Fundamentals

### What Hooks Are
Claude Code hooks are deterministic control mechanisms (released early 2026) that execute shell commands, lightweight Claude evaluations, or isolated subagents at specific lifecycle points — guaranteed, regardless of model behavior.

Unlike CLAUDE.md rules (advisory, attention-diluted) or permissions (prompt-requiring), hooks are **enforced at the infrastructure level**: they always run, cannot be reasoned around, and can block actions with exit code 2.

### Lifecycle Events
| Event | Fires When |
|---|---|
| `SessionStart` | Session begins |
| `PreToolUse` | Before any tool call (Bash, Write, Edit, etc.) |
| `PostToolUse` | After any tool call completes |
| `UserPromptSubmit` | When user sends a message |
| `Notification` | When Claude sends a notification |
| `Stop` | When Claude finishes a response |
| `SubagentStop` | When a subagent finishes |
| `PermissionRequest` | When tool permission is requested |

### Exit Code Semantics
- **Exit 0**: Pass — proceed normally
- **Exit 1**: Warn — non-blocking; Claude sees the warning but continues
- **Exit 2**: Block — execution stops; Claude sees the reason and cannot proceed

**Critical gotcha**: Exit 1 does NOT block. This is the #1 developer mistake — developers write hooks to "stop" actions and use exit 1, then wonder why they're not blocking.

### Handler Types
- **Command**: Shell command — runs bash, scripts, external tools
- **Prompt**: Lightweight Claude evaluation — fast, model-based judgment
- **Agent**: Isolated subagent with tools — for complex logic, parallel checks, tool access

### Configuration
Hooks live in `.claude/settings.json` (project-level, version-controlled) or `~/.claude/settings.json` (user-level, personal).

---

## 2. Real-World Industry Examples

### Pixelmojo — 6 Production Patterns
Six hooks deployed in production:
1. **Auto-format**: PostToolUse → runs prettier/eslint after every file write
2. **File protection**: PreToolUse → blocks writes to protected directories (migrations, generated files)
3. **Security gates**: PreToolUse → detects and blocks risky bash commands (rm -rf, curl | bash)
4. **Type-checking**: Stop → runs tsc after each response to catch type errors immediately
5. **Prompt review**: UserPromptSubmit → flags prompts that seem to request dangerous operations
6. **Temporary commits**: Stop → auto-stages and commits work in progress at end of session

### Blake Crosley — 95 Hooks
A public collection of 95 hooks covering:
- SessionStart: loads project context, checks environment health, surfaces recent errors
- PreToolUse bash linter: validates shell commands against safety rules before running
- UserPromptSubmit clarification: flags ambiguous requests and asks for clarification before proceeding
- PostToolUse formatter + type-checker: runs formatting and type checks after file changes
- Stop validation: runs full test suite after each response; blocks next turn if tests fail

### Lasso Security — Production Security Gate
- 50+ injection pattern detectors deployed as PreToolUse hooks
- Detected and blocked 23 prompt injection attempts in production
- Hooks scan tool call parameters for injection patterns before execution
- Used by teams building Claude Code tooling where external inputs reach the agent

### Slavaspitsyn — 7-Layer Security Architecture
Comprehensive security via hooks:
1. Injection detection (PreToolUse)
2. Bash command filtering (PreToolUse on Bash tool)
3. File guards (PreToolUse on Write/Edit)
4. Canary files (PostToolUse — checks if sentinel files were modified)
5. Self-protection (blocks hooks from being modified by the agent)
6. Network monitoring (flags unexpected outbound connections)
7. Audit logging (PostToolUse — logs every tool call with params and result)

### ChrisWiles — Skill Evaluation + Suggestions
- Stop hook analyzes what the agent just did and suggests relevant skills for the next step
- UserPromptSubmit hook analyzes requests and pre-routes to suggested skills ("This looks like a debug task — consider `/ce-debug`")
- Hook-driven analytics: every tool use logged with session ID, model, cost; dashboards surface adoption patterns

---

## 3. Creative & Unexpected Uses

### Knowledge Base Auto-Evolution
Stop hook captures session activity → Agent SDK subagent extracts decisions, patterns, and lessons learned → compiles into structured knowledge articles → feeds back into `docs/solutions/` or `raw_research_lookups/`. Reported outcome: new engineers onboard in days instead of weeks.

### Cost Optimization (70% reduction)
PreToolUse hooks preprocess before expensive tool calls:
- Before Bash: grep for errors in relevant files first (avoids running the full command), reported 95% token reduction for error-finding tasks
- Before API calls: filter responses to relevant fields (80% reduction in context size)
- Before file reads: limit to relevant sections rather than reading entire large files (70% reduction)

### Semantic Changelogs
PostToolUse hook on Write/Edit → analyzes diff → generates human-readable summary → auto-appends to CHANGELOG.md. Every code change produces a changelog entry without any manual work.

### Self-Healing Commits
PreCommit hook (via Stop + git diff check) → auto-detects and fixes linter violations before committing → commits the fixed version. The agent never commits code that fails linting.

### Architecture Validation (Agent Hook)
PostToolUse Agent hook → analyzes new code against architectural patterns → verifies correct abstractions were used → flags violations before they accumulate. Prevents architectural drift from compounding.

### Test Gap Analysis
PostToolUse → checks if corresponding test file exists for every source file modified → if missing, surfaces a reminder or auto-creates a test skeleton. Ensures test coverage grows with the codebase.

### Real-Time Engineering Analytics
Every hook fires a telemetry event → OpenTelemetry collector → dashboards (SigNoz, Grafana) showing:
- Model usage and cost per session/team/feature
- Most common tool patterns
- Productivity metrics (tokens per feature, session length trends)
- Failure/retry rates by task type
Used by teams managing multiple engineers on Claude Code to understand ROI and identify friction.

### Multi-Language Quality Gates
Single PreToolUse hook with language-aware logic:
```json
{ "on": "PostToolUse", "if": "*.py", "run": "ruff check {file}" },
{ "on": "PostToolUse", "if": "*.ts", "run": "tsc --noEmit" },
{ "on": "PostToolUse", "if": "*.rb", "run": "rubocop {file}" }
```
One hook configuration enforces quality across all languages in a polyglot repo.

### Documentation Sync Reminder
PostToolUse on Write/Edit → if changed file matches `routes/*` or `controllers/*` → checks if `docs/api.md` was also modified in this session → if not, surfaces a reminder. Prevents API doc drift.

---

## 4. Architectural Patterns

### Composition over Monolith
Chain multiple single-purpose hooks rather than one large hook. Each hook does one thing cleanly; they compose:
- Hook A: security check (PreToolUse)
- Hook B: quality check (PostToolUse)
- Hook C: analytics (PostToolUse)
- Hook D: validation (Stop)

### Multi-Event Gate (Defense in Depth)
Same concern, multiple lifecycle points:
- PreToolUse: block obviously dangerous actions
- PostToolUse: fix any issues that slipped through
- Stop: validate end state

### Escalation Pattern
Exit codes + output content allow hooks to escalate:
- Exit 0: pass
- Exit 1 + detailed message: warn Claude and suggest alternative
- Exit 2 + explanation: block and explain why, so Claude can propose a compliant approach

### Telemetry Pattern
Every hook is a measurement point. Structure hook output as structured JSON → pipe to log aggregator → dashboards. The hooks themselves become the observability layer.

### Graceful Degradation
Hooks should fail open (exit 0) when they encounter errors in their own logic — a broken hook shouldn't crash the session. Log the failure to stderr, exit 0, let the session continue.

---

## 5. Best Practices

### Performance
- Keep hooks under 200ms for PreToolUse (on the critical path)
- Use matcher filters (`"if": "*.ts"`) to run hooks only on relevant files
- PostToolUse and Stop hooks can be slower; they're off the critical path

### Error Handling
When blocking (exit 2), explain the violation clearly:
```
BLOCKED: Writing to migrations/ is prohibited. Migration files are never modified after creation.
If you need a schema change, create a new migration file instead.
```
Good messages let Claude self-correct without needing human intervention.

### Validation
- Handle malformed JSON input gracefully — hooks receive tool call data as JSON
- Test hooks with representative inputs before deploying
- Treat hooks like production code: test coverage, documentation, version control

### Tool Selection Matrix

| Need | Right tool |
|---|---|
| Deterministic enforcement, always-on rules | Hook |
| Judgment-based behavior, complex reasoning | Skill |
| Policy documentation, context, principles | CLAUDE.md |
| Complex logic, parallel work, isolation | Subagent |
| Single-session permission gates | Permission rules |

---

## 6. Limitations & Gotchas

1. **Exit Code Trap**: Exit 1 doesn't block; only exit 2 blocks. Most common mistake.
2. **JSON Output Poisoning**: Shell profiles (`.bashrc`, `.zshrc`) that write to stdout corrupt JSON-RPC. Always use `--noprofile --norc` for bash hooks or set `BASH_ENV` carefully.
3. **Output Size Cap**: Max 10,000 characters of hook output. Truncate long outputs.
4. **HTTP Timeout**: 600 seconds; slow webhooks stall the entire agent loop.
5. **Model Bypass**: The model can find alternative tools to blocked actions — hooks block the specific tool, not the goal. Defense in depth required for security.
6. **Subagent Isolation**: Hooks in subagents are isolated from parent; parent hooks don't run inside subagent tool calls.
7. **Performance Overhead**: Many slow hooks compound: 10 hooks × 500ms = 5 seconds of latency per tool call.
8. **No Cross-Session State**: Hooks don't have memory of previous sessions; state must be written to files and read back.

---

## 7. Hooks vs. Alternatives

| | Hooks | CLAUDE.md Rules | Skills | Permissions |
|---|---|---|---|---|
| Enforcement | Deterministic | Advisory (attention-diluted) | Advisory | Prompt-required |
| Survives long sessions | Always | Degrades after ~15 tool calls | Per-invocation | Always |
| Requires model attention | No | Yes | Yes | No |
| Can block actions | Yes (exit 2) | No | No | No |
| Carries domain expertise | No | Yes | Yes | No |
| Good for | Enforcement | Context/policy | Workflows | Permission gates |

**The key distinction**: CLAUDE.md documents rules; hooks enforce them.

---

## Sources

- [Claude Code Hooks Official Guide](https://code.claude.com/docs/en/hooks-guide)
- [Claude Code Hooks Reference](https://code.claude.com/docs/en/hooks)
- [Pixelmojo: 6 Production Patterns](https://www.pixelmojo.io/blogs/claude-code-hooks-production-quality-ci-cd-patterns)
- [Blake Crosley: 95 Hooks](https://blakecrosley.com/blog/claude-code-hooks)
- [Lasso Security: claude-hooks](https://github.com/lasso-security/claude-hooks)
- [DataCamp: Practical Guide to Hooks](https://www.datacamp.com/tutorial/claude-code-hooks)
- [DEV Community: Hook Mistakes & Gotchas](https://dev.to/yurukusa/5-claude-code-hook-mistakes-that-silently-break-your-safety-net-58l3)
- [SigNoz: OpenTelemetry + Claude Code](https://signoz.io/blog/claude-code-monitoring-with-opentelemetry/)
- [claude-memory-compiler](https://github.com/coleam00/claude-memory-compiler)
- [Microsoft Security Blog: Securing Claude Code in CI/CD](https://www.microsoft.com/en-us/security/blog/2026/06/05/securing-ci-cd-in-agentic-world-claude-code-github-action-case/)
