---
title: MCP Best Practices & Practical Tips for Claude Code
date_captured: 2026-06-09
source: ce-best-practices-researcher agent (WebSearch + WebFetch synthesis)
status: raw — not yet synthesized into PRACTICAL_NOTES.md
relevant_outline_sections:
  - "1.5 MCP Integrations"
---

# MCP Best Practices & Practical Tips for Claude Code

Raw research lookup. Contents are unedited agent output. Before using in the presentation, synthesize into PRACTICAL_NOTES.md and cross-reference with OUTLINE.md section 1.5.

---

## 1. MCP Architecture & Core Concepts

### Understanding the Protocol

**MCP is the "USB-C for AI"** — a standardized protocol enabling AI applications to connect to external systems. It follows a client-server architecture where:

- **MCP Host** (Claude Code, Claude Desktop) manages connections
- **MCP Client** (instantiated per server) maintains dedicated connections
- **MCP Server** exposes capabilities through standardized interfaces

**Two-Layer Architecture:**

1. **Data Layer**: JSON-RPC 2.0 protocol handling lifecycle, tools, resources, prompts, and notifications
2. **Transport Layer**: Communication channels (STDIO for local, HTTP/Streamable HTTP for remote, SSE/WebSocket for specialized cases)

### The Three Core Primitives

| Primitive | Purpose | Characteristics | When to Use |
|-----------|---------|-----------------|------------|
| **Tools** | Executable functions for actions | Model-controlled, can have side effects | Creating, modifying, deleting data; triggering workflows |
| **Resources** | Read-only data sources | Application-controlled, provide context | Providing information without actions; document access; schemas |
| **Prompts** | Reusable interaction templates | User-controlled, parameter-driven | Standardizing workflows; guided experiences; domain-specific templates |

**Key Design Principle**: Design for the LLM, not the human. Tool descriptions, parameter names, and error messages should be optimized for AI agent comprehension.

---

## 2. MCP Best Practices for Building Servers

### Architecture & Design Patterns

#### Single Responsibility Principle
Each MCP server should have one clear, well-defined purpose. A weather server provides weather, not weather + email + calendar. This improves:
- Testability
- Maintainability
- Composability (multiple servers combine easily)
- Security (granular permission models)

#### Stateless Server Design
**Prefer stateless servers** where each request carries all necessary context. This enables:
- Horizontal scaling
- Simplified deployment
- Better fault tolerance

When stateful servers are needed (active database transactions, session-specific resources), ensure:
- Sessions are properly managed
- Connection pooling is implemented
- Timeout handling is explicit

**Source**: [MCP Best Practices - modelcontextprotocol.info](https://modelcontextprotocol.info/docs/best-practices/)

### Tool Design Guidelines

**Clear Naming & Descriptions**
```json
// Good: Descriptive, action-oriented
{
  "name": "send_email_message",
  "title": "Send Email",
  "description": "Send an email message to one or more recipients with subject and optional attachments"
}

// Avoid: Vague, ambiguous
{
  "name": "email",
  "description": "Do email things"
}
```

**Schema Definition**
- Use strict JSON Schema validation for inputs
- Define all required vs. optional parameters explicitly
- Provide enumerations for constrained values
- Include descriptions for each parameter

```python
# Python example with FastMCP
@mcp.tool()
async def search_flights(
    origin: str,
    destination: str,
    date: str,  # ISO 8601 format
    max_price: int | None = None
) -> str:
    """Search for available flights between cities.

    Args:
        origin: Three-letter airport code (e.g., NYC, LAX)
        destination: Three-letter airport code for arrival
        date: Travel date in YYYY-MM-DD format
        max_price: Optional maximum price filter in USD
    """
```

**Error Messages Should Teach**
```python
# Good: Actionable, specific
raise ValueError(
    f"Origin airport code must be 3 letters. Got '{origin}'. "
    "Try 'NYC', 'LAX', or 'ORD'"
)

# Avoid: Cryptic
raise ValueError("Invalid input")
```

### Logging in MCP Servers

**Critical for STDIO-based servers**: Never write to stdout — it corrupts JSON-RPC messages and breaks your server.

```python
import sys
import logging

# Configure logging to stderr
logging.basicConfig(
    stream=sys.stderr,
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)

# Bad for STDIO
print("Processing request")  # CORRUPTS JSON-RPC!

# Good for STDIO
print("Processing request", file=sys.stderr)
logging.info("Processing request")
```

**For HTTP servers**: Standard logging is fine since it doesn't interfere with HTTP responses.

### Input Validation & Error Handling

**Validate Early**
```python
def validate_inputs(origin, destination, date):
    if not origin or len(origin) != 3:
        raise ValueError(f"Invalid origin: {origin}")
    if not destination or len(destination) != 3:
        raise ValueError(f"Invalid destination: {destination}")
    try:
        datetime.fromisoformat(date)
    except ValueError:
        raise ValueError(f"Invalid date format: {date}. Use YYYY-MM-DD")
```

**Handle All Exceptions**
```python
try:
    result = await external_api_call()
except TimeoutError:
    logging.error("API call timed out", exc_info=True)
    return "Request timed out after 30 seconds. Please try again."
except ConnectionError as e:
    logging.error(f"Connection failed: {e}", exc_info=True)
    return "Unable to connect to service. Please try again in a moment."
except Exception as e:
    logging.error(f"Unexpected error: {e}", exc_info=True)
    return "An unexpected error occurred. Please contact support."
```

**Retry Transient Failures with Exponential Backoff**
```python
from tenacity import retry, stop_after_attempt, wait_exponential

@retry(
    stop=stop_after_attempt(3),
    wait=wait_exponential(multiplier=1, min=1, max=10)
)
async def resilient_api_call(endpoint):
    return await httpx.get(endpoint)
```

---

## 3. Claude Code MCP Integration

### Setup & Configuration

#### Option 1: Using CLI (Recommended for Remote Servers)

```bash
# Add remote HTTP server
claude mcp add --transport http notion https://mcp.notion.com/mcp

# Add with authentication
claude mcp add --transport http secure-api https://api.example.com/mcp \
  --header "Authorization: Bearer your-token"

# Add local stdio server
claude mcp add --transport stdio myserver -- python /path/to/server.py

# List configured servers
claude mcp list

# Get server details
claude mcp get notion

# Remove a server
claude mcp remove notion
```

#### Option 2: Direct Configuration (Advanced)

```json
{
  "mcpServers": {
    "myserver": {
      "type": "stdio",
      "command": "python",
      "args": ["/absolute/path/to/server.py"],
      "env": {
        "API_KEY": "your-key"
      },
      "timeout": 30000
    },
    "remote-service": {
      "type": "http",
      "url": "https://api.example.com/mcp",
      "headers": {
        "Authorization": "Bearer token"
      }
    }
  }
}
```

**Environment Variables**:
- `${CLAUDE_PROJECT_DIR}` — Project root (set in server environment)
- `${CLAUDE_PLUGIN_ROOT}` — Plugin directory (for plugin-provided MCP)
- `${CLAUDE_PLUGIN_DATA}` — Persistent plugin data directory

**Source**: [Claude Code MCP Documentation](https://code.claude.com/docs/en/mcp)

### Configuration Scopes

| Scope | Loads In | Shared | Stored In | Use Case |
|-------|----------|--------|-----------|----------|
| **Local** | Current project | No | `~/.claude.json` | Personal dev servers, experiments |
| **Project** | Current project | Yes (version control) | `.mcp.json` | Team-wide configurations |
| **User** | All projects | No | `~/.claude.json` | Personal tools across projects |

```bash
# Explicitly set scope
claude mcp add --scope project --transport http myserver https://api.example.com

# Default is local scope
claude mcp add --transport http myserver https://api.example.com
```

### Within-Session Management

```bash
# Check MCP status inside Claude Code
/mcp
# Shows: connected servers, tool counts, connection status, pending approvals
```

**Automatic Features**:
- **Dynamic Tool Updates**: Servers can send `tools/list_changed` notifications; Claude Code refreshes automatically
- **Auto-Reconnection**: HTTP/SSE servers reconnect with exponential backoff (up to 5 attempts) if disconnected
- **Tool Search**: By default enabled; Claude searches across all server tools

### Environment Variables & Timeouts

```bash
# Set per-request timeout (default ~28 hours if unset)
MCP_TIMEOUT=10000 claude    # 10 seconds

# Increase output token limit (default 10,000)
MAX_MCP_OUTPUT_TOKENS=50000 claude

# Disable tool search
ENABLE_TOOL_SEARCH=false claude
```

---

## 4. Testing & Debugging MCP Servers

### Using the MCP Inspector

```bash
# Install Inspector
npm install -g @modelcontextprotocol/inspector

# Connect to your server
npx @modelcontextprotocol/inspector python server.py
```

**Inspector Features**:
- Discover all tools, resources, and prompts
- Test tools with custom parameters
- Inspect JSON-RPC messages in real-time
- Identify schema mismatches

### Minimum Test Coverage

1. **Tool Discovery** — verify all expected tools appear with correct schemas
2. **Happy Path** — test with known-good inputs
3. **Error Handling** — test invalid/missing inputs, bad types
4. **Lifecycle** — connect, execute, disconnect, reconnect
5. **Schema Snapshot** (for CI) — catch silent breaking changes

### Edge Cases to Test

- Missing required parameters
- Invalid parameter types
- Boundary values (empty strings, zero, negative numbers)
- Empty results
- Timeout conditions
- Rate limiting scenarios
- Concurrent requests

---

## 5. Performance & Reliability Patterns

### Timeout Handling

```python
import asyncio

@mcp.tool()
async def long_running_operation():
    try:
        result = await asyncio.wait_for(
            expensive_operation(),
            timeout=30.0
        )
        return result
    except asyncio.TimeoutError:
        logging.error("Operation timed out after 30 seconds")
        return "Operation took too long. Please try again."
```

### Connection Pooling

```python
from httpx import AsyncClient

class ManagedHTTPClient:
    def __init__(self, max_connections: int = 10):
        self.client = AsyncClient(limits=httpx.Limits(
            max_connections=max_connections,
            max_keepalive_connections=5
        ))
```

### Memory Efficiency

```python
@mcp.tool()
async def process_large_file(file_path: str) -> str:
    result_parts = []
    async with aiofiles.open(file_path) as f:
        async for line in f:  # Stream line-by-line
            processed = await process_line(line)
            result_parts.append(processed)
    return "\n".join(result_parts)
```

---

## 6. Common Implementation Patterns by Use Case

### File System Server Pattern
```python
@mcp.tool()
async def read_file(path: str) -> str:
    file_path = Path(path).resolve()

    # Security: Prevent directory traversal
    if not file_path.is_relative_to(ALLOWED_DIR):
        raise ValueError("Access denied: path outside allowed directory")

    if not file_path.exists():
        raise FileNotFoundError(f"File not found: {path}")

    return file_path.read_text()
```

### Database Query Server Pattern
```python
@mcp.tool()
async def query_database(sql: str, max_rows: int = 100) -> str:
    # Prevent DML operations
    if any(keyword in sql.upper() for keyword in ["DELETE", "INSERT", "UPDATE", "DROP"]):
        raise ValueError("Only SELECT queries are allowed")

    async with get_db_connection() as conn:
        results = await conn.fetch(sql)
        return format_results(results[:max_rows])
```

### API Integration Server Pattern
```python
@mcp.tool()
async def call_api(endpoint: str, method: str = "GET", **kwargs) -> str:
    # Whitelist allowed endpoints
    if not any(endpoint.startswith(base) for base in ALLOWED_ENDPOINTS):
        raise ValueError(f"Endpoint not allowed: {endpoint}")

    async with httpx.AsyncClient(timeout=30) as client:
        response = await client.request(method, endpoint, **kwargs)
        response.raise_for_status()
        return response.text
```

---

## 7. Common Pitfalls & How to Avoid Them

| Pitfall | Problem | Solution |
|---------|---------|----------|
| Stdout Logging (STDIO) | Corrupts JSON-RPC messages | Use `file=sys.stderr` or logging configured for stderr |
| Missing Input Validation | Invalid data causes crashes | Validate early with clear error messages |
| Poor Error Messages | AI can't understand what went wrong | Make errors actionable and specific |
| Synchronous Blocking | Timeouts, unresponsive servers | Use async/await consistently |
| No Retry Logic | Transient failures become hard failures | Implement exponential backoff |
| Unmanaged Resources | Memory leaks, connection exhaustion | Use context managers, connection pooling |
| Secrets in Logs | Security exposure | Sanitize logs, use environment variables |
| Over-Broad Tool Scope | Hard to test and reuse | Keep tools focused on single operations |
| Poor Tool Naming | Confusion about what tool does | Use clear, action-oriented names |
| No Logging | Can't debug production issues | Implement structured logging to stderr |

---

## 8. Recommended Resources

### Official Documentation
- [Model Context Protocol Specification](https://modelcontextprotocol.io/specification/latest)
- [MCP Architecture Overview](https://modelcontextprotocol.io/docs/learn/architecture)
- [Build MCP Servers - Official Guide](https://modelcontextprotocol.io/docs/develop/build-server)
- [Claude Code MCP Documentation](https://code.claude.com/docs/en/mcp)

### Learning & Patterns
- [MCP Best Practices - modelcontextprotocol.info](https://modelcontextprotocol.info/docs/best-practices/)
- [54 Patterns for Building Better MCP Tools - Arcade](https://www.arcade.dev/blog/mcp-tool-patterns/)
- [MCP Server Concept Reference](https://modelcontextprotocol.io/docs/learn/server-concepts)

### Testing & Debugging
- [MCP Inspector - Official Tool](https://github.com/modelcontextprotocol/inspector)
- [Debugging - MCP Official Docs](https://modelcontextprotocol.io/docs/tools/debugging)
- [Error Handling Best Practices - Stainless](https://www.stainless.com/mcp/error-handling-and-debugging-mcp-servers/)

### Security
- [Security Best Practices - MCP](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices)
- [Prompt Injection Protection](https://code.claude.com/docs/en/security#protect-against-prompt-injection)

### Community & Examples
- [Official MCP Reference Servers](https://github.com/modelcontextprotocol/servers)
- [MCP Quickstart Resources](https://github.com/modelcontextprotocol/quickstart-resources)
