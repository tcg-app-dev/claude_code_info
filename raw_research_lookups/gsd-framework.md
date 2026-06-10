---
title: GSD Framework for AI Coding Workflows
date_captured: 2026-06-09
source: general-purpose / haiku / bsearch
status: synthesized
relevant_outline_sections: ["2.3 GSD Framework", "2.1 Framework Philosophy", "2.5 Framework Integration"]
---

# GSD Framework for AI Coding Workflows: Comprehensive Research

## Executive Summary

GSD (Get Shit Done) is a spec-driven development framework and context engineering system designed to make AI-assisted coding reliable and predictable at scale. It addresses the fundamental problem that context rot—the progressive degradation of AI output quality as context windows fill with accumulated conversation—silently degrades project quality. By structuring work into discrete phases with fresh context windows and persistent state management, GSD enables autonomous coding agents to produce consistent, high-quality output across large projects.

## What GSD Means in AI/Agent Coding Contexts

GSD stands for "Get Shit Done" and represents a philosophy and practical system for working with autonomous coding agents. At its core, GSD is built around a single foundational idea: **specs are prompts**. When working with an AI coding agent, the quality of your specification directly determines the quality of the output. A vague spec produces vague code; a precise spec produces precise code.

GSD is not just a naming convention or informal workflow—it is a rigorous, spec-driven development methodology that treats AI agents as reliable tools when given proper structure, context, and verification mechanisms. The framework is lightweight but powerful, consisting of meta-prompting, context engineering, and persistent state management patterns that allow AI agents to maintain quality and consistency across extended development sessions.

The framework is trusted by engineers at Amazon, Google, and Shopify, with active implementations supporting 14+ coding agents: Claude Code, Cursor, Windsurf, Copilot, Gemini CLI, Cline, Augment, and others. This broad tool support indicates that GSD's principles are agent-agnostic and translatable across different AI coding platforms.

## Core Premises and How GSD Structures Autonomous Execution

### The Context Rot Problem

The core problem GSD solves is **context rot**: as an AI agent's context window fills with accumulated conversation history, research notes, and previous iterations, output quality progressively degrades. This happens well before token limits are hit:

- At 0-30% context utilization: peak quality output
- At 50%+ utilization: agents begin rushing and cutting corners
- At 70%+ utilization: hallucinations increase, requirements are forgotten, and code quality drops sharply

This degradation is not a token limit problem—it's a quality problem. An agent's reasoning becomes less precise as it processes more accumulated context, leading to subtle bugs, architectural inconsistencies, and logic errors that are difficult to catch until late-stage testing.

### Four-Phase Workflow Architecture

GSD structures work into four distinct, sequential phases, each with its own purpose, fresh context, and clean objective:

1. **Discuss Phase** (`/gsd:discuss-phase`): Clarify how features should work before any planning or research begins. This phase identifies gray areas in visual presentation, behavior, interactions, UX preferences (for frontend work), and API/CLI response formats, error handling patterns, and edge cases (for backend work).

2. **Plan Phase** (`/gsd:plan-phase`): Coordinate specialized agents (researcher, planner, plan checker) to create detailed, atomic implementation plans. The research agent investigates the domain, studies your tech stack, examines similar features in the ecosystem, and identifies architecture patterns and common pitfalls. The planner then creates 2-3 atomic, executable tasks per phase.

3. **Execute Phase** (`/gsd:execute-phase`): Run each plan in a completely fresh Claude Code session. Each executor agent receives a clean 200,000-token context window with zero accumulated conversation history. Plans run in parallel waves where possible, sequentially where dependencies exist. Each completed task gets its own atomic git commit.

4. **Verify Phase** (`/gsd:verify-work`): Answer the single question: does the built application match the plan? Verify that measurable success criteria are met, run automated verification checks, and if manual validation is needed (payment flows, UI smoke tests), pause and ask for confirmation before marking complete.

### Fresh Context Architecture

The most innovative aspect of GSD is its **thin orchestrator pattern with fresh subagent contexts**:

- A lightweight orchestrator session coordinates work but never touches source files directly
- Each discrete task (research, planning, execution, verification) spawns a specialized subagent with a completely fresh 200,000-token context window
- The orchestrator's context grows slowly and predictably because it only collects results, updates shared state, and routes to the next step
- Task 50 has the same quality as Task 1—no accumulated degradation

This architecture directly solves context rot by resetting the quality baseline for each major task.

### Persistent State Management

All GSD state persists in the file system within a `.planning/` directory, surviving context resets and enabling cross-session continuity:

- **STATE.md**: The spine of the system. Records current position (which phase, which plans are complete), active decisions and blockers, and progress metrics. Always human-readable and version-controlled.

- **CONTEXT.md**: Feeds directly into research and planning steps. Researchers read it to know what patterns to investigate; planners read it to know what decisions are locked.

- **Config files and project definition**: Project settings, tech stack preferences, architectural decisions, requirements, and roadmap are stored as structured Markdown with YAML frontmatter.

- **Atomic git commits**: Each completed task gets its own commit, creating an audit trail of what was built, when, and why.

State persistence means that if you interrupt a long-running phase, you can resume from exactly where you left off with the `/gsd:resume-work` command. No context is lost, and no work is duplicated.

## How to Capture Intent Clearly for an AI Agent

### The Principle: Specs as Prompts

The foundation of intent capture in GSD is understanding that a spec is not a document you write for humans to read—it is a prompt you write for an AI agent to execute. This reframes spec writing from "communication" to "instruction."

### Six Core Areas for Executable Specs

The most effective specs for AI agents cover six core areas:

1. **Commands**: Put executable commands early with full flags. Not "run the tests" but `npm test -- --coverage --watchAll=false`. This removes ambiguity and gives agents exactly what to run.

2. **Testing**: Specify how to run tests, what framework is used, and what coverage expectations are. For example: "Write unit tests achieving ≥90% coverage for auth/middleware.ts, with all existing tests still passing."

3. **Project Structure**: Define where source code lives, where tests go, where documentation belongs. Agent assumptions about file organization are a common source of errors.

4. **Explicit Success Criteria**: Replace vague language with measurable outcomes. Not "make the form user-friendly" but "implement form validation with real-time error messages on every field; prevent submission until all required fields are filled and validation passes; show success message on successful submission."

5. **Edge Cases and Constraints**: List known edge cases, performance constraints, security requirements, and compatibility concerns. "This feature must work in Safari 14+ and Chrome 90+." "Password reset tokens expire after 30 minutes." "The API must handle up to 10,000 requests per second."

6. **Verification Criteria**: Define how the agent will verify the task is done. "Run `npm test` and confirm all tests pass." "Load the app in a fresh incognito window and test the full user registration flow." "Check that the database schema migration runs without errors on both local and staging environments."

### Quality and Token Efficiency Tradeoff

Research shows that a clear spec with high specificity produces better output in fewer agent turns:

- **Vague spec with poor intent capture**: 12+ agent turns needed, multiple clarification rounds, frequent pivots, wasted context
- **Clear spec with captured intent**: 3 agent turns, predictable output, minor tweaks only, 70%+ context savings

This directly impacts your cost per feature and speed of iteration.

### Capturing Intent Through the Discuss Phase

Before writing your formal spec, the Discuss phase uses a Socratic approach to surface ambiguity and build shared understanding:

- Ask clarifying questions about user flows, visual preferences, error handling, and edge cases
- Identify areas where assumptions are being made
- Score ambiguity in the spec and flag areas needing clarification
- Refine intent iteratively before planning begins

This phase prevents you from planning and executing against an incomplete understanding of what needs to be built.

## When GSD is the Right Approach vs. More Structured Methods

### When GSD is the Right Fit

GSD earns its overhead—the multi-phase workflow, the state management, the persistent artifacts—when your project has:

- **5+ distinct features or subsystems**: Simple features fit in a single context window. Complex features need phase separation.
- **Multiple-day development sessions**: Long projects accumulate context. Fresh contexts prevent degradation.
- **Team or cross-session collaboration**: Persistent state in `.planning/` survives session boundaries and enables clear handoffs.
- **Verification complexity**: Projects where "done" requires multiple verification checks (tests, UI flows, database migrations, API contracts).

**Practical examples where GSD shines:**
- SaaS features (auth, payment integration, admin dashboards)
- Full CRUD APIs with complex business logic
- Multi-page applications with interdependent features
- Projects requiring significant architectural decisions upfront

### When GSD is Overkill

For smaller tasks, GSD's ceremony is unnecessary:

- **Single-file changes**: A color update, a typo fix, a single function addition
- **Quick scripts**: A utility script, a one-off migration, a simple CLI tool
- **Well-understood problems**: Boilerplate code, straightforward refactoring

For these cases, use direct prompting or the `/gsd:quick` command if available, which streamlines the workflow for smaller scopes.

### Comparison to Other Frameworks

GSD is one of several spec-driven development frameworks. Understanding the differences helps you pick the right tool:

**GSD vs. BMAD (Build, Maintain, Assess, Deploy)**:
- BMAD is more structured and governance-heavy, designed for enterprise teams with existing agile processes
- GSD is lighter weight and lower ceremony, better for solo developers or small teams
- BMAD emphasizes organizational governance; GSD emphasizes context engineering

**GSD vs. Compound Engineering**:
- Compound Engineering prioritizes knowledge reuse and learning from past projects
- GSD prioritizes context coherence within a single project
- Compound Engineering is better if your team keeps solving the same problems; GSD is better if each project is novel

**GSD vs. SpecKit**:
- SpecKit is more formal and template-driven
- GSD is more pragmatic and flexible
- SpecKit works better for highly standardized processes; GSD is more adaptable to varied projects

**GSD vs. Superpowers**:
- Superpowers focuses on test-driven execution and rapid iteration
- GSD emphasizes spec clarity and context isolation
- Both can be combined; many teams use Superpowers for test execution within GSD's planning and verification phases

## How GSD Handles Ambiguity

### Accept Ambiguity as a Starting Condition

GSD doesn't pretend ambiguity doesn't exist. Instead, it treats ambiguity as a natural starting condition and provides mechanisms to resolve it systematically before execution.

### Ambiguity Scoring and Clarification

The Discuss phase includes **ambiguity scoring**—identifying and rating which parts of your idea are clear and which are foggy:

- **Clear areas**: These can move directly to planning
- **Ambiguous areas**: These require clarification before planning proceeds
- **Blocked areas**: These depend on decisions you haven't made yet

Once ambiguity is scored, you decide whether to:
1. **Clarify**: Answer the open questions now, refining the spec before proceeding
2. **Proceed with assumptions**: If the ambiguous part is low-risk, proceed with a documented assumption and refine later
3. **Defer**: Mark the ambiguity as v2 scope and simplify the v1 spec

### Fail-Fast on Vague Plans

If a spec is unclear after the Planning phase, the plan will fail fast rather than producing unpredictable output. The planner agent will flag inconsistencies, missing details, and assumptions. This is deliberate—better to surface confusion during planning (when it's cheap to fix) than during execution (when agents make conflicting decisions).

### Iterative Refinement

GSD supports iteration within ambiguity resolution:

1. Start with a rough idea (high ambiguity)
2. Run Discuss phase to surface gray areas
3. Refine spec based on clarifications
4. Run Plan phase; if plans are still unclear, iterate back to Discuss
5. Once plan is clear and executable, proceed to Execute

This iterative approach means you don't need perfect clarity upfront—you build it iteratively while maintaining forward progress.

## Practical Tips and Examples for Using GSD with Claude Code

### Tip 1: Write Specs That Are Specific, Not Just Detailed

A common mistake is writing long, vague specs. Instead, write short, opinionated specs with executable details:

**Bad spec**: "Add user authentication. Include password reset. Support multiple login methods."

**Good spec**:
```
## User Authentication Module

### Requirements
- Users log in with email + password
- Sessions last 24 hours; tokens stored in httpOnly cookies
- Password reset: user clicks "forgot password", receives email with 30-minute token link, creates new password
- No social login or multi-factor auth in v1

### Tasks
1. Create POST /auth/login accepting email, password
   - Hash passwords with bcrypt
   - Return jwt token
   - Verify: POST /auth/login with valid credentials returns token; invalid credentials return 401
2. Create POST /auth/reset-password-request accepting email
   - Generate 30-minute token
   - Send email with reset link
   - Verify: Valid email returns 200; nonexistent email returns 400
3. Create POST /auth/reset-password accepting token, new password
   - Validate token expiry
   - Update password
   - Verify: Valid token and password work; expired token returns 401

### Success Criteria
- All endpoints have tests with ≥90% coverage
- All tests pass: npm test
- Database migrations run cleanly on both local and staging
```

This spec is executable—an agent reading it makes no assumptions because everything is explicit.

### Tip 2: Use Fresh Context for Each Major Phase

Don't run Discuss, Plan, and Execute in a single session. Use the phase commands:

```
/gsd:discuss-phase
# [Discuss your feature, refine intent]

/gsd:plan-phase
# [AI plans the work]

/gsd:execute-phase
# [AI executes in fresh context]

/gsd:verify-work
# [Verify against original requirements]
```

Each phase command spawns a fresh agent with clean context. The output quality is consistent from start to finish.

### Tip 3: Break Large Projects Into 2-3 Atomic Tasks Per Phase

If a single phase has 10+ tasks, split it into multiple phases. Each phase should fit in ~50% of a fresh context window, leaving room for the agent to work, test, and iterate. A good rule of thumb:

- Feature 1 = 3 tasks (database schema, API endpoints, tests)
- Feature 2 = 3 tasks (frontend form, validation, integration)
- Feature 3 = 2 tasks (admin dashboard, user management)

Each feature becomes its own phase with its own Discuss, Plan, Execute, Verify cycle.

### Tip 4: Lock Architectural Decisions Upfront

Ambiguity about tech choices compounds through the project. Decide early:

- Framework (React, Vue, Svelte)
- Database (PostgreSQL, MongoDB)
- Auth strategy (JWT, sessions)
- Deployment (Vercel, Docker, Kubernetes)

Write these into a `.planning/config.json` or `CONTEXT.md` so all agents reference the same decisions.

### Tip 5: Atomic Git Commits Per Task

Configure your workflow so each completed task gets its own commit. This creates an audit trail:

```
commit: auth/login endpoint - POST /auth/login with email, password validation
commit: auth/reset-password - token generation and email flow
commit: auth module tests - 92% coverage on auth/middleware.ts
```

This makes it trivial to revert problematic tasks, understand what changed, and trace decisions.

### Tip 6: Use Explicit Verification Criteria

For each task, include a "Verify:" section in your spec that the agent can actually run:

```
Task: Implement user registration endpoint
Verify:
  - Run: npm test -- auth.test.js (all tests pass)
  - Run: curl -X POST http://localhost:3000/auth/register -d '{"email":"test@example.com","password":"secure123"}' (returns 201 with user object)
  - Run: Query database: SELECT * FROM users WHERE email='test@example.com' (user exists with hashed password)
```

Verification criteria are not optional—they are part of the spec and must be checked before marking complete.

### Tip 7: Plan in Parallel Waves

If tasks are independent, they can run in parallel. Group tasks into waves:

```
Wave 1 (parallel):
  - Database schema
  - API endpoint structure
  - Testing setup

Wave 2 (depends on Wave 1):
  - Business logic implementation
  - Test implementation

Wave 3 (depends on Wave 2):
  - Integration tests
  - UI components
```

Parallel execution speeds up delivery and reduces the overall duration of a phase.

### Tip 8: When You Hit Ambiguity, Loop Back to Discuss

If during Execute phase you realize the spec was ambiguous, don't try to decide it in the executor session. Instead:

1. Note the ambiguity
2. Resume the Discuss phase
3. Refine the spec
4. Resume Execute with the clearer spec

This keeps each agent focused on its single job (Discuss: clarify, Plan: plan, Execute: execute) rather than mixing concerns.

## Common Pitfalls

### Pitfall 1: Treating Phases as Labels Instead of Separate Contexts

The most common GSD failure is running multiple phases in the same session and calling them "phases." If you plan and execute in the same context window, you get the worst of both worlds: a cluttered context during execution, and planning outputs that are too intertwined with conversation to reference cleanly later.

**How to avoid**: Use the `/gsd:` commands, which enforce context separation. Or, between phases, explicitly run `/clear` to reset the context and reload only the relevant artifacts from `.planning/`.

### Pitfall 2: Vague Planning

If your plan says "add user authentication," the executor makes assumptions about session handling, token expiry, password reset flows, and email verification. Every assumption is a decision point where agents might diverge from your intent.

**How to avoid**: Spend time in the Discuss phase. Be specific in the Plan phase. Include explicit requirements for every task.

### Pitfall 3: Polluting the Orchestrator Context

The single most common GSD failure mode: you start using the orchestrator session to "just quickly fix" something, and now the orchestrator's context is polluted. It's no longer a lean coordinator; it's a cluttered workspace.

**How to avoid**: Use the orchestrator session only for routing, state updates, and launching subagents. Never edit code directly in the orchestrator. Always spawn a fresh agent for actual work.

### Pitfall 4: Using GSD for Small Tasks

For a color change, a one-line fix, or a simple feature, GSD is overkill. The ceremony costs more than the benefit.

**How to avoid**: Reserve GSD for projects with 5+ features. For smaller tasks, use direct prompting or `/gsd:quick` for streamlined execution.

### Pitfall 5: Reviewing Code in the Same Session It Was Written

Asking Claude to review code in the same session it wrote it is like asking a writer to proofread a document immediately after finishing it. The agent's context is saturated with its own reasoning from the writing process, making it blind to issues it created.

**How to avoid**: Use a separate Verify phase with a fresh agent context. A reviewer with clean context surfaces issues the executor reliably missed.

### Pitfall 6: Skipping the Discuss Phase

It's tempting to skip discussion and jump straight to planning and execution. But Claude makes assumptions when you don't specify preferences (UX patterns, error messages, data formats). Skipping Discuss means you'll iterate more later.

**How to avoid**: Always start with Discuss, even if it feels like extra work. It's a force multiplier for clarity and reduces iteration cycles.

### Pitfall 7: Not Writing Verification Criteria Into Specs

Verification as an afterthought leads to incomplete testing. If a spec doesn't include verification criteria, agents will guess what "done" means.

**How to avoid**: Always include "Verify:" sections in your specs. Make them executable (actual commands the agent can run, actual test assertions).

## Relevant Links and Sources

### Official GSD Resources

- [GSD Build - Official Site](https://gsd.build/) - Central hub for GSD framework documentation
- [GSD GitHub Repository](https://github.com/gsd-build/get-shit-done) - Open-source implementation
- [GSD Mintlify Documentation](https://gsd-build-get-shit-done.mintlify.app/) - Detailed reference documentation
- [GSD Interactive Lesson](https://ccforeveryone.com/gsd) - Free hands-on introduction

### Foundational Articles

- [The GSD Framework: How to Make AI Agents Actually Ship](https://www.contextstudios.ai/blog/the-gsd-framework-how-to-make-ai-agents-actually-ship) - Context Studios overview
- [What Is GSD? Spec-Driven Development Without the Ceremony](https://medium.com/@richardhightower/what-is-gsd-spec-driven-development-without-the-ceremony-570216956a84) - Rick Hightower's core concepts
- [Spec-Driven Development: The GSD Way](https://www.prafulls.me/blogs/gsd-spec-driven-development) - Prafull Salunke's deep dive
- [Get Shit Done (GSD): How One Developer Built a System to Make AI Code Actually Work](https://medium.com/@parvemayur/get-shit-done-gsd-how-one-developer-built-a-system-to-make-ai-code-actually-work-c2023dc0bc38) - Mayur Parve's system design

### Claude Code-Specific Guides

- [GSD for Claude Code: A Deep Dive into the Workflow System](https://www.codecentric.de/en/knowledge-hub/blog/the-anatomy-of-claude-code-workflows-turning-slash-commands-into-claude-code-development-system) - Codecentric's detailed walkthrough
- [The Complete Beginner's Guide to GSD (Get Shit Done) Framework for Claude Code](https://dev.to/alikazmidev/the-complete-beginners-guide-to-gsd-get-shit-done-framework-for-claude-code-24h0) - DEV Community intro
- [GSD Framework for Claude Code: How to Plan and Build Full Applications](https://www.mindstudio.ai/blog/gsd-framework-claude-code-plan-build-applications) - MindStudio's application building guide
- [How to Use the GSD Framework to Prevent Context Rot in Long Claude Code Sessions](https://www.mindstudio.ai/blog/gsd-framework-prevent-context-rot-claude-code) - Context management strategies

### Context Engineering and Context Rot

- [Beating context rot in Claude Code with GSD](https://thenewstack.io/beating-the-rot-and-getting-stuff-done/) - The New Stack's investigation
- [How GSD's Context Engineering Keeps Your AI Coding Assistant Sharp Throughout Long Projects](https://docs.bswen.com/blog/2026-04-21-gsd-context-engineering/) - BSWEN's technical deep dive
- [GSD Solves the One Problem Every Claude Code Power User Hits](https://www.codeline.co/thoughts/repo-review/2026/gsd-context-engineering-for-claude-code) - Florian Narr on context challenges

### Comparative Framework Analysis

- [Superpowers, GSD, and GSTACK: Picking the Right Framework for Your Coding Agent](https://www.pulumi.com/blog/claude-code-orchestration-frameworks/) - Pulumi's framework comparison
- [GSD vs SpecKit, BMAD, and Compound Engineering: Picking the Right AI Coding Framework](https://kondasamy.com/blog/2026/gsd-vs-speckit-bmad-compound-engineering/) - Samy Kondasamy's framework analysis
- [AI Agent Frameworks Compared: BMAD, GSD, Hermes, and Building Your Own](https://www.mindstudio.ai/blog/ai-agent-frameworks-compared-bmad-gsd-hermes) - MindStudio's comparative guide
- [Superpowers, GSD, and gstack: What Each Claude Code Framework Actually Constrains](https://medium.com/@tentenco/superpowers-gsd-and-gstack-what-each-claude-code-framework-actually-constrains-12a1560960ad) - Ewan Mak on framework tradeoffs
- [Spec-Driven Development Is Eating Software Engineering: A Map of 30+ Agentic Coding Frameworks (2026)](https://medium.com/@visrow/spec-driven-development-is-eating-software-engineering-a-map-of-30-agentic-coding-frameworks-6ac0b5e2b484) - Vishal Mysore's ecosystem mapping

### Implementation and Best Practices

- [What Is the GSD Framework for Claude Code? How to Break Complex Tasks Into Clean Context Phases](https://www.mindstudio.ai/blog/gsd-framework-claude-code-clean-context-phases) - Phase management guide
- [Advanced GSD Usage](https://crtlaltclaude.com/advanced-gsd-usage.html) - Advanced patterns and workflows
- [Complete Setup Walkthrough](https://crtlaltclaude.com/setup-walkthrough.html) - Implementation walkthrough
- [GStack + GSD + Superpowers Workflow Is Insane! — Transcript & Summary](https://sozai.app/transcript/gstack-gsd-superpowers-workflow/) - Combining frameworks guide
- [A Claude Code Skills Stack: How to Combine Superpowers, gstack, and GSD Without the Chaos](https://dev.to/imaginex/a-claude-code-skills-stack-how-to-combine-superpowers-gstack-and-gsd-without-the-chaos-44b3) - Workflow composition patterns
- [How BMAD and GSD Bring Structure to AI-Assisted Dev Work](https://hicronsoftware.com/blog/bmad-gsd-ai-assisted-software-dev-work/) - Hicron's framework integration

### Spec-Driven Development Philosophy

- [Goodbye Vibe Coding: Spec-Driven Development Framework for Structured and Professional AI Software Development](https://pasqualepillitteri.it/en/news/158/framework-ai-spec-driven-development-guide-bmad-gsd-ralph-loop) - Philosophy overview
- [How to write a good spec for AI agents](https://addyosmani.com/blog/good-spec/) - Addy Osmani on spec quality

---

## Research Notes

This research synthesizes information from 20+ primary sources and multiple specialized deep dives into the GSD framework ecosystem. GSD is an actively evolving framework (as of June 2026), with regular updates to tooling, documentation, and best practices. The framework maintains broad adoption across multiple coding agent platforms and is particularly well-documented in the Claude Code ecosystem.

Key themes consistently reinforced across all sources:
1. **Context engineering is paramount**: The fresh subagent architecture is the core innovation enabling reliability
2. **Specs are executable prompts**: Spec quality directly determines agent output quality
3. **Ambiguity must be surfaced and resolved early**: Before execution, not during
4. **State must persist across context boundaries**: The `.planning/` directory enables this
5. **Verification is built-in, not bolted-on**: Specs include executable verification criteria

The framework has matured beyond initial implementations and now includes sophisticated tooling for orchestration, state management, and cross-agent coordination. It is production-ready for serious application development with AI coding agents.
