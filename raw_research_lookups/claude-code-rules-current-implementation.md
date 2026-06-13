---
title: Claude Code Rules — Current Implementation Patterns (June 2026)
date_captured: 2026-06-11
source: general-purpose / haiku / bsearch
status: raw
relevant_outline_sections: [1.4]
---

# Claude Code Rules — Current Implementation Patterns (June 2026)

## Executive Summary

As of June 2026, Claude Code rules are implemented through **three complementary approaches**:

1. **CLAUDE.md files** (hierarchical, scope-based) — The foundational, canonical approach
2. **.claude/rules/ directory** (modular, path-scoped) — Modern best practice for larger projects
3. **Nested CLAUDE.md in subdirectories** (directory-specific) — Alternative to .claude/rules for simpler scoping

The `.claude/rules/` directory is **actively maintained and recommended** by the community and Anthropic. It represents an evolution from monolithic CLAUDE.md files into modular, path-scoped instructions. However, there is no evidence that `.claude/rules/` has replaced CLAUDE.md — both coexist and are often used together.

---

## 1. Current Rules Implementation (June 2026)

### 1.1 CLAUDE.md Files (Primary, Hierarchical)

**Where they're used:**
- `CLAUDE.md` at project root (shared team instructions)
- `CLAUDE.local.md` at project root (personal overrides)
- `~/.claude/CLAUDE.md` (global user instructions)
- Nested `CLAUDE.md` in subdirectories (directory-specific instructions)

**Mechanism:**
Claude Code discovers and loads CLAUDE.md files from multiple locations, merging them into a single context with specificity-based priority:
- Global user (`~/.claude/CLAUDE.md`) — lowest priority
- Project root (`CLAUDE.md`) — medium priority
- Subdirectory files (`src/CLAUDE.md`, `src/api/CLAUDE.md`, etc.) — highest priority where applicable

When you run Claude Code in a directory, it walks up the directory tree and loads all CLAUDE.md files from root down to the current directory. More specific (closer to the working directory) files override more general ones.

**Scope behavior:**
- Non-nested CLAUDE.md at root: applies globally to all work in the project
- Nested CLAUDE.md in subdirectories: only injected when Claude **reads files from that directory**
- Reloading: Nested CLAUDE.md files don't auto-reload after `/compact`; they reload the next time Claude reads a file in that subdirectory

**Best practices (per community consensus):**
- Keep CLAUDE.md under 200 lines maximum (180-200 is practical limit for high-signal content)
- Include: build/test/lint commands, architecture decisions, gotchas, import conventions, naming patterns, error handling styles, file structure for main modules
- Split large files: use nested CLAUDE.md or migrate to `.claude/rules/`

**Status:** Active, primary, canonical approach. Files are typically committed to git for team sharing.

---

### 1.2 .claude/rules/ Directory (Modern, Modular, Path-Scoped)

**Where it's used:**
- `.claude/rules/` directory at project root (for modular project rules)
- `~/.claude/rules/` (for modular user-level rules — see known issues below)

**Mechanism:**
All markdown files in `.claude/rules/` are automatically loaded into Claude Code's context at the same priority level as CLAUDE.md. This allows splitting CLAUDE.md into focused, topic-specific rule files.

**Directory structure example:**
```
.claude/
├── rules/
│   ├── code-style.md
│   ├── testing.md
│   ├── security.md
│   ├── frontend/
│   │   ├── react.md
│   │   └── styling.md
│   └── backend/
│       ├── api.md
│       └── database.md
├── CLAUDE.md
└── settings.json
```

**Path-scoped rules (within .claude/rules/):**

Individual rule files can have YAML frontmatter to scope them to specific file paths using glob patterns:

```yaml
---
paths:
  - "src/api/**/*.ts"
  - "src/api/**/*.js"
---

# API Development Rules
- All endpoints must validate input with Zod
- Return consistent error shapes: { error: string, code: number }
- Log all requests with correlation IDs
```

When Claude reads a file matching any glob pattern, that rule loads into context with high priority. When working on files that don't match, the rule is invisible.

**YAML syntax note (critical):**
- Always **quote glob patterns** as strings to avoid YAML parsing issues
- Correct: `paths: ["src/api/**/*.ts"]` or `paths: - "src/api/**/*.ts"`
- Incorrect: `paths: [src/api/**/*.ts]` or unquoted patterns
- Reserved characters in YAML (`*`, `{`, `}`) must be quoted to avoid silent failures

**Documented vs undocumented field names:**
- **Documented field:** `paths:` (per official Anthropic docs)
- **Undocumented but more reliable:** `globs:` (works in edge cases where `paths:` fails)
- As of early 2026, some configurations work better with `globs:` when `paths:` silently fails

**Rule priority hierarchy:**
- User-level rules (`~/.claude/rules/`) — lower priority
- Project rules (`.claude/rules/`) — higher priority (override user rules on conflict)
- CLAUDE.md files — same priority as `.claude/rules/` rules
- Nested subdirectory CLAUDE.md — highest priority (only when Claude is in that directory)

**Benefits:**
- Reduces context window usage by 60-70% by loading only relevant rules
- Scales better for large projects and monorepos
- Separates concerns: API rules load only for API work, migration rules only for migrations, etc.
- Avoids the "monolith problem": in a single massive CLAUDE.md, API patterns compete with React patterns even when working on database migrations

**Status:** Active, recommended, growing adoption. Official Anthropic documentation exists. Part of best practices since ~2025.

---

### 1.3 Nested CLAUDE.md in Subdirectories (Alternative Scoping)

**Where it's used:**
As an alternative to `.claude/rules/` for projects that prefer simpler structure or don't need fine-grained path matching.

**Mechanism:**
Create CLAUDE.md files in project subdirectories:
```
project/
├── CLAUDE.md               # Global rules
├── src/
│   ├── CLAUDE.md          # src/ -specific rules
│   ├── api/
│   │   └── CLAUDE.md      # src/api/ -specific rules
│   └── models/
│       └── CLAUDE.md      # src/models/ -specific rules
└── tests/
    └── CLAUDE.md          # tests/ -specific rules
```

**Behavior:**
- Only loaded when Claude reads/edits files in that subtree
- More specific (nested) files override more general (parent) files
- Content is merged in tree order: root `CLAUDE.md` → `src/CLAUDE.md` → `src/api/CLAUDE.md`
- Do not auto-reload after `/compact`; reload on next file access in that directory

**Use case:**
- Simpler than `.claude/rules/` when you don't need glob-based scoping
- Directory-aligned (structure matches code structure)
- Good for monorepos where each package/subdirectory has different conventions

**Known limitation:**
- Less flexible than `.claude/rules/` for cross-directory patterns (e.g., applying a rule to all `*.ts` files regardless of depth)

**Status:** Supported, but less commonly recommended than `.claude/rules/` for new projects.

---

## 2. Migration and Evolution

### 2.1 Historical Context

**Before 2025:**
- CLAUDE.md was the primary mechanism for rules
- No modular rule system; everything went into a single file
- Projects quickly grew massive CLAUDE.md files (400+ lines)
- All rules applied globally, causing context waste on irrelevant instructions

**The problem:**
The monolithic approach meant:
- High-priority API rules competed with React UI rules even on database changes
- Context window filled with instructions that didn't apply to the current task
- Instruction adherence dropped because Claude had to weigh too many competing high-priority instructions
- No way to scope rules to specific files or directories without nested CLAUDE.md

**Approx. 2024-2025:**
Anthropic introduced `.claude/rules/` directory support as a modular alternative, allowing teams to split instructions into focused files with optional path-based scoping.

### 2.2 What Changed

**Adoption model (not replacement):**
- CLAUDE.md remains canonical and required
- `.claude/rules/` is **optional, complementary**
- Teams migrating to `.claude/rules/` typically keep a smaller CLAUDE.md for global context and project overview

**Why the shift (community consensus from 2026 sources):**
1. **Context efficiency:** Load only relevant rules
2. **Scalability:** Easier to add new rules without bloating one file
3. **Maintainability:** Each rule file is independently editable and versioned
4. **Team workflows:** Frontend and backend teams can own their own rule files

### 2.3 Current Recommendation (as of June 2026)

**Official Anthropic stance** (per documentation):
- CLAUDE.md is foundational and required
- `.claude/rules/` is recommended for projects with more than 150-200 lines of rules
- Both can coexist in the same project

**Community best practice** (from 2026 Medium articles and GitHub):
- Start with a focused CLAUDE.md (80-120 lines for high-signal content)
- Use `.claude/rules/` for topic-specific rules that don't apply everywhere
- Migrate rules out of CLAUDE.md as the project grows:
  - **To `.claude/rules/`:** Path-scoped rules for specific file types or domains
  - **To documentation or skills:** Long procedures or workflows
  - **To AGENTS.md or other tools:** Rules that are project-wide but not Claude-specific
  - **Delete:** Obsolete, stale, or redundant rules

---

## 3. Path-Scoped Rules in Detail

### 3.1 Official Implementation

**Frontmatter format (Anthropic-documented):**
```yaml
---
paths:
  - "src/api/**/*.ts"
  - "src/api/**/*.js"
---
# Rule content here
```

**How it works:**
1. Rule file is stored in `.claude/rules/`
2. Frontmatter `paths:` field contains array of glob patterns
3. When Claude reads a file matching any pattern, the rule loads with high priority
4. When Claude works on files that don't match, the rule is invisible to Claude

**When rules load:**
- ✓ When Claude **reads** a file matching the glob pattern
- ✗ When Claude **creates/writes** a new file matching the pattern (does NOT load)
- ✗ When using `/compact` or reloading context (reload on next file access in matching directory)

### 3.2 Known Issues and Bugs (as of June 2026)

**Issue #1: Invalid YAML in documentation**
- Early documentation examples used unquoted glob patterns
- Glob patterns starting with `*` or `{` are YAML reserved characters
- **Fix:** Quote all glob patterns: `paths: ["src/api/**/*.ts"]`

**Issue #2: `paths:` field sometimes silently fails**
- In some configurations, the documented `paths:` field doesn't load rules despite matching globs
- Undocumented alternative `globs:` field works more reliably in edge cases
- **Workaround:** Try `globs:` if `paths:` isn't loading rules

**Issue #3: User-level rules (in ~/.claude/rules/) ignored**
- Rules in `~/.claude/rules/` with `paths:` frontmatter are loaded, but path filtering is ignored
- They load globally regardless of whether files match the specified paths
- **Status:** Known bug; project-level rules in `.claude/rules/` work correctly

**Issue #4: Path filtering ignored in git worktree context**
- When using git worktrees, path-scoped rules load from the worktree path but don't respect path filtering
- Rules always load even if working on non-matching files
- **Workaround:** Use project-level `.claude/rules/`, not user-level rules

**Issue #5: Rules don't load when Claude creates new files**
- Path-scoped rules only load on file **read**; they don't trigger on file **write**
- If you use the Write or Edit tool to create a file matching a path glob, the associated rules won't load
- **Impact:** Rules are available after the first read, but not during initial creation
- **Workaround:** Manually navigate into the directory or read a related file to trigger rule loading

**Issue #6: Skills with paths frontmatter undiscoverable**
- Similar to rules, skills with `paths:` frontmatter were introduced but don't load properly
- Makes path-scoped skills unreliable

---

## 4. Official vs. Community Patterns

### 4.1 Official Anthropic Guidance

**From code.claude.com/docs:**
- `.claude/rules/` directory is documented and officially supported as of ~v2.0.64 (2025)
- CLAUDE.md remains the canonical, required file
- Path-scoped rules via `paths:` frontmatter are documented
- Recommendation: Use `.claude/rules/` to keep individual rule files under 500 lines

**What's NOT in official docs (but widely used in community):**
- The `globs:` field (works but undocumented)
- Detailed migration strategies from CLAUDE.md to `.claude/rules/`
- Troubleshooting path-scoped rules

### 4.2 Community Patterns (2026)

**From Medium articles, GitHub repos, and community guides:**

**Pattern 1: Hybrid approach (most common)**
```
CLAUDE.md                    # 100-150 lines: global context, overview, key architecture
.claude/rules/
├── code-style.md           # No paths: global code conventions
├── testing.md              # No paths: global testing standards
├── security.md             # No paths: security checks (all code)
├── api/
│   └── endpoints.md        # paths: src/api/**/*.ts
├── frontend/
│   └── react.md            # paths: src/**/*.tsx
└── database/
    └── migrations.md       # paths: src/migrations/**/*.ts
```

**Pattern 2: Nested CLAUDE.md (alternative for simpler projects)**
```
CLAUDE.md                    # Global
src/CLAUDE.md               # src/ -specific
src/api/CLAUDE.md           # API-specific
tests/CLAUDE.md             # Test-specific
```

**Pattern 3: Monorepo structure**
```
CLAUDE.md                    # Project-wide context
.claude/rules/
├── shared/
│   ├── code-style.md       # All packages
│   └── testing.md
├── packages/
│   ├── api-rules.md        # paths: packages/api/**
│   └── web-rules.md        # paths: packages/web/**
```

**Real-world examples (GitHub):**
- [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) — Uses both CLAUDE.md and `.claude/rules/`
- [lifedever/claude-rules](https://github.com/lifedever/claude-rules) — Modular rules generator; supports auto-detection of tech stack
- [NikiforovAll/claude-code-rules](https://github.com/NikiforovAll/claude-code-rules) — Best practices and pattern examples
- [FlorianBruniaux/claude-code-ultimate-guide](https://github.com/FlorianBruniaux/claude-code-ultimate-guide) — Production templates and case studies

---

## 5. Path-Scoped Rules Detailed Examples

### 5.1 Basic Example

**File: `.claude/rules/api.md`**
```yaml
---
paths:
  - "src/api/**/*.ts"
  - "src/api/**/*.js"
---

# API Development Rules

## Input Validation
- All route handlers must validate incoming data with Zod
- Reject requests with 400 Bad Request on validation failure
- Include detailed error messages in validation errors

## Response Format
- All responses must follow this shape:
  ```json
  {
    "success": boolean,
    "data": any,
    "error": string | null,
    "code": string | null
  }
  ```

## Logging
- Log all incoming requests with correlation IDs
- Include request method, path, status code, response time
- Use structured logging with consistent field names

## Error Handling
- Catch all exceptions at handler level
- Return 500 Internal Server Error with sanitized message
- Log full error stack trace to internal logging only
```

### 5.2 Glob Pattern Examples

**Pattern matching reference:**
```yaml
paths:
  - "src/api/**/*.ts"        # All .ts files under src/api/ recursively
  - "src/**/*.tsx"           # All .tsx files under src/ recursively
  - "tests/**/*.test.ts"     # All test files
  - "src/models/User.*"      # User.ts, User.js, User.tsx (all extensions)
  - "migrations/**"          # All files in migrations directory
  - "*.md"                   # Markdown files in root
  - "src/{api,services}/**"  # Multiple paths (API or services)
```

### 5.3 Multi-Rule Scoping

**File: `.claude/rules/frontend/react.md`**
```yaml
---
paths:
  - "src/**/*.tsx"
  - "src/**/*.jsx"
---

# React Component Rules

## Component Structure
- Functional components only (no class components)
- Use React hooks for all state management
- Separate logic into custom hooks when >100 lines

## Styling
- Use Tailwind CSS for styling
- No inline styles or CSS modules
- No prop-drilling; use context for global state

## Testing
- Unit tests for all custom hooks
- Component tests for user interactions
- Snapshot tests only for trivial components
```

**File: `.claude/rules/database/migrations.md`**
```yaml
---
paths:
  - "src/migrations/**/*.ts"
  - "db/migrations/**/*.ts"
---

# Database Migration Rules

## Safety
- Never drop columns without a 2-week deprecation period
- Always include a down() function (reversible migrations)
- Test migrations on a copy of production data first
- Run migrations in a transaction when possible

## Naming
- Use timestamps: 20260611_add_user_email_index.ts
- Describe the change clearly in the filename
```

---

## 6. Scope Resolution and Loading Order

### 6.1 Loading Hierarchy (Specificity)

When Claude Code starts, rules are loaded in this order (later overrides earlier):

1. **Global user rules** (`~/.claude/rules/`)
2. **Global user CLAUDE.md** (`~/.claude/CLAUDE.md`)
3. **Project root rules** (`.claude/rules/`)
4. **Project CLAUDE.md** (`CLAUDE.md`)
5. **Nested CLAUDE.md files** (as Claude accesses directories with matching rules)
6. **Path-scoped rules** (as Claude reads files matching glob patterns)

### 6.2 Path-Scoped Rule Loading Triggers

**Rules load when:**
- ✓ Claude reads a file matching the `paths:` glob pattern
- ✓ Claude opens/views a file matching the glob
- ✓ You navigate into a directory containing matching files

**Rules do NOT load when:**
- ✗ Claude creates a new file (Write, Edit tools) at a matching path
- ✗ Using `/compact` to reset context
- ✗ In user-level rules with path filtering (known bug)
- ✗ In git worktree context (path filtering ignored, known bug)

**Workaround for the "new file" issue:**
If you're writing a new file that should have specific rules, explicitly read a related file in that directory first to trigger rule loading, or run a command that accesses files in that directory.

---

## 7. Best Practices Summary (2026)

### 7.1 When to Use Each Approach

**Use CLAUDE.md alone if:**
- Project has <150 lines of rules
- Rules apply globally (simple project, consistent patterns)
- You prefer simplicity over modularity

**Use CLAUDE.md + .claude/rules/ if:**
- Project has >200 lines of rules
- Different parts of codebase have distinct conventions (API vs UI, frontend vs backend)
- You want to reduce context waste on irrelevant rules

**Use nested CLAUDE.md if:**
- Monorepo with independent packages/subdirectories
- Directory structure mirrors rule scope (API rules in src/api/, UI in src/ui/)
- Simpler than managing `.claude/rules/` with globs

**Avoid at scale:**
- Putting all rules in a single 500+ line CLAUDE.md
- Deeply nested CLAUDE.md (>3 levels deep)
- Overusing path-scoped rules on every small variation (diminishing returns)

### 7.2 YAML Syntax Tips

**Always quote glob patterns:**
```yaml
# ✓ Correct
paths:
  - "src/**/*.ts"
  - "src/api/**/*.js"

# ✗ Wrong (will silently fail or parse incorrectly)
paths:
  - src/**/*.ts
  - src/api/**/*.js
```

**Use globs as fallback if paths doesn't work:**
```yaml
---
globs:
  - "src/api/**/*.ts"
---
```

**YAML comment syntax in frontmatter:**
```yaml
---
# Comments are NOT allowed in frontmatter itself
# Put them below the closing ---
paths: ["src/api/**/*.ts"]
---

# Comments go here in the markdown body
```

### 7.3 File Organization Checklist

- [ ] CLAUDE.md is <200 lines, focused on high-value content
- [ ] Each `.claude/rules/` file is <500 lines
- [ ] Glob patterns are quoted in YAML frontmatter
- [ ] Rules are grouped logically (code-style.md, testing.md, not mixed)
- [ ] Path-scoped rules don't overlap unnecessarily (one rule per domain)
- [ ] Obsolete rules are deleted regularly (not just commented out)
- [ ] Team agrees on structure (consistent across projects)

---

## 8. Known Limitations and Workarounds

| Issue | Workaround |
|-------|-----------|
| Path-scoped rules don't load on new file creation | Read a related file first to trigger loading |
| User-level path rules ignored | Use project-level `.claude/rules/` instead |
| Path filtering broken in git worktree | Use project-level rules, not user-level |
| `paths:` field silently fails sometimes | Try undocumented `globs:` field |
| Rules don't auto-reload after `/compact` | Reopen a file in that directory |
| Unquoted glob patterns fail silently | Always quote patterns in YAML |

---

## 9. Sources and References

**Official Documentation:**
- [Claude Code: Explore the .claude directory](https://code.claude.com/docs/en/claude-directory)
- [Claude Code: How Claude remembers your project](https://code.claude.com/docs/en/memory)
- [Claude Code: Settings documentation](https://code.claude.com/docs/en/settings)

**Key Community Resources (2026):**
- [The Complete Guide to CLAUDE.md (Bijit Ghosh, May 2026)](https://medium.com/@bijit211987/the-complete-guide-to-claude-md-memory-rules-loading-and-cross-tool-compression-97cc12ed037b)
- [How Claude Code rules actually work (Jose Parro Ogarcia)](https://joseparreogarcia.substack.com/p/how-claude-code-rules-actually-work)
- [Your CLAUDE.md Is Doing Too Much (Frontend Master, Apr 2026)](https://rahuulmiishra.medium.com/your-claude-md-is-doing-too-much-heres-how-to-fix-it-2cc495ed3599)
- [Claude Code Rules: Stop Stuffing Everything Into One CLAUDE.md (Rick Hightower)](https://medium.com/@richardhightower/claude-code-rules-stop-stuffing-everything-into-one-claude-md-0b3732bca433)
- [Steal These 10 Claude Code Rules (Mikhail Petrusheuski, Apr 2026)](https://medium.com/@mikhail.petrusheuski/steal-these-10-claude-code-rules-that-keep-net-changes-small-safe-and-reviewable-8a85ba7bdfd7)

**GitHub Issues and Examples:**
- [Path-scoped rules not automatically loading (#16853)](https://github.com/anthropics/claude-code/issues/16853)
- [User-level rules path filtering ignored (#21858)](https://github.com/anthropics/claude-code/issues/21858)
- [Documentation frontmatter format incorrect (#17204)](https://github.com/anthropics/claude-code/issues/17204)
- [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) — Real example repo
- [lifedever/claude-rules](https://github.com/lifedever/claude-rules) — Modular rules generator
- [FlorianBruniaux/claude-code-ultimate-guide](https://github.com/FlorianBruniaux/claude-code-ultimate-guide) — Production templates

---

## 10. Changelog (Historical Evolution)

| Version | Change | Impact |
|---------|--------|--------|
| ~v2.0.64 (2025) | Introduced `.claude/rules/` directory support | Enabled modular rules |
| ~v2.0.75 (early 2026) | Added `paths:` frontmatter for rule scoping | Enabled path-specific rules |
| v2.0.80+ (mid-2026) | Fixed various path scoping bugs; stabilized feature | More reliable path-scoped rules |
| Current (Jun 2026) | Ongoing bug fixes for edge cases (worktrees, user-level rules) | Known issues documented above |

---

## Key Takeaways

1. **CLAUDE.md + .claude/rules/ is the standard approach** as of June 2026
2. **Both CLAUDE.md and .claude/rules/ coexist** — one hasn't replaced the other
3. **Path-scoped rules work via YAML `paths:` frontmatter** — but quote your glob patterns
4. **Several known bugs exist** — particularly with user-level path rules, git worktrees, and new file creation
5. **Community adoption is strong** — multiple template repos and best-practice guides available
6. **Migration from monolithic to modular** is recommended but optional — start with CLAUDE.md, add `.claude/rules/` when it grows >200 lines
