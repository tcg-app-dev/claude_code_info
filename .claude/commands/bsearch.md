Launch a background Haiku-powered web research agent for the given topic and save results to raw_research_lookups/.

## Instructions

1. Derive a filename slug from $ARGUMENTS (lowercase, hyphens, no spaces, no special characters)
2. Determine today's date
3. Launch a Task with these exact parameters:
   - subagent_type: "general-purpose"
   - model: "haiku"
   - run_in_background: true
   - description: "Research: $ARGUMENTS"
   - prompt: use the template below, substituting TOPIC, SLUG, and DATE

## Agent Prompt Template

Research the following topic thoroughly using web search and any available resources:

TOPIC: $ARGUMENTS

When complete, write your full findings to this file:
  raw_research_lookups/SLUG.md

The file must begin with this exact frontmatter block:
---
title: $ARGUMENTS
date_captured: DATE
source: general-purpose / haiku / bsearch
status: raw
relevant_outline_sections: []
---

Below the frontmatter, write a well-structured research synthesis. Include:
- Key concepts and definitions
- Best practices and patterns
- Practical tips and examples
- Common pitfalls
- Relevant links and sources

Do not summarize or truncate — write the full findings.

## After Launching

Confirm to the user that the agent is running in the background and will write to raw_research_lookups/SLUG.md when complete.
