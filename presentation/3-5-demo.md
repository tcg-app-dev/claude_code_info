---
section: 3.5
title: "Demo: This Repo Is the Demo"
type: demo
---

# Demo: This Repo Is the Demo

## Core Message
The audience has been watching this presentation be maintained in real time. Section 3 isn't a theory — they've been sitting inside a live example for the last hour.

---

## The Meta-Reveal

Open with this: "Everything we just talked about in Section 3 — the three-layer structure, the ingestion pipeline, the drift prevention — you can trace all of it in this repository, right now."

- The audience can follow any claim in this presentation back to its source file
- They can see every synthesis decision in WORKING_LOG.md
- They can see the frontmatter status lifecycle on any raw research file
- The CLAUDE.md they saw in Section 1 is also the schema / governance document for this KB

**This is the meta-point of the whole talk**: the repo demonstrates the very practices it teaches.

---

## Demo Flow

Target time: **6–8 minutes**

### Beat 1: Show the three-layer structure (2 min)

```bash
ls raw_research_lookups/   # Layer 1 — immutable raw sources
ls imported_research/      # Layer 1 — higher-trust vetted prior work
cat OUTLINE.md             # Layer 2 — compiled output
cat CLAUDE.md              # Layer 3 — schema / governance
```

**What to say:**
- "Layer 1 is never edited. Once a research file is created, it's a permanent record of what we captured and when."
- Open one raw file, show the frontmatter. Point to `status: synthesized`. "This is the one-way gate."
- "Layer 2 is OUTLINE.md — everything in this presentation came from Layer 1. If a claim is wrong, we can trace it to the source file and the date it was ingested."
- "Layer 3 is CLAUDE.md. It doesn't describe what the KB contains — it describes how the KB works. The schema is the product."

### Beat 2: Trace a claim to its source (2 min)

Pick a specific claim from the presentation — e.g., "67% of users permanently avoid a knowledge source after one incorrect result" or "rules degrade past ~15 tool calls."

```bash
grep -r "67%" raw_research_lookups/
grep -r "15 tool calls" raw_research_lookups/
```

Show the matching raw file. Show the source URL in that file.

**What to say:**
- "This number didn't come from me — it came from that source, captured on that date."
- "Provenance is how you maintain trust. Any claim in this KB can be checked. That's not something you get with a regular wiki."

### Beat 3: Show the working log (1–2 min)

```bash
cat WORKING_LOG.md
```

Walk to a recent entry. Show:
- What synthesis decision was made
- Which sources were used
- What was logged as a note about overlap or uncertainty

**What to say:**
- "This is the audit trail. If this KB ever has a contradiction, the log tells us when it was introduced and which session made the decision."
- "Notice it's not a mirror of the files — it's decisions only. The files are the content; this is the reasoning."

### Beat 4: Show a drift prevention check (1–2 min)

Live demo:

Option A — manual check:
```
Before I add new content about [topic], let me check if anything already covers this.
```
Run a quick grep to show the check-before-ingest pattern in action.

Option B — ask Claude directly:
```
Before I add content about [topic] to the outline, check raw_research_lookups/ and imported_research/ for any existing material that covers it. Note any overlaps or contradictions.
```
Show Claude executing the drift check.

**What to say:**
- "Drift prevention in a small KB is just discipline — check before you add. Claude makes that check nearly free."

---

## The Closing Point for Section 3 (and the whole talk)

The whole presentation has been about closing the loop between your intent and what the agent executes:
- **Section 1**: Give Claude the right context (CLAUDE.md, skills, MCP)
- **Section 2**: Structure your work so the agent knows what phase it's in and what success looks like
- **Section 3**: Build a knowledge base that accumulates what you learn, so the next task starts richer

The common thread: **compounding investment in clarity**. Every hour spent on structure returns more than one hour of leverage. The gap between "Claude helped me" and "Claude shipped it" — and eventually "Claude made us better at shipping" — is mostly about how deliberately you invest in that structure.

---

## Pre-Demo Checklist

- [ ] At least 3–4 `raw_research_lookups/` files with frontmatter visible
- [ ] At least one file with `status: synthesized` to show the one-way gate
- [ ] WORKING_LOG.md has recent entries from this session
- [ ] A specific claim pre-selected for the trace-to-source beat (grep target ready)
- [ ] Claude Code session is fresh — don't do this at 90% context utilization

---

## Contingency

If the grep trace doesn't produce clean results:
- Fall back to opening a raw file manually and showing the frontmatter
- The meta-story still works even without a perfect live search result — "here's the file, here's the status, here's the source"

---

## Visual / Layout Suggestion

No slides — the terminal and file structure are the visual.
Optional: side-by-side split with the repo file tree on one side and the file being traced on the other.
