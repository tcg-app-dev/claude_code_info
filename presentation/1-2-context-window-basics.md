---
section: 1.2
title: How Context Works — Construction and Ordering
type: concept
split_candidate: true
note: May want to split into (a) what's in context and (b) why ordering = priority. Flagged for presenter decision.
---

# How Context Works

## Core Message
Context is the real resource. Everything Claude sees, in what order it appears, and what degrades first — this determines what it can actually do.

---

## Slide A: What Goes In (and When)

**Fixed overhead before you type anything:**
- System prompt: ~20–22k tokens — 110+ instructions, conditionally assembled; you can't change this
- Tool definitions (23+ built-in tools with JSON schemas): the biggest chunk, ~14–17k tokens
- Total before conversation: ~20–22k tokens

**Actual assembly order each turn:**

```
[top-level system field]
  Core system prompt (~20-22k tokens)

[messages array]
  ↳ Previous conversation turns (user + assistant)
  ↳ Previous tool results
  ↳ <system-reminder> CLAUDE.md — reloaded fresh every turn
  ↳ <system-reminder> applicable rules from .claude/rules/
  ↳ Your current message          ← you are here
```

**Key surprises in this ordering:**
- CLAUDE.md appears near the **end** of the messages array, right before your message — recency advantage, not primacy
- CLAUDE.md is **not cached** — it reloads every turn; changes take effect immediately, no session restart needed
- Every tool output (file reads, bash results, grep) **stays in context for the entire session** — by design, not limitation; enables multi-step reasoning and reversibility checks
- Skills are **progressively loaded** — only frontmatter (~100 tokens each) appears by default; full expansion only when invoked

**Effective limits:**
- Advertised: 200k tokens
- Degradation begins: ~147–152k (well before the limit)
- Effective usable space: ~176k after fixed overhead
- Output tokens cost ~5x more than input tokens

---

## Slide B: Why Ordering = Priority (the mechanism)

**The "lost in the middle" phenomenon:**
- LLMs show 30%+ accuracy drop when target information is at position 10 of 20 vs. position 1 or 20
- U-shaped attention bias: early tokens and late tokens get disproportionate attention; middle is under-weighted
- This isn't a bug — it emerges from transformer architecture itself

**Three architectural causes:**

| Mechanism | Effect | Why |
|---|---|---|
| Causal masking | Primacy bias | Each token attends backward only; early tokens become anchors |
| Residual connections | Recency bias | Identity pathways preserve recent tokens through depth |
| RoPE (positional encoding) | Middle decay | Attention depends on relative distance; nearby tokens win |

**Attention sinks:**
- The first token(s) in the system prompt attract disproportionate attention across all layers and heads — regardless of semantic content
- Emerges from softmax normalization; the model needs somewhere to "dump" attention weight
- This is why critical instructions at the very top of the system prompt carry outsized weight

**Practical implications:**

| Content | Where it lives | Attention weight |
|---|---|---|
| System prompt start | First tokens | Highest (attention sinks) |
| CLAUDE.md | Near end of messages | High (recency advantage) |
| Current message | Last | High (recency advantage) |
| Old conversation history | Middle | Vulnerable — 30%+ attention drop |
| Large tool results from early turns | Middle | Progressively less attention |

---

## Talking Points

- "You probably didn't know CLAUDE.md refreshes every turn. That means if you improve it mid-session, it takes effect on the next message."
- "The 200k limit isn't the real limit. Quality degrades at 147k — context rot sets in before you see a warning."
- "Tool outputs staying in context is intentional — Claude needs them to reason across a multi-step session. But they're also the fastest way to fill your budget."
- "The middle of your context is where instructions go to die. Put critical rules at the top of CLAUDE.md AND at the bottom."

---

## Speaker Notes

- The "lost in the middle" research is peer-reviewed, not just anecdote — cite it if challenged
- The CLAUDE.md-at-end positioning is somewhat surprising; most people assume it's "first" because it's "most important." Reality: it gets importance through recency, not primacy.
- Good transition into the 3-tier model: "So if the middle of your context is attention-dead, and your session gradually fills with tool results, how do you stay in the productive zone? That's what the 3-tier model is about."
- Flag confirmed vs. inferred: exact CLAUDE.md position in messages array is inferred from architecture; the attention mechanisms are confirmed from academic papers.

---

## Visual / Layout Suggestion

**For Slide A:** The messages array as a vertical stack — boxes for system prompt (large, gray, locked), then conversation turns, then the CLAUDE.md system-reminder (highlighted), then current message. Arrow showing "you are here."

**For Slide B:** U-shaped curve showing attention weight vs. position (system prompt peak left, current message peak right, middle valley). Under it, three labeled causes: causal masking, residuals, RoPE. Could animate the curve building from the three mechanisms.

---

## Sources (from research)
- "Lost in the Middle" phenomenon: confirmed, 30%+ accuracy gap (arxiv.org/html/2510.10276v1)
- Attention sinks: confirmed ICLR 2025 (arxiv.org/abs/2603.06591)
- System prompt architecture reverse-engineered: github.com/Piebald-AI/claude-code-system-prompts
- CLAUDE.md reloads every turn: confirmed (deepwiki.com context assembly docs)
- Tool output persistence = deliberate design: confirmed (Anthropic engineering blog)
