---
title: Presentation Outline
created: 2026-06-09
last_updated: 2026-06-09
---

# Claude Code Best Practices & Workflows - Presentation Outline

## Section 1: Claude Code Basics + Demo

### 1.1 Introduction
- **What Claude Code is**: Agentic coding assistant that lives in your terminal — not a chatbot, not a copilot, but an agent that takes actions
  - Reads/writes files, runs bash commands, executes tests, manages git
  - Works with any editor; the terminal is the interface
  - Agent loop: think → act → observe → repeat
- **Why it's different**: The shift from suggestion → execution changes what's possible and what's risky
- **What the basics enable**: The gap between casual use and serious leverage is mostly knowing how to wire it up correctly

### 1.2 CLAUDE.md — Project Instructions
- **What it is**: Markdown file that Claude reads at startup; sets the context for the entire session
- **What belongs here**: Project conventions, stack decisions, workflow notes, what NOT to do, key file map
- **Optimal size**: 50–100 lines; 300+ lines enters warning zone; past ~200 lines rules get silently dropped
  - System prompt uses ~50 instruction slots; CLAUDE.md gets what's left of the ~150–200 reliable instruction budget
  - A 5,000-token CLAUDE.md costs those tokens every session — baseline overhead, not amortized
- **Nested CLAUDE.md**: Can exist per-directory; Claude loads hierarchically (repo root + subdirectory)
  - Subdirectory files load when Claude accesses that directory; root CLAUDE.md survives `/compact`, subdirectory files do not
- **`@import` syntax**: Pull in other files without duplicating them — `@README.md`, `@docs/architecture.md`
  - Keeps CLAUDE.md lean; referenced files still count toward context cost
  - Recursive up to 4 hops; paths resolve relative to the importing file
- **CLAUDE.local.md**: Gitignored personal override file — local paths, personal MCP configs, dev preferences
  - Add `CLAUDE.local.md` and `.claude/settings.local.json` to `.gitignore` on day one
- **CLAUDE.md vs. AGENTS.md**: CLAUDE.md is Claude Code-specific; AGENTS.md is the open multi-tool standard (Codex, Cursor, Copilot, etc.)
  - Best practice: maintain AGENTS.md as shared source of truth; CLAUDE.md imports it with `@AGENTS.md` and adds Claude-specific additions
- **AGENTS.md rules are soft constraints**: Rules are advisory — loaded into context, not enforced by code
  - Attention dilutes past ~15 tool calls; rules early in the file fade as context fills
  - Positive framing ("use the logging library") cuts violations ~50% vs. negative framing ("don't use console.log")
  - Hooks provide hard enforcement — the only constraint that reliably survives long sessions
- **What goes in a skill instead**: Reusable workflow steps with decision logic don't belong in CLAUDE.md
- **Key practices**:
  - Be explicit about naming conventions and patterns; include critical constraints ("never modify migration files")
  - Include a key files table (path → purpose)
  - State workflow expectations (e.g., "always run tests before committing")
  - Use frontmatter or clear headings — structure survives context compression better than prose
  - Put critical rules first and last (primacy/recency); middle content gets attention-diluted
  - Avoid abstract rules ("write clean code") — every instruction must produce observable behavior
- **This repo as example**: The CLAUDE.md here includes knowledge base flow, file purposes, and working conventions — Claude can operate the whole pipeline from it

### 1.3 Skills System
- **What skills are**: User-invocable workflows with domain knowledge baked in — expand to full prompt instructions when triggered
  - Think of them as slash-command macros with expertise
  - Examples: `/commit`, `/review-pr`, `/debug`, `/plan`, `/ce-work`
- **How invocation works**: User types `/skill-name`; Skill tool executes; Claude receives full prompt expansion
- **Commands vs. Skills vs. Subagents**:
  - **Commands** (`/clear`, `/model`, `/mcp`): Lightweight state changes, navigation, quick lookups
  - **Skills** (`/commit`, `/ce-debug`): Multi-step workflows with embedded best practices; invoke via Skill tool
  - **Subagents** (Task tool): Full autonomous agents for parallel/specialized work; own tool access sets
- **Decision tree**:
  - Simple state change? → Command
  - Complex best-practice workflow? → Skill
  - Need specialized tools or parallel research? → Subagent
- **Custom commands**: `.claude/commands/<name>.md` — write a markdown prompt, get a slash command
- **Best practices**: Skills should encode decision trees, not just steps; they carry expertise that would otherwise require prompting

### 1.4 Plugins & Architecture
- **What plugins are**: Installable, namespaced bundles that package the full extension surface — skills, agents, hooks, rules, and MCP servers — versioned and distributed as a unit
  - Without plugins: each project manually assembles CLAUDE.md + individual skills + hooks per repo; plugins package all of that so it can be installed, shared, and kept in sync across a team
  - The distinction: plugins are the *distribution format* for reusable Claude Code capabilities — the difference between a methodology you implement yourself vs. a toolkit you install
- **What plugins contain** (the full extension surface bundled together):
  - **Skills**: the primary user-facing interface; each skill in a plugin is auto-namespaced as `plugin-name:skill-name` to prevent conflicts
  - **Agents** (`.claude/agents/`): specialized subagents with their own context, tool access, and model selection — parallel review workers, research specialists, etc.
  - **Hooks**: lifecycle enforcement baked in — quality gates, security checks, formatters — active the moment the plugin is installed, no per-project wiring needed
  - **Rules** (`.claude/rules/`): path-scoped behavioral governance; augments CLAUDE.md without inflating it; activates only for matching file patterns
  - **MCP servers**: external data integrations packaged with the plugin; `CLAUDE_PLUGIN_ROOT` and `CLAUDE_PLUGIN_DATA` env vars scope plugin data cleanly
- **Namespaced commands**: plugin skills use `plugin-name:skill-name` to prevent conflicts
  - `/compound-engineering:ce-work`, `/compound-engineering:ce-brainstorm` — explicit, collision-free, immediately traceable to their source
  - The plugin root `SKILL.md` is a special case: its `name` field changes the command name, so `ce-work` can surface as `/ce-work` if the plugin registers it that way
- **CE and GSD as flagship plugins**: the frameworks in Section 2 aren't just methodologies — they ship as installable plugins
  - Compound Engineering: 36 skills, 51 agents, a full parallel review pipeline, hooks for enforcement — installed once, available across all projects in seconds
  - This is the practical implication: "adopting Compound Engineering" means installing a plugin, not months of process change; the entire skill set, agent roster, and enforcement hooks arrive together
  - **The plugin format is what makes frameworks adoptable**: a shared plugin means shared conventions, shared review pipeline, shared knowledge structure — without it, every team member manually recreates the framework independently
- **Enterprise control**: `strictPluginOnlyCustomization` managed setting forces all customization through plugins — an org-level guarantee that only sanctioned workflows run
- **Architecture layers**:
  - Core agent (model + tool loop)
  - Tool layer (Bash, Read, Write, Grep, Glob, etc.)
  - Extension layer (MCP servers, custom skills, hooks)
  - Configuration layer (CLAUDE.md, settings.json, permission rules)
- **Configuration scope hierarchy** — 5 tiers (highest → lowest precedence):
  1. Managed settings (org-deployed via admin console or MDM — cannot be overridden)
  2. CLI arguments (`--model`, `--allowedTools` — single session only)
  3. Local project settings (`.claude/settings.local.json` — gitignored, personal)
  4. Project settings (`.claude/settings.json` — team-shared, version-controlled)
  5. User settings (`~/.claude/settings.json` — personal, cross-project)
- **Permission rules are merged, not overridden**: allow/ask/deny arrays concatenate across all scopes; a deny rule from any scope wins and cannot be overridden by allow/ask at any level
- **Debugging config**: `/status` shows active config sources; `/doctor` validates JSON and runs ~20 diagnostic checks; `/permissions` shows resolved rules with their source scope
- **Permission model**: Each tool can be auto-allowed, prompt-required, or blocked; users configure per-scope

### 1.5 MCP Integrations
- **The pitch**: "USB-C for AI" — standardized protocol connecting AI to any external system
- **Architecture**:
  - MCP Host (Claude Code) manages connections
  - MCP Client (per server) maintains dedicated connection
  - MCP Server exposes capabilities
- **Three core primitives**:
  - **Tools**: Executable functions, model-controlled, can have side effects (create/modify/delete)
  - **Resources**: Read-only data sources, application-controlled, provide context without actions
  - **Prompts**: Reusable interaction templates, user-controlled, domain-specific patterns
- **Setup**:
  ```bash
  claude mcp add --transport http notion https://mcp.notion.com/mcp
  claude mcp add --transport stdio myserver -- python /path/to/server.py
  claude mcp list
  /mcp  # check status inside session
  ```
- **Configuration scopes**: Local (personal), Project (team, checked into `.mcp.json`), User (cross-project personal)
- **Key gotchas**:
  - STDIO servers: never write to stdout — it corrupts JSON-RPC; log to stderr
  - Design tool descriptions for the LLM, not the human
  - Single responsibility per server — composability beats monoliths

### 1.6 Context Construction
- **Three-layer composition**:
  1. System prompt (frozen, cached across all users — ~16–24k tokens of fixed overhead)
  2. CLAUDE.md (injected as `<system-reminder>` into the messages array, not the system prompt — preserves cache efficiency)
  3. Conversation history + tool outputs (dynamic, accumulates)
- **Why CLAUDE.md goes in messages, not the system prompt**: If project instructions modified the system prompt, each project would need its own cache prefix — destroying cross-user cache sharing. Injecting into messages keeps the system prompt identical for all users.
- **Fixed overhead before any user input**: ~24–35k tokens (system prompt + tool descriptions + optional MCP servers)
- **Degradation begins at ~147k–152k tokens** — well before the advertised 200k limit; effective usable space is ~176k after overhead
- **Output tokens cost ~5x more than input tokens**: A 300-line code generation is much more expensive than reading 300 lines and giving a short reply
- **What goes into each message** (priority order, highest first):
  1. System prompt (hardcoded agent instructions)
  2. CLAUDE.md contents (project + directory hierarchy)
  3. Tool results (from previous turns)
  4. Conversation history (compressed as session grows)
  5. Current user message
- **Compression behavior**:
  - As context fills, conversation turns get compressed first; recency-weighted attention, not hard truncation
  - Earlier context (including your initial CLAUDE.md rules) degrades first as the session grows
  - File contents (tool results) preserved longer than narrative prose
  - Key decisions stated explicitly outlast decisions embedded in conversation flow
- **Implications**:
  - Put critical constraints in CLAUDE.md, not the conversation
  - For long sessions: save important discoveries to files, not just chat
  - `/compact` forces a manual summary when approaching limits; use at 60% utilization, not 90%
  - Structural markdown (headers, tables) compresses better than paragraphs
  - Every tool output — no matter how large — enters context unfiltered and stays there for the session
- **Context = the real resource**: Token budgeting matters more than model capability for long-running work

### 1.7 Essential Commands & Workflow Tips
- **Context commands**:
  - `/clear` — wipes conversation history; starts fresh with CLAUDE.md intact
  - `/compact` — summarizes conversation, reduces token usage; use before context limits hit
  - `/context` — shows token usage breakdown by category; use to diagnose where context is going
- **Navigation**:
  - `/model` — switch models mid-session (Haiku/Sonnet/Opus)
  - `/fast` — toggle fast mode (same model, faster output)
  - `/effort` — adjust reasoning level for the current task
  - `/mcp` — check MCP server connection status
- **Debugging config**:
  - `/doctor` — validates installation and all config files; ~20 checks, color-coded; press 'f' to fix issues
  - `/status` — shows which config scopes are active and whether managed settings are deployed
- **Rewind and checkpoint**:
  - `/rewind` (or double-Escape) — opens rewind menu; restore conversation, code, or both to any prior checkpoint
  - Every prompt you send creates a checkpoint automatically; checkpoints persist across sessions
  - **Key limitation**: checkpoints only track changes Claude made — not external process side effects (API calls, bash commands that modified state); git remains the authoritative history
- **Planning and autonomy**:
  - `/plan` (or Shift+Tab twice) — read-only mode; Claude can analyze and plan but cannot edit files
  - `/goal <condition>` — sets an autonomous completion condition; a fast evaluation model checks after each turn and tells Claude whether to keep working
  - `/branch` — forks the conversation to explore a parallel approach without affecting the main thread
- **Side questions without interrupting**:
  - `/btw <question>` — side-chain conversation shown in an overlay; has full context visibility but no tool access; doesn't pollute conversation history
  - Inverse of subagents: `/btw` sees everything but can't act; a subagent can act but starts with empty context
- **Undo**: Double-tap Escape after a completed response to open the rewind menu; single Escape during a response cancels mid-flight
- **3-tiered context management** (hot / warm / cold):
  - **Tier 1 — Constitution (hot)**: CLAUDE.md / AGENTS.md, loaded every session; coding standards, routing rules, hard constraints
  - **Tier 2 — Specialists (warm)**: Skills and subagents invoked per task type; domain expertise without polluting core context
  - **Tier 3 — Knowledge servers (cold)**: MCP servers queried on demand; reference docs, specs, APIs — don't load into context, query when needed
  - The three tiers unify CLAUDE.md + Skills + MCP into one mental model
  - Real-world data: well-structured T1 → 29% runtime reduction, 17% fewer output tokens; 57% of invocations routed to T2 specialists
- **Model selection**:
  - Haiku: fast, cheap — research, parallel agents, simple tasks
  - Sonnet: default — most feature work, code review, moderate complexity
  - Opus: complex reasoning, novel architecture problems, when Sonnet falls short
- **Workflow efficiency**: Subagents protect main context; use Haiku subagents for research-heavy parallel work

### 1.8 Applied Demo: Section 1
- **Demo target**: Show the whole Section 1 stack working together in this repo
- **Demo flow**:
  1. Open CLAUDE.md — walk through what each section does and why
  2. Show a skill invocation (e.g., `/bsearch` to run a research agent on a question from `questions_and_subjects/`)
  3. Show `/mcp` status and describe what an MCP server wires up
  4. Show `/compact` behavior in a live session
  5. Show custom command in `.claude/commands/bsearch.md`
- **The meta-point**: This repo is itself wired up with CLAUDE.md + skills + knowledge pipeline — Claude Code can run the entire research-to-outline workflow from a single instruction

---

## Section 2: Frameworks + Demo

### 2.1 Framework Philosophy
- **Why frameworks matter for AI-assisted work**: AI agents execute well when intent is structured; frameworks encode that structure so it survives handoffs, subagents, and context resets
  - Not just personal productivity — frameworks determine what an autonomous agent can do without asking
  - The gap between "Claude helped me" and "Claude shipped it" is usually a framework gap, not a model gap
- **The key insight**: A framework doesn't organize work — it encodes intent clearly enough for autonomous execution
  - Without structure: vague requests, mid-task pivots, accumulated context rot, unpredictable output
  - With structure: agent knows what phase it's in, what success looks like, and what's out of scope
- **What signals tell you which framework to reach for**:
  - Is this a one-shot delivery or something that compounds? → GSD vs. Compound Engineering
  - How many features / subsystems? → under 3: direct prompting; 3–5: GSD; 5+, ongoing: CE
  - Team or solo? Short-lived or long-lived codebase? → CE's ROI grows with stability and team size
  - Is the bottleneck clarity (what to build) or velocity (how fast to build it)? → GSD vs. CE respectively

### 2.2 Compound Engineering Framework
- **Core premise**: Each unit of engineering work should make subsequent units easier — not harder
  - Traditional codebases compound negatively: complexity grows, velocity drops
  - CE inverts this: bug fixes document categories, patterns become reusable tools, reviews teach the system
  - Knowledge compounds through persistent context + systematic extraction + automatic retrieval
- **The four-phase loop** (ratio matters as much as order):
  - **Brainstorm/Plan (40%)**: `/ce-brainstorm` surfaces edge cases, constraints, success criteria; `/ce-plan` builds an implementation plan rooted in your actual codebase — guardrails, not guesses
  - **Work/Execute (20%)**: `/ce-work` executes against the plan; bounded by guardrails; writes implementation, tests, and docs
  - **Review (20%)**: `/ce-code-review` dispatches 14 specialized agents simultaneously — architecture, security, performance, testing, docs, accessibility, conventions, and more; not a single pass but a parallel specialist team
  - **Compound (20%)**: `/ce-compound` extracts what was learned and codifies it; solutions go into `docs/solutions/` with YAML frontmatter; patterns update `CLAUDE.md`; next cycle starts richer
- **The 14-agent parallel code review** as a pattern example:
  - Architecture, security, performance, testing, accessibility, docs, framework conventions, linting, database, integration — each a focused specialist, all running simultaneously
  - Some agents trigger conditionally (security reviewer fires on auth-related diffs); others run always
  - This is Compound Engineering's philosophy made concrete: parallel specialized feedback beats single-pass sequential review
- **Knowledge compounding mechanism**:
  - `CLAUDE.md` / `AGENTS.md`: agent preferences and project conventions read every session; your feedback becomes system defaults
  - `docs/solutions/`: searchable, indexed, categorized — agents check project knowledge before external search
  - `STRATEGY.md`: product anchor; planning agents read it as grounding so features trace to goals
  - Research agents prioritize project-specific context over generic web results
- **When to use CE**:
  - Complex, long-lived codebases with team stability — the compounding benefit grows over months
  - Knowledge-heavy domains where implicit conventions exist (performance patterns, security constraints, architectural decisions)
  - High-cost mistake environments (financial systems, security-critical code) where parallel review pays for itself
  - Ongoing iterative product work where feature N+1 should be faster than feature N
- **When CE is the wrong fit**: greenfield throwaway work, hackathons, short-lived MVPs, solo experiments — the setup overhead outweighs the compounding ROI

### 2.3 GSD (Getting Shit Done) Framework
- **Core premise**: Specs are prompts — the quality of your specification directly determines the quality of the output
  - GSD is a context engineering system first; the spec-driven philosophy follows from that
  - The problem it solves: context rot — output quality degrades silently as context windows fill, well before token limits hit
  - At 50%+ context utilization, agents begin cutting corners; at 70%+, hallucinations increase and requirements get forgotten
- **Four-phase workflow** (each phase gets a fresh context window):
  - **Discuss**: Socratic clarification before any planning; surfaces gray areas in UX behavior, API formats, error handling, edge cases; scores ambiguity — clear areas move forward, ambiguous areas get resolved or explicitly deferred
  - **Plan**: Specialized subagents (researcher, planner, plan checker) create 2–3 atomic, executable tasks per phase; fail-fast if spec is still unclear — better to surface confusion during planning than during execution
  - **Execute**: Each plan runs in a completely fresh 200k-token context window; no accumulated conversation history; tasks run in parallel waves where independent, sequentially where dependent; each completed task gets an atomic git commit
  - **Verify**: Answers one question — does what was built match the plan? Runs against measurable success criteria; includes executable verification commands
- **Six things a good GSD spec covers**:
  1. **Commands**: executable commands with full flags — not "run the tests" but `npm test -- --coverage --watchAll=false`
  2. **Testing**: framework, what to run, coverage expectations
  3. **Project structure**: where source lives, where tests go — agents make bad assumptions without this
  4. **Success criteria**: measurable outcomes, not vague language ("form validates email format" not "user-friendly form")
  5. **Edge cases and constraints**: known failure modes, performance bounds, compatibility requirements
  6. **Verification criteria**: how the agent proves the task is done — actual commands it can run
- **Ambiguity handling**:
  - Discuss phase uses ambiguity scoring: clear / ambiguous / blocked areas
  - Decision for each ambiguous area: clarify now, proceed with documented assumption, or defer to v2
  - If a plan is still unclear after planning, it fails fast — confusion surfaces early, not mid-execution
- **When GSD earns its overhead**: 5+ features/subsystems; multi-day sessions; cross-session collaboration; verification complexity
- **When GSD is overkill**: single-file changes, quick scripts, well-understood boilerplate — for these, direct prompting or `/gsd:quick` is better
- **Key difference from Compound Engineering**: GSD is stateless-per-phase (fresh subagents each time); CE compounds state (context accumulates deliberately across sessions)

### 2.4 Other Relevant Frameworks & Patterns
- **Plan → Execute → Verify → Critique (PEVC) loop** — the industry-consensus primitive for agentic work
  - Both GSD and CE implement this loop; it's the underlying pattern, not a competing framework
  - LangGraph implements it as an explicit cyclical graph; conditional edges route back to Plan or Execute based on Verify output
  - The loop is what prevents autonomous agents from shipping broken output — without it, you get one-shot execution with no correction mechanism
- **Thin orchestrator pattern**: main context stays lightweight; delegates to specialized subagents with clean contexts
  - GSD makes this explicit: orchestrator coordinates, never edits source files directly
  - CE implements it as parallel specialist agents that each run their domain review and report back
  - The principle: a polluted orchestrator context is a failure mode — once it fills, quality degrades for everything it coordinates
- **Router-first hybrid**: lightweight model for routine tasks, escalate to capable model for complexity
  - Fast, cheap local model handles planning, drafting, routine tasks (35–85% cost reduction)
  - Complex or failed tasks escalate to frontier model (Claude Opus) for higher-stakes reasoning
  - Real-world: coding agents spend ~60% of time searching, not writing — context retrieval is the bottleneck, not raw model capability
- **These patterns are the primitives**: PEVC, thin orchestrator, and router-first hybrid underlie both GSD and CE; understanding them makes both frameworks easier to adapt and combine

### 2.5 Framework Integration
- **GSD and CE are complementary, not competing**:
  - GSD answers "what to build and how to structure the work" — strategic clarity, spec quality, context isolation
  - CE answers "how to get better at building over time" — architectural compounding, accumulated institutional knowledge
  - Use them together: GSD for the current task's spec and execution discipline; CE for capturing what you learned and making the next task faster
- **The signal for which to reach for**:
  - One-shot delivery with clear success criteria → GSD; its overhead is justified by phase isolation and spec rigor
  - Ongoing work where institutional knowledge accumulates → CE; the compounding ROI grows with each cycle
  - Most real work has both: run GSD's execute/verify discipline inside CE's plan/compound loop
- **Both benefit from the three-tier context model** (from Section 1):
  - T1 (hot): `CLAUDE.md`/`AGENTS.md` — agent constitution loaded every session; where CE codifies patterns, where GSD's locked decisions live
  - T2 (warm): skills and subagents — GSD's specialist phases (`/gsd:discuss-phase`, `/gsd:execute-phase`) and CE's skill set (`/ce-work`, `/ce-code-review`) are both T2 patterns
  - T3 (cold): MCP servers and `docs/solutions/` — queried on demand; CE's solution library is essentially a T3 knowledge store
- **Practical integration**: for a multi-feature project — use CE to establish the knowledge base and CLAUDE.md conventions upfront; run GSD's discuss → plan → execute → verify for each feature; run `/ce-compound` after each to capture learnings; next feature starts with richer context
- **GSD as a GSD instance**: notice that GSD's `.planning/STATE.md` is a T1 context artifact, `.planning/CONTEXT.md` feeds T2 research agents, and phase outputs are T3 reference material — GSD naturally maps onto the three-tier model

### 2.6 Applied Demo: Section 2
- **Demo option A — GSD spec-writing pattern**: take a real task from this repo (e.g., "add a synthesis skill to the knowledge pipeline"), write a GSD-style spec live, show how it changes the prompt approach vs. direct prompting
  - Show the six-area spec structure on a concrete example
  - Show the discuss → plan output before executing anything
  - Key contrast: "add synthesis support" (direct prompt) vs. the spec with commands, success criteria, and verification criteria
- **Demo option B — `/ce-work` or `/ce-plan` on this repo**: run Compound Engineering's planning skill on a real task; show the brainstorm document and implementation plan it produces
  - Show how it reads the codebase context before planning (not just generic patterns)
  - Show the plan's guardrails structure — what's bounded, what the executor decides
- **The meta-point**: the framework choice is itself a decision that belongs in a spec — and the choice changes the entire shape of what gets handed to the agent

---

## Section 3: Self-Maintaining Knowledge Base + Demo

### 3.1 Knowledge Base as Project Management
- The repository as a self-maintaining artifact
- Benefits of documentation-driven project management

### 3.2 Structure & Organization
- Principles for organizing knowledge
- File structure and naming conventions
- How to prevent chaos as content grows

### 3.3 Ingestion Patterns
- How new information integrates
- Linking and referencing
- Building connections between concepts

### 3.4 Consistency & Drift Prevention
- Maintaining coherence as content accumulates
- Identifying and preventing duplication
- Review cycles and maintenance workflows

### 3.5 Applied Demo: Section 3
- This repository itself as the demonstration
- Show how it avoids drift
- Show how new concepts integrate
- Show maintenance and review processes

---

## Conceptual Throughline (Woven Throughout)

### What Better Models Enable
- **Longer autonomous runs without intervention**: frontier models maintain context and make defensible decisions across sustained multi-step workflows; you specify once, the agent executes to completion — the babysitting burden drops
- **Better edge case handling within specified scope**: capable models anticipate off-by-one errors, null conditions, and type mismatches without explicit prompting; smaller models need them enumerated — this is a real, measurable capability gap
- **Reduced sensitivity to prompt phrasing**: better models are more robust to minor wording changes, section ordering, and stylistic variation; prompts don't need to be surgically precise
- **Real-world impact**: enables multi-step workflows (plan → tool invocation → iteration → completion) that previously required constant steering; this is the "agent-loop without babysitting" threshold
- **What this unlocks for frameworks**: GSD's parallel execution waves and CE's automated review pipeline only work reliably with models that can sustain coherent multi-step execution — better models raise the ceiling on what frameworks can safely delegate

### What Better Models Don't Enable
- **91% of AI failures involve interactional dynamics, not capability gaps** — and 94% of those patterns persist even with more capable models (source: research on invisible failures in human-AI interactions)
  - The single most common failure pattern (79% of cases): the model produces fluent, confident output rather than surfacing ambiguity — better models do this *better*, not less
- **Vague specs fail more polishly with better models** — not less; a better model executes its reasonable interpretation more elegantly; you get a polished implementation of the wrong thing
- **Models still don't discover unstated requirements**: they execute the requirements you stated clearly; they are not better at finding the ones you didn't think of; edge case discovery remains human-led
- **Intent clarity is non-negotiable regardless of model capability**: every model generation still needs you to answer — what problem are we solving, for whom, how will we know we've solved it, and what are we explicitly not solving
- **The spec quality → output quality relationship is linear, not exponential**: you cannot save on spec quality now and catch up with a better model later; an organization's AI productivity is bounded by its specification quality, not its model capability
- **Bottom line**: better models give you more leverage on good specs; they amplify, not substitute — a clear spec with Claude Haiku often outperforms a vague spec with Claude Opus; the ratio of return on specification investment vs. model capability investment is likely 10:1 or higher

---

## Notes
- Every concept includes an applied example
- The presentation itself demonstrates the practices it teaches (meta-artifact)
- Each section has a live demo showing principles in action
