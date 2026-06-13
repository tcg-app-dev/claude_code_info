---
title: Claude Code Skills — Loading Behavior, Identification, and Best Practices
date_captured: 2026-06-11
source: general-purpose / haiku / bsearch
status: raw
relevant_outline_sections: [1.5]
---

# Claude Code Skills — Loading Behavior, Identification, and Best Practices

## 1. FRONTMATTER VS. NO FRONTMATTER: LOADING BEHAVIOR

### Core Loading Architecture (Confirmed from Official Docs)

Claude Code uses a **two-phase loading system**:

1. **Startup phase (always happens)**: Claude reads only the YAML frontmatter metadata from all available skills. Each skill's `name` and `description` are loaded into the system prompt at startup. Frontmatter metadata consumes approximately 100 tokens per skill.

2. **Runtime phase (on demand)**: When a skill becomes relevant to your task, Claude Code loads the full SKILL.md file body into context. Additional bundled files (reference.md, forms.md, etc.) are loaded only when Claude references them.

This is called **progressive disclosure** — long reference material costs nothing until you actually use it.

### What Happens Without Frontmatter (Confirmed)

**Finding: Skills work without frontmatter, but with important caveats.**

- **If name field is missing**: Claude Code falls back to the **skill directory name** as the skill identifier. A skill at `.claude/skills/deploy-staging/SKILL.md` automatically becomes `/deploy-staging`.

- **If description field is missing**: The skill **cannot be auto-invoked by Claude**. Claude uses the description to decide whether a skill is relevant to your request. Without a description, Claude has no signal that the skill applies, so it will only load the skill if you explicitly invoke it via `/skill-name`.

- **Full SKILL.md loads anyway**: Whether or not frontmatter exists, the entire SKILL.md body is still loaded when the skill is invoked (either explicitly or if auto-triggered by Claude matching the description).

- **No content penalty for missing frontmatter**: The absence of frontmatter doesn't trigger alternative loading behavior. The skill simply becomes unverifiable as relevant, so Claude won't discover it automatically.

**Practical implication**: A skill without frontmatter is perfectly functional for explicit slash-command invocation (e.g., `/skill-name arg1`), but will never be auto-discovered. You must always remember to invoke it manually.

### Frontmatter: Optional vs. Required Fields

**Required fields** (official docs):
- `name` (max 64 chars, lowercase letters/numbers/hyphens only, no XML tags, no reserved words like "anthropic" or "claude")
- `description` (max 1024 chars, non-empty, no XML tags)

Both are technically required to validate a SKILL.md file, but **both have fallback behavior**:
- Missing `name` → defaults to directory name
- Missing `description` → disables auto-invocation

**All other fields are optional.** There is no scenario where a skill fails to work due to missing optional fields; they simply disable or restrict certain behaviors.

---

## 2. SKILL IDENTIFICATION MECHANISM

### How Claude Code Discovers Skills

**Confirmed discovery process**:

1. **Directory scanning**: Claude Code automatically discovers skills in nested `.claude/skills/` directories. It also checks for project-scoped skills at `packages/<package-name>/.claude/skills/` when editing files in that package.

2. **Metadata extraction**: At startup, Claude Code reads the `name` and `description` from YAML frontmatter of every available SKILL.md.

3. **Context injection**: These metadata are injected into the system prompt as a list of available skills, with descriptions used for discovery. The total description budget is **1% of the context window** (fallback: 8,000 characters). If descriptions exceed this budget, Claude Code prioritizes descriptions for the skills you use most frequently.

4. **Matching on request**: When you send a request, Claude compares your text against the descriptions to decide which skills are relevant. Claude then loads the full SKILL.md for matching skills.

5. **Explicit invocation**: Alternatively, you can invoke a skill directly by typing `/skill-name arguments`. The skill is identified by its directory name (or the `name` field in frontmatter if it differs).

### The Slash Command Routing and Identification

**Confirmed from official docs**:

- A skill's slash command name comes from its **directory name** by default. A skill at `.claude/skills/pdf-processing/SKILL.md` becomes `/pdf-processing`.
- The `name` field in frontmatter sets a display label for UI listings but **does not change the slash command name** (except in plugin root SKILL.md files, which is a special case).
- **Naming priority for skill conflicts**: If the same skill name exists at multiple levels (enterprise > personal > project), the higher-priority version wins.
- **Plugin skills use namespaced commands**: Plugin skills use `plugin-name:skill-name` syntax to avoid conflicts. For example, `/anthropic-code-review` might invoke the code-review skill from the anthropic plugin.

### Trigger: Full File Loading

The **full SKILL.md is loaded into context when**:
1. Claude auto-matches the skill's description to your request, OR
2. You explicitly invoke the skill with `/skill-name`, OR
3. A hook or other mechanism triggers the skill.

The frontmatter alone doesn't trigger loading of the full file; the description is only used for matching. Once matched, the entire file is loaded.

---

## 3. FRONTMATTER SCHEMA: COMPLETE FIELD REFERENCE

### Required (with fallbacks)
- **name**: Skill identifier. Max 64 chars, lowercase/numbers/hyphens. Fallback: directory name.
- **description**: What the skill does and when to use it. Max 1024 chars. Essential for auto-invocation. No fallback — missing description disables auto-invocation.

### Invocation Control
- **disable-model-invocation**: (boolean, default false). When `true`, Claude cannot auto-invoke the skill. Only explicit `/skill-name` invocation works. Used for skills with side effects (deploy, commit, send-slack-message).
- **user-invocable**: (boolean, default true). When `false`, users cannot manually invoke the skill via slash command. Only Claude can invoke it programmatically. (Inverse of disable-model-invocation.)

### Execution Context & Model Selection
- **context**: (enum: "fork"). When set to `fork`, the skill runs in an isolated subagent with its own context window. The skill's instructions become the subagent's prompt. No access to main conversation history. Useful for keeping skill work isolated from main context.
- **model**: (string, e.g., "claude-opus-4-6", "claude-sonnet-4-5"). Specifies which Claude model the skill should use when `context: fork` is set. Useful for running cheaper models (Haiku) on routine tasks. Only relevant when forked.
- **agent**: (string). Specifies which subagent configuration to use when `context: fork` is enabled. Options include built-in agents (Explore, Plan, general-purpose) or custom agents from `.claude/agents/`. Defaults to "general-purpose".

### Tool and Capability Restrictions
- **allowed-tools**: (list of tool names). Restricts which tools the skill can use. Security feature. Example:
  ```yaml
  allowed-tools:
    - Read
    - Grep
    - Bash
  ```
  If omitted, all tools are available to the skill.

### Activation Control
- **paths**: (glob pattern or list of patterns). Skill only auto-activates when editing files matching the patterns. Prevents skill from triggering on irrelevant file types. Example:
  ```yaml
  paths: ["src/**/*.ts", "src/**/*.tsx"]
  ```
  Skill activates only when editing TypeScript or TSX files.

### Efficiency and Reasoning
- **effort**: (enum: "low", "high", default: model-dependent). Controls reasoning depth. "low" for routine tasks (formatting, simple checks). "high" for complex tasks (architecture decisions, security analysis). Affects token usage and reasoning quality.

### Workflow and Hooks
- **hooks**: (object or list). Configures skill behavior in relation to Git hooks, file watchers, or other triggers. Syntax and behavior depends on implementation. Allows skills to auto-run in response to Git events (pre-commit, post-checkout, etc.) or file changes.

### Metadata (Documentation Only)
- **version**: (string). Version identifier for the skill. Semantic versioning recommended. Documentation only; doesn't affect behavior.
- **compatibility**: (object or string). Documents which platforms or environments support the skill. Example: `compatibility: "unix-only"` or `compatibility: ["darwin", "linux"]`.
- **argument-hint**: (string). Describes expected arguments for users. Example: `argument-hint: "<file-path> [output-format]"`. Used in CLI help and documentation.
- **arguments**: (object). Defines formal argument schema for programmatic use. May include argument names, types, defaults, descriptions.
- **license**: (string). License identifier for the skill (MIT, Apache-2.0, etc.).
- **author** / **maintainer**: (string). Author and maintainer information.

### Contextual Notes on Behavior

**Important limitation (as of June 2026)**:
- The `context: fork` and `agent:` fields are **ignored when skills are invoked via the Skill tool** (e.g., programmatically via the Claude API). The skill runs in the main conversation context instead. This is noted as a known issue / feature request (GitHub issue #17283).

---

## 4. THE $ARGUMENTS VARIABLE AND OTHER TEMPLATE VARIABLES

### $ARGUMENTS Variable (Confirmed from Official Docs)

The `$ARGUMENTS` placeholder expands to the **full argument string as typed** by the user.

**Examples**:
- Invoked as: `/fix-issue 123`
  - `$ARGUMENTS` → `123`

- Invoked as: `/analyze-pdf "report.pdf"`
  - `$ARGUMENTS` → `"report.pdf"`

- Invoked as: `/batch-convert "*.txt" "*.json" --pretty`
  - `$ARGUMENTS` → `"*.txt" "*.json" --pretty`

### Positional Argument Variables (Confirmed)

Indexed argument substitution with shell-style quoting is supported:

- **`$0`, `$1`, `$2`, etc.**: Positional arguments after the skill name.
  - `/my-skill arg1 arg2` → `$0` = `arg1`, `$1` = `arg2`

- **`$ARGUMENTS[0]`, `$ARGUMENTS[1]`**: Alternative syntax for the same.

### Auto-Append Behavior (Confirmed)

If `$ARGUMENTS` does **not appear anywhere** in the skill body, Claude Code automatically appends `ARGUMENTS: <value>` to the end of the skill content before passing it to Claude. This ensures Claude always knows what arguments were provided.

**Example**:
- Skill body has no `$ARGUMENTS` reference
- User invokes: `/my-skill foo bar`
- Claude sees the skill content, then at the end: `ARGUMENTS: foo bar`

### Escaping Special Characters (Confirmed)

To include a literal `$` followed by a digit, use a backslash: `\$1.00` renders as `$1.00` instead of being substituted.

### Other Template Variables (Not Found in Official Docs)

The searches and official documentation do **not mention other standard template variables** like `$USER`, `$HOME`, `$PWD`, `$DATE`, etc. These may exist in implementation but are not documented. If they do exist, they would likely follow shell-like conventions, but this is **not confirmed**.

**Recommendation**: Treat `$ARGUMENTS`, `$0`, `$1`, etc. as the only documented template variables. Any others should be verified against current Claude Code documentation.

---

## 5. BEST PRACTICES FOR WRITING SKILLS

### Skill Size and Scope

**Official guidance**:
- Keep **SKILL.md body under 500 lines** for optimal performance
- Once a skill file approaches this limit, split content into separate reference files
- Use **progressive disclosure patterns** — point to detailed materials in separate files

**Reasoning**: Every token in SKILL.md consumes context once loaded. Aim to include only context Claude wouldn't already have. Challenge each piece:
- Does Claude really need this explanation?
- Can I assume Claude knows this?
- Does this paragraph justify its token cost?

**Token budgets**: Individual skill descriptions are loaded at startup (100 tokens per skill). Description budget is 1% of context window (fallback: 8,000 chars total). After startup, only the specific SKILL.md and referenced files consume tokens.

### Decision Trees vs. Steps

**Official guidance: Provide high-level guidance, not deep decision trees.**

Match the level of specificity to the task's fragility:

1. **High freedom (text-based instructions)**: Use when multiple approaches are valid, decisions depend on context, or heuristics guide the approach. Let Claude decide the details. Example: code review process with bullet points.

2. **Medium freedom (pseudocode or scripts with parameters)**: Use when a preferred pattern exists, some variation is acceptable, or configuration affects behavior. Provide templates Claude can customize.

3. **Low freedom (specific scripts, few/no parameters)**: Use when operations are fragile and error-prone, consistency is critical, or a specific sequence must be followed. Provide exact scripts with guardrails. Example: database migrations.

**Analogy from official docs**: Think of Claude as a robot exploring a path:
- Narrow bridge with cliffs → provide specific guardrails (low freedom)
- Open field with no hazards → give general direction, trust Claude (high freedom)

### Writing Effective Descriptions

**Critical for skill discovery.**

**Official requirements**:
- **Write in third person** (not first or second). The description is injected into the system prompt; inconsistent POV causes discovery problems.
  - ✓ Good: "Processes Excel files and generates reports"
  - ✗ Avoid: "I can help you process Excel files"
  - ✗ Avoid: "You can use this to process Excel files"

- **Be specific and include key terms**. Describe both what the skill does and when to use it.
  - ✓ Good: "Extract text and tables from PDF files, fill forms, merge documents. Use when working with PDF files or when the user mentions PDFs, forms, or document extraction."
  - ✗ Poor: "Helps with documents"
  - ✗ Poor: "Processes data"

- **Avoid vague descriptions**. Vague descriptions lead to missed triggers or over-triggering.

**Why this matters**: Claude compares descriptions against 100+ possible skills to choose which to load. A bad description means your skill either never triggers or triggers on everything.

### What Belongs in a Skill vs. CLAUDE.md vs. Subagent

**Skill (SKILL.md)**:
- Reusable procedures you keep pasting into chat
- Multi-step workflows with specific instructions
- Skills assume you want the process to run automatically (with proper description) every time Claude encounters that pattern
- Best for: focused, well-defined tasks

**CLAUDE.md**:
- Facts about your project
- Rules and conventions
- Context that's always relevant
- CLAUDE.md content is always loaded; skills are loaded on demand
- Best for: environment setup, not procedures

**Subagent (.claude/agents/)**:
- Complex, semi-autonomous work that needs isolation
- Multi-step research or planning with extensive context
- Work that shouldn't pollute the main conversation history
- Skills can fork to subagents via `context: fork` frontmatter

**Distinction in philosophy**:
- **Skill**: "Do this specific thing when you see this pattern"
- **CLAUDE.md**: "Remember this fact about the project"
- **Subagent**: "Work on this complex task in isolation, then report back"

### Progressive Disclosure Patterns (Confirmed from Official Docs)

Three main patterns recommended:

**Pattern 1: High-level guide with references**
```markdown
---
name: pdf-processing
description: Extracts text and tables from PDF files. Use when working with PDF files.
---

# PDF Processing

## Quick start
Extract text with pdfplumber:
[code example]

## Advanced features
**Form filling**: See [FORMS.md](FORMS.md)
**API reference**: See [REFERENCE.md](REFERENCE.md)
**Examples**: See [EXAMPLES.md](EXAMPLES.md)
```
Claude only loads FORMS.md, REFERENCE.md, EXAMPLES.md when referenced.

**Pattern 2: Domain-specific organization**
```
bigquery-skill/
├── SKILL.md (overview and navigation)
└── reference/
    ├── finance.md
    ├── sales.md
    ├── product.md
```
When asking about sales metrics, Claude only reads sales.md.

**Pattern 3: Conditional details**
```markdown
# DOCX Processing

## Basic features
[instructions in SKILL.md]

## Advanced features
**Tracked changes**: See [REDLINING.md](REDLINING.md)
**OOXML details**: See [OOXML.md](OOXML.md)
```
Claude reads REDLINING.md or OOXML.md only when needed.

**Important constraint**: Keep references one level deep from SKILL.md. Claude may partially read files referenced from other referenced files. Deeply nested references result in incomplete information.

### Examples of Well-Structured Skills (from Official Docs)

**PDF Processing skill description**:
```yaml
description: Extract text and tables from PDF files, fill forms, merge documents. Use when working with PDF files or when the user mentions PDFs, forms, or document extraction.
```

**Excel Analysis skill description**:
```yaml
description: Analyze Excel spreadsheets, create pivot tables, generate charts. Use when analyzing Excel files, spreadsheets, tabular data, or .xlsx files.
```

**Git Commit Helper skill description**:
```yaml
description: Generate descriptive commit messages by analyzing git diffs. Use when the user asks for help writing commit messages or reviewing staged changes.
```

**Skill naming conventions** (official guidance):
- Use gerund form (verb + -ing): `processing-pdfs`, `analyzing-spreadsheets`, `managing-databases`
- Alternatives: noun phrases (`pdf-processing`) or action-oriented (`process-pdfs`)
- Avoid: vague names (`helper`, `utils`), overly generic (`documents`, `data`), reserved words (`anthropic-helper`)

### Evaluation-Driven Skill Development (from Official Docs)

**Official best practice**: Create evaluations **before** writing extensive documentation.

Steps:
1. **Identify gaps**: Run Claude on representative tasks without a skill. Document specific failures.
2. **Create evaluations**: Build 3+ scenarios that test these gaps.
3. **Establish baseline**: Measure performance without the skill.
4. **Write minimal instructions**: Create just enough to pass evaluations.
5. **Iterate**: Execute evaluations, compare, refine.

**Why this matters**: Ensures you solve actual problems rather than anticipating requirements that may never materialize.

### Anti-Patterns to Avoid (from Official Docs)

- **Windows-style paths**: Always use forward slashes (`scripts/helper.py`), not backslashes, even on Windows.
- **Too many options**: Provide a default with an escape hatch, not a list of alternatives.
  - ✗ "You can use pypdf, or pdfplumber, or PyMuPDF, or pdf2image, or..."
  - ✓ "Use pdfplumber. For scanned PDFs requiring OCR, use pdf2image with pytesseract instead."
- **Time-sensitive information**: Avoid "If doing this before August 2025, use the old API." Use "Old patterns" sections instead.
- **Deeply nested references**: Keep references one level deep from SKILL.md.
- **Inconsistent terminology**: Choose one term and use it throughout.

---

## 6. CUSTOM COMMANDS VS. SKILLS

### Historical Context and Unification (Confirmed from Official Docs)

**As of Claude Code version 2.1.3, the two systems are unified.**

A file at `.claude/commands/deploy.md` and a skill at `.claude/skills/deploy/SKILL.md` both:
- Create the same `/deploy` slash command
- Work identically
- Support the same frontmatter

**Practical implication**: Existing `.claude/commands/` files continue to work indefinitely. New skills should use `.claude/skills/` structure (directory with SKILL.md) to access advanced features like supporting files, progressive disclosure, and advanced frontmatter.

### Organizational Differences

**Custom commands (.claude/commands/)**:
- Single markdown file
- Simple, straightforward workflows
- No directory support for bundled files
- Legacy approach, still fully supported

**Skills (.claude/skills/)**:
- Directory structure with SKILL.md
- Support for organizing supporting files
- Progressive disclosure patterns
- Frontmatter features: disable-model-invocation, context: fork, hooks, etc.
- Recommended for new work

### Functional Equivalence

Both systems:
- Load frontmatter at startup for auto-discovery
- Load full body on skill invocation
- Support $ARGUMENTS substitution
- Show in skill listings
- Create slash commands

### When to Use Each (Inference from Behavior Patterns)

**Slash commands** (simple use case):
- When you want an explicit, repeatable terminal entry point
- When the workflow is simple enough to fit in one file
- When you don't need bundled supporting files

**Skills** (recommended for new work):
- When you want Claude to auto-apply a workflow
- When you want to organize supporting materials
- When you need advanced frontmatter features
- When you want to use progressive disclosure

**Philosophy**: Commands are "I'll remember to invoke this." Skills are "Claude should auto-discover this when relevant."

---

## 7. FINDINGS SUMMARY: CONFIRMED VS. INFERRED

### Confirmed Facts (from Official Docs / Authoritative Sources)

1. **Two-phase loading**: Frontmatter loaded at startup (~100 tokens per skill), full SKILL.md loaded on demand.

2. **No frontmatter fallback**: If `name` is missing, directory name is used. If `description` is missing, auto-invocation is disabled, but explicit `/skill-name` still works.

3. **Full file is loaded**: Whether or not frontmatter exists, the entire SKILL.md body is loaded when the skill is invoked (explicitly or via matching description).

4. **Description is critical**: The `description` field is the only required field for auto-discovery. It's used to match skills to user requests.

5. **Frontmatter fields**: Complete schema includes name, description, disable-model-invocation, user-invocable, context, model, agent, allowed-tools, paths, effort, hooks, version, compatibility, and metadata fields.

6. **$ARGUMENTS variable**: Expands to full argument string. Positional arguments ($0, $1, etc.) supported. Auto-appended if not used.

7. **Skill identification**: Directory name becomes slash command name. `name` field sets display label but doesn't change the command. Plugin skills use namespaced syntax.

8. **Skills vs. commands**: Unified in v2.1.3. Both work identically now.

9. **Best practices**: Keep SKILL.md under 500 lines. Use progressive disclosure. Write specific descriptions. Match freedom level to task fragility.

10. **context: fork limitation**: Ignored when skills invoked via Skill tool (API). This is a known limitation as of June 2026.

### Inferred / Community Claims (Not Fully Confirmed from Official Docs)

1. **Description budget precision**: Official docs say "1% of context window (fallback: 8,000 characters)" but don't specify how this is calculated across multiple skills.

2. **Skill discovery algorithm details**: Docs describe matching descriptions to requests but don't detail the exact algorithm (keyword matching, semantic similarity, etc.). Likely semantic matching given Claude's nature, but not explicitly confirmed.

3. **Partial file reads**: Official docs mention Claude may use bash `head` commands on nested references but don't elaborate on exact thresholds or behavior.

4. **Other template variables**: Only $ARGUMENTS and positional arguments are documented. Community may use others, but this is unconfirmed.

5. **Hook behavior details**: Docs mention hooks exist but don't provide complete syntax/behavior specifications. Implementation-dependent.

6. **agent field values**: Docs mention "built-in agents (Explore, Plan, general-purpose)" but don't confirm if other agents are available or how to create custom ones.

### Knowledge Gaps

1. **Progressive disclosure performance impact**: Docs don't quantify the token overhead of references. How deep can reference chains go before context starts being consumed?

2. **Skill priority/ordering**: When multiple skills match a description, how does Claude decide which to load? Loaded all at once? Sequential evaluation?

3. **Context: fork subagent communication**: How does the subagent report results back to the main conversation? Does it get full access to the original context, or only the skill instructions?

4. **Tool execution in forked context**: When `context: fork` is used, which tools are available to the subagent? Same as the skill's allowed-tools, or different?

5. **Skill versioning**: The `version` field is documented as optional metadata, but there's no information on how it's used or if it affects loading.

---

## 8. EXTERNAL SOURCES AND REPOSITORIES

### Official Documentation
- [Extend Claude with skills - Claude Code Docs](https://code.claude.com/docs/en/skills)
- [Skill authoring best practices - Claude API Docs](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)
- [Agent Skills Overview - Claude API Docs](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)

### Public Skill Repositories
- [GitHub - anthropics/skills](https://github.com/anthropics/skills): Official Anthropic public skills repository
- [GitHub - travisvn/awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills): Curated list of Claude skills and resources

### Community Guides and Articles
- [Essential Claude Code Skills and Commands - batsov.com](https://batsov.com/articles/2026/03/11/essential-claude-code-skills-and-commands/)
- [Commands vs Skills in Claude Code - Medium](https://medium.com/@brentwpeterson/commands-vs-skills-in-claude-code-607610c47284)
- [Claude Code Customization Guide - alexop.dev](https://alexop.dev/posts/claude-code-customization-guide-claudemd-skills-subagents/)
- [Claude Skills Explained - Analytics Vidhya](https://www.analyticsvidhya.com/blog/2026/03/claude-skills-custom-skills-on-claude-code/)
- [What the docs don't tell you about Claude Code skills - Substack](https://joseparreogarcia.substack.com/p/claude-code-skills-explained)
- [Claude Agent Skills: A First Principles Deep Dive](https://leehanchung.github.io/blogs/2025/10/26/claude-skills-deep-dive/)
- [A Mental Model for Claude Code: Skills, Subagents, and Plugins - Level Up Coding](https://levelup.gitconnected.com/a-mental-model-for-claude-code-skills-subagents-and-plugins-3dea9924bf05)

### Relevant GitHub Issues
- [Issue #17283 - Feature request: Skill tool should honor `context: fork` and `agent:` frontmatter fields](https://github.com/anthropics/claude-code/issues/17283)
- [Issue #26251 - Skill with disable-model-invocation: true cannot be invoked by user via slash command](https://github.com/anthropics/claude-code/issues/26251)

---

## 9. CONCLUSION AND RECOMMENDATIONS FOR OUTLINE.MD

### Key Takeaways for Presentation

1. **Two-phase loading is the foundation**: Understanding when frontmatter is loaded (startup) vs. when skill bodies are loaded (on demand) explains all skill behavior.

2. **Description field is everything for discovery**: It's the most important field. No description = no auto-invocation. Clear descriptions = proper auto-invocation.

3. **Skills are simple but powerful**: At minimum, a folder with SKILL.md. Can grow to include frontmatter, supporting files, scripts, and hooks without breaking anything.

4. **Frontmatter enables advanced behaviors**: disable-model-invocation, context: fork, allowed-tools, paths, hooks, effort all change how skills operate.

5. **Best practice is evaluation-driven**: Don't guess at what skills need. Create evaluations first, write minimal content, iterate based on real usage.

6. **Progressive disclosure keeps token costs low**: Reference files consume zero tokens until used. Use this pattern for complex skills.

### Suggested Outline Section Structure (Section 1.5)

If the outline section 1.5 covers "Skills and Custom Commands," consider organizing around:

1. **Skill Anatomy** (name, description, SKILL.md structure)
2. **Discovery and Loading** (two-phase loading, auto-invocation mechanism)
3. **Frontmatter Fields** (focus on commonly-used ones: name, description, disable-model-invocation, context, allowed-tools)
4. **Arguments** ($ARGUMENTS, positional, auto-append)
5. **Best Practices** (descriptions, progressive disclosure, evaluation-driven)
6. **Skills vs. Commands** (unification in v2.1.3, when to use each)
7. **Advanced Features** (context: fork, hooks, paths, allowed-tools)

This progression moves from "what is a skill" to "how to write good skills" to "advanced capabilities."

