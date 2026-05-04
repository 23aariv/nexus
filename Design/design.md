# Design Document: Multi-Agent Enterprise Analyzer

**Version:** 1.0  
**Date:** 2026-05-04  
**Status:** Draft

---

## 1. Overview

The Multi-Agent Enterprise Analyzer is a hierarchical multi-agent system built on **Google ADK**. It enables product owners and engineers to query enterprise knowledge — source code, Confluence documentation, Jira tickets, and database schemas — using natural language.

The root orchestrator (`CodeAnalyzerAgent`) classifies intent, decomposes multi-domain queries, routes to specialist sub-agents, and synthesizes a unified response.

---

## 2. Revised Scope (Phase 1)

| Component | Integration | Approach |
|---|---|---|
| CodeBase Agent | Local workspace folder | Native ADK tools (file traversal + grep) |
| Confluence Agent | Confluence Cloud REST API | Direct HTTP via ADK tool wrappers |
| Jira Agent | Jira Cloud REST API | Direct HTTP via ADK tool wrappers |
| Schema Agent | Static resource file (JSON/YAML) | MCP Server serving a local schema file |

> **Workspace assumption:** A single configurable `WORKSPACE_ROOT` directory contains one or more project sub-folders. The CodeBase agent operates across all projects within this workspace.

---

## 3. System Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                          │
│            FastAPI  ·  REST endpoint  ·  JWT Auth            │
└──────────────────────────────┬───────────────────────────────┘
                                │
┌──────────────────────────────▼───────────────────────────────┐
│                   ORCHESTRATION LAYER                        │
│                                                              │
│   ┌──────────────────────────────────────────────────────┐  │
│   │              CodeAnalyzerAgent  (Root)               │  │
│   │                  gemini-2.5-pro                      │  │
│   │   Intent Classifier · Query Decomposer               │  │
│   │   Sub-agent Router  · Response Synthesizer           │  │
│   └──────────────────────────────────────────────────────┘  │
│                  ADK Session (in-memory, Phase 1)            │
└────────┬──────────────┬──────────────┬───────────────────────┘
         │              │              │
┌────────▼──────┐ ┌─────▼──────┐ ┌────▼──────────────────────┐
│  CodeBase     │ │ Confluence │ │  Jira          Schema      │
│  Agent        │ │  Agent     │ │  Agent         Agent       │
│ gemini-2.5-   │ │gemini-2.5- │ │ gemini-2.5-   gemini-2.5- │
│ flash         │ │ flash      │ │ flash          flash       │
└────────┬──────┘ └─────┬──────┘ └────┬──────┘  └─────┬──────┘
         │              │              │               │
  ┌──────▼──────┐ ┌──────▼──────┐ ┌────▼──────┐ ┌────▼────────┐
  │  Native ADK │ │ Confluence  │ │   Jira    │ │ MCP Server  │
  │  File Tools │ │  REST API   │ │  REST API │ │ (local file)│
  └──────┬──────┘ └──────┬──────┘ └────┬──────┘ └─────────────┘
         │               │              │
  WORKSPACE_ROOT   Confluence      Jira Cloud
  /projects/       Cloud           REST API
    ├── project-a/
    ├── project-b/
    └── project-n/
```

---

## 4. Root Agent: Orchestration Logic

### 4.1 Query Modes

The root agent must handle three query patterns:

**Mode 1 — Single Domain**
```
"What does the PaymentService class do?"
  └── Route to: CodeBase Agent
```

**Mode 2 — Sequential (chained context)**
```
"Find all Jira bugs related to the auth module"
  Step 1: CodeBase Agent  →  identifies auth module files/package names
  Step 2: Jira Agent      →  searches using extracted module name as context
```

**Mode 3 — Parallel Fanout (independent, synthesized)**
```
"Does our authentication code match the Confluence design spec?"
  Step 1a: CodeBase Agent    ─┐  run in parallel
  Step 1b: Confluence Agent  ─┘
  Step 2:  Root synthesizes both responses
```

### 4.2 Root Agent System Prompt

```
You are an enterprise knowledge orchestrator. For every user query:

1. CLASSIFY intent into one or more domains:
   - CODE    : source code structure, logic, file references
   - DOCS    : architecture, requirements, decisions in Confluence
   - TICKETS : Jira issues, status, progress, linked tickets
   - SCHEMA  : database tables, columns, relationships, data types

2. DECOMPOSE multi-domain queries into atomic sub-queries per domain.

3. ROUTE using these rules:
   - Single domain          → delegate to the matching specialist
   - Sequential dependency  → delegate in order; pass prior result as context
   - Independent domains    → delegate in parallel; synthesize results

4. SYNTHESIZE sub-agent responses into one coherent answer.
   - Always cite which system(s) were queried
   - Never expose raw sub-agent output verbatim
   - If a sub-agent returns no result, state that clearly

Working context (injected per session):
  - Active workspace: {workspace_root}
  - Confluence space: {confluence_space_key}
  - Jira project:     {jira_project_key}
```

### 4.3 Agent Definition

```python
root_agent = Agent(
    name="CodeAnalyzerAgent",
    model="gemini-2.5-pro",
    instruction=ROOT_INSTRUCTION,
    agents=[codebase_agent, confluence_agent, jira_agent, schema_agent],
)
```

---

## 5. Sub-Agent Designs

### 5.1 CodeBase Agent

**Purpose:** Traverse and search source code across all projects in the workspace.

**Workspace structure assumed:**
```
WORKSPACE_ROOT/
  ├── project-alpha/
  │     ├── src/
  │     ├── tests/
  │     └── README.md
  ├── project-beta/
  │     └── ...
  └── project-n/
```

**Native ADK Tools:**

| Tool | Description | Constraints |
|---|---|---|
| `list_projects` | List all project folders under WORKSPACE_ROOT | Top-level dirs only |
| `list_directory` | Traverse directory tree of a project | Skips: `.git`, `node_modules`, `__pycache__`, build artifacts |
| `read_file` | Read file content | Max 200 lines per call; binary files rejected |
| `grep_files` | Regex pattern search across files | Scoped to a project; max 50 results |
| `find_symbol` | Locate class/function definitions by name | Language-aware: Python, JS/TS, Java, Go |

**Agent definition:**

```python
codebase_agent = Agent(
    name="CodeBase_Analyst",
    model="gemini-2.5-flash",
    instruction="""
    You analyze source code within the workspace. The workspace contains
    multiple project folders under WORKSPACE_ROOT.

    For every query:
    - Use list_projects to identify which project is relevant first.
    - Use grep_files or find_symbol for targeted lookups.
    - Use read_file only for specific files — never read entire directories.
    - Always include file path and line number in your response.
    - Never return more than 100 lines of code in a single response.
    """,
    tools=[
        list_projects_tool,
        list_directory_tool,
        read_file_tool,
        grep_files_tool,
        find_symbol_tool,
    ]
)
```

**Tool implementations (sketch):**

```python
EXCLUDED_DIRS = {".git", "node_modules", "__pycache__", ".venv", "dist", "build", ".next"}
MAX_FILE_READ_LINES = 200

@tool
def list_projects() -> list[str]:
    """Return project folder names under WORKSPACE_ROOT."""
    root = Path(config.WORKSPACE_ROOT)
    return [d.name for d in root.iterdir() if d.is_dir() and d.name not in EXCLUDED_DIRS]

@tool
def list_directory(project: str, subpath: str = "") -> dict:
    """Return directory tree for a project (2 levels deep by default)."""
    base = Path(config.WORKSPACE_ROOT) / project / subpath
    return build_tree(base, max_depth=2, exclude=EXCLUDED_DIRS)

@tool
def read_file(project: str, filepath: str, start_line: int = 1, end_line: int = None) -> str:
    """Read file content within a project. Capped at MAX_FILE_READ_LINES."""
    end_line = min(end_line or start_line + MAX_FILE_READ_LINES, start_line + MAX_FILE_READ_LINES)
    ...

@tool
def grep_files(project: str, pattern: str, file_glob: str = "**/*") -> list[dict]:
    """Regex search across a project's files. Returns file, line, match excerpt."""
    ...

@tool
def find_symbol(project: str, symbol_name: str) -> list[dict]:
    """Find class or function definition by name. Returns file, line, signature."""
    ...
```

---

### 5.2 Confluence Agent

**Purpose:** Answer queries from Confluence pages using the Confluence Cloud REST API.

**API used:** `https://{domain}.atlassian.net/wiki/rest/api/`

**ADK Tool Wrappers:**

| Tool | API Endpoint | Returns |
|---|---|---|
| `search_confluence` | `GET /content/search?cql=...` | Page ID, title, excerpt, URL |
| `get_page` | `GET /content/{id}?expand=body.view` | Title, body (stripped HTML, truncated to 1000 chars), last modified |
| `get_page_children` | `GET /content/{id}/child/page` | Child page titles and IDs |

**Constraints:**
- HTML is stripped before returning to the agent — plain text only.
- Page body is truncated to **1000 characters** per call to protect the context window.
- If more content is needed, the agent calls `get_page` with a specific section anchor.

**Agent definition:**

```python
confluence_agent = Agent(
    name="Confluence_KB_Analyst",
    model="gemini-2.5-flash",
    instruction="""
    You answer questions strictly from Confluence documentation.
    You operate within the configured Confluence space.

    Rules:
    - Use search_confluence for broad queries; use get_page for targeted retrieval.
    - Always return: page title, page ID, last modified date, and Confluence URL.
    - Never invent content — if a page is not found, say so explicitly.
    - If a page excerpt seems incomplete, use get_page_children to find sub-pages.
    """,
    tools=[
        search_confluence_tool,
        get_page_tool,
        get_page_children_tool,
    ]
)
```

**Tool implementation (sketch):**

```python
CONFLUENCE_BASE = "https://{domain}.atlassian.net/wiki/rest/api"
MAX_BODY_CHARS = 1000

@tool
async def search_confluence(query: str, space_key: str = None) -> list[dict]:
    """CQL full-text search. Returns top 10 summaries."""
    cql = f'text ~ "{query}" AND type = "page"'
    if space_key:
        cql += f' AND space = "{space_key}"'
    resp = await http_client.get(f"{CONFLUENCE_BASE}/content/search",
                                  params={"cql": cql, "limit": 10},
                                  auth=confluence_auth())
    return [format_page_summary(p) for p in resp.json()["results"]]

@tool
async def get_page(page_id: str) -> dict:
    """Retrieve a page. Returns stripped plain text, truncated."""
    resp = await http_client.get(f"{CONFLUENCE_BASE}/content/{page_id}",
                                  params={"expand": "body.view,version"},
                                  auth=confluence_auth())
    raw = resp.json()
    plain_text = strip_html(raw["body"]["view"]["value"])[:MAX_BODY_CHARS]
    return {
        "id": raw["id"],
        "title": raw["title"],
        "body": plain_text,
        "last_modified": raw["version"]["when"],
        "url": raw["_links"]["webui"],
    }
```

**Authentication:** Basic auth using API token stored in environment variable `CONFLUENCE_API_TOKEN`. Never hardcoded.

---

### 5.3 Jira Agent

**Purpose:** Query Jira issues, fetch ticket details, and surface issue context.

**API used:** `https://{domain}.atlassian.net/rest/api/3/`

**ADK Tool Wrappers:**

| Tool | API Endpoint | Returns |
|---|---|---|
| `search_jira` | `POST /search` (JQL) | Issue key, summary, status, assignee, priority |
| `get_issue` | `GET /issue/{key}` | Full issue details, description (truncated), linked issues |
| `get_issue_comments` | `GET /issue/{key}/comment` | Latest 5 comments |

**Constraints:**
- Natural language is converted to JQL by the agent before calling `search_jira`.
- Description body is truncated to **800 characters**.
- Comments are limited to the **5 most recent**.

**Agent definition:**

```python
jira_agent = Agent(
    name="Jira_Ticket_Manager",
    model="gemini-2.5-flash",
    instruction="""
    You answer questions about Jira issues within the configured project.
    Convert natural language queries to valid JQL before searching.

    Rules:
    - Always include: issue key, summary, status, assignee, priority.
    - For "why" questions, fetch comments for context.
    - For trend/volume questions, search broadly and aggregate counts before responding.
    - Never return more than 10 issues in a single response.
    - Scope all searches to the configured Jira project key unless the user explicitly asks otherwise.
    """,
    tools=[
        search_jira_tool,
        get_issue_tool,
        get_issue_comments_tool,
    ]
)
```

**Tool implementation (sketch):**

```python
JIRA_BASE = "https://{domain}.atlassian.net/rest/api/3"
MAX_DESCRIPTION_CHARS = 800
MAX_COMMENTS = 5

@tool
async def search_jira(jql: str, max_results: int = 10) -> list[dict]:
    """Search Jira using JQL. Returns issue summaries."""
    resp = await http_client.post(f"{JIRA_BASE}/search",
                                   json={"jql": jql, "maxResults": max_results,
                                         "fields": ["summary","status","assignee","priority"]},
                                   auth=jira_auth())
    return [format_issue_summary(i) for i in resp.json()["issues"]]

@tool
async def get_issue(issue_key: str) -> dict:
    """Fetch full issue details. Description truncated."""
    resp = await http_client.get(f"{JIRA_BASE}/issue/{issue_key}",
                                  auth=jira_auth())
    raw = resp.json()["fields"]
    return {
        "key": issue_key,
        "summary": raw["summary"],
        "status": raw["status"]["name"],
        "assignee": raw.get("assignee", {}).get("displayName"),
        "priority": raw["priority"]["name"],
        "description": extract_text(raw.get("description", ""))[:MAX_DESCRIPTION_CHARS],
        "linked_issues": [l["outwardIssue"]["key"] for l in raw.get("issuelinks", [])],
    }
```

**Authentication:** Basic auth using API token stored in `JIRA_API_TOKEN`. Never hardcoded.

---

### 5.4 Schema Agent

**Purpose:** Answer questions about database schema without connecting to a live database.

**Integration:** An MCP Server that serves a **static schema resource file** (JSON or YAML) loaded at startup.

**Why static file (Phase 1):**
- No live database credentials needed.
- Schema can be version-controlled alongside code.
- Safe by default — no risk of data exposure.
- Schema file is generated once by a DBA and committed to the workspace.

#### 5.4.1 Schema Resource File Format

```yaml
# schema.yaml — committed to workspace, maintained by DBA
version: "1.0"
databases:
  - name: payments_db
    type: postgresql
    tables:
      - name: transactions
        description: "Records every payment transaction"
        columns:
          - name: id
            type: uuid
            primary_key: true
          - name: amount
            type: decimal(12,2)
            nullable: false
          - name: currency
            type: varchar(3)
            nullable: false
          - name: status
            type: enum
            values: [PENDING, COMPLETED, FAILED, REFUNDED]
          - name: user_id
            type: uuid
            foreign_key: users.id
          - name: created_at
            type: timestamptz
            nullable: false
        indexes:
          - columns: [user_id, created_at]
          - columns: [status]
      - name: users
        description: "Registered user accounts"
        columns:
          - name: id
            type: uuid
            primary_key: true
          - name: email
            type: varchar(255)
            nullable: false
            unique: true
```

#### 5.4.2 MCP Server

```python
# schema_mcp_server.py
from mcp import MCPServer
import yaml

class SchemaMCPServer(MCPServer):

    def __init__(self, schema_file_path: str):
        self.schema = yaml.safe_load(open(schema_file_path))

    # MCP Resource — exposes the raw schema for direct reads
    @resource("schema://full")
    def get_full_schema(self) -> str:
        return yaml.dump(self.schema)

    # MCP Tools — structured queries over the schema
    @tool
    def list_databases(self) -> list[str]:
        """Return all database names in the schema."""
        return [db["name"] for db in self.schema["databases"]]

    @tool
    def list_tables(self, database: str) -> list[dict]:
        """Return table names and descriptions for a database."""
        db = self._get_db(database)
        return [{"name": t["name"], "description": t.get("description", "")}
                for t in db["tables"]]

    @tool
    def describe_table(self, database: str, table: str) -> dict:
        """Return full column definitions, types, keys, and indexes."""
        tbl = self._get_table(database, table)
        return {
            "name": tbl["name"],
            "description": tbl.get("description", ""),
            "columns": tbl["columns"],
            "indexes": tbl.get("indexes", []),
        }

    @tool
    def find_relationships(self, database: str, table: str) -> list[dict]:
        """Return all foreign key relationships for a table."""
        tbl = self._get_table(database, table)
        return [
            {"column": c["name"], "references": c["foreign_key"]}
            for c in tbl["columns"] if "foreign_key" in c
        ]
```

**Schema Agent definition:**

```python
schema_agent = Agent(
    name="Schema_Analyst",
    model="gemini-2.5-flash",
    instruction="""
    You describe database schemas using the static schema resource.
    You have access to table structures, column types, and relationships.

    Rules:
    - NEVER return actual data rows — only structural metadata.
    - Always clarify the database name when referencing a table.
    - For relationship questions, use find_relationships.
    - If a table is not found in the schema, say so explicitly.
    """,
    tools=[mcp_tool(server_url=config.SCHEMA_MCP_URL)]
)
```

---

## 6. Session Management (Phase 1)

Phase 1 uses **in-memory sessions** via ADK's default session service. Each API request carries a `session_id`; the session persists for the lifetime of the server process.

```python
# Session context injected into root agent at every turn
session_context = {
    "workspace_root": config.WORKSPACE_ROOT,
    "confluence_space_key": session.get("confluence_space") or config.DEFAULT_CONFLUENCE_SPACE,
    "jira_project_key": session.get("jira_project") or config.DEFAULT_JIRA_PROJECT,
    "schema_file": config.SCHEMA_FILE_PATH,
}
```

**Phase 2 upgrade path:** Replace with `FirestoreSessionService` for persistent, multi-instance sessions — no agent code changes required, only the session service constructor.

---

## 7. Configuration

All runtime configuration via environment variables. No secrets in code.

```env
# Workspace
WORKSPACE_ROOT=/workspace

# Confluence
CONFLUENCE_DOMAIN=yourcompany
CONFLUENCE_USER=service-account@yourcompany.com
CONFLUENCE_API_TOKEN=<secret>
DEFAULT_CONFLUENCE_SPACE=ARCH

# Jira
JIRA_DOMAIN=yourcompany
JIRA_USER=service-account@yourcompany.com
JIRA_API_TOKEN=<secret>
DEFAULT_JIRA_PROJECT=ENG

# Schema MCP
SCHEMA_FILE_PATH=/workspace/schema.yaml
SCHEMA_MCP_URL=http://localhost:8003/schema

# GCP
GCP_PROJECT=my-gcp-project
```

---

## 8. API Layer

```python
# main.py
from fastapi import FastAPI, Depends
from google.adk.sessions import InMemorySessionService

app = FastAPI()
session_service = InMemorySessionService()

@app.post("/query")
async def query(request: QueryRequest, user=Depends(verify_jwt)):
    session = session_service.get_or_create(request.session_id, user_id=user.id)
    response = await root_agent.run(
        query=request.query,
        session=session,
        context=build_session_context(session),
    )
    return {"response": response.content, "session_id": session.id}

@app.post("/session/context")
async def set_context(request: ContextRequest, user=Depends(verify_jwt)):
    """Let users scope their session: set active project, Jira project, Confluence space."""
    session = session_service.get_or_create(request.session_id, user_id=user.id)
    session.update(request.context)
    return {"ok": True}
```

---

## 9. Project Structure

```
nexus/
├── agents/
│   ├── root_agent.py          # CodeAnalyzerAgent definition + ROOT_INSTRUCTION
│   ├── codebase_agent.py      # CodeBase_Analyst agent + native tool definitions
│   ├── confluence_agent.py    # Confluence_KB_Analyst agent + API tool wrappers
│   ├── jira_agent.py          # Jira_Ticket_Manager agent + API tool wrappers
│   └── schema_agent.py        # Schema_Analyst agent (MCP client)
├── mcp/
│   └── schema_server.py       # SchemaMCPServer — serves schema.yaml
├── tools/
│   ├── codebase_tools.py      # list_projects, read_file, grep_files, find_symbol
│   ├── confluence_tools.py    # search_confluence, get_page, get_page_children
│   └── jira_tools.py          # search_jira, get_issue, get_issue_comments
├── api/
│   └── main.py                # FastAPI app, session management, /query endpoint
├── config.py                  # Pydantic settings, reads from env vars
├── schema.yaml                # Static database schema resource
└── Design/
    ├── spec.md
    └── design.md              # this document
```

---

## 10. Sequence: Example Multi-Domain Query

```
User: "Does our payment code match the transactions table schema?"

1. POST /query  { query: "...", session_id: "sess_123" }

2. Root Agent classifies:
   domains = [CODE, SCHEMA]
   mode    = PARALLEL FANOUT

3. Parallel execution:
   ├── CodeBase Agent
   │     grep_files(project="payments-service", pattern="transaction")
   │     → returns: PaymentService.java:45, TransactionRepository.java:12
   │     read_file(...)
   │     → returns: field names used in code: id, amount, currency, userId
   │
   └── Schema Agent (via MCP)
         describe_table(database="payments_db", table="transactions")
         → returns: columns: id, amount, currency, status, user_id, created_at

4. Root Agent synthesizes:
   "The payment code references fields: id, amount, currency, userId.
    The transactions table defines: id, amount, currency, status, user_id, created_at.
    Note: code uses camelCase 'userId' vs snake_case 'user_id' in schema.
    Fields 'status' and 'created_at' appear in the schema but are not referenced
    in the code snippets found — verify if these are handled elsewhere."
```

---

## 11. Phase 1 Limitations & Phase 2 Roadmap

| Limitation | Phase 2 Mitigation |
|---|---|
| In-memory sessions lost on restart | Replace with `FirestoreSessionService` |
| No semantic/vector code search | Add embedding pipeline + Vertex AI Vector Search |
| Schema is static — may go stale | Add schema export script + CI webhook to refresh |
| No observability | Add OpenTelemetry tracing across all agent hops |
| No rate limiting | Add API gateway with per-user quotas |
| MCP server runs locally | Containerize and deploy to Cloud Run |
| No auth on MCP server | Add service-to-service mTLS |
