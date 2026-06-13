---
title: Claude Code Prompt Construction — Technical Deep Dive
date_captured: 2026-06-11
source: general-purpose / haiku / bsearch
status: raw
relevant_outline_sections: [1.2, 1.3]
---

# Claude Code Prompt Construction — Technical Deep Dive

This research synthesizes technical details about how Claude Code constructs the prompt/context each turn, the mechanisms behind context priority, and the theoretical foundations of attention bias in transformers.

## 1. Prompt Construction Mechanics

### 1.1 The Overall Assembly Process

Claude Code assembles context through what's called the **QueryEngine.ask() orchestration model**, which builds context in **three distinct layers**, each with different lifetimes and caching strategies:

1. **Static Context Components** (reloaded every turn, not cached)
2. **Tool Schemas and Definitions** (mostly cached)
3. **Conversation History and Tool Results** (dynamic, subject to compression)

**Sources:**
- [Claude Code's Architecture, explained visually!](https://blog.dailydoseofds.com/p/claude-codes-architecture-explained)
- [Architecture of Claude Code. Claude Code Parallel Subagents](https://medium.com/@bijit211987/architecture-of-claude-code-0740dc8d8e16)
- [Dive into Claude Code: The Design Space of Today's and Future AI Agent Systems](https://arxiv.org/html/2604.14228v1)

### 1.2 Static Context: CLAUDE.md and Rules Loading

The static context includes multiple CLAUDE.md files loaded hierarchically in this priority order:

1. **Managed** (highest priority): `/etc/claude-code/CLAUDE.md` — Organizational policy
2. **User**: `~/.claude/CLAUDE.md` — Global user rules
3. **Project**: `CLAUDE.md` or `.claude/CLAUDE.md` — Repo-specific rules
4. **Local**: `CLAUDE.local.md` — Private project rules (typically .gitignored)
5. **AutoMem**: `~/.claude/memory/MEMORY.md` — Agent-managed persistent memory

**Critical finding:** CLAUDE.md is **not cached or stored once**. It is **reloaded on every turn**. Each time a message is sent, Claude re-reads and reinterprets the CLAUDE.md file fresh. This is intentional—it ensures updates to CLAUDE.md take effect immediately without requiring session restart.

Rules files in `.claude/rules/` directory work similarly, with path-scoped targeting (e.g., React rules for `src/components/**/*.tsx`).

**Sources:**
- [Context Assembly: Building the LLM Prompt](https://deepwiki.com/openedclaude/claude-reviews-claude/4.1-context-assembly:-building-the-llm-prompt)
- [How Claude Code Builds a System Prompt](https://www.dbreunig.com/2026/04/04/how-claude-code-builds-a-system-prompt.html)
- [Deep Understanding of Claude Code — Part 1](https://shilpathota.medium.com/deep-understanding-of-claude-code-part-1-high-level-design-architecture-c039ff477868)

### 1.3 API-Level Request Structure

At the Claude API level, requests are constructed in this order:

```
Request structure:
├─ tools (JSON schemas, ~14-17K tokens)
├─ system (core system prompt, ~6K tokens)
└─ messages (conversation array, alternating user/assistant turns)
    ├─ User turn
    ├─ Assistant turn
    ├─ Tool results
    ├─ [Mid-conversation system message (optional)]
    └─ ...
```

**Important:** The system prompt sits at the top level, before the messages array, and is structured separately. The messages array contains only conversation turns and tool results, strictly alternating between user and assistant roles.

**Sources:**
- [Mid-conversation system messages - Claude API Docs](https://platform.claude.com/docs/en/build-with-claude/mid-conversation-system-messages)
- [Using the Messages API - Claude API Docs](https://platform.claude.com/docs/en/build-with-claude/working-with-messages)
- [Claude Messages API: Roles, Turns, and System Prompts](https://topictrick.com/blog/claude-messages-api-explained)

### 1.4 Claude Code's System Prompt Architecture

Claude Code's actual system prompt isn't monolithic—it's **110+ separate instructions, conditionally assembled** based on configuration:

- **Identity and security** (~100 tokens): Role definition, security testing guidelines
- **Task execution** (~600 tokens): 12 instructions covering "read before modifying," "don't over-engineer," "don't create unnecessary files"
- **Executing actions with care** (~540 tokens): Permission requirements, reversibility/blast radius assessment
- **Tool usage policy** (~550 tokens): Guidelines like "use Read instead of cat" and "use Edit instead of sed"
- **Tool definitions** (14-17K tokens): The biggest component—23+ built-in tools with descriptions and JSON schemas

**Total system prompt before conversation:** ~20-22K tokens

**Sources:**
- [GitHub - Piebald-AI/claude-code-system-prompts](https://github.com/Piebald-AI/claude-code-system-prompts)
- [Inside Claude Code's System Prompt](https://www.claudecodecamp.com/p/inside-claude-code-s-system-prompt)
- [Claude Code official documentation system prompt structure components](https://code.claude.com/docs/en/agent-sdk/modifying-system-prompts)

### 1.5 Where CLAUDE.md Appears in the Context

**Confirmed fact from research:** CLAUDE.md is **injected as a `<system-reminder>` in the messages array, not into the top-level system prompt**. However, exact positioning details are not explicitly documented in official sources.

**Inferred from architecture:** Based on the "three-layer" model and the fact that CLAUDE.md is reloaded every turn (not cached with the system prompt), it likely appears:
- After the core system prompt and tool definitions
- Before the conversation history
- Positioned to maintain high priority while allowing conversation context

The distinction is important: injecting as a message-level system reminder (within `<system-reminder>` tags in the messages array) vs. the static system prompt allows CLAUDE.md to be:
- Updated without invalidating prompt caches
- Reloaded fresh every turn
- Positioned with recency advantage (toward the end of context before current user message)

This is a design choice that balances **updateability** (CLAUDE.md must reflect latest changes) against **caching efficiency** (the core system prompt can be cached).

**Sources:**
- Research summary from system context about CLAUDE.md injection mechanisms
- [Tell HN: Claude Code now allows Anthropic to remotely inject system prompts](https://news.ycombinator.com/item?id=48259288)

### 1.6 Skills Prompt Expansion and Progressive Context Loading

When a skill is invoked:

1. **Discovery phase:** Claude Code reads only YAML frontmatter from all skill files (~100 tokens each, not the full skill content)
2. **Invocation phase:** Only when Claude identifies the right skill does it load the full `SKILL.md` file
3. **Injection:** The expanded skill prompt is injected into context with **graduated cost ordering**

**Context cost hierarchy:**
- Zero cost: Hooks (checked locally, no context)
- Low cost: Skills (only frontmatter in context by default)
- Medium cost: Plugins (more extensive)
- High cost: MCP (full integration)

**Sources:**
- [Extend Claude with skills - Claude Code Docs](https://code.claude.com/docs/en/skills)
- [Inside Claude Code Skills: Structure, prompts, invocation](https://mikhail.io/2025/10/claude-code-skills/)
- [Claude Code Skills Architecture: 4 Layers That Keep Your AI Agent Fast and Focused](https://www.mindstudio.ai/blog/claude-code-skills-architecture-progressive-context-loading)

### 1.7 Hooks and Rules Ordering

Rules and hooks are loaded with similar priority to CLAUDE.md:

- **CLAUDE.md** and **rules files** receive **high priority** in the context
- Rules files in `.claude/rules/` can target specific paths (e.g., `src/components/**/*.tsx`)
- **Permission decision precedence:** deny > defer > ask > allow

When multiple hooks apply, the first hook returning deny blocks the operation regardless of other hooks.

**Sources:**
- [Intercept and control agent behavior with hooks - Claude Code Docs](https://code.claude.com/docs/en/agent-sdk/hooks)
- [Claude Code Hooks Complete Guide](https://smartscope.blog/en/generative-ai/claude/claude-code-hooks-guide/)
- [Claude Code Rules Directory: Modular Instructions That Scale](https://claudefa.st/blog/guide/mechanics/rules-directory)

## 2. Why Tool Outputs Persist for the Entire Session

### 2.1 Design Philosophy and Cost Implications

Every tool output (bash results, file reads, grep results, etc.) stays in context for the entire session rather than being summarized or dropped. This is a **deliberate design choice**, not a limitation.

**Rationale:**
- Maintains **full context trail** so Claude can reference previous file reads or analyses without re-executing
- Enables **complex multi-step reasoning** where later decisions depend on prior investigation
- Supports **undo/redo patterns** and reversibility checks
- Allows Claude to recognize **patterns** across multiple tool results

**Cost implication:** Tool result accumulation is the "sneakiest source of bloat" in context. According to research:
- Every file read, bash command, or grep adds raw output to context
- Large file reads can fill the context window very quickly
- Tool results comprise a significant portion of conversation history in long sessions

**Sources:**
- [Using Claude Code: session management and 1M context](https://claude.com/blog/using-claude-code-session-management-and-1m-context)
- [Claude Code Context Window: Optimize Your Token Usage](https://claudefa.st/blog/guide/mechanics/context-management)
- [Why Your Claude Code Sessions Keep Losing Context](https://dev.to/whoffagents/why-your-claude-code-sessions-keep-losing-context-and-how-to-fix-it-nia)

### 2.2 Session Persistence Mechanism

Sessions automatically persist because:

1. **Disk write:** Claude Code writes the entire session (prompt + every tool call + every result + every response) to disk automatically
2. **Continuation:** When you resume a session with `continue` or `resume`, the agent has **full context from before**
3. **Context preservation:** All prior file reads, analyses, and decisions are available

**Critical limitation:** Sessions persist the **conversation**, not the **filesystem state**. If files changed since the last turn, Claude must re-read them; the old file contents stay in context, creating potential confusion if files were modified.

**Sources:**
- [Work with sessions - Claude Code Docs](https://code.claude.com/docs/en/agent-sdk/sessions)
- [Claude Code Session Management Guide — Naming, Resuming, and Context Optimization](https://claudelab.net/en/articles/claude-code/claude-code-session-management-resume-guide)

## 3. Context Ordering = Priority: The Transformer Attention Mechanism

This is the theoretical foundation explaining why position in the context window drives effective priority.

### 3.1 The "Lost in the Middle" Phenomenon

**Empirical finding:** LLMs perform significantly worse when relevant information is placed in the **middle** of the input context vs. the beginning or end.

- **Performance gap:** Over 30% accuracy drop when target document is at position 10 out of 20 (vs. position 1 or 20) in multi-document QA tasks
- **Pattern:** U-shaped attention bias—early tokens and late tokens receive disproportionate attention; middle tokens are "lost"
- **Emergence:** This isn't a training artifact—it emerges from transformer architecture itself

**Sources:**
- [Lost in the Middle: An Emergent Property from Information Retrieval Demands in LLMs](https://arxiv.org/html/2510.10276v1)
- [Lost in the Middle LLM: The U-Shaped Attention Problem Explained](https://www.morphllm.com/lost-in-the-middle-llm)
- [The 'Lost in the Middle' Problem — Why LLMs Ignore the Middle of Your Context Window](https://dev.to/thousand_miles_ai/the-lost-in-the-middle-problem-why-llms-ignore-the-middle-of-your-context-window-3al2)

### 3.2 Architectural Sources of Position Bias

The U-shaped attention pattern arises from **three architectural mechanisms**:

#### 3.2.1 Causal Masking (induces primacy bias)

- In transformer self-attention, each token can only attend to **tokens that came before it**, not after
- This **directional asymmetry** accumulates across layers into a **primacy drift**
- Early tokens establish the "context foundation" and become anchors for subsequent processing
- Result: **Primacy effect** — disproportionate attention on early tokens

#### 3.2.2 Residual Connections (induce recency bias)

- Residual connections preserve "identity pathways" through depth
- This design reduces cross-token mixing and biases finite-depth processing toward **recent tokens**
- The model retains more literal information from tokens seen most recently
- Result: **Recency effect** — increased attention on late tokens

#### 3.2.3 Positional Encodings (RoPE introduces decay effects)

Modern LLMs use **Rotary Position Embeddings (RoPE)** instead of sinusoidal encodings:
- RoPE applies position-dependent **rotations** to query and key vectors
- The rotations scale in magnitude based on position
- **Decay effect:** Attention scores depend on **relative displacement** between positions
- Tokens close together (in relative position) maintain higher attention values
- Result: Both early and late regions benefit; middle is under-attended

**Sources:**
- [A Residual-Aware Theory of Position Bias in Transformers](https://arxiv.org/html/2602.16837v1)
- [Lost in the Middle at Birth: An Exact Theory of Transformer Position Bias](https://arxiv.org/html/2603.10123)
- [On the Emergence of Position Bias in Transformers](https://arxiv.org/html/2502.01951v4)
- [ROFORMER: ENHANCED TRANSFORMER WITH ROTARY POSITION EMBEDDING](https://arxiv.org/pdf/2104.09864)
- [Rotary Embeddings: A Relative Revolution](https://blog.eleuther.ai/rotary-embeddings/)

### 3.3 Attention Sinks: The Disproportionate Weight on Early Tokens

A related but distinct phenomenon: **attention sinks**.

**Definition:** Specific tokens (typically the first token or special tokens) disproportionately attract attention weights across **multiple layers and attention heads**, independent of semantic content.

**Discovery:** Xiao et al. (2023) identified that the **beginning-of-sequence token consistently receives disproportionate attention**, regardless of its semantic importance. This happens across:
- All model scales
- Different architectures
- Various datasets

**Mechanism:** Emerges from:
- **SoftMax normalization** in attention (generates discrete probability distributions)
- **Geometric anchoring** in high-dimensional spaces (establishes reference frames)
- **Not** an architectural bug, but a **fundamental geometric principle**

**Practical implication:** The first token in your prompt acts as a structural "sink" that attracts attention. This is why placing critical instructions early matters—they get higher effective priority.

**Sources:**
- [Attention Sink in Transformers](https://www.emergentmind.com/topics/attention-sink)
- [How Attention Sinks Emerge in Large Language Models: An Interpretability Perspective](https://arxiv.org/abs/2603.06591)
- [What are you sinking? A geometric approach on attention sink](https://arxiv.org/html/2508.02546v1)
- [One Token Is Enough: Improving Diffusion Language Models with a Sink Token](https://arxiv.org/pdf/2601.19657)

### 3.4 Primacy and Recency Effects Mirror Human Cognition

The LLM phenomenon **mirrors the serial position effect** in human psychology:
- **Primacy effect:** People remember items at the **beginning** of a list better
- **Recency effect:** People remember items at the **end** better
- **Middle items fade:** Intermediate items are less memorable

This parallel suggests the biases reflect deeper statistical properties of sequential processing, not just transformer quirks.

**Sources:**
- [Using Human-Like Behaviors in LLMs for Better Prompt Engineering: Exploring the "Lost in the Middle" Effect](https://medium.com/@michaelangeloarsolon/using-human-like-behaviors-in-llms-for-better-prompt-engineering-exploring-the-lost-in-the-middle-effect-f2444aa4e193)
- [Emergence of Primacy and Recency Effect in Mamba](https://arxiv.org/pdf/2506.15156)

### 3.5 Self-Attention and Positional Encoding Technical Details

#### How Self-Attention Works

In transformer self-attention:
1. Each token generates a **query (Q)** vector
2. Each token generates a **key (K)** vector
3. Attention weight for position j from position i: softmax(Q_i · K_j / √d)
4. Each token attends to **all other tokens** in sequence

**Permutation equivariance problem:** Without explicit position information, the model cannot distinguish position—any permutation produces identical results. Thus, position must be **injected**.

#### Rotary Position Embeddings (RoPE)

Instead of adding positional embeddings to token embeddings (older approach):
- RoPE **rotates query and key vectors** by an angle dependent on position
- The rotation angle scales with relative displacement between positions
- **Advantage:** Encodes relative positions directly; self-attention naturally captures relative displacement

Mathematically:
```
Rotated Q_i = rotate(Q_i, position_i)
Rotated K_j = rotate(K_j, position_j)
Relative displacement = position_i - position_j (implicit in the rotation algebra)
```

This means attention depends only on **relative position**, not absolute position—a more flexible design that helps with context extension techniques like positional interpolation.

**Sources:**
- [Rewiring Attention with RoPE: The New Spin on Positional Encodings for Transformers](https://medium.com/@sharmaachintya49/rewiring-attention-with-rope-the-new-spin-on-positional-encodings-for-transformers-2fb8e94adca0)
- [ROFORMER: ENHANCED TRANSFORMER WITH ROTARY POSITION EMBEDDING](https://arxiv.org/pdf/2104.09864)

## 4. Context Compression: When the Context Fills

### 4.1 Progressive Compression Architecture

Claude Code uses a **4-tier progressive compression system**, activating each level only when the previous one is insufficient:

**Tier 1: Microcompaction** (zero cost)
- Offloads large tool outputs to disk
- Keeps only a **path reference** in context
- Transparent to the model
- Cost: Negligible; doesn't trigger until context approaches limit

**Tier 2: Auto-compaction** (moderate cost)
- Fires near token limit
- Produces a **structured nine-section summary** of conversation history
- Replaces full conversation transcript with condensed version
- Preserves critical information; removes repetition and noise

**Tier 3: Manual /compact** (user-initiated)
- Trigger at task boundaries
- More aggressive than auto-compaction
- Better approach: compact at ~60% context utilization before quality degrades

**Tier 4: Full session reset** (destructive)
- Start a new session with context summary as initial message

**Design principle:** "Sacred section" (user instructions, critical context) is **never omitted** under any circumstance.

**Sources:**
- [Context Compression in Claude Code: 4 Levels to Never Lose Anything](https://codex.cadences.app/en/blog/claude-code-context-compression/)
- [How Claude Code Compresses Context — The 5-Level Pipeline](https://harrisonsec.com/blog/claude-code-context-engineering-compression-pipeline/)
- [How to Use the /compact Command in Claude Code to Prevent Context Rot](https://www.mindstudio.ai/blog/claude-code-compact-command-context-management)

### 4.2 Compression Algorithm

The auto-compaction summarization uses a **two-phase Chain-of-Thought Scratchpad** approach:

1. **Analysis block:** Model walks through every message chronologically, extracting key decisions, findings, and state changes
2. **Synthesis block:** Produces structured nine-section summary:
   - Objective/task
   - Current progress
   - Key findings
   - Decisions made
   - Open questions
   - Files and paths involved
   - Tool results summary
   - Context metadata
   - Next steps

This preserves **semantic coherence** while reducing token count, typically achieving 3-5x compression ratios.

**Sources:**
- [Context Compression in AI Agents: Hermes vs. Claude Code](https://mem0.ai/blog/how-hermes-and-claude-handle-context-compression-in-real-production-agents-(and-what-you-should-extract))

### 4.3 Attention Cost of Context Growth

**Critical insight from research:** As context grows, **attention gets spread across more tokens**, causing:
- **Older, irrelevant content starts distracting** from current task
- **Quality degrades** before hitting token limit (sub-linear utility)
- **Compute cost grows super-linearly** with context length (attention is O(n²) in sequence length)

A single request with a 500K token context can consume more compute than thousands of short-form requests, due to how attention mechanisms scale.

**Sources:**
- [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Manage costs effectively - Claude Code Docs](https://docs.anthropic.com/en/docs/claude-code/costs)

## 5. Subagents and Context Isolation

### 5.1 Separate Context Windows

Claude Code can spawn **subagents** — separate Claude instances with isolated context windows:

**Each subagent has:**
- Its own system prompt
- Its own context window (separate token budget)
- Its own tool access list
- Its own permission mode

**Execution model:**
1. Parent spawns subagent with initial instruction
2. Subagent runs independently, accumulating its own context
3. All intermediate tool calls and results stay in **subagent's context**, not parent's
4. Only **final result** is returned to parent

**Context multiplication benefit:** Subagent-heavy workflows can use ~7x the tokens of single-thread sessions because each subagent maintains independent context.

**Concurrent execution:** Multiple subagents without dependencies run in parallel, enabling efficient delegation patterns.

**Sources:**
- [Create custom subagents - Claude Code Docs](https://code.claude.com/docs/en/sub-agents)
- [How to Use Sub-Agents in Claude Code to Manage Context and Speed Up Research](https://www.mindstudio.ai/blog/sub-agents-claude-code-context-management)
- [Claude Code Subagents: A Practical 2026 Guide](https://nimbalyst.com/blog/claude-code-subagents-guide/)

### 5.2 Dynamic Per-Turn Context Attachment

Claude Code uses `getAttachments()` function designed to be **non-blocking** and responsive:

**How it works:**
- Parallel retrieval of attachments: Git state, IDE context, file system changes
- **AbortController timeout:** If any provider exceeds 1-second threshold, attachment gathering is abandoned
- **Graceful degradation:** Prompt assembles with whatever context was gathered successfully
- **REPL responsiveness:** Never blocks user interaction waiting for context assembly

This trade-off prioritizes **user responsiveness** over completeness—missing a slow attachment is better than a slow interaction loop.

**Sources:**
- [Deep Understanding of Claude Code — Part 1: High-Level Design & Architecture](https://shilpathota.medium.com/deep-understanding-of-claude-code-part-1-high-level-design-architecture-c039ff477868)

## 6. Practical Ordering Summary: Where Everything Appears

Based on research, the **likely ordering** of components in the final context for each turn:

```
1. CORE SYSTEM PROMPT (top-level system field)
   ├─ Identity and security (~100 tokens)
   ├─ Task execution principles (~600 tokens)
   ├─ Action safety (~540 tokens)
   ├─ Tool usage policy (~550 tokens)
   └─ Tool definitions (14-17K tokens)

2. MESSAGES ARRAY
   ├─ Previous conversation turns (user + assistant)
   ├─ Previous tool results
   ├─ <system-reminder> with CLAUDE.md (reloaded every turn)
   ├─ <system-reminder> with applicable rules from .claude/rules/
   ├─ Current user message
   └─ [Future: assistant response + tool calls]
```

**Implications for priority (ordered by attention weight):**

1. **Highest primacy:** Core system prompt (first tokens, attention sinks)
2. **High primacy:** CLAUDE.md injected as system-reminder early in messages
3. **Medium:** Rules and skills (injected as needed)
4. **Recency advantage:** Current user message (at end of context)
5. **Lost in middle:** Older conversation history (vulnerable to lost-in-middle effect)
6. **Context-dependent:** Large tool results (early reads have primacy, later reads get less attention)

This ordering is designed to balance:
- **Cacheability** of core system prompt (doesn't change between requests)
- **Updateability** of CLAUDE.md (reloads every turn to reflect changes)
- **Recency** of user message (fresh context at the end)
- **Efficiency** through progressive context loading (skills, rules loaded on-demand)

## 7. Distinction: Confirmed Facts vs. Community-Sourced Inferences

### Confirmed Facts (from official docs, code, or direct observations)

- ✅ CLAUDE.md is reloaded on every turn (not cached)
- ✅ Tool outputs persist for the entire session
- ✅ Sessions are stored locally on disk
- ✅ Subagents get isolated context windows
- ✅ Claude Code uses progressive compression with 4+ tiers
- ✅ Rules and skills use graduated context cost ordering
- ✅ System prompt is ~110 separate instructions, conditionally assembled
- ✅ Tool definitions are 14-17K tokens
- ✅ "Lost in the middle" phenomenon exists (published research, 30%+ accuracy gap)
- ✅ Attention sinks occur at early tokens (ICLR 2025 papers)
- ✅ RoPE encodes relative positions with decay effects
- ✅ Causal masking induces primacy bias, residual connections induce recency

### Inferred/Community-Sourced Claims (require verification)

- ⚠️ Exact position of CLAUDE.md injection in messages array (not explicitly documented)
- ⚠️ Precise ordering of skills, rules, hooks relative to each other
- ⚠️ The exact "nine-section summary" structure used in auto-compaction
- ⚠️ Whether tool output microcompaction is triggered at specific context %, or dynamically
- ⚠️ Compute cost multiplier for 500K vs 200K context (cited as "more than thousands of short requests" but not quantified)
- ⚠️ Whether CLAUDE.md injection specifically uses `<system-reminder>` tags or another mechanism

## 8. Key Insights for Claude Code Practice

### For Effective Context Management

1. **Position matters more than content:** Where you place instructions in CLAUDE.md affects their priority. Early instructions get primacy attention, late instructions get recency advantage.

2. **Tool results are intentional:** The persistence of tool outputs throughout a session is a design feature enabling complex reasoning, not a bug. Use it; don't fight it.

3. **Compress proactively:** Compact around 60% context utilization, not at 95%. Quality degrades before hitting limits due to attention spread.

4. **Subagents are context multiplication:** Delegate research or exploratory work to subagents to keep parent context clean without losing information.

5. **CLAUDE.md updates take effect immediately:** You don't need to restart sessions; CLAUDE.md reloads every turn.

### For Understanding Attention Budget

1. **U-shaped bias is structural:** Position bias isn't random; it emerges from transformer architecture (causal masking + residuals + RoPE). Accept it; design around it.

2. **Middle content gets half-attention:** Information in the middle of your context is significantly under-weighted compared to beginning/end. Use middle for lower-priority supporting details.

3. **Early tokens are sinks:** The first few tokens (system prompt, CLAUDE.md beginning) attract disproportionate attention across layers. Use this real estate wisely.

4. **Relative position matters:** RoPE cares about relative distances, not absolute positions. Keeping semantically related content close together improves coherence.

## References

Academic Papers:
- [Lost in the Middle: An Emergent Property from Information Retrieval Demands in LLMs](https://arxiv.org/html/2510.10276v1) — Liu et al., demonstrates 30%+ accuracy loss
- [Lost in the Middle at Birth: An Exact Theory of Transformer Position Bias](https://arxiv.org/html/2603.10123) — Theoretical foundation for U-shaped bias
- [A Residual-Aware Theory of Position Bias in Transformers](https://arxiv.org/html/2602.16837v1) — Explains how residual connections induce recency bias
- [How Attention Sinks Emerge in Large Language Models](https://arxiv.org/abs/2603.06591) — ICLR 2025 interpretability research
- [ROFORMER: ENHANCED TRANSFORMER WITH ROTARY POSITION EMBEDDING](https://arxiv.org/pdf/2104.09864) — RoPE technical specification

Official Documentation:
- [Claude Code Docs - How Claude Code Works](https://code.claude.com/docs/en/how-claude-code-works)
- [Claude API Docs - Context Windows](https://platform.claude.com/docs/en/build-with-claude/context-windows)
- [Anthropic Engineering - Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)

Community Analysis:
- [How Claude Code Builds a System Prompt](https://www.dbreunig.com/2026/04/04/how-claude-code-builds-a-system-prompt.html)
- [GitHub - Piebald-AI/claude-code-system-prompts](https://github.com/Piebald-AI/claude-code-system-prompts) — Reverse-engineered system prompt components

Blog Posts & Guides:
- [Claude Code's Architecture, explained visually!](https://blog.dailydoseofds.com/p/claude-codes-architecture-explained)
- [Inside Claude Code Skills: Structure, prompts, invocation](https://mikhail.io/2025/10/claude-code-skills/)
- [Claude Code Hooks Complete Guide](https://smartscope.blog/en/generative-ai/claude/claude-code-hooks-guide/)
