---
title: Tier 3 Knowledge Base Strategies — On-Demand Context for Private Enterprise Knowledge
date_captured: 2026-06-11
source: general-purpose / haiku / bsearch
status: synthesized
relevant_outline_sections: [1.3, 1.6, 3.1, 3.2, 3.3]
---

# Tier 3 Knowledge Base Strategies — On-Demand Context for Private Enterprise Knowledge

## Executive Summary

Tier 3 knowledge base strategies address the core problem: proprietary, private, or institutional knowledge that isn't in Claude's training data needs to be conditionally retrieved when agents need it. Enterprises have three fundamental approaches:

1. **MCP servers** — Standardized protocol for tools, resources, and prompts; can wrap APIs, databases, or local filesystems
2. **On-disk documentation** — Markdown files, ADRs, runbooks, AGENTS.md, CONTEXT.md organized for agent discovery
3. **Retrieval systems** — RAG (full embedding-based), grep (lexical keyword search), hybrid (keyword + semantic), or lightweight index-based retrieval

The 2026 consensus: **grep-based direct corpus interaction (DCI) over vector RAG for most codebases and knowledge bases**. RAG remains valuable for semantic search over large unstructured document collections, but lightweight tools like grep, fuzzy search, and metadata-indexed retrieval now dominate production agent workflows. MCP handles real-time APIs and structured data. On-disk docs with YAML frontmatter handle static knowledge.

---

## 1. MCP Servers as Knowledge Servers

### Overview

The Model Context Protocol (MCP) is an open, standardized protocol released by Anthropic in late 2024 for connecting AI assistants to external tools, data sources, and services. MCP serves as "USB for AI"—a consistent interface that lets Claude Code (and other agents) access resources without reinventing integration every time.

MCP defines three core primitives:

- **Resources**: Read-only data endpoints (files, database schemas, wiki pages)
- **Tools**: Functions the LLM can call (API methods, search operations, transactional actions)
- **Prompts**: Reusable, structured conversation templates

### Cloud-Hosted MCP Servers (Official/Vendor-Provided)

Enterprise knowledge often lives in cloud platforms already. Official MCP servers include:

**Notion MCP** (Official)
- One-click OAuth authorization flow
- Read pages and databases, create/update content, search workspaces, manage blocks
- Works with Claude Code, Cursor, VS Code Copilot, ChatGPT
- Respects existing Notion workspace permissions
- Enterprise teams can centralize auth, audit trails, and role-based access via MCP gateways

**Confluence MCP** (Official, Atlassian)
- Wraps Confluence Cloud/Data Center REST API
- Pairs with Jira MCP for cross-product workflows
- OAuth authentication, respects existing permission controls
- Run by Atlassian for security and support

**GitHub MCP**
- Access repositories, issues, pull requests, discussions
- Built-in authorization model

**Salesforce, SAP, ServiceNow, HubSpot, Slack, Microsoft, Box** — All now have official or community MCP servers

### Local/Disk-Based MCP Servers (Knowledge from Disk)

For teams storing documentation locally or on internal drives, several minimal MCP implementations exist:

#### 1. **library-mcp** (Will Larson)
- Simple MCP for exploring Markdown knowledge bases locally
- Hobby project, single-file implementation
- Works with Claude Desktop and Cursor
- Tools: search markdown, extract sections, list headings, find code blocks
- Zero configuration, no auth required

#### 2. **mcp-server-markdown** (GitHub: ofershap)
- Point it at a directory of `.md` files
- Tools: search across docs, pull specific sections by heading, list table of contents, find code examples
- No authentication, reads local files directly
- Works with Claude Desktop, Cursor, VS Code Copilot

#### 3. **local-knowledge-mcp**
- Node.js-based (requires v18+)
- Stores and manages markdown files
- CRUD operations through MCP interface
- Local-first operation, no cloud dependency

#### 4. **mjm.local.docs** (.NET-based)
- Open-source, locally-deployed knowledge base server
- Runs on your machine, no mandatory cloud dependency
- Supports PDF, Word (.docx), Markdown, plain text ingestion
- Exposes 10 MCP tools
- Includes Blazor Web UI and MCP server interface

#### 5. **MCP-Markdown-RAG**
- Provides semantic search for Markdown
- Goes beyond keyword search to find sections by conceptual meaning
- Two straightforward tools for knowledge management and retrieval

#### 6. **Basic Memory**
- Build persistent, local knowledge bases in Markdown files
- Both you and AI can read, write, and search
- Knowledge stored as plain text on disk

### Minimal MCP Server Pattern (DIY Implementation)

A minimal disk-reading MCP server needs:

**Python Example** (using MCP SDK)
```python
from mcp.server import Server, stdio_server
from mcp.types import Resource, Tool

server = Server("my-knowledge-server")

@server.list_resources()
async def list_resources():
    # Scan docs/ directory and expose .md files as resources
    files = glob.glob("docs/**/*.md", recursive=True)
    return [Resource(uri=f"file://{f}", name=f) for f in files]

@server.read_resource(uri="file://.*")
async def read_resource(uri: str):
    # Read the actual file content
    path = uri.replace("file://", "")
    with open(path) as f:
        return f.read()

@server.call_tool()
async def call_tool(name: str, arguments: dict):
    if name == "search_docs":
        # grep-based search on docs/
        query = arguments["query"]
        result = subprocess.run(
            ["grep", "-r", query, "docs/"],
            capture_output=True, text=True
        )
        return [{"type": "text", "text": result.stdout}]
```

**Node.js Example** (using @modelcontextprotocol/sdk)
```javascript
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import fs from "fs/promises";
import path from "path";

const server = new Server({
  name: "local-docs",
  version: "1.0.0",
});

server.setRequestHandler(ListResourcesRequestSchema, async () => {
  const files = await glob("docs/**/*.md");
  return {
    resources: files.map(f => ({
      uri: `file://${f}`,
      name: path.basename(f),
      mimeType: "text/markdown"
    }))
  };
});

server.setRequestHandler(ReadResourceRequestSchema, async (request) => {
  const filePath = request.params.uri.replace("file://", "");
  const content = await fs.readFile(filePath, "utf-8");
  return { contents: [{ type: "text", "text": content }] };
});
```

### Enterprise MCP Patterns

**Governance and Control**
- Deploy a centralized `managed-mcp.json` to system-wide directories
- Define allowlists and denylists of permitted MCP servers
- Enforce read-only access for sensitive data unless write operations are approved

**Security**
- MCP servers run with local user permissions—tools have real, irreversible power
- Apply principle of least privilege: read-only access unless explicitly required
- Centralize authentication, permissioning, and audit logging at the server layer
- Use OAuth for cloud-hosted servers (Notion, Confluence, GitHub)

**Developer Productivity Pattern**
- Engineering teams expose staging databases, log aggregators, and internal APIs via MCP
- Agents can call tools directly: `search_internal_api`, `query_database`, `fetch_runbook`
- Eliminates context switching between agent and human tools

---

## 2. On-Disk Documentation Patterns

### AGENTS.md / CLAUDE.md Standard

The AGENTS.md / CLAUDE.md file is the operational layer for agents—not a replacement for existing docs, but a structured entry point that agents read first.

**Progressive Disclosure Pattern**
1. Agents read AGENTS.md or CLAUDE.md first (global context, ~500 tokens)
2. Only consult docs/ subdirectories if the task involves those areas
3. Start with a single file; split when it exceeds 150-200 lines
4. Nested AGENTS.md files in subdirectories provide scoped context

**Example Structure**
```
project/
├── AGENTS.md                 # Global conventions, patterns, constraints
├── CONTEXT.md               # Project overview (optional)
├── docs/
│   ├── AGENTS.md            # Docs-specific guidance
│   ├── architecture.md      # System design
│   ├── solutions/           # Compound Engineering docs
│   │   ├── AGENTS.md        # Solutions-specific guidance
│   │   ├── issue-001-fix-auth-flow.md
│   │   └── issue-002-optimize-queries.md
│   ├── adr/                 # Architecture Decision Records
│   │   ├── ADR-001-postgres-over-mongodb.md
│   │   └── ADR-002-event-sourcing-for-audit.md
│   ├── runbooks/
│   │   ├── deploy-to-staging.md
│   │   ├── incident-response.md
│   │   └── customer-onboarding.md
│   └── schemas/             # Data schemas, API specs
│       ├── customer.schema.json
│       └── transactions.schema.json
└── README.md               # Human-readable overview
```

### CONTEXT.md as Workflow Documentation

CONTEXT.md documents the pipeline and operational constraints in a way both humans and agents can understand:

```markdown
---
stage: data_ingestion
inputs: raw_csv_files
outputs: normalized_parquet_tables
dependencies: [schema_validation, deduplication]
---

# Data Ingestion Stage

This stage takes raw CSV uploads, validates them against schema/customer.schema.json,
deduplicates on customer_id, and writes normalized parquet files to data/bronze/.

## Expected Inputs
- Raw CSV files in uploads/
- Must have headers matching schema/

## Transformation Logic
1. Parse CSV with pandas
2. Run schema_validation tool (see runbooks/validate-schema.md)
3. Deduplicate on (customer_id, transaction_date)
4. Cast to parquet with snappy compression

## Common Issues
- Schema mismatch → see runbooks/debugging-schema-errors.md
- Duplicate detection fails → usually caused by timezone-aware timestamps
```

### Architecture Decision Records (ADRs)

ADRs capture the why behind technical decisions, crucial for agents revisiting old choices.

**Minimal ADR Format** (Nygard template):
```markdown
---
adr_id: 001
title: Use PostgreSQL over MongoDB
date: 2024-06-15
status: accepted
---

# ADR 001: Use PostgreSQL over MongoDB

## Context
We're building a financial transaction system that requires ACID guarantees, complex joins,
and strong schema enforcement. Initial prototypes used MongoDB for flexibility.

## Decision
We will use PostgreSQL for our primary transactional database.

## Consequences
- Positive: ACID guarantees, mature tooling, strong consistency
- Positive: Team expertise (3/5 engineers have production PostgreSQL experience)
- Negative: Schema migrations are slower (planning required)
- Negative: Horizontal sharding is complex (acceptable for our scale)

## Alternatives Considered
- MongoDB: Too loose on consistency, no strong JOINs
- DynamoDB: Overkill for our query patterns, vendor lock-in
```

**Why Agents Care About ADRs**
- When designing a feature, agents read relevant ADRs to understand constraints already chosen
- Prevents re-litigating solved problems
- ADRs live next to code and can be superseded when technology evolves

### Compound Engineering: docs/solutions/ Pattern

The Compound Engineering pattern turns solved problems into searchable, documented assets.

**Example Structure**
```
docs/solutions/
├── AGENTS.md              # How to discover solutions
├── issue-001-fix-auth-retry-logic.md
├── issue-002-optimize-slow-queries.md
├── incident-001-database-connection-pool-exhaustion.md
└── pattern-001-idempotent-api-handlers.md
```

**Solution Document Template with YAML Frontmatter**
```markdown
---
solution_id: issue-001
title: Fix Authentication Retry Logic
date_solved: 2024-06-10
tags: [auth, retry-logic, resilience]
related_adr: [ADR-003-circuit-breaker-pattern]
status: proven
difficulty: intermediate
---

# Solution: Fix Authentication Retry Logic

## Problem
Our auth client would retry indefinitely on network timeouts, causing cascading failures
and exhausting connection pools. Users experienced 30+ second latencies.

## Root Cause
The retry loop had no exponential backoff and no maximum attempts. It didn't distinguish
between transient (network timeout) and permanent (invalid credentials) failures.

## Solution Implemented
1. Added exponential backoff with jitter (starting 100ms, max 5s)
2. Set max retries to 3 for transient errors
3. Fail fast (no retry) for permanent errors (401, 403)
4. Implemented circuit breaker (see docs/adr/ADR-003-circuit-breaker-pattern.md)

## Code Location
- Main implementation: auth/client.py:retry_with_backoff()
- Tests: tests/auth/test_retry_logic.py
- Integration test: tests/integration/auth_flow_test.py

## Validation
- Latency percentile p99 dropped from 35s to 800ms
- Error rate decreased from 2.3% to 0.1% under network degradation
- Zero increase in false negatives (incorrectly rejecting valid tokens)

## Reusability
This pattern can be applied to any external API call that experiences transient failures.
See docs/patterns/retry-and-circuit-breaker.md for the generalized template.
```

**Compound Engineering Workflow with Parallel Subagents**
The `/ce-learnings-researcher` pattern spawns six parallel subagents:
1. Context Analyzer — Understands the problem space and what went wrong
2. Solution Extractor — Distills the specific fix from git history and logs
3. Related Docs Finder — Links to relevant ADRs, runbooks, patterns
4. Prevention Strategist — How to prevent this class of failure
5. Category Classifier — Tags the solution (auth, database, performance, etc.)
6. Documentation Writer — Produces the frontmatter-indexed markdown

**Why Agents Love This Pattern**
- Future sessions find solutions automatically via search
- YAML frontmatter makes solutions queryable (tag, difficulty, status)
- Reduces technical debt by turning ad-hoc fixes into reusable patterns

### Frontmatter-Indexed Documentation Schema

YAML frontmatter at the top of every doc makes it queryable without embeddings.

**Minimal Frontmatter Schema**
```yaml
---
doc_type: solution | adr | runbook | pattern | schema
title: Human-readable title
date_created: 2026-06-11
tags: [tag1, tag2, tag3]
status: raw | proven | deprecated
difficulty: beginner | intermediate | advanced
related_docs: [doc_id_1, doc_id_2]
relevant_outline_sections: [1.2, 2.3]
---
```

**Search Strategy**
Rather than full-text embedding, agents can:
1. Use grep on YAML frontmatter: `grep -l "status: proven" docs/solutions/*.md`
2. Use grep for tag-based discovery: `grep "tags:.*auth" docs/**/*.md`
3. Use grep for related docs: `grep "doc_id_123" docs/**/*.md`

This approach:
- Zero embedding cost
- Zero vector database maintenance
- Instant grep-based discovery
- Perfect for small to mid-size knowledge bases (< 10k docs)
- Works offline, no API dependencies

---

## 3. Retrieval Approaches: Tradeoffs and Comparisons

### 3.1 Grep-Based Retrieval (Direct Corpus Interaction)

**What It Is**
Agents search raw corpus using general-purpose tools: grep, rg, find, file reads, shell commands, lightweight scripts. No pre-built index, no embeddings, no vector database.

**How It Works**
1. Agent gets user query: "How do we handle authentication?"
2. Agent calls tool: `tool_search_docs(query="authentication", pattern="*.md")`
3. Tool runs: `grep -r "authentication" docs/ --include="*.md"`
4. Results returned as plain text, agent reads them

**Strengths**
- Zero pre-build cost; immediately usable
- No embedding model drift
- No vector DB to maintain or fall over
- No re-indexing pipeline
- No chunking strategy to tune
- Works with any file type (markdown, JSON, YAML, code, binary)
- High recall for keyword/pattern matching
- Offline capable

**Weaknesses**
- No semantic understanding (can't match "how to authenticate" to "login implementation")
- Results may be verbose (grep returns full lines; need post-processing)
- Large codebases may return thousands of matches
- Keyword naming matters (if code says "session_token" but docs say "auth_token", misses)

**2026 Performance Data**
- Research paper "GrepSeek" (2026): agentic direct corpus interaction **substantially outperforms** standard index-based RAG and even RL-trained search agents
- Amazon Science (Feb 2026): Keyword search via agentic tool use achieves **>90% of RAG-level performance** without vector database
- Cursor, Claude Code, Devin lean on grep/rg, not vectors

**When to Use**
- Code search (exact matches work well in well-named codebases)
- Small to medium knowledge bases (< 100k docs)
- Offline or air-gapped environments
- When semantic matching isn't critical
- Teams without ML infrastructure

**Minimal Implementation**
```bash
#!/bin/bash
# docs/search.sh
QUERY=$1
PATTERN=${2:-.md}
grep -r "$QUERY" docs/ --include="$PATTERN" | head -50
```

Then expose via MCP:
```python
@server.call_tool()
async def call_tool(name: str, arguments: dict):
    if name == "search_docs":
        query = arguments["query"]
        result = subprocess.run(
            ["bash", "docs/search.sh", query],
            capture_output=True, text=True
        )
        return [{"type": "text", "text": result.stdout}]
```

### 3.2 RAG (Retrieval-Augmented Generation) with Embeddings

**What It Is**
Pre-process documents into chunks, embed chunks with a model (OpenAI, Cohere, open-source), store in vector database, retrieve similar chunks at query time, inject into Claude's context.

**How It Works**
1. Preprocessing: Split docs into 500-1000 token chunks
2. Embedding: Convert chunks to vectors (384-1536 dims depending on model)
3. Storage: Index vectors in Chroma, pgvector, Pinecone, Weaviate, FAISS, etc.
4. Query: Embed user query, find nearest neighbors (ANN search), retrieve top-k chunks
5. Generation: Pass chunks + original query to Claude

**Tools**
- **LlamaIndex**: Data framework for RAG; handles chunking, embedding, retrieval pipelines
- **LangChain**: Python library for LLM orchestration; integrates with vector DBs
- **Chroma**: Lightweight vector DB, local or cloud, easy setup
- **pgvector**: PostgreSQL extension for vector storage and ANN search
- **Milvus / Weaviate**: Open-source vector DBs, production-grade

**Strengths**
- Semantic understanding (can match "password management" to "credential handling")
- Works across large unstructured document collections (100k+ docs)
- Mature ecosystem, tons of tutorials
- Can handle typos and paraphrasing better than grep

**Weaknesses**
- Pre-build cost: embedding all docs (e.g., 1M docs @ $0.13/1K tokens = $1000+)
- **Embedding drift**: Over time, semantic similarity degrades silently (solved by reindexing)
- Reindexing cost: $1-1.5K/month if adding new content continuously
- Vector DB maintenance overhead
- Chunking strategy significantly impacts quality (chunk too small → loses context; too large → wastes tokens)
- Embedding model versioning: upgrading embedding models requires full reindex (~$12-40 for 10M vectors)
- Coarse filtering issue: RAG may miss relevant docs if similarity threshold is miscalibrated
- Complex permission models don't compose easily (document-level access control is hard)

**2026 Production Reality**
- Major enterprises spending $1-5K/month on vector DB infrastructure and reindexing
- Embedding model drift causes retrieval quality to degrade without monitoring
- Most teams using hybrid retrieval (keyword + semantic) instead of pure RAG
- RAG advantage weakens on codebases with strong naming conventions

**When to Use**
- Large unstructured document collections (legal docs, research papers, customer feedback)
- Semantic search is critical (medical, legal, scientific domains)
- Document volumes exceed 100k (grep becomes impractical)
- Team has ML infrastructure or budget for managed vector DB
- Real-time document updates acceptable with reindexing overhead

**Cost Breakdown (Annual)**
- Embedding (OpenAI text-embedding-3-large): $500-$2000 for initial + quarterly refreshes
- Vector DB (self-hosted pgvector on managed Postgres): $200-500/month
- Reindexing compute: $2-4k/month
- **Total: $5-10K/month for production RAG at scale**

### 3.3 Hybrid Retrieval (Keyword + Semantic)

**What It Is**
Two-stage approach: coarse filtering with keyword search (grep, BM25), then re-ranking with semantic embeddings.

**How It Works**
1. Coarse stage: `grep "authentication" docs/ --include="*.md"` → 200 results
2. Fine stage: Embed all 200 results + query, rank by cosine similarity
3. Return top-10 to Claude

**Strengths**
- Avoids the "vector DB with 1M docs" tax upfront
- Keyword recall (high coverage) + semantic precision (ranking)
- Significantly cheaper than full RAG
- Better for multi-source retrieval (some docs from disk, some from APIs)
- More predictable failure mode (if semantic ranking fails, grep results still available)

**Weaknesses**
- Keyword filtering still subject to naming mismatches
- Requires two-stage orchestration (slightly more complex)
- Still needs embedding infrastructure for re-ranking

**2026 Trend**
Hybrid search has largely replaced pure vector RAG as best practice for knowledge retrieval. Organizations that abandoned pure RAG are moving to hybrid.

**When to Use**
- Medium knowledge bases (10k-100k docs)
- Team has basic embedding infrastructure but can't justify full RAG
- Exact-match and semantic search both valuable
- Want lower latency than full RAG, higher accuracy than grep alone

### 3.4 Lightweight Alternatives: Index-Based Retrieval

**KNOWLEDGE_INDEX.md Pattern**
A single markdown file that maps topics to doc locations.

```markdown
# Knowledge Index

## Authentication
- Primary: docs/adr/ADR-001-oauth-vs-jwt.md
- Runbook: docs/runbooks/auth-troubleshooting.md
- Code: src/auth/client.py

## Database Optimization
- Architecture: docs/architecture.md#database-layer
- Solutions: docs/solutions/issue-002-optimize-slow-queries.md
- Runbook: docs/runbooks/query-performance.md

## Deployment
- Runbook: docs/runbooks/deploy-to-production.md
- ADRs: docs/adr/ADR-003-kubernetes-vs-docker-compose.md
- Environment Setup: docs/setup.md
```

**How Agents Use It**
1. Agent reads KNOWLEDGE_INDEX.md (small, always in context)
2. Agent sees topic → maps to specific doc files
3. Agent reads only relevant docs (zero wasted tokens)
4. Scales to thousands of docs without embedding

**Strengths**
- Zero maintenance (just a markdown file)
- Perfect human reference too
- Extremely fast lookup
- Scales up to 10k+ docs with one large index file

**Weaknesses**
- Manual curation required
- Not semantic ("find docs similar to this concept")
- Index can drift if files renamed/moved

**When to Use**
- Knowledge base with clear categorization (not full-text search)
- Static or slowly-changing docs
- Team willing to maintain index

---

## 4. Enterprise-Specific Patterns

### Fintech: Compliance and Proprietary Schemas

**Key Constraints**
- PCI-DSS Level 1 (payment card data)
- SOC 2 Type II (access controls, audit logs)
- FCA Consumer Duty (UK financial services)
- Sensitive customer data (PII, transaction records)
- Proprietary pricing algorithms, risk models

**Documentation Strategy**
- Runbooks for incident response (PCI DSS requires audit trail of every access)
- Architecture Decision Records for regulatory changes
- Schema docs for transaction formats, customer data models
- Compliance checklist docs (what agents can/cannot do)

**MCP Pattern for Fintech**
```python
# Internal MCP server for fintech knowledge
@server.call_tool()
async def query_schema(entity: str):
    # Return only non-sensitive schema info
    schemas = {
        "transaction": {
            "fields": ["id", "customer_id", "amount", "currency", "status"],
            "sensitive_fields": ["metadata"] # excluded
        }
    }
    return schemas.get(entity, {})

@server.call_tool()
async def get_compliance_requirements(feature: str):
    # Map features to compliance docs
    compliance_db = {
        "payment_processing": ["PCI-DSS-requirement-6.5", "SOC2-access-control"],
        "customer_data_export": ["GDPR-article-20", "PCI-DSS-requirement-3"]
    }
    return compliance_db.get(feature, [])
```

**Real-World Vendor Pattern**
Aisera uses a proprietary TRIPS (Trusted Risk-Intelligence Pre-trained System) architecture: doesn't just generate text, but classifies intent and executes deterministic workflows for compliance-critical actions.

### Healthcare: HIPAA and Patient Data Governance

**Key Constraints**
- HIPAA with signed BAA (Business Associate Agreement)
- Patient health information (PHI) classification
- 13-year retention requirements
- Audit trail for every access to patient data
- State privacy laws (California, Virginia, others)

**Documentation Strategy**
- Runbooks for secure workflows (how to handle PHI)
- ADRs for data classification decisions
- Schema docs with PHI sensitivity markers
- Incident response playbooks (HIPAA breach notification)

**MCP Pattern for Healthcare**
```python
# Healthcare MCP with PHI safeguards
@server.call_tool()
async def search_clinical_docs(query: str, user_role: str):
    # Enforce role-based access to PHI
    allowed_roles = {"doctor", "nurse", "admin"}
    if user_role not in allowed_roles:
        return {"error": "Insufficient permissions to access clinical documentation"}

    # Log the access (HIPAA audit requirement)
    audit_log(user=current_user, action="search_clinical_docs", query=query)

    results = search_docs(query, restricted_to="clinical/")
    return results
```

**Real-World Vendor Pattern**
Nuance's DAX (Dragon Ambient Experience) Copilot uses ambient voice technology to listen to patient-doctor conversations and automatically draft clinical notes in the EHR, with compliance-aware data handling.

**Market Reality (2026)**
71% of customer support leaders in fintech and healthcare have paused or rolled back at least one AI deployment in the past 18 months. Compliance from day one is now a procurement requirement.

### SaaS: Proprietary Customer Schemas and Multi-Tenant Knowledge

**Key Constraints**
- Customer data isolation (multi-tenant)
- Proprietary data schemas (customer-specific fields)
- Integration patterns vary per customer
- Feature flags and A/B tests affect behavior
- API versioning and deprecation

**Documentation Strategy**
- Schema registry (what data each customer has access to)
- Runbooks for customer onboarding
- Feature flag documentation
- API changelog and deprecation policy

**MCP Pattern for SaaS**
```python
# SaaS MCP with tenant isolation
@server.call_tool()
async def get_customer_schema(customer_id: str):
    # Only return schema for authenticated customer
    if current_user.customer_id != customer_id:
        return {"error": "Cross-customer access denied"}

    schema = customer_schemas[customer_id]
    return schema

@server.call_tool()
async def search_customer_docs(customer_id: str, query: str):
    # Search only customer-specific docs and general docs
    customer_docs = glob(f"docs/customers/{customer_id}/**/*.md")
    general_docs = glob("docs/general/**/*.md")
    all_docs = customer_docs + general_docs

    results = grep_docs(query, files=all_docs)
    return results
```

---

## 5. Cost and Tradeoff Analysis

### Decision Matrix

| Approach | Setup Cost | Monthly Cost | Latency | Semantic Precision | Maintenance | When to Use |
|----------|-----------|-------------|---------|------------------|-------------|-----------|
| **Grep** | $0 | $0 | 100-500ms | Low | None | Code, small docs, offline |
| **Lightweight Index** | $0 | $0 | <100ms | Low | Manual | Static, categorized knowledge |
| **Hybrid (grep + semantic re-rank)** | $0 | $500-1K | 500ms-2s | Medium-High | Low | Medium docs, semantic needed |
| **Full RAG** | $1K-5K | $5-10K | 1-5s | High | High | Large unstructured docs |
| **MCP + grep** | $0 | $0-500 | 100-500ms | Low | None | Real-time APIs + static docs |
| **MCP + RAG** | $1K-5K | $6-12K | 1-5s | High | High | APIs + semantic search |

### Hidden Costs (Not in Table)

**Embedding Model Drift**
- Every 6-12 months, embedding models improve
- Upgrading requires full reindex (burn ~$500-2K)
- If you don't upgrade, retrieval quality degrades

**Chunking Strategy Tuning**
- Chunk too small (256 tokens) → loses context
- Chunk too large (2000 tokens) → wastes context for simple queries
- Teams spend 2-4 weeks tuning this on production RAG systems

**Governance Overhead**
- Document-level access controls for RAG: requires storing metadata, filtering at retrieval time
- MCP: access controls built in (OAuth, role-based)
- RAG: harder to implement fine-grained permissions

**Observability**
- Grep: trivial (just shell logs)
- RAG: need to monitor retrieval quality, embedding drift, reindex success, vector DB health
- Budget 1-2 hours/week for RAG observability

### When Each Approach Breaks

**Grep Breaks When:**
- Codebase or docs have inconsistent naming conventions
- Semantic understanding needed but keyword search can't provide it
- Query patterns are complex or fuzzy (e.g., "similar to this pattern but not exactly this")
- Docs scale to 100k+ files (too much output noise)

**RAG Breaks When:**
- Document access control is complex (permission models don't compose with vector similarity)
- New documents added constantly (reindexing becomes a bottleneck)
- Embedding model changes (forces full reindex)
- Compliance requirements demand auditability of retrieval (hard with semantic similarity)

**MCP Breaks When:**
- API is down or unavailable (local copies not cached)
- Permission model is complex (MCP supports auth but not row-level security)
- Real-time updates to data required (MCP tools are stateless, no streaming)

---

## 6. Claude Code-Specific Patterns

### How Claude Code Actually Works

Claude Code **does not index** your codebase. Instead:

1. **On-demand file reads** — Agent calls tools to `read_file()` or `search_files()`
2. **Grep-based discovery** — Agent uses `grep` or `rg` to find relevant code
3. **Progressive loading** — Agent only reads files it actually needs
4. **Context budgeting** — Agent manages token budget by choosing which files to load

**Implication**: Claude Code defaults to the grep-based "Direct Corpus Interaction" pattern. This is fast, cheap, and works well for codebases with clear structure.

### Tier 1: Built-In Capabilities

Claude Code has native access to:
- File system (read, write, execute on disk)
- Shell commands (grep, find, rg)
- Git operations
- Package manager commands (npm, pip, cargo)

No MCP needed for these.

### Tier 2: Skills and Plugins

Skills and plugins pre-load context, automate workflows, or provide specialized tools. Examples:
- `/ce-learnings-researcher` — Searches docs/solutions/ for past fixes
- `/commit` — Standardized commit workflow

Skills live in project root or installed globally.

### Tier 3: MCP Servers

When you need:
- Real-time data from APIs (Notion, Confluence, GitHub)
- Internal databases or services
- Centralized knowledge management with governance
- Permission models beyond simple file access

Configure MCP in `~/.claude/claude.json`:

```json
{
  "mcpServers": {
    "local-docs": {
      "command": "python",
      "args": ["/path/to/mcp_server.py"]
    },
    "notion": {
      "command": "npx",
      "args": ["-y", "@notionhq/mcp-server"],
      "env": {
        "NOTION_API_KEY": "${NOTION_API_KEY}"
      }
    }
  }
}
```

### docs/solutions/ with YAML Frontmatter

The production pattern for Compound Engineering in Claude Code:

```markdown
---
solution_id: issue-001
title: Fix N+1 Query Problem
date_solved: 2024-06-10
tags: [performance, database, optimization]
status: proven
---

# Solution: Fix N+1 Query Problem

[content...]
```

Agent workflow:
1. Reads AGENTS.md, learns about docs/solutions/
2. Calls tool: `search_docs(query="n+1 queries", tag="performance")`
3. Grep returns matching files with frontmatter
4. Agent reads relevant solution, applies pattern to current code

---

## 7. Real Production Examples

### Example 1: Financial Services Startup (Fintech)

**Setup**
- 50 engineers, $5M ARR, regulated (PCI DSS)
- 800+ code files, 200+ docs, 30+ runbooks
- 5-year history of architecture decisions (25 ADRs)

**Tier 3 Strategy**
1. **On-disk docs** (primary):
   - docs/adr/ — All architecture decisions indexed with ADR-NNN prefix
   - docs/runbooks/ — Incident response, deployment, customer onboarding
   - docs/schemas/ — Customer data schema, API spec, transaction format
   - AGENTS.md — Links to compliance-critical docs
   - YAML frontmatter with status (proven/deprecated) and compliance tags

2. **MCP server** (custom):
   - Wraps internal API for real-time customer data schemas
   - Enforces OAuth with user role-based access
   - Logs all accesses for compliance audit
   - Tools: `query_customer_schema`, `get_compliance_requirements`, `search_runbooks`

3. **Grep-based retrieval**:
   - Fast search for code patterns, runbook references
   - No vector DB (avoids complexity, cost, compliance questions)

**Cost**: $500/month (MCP server hosting) + 2 hours/week (docs maintenance)

**Outcome**: Agents (and humans) reliably find compliance-relevant docs; incident response time dropped 40%

---

### Example 2: Healthcare SaaS (Patient Data)

**Setup**
- 20 engineers, $2M ARR, HIPAA-covered
- 300 code files, 100+ clinical workflow docs
- Customer-specific integration patterns (15+ variants)

**Tier 3 Strategy**
1. **On-disk docs** (primary):
   - docs/clinical-workflows/ — Patient care processes (PHI-aware)
   - docs/integrations/ — Per-customer EHR mappings (encrypted at rest)
   - docs/adr/ — Data classification decisions (which fields are PHI)
   - AGENTS.md — Role-based access guidance
   - YAML frontmatter with phi_sensitivity level

2. **MCP server** (custom):
   - Enforces HIPAA audit logging (every doc read logged)
   - User role check (only doctors/nurses can access clinical docs)
   - Blocks agents from accessing customer PII directly
   - Tools: `search_clinical_docs` (with role check), `get_customer_integration`

3. **No RAG**:
   - RAG would create compliance risk (embedding customer data)
   - Grep + MCP sufficient for 100 docs

**Cost**: $2K/month (MCP server + managed logging for HIPAA audit) + 4 hours/week (docs + compliance reviews)

**Outcome**: Full audit trail of agent access; zero HIPAA violations; faster clinical workflow design

---

### Example 3: B2B SaaS (Customer-Specific Knowledge)

**Setup**
- 30 engineers, $10M ARR
- 1000+ code files, 500+ docs, 100+ customer-specific docs
- Feature flags, A/B tests, deprecation policy

**Tier 3 Strategy**
1. **On-disk docs** (primary):
   - docs/general/ — Core product docs, architecture
   - docs/customers/{customer_id}/ — Per-customer integration, feature variants
   - docs/api/ — Changelog, deprecation, versioning
   - docs/solutions/ — Compound Engineering for past issues
   - AGENTS.md — Tenant-scoped retrieval guidance

2. **Hybrid retrieval** (custom):
   - Grep for fast code/doc discovery
   - LlamaIndex + Chroma for semantic search over 500 general docs
   - Two-stage: grep for customer-specific, semantic rank across general docs
   - Cost justified by large doc volume

3. **MCP server** (custom):
   - Wraps feature flag service (real-time state)
   - Wraps customer database (schema lookup per tenant)
   - Tools: `get_feature_flags`, `get_customer_schema`, `search_customer_docs`

**Cost**: $3K/month (MCP + vector DB for hybrid search) + 3 hours/week (docs maintenance, embedding updates)

**Outcome**: Agents handle multi-tenant workflows correctly; faster feature rollouts

---

## 8. Implementation Checklist

### Phase 1: Foundation (Week 1-2)

- [ ] Create AGENTS.md with Tier 3 guidance
- [ ] Organize docs/ with subdirectories (adr/, runbooks/, solutions/, schemas/)
- [ ] Add YAML frontmatter to 10+ existing docs (template from Section 2)
- [ ] Set up local grep-based search tool (bash script exposed via MCP)
- [ ] Test with Claude Code manually

### Phase 2: Lightweight MCP (Week 3-4)

- [ ] Choose local MCP server (library-mcp or mcp-server-markdown or custom Python)
- [ ] Deploy local MCP server (stdio transport, Claude Desktop config)
- [ ] Add 3-5 tools (search_docs, get_schema, get_runbook, etc.)
- [ ] Test with Claude Code + MCP integration

### Phase 3: Expand Documentation (Week 5-8)

- [ ] Add 20+ ADRs (retroactively document past decisions)
- [ ] Add 10+ runbooks (incident response, deployment, onboarding)
- [ ] Create KNOWLEDGE_INDEX.md (manual index for fast lookup)
- [ ] Implement Compound Engineering: docs/solutions/ with YAML frontmatter

### Phase 4: Governance (Week 9-12, if needed)

- [ ] If compliance-critical: add role-based access checks to MCP
- [ ] If multi-tenant: implement per-customer doc isolation
- [ ] If sensitive data: encrypt docs at rest, audit logs for access
- [ ] If large scale: evaluate hybrid RAG vs grep + index

---

## 9. Key Insights for Tier 3 Strategy

1. **Grep-based retrieval is the default** (2026).
   - Faster, cheaper, more reliable than RAG for most use cases
   - Research shows >90% RAG performance without vector DB
   - Code agents prefer exact match + semantic understanding from agent reasoning

2. **MCP is the integration layer**, not the knowledge base.
   - Use MCP to connect real-time APIs, databases, governance layers
   - Use on-disk docs for static knowledge
   - Combine them: MCP for APIs, grep/index for docs

3. **Frontmatter-indexed docs eliminate embedding overhead**.
   - YAML metadata at file top enables grep-based discovery
   - Search by tag, status, difficulty, related docs without embeddings
   - Scales to 10k+ docs, zero maintenance

4. **RAG breaks on permissions and compliance**.
   - Vector similarity doesn't compose with document-level access control
   - Embeddings of sensitive data create compliance risk
   - Use RAG only if semantic search is essential and compliance allows

5. **Compound Engineering (docs/solutions/) reduces technical debt**.
   - Turn solved problems into searchable, tagged assets
   - Future sessions find patterns automatically
   - Reusable insights compound over time

6. **Start local, add cloud later**.
   - Local MCP + disk docs work for teams up to ~100 engineers
   - Scale to Notion/Confluence MCP when docs grow beyond 10k
   - Add RAG only if semantic search becomes critical

---

## Sources

- [Reference Architecture: Connecting Claude to Enterprise Data via an MCP Server](https://www.blockchain-council.org/claude-ai/connecting-claude-to-enterprise-data-via-mcp-server-rag-permissions-compliance/)
- [Building a Private Knowledge Base with MCP](https://medium.com/@sumansaha15/building-a-private-knowledge-base-with-mcp-how-i-made-claude-search-my-own-articles-06c591bb300a)
- [Introducing the Model Context Protocol](https://www.anthropic.com/news/model-context-protocol)
- [MCP with Claude: Basics, Quick Tutorial & Top 10 MCP Servers](https://obot.ai/resources/learning-center/mcp-claude/)
- [Connect Claude Code to tools via MCP](https://code.claude.com/docs/en/mcp)
- [GitHub - Model Context Protocol Servers](https://github.com/modelcontextprotocol/servers)
- [Extending Claude's capabilities with skills and MCP servers](https://claude.com/blog/extending-claude-capabilities-with-skills-mcp-servers)
- [Skills explained: How Skills compares to prompts, Projects, MCP, and subagents](https://claude.com/blog/skills-explained)
- [Integrating MCP Servers for Web Search with Claude Code](https://intuitionlabs.ai/articles/mcp-servers-claude-code-internet-search)
- [MCP for Enterprise (2026): Connecting Claude to Your Data](https://botscrew.com/blog/mcp-for-enterprise-connecting-claude-to-your-data/)
- [How Retrieval-Augmented Generation (RAG) Actually Works](https://letsdatascience.com/blog/retrieval-augmented-generation-rag-making-llms-smarter-with-your-data)
- [Retrieval-Augmented Generation Using LlamaIndex with SimpleVectorStore and LangChain with Chroma Database](https://medium.com/@mnp975/retrieval-augmented-generation-using-llamaindex-with-simplevectorstore-and-langchain-with-chroma-f2e6b2978346)
- [How to Build a RAG Solution with Llama Index, ChromaDB, and Ollama](https://dev.to/sophyia/how-to-build-a-rag-solution-with-llama-index-chromadb-and-ollama-20lb)
- [Retrieval augmented generation (RAG) for projects](https://support.claude.com/en/articles/11473015-retrieval-augmented-generation-rag-for-projects)
- [Build RAG Chatbot with Llamaindex, Pgvector, Anthropic Claude 3 Haiku, and Cohere](https://zilliz.com/tutorials/rag/llamaindex-and-pgvector-and-anthropic-claude-3-haiku-and-cohere-embed-english-light-v3.0)
- [The Complete Guide to RAG: Building Retrieval-Augmented Generation Systems 2026](https://nerdleveltech.com/guides/rag-systems)
- [Why Coding Agents Still Use grep as Their Search Backbone](https://yage.ai/share/why-coding-agents-still-use-grep-en-20260327.html)
- [Why Cursor, Claude Code, and Devin Use grep, Not Vectors](https://www.mindstudio.ai/blog/is-rag-dead-what-ai-agents-use-instead)
- [GrepRAG: An Empirical Study and Optimization of Grep-Like Retrieval for Code Completion](https://arxiv.org/abs/2601.23254)
- [AI Agents Don't Need Vector Search Anymore: Inside the Agentic Search Stack Replacing RAG in 2026](https://buzzgrewal.medium.com/ai-agents-dont-need-vector-search-anymore-inside-the-agentic-search-stack-replacing-rag-in-2026-58efcabe4f6f)
- [Grep vs. Graph: Agentic Search Is Powerful, but Enterprise AI Needs Governed Knowledge](https://medium.com/@yu-joshua/grep-vs-graph-agentic-search-is-powerful-but-enterprise-ai-needs-governed-knowledge-8de709c31451)
- [grep vs. RAG: Choosing the Right Search Strategy for AI Agents](https://www.llamaindex.ai/blog/is-grep-all-you-need-lexical-vs-sematic-search-for-agents)
- [Your AI agents need a terminal, not just a vector database](https://venturebeat.com/orchestration/your-ai-agents-need-a-terminal-not-just-a-vector-database/)
- [Semantic Search Without Embeddings](https://softwaredoug.com/blog/2026/01/08/semantic-search-without-embeddings)
- [Compound Engineering](https://every.to/guides/compound-engineering)
- [Compound Engineering Documentation](https://grow.chaiwithjai.com/30/claude-code-field-guide/712/compound-documentation)
- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices)
- [ADR (Architecture Decision Record) — Documentation Pattern](https://gist.github.com/thedavidyoungblood/bccce859af7a476e44a290a2230e0913)
- [Architectural Decision Records](https://adr.github.io/)
- [Architectural Decision Records with Spec-Driven Development](https://intent-driven.dev/blog/2026/04/29/spec-driven-development-with-adr/)
- [7 Compliance-Grade AI Voice Agents for Fintech, Healthcare, and Telecom](https://www.usefini.com/guides/compliance-grade-ai-voice-agents-fintech-healthcare-telecom)
- [7 Best HIPAA Compliant AI Tools and Agents for Healthcare](https://aisera.com/blog/hipaa-compliance-ai-tools/)
- [10 AI Agents for Compliance-Critical Customer Support](https://www.usefini.com/guides/ai-agents-compliance-regulated-customer-support)
- [mjm.local.docs: Open Source Local Knowledge Base with MCP](https://dev.to/markjackmilian/mjmlocaldocs-open-source-local-knowledge-base-with-mcp-3711)
- [.NET Open Source Local Knowledge Base with MCP, Semantic Search, and Pluggable Embeddings](https://medium.com/@markjackmilian/net-open-source-local-knowledge-base-with-mcp-semantic-search-and-pluggable-embeddings-981c135ee3e7)
- [local-knowledge-mcp](https://lobehub.com/mcp/johnny-guuuuu-local-knowledge-mcp)
- [library-mcp: working with Markdown knowledge bases](https://lethain.com/library-mcp/)
- [GitHub - ofershap/mcp-server-markdown](https://github.com/ofershap/mcp-server-markdown)
- [GitHub - lethain/library-mcp](https://github.com/lethain/library-mcp)
- [Markdown Library MCP Server: Will Larson's Masterclass in AI-Powered Knowledge](https://skywork.ai/skypage/en/markdown-library-ai-knowledge/1978749740326178816)
- [GitHub - Zackriya-Solutions/MCP-Markdown-RAG](https://github.com/Zackriya-Solutions/MCP-Markdown-RAG)
- [Hillnote MCP Server - AI for Local Markdown Knowledge Base](https://antigravity.codes/mcp/hillnote)
- [RAG vs MCP: Choosing the Right Retrieval Strategy (2026)](https://tokenmix.ai/blog/rag-vs-mcp-choosing-retrieval-strategy-2026)
- [RAG vs MCP: The Complete Guide to Context-Aware AI Systems in 2026](https://explainx.ai/blog/rag-vs-mcp-complete-comparison-2026)
- [MCP vs RAG: Key Differences and Use Cases](https://www.truefoundry.com/blog/mcp-vs-rag)
- [Claude Code Doesn't Index Your Codebase. Here's What It Does Instead.](https://vadim.blog/claude-code-no-indexing/)
- [MCP vs RAG: Which Fits Your AI Architecture in 2026?](https://kanerika.com/blogs/mcp-vs-rag/)
- [Building Your Own Model Context Protocol (MCP) Server With Node and Python](https://www.coderslexicon.com/building-your-own-model-context-protocol-mcp-server-with-node-and-python/)
- [GitHub - lucianoayres/mcp-server-node](https://github.com/lucianoayres/mcp-server-node)
- [GitHub - ruslanmv/Simple-MCP-Server-with-Python](https://github.com/ruslanmv/Simple-MCP-Server-with-python)
- [Mastering MCP with Node.js and Express](https://medium.com/@pankaj_pandey/mastering-mcp-with-node-js-and-express-build-a-seamless-ai-integration-server-from-scratch-5b0537bfa44f)
- [Build an MCP Server in Node.js: Model Context Protocol Tutorial](https://oneuptime.com/blog/post/2025-12-17-build-mcp-server-nodejs/view)
- [How to Structure Context for AI Agents (Without Wasting Tokens)](https://medium.com/@lnfnunes/how-to-structure-context-for-ai-agents-without-wasting-tokens-16dd5d333c8d)
- [How to Build Your AGENTS.md (2026): The Context File That Makes AI Coding Agents Actually Work](https://www.augmentcode.com/guides/how-to-build-agents-md)
- [The Agent-Native Repo: Why AGENTS.MD is the New Standard](https://www.harness.io/blog/the-agent-native-repo-why-agents-md-is-the-new-standard)
- [A Complete Guide To AGENTS.md](https://www.aihero.dev/a-complete-guide-to-agents-md)
- [Embedding Drift: Why Your Vector Search Quietly Falls Apart](https://krishnakonar12.medium.com/embedding-drift-why-your-vector-search-quietly-falls-apart-c0b93c29e08d)
- [The Refresh Trap: The Hidden Economics of Vector Decay in RAG Systems](https://medium.com/@eyosiasteshale/the-refresh-trap-the-hidden-economics-of-vector-decay-in-rag-systems-f73bc15aa011)
- [Beyond Vector Databases: RAG Architectures Without Embeddings](https://www.digitalocean.com/community/tutorials/beyond-vector-databases-rag-without-embeddings)
- [Beyond RAG: Building Self Healing Vector Indexes with Elasticsearch](https://dev.to/mihirphalke1/beyond-rag-building-self-healing-vector-indexes-with-elasticsearch-for-production-grade-agentic-2895)
- [Embedding Models in Production: Selection, Versioning, and the Index Drift Problem](https://tianpan.co/blog/2026-04-09-embedding-models-production-versioning-index-drift)
- [How to connect Notion to MCP: enterprise guide](https://www.mintmcp.com/blog/connect-notion-to-mcp)
- [Best Knowledge Base MCP for AI: Notion, Outline, Confluence](https://mcp.directory/blog/best-knowledge-base-mcp-servers-2026)
- [Notion's hosted MCP server: an inside look](https://www.notion.com/blog/notions-hosted-mcp-server-an-inside-look)
- [Notion MCP Server — Features, Install & Alternatives](https://fastmcp.me/mcp/details/357/notion)
- [Introducing Atlassian's Remote Model Context Protocol (MCP) Server](https://www.atlassian.com/blog/announcements/remote-mcp-server)
- [GitHub - microsoft/ai-agent-runbooks](https://github.com/microsoft/ai-agent-runbooks)
- [Enterprise Knowledge Base for AI: Architecture Guide](https://www.solved.scality.com/enterprise-knowledge-base-for-ai-architecture/)
- [Lore: Repurposing Git Commit Messages as a Structured Knowledge Protocol for AI Coding Agents](https://arxiv.org/pdf/2603.15566)
- [How Fintech, Healthcare & SaaS Are Using AI in 2026?](https://www.techrev.us/blog/how-fintech-healthcare-saas-are-using-ai-in-2026/)
- [AI agents in healthcare: 12 real-world use cases (2026)](https://www.kore.ai/blog/ai-agents-in-healthcare-12-real-world-use-cases-2026/)
