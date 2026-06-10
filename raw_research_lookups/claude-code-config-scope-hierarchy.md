---
title: Claude Code Configuration Scope Hierarchy
date_captured: 2026-06-09
source: general-purpose / haiku / bsearch
status: synthesized
relevant_outline_sections: ["1.4 Plugins & Architecture"]
---

# Claude Code Configuration Scope Hierarchy

## Overview

Claude Code implements a **four-tier configuration scope hierarchy** that determines where settings apply, how they cascade, and their precedence when conflicts occur. The system balances centralized organizational control with individual developer customization through a strict precedence model where higher-priority scopes override lower ones.

## Configuration Scope Tiers

### 1. Managed Settings (Highest Priority)

**Scope**: Organization-wide, server or device-level deployment
**Who it affects**: All users on a machine
**Shared with team**: Yes (deployed by IT)

Managed settings are organization-controlled configuration policies that take precedence over all other configuration sources. They cannot be overridden by user, project, or local settings, and they enforce organizational policies across all Claude Code users.

**Delivery Methods**:
- Claude admin console (Team/Enterprise plans)
- Mobile device management (MDM) systems
- Managed settings file on disk (`managed-settings.json`)
- Registry/plist for OS-level policies

**Key Characteristics**:
- Server-managed settings refresh hourly during active sessions
- Can be delivered without endpoint infrastructure (via file or OS)
- Require Claude for Teams or Enterprise plan for full admin console features
- Invalid entries in managed settings strip only that entry; other valid policies remain enforced
- Invalid entries in user/project/local files reject the entire file

### 2. Command Line Arguments

**Scope**: Single session temporary override
**Duration**: Lasts only for that invocation
**Override capability**: Can override user, project, and local settings but not managed settings

Command line flags like `--model`, `--allowedTools`, and `--disallowedTools` apply to a single session and take precedence over all configuration files except managed settings.

### 3. Local Settings (Project-Specific, User-Only)

**Location**: `.claude/settings.local.json` (in project root)
**Who it affects**: Only you, only in this repository
**Shared with team**: No (automatically gitignored)

Local project settings are personal overrides within a specific project. They override both project and user settings for the same keys.

**Characteristics**:
- Claude Code automatically configures `.gitignore` to exclude this file
- Ideal for personal experimentation and machine-specific settings
- Best for API keys, authentication tokens, and experimental configurations
- Also used for per-project MCP server configuration that overrides shared project config
- Takes effect immediately on file save (brief stability delay)

### 4. Project Settings

**Location**: `.claude/settings.json` (in project root, checked into source control)
**Who it affects**: All team members who clone the repository
**Shared with team**: Yes (version-controlled)

Project-scoped settings are team-shared configurations that apply to everyone working on the project. They override user settings but can be overridden by local settings.

**Characteristics**:
- Team-accessible and auditable through git history
- Ideal for team standards, shared tool permissions, and standardized MCP servers
- Also includes `.claude/agents/`, `.claude/skills/`, `.claude/rules/`, and `CLAUDE.md`
- Requires approval for project-scoped MCP servers (one-time per project)

### 5. User Settings (Lowest Priority for Non-Merged Settings)

**Location**: `~/.claude/settings.json` (in home directory)
**Who it affects**: You, across all projects
**Shared with team**: No

User settings apply globally across every Claude Code session. They are overridden by project, local, and managed settings when those scopes define the same keys.

**Characteristics**:
- Personal preferences that carry across all projects
- Ideal for personal tools, API keys, and universal preferences
- Persistent across projects and sessions
- Can be combined with project settings

## Settings Precedence Order

The complete precedence hierarchy, from highest to lowest priority:

1. **Managed settings** — organizational policies (cannot be overridden)
2. **Command line arguments** — temporary session overrides (`--model`, `--allowedTools`, etc.)
3. **Local project settings** — `.claude/settings.local.json`
4. **Project settings** — `.claude/settings.json`
5. **User settings** — `~/.claude/settings.json`

**Example cascade**: If `spinnerTipsEnabled` is set to `true` in user settings and `false` in project settings, the project value applies because it has higher priority.

## File Locations and Structure

### Primary Configuration Files

| Feature | User | Project | Local | Managed |
|---------|------|---------|-------|---------|
| **Settings** | `~/.claude/settings.json` | `.claude/settings.json` | `.claude/settings.local.json` | `managed-settings.json` |
| **MCP servers** | `~/.claude.json` (global state) | `.mcp.json` (repo root) | Defined in `~/.claude.json` (per-project) | `managed-mcp.json` |
| **Skills** | `~/.claude/skills/` | `.claude/skills/` | N/A | Via plugins |
| **Agents** | `~/.claude/agents/` | `.claude/agents/` | N/A | Via plugins |
| **Rules** | `~/.claude/rules/` | `.claude/rules/` | `.claude/rules.local/` | Via plugins |
| **Global instructions** | `~/.claude/CLAUDE.md` | `CLAUDE.md` or `.claude/CLAUDE.md` | `.claude/CLAUDE.local.md` | N/A |

### Secondary Files

**`~/.claude.json`** — Contains:
- OAuth session and authentication tokens
- MCP server configurations (user and local scopes)
- Per-project state (allowed tools, trust settings)
- UI preferences and toggles
- Application-level caches

**Note**: `~/.claude.json` is for app state and UI configuration, NOT for permissions, hooks, or environment variables. Use `~/.claude/settings.json` for those instead.

### Directory Structure

```
~/
  .claude/
    settings.json          # User global settings
    settings.local.json    # User machine-specific (if needed)
    CLAUDE.md              # User global instructions
    skills/
      skillname/
        SKILL.md
    agents/
    rules/
    mcp_servers.json       # Alternative MCP location (for user scope)

project-root/
  .claude/
    settings.json          # Team shared settings
    settings.local.json    # Personal project overrides (gitignored)
    CLAUDE.md              # Team instructions
    CLAUDE.local.md        # Personal team instructions (gitignored)
    skills/
      skillname/
        SKILL.md
    agents/
    rules/
  .mcp.json                # Project MCP configuration (team shared)
```

## Settings Cascade Rules

### Standard Settings Behavior

Most settings follow **override semantics**: the highest-priority scope that defines a value completely replaces lower-priority values. There is no merging of scalar values across scopes.

**Example**: If user settings set `defaultMode: "plan"` and project settings set `defaultMode: "auto"`, project settings win completely — user's `"plan"` value is ignored.

### Permission Rules Behavior (Special Case)

Permission rules (in `permissions.allow`, `permissions.ask`, `permissions.deny`) follow **merge semantics** instead of override semantics. Array-valued settings are **concatenated and deduplicated** across all scopes rather than replaced.

**How permission array merging works**:
1. Collect all permission rules from managed → command line → local → project → user
2. Concatenate all arrays (allow, ask, deny separately)
3. Deduplicate (same rule listed twice counts once)
4. Apply evaluation order: deny first, then ask, then allow

**Example**:
- User settings: `"permissions": { "allow": ["Bash(git status)", "Bash(npm install)"] }`
- Project settings: `"permissions": { "allow": ["Bash(npm run build)"] }`
- Effective result: All three Bash rules apply (merged array)

### Permission Rule Precedence Within a Scope

Within a single scope, permission rules are evaluated in strict order regardless of how they're written or their specificity:

1. **Deny rules** — Checked first. If a deny rule matches, the call is blocked.
2. **Ask rules** — Checked second. If an ask rule matches, user is prompted (even if an allow rule also matches).
3. **Allow rules** — Checked third. If an allow rule matches and no deny/ask rule matched, call proceeds.

**Critical rule**: **A deny rule from any scope cannot be overridden by allow or ask rules at any priority level.** For example, a managed deny rule blocks access even if project settings allow it.

**Example**:
- Managed settings: `"permissions": { "deny": ["Bash(rm *)"] }`
- Project settings: `"permissions": { "allow": ["Bash(rm *)"] }`
- Result: rm is blocked (managed deny beats project allow)

### Environment Variables and Model Selection

Environment variables defined in settings files or shell are merged with other configuration:
- Shell-level environment variables **override** settings file values
- Variables in `env` object in `~/.claude/settings.json` apply globally
- Variables in settings files take effect at startup; changes require restart
- `--model` and `/model` override `ANTHROPIC_MODEL` environment variable

## Real-Time Updates and Restart Requirements

### Settings That Reload Without Restart

Most settings take effect immediately when files are modified (after a brief file-stability delay):
- `spinnerTipsEnabled`
- `theme`
- `language`
- `verbose` logging settings
- `permissions`
- `hooks`
- All MCP server configurations
- `defaultMode` (permission mode)

You can verify real-time changes by running `/hooks`, `/mcp`, or `/permissions` commands to see updated configurations.

### Settings That Require Restart

A few settings apply only when Claude Code starts:
- `model` — Default model for the session
- `outputStyle` — Output formatting preferences

To apply changes to these, restart your Claude Code session.

## MCP Server Configuration Precedence

MCP (Model Context Protocol) servers follow their own scope hierarchy distinct from settings:

**MCP Server Scope Priority**:
1. **Local scope** — `~/.claude.json` (highest, overrides project)
2. **Project scope** — `.mcp.json` in repo root
3. **User scope** — `~/.claude.json` or `~/.claude/mcp_servers.json`
4. **Plugin-provided servers**
5. **claude.ai connectors** (lowest, can be suppressed by managed settings)

When the same server is defined in multiple scopes:
- Claude Code connects to it once using the definition from the highest-priority scope
- Fields are **not merged** across scopes; the entire server entry from the highest-priority scope is used
- Project-scoped servers in `.mcp.json` require a one-time approval (dismissed approval can be re-triggered via `/mcp`)

**Example**:
- Project `.mcp.json` defines Sentry server with shared config
- Your `~/.claude.json` defines same server with personal auth token
- Result: Local definition takes precedence; Claude uses your auth token, not the project one

## Hooks Configuration Scoping

Hooks are stored in the `"hooks"` key within settings files and follow the standard scope hierarchy:

**Hook locations**:
- Global hooks: `~/.claude/settings.json` (hooks key)
- Project hooks: `.claude/settings.json` (hooks key)
- Per-directory hooks: `.claude/settings.json` in subdirectories (loaded on-demand when files in that directory are accessed)

**Characteristics**:
- Hooks from all applicable scopes are registered for the session
- Hook definitions from higher-priority scopes override definitions from lower-priority scopes (standard override semantics, not merge)
- Managed settings can enforce hooks and block user/project hooks via `allowManagedHooksOnly`

**Note**: Hooks must be defined in `settings.json` under the `"hooks"` key. There is no standalone hooks file.

## Debugging and Inspecting Configuration

### Diagnostic Commands

Claude Code provides built-in commands to inspect what configuration actually loaded:

**`/context`** — Shows everything in the context window
- Displays system prompt, memory files, skills, MCP tools, and conversation history
- Broken down by category so you can see if your files loaded

**`/memory`** — Shows loaded memory files
- Lists which `CLAUDE.md` and rules files are active
- Shows auto-memory entries

**`/status`** — Shows active configuration sources
- Indicates which settings scopes are in effect
- Shows whether managed settings are deployed
- Lists command line overrides

**`/doctor`** — Validates configuration and installation
- Runs ~20 diagnostic checks in a few seconds
- Validates JSON syntax in all settings files
- Checks MCP server configurations
- Verifies installation type and version
- Color-coded output: green (pass), yellow (warning), red (fail)
- Press 'f' during output to have Claude fix reported issues

**`/config` or `/settings`** — Interactive configuration panel
- Visual panel for common settings
- Navigate with arrow keys
- Changes take effect immediately
- Equivalent commands (both do the same thing)

**`/hooks`** — Lists active hook configurations
- Shows every hook registered for current session
- Grouped by event type
- Indicates which settings file each hook comes from

**`/mcp`** — Shows MCP server status
- Lists every configured server
- Connection status for each
- Approval status for project-scoped servers
- Tool count and availability

**`/permissions`** — Shows resolved permission rules
- Lists all allow, ask, and deny rules currently in effect
- Indicates which settings file each rule comes from
- Shows the effective precedence after all scopes merge

### Safe Mode Debugging

Start a session with `claude --safe-mode` to disable all customizations:
- CLAUDE.md files are not loaded
- Skills, plugins, hooks, MCP servers are disabled
- Custom commands and agents are unavailable
- Built-in tools, authentication, permissions still work normally
- Managed settings still partially apply (policy hooks, etc.)

**Use when**: A feature doesn't work as expected and you need to isolate whether it's caused by your configuration.

### Clean Configuration Testing

To test with no user or project configuration at all:

```bash
cd /tmp && CLAUDE_CONFIG_DIR=/tmp/claude-clean claude
```

This launches a session that:
- Loads no user settings from `~/.claude`
- Loads no project `.claude` folder or `.mcp.json`
- Still respects managed settings if deployed by organization
- Requires authentication again on Linux/Windows (credentials stored in config dir)
- On macOS, keychain credentials carry over

Use to identify whether an issue originates in your actual configuration.

## Configuration Validation and Backups

### Automatic Backup System

Claude Code automatically creates timestamped backups of configuration files:
- **Backup strategy**: Keeps the five most recent backups per file
- **Files backed up**: `settings.json`, `.claude.json`, and other core config files
- **Backup location**: Currently in home directory root (e.g., `.claude.json.backup.1771256537816`)
- **Purpose**: Allows recovery to previous working configuration if an update breaks your setup

**Note**: There's an open feature request to move backups into `~/.claude/` directory to reduce home directory clutter.

### Configuration Validation

Run `/doctor` to validate all configuration files:
- Checks JSON syntax in all settings files
- Validates schema against expected keys and types
- Reports invalid entries with clear error messages
- Highlights MCP configuration errors (missing commas, wrong paths, nonexistent commands)
- Suggests fixes for common issues

**Invalid file behavior**:
- **Managed settings**: Invalid entries strip only that entry; valid entries remain enforced
- **User/project/local settings**: Entire file is rejected if invalid (fail-closed for safety)

## Best Practices and Patterns

### Organizing Settings Across Scopes

**User scope (`~/.claude/settings.json`)** — Use for:
- Personal preferences (theme, spinner tips, verbose logging)
- Personal API keys and authentication
- User-specific MCP servers you use across all projects
- Global environment variables
- User-global skills and agents

**Project scope (`.claude/settings.json`)** — Use for:
- Team-standard permission rules (what Claude can and can't do)
- Shared MCP servers the team uses
- Project-specific hooks for build pipelines, testing, linting
- Team standards for file access, network access
- Shared skills, agents, and rules
- Project-specific instructions in `CLAUDE.md`

**Local scope (`.claude/settings.local.json`)** — Use for:
- Personal project overrides (testing different permissions)
- Machine-specific settings
- Development-only MCP servers
- Temporary permission adjustments
- Private keys or local credentials

**Managed scope** — Reserved for:
- Organization-wide security policies
- Compliance requirements
- Enforced permissions across all developers
- Standardized MCP servers
- Centrally-managed hooks for audit/logging

### Permission Configuration Patterns

**Pattern 1: Team baseline + personal overrides**
```json
// .claude/settings.json (team shared)
{
  "permissions": {
    "deny": ["PowerShell", "sudo"],
    "allow": ["Bash(git *)", "Bash(npm *)"]
  }
}

// .claude/settings.local.json (personal, gitignored)
{
  "permissions": {
    "allow": ["Bash(make build)"]
  }
}
```
Result: Git and npm allowed for everyone; make build allowed only for you.

**Pattern 2: Deny rules cannot be overridden**
```json
// Managed settings (organization)
{
  "permissions": {
    "deny": ["Bash(rm *)"]
  }
}

// Project settings (team tries to allow it)
{
  "permissions": {
    "allow": ["Bash(rm *.)"]  // Will NOT override managed deny
  }
}
```
Result: rm is blocked organization-wide, regardless of project settings.

**Pattern 3: Array merging with permission rules**
```json
// User settings
{
  "permissions": {
    "allow": ["Bash(git *)"]
  }
}

// Project settings
{
  "permissions": {
    "allow": ["Bash(npm *)"]
  }
}
```
Result: Both rules apply (arrays merge). Claude can run git and npm commands.

### MCP Server Scope Pattern

**Pattern: Shared config with personal credentials**
```json
// .mcp.json (project root, shared with team)
{
  "mcpServers": {
    "database": {
      "command": "python",
      "args": ["/path/to/db-mcp.py"],
      "env": {
        "DB_HOST": "production.example.com"
      }
    }
  }
}

// ~/.claude.json (personal, not shared)
{
  "mcpServers": {
    "database": {
      "env": {
        "DB_PASSWORD": "my-secret-token"  // Overrides shared config
      }
    }
  }
}
```
Result: Team shares server definition; you override with personal credentials. Server name stays consistent, secrets stay private.

### Hooks Configuration Pattern

**Pattern: PreToolUse hook for permission enforcement**
```json
// .claude/settings.json (project)
{
  "hooks": {
    "PreToolUse": {
      "matcher": "Bash",
      "command": "bash",
      "args": ["/scripts/validate-bash-command.sh"]
    }
  }
}
```
Result: Every Bash command is validated by your script before running. Hook decisions don't bypass explicit deny rules but can add extra guardrails.

## Common Configuration Issues and Solutions

### Issue: Setting seems to be ignored

**Cause**: Another scope is overriding it
**Solution**: Run `/status` to see active settings sources, then `/doctor` to check for conflicts

### Issue: Permission rule doesn't block expected commands

**Cause**: Deny rule is incorrectly specified or lower-priority scope is allowing it
**Solutions**:
- Run `/permissions` to see resolved rules and their sources
- Check rule syntax: `Bash(rm *)` (not `bash`, not `Bash(rm *.)`)
- Verify deny rules are in managed or higher-priority scope
- Check for compound commands: `Bash(safe-cmd *)` doesn't cover `safe-cmd && other-cmd`

### Issue: MCP server defined in `.mcp.json` doesn't appear

**Cause**: Multiple possible causes
**Solutions**:
- Check `/mcp` to see if server is listed
- If listed but not approved: Run `/mcp` and approve the server (one-time per project)
- If failed to start: Check for relative paths (use absolute paths instead)
- If connected but zero tools: Run `claude --debug mcp` to see server stderr

### Issue: Hook never fires

**Cause**: Matcher is misconfigured
**Solutions**:
- Run `/hooks` to see if your hook appears in the list
- Check matcher syntax: must be single string `"Edit|Write"`, not array `["Edit", "Write"]`
- Check tool name capitalization: `Bash` not `bash`
- Verify hook is in `"hooks"` key of `settings.json`, not a standalone file

### Issue: Changes to settings don't take effect

**Cause**: Setting requires restart or syntax error in file
**Solutions**:
- For `model` and `outputStyle`: restart Claude Code
- For other settings: wait a few seconds (file stability delay), then run `/status` or relevant command to refresh
- Run `/doctor` to check for JSON syntax errors

### Issue: Project-scoped server not connecting

**Cause**: Server definition location is wrong
**Solutions**:
- Move server config from `.claude/settings.json` to `.mcp.json` (repo root)
- Project-scoped MCP config goes at repository root as `.mcp.json`, not inside `.claude/`
- After moving, run `/mcp` and approve the server if needed

## Managed Settings Reference

For organizations deploying managed settings, these settings **cannot be overridden** by user, project, or local configurations:

**Key managed-only settings**:
- `allowManagedHooksOnly` — Block user/project hooks
- `allowManagedMcpServersOnly` — Enforce specific MCP servers
- `allowManagedPermissionRulesOnly` — Prevent custom permission rules
- `allowManagedReadPathsOnly` — Enforce file access restrictions
- `strictPluginOnlyCustomization` — Block skills/agents/hooks unless from plugins
- `disableBypassPermissionsMode` — Prevent auto-approve mode
- `disableAutoMode` — Prevent auto mode usage
- `channelsEnabled` — Enable/disable channels
- `blockedMarketplaces` — Blocklist plugin sources

## Configuration Examples and Starter Templates

The official Claude Code repository includes starter settings configurations at:
https://github.com/anthropics/claude-code/tree/main/examples/settings

These include configurations for common scenarios:
- Solo development (no team restrictions)
- Team collaboration (shared standards)
- Enterprise deployment (managed policies)
- Secure/restricted environments
- Development-only configurations

Use these as starting points and customize for your needs.

## Related Resources

**Official Documentation**:
- [Claude Code Settings](https://code.claude.com/docs/en/settings)
- [Debug your configuration](https://code.claude.com/docs/en/debug-your-config)
- [Configure permissions](https://code.claude.com/docs/en/permissions)
- [MCP Configuration](https://code.claude.com/docs/en/mcp)
- [Hooks Guide](https://code.claude.com/docs/en/hooks-guide)
- [Environment Variables](https://code.claude.com/docs/en/env-vars)
- [Admin Setup](https://code.claude.com/docs/en/admin-setup)

**Blog Resources**:
- [Claude Code Settings Reference (Complete Config Guide)](https://claudefa.st/blog/guide/settings-reference)
- [Where Is Claude Code settings.json? 5 Config Files, 1 Priority Rule](https://blog.vincentqiao.com/en/posts/claude-code-settings-intro/)
- [Claude Code /doctor: Fix Setup Issues in 30 Seconds](https://blog.vincentqiao.com/en/posts/claude-code-doctor/)
- [Claude Code Permissions (2026): Allow Lists, Deny Rules, and Sandboxing Explained](https://www.claudedirectory.org/blog/claude-code-permissions-guide)
- [Lock Down Claude Code With 5 Permission Patterns](https://dev.to/klement_gunndu/lock-down-claude-code-with-5-permission-patterns-4gcn)
- [Claude Code MCP Servers: How to Connect, Configure, and Use Them](https://www.builder.io/blog/claude-code-mcp-servers)

## Key Takeaways

1. **Four-tier hierarchy**: Managed > command line > local > project > user
2. **Override semantics**: Most settings are replaced, not merged, at higher-priority scopes
3. **Permission array merging**: Permission rules (allow, ask, deny) concatenate and deduplicate across scopes
4. **Deny rule precedence**: Deny rules from any scope cannot be overridden by allow/ask rules at any priority level
5. **Real-time updates**: Most settings reload without restart; only `model` and `outputStyle` require restart
6. **Diagnostic tools**: `/status`, `/doctor`, `/permissions`, `/mcp`, `/hooks` show what actually loaded
7. **Scope usage patterns**: Use managed for org policy, project for team standards, local for personal overrides, user for global preferences
8. **MCP servers**: Local scope overrides project, which overrides user; fields don't merge, entire server entry is used
9. **Backup system**: Five automatic timestamped backups prevent loss from accidental changes
10. **Validation**: Run `/doctor` to catch JSON syntax errors and schema violations; invalid settings files fail safely
