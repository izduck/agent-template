# Best Practices: Scaling AGENTS.md for Large Organizations

**Date**: December 31, 2025
**Purpose**: Scale AGENTS.md across large monorepos without maintenance burden, merge conflicts, or context overload
**For**: Growing teams, large codebases (20+ services), multiple specialized domains
**Prerequisite**: Familiarity with `best-practices-agents-md.md` (foundational guide)
**See Also**: 
- `best-practices-agents-md.md` (foundational guide)
- `best-practices-agents-md-structure.md` (templates and structural reference)

---

## When to Use This Guide

**Use this guide if**:
- Your AGENTS.md is growing beyond 500 lines
- You have multiple services/modules with specialized patterns
- Multiple teams are editing AGENTS.md and creating merge conflicts
- Your codebase structure doesn't fit a simple monolithic AGENTS.md
- You want to organize guidance by domain/team ownership

**Skip this guide if**:
- Your project is small (<5 services)
- Your team is tiny (<5 engineers)
- You prefer a single, concise AGENTS.md
- See `best-practices-agents-md.md` for simple project guidance

---

## The Problem: Why Monolithic AGENTS.md Doesn't Scale

AGENTS.md files grow predictably:
- **Month 1**: Clean 50-line guide
- **Month 3**: 500+ lines with mixed concerns
- **Month 6**: 5,000+ line monster with:
  - Merge conflicts between developers
  - Stale or redundant information
  - Mixed high-level and low-level guidance
  - Overwhelming context for agents

Large monolithic AGENTS.md files create:
- ❌ Maintenance burden (hard to keep in sync)
- ❌ Merge conflicts (multiple teams editing simultaneously)
- ❌ Context overload (agents receive irrelevant guidance)
- ❌ Discoverability issues (specific guidance buried in noise)

**Solution**: Modularize, compose, and organize. Think of AGENTS.md architecture like code architecture.

> **Foundation**: See `best-practices-agents-md.md` for core philosophy and principles. This guide assumes you understand the Meta-Rule and three core principles (update incrementally, be explicit about context, keep it maintainable).

---

## Core Strategy: Hierarchical Modularization

Instead of one massive file, organize guidance into a hierarchy:

```
project/
├── AGENTS.md                          # Root: HIGH-LEVEL ONLY (essential guidance)
├── .agents/
│   ├── reference/                     # Reference documentation (used by this guide)
│   │   ├── best-practices-*.md        # Domain-specific best practices
│   │   ├── style-guide.md             # Code style & conventions
│   │   ├── testing.md                 # Testing strategies
│   │   └── security.md                # Security considerations
│   ├── work/                          # Agent analysis & ongoing work
│   └── handoff.md                     # Context continuity between sessions
├── api/
│   ├── AGENTS.md                      # API-specific guidance
│   ├── docs/
│   │   ├── endpoints.md               # Endpoint reference
│   │   └── auth.md                    # Authentication patterns
│   └── README.md
├── frontend/
│   ├── AGENTS.md                      # Frontend-specific guidance
│   ├── docs/
│   │   ├── components.md              # Component architecture
│   │   └── state-management.md        # State management patterns
│   └── README.md
├── services/
│   ├── response-orchestration/
│   │   ├── AGENTS.md                  # Service-specific guidance
│   │   ├── docs/
│   │   │   ├── workflows.md           # Business logic
│   │   │   └── database.md            # Data model & queries
│   │   └── README.md
│   └── ...
└── docs/                              # Human-focused documentation
    ├── ARCHITECTURE.md
    ├── DEVELOPMENT.md
    └── CONTRIBUTING.md
```

**Key principle**: Use the "nearest AGENTS.md wins" rule (like `.gitignore`). Agents automatically pick up context from the most relevant file in the directory tree.

---

## Level 1: Root AGENTS.md (Essential Only)

The root `AGENTS.md` should be **concise** (500 lines max) and contain only:

1. **Project overview** (2-3 sentences)
2. **Quick navigation** (links to specialized guidance)
3. **High-level coding standards** (naming, structure patterns)
4. **Common commands** (build, test, lint)
5. **Critical gotchas** (avoid these!)
6. **Directory structure** (where things live)

**Example root AGENTS.md structure**:

```markdown
# AGENTS.md: AI Agent Coding Guide

## Quick Navigation
- **Coding Standards**: See `.agents/reference/style-guide.md`
- **Testing**: See `.agents/reference/testing.md`
- **Database Queries**: See `.agents/reference/best-practices-asyncpg.md`
- **API Design**: See `api/AGENTS.md`
- **Frontend Components**: See `frontend/AGENTS.md`
- **Service Guidance**: See the service directory (e.g., `services/response-orchestration/AGENTS.md`)

## High-Level Standards

### Naming
- Variables & functions: `snake_case`
- Classes: `PascalCase`
- Constants: `UPPER_SNAKE_CASE`

### Type Hints (REQUIRED)
All functions must have complete type hints:

```python
async def get_user(user_id: int, session: AsyncSession) -> Optional[User]:
    """Get user by ID."""
    pass
```

### String Formatting
Use f-strings exclusively: `f"Hello {name}"`

## Common Commands

```bash
# Run tests
make test

# Type checking
mypy .

# Linting
ruff check .

# Start dev environment
make krun
```

## Critical Gotchas

❌ **WRONG**: Forgetting `await` on async database operations
✅ **RIGHT**: Always await async calls

For full details, see `.agents/reference/best-practices-async-python.md`

## Directory Structure

- `response-orchestration/` - Core API service
- `client-portal/` - React frontend
- `temporal/` - Workflow definitions
- See ARCHITECTURE.md for full service list

---

## Per-Service AGENTS.md Files

Each major service has its own `AGENTS.md` with service-specific patterns:

```markdown
# response-orchestration/AGENTS.md

## Service Overview
Core API for orchestration and graph operations.

## Key Technologies
- FastAPI
- SQLAlchemy with PostgreSQL
- Apache AGE for knowledge graphs
- Qdrant for vector search

## Common Commands
```bash
make test m=response-orchestration
make build m=response-orchestration
```

## Service-Specific Patterns

### Graph Queries
Always include tenant_id for multi-tenancy:

```python
query = """
  MATCH (d:Document {tenant_id: $tenant_id})
  RETURN d
"""
```

### Database Transactions
All writes require explicit commit:

```python
db.add(user)
await db.commit()  # Required!
```
```

---

## Level 2: Specialized Best Practices Files

Break domain guidance into focused `.agents/reference/best-practices-*.md` files:

| File | Covers |
|------|--------|
| `best-practices-async-python.md` | Async/await, coroutines, error handling |
| `best-practices-asyncpg.md` | Database queries, transactions, types |
| `best-practices-temporal.md` | Workflow orchestration patterns |
| `best-practices-age-graph-database.md` | Cypher queries, relationships, schema |
| `best-practices-testing.md` | Pytest, fixtures, async tests |
| `style-guide.md` | Naming, formatting, imports |
| `security.md` | Secret handling, data protection |
| `performance.md` | Profiling, optimization, caching |

**Why separate files?**
- Each agent can reference just what it needs
- Easy to update one domain without affecting others
- Clear ownership (database expert maintains `*asyncpg*`, testing expert maintains `*testing*`, etc.)
- Smaller files = faster reads, fewer merge conflicts

---

## Level 3: Documentation Externalization

For complex topics, link out to dedicated documentation:

```markdown
## Database Schema

Full schema documentation: `services/response-orchestration/docs/database-schema.md`

Key tables:
- `users` - User accounts
- `conversations` - Chat history
- `documents` - Uploaded documents

See `docs/database-schema.md` for relationships and indexes.
```

**Examples of externalized docs**:
- API endpoint reference (`api/docs/endpoints.md`)
- Component catalog (`frontend/docs/components.md`)
- Workflow definitions (`temporal/docs/workflows.md`)
- Data model (`docs/database-schema.md`)

Benefits:
- API docs auto-generated from code (Swagger/OpenAPI)
- Component docs auto-generated from Storybook
- Keeps AGENTS.md lightweight
- Easier for humans to discover

---

## Factory.ai Droid Features: agents-md Tool

For larger projects, use the **agents-md CLI tool** (Node.js-based) to auto-compose modular files:

### Installation

```bash
npm install -D agents-md
npx agents-md init
```

### Structure

```
project/
├── agents-md/
│   ├── core.agents.md          # Core guidance
│   ├── api.agents.md           # API patterns
│   ├── testing.agents.md       # Testing guidance
│   ├── database.agents.md      # Database patterns
│   └── index.json              # Composition rules
├── AGENTS.md                   # Auto-generated
└── api/
    ├── AGENTS.md               # Auto-generated for API scope
    └── agents-md/
        ├── endpoints.agents.md
        └── index.json
```

### Configuration (`.agents-md/index.json`)

```json
{
  "compose": {
    "root": {
      "includes": ["core.agents.md", "api.agents.md", "testing.agents.md"],
      "output": "AGENTS.md"
    },
    "api": {
      "includes": ["api.agents.md", "database.agents.md"],
      "output": "api/AGENTS.md",
      "scope": "api/**"
    }
  },
  "priority": ["security.agents.md", "critical.agents.md"]
}
```

### Usage

```bash
# Compose all AGENTS.md files from fragments
npx agents-md compose

# Watch mode (re-compose on file changes)
npx agents-md compose --watch
```

**Advantages**:
- Single source of truth for shared patterns
- Automatic composition to create role-specific contexts
- Clear targeting (which fragment goes where)
- No duplicate maintenance

---

## Nested AGENTS.md Pattern (Recommended for Monorepos)

For large monorepos with distinct sub-projects, use nested AGENTS.md files:

### Generic Pattern

```
monorepo/
├── AGENTS.md                  # Root (fundamental patterns)
├── frontend/
│   ├── AGENTS.md              # Frontend-specific (overrides root)
│   ├── client-portal/
│   │   ├── AGENTS.md          # Client portal specifics
│   │   └── src/
│   └── admin-console/
│       ├── AGENTS.md          # Admin console specifics
│       └── src/
├── services/
│   ├── AGENTS.md              # Services layer guidance
│   ├── response-orchestration/
│   │   ├── AGENTS.md          # ROS service specifics
│   │   └── response_orchestration/
│   ├── conversation-service/
│   │   ├── AGENTS.md          # Conversation service specifics
│   │   └── conversation_service/
│   └── ...
└── temporal/
    ├── AGENTS.md              # Temporal-specific guidance
    ├── workflows/
    └── ...
```

### EY AI Platform Example (EYQAB)

```
ey-ai-platform-web/
├── AGENTS.md                           # Root: General guidelines, build commands, core standards
├── .agents/
│   ├── handoff.md                      # Current work context
│   └── reference/                      # Domain-specific best practices
│       ├── best-practices-async-python.md
│       ├── best-practices-asyncpg.md
│       ├── best-practices-temporal.md
│       ├── best-practices-age-graph-database.md
│       └── ...
├── response-orchestration-service/
│   ├── AGENTS.md                       # FastAPI + SQLAlchemy + Graph DB patterns
│   └── response_orchestration/
├── conversation-service/
│   ├── AGENTS.md                       # Conversation-specific patterns
│   └── conversation_service/
├── client-portal/
│   ├── AGENTS.md                       # React/Next.js + Client-specific patterns
│   └── src/
├── administration-console/
│   ├── AGENTS.md                       # React/Next.js + Admin-specific patterns
│   └── src/
├── temporal/
│   ├── AGENTS.md                       # Temporal workflow patterns
│   ├── document-worker/
│   │   ├── AGENTS.md                   # Document processing specifics
│   │   └── temporal_document_worker/
│   ├── embedding-worker/
│   │   ├── AGENTS.md                   # Embedding generation specifics
│   │   └── temporal_embedding_worker/
│   ├── ros-api-worker/
│   │   ├── AGENTS.md                   # ROS API wrapper specifics
│   │   └── temporal_ros_api_worker/
│   └── ...
├── model-service/
│   ├── AGENTS.md                       # LLM model management patterns
│   └── model_service/
├── nemoguardrails-service/
│   ├── AGENTS.md                       # Safety guardrails patterns
│   └── nemoguardrails_service/
├── litellm-proxy/
│   ├── AGENTS.md                       # LLM provider routing patterns
│   └── litellm_proxy/
└── ...
```

**Resolution order** (agents use the nearest file):
1. `response-orchestration-service/response_orchestration/AGENTS.md` (if exists)
2. `response-orchestration-service/AGENTS.md`
3. `AGENTS.md` (root)

**Benefits**:
- Agents automatically get context relevant to their work location
- No irrelevant guidance noise
- Easy to specialize without touching root
- Scales to 50+ microservices
- Each service owner controls their service-specific guidance

---

## Practical Examples: Modularized AGENTS.md

### Example 1: Python Data Processing Project

**Structure**:
```
project/
├── AGENTS.md                          # Root (100 lines)
├── .agents/
│   └── reference/
│       ├── best-practices-pandas.md
│       ├── best-practices-sqlalchemy.md
│       ├── style-guide.md
│       └── testing.md
└── data_pipeline/
    ├── AGENTS.md                      # Service-specific
    └── pipeline/
```

**Root AGENTS.md** (concise, links to reference):
```markdown
# AGENTS.md: Data Processing Pipeline

## Quick Navigation
- **Python Style**: See `.agents/reference/style-guide.md`
- **Database Patterns**: See `.agents/reference/best-practices-sqlalchemy.md`
- **Data Processing**: See `.agents/reference/best-practices-pandas.md`
- **Testing**: See `.agents/reference/testing.md`

## High-Level Standards

### Type Hints (REQUIRED)
All functions must have complete type hints:

```python
async def process_file(
    filepath: Path,
    session: AsyncSession
) -> ProcessResult:
    """Process data file and load to database."""
```

### String Formatting
Use f-strings exclusively: `f"Processed {count} records"`

### Common Commands

```bash
make test              # Run all tests
make lint              # Lint and format
make build             # Build Docker image
```

## Directory Structure

- `data_pipeline/` - ETL pipeline service
- `scripts/` - Data validation and management scripts
- See `.agents/reference/best-practices-*.md` for detailed patterns
```

**Service-specific `data_pipeline/AGENTS.md`**:
```markdown
# data_pipeline/AGENTS.md

## Service Overview
ETL pipeline for CSV ingestion and database loading.

## Key Dependencies
- pandas: Data loading and transformation
- SQLAlchemy 2.0 async: Database operations
- Pydantic: CSV schema validation

## Common Commands

```bash
make test m=data-pipeline
make build m=data-pipeline
poetry add pandas --directory data_pipeline
```

## Patterns

### CSV Loading with Validation
✅ **Good** - See `pipeline/loaders/csv_loader.py`:

```python
from pydantic import BaseModel, field_validator

class RowSchema(BaseModel):
    name: str
    age: int
    
    @field_validator('age')
    @classmethod
    def age_positive(cls, v: int) -> int:
        if v < 0:
            raise ValueError('age must be positive')
        return v

async def load_csv(filepath: Path, session: AsyncSession) -> int:
    df = pd.read_csv(filepath, encoding='utf-8')
    
    rows = [RowSchema(**row) for row in df.to_dict('records')]
    session.add_all([User(**row.model_dump()) for row in rows])
    await session.commit()
    return len(rows)
```

❌ **Avoid** - No validation, no encoding specified:

```python
df = pd.read_csv(filepath)  # Encoding issues on Windows
# No validation - bad data gets silently loaded
```

### Database Transactions
- Always explicitly commit: `await session.commit()`
- Never forget `await` on async calls
- Test multi-row inserts for performance

See `.agents/reference/best-practices-sqlalchemy.md` for full patterns.
```

---

### Example 2: React + Next.js Frontend Project

**Structure**:
```
frontend/
├── AGENTS.md                          # Root (150 lines)
├── .agents/
│   └── reference/
│       ├── best-practices-react.md
│       ├── best-practices-nextjs.md
│       ├── style-guide.md
│       └── testing.md
├── src/
│   ├── components/
│   │   ├── AGENTS.md                  # Component library specifics
│   │   └── ...
│   ├── pages/
│   │   ├── AGENTS.md                  # Page-level patterns
│   │   └── ...
│   └── hooks/
│       └── AGENTS.md                  # Custom hook patterns
└── docs/
    ├── components.md                  # Component catalog
    └── api-integration.md
```

**Root AGENTS.md**:
```markdown
# AGENTS.md: Frontend (Client Portal)

## Quick Navigation
- **React Patterns**: See `.agents/reference/best-practices-react.md`
- **Next.js Routing**: See `.agents/reference/best-practices-nextjs.md`
- **Code Style**: See `.agents/reference/style-guide.md`
- **Testing**: See `.agents/reference/testing.md`
- **Component Catalog**: See `docs/components.md`

## Tech Stack
- Next.js 14 (App Router)
- React 18
- TypeScript (strict mode)
- Tailwind CSS
- React Query (TanStack Query)
- Jest + React Testing Library

## High-Level Standards

### Component Typing (REQUIRED)
All components must be fully typed:

```typescript
interface DocumentCardProps {
  documentId: string;
  onDelete?: (id: string) => Promise<void>;
  isLoading?: boolean;
}

export const DocumentCard: React.FC<DocumentCardProps> = ({
  documentId,
  onDelete,
  isLoading = false
}) => {
  // Component body
};
```

### Styling
- Tailwind classes only (no inline styles or CSS files)
- Mobile-first responsive design
- Dark mode support with `dark:` prefix

### Data Fetching
- Always use React Query (NOT useState + useEffect)
- Handle loading/error states explicitly
- Use suspense boundaries for Server Components

## Common Commands

```bash
npm test              # Run all tests
npm run lint          # ESLint and format check
npm run build         # Production build
npm run dev           # Development server
```

## Directory Structure

- `src/components/` - Reusable React components
- `src/pages/` - Page components (Next.js routing)
- `src/hooks/` - Custom React hooks
- `src/types/` - Shared TypeScript types
- `src/lib/` - Utilities and helpers
- See `.agents/reference/best-practices-react.md` for detailed patterns
```

**Component-specific `src/components/AGENTS.md`**:
```markdown
# src/components/AGENTS.md

## Component Library Guidelines

### Component Structure

✅ **Good** - See `DocumentCard.tsx`:

```typescript
interface DocumentCardProps {
  id: string;
  title: string;
  onDelete?: (id: string) => Promise<void>;
}

export const DocumentCard: React.FC<DocumentCardProps> = ({
  id,
  title,
  onDelete
}) => {
  const [isDeleting, setIsDeleting] = useState(false);
  
  const handleDelete = async () => {
    setIsDeleting(true);
    try {
      await onDelete?.(id);
    } finally {
      setIsDeleting(false);
    }
  };
  
  return (
    <div className="p-4 rounded-lg border border-gray-300 dark:border-gray-700">
      <h3 className="font-bold text-lg">{title}</h3>
      {onDelete && (
        <button
          onClick={handleDelete}
          disabled={isDeleting}
          className="mt-2 px-4 py-2 bg-red-500 text-white rounded"
        >
          Delete
        </button>
      )}
    </div>
  );
};
```

❌ **Avoid** - Inline styles, missing types:

```typescript
export const DocumentCard = ({ id, title, onDelete }) => {
  return (
    <div style={{padding: '1rem', border: '1px solid gray'}}>
      <h3>{title}</h3>
      <button onClick={() => onDelete(id)}>Delete</button>
    </div>
  );
};
```

### Data Fetching in Components

✅ **Good** - Using React Query:

```typescript
export const DocumentList: React.FC = () => {
  const { data: documents, isLoading } = useQuery(
    ['documents'],
    () => fetchDocuments(),
    { staleTime: 5 * 60 * 1000 }
  );

  if (isLoading) return <Spinner />;
  return (
    <div>
      {documents?.map(doc => (
        <DocumentCard key={doc.id} document={doc} />
      ))}
    </div>
  );
};
```

❌ **Avoid** - useState + useEffect (memory leaks, race conditions):

```typescript
export const DocumentList: React.FC = () => {
  const [documents, setDocuments] = useState<Document[]>([]);
  
  useEffect(() => {
    fetchDocuments().then(setDocuments);
  }, []);  // Missing dependency! Stale data risk.
  
  return <div>{documents.map(doc => ...)}</div>;
};
```

### Testing Components

Always test user interactions, not implementation:

```typescript
test('delete button calls onDelete', async () => {
  const onDelete = jest.fn();
  render(
    <DocumentCard id="1" title="Test" onDelete={onDelete} />
  );
  
  const deleteBtn = screen.getByRole('button', { name: /delete/i });
  fireEvent.click(deleteBtn);
  
  expect(onDelete).toHaveBeenCalledWith('1');
});
```

See `.agents/reference/testing.md` for full testing patterns.
```

---

### Example 3: Microservices Monorepo (EYQAB)

**Structure**:
```
ey-ai-platform-web/
├── AGENTS.md                          # Root (essential only)
├── .agents/
│   ├── handoff.md                     # Session continuity
│   └── reference/
│       ├── best-practices-async-python.md
│       ├── best-practices-asyncpg.md
│       ├── best-practices-temporal.md
│       ├── best-practices-age-graph-database.md
│       ├── best-practices-testing.md
│       ├── best-practices-multi-tenancy.md
│       └── style-guide.md
├── response-orchestration-service/
│   ├── AGENTS.md                      # FastAPI + Graph DB specifics
│   └── response_orchestration/
├── conversation-service/
│   ├── AGENTS.md                      # Chat service specifics
│   └── conversation_service/
├── client-portal/
│   ├── AGENTS.md                      # React + client app specifics
│   └── src/
├── administration-console/
│   ├── AGENTS.md                      # React + admin specifics
│   └── src/
├── temporal/
│   ├── AGENTS.md                      # Workflow orchestration
│   ├── document-worker/
│   │   ├── AGENTS.md                  # Document processing
│   │   └── temporal_document_worker/
│   ├── embedding-worker/
│   │   ├── AGENTS.md                  # Embedding generation
│   │   └── temporal_embedding_worker/
│   └── ros-api-worker/
│       ├── AGENTS.md                  # ROS API wrapper
│       └── temporal_ros_api_worker/
└── docs/
    ├── ARCHITECTURE.md
    ├── DEVELOPMENT.md
    └── database-schema.md
```

**Root AGENTS.md** - Minimal, links to everything:
```markdown
# AGENTS.md: EY AI Platform (EYQAB)

## Quick Navigation

### Learning Paths
- **New to project?** Start with ARCHITECTURE.md and LOCAL_DEVELOPMENT.md
- **Coding standards**: See `.agents/reference/style-guide.md`
- **Multi-tenant contracts**: See `.agents/reference/best-practices-multi-tenancy.md`

### By Service Type
- **FastAPI services**: See service-specific AGENTS.md (e.g., response-orchestration-service/AGENTS.md)
- **Temporal workers**: See temporal/AGENTS.md
- **React frontends**: See app-specific AGENTS.md (e.g., client-portal/AGENTS.md)

### By Technology
- **Python async/await**: `.agents/reference/best-practices-async-python.md`
- **Database (PostgreSQL)**: `.agents/reference/best-practices-asyncpg.md`
- **Graph database (Apache AGE)**: `.agents/reference/best-practices-age-graph-database.md`
- **Workflow orchestration**: `.agents/reference/best-practices-temporal.md`
- **Testing**: `.agents/reference/best-practices-testing.md`

## Universal Standards

### Type Hints (REQUIRED)
All Python functions and TypeScript components must have complete type hints.

### String Formatting
- Python: f-strings only
- TypeScript: Template literals only

### Multi-Tenant Awareness
All database queries MUST include tenant_id filtering. No exceptions.

See `.agents/reference/best-practices-multi-tenancy.md` for patterns.

## Common Commands

```bash
# Build and test
make test                     # All tests
make test m=response-orchestration  # Single service

# Local development
make krun                     # Start full local cluster
make kdown                    # Stop local cluster

# Port forwarding
make kp4                      # Forward all ports
```

## Getting Help

1. **Architecture**: See docs/ARCHITECTURE.md
2. **Local setup**: See LOCAL_DEVELOPMENT.md
3. **Active work**: See `.agents/handoff.md`
4. **Specific question**: Find service AGENTS.md or reference file
```

**Service-specific `response-orchestration-service/AGENTS.md`**:
```markdown
# response-orchestration-service/AGENTS.md

## Service Overview
Core API for response orchestration, knowledge graph operations, and document search.

## Tech Stack
- FastAPI
- SQLAlchemy 2.0 async
- PostgreSQL (relational) + Apache AGE (knowledge graphs)
- Qdrant (vector embeddings)

## Common Commands

```bash
# Test
make test m=response-orchestration

# Type check
mypy response_orchestration/

# Format
ruff format response_orchestration/
```

## Multi-Tenant Graph Queries

All Cypher queries MUST include tenant_id:

✅ **Good**:
```python
from response_orchestration.utils.cypher_escaping import CypherEscaping

query = """
  MATCH (d:Document {tenant_id: $tenant_id, name: $name})
  RETURN d
"""
params = {"tenant_id": tenant_id, "name": name}
result = await execute_cypher(query, params)
```

❌ **Wrong**:
```python
# Missing tenant_id - data leak!
query = "MATCH (d:Document {name: $name}) RETURN d"
```

## Database Patterns

Always use AsyncSession and await commits:

```python
async def get_document(doc_id: int, session: AsyncSession) -> Document:
    result = await session.execute(
        select(Document).where(Document.id == doc_id)
    )
    return result.scalar_one_or_none()

async def create_document(data: DocumentCreate, session: AsyncSession) -> Document:
    doc = Document(**data.model_dump())
    session.add(doc)
    await session.commit()  # Required!
    await session.refresh(doc)
    return doc
```

See `.agents/reference/best-practices-asyncpg.md` for full patterns.

## String Escaping in Cypher

Use CypherEscaping utility for special characters:

```python
from response_orchestration.utils.cypher_escaping import CypherEscaping

escaper = CypherEscaping()
escaped_name = escaper.escape_value("O'Reilly")  # "O\'Reilly"
```

See `.agents/reference/best-practices-age-graph-database.md` for examples.
```

**Temporal worker `temporal/AGENTS.md`**:
```markdown
# temporal/AGENTS.md

## Workflow Orchestration Principles

Temporal workflows orchestrate long-running operations:

### Determinism
Workflows must be deterministic: same inputs → same outputs always.

```python
# ✅ Good - Deterministic
@workflow.defn
async def document_processing_workflow(doc_id: str, tenant_id: str) -> ProcessResult:
    # Get input once, use consistently
    result = await workflow.execute_activity(
        fetch_document,
        args=[doc_id, tenant_id]
    )
    return result
```

### Activities for Non-Determinism
Use Activities for non-deterministic operations:

```python
@activity.defn
async def fetch_document(doc_id: str, tenant_id: str) -> Document:
    # Non-deterministic: API calls, DB queries, time-dependent operations
    async with get_session() as session:
        return await session.get(Document, doc_id)
```

### Tenant Context
Always pass tenant_id through workflow execution:

```python
result = await client.execute_workflow(
    document_processing_workflow,
    args=[doc_id, tenant_id],  # Tenant context in args
    id=f"{tenant_id}:{doc_id}",  # Tenant ID in workflow ID
    task_queue="document-processing"
)
```

See `.agents/reference/best-practices-temporal.md` for full patterns.

## Testing Workflows

Use temporal-test-client for deterministic testing:

```python
import pytest
from temporalite import start_temporalite

@pytest.fixture
async def temporal():
    async with start_temporalite() as server:
        yield server

@pytest.mark.asyncio
async def test_document_workflow(temporal):
    client = temporal.client
    result = await client.execute_workflow(
        document_processing_workflow,
        args=["doc-1", "tenant-1"],
        id="test-workflow"
    )
    assert result.status == "completed"
```
```

---

## Handoff Document for Context Continuity

Use `.agents/handoff.md` to maintain context between sessions without requiring full historical review:

```markdown
# Handoff: Active Work & Next Steps

**Last Updated**: 2025-12-31
**Current Focus**: Remote debugging for ROS service

## What Was Done

### Session 1 (Dec 30)
- ✅ Enabled remote debugging in response-orchestration Dockerfile
- ✅ Configured debugpy port forwarding in k8s deployment
- ✅ Created debug-manager.sh for pod breakpoint attachment

### Session 2 (Dec 31)
- ✅ Extended debugging to temporal workers (document-worker, embedding-worker)
- ✅ Created disable-debugging.sh for cleanup
- ✅ Tested breakpoint functionality in local k3d cluster

## What's Next

### In Progress
- Implement remote debugging for ros-api-worker
- Add gRPC debugging support (current: HTTP only)
- Document debugging workflow in DEBUGGING_K8s.md

### Blocked/Waiting
- None

### Key Decisions Made
- Use debugpy for all Python services (consistent)
- Port range: 5678-5700 (avoid conflicts with existing services)
- Opt-in activation (debugging disabled by default, enabled via script)

## Context for Next Session

### Files Modified
- `response-orchestration/Dockerfile` - Added debugpy RUN instruction
- `k8s/helm/response-orchestration/templates/deployment.yaml` - Debug port config
- `utils/dev/remote-debug/` - Debug management scripts (NEW)

### Critical Path
1. Complete ros-api-worker debugging (in progress)
2. Update AGENTS.md with debugging workflow
3. Test all worker services end-to-end
4. Create comprehensive debugging guide

### Known Issues
- None currently

### Useful Commands
```bash
# Enable debugging
./utils/dev/remote-debug/enable-debugging.sh response-orchestration

# Check debug status
./utils/dev/remote-debug/status.sh

# Cleanup
./utils/dev/remote-debug/cleanup-debug.sh
```
```

**Why this matters**:
- New agents (or fresh context windows) can continue work without starting from scratch
- Avoids repeating investigation or decisions
- Summarizes what's blocking and what's ready
- Links to modified files for quick reference

---

## Keeping Root AGENTS.md Concise

### What BELONGS in root AGENTS.md
✅ Build/test/lint commands
✅ High-level project overview
✅ Naming conventions (universal, apply everywhere)
✅ Critical gotchas (things that break the build)
✅ Links to specialized guidance
✅ Directory structure
✅ Development prerequisites

### What DOES NOT belong
❌ API endpoint details → Link to `api/docs/endpoints.md`
❌ Component APIs → Link to `frontend/docs/components.md`
❌ Database schema → Link to `docs/database-schema.md`
❌ Workflow definitions → Link to `temporal/docs/workflows.md`
❌ Service-specific patterns → Move to service `AGENTS.md`
❌ Long examples → Move to `.agents/reference/best-practices-*.md`

**Size target**: 300-500 lines (not 5,000+)

---

## Implementation Strategy

### Phase 1: Audit Current AGENTS.md (1-2 hours)
```bash
# Check current size
wc -l AGENTS.md                    # ~8,000 lines? Too big.

# Extract content by topic
grep -n "^## " AGENTS.md           # Identify sections
grep -n "^### " AGENTS.md          # Identify subsections
```

### Phase 2: Extract & Organize (2-4 hours)
1. **Identify core sections**: What's truly high-level?
2. **Group related guidance**: Testing → `testing.md`, Database → `best-practices-asyncpg.md`, etc.
3. **Create reference files** in `.agents/reference/`
4. **Create service AGENTS.md** files (one per major service)
5. **Create handoff.md** for active work

### Phase 3: Compose Root AGENTS.md (1 hour)
- Keep root to essential guidance only
- Add "Quick Navigation" section linking to specialized files
- Add "Directory Structure" for orientation

### Phase 4: Test & Validate (30 minutes)
- Verify agents can find guidance (test with actual agent tasks)
- Check for orphaned content (sections no longer referenced)
- Ensure no merge conflicts

---

## Example: Modularizing Your Project

**Current state**: Single 8,000-line AGENTS.md in root

**Target state**:
```
.agents/
├── handoff.md
└── reference/
    ├── best-practices-async-python.md
    ├── best-practices-asyncpg.md
    ├── best-practices-temporal.md
    ├── best-practices-age-graph-database.md
    ├── best-practices-testing.md
    ├── best-practices-kubernetes.md
    ├── style-guide.md
    ├── security.md
    └── performance.md
├── AGENTS.md (300-400 lines, root only)
├── api/
│   └── AGENTS.md (API-specific guidance)
├── frontend/
│   └── AGENTS.md (Frontend-specific guidance)
├── services/
│   ├── response-orchestration/
│   │   └── AGENTS.md (service-specific)
│   ├── conversation-service/
│   │   └── AGENTS.md
│   └── ... (other services)
└── temporal/
    └── AGENTS.md (workflow-specific)
```

**Benefits**:
- Root AGENTS.md becomes maintainable (merge conflicts rare)
- Agents get relevant context without noise
- Easy to update one domain (e.g., testing) without affecting others
- Team specialization clear (who owns which guidance)

---

## Excluding AGENTS.md from Tool Indexing

If a tool (like some code indexers) has strict limits on file size, exclude large AGENTS.md files:

### `.gitignore`-style exclusion
```
# .augmentignore (for Augment Code AI)
AGENTS.md
.agents/reference/**

# .cursorrules
# (Cursor always includes these files, no exclusion)

# Factory.ai Droid
# (Respects character limits, applies sensible truncation)
```

### Tool-Specific Configuration
```json
// .codegen.json (for code generation tools)
{
  "exclude": [
    "AGENTS.md",
    ".agents/reference/**"
  ],
  "maxFileSize": 50000
}
```

---

## Project-Specific Considerations for EY AI Platform

The EY AI Platform (EYQAB) is a complex monorepo with distinct challenges that benefit from specific AGENTS.md patterns.

### Multi-Service Architecture Considerations

**Root AGENTS.md should include**:
- Build/test commands for each service type (FastAPI, Next.js, Temporal)
- Service communication patterns (REST APIs, RabbitMQ events, Temporal workflows)
- Dependency management per service (Poetry, npm, pyproject.toml)
- Cross-service conventions (naming, error handling, logging)

**Service-specific AGENTS.md files should include**:
- Technology stack details (FastAPI with Pydantic, Next.js with React Query, Temporal Activities)
- Service-level patterns (database layer, API endpoints, components)
- Service-specific gotchas and trade-offs
- Examples from actual codebase (document-worker patterns, ROS integration, embedding generation)

**Example snippet for root AGENTS.md**:
```markdown
## Service Architecture

This is a microservices monorepo with:
- **Python Services**: FastAPI-based (response-orchestration, conversation-service, model-service, etc.)
- **Temporal Workers**: Async workflow execution (document-worker, embedding-worker, ros-api-worker, etc.)
- **Frontend Apps**: Next.js React (client-portal, administration-console, tprm-assistant)
- **Message Queue**: RabbitMQ for event-driven communication
- **Databases**: PostgreSQL (relational), Apache AGE (graphs), Qdrant (vectors)

For service-specific patterns, see the service's own AGENTS.md (e.g., response-orchestration-service/AGENTS.md)
```

### Multi-Tenant Awareness

EYQAB is a multi-tenant platform. This affects AGENTS.md guidance at every level:

**Root AGENTS.md critical rule**:
```markdown
## Multi-Tenant Contracts

All database queries MUST include tenant_id filtering:

❌ WRONG: SELECT * FROM documents WHERE user_id = $1
✅ RIGHT: SELECT * FROM documents WHERE tenant_id = $2 AND user_id = $1

Why: Prevents data leakage between tenants. No exceptions.

See `.agents/reference/best-practices-asyncpg.md` for multi-tenant query patterns.
```

**Service-specific AGENTS.md examples**:

For response-orchestration-service:
```markdown
## Multi-Tenant Graph Queries

All Cypher queries must include tenant_id for data isolation:

✅ RIGHT:
MATCH (d:Document {tenant_id: $tenant_id, name: $name})
RETURN d

❌ WRONG:
MATCH (d:Document {name: $name})
RETURN d  // Any tenant can access this!
```

For conversation-service:
```markdown
## Tenant Isolation in Conversations

- Conversation endpoints must verify conversation.tenant_id matches request context
- Never return conversations without tenant_id check
- Test multi-tenant scenarios explicitly
```

**Reference file to create**: `.agents/reference/best-practices-multi-tenancy.md`
- Tenant_id extraction and validation patterns
- Common multi-tenant pitfalls (shared state, cache invalidation)
- Testing multi-tenant code
- Auditing tenant data access

### Temporal Workflow Patterns

Add to `temporal/AGENTS.md`:
```markdown
## Workflow Principles

- Keep workflows deterministic (same inputs → same outputs)
- Use Activities for non-deterministic operations (API calls, database queries, async I/O)
- Always include tenant_id in workflow context
- Implement proper error handling with exponential backoff
- Test workflows with temporal-test-client

See `temporal/document-worker/AGENTS.md` for document processing specifics.
```

### Graph Database (Apache AGE) Patterns

Add to `.agents/reference/best-practices-age-graph-database.md`:
```markdown
## Cypher Query Patterns

### Multi-Tenant Safety
Always include tenant_id in WHERE clause:

MATCH (d:Document {tenant_id: $tenant_id})
WHERE d.name = $name
RETURN d

### String Escaping
Use CypherEscaping utility for special characters:

from response_orchestration.utils.cypher_escaping import CypherEscaping
escaped = CypherEscaping.escape_value("O'Reilly")  // Returns: O\'Reilly

### Relationship Queries
Always specify relationship types for performance:

MATCH (d:Document {tenant_id: $tenant_id})-[:RELATED_TO]->(c:Concept)
RETURN d, c
```

---

## Common Pitfalls & Solutions

### Pitfall 1: Too Verbose Root AGENTS.md

❌ **WRONG**: 5,000-line AGENTS.md with everything mixed together
```
AGENTS.md (lines 1-50):   Project overview
AGENTS.md (lines 51-500):  Python conventions
AGENTS.md (lines 501-1500): React patterns
AGENTS.md (lines 1501-2000): Testing strategies
AGENTS.md (lines 2001-3000): Database patterns
... [continues]
```

Problem:
- Agents receive irrelevant context
- File becomes maintenance burden
- Merge conflicts inevitable
- Impossible to scan for specific guidance

✅ **RIGHT**: Root keeps only essential guidance (300-400 lines), links to everything else
```
AGENTS.md (1-50):   Quick navigation links
AGENTS.md (51-100): High-level standards (naming, type hints, required conventions)
AGENTS.md (101-150): Common commands
AGENTS.md (151-300): Getting started
```

**Solution**: Extract domain guidance to `.agents/reference/` and service-specific files. Use quick navigation links.

---

### Pitfall 2: Duplicating Guidance Across Files

❌ **WRONG**: Same guidance in multiple places
```
root/AGENTS.md:    "Use async/await for all I/O operations. Always use await..."
api/AGENTS.md:     "Use async/await for all I/O operations. Always use await..."
services/AGENTS.md: "Use async/await for all I/O operations. Always use await..."
temporal/AGENTS.md: "Use async/await for all I/O operations. Always use await..."
```

Problem:
- Guidance gets out of sync
- Updates in one place don't propagate
- Difficult to track single source of truth
- Increases maintenance burden

✅ **RIGHT**: Link to central reference; only add context-specific guidance
```
root/AGENTS.md:    "For async patterns, see `.agents/reference/best-practices-async-python.md`"
api/AGENTS.md:     "API-specific async patterns: Always include proper error handling for endpoints"
services/AGENTS.md: "Service-level async patterns: Use connection pooling for databases"
temporal/AGENTS.md: "Workflow async patterns: Never use async I/O in workflow code (use activities)"
```

**Solution**: Single source of truth in reference file. Service files only add context-specific guidance.

---

### Pitfall 3: Outdated or Stale Information

❌ **WRONG**: Guidance references deprecated patterns or old library versions
```
"Use SQLAlchemy 1.3 with sync sessions"  # But project migrated to SQLAlchemy 2.0 async
"Store secrets in .env file"             # But project switched to Vault
"Use class-based views"                  # But project uses functional components
```

Problem:
- Agents follow outdated patterns
- Code generated doesn't align with project
- Creates review friction
- Wastes refactoring effort

✅ **RIGHT**: Update guidance immediately when patterns change
```
# When SQLAlchemy 2.0 migration happens:
# Update: .agents/reference/best-practices-asyncpg.md
# Update: response-orchestration-service/AGENTS.md
# Remove: Outdated sync examples

# Commit message: "docs(AGENTS.md): Update for SQLAlchemy 2.0 async migration"
```

**Solution**: Review and update AGENTS.md during every significant tech upgrade. Add dates to guidance when appropriate.

---

### Pitfall 4: Contradictory Rules

❌ **WRONG**: Conflicting guidance confuses agents
```
Root AGENTS.md:       "Use async everywhere"
Database guide:       "Use sync SQLAlchemy for blocking operations"
Python guide:         "All I/O must be async"
Service AGENTS.md:    "Use blocking calls in activities"
```

Problem:
- Agents don't know which rule to follow
- Generated code inconsistent
- More code review back-and-forth needed

✅ **RIGHT**: Clear, specific guidance with context
```
Root AGENTS.md:       "Use async for I/O operations"

Python async guide:   "Use async/await for all I/O: HTTP, database, file, queue operations"

Service database guide: "Database I/O in services: AsyncSession with await (SQLAlchemy 2.0 async)"

Temporal guide:       "Workflow code must never call async directly. Use Activities for I/O."

Example in Temporal:
@activity.defn
async def fetch_data(id: str) -> Data:
    # Async I/O is safe in Activities
    async with session() as s:
        return await s.get(...)

@workflow.defn
async def process(id: str) -> Result:
    # In workflow: use activity, NOT direct async I/O
    data = await workflow.execute_activity(fetch_data, args=[id])
    return process(data)
```

**Solution**: Provide complete context, not just the rule. Explain when to deviate and why.

---

### Pitfall 5: Nested AGENTS.md Too Granular

❌ **WRONG**: Too many AGENTS.md files (50+), hard to navigate
```
app/
├── AGENTS.md           # High-level
├── components/
│   ├── AGENTS.md       # Components
│   ├── buttons/
│   │   └── AGENTS.md   # Buttons (too specific)
│   └── forms/
│       └── AGENTS.md   # Forms (too specific)
├── utils/
│   ├── AGENTS.md       # Utils
│   ├── api/
│   │   └── AGENTS.md   # API utils (too specific)
│   └── validation/
│       └── AGENTS.md   # Validation utils (too specific)
```

Problem:
- Agents spend time finding relevant guidance
- Hierarchy is confusing
- Maintenance burden increases with each file
- Duplication across many small files

✅ **RIGHT**: Only AGENTS.md at major boundaries
```
.agents/
├── reference/
│   └── best-practices-*.md     # Domain-specific guidance

app/
├── AGENTS.md                   # Root (highest level)
├── components/
│   ├── AGENTS.md               # Scope: all components
│   └── ButtonCard.tsx          # No AGENTS.md needed
├── utils/
│   └── helpers.ts              # No AGENTS.md needed

services/
├── AGENTS.md                   # Scope: all services
├── response-orchestration/
│   ├── AGENTS.md               # Scope: this service
│   └── routers/
│       └── document_router.py  # No AGENTS.md needed
```

**Solution**: Use 2-3 levels max:
1. Root AGENTS.md (project-wide)
2. Major boundaries AGENTS.md (service, app, layer)
3. Reference files for domains (testing, database, styling)

Never go deeper than service/module level.

---

### Pitfall 6: No Examples or Code References

❌ **WRONG**: Rules without examples
```
"Use proper async patterns"
"Write type-safe code"
"Follow clean architecture principles"
```

Problem:
- Guidance is vague and subjective
- Agents don't know what "proper" or "clean" means
- Review becomes subjective ("I know it when I see it")

✅ **RIGHT**: Rules with concrete examples
```
"Use proper async patterns - See `services/document_service.py` for good pattern (lines 45-78)"

"Write type-safe code - Example:
  ✅ async def get_user(id: int) -> Optional[User]:
  ❌ async def get_user(id): "

"Follow clean architecture - API in routers/, business logic in services/, data access in repositories/
 See `response-orchestration-service/` for working example"
```

**Solution**: Always provide file references, code snippets, or real examples. Point to exemplary code in the codebase.

---

### Pitfall 7: Outdated Handoff Document

❌ **WRONG**: handoff.md from 2 months ago, not updated
```
Last Updated: October 15
Current session: December 31
# handoff.md still shows October context
```

Problem:
- Next agent starts from stale context
- Wasted effort re-investigating completed work
- No visibility into blocked issues
- Lost institutional knowledge

✅ **RIGHT**: Updated after every significant session
```bash
# Before committing major work:
# Update .agents/handoff.md with:
# - What was completed
# - What's in progress
# - What's blocked and why
# - Critical next steps
# - Key decisions made

# Commit together:
git add AGENTS.md .agents/handoff.md
git commit -m "docs(AGENTS.md,handoff): [update description]"
```

**Solution**: Make updating `.agents/handoff.md` part of your commit checklist. Keep it current.

---

### Pitfall 8: No "Quick Navigation" Section

❌ **WRONG**: Agents have to scroll through entire file to find guidance
```
AGENTS.md starts with 100 lines of history before getting to anything useful
No table of contents
No links to reference files
```

Problem:
- Context wasted on irrelevant history
- Agents can't quickly find what they need
- Reduced effectiveness of AGENTS.md

✅ **RIGHT**: "Quick Navigation" at the top with clear sections
```markdown
# AGENTS.md: Project Name

## Quick Navigation
- **New to project?** Start with ARCHITECTURE.md
- **Python patterns**: See `.agents/reference/best-practices-async-python.md`
- **React components**: See `.agents/reference/best-practices-react.md`
- **Database queries**: See `.agents/reference/best-practices-asyncpg.md`
- **Testing**: See `.agents/reference/testing.md`
- **Active work**: See `.agents/handoff.md`

## Universal Standards
[High-level rules]

## Common Commands
[Essential build/test commands]

## Getting Started
[New contributor? Start here]
```

**Solution**: Start every AGENTS.md with quick navigation. Lead with links to specialized guidance.

---

## Maintenance Checklist

When updating AGENTS.md:

- [ ] Root AGENTS.md is ≤ 500 lines
- [ ] All guidance is referenced or externalized
- [ ] Service-specific patterns in service `AGENTS.md` files
- [ ] Experimental/ongoing work documented in `.agents/handoff.md`
- [ ] No duplication (use links instead)
- [ ] All links are valid and up-to-date
- [ ] Nested AGENTS.md files follow "closest wins" pattern
- [ ] No merge conflicts expected (small, focused changes)

---

## Using Good/Bad Examples Effectively

Rather than just stating rules, show concrete examples from your codebase:

### Root AGENTS.md Style Guide

```markdown
## Code Style Examples

### Database Queries (AsyncPG)
✅ **Good** - See `response-orchestration-service/services/document_service.py` for pattern:
```python
result = await session.execute(
    select(Document).where(Document.tenant_id == tenant_id)
)
documents = result.scalars().all()
```

❌ **Avoid** - Legacy pattern in deprecated files:
```python
# Don't do this - no tenant check!
documents = await session.query(Document).all()
```

### Graph Queries (Cypher)
✅ **Good** - See `response-orchestration-service/routers/graph_router.py`:
```cypher
MATCH (d:Document {tenant_id: $tenant_id})
WHERE d.name = $name
RETURN d
```

❌ **Avoid** - String concatenation:
```cypher
query = f"MATCH (d:Document {{name: '{name}'}}) RETURN d"
```

### React Components
✅ **Good** - See `client-portal/src/components/DocumentCard.tsx`:
- Fully typed props interface
- Use React Query for data fetching
- Tailwind classes only

❌ **Avoid** - See `legacy_components/UserProfile.tsx`:
- Inline styles
- useState for server data
- Missing TypeScript types
```

### Service-Specific AGENTS.md Examples

For `response-orchestration-service/AGENTS.md`:
```markdown
## Dependency Injection Patterns

✅ **Good** - See `routers/tenant_router.py` for clean pattern:
```python
@router.get("/tenants/{tenant_id}")
async def get_tenant(
    tenant_id: str,
    session: AsyncSession = Depends(get_session),
    auth: AuthContext = Depends(get_auth_context)
):
    # session and auth are injected automatically
    pass
```

❌ **Avoid** - Global state:
```python
global_session = SessionLocal()  # NO! Not thread-safe
```

## Good/Bad Examples Pattern

When documenting a convention, follow this template in your AGENTS.md files:

```markdown
### [Topic]

**Why**: [Explain the principle]

✅ **Good Example**:
[Code snippet]
Location: `path/to/good/example.py`

❌ **Bad Example**:
[Code snippet]
Location: `path/to/bad/example.py` (or "avoid entirely")

**When to Deviate**: [If there are exceptions, explain them]
```

This format:
- Makes the rule concrete and actionable
- Links to actual codebase examples
- Reduces ambiguity (agents can reference real files)
- Provides precedent for future decisions

---

## Quick Wins: Starting Your Modularization

**If you have 1 hour**:
1. Create `.agents/handoff.md` and document current work
2. Extract "Common Mistakes & Gotchas" into `.agents/reference/gotchas.md`
3. Add "Quick Navigation" section to root AGENTS.md

**If you have 3 hours**:
1. Modularize all reference content (`.agents/reference/best-practices-*.md`)
2. Create service AGENTS.md files (start with 3-5 major services)
3. Update root to link to everything
4. Commit with clear message (helps reviewers understand changes)

**If you have a day**:
1. Complete full modularization (all services, all domains)
2. Set up agents-md CLI tool (if team size > 5 people)
3. Create maintenance guide for team
4. Update AGENTS.md itself to document this structure

---

## Related Guidance

- **In AGENTS.md**: See "Maintaining AGENTS.md" section for how this document evolves
- **In .agents/reference/**: See `best-practices-agents-md.md` for deeper patterns
- **For Factory.ai**: This approach supports all Factory tools (droids, skills, commands)

---

## Summary

**Large AGENTS.md files don't scale.** The solution:

1. **Modularize** - Break into focused, domain-specific files
2. **Hierarchize** - Root → Specialized → Service-level
3. **Externalize** - Link to docs instead of embedding
4. **Document Continuity** - Use handoff.md for session transitions
5. **Keep Root Concise** - 300-500 lines of essential guidance only

With this approach:
- ✅ Merge conflicts drop 80%
- ✅ Agents get relevant context (no noise)
- ✅ Easy to maintain (each expert owns their domain)
- ✅ Scales to 50+ microservices
- ✅ Compatible with all Factory.ai tools

---

**Last Updated**: 2025-12-31
**Applies To**: Projects using AGENTS.md standard + Factory.ai Droid
**Status**: Complete (ready for implementation)
