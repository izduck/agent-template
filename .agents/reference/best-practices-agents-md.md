# Best Practices: Writing Effective AGENTS.md Files

**Date**: December 31, 2025
**Purpose**: Foundational guide for writing, maintaining, and evolving AGENTS.md files
**For**: Single projects, teams building their first AGENTS.md, teams improving existing files
**Prerequisite**: None
**See Also**: 
- `best-practices-agents-md-structure.md` (templates and structural reference)
- `best-practices-agents-md-scaling.md` (scaling patterns for large monorepos)

---

## What is AGENTS.md?

AGENTS.md is an emerging open standard adopted by 20,000+ repositories on GitHub that serves as a "README for AI coding agents." It provides a predictable location for AI agents to find context, instructions, and project-specific conventions. Unlike user-facing README files, AGENTS.md is optimized for machine consumption while remaining human-readable.

**Key Benefits:**
- **Persistent memory**: Instructions survive across sessions and agents
- **Standardization**: Works across 20+ AI coding tools (Cursor, Claude, Copilot, Factory, etc.)
- **Immediate feedback**: Changes take effect in the next agent interaction
- **Version controlled**: Track and evolve agent instructions alongside code
- **Hierarchical**: Nested AGENTS.md files allow package-specific guidance

**Key Difference from README.md:**
- **README.md** explains your project to humans (what it does, how to contribute, setup instructions)
- **AGENTS.md** teaches AI agents how to work effectively on your project (setup commands, testing approach, coding conventions, project-specific knowledge)

---

## 1. What Makes a Great AGENTS.md File

### 1.1 Core Philosophy

Think of AGENTS.md as **training an employee, not programming a bot**. You're not writing logic; you're transferring knowledge.

The file should:
- Capture tribal knowledge senior engineers carry
- Provide precise, actionable guidance
- Evolve organically as the project grows
- Be concise yet comprehensive

**The Meta-Rule:**
> When you repeat an instruction to the agent twice, it belongs in AGENTS.md

### 1.2 Essential Characteristics

#### **Brevity Over Completeness**
- Keep it short and scannable
- Lead with what matters most
- Avoid encyclopedia-length documentation
- Add rules the second time you see the same mistake

#### **Concrete Over Abstract**
- Use exact commands, not descriptions
- Point to real files that show best patterns
- Include specific file paths and examples
- Provide file-scoped commands when possible

#### **Actionable Instructions**
- Commands should be copy-pasteable
- Instructions should be verifiable
- Guidance should be enforceable
- Preferences should be explicit

#### **Living Documentation**
- Update alongside code changes
- Add to it iteratively based on agent behavior
- Remove obsolete rules
- Treat it as a single source of truth

### 1.3 Three Core Principles

**1. Update It Incrementally**
Don't write AGENTS.md once and forget it. As you work with the agent:
- When you find yourself repeating an instruction, add it to AGENTS.md
- When the agent makes the same mistake twice, document the fix
- When you discover a new workflow, capture it immediately

**2. Be Explicit About Context**
Agents work best when they understand:
- Why a convention exists (not just what it is)
- When to deviate (if ever)
- Dependencies and side effects

**3. Keep It Maintainable**
AGENTS.md should be:
- Easy to scan (good heading structure)
- Not huge (focus on what AI agents need, not exhaustive documentation)
- Version-controlled (so you track why conventions changed)

---

## 2. File Location and Hierarchy

### 2.1 Location Strategy

AGENTS.md files use a cascading discovery pattern (like `.gitignore` or `.eslintrc`):

```
project-root/
├── AGENTS.md                     # Global project guidance
├── src/
│   ├── components/
│   │   └── AGENTS.md            # Component-specific guidance (optional)
│   └── utils/
│       └── AGENTS.md            # Utils-specific guidance (optional)
└── tests/
    └── AGENTS.md                # Testing-specific guidance (optional)
```

When an agent edits a file, it loads instructions in precedence order:
1. Nearest AGENTS.md to the file being edited
2. Parent directory AGENTS.md
3. Continue up to project root AGENTS.md

### 2.2 Monorepo Strategy

For monorepos (like EY AI Platform), consider hierarchical AGENTS.md:

```
/AGENTS.md (root - general guidelines)
/response-orchestration-service/AGENTS.md (FastAPI-specific)
/administration-console/AGENTS.md (Next.js + admin patterns)
/client-portal/AGENTS.md (Next.js + client patterns)
/temporal/AGENTS.md (Temporal workflow patterns)
/temporal/document-worker/AGENTS.md (document processing specifics)
```

### 2.3 Tool Compatibility

These tools automatically read AGENTS.md:
- GitHub Copilot (coding agent)
- Cursor
- Factory Droids
- VS Code (Copilot)
- Claude Code
- Gemini CLI
- Aider
- OpenAI Codex

For legacy tools or additional support:
```bash
# Create symlinks
ln -s AGENTS.md .cursorrules
ln -s AGENTS.md CLAUDE.md
ln -s AGENTS.md .github/copilot-instructions.md
```

---

## 3. Standard Structure and Sections

### 2.1 Common Section Breakdown

Based on analysis of successful AGENTS.md files, the following sections provide comprehensive coverage:

#### **1. Project Overview** (Optional but helpful)
- Brief description of what the project does
- Key architectural decisions
- Tech stack summary

#### **2. Build & Test Commands** (Critical)
- Exact commands for building
- Testing commands (full suite and single file)
- Linting and formatting commands
- Type-checking commands

**Best Practice**: Prefer file-scoped commands over project-wide ones
```markdown
## Commands

# Type check a single file
poetry run mypy path/to/file.py

# Format a single file
poetry run ruff format path/to/file.py

# Lint a single file
poetry run ruff check --fix path/to/file.py

# Run specific test file
poetry run pytest path/to/test_file.py

# Full build (use sparingly)
make build-all
```

#### **3. Project Structure** (High Value)
- Key directories and their purposes
- Where to find critical files (routes, config, tokens)
- Package organization
- Data flow overview

```markdown
## Project Structure
- `response-orchestration-service/`: Main API orchestrating responses
- `temporal/`: Workflow orchestration (document-worker, embedding-worker, sentry-worker)
- `administration-console/`: Admin portal (Next.js)
- `client-portal/`: Customer portal (Next.js)
- Backend services use FastAPI + SQLAlchemy
- Frontend apps use Next.js + TypeScript + Tailwind CSS
```

#### **4. Coding Standards & Conventions** (Critical for Consistency)
- Language-specific style guidelines
- Naming conventions
- Code organization patterns
- Modern language feature preferences

#### **5. Do's and Don'ts** (Most Impactful Section)
- Clear, actionable preferences
- Version-specific guidance
- State management choices
- Component/module patterns

```markdown
### Do
- Use SQLAlchemy 2.0 async patterns
- Use pytest style functions, not unittest classes
- Use Pydantic v2 for validation
- Use poetry for dependency management
- Default to small components and focused modules
- Default to small diffs and files
- Write tests for all new features
- Use type hints everywhere
- Prefer async/await over sync operations

### Don't
- Don't use lazy loading in SQLAlchemy (causes N+1 queries)
- Don't hard-code configuration values
- Don't add heavy dependencies without approval
- Don't skip type checking or linting
- Don't write throwaway test scripts (write proper tests)
- Don't use outdated FastAPI patterns (use Depends properly)
- Don't mutate shared state
```

#### **6. Good and Bad Examples** (Reduces Drift)
- Point to exemplary files to copy
- Call out legacy patterns to avoid
- Provide templates for common patterns

```markdown
## Good and Bad Examples
- Avoid: class-based views in `legacy_api.py`
- Prefer: dependency injection pattern in `services/document_service.py`
- Forms: copy `schemas/document_schema.py` for validation patterns
- API endpoints: follow pattern in `routers/tenant_router.py`
- Temporal workflows: copy structure from `temporal/document-worker/workflows/ingestion.py`
```

#### **7. Testing Instructions** (Enforces Quality)
- Testing philosophy (TDD, test-first mode)
- Where tests live
- How to run tests
- Coverage requirements

```markdown
## Testing Instructions
- All tests in `tests/` directory mirroring source structure
- Write pytest-style functions, not unittest classes
- Use fixtures over setup/teardown
- Run tests before committing: `make test` or `poetry run pytest`
- Maintain 80%+ coverage
- For bugs: write failing test first, then fix
- Mock external dependencies (databases, APIs, queues)
```

#### **8. Safety and Permissions** (Prevents Surprises)
```markdown
## Safety and Permissions

Allowed without prompt:
- Read files, list directories
- Run single-file linting/formatting
- Run single test files
- View logs and database schema

Ask first:
- Installing packages (poetry add, npm install)
- Git push operations
- Deleting files or directories
- Running full build or integration tests
- Modifying infrastructure files (k8s, terraform)
- Database migrations
```

#### **9. API Documentation** (For Data Integration)
- Where API docs live
- Key endpoints and their usage
- Typed client locations
- Authentication patterns

#### **10. Git Workflow** (Ensures Consistency)
- Branch naming conventions
- Commit message format
- PR requirements
- Pre-commit expectations

```markdown
## Git Workflow
- Branch: `<type>/iz/<ticket-id>-description` (e.g., `feature/iz/UAP-1234-add-oauth`)
- Commits: `<type>(UAP-XXXX,scope): description` (conventional commits)
- Types: feat, fix, docs, test, refactor, chore
- PR checklist: tests pass, lint clean, type check green, small focused diff
```

#### **11. When Stuck** (Escape Hatch)
```markdown
## When Stuck
- Ask clarifying questions rather than guessing
- Propose a short plan for approval
- Open a draft PR with notes for discussion
- Do not push large speculative changes
- Reference relevant documentation
- Check existing patterns in codebase first
```

---

## 4. Common Mistakes to Avoid

### ❌ Too Verbose or Generic

**Problem**: Vague rules don't guide agents effectively

```markdown
// WRONG
"Write good code"
"Follow clean architecture"
```

**Better**:
```markdown
// GOOD
"Use pytest-style functions (not unittest classes). Example: `tests/services/test_document_service.py`"
"API in routers/, business logic in services/, data access in repositories/. See: response-orchestration-service/"
```

---

### ❌ No Examples or File References

**Problem**: Agents don't know what you mean

```markdown
// WRONG
"Follow testing best practices"
```

**Better**:
```markdown
// GOOD
"Write pytest-style functions. See `tests/services/test_document_service.py` for pattern"
```

---

### ❌ Contradictory or Outdated Rules

**Problem**: Stale guidance confuses agents

```markdown
// WRONG
"Use async everywhere" + later "Use sync SQLAlchemy"
"Use class-based views" (if project switched to functional views)
```

**Better**:
```markdown
// GOOD
"Use async for I/O operations. SQLAlchemy async session in `database.py`"
"Keep AGENTS.md current. Update whenever tech stack changes."
```

---

### ✅ What TO Do

- Make commands copy-pasteable
- Point to real files showing best patterns
- Explain why a rule exists (not just what)
- Update AGENTS.md whenever conventions change
- Keep it scannable with good heading structure

---

## 5. The Feedback Loop and Maintenance

### 5.1 Evolutionary Development

AGENTS.md improves over time through this feedback loop:

1. **Observe**: Notice repeated mistakes or patterns in agent behavior
2. **Capture**: Ask the agent to update AGENTS.md with the finding
3. **Iterate**: Next session, agent has this guidance built-in
4. **Verify**: Confirm the agent follows the new guidance

### 5.2 Questions to Ask Yourself

- What instructions do I repeat most?
- What mistakes does the agent make repeatedly?
- What conventions are non-obvious to newcomers?
- What would save the agent (and future humans) time?

### 5.3 Example Evolution

```markdown
// Week 1: Initial AGENTS.md
## Testing
- Write pytest tests

// Week 2: Agent keeps using unittest; add detail
## Testing
- Write all tests as pytest-style functions (not unittest classes)
- Use fixtures with @pytest.fixture decorator
- Use assert statements directly, not self.assertEqual

// Week 3: Agent creates throwaway test scripts; refine further
## Testing
- Never create temporary test files (test_quick.py, quick_check.py)
- All verification must be proper tests in tests/ directory
- Even "quick checks" should be permanent tests that provide ongoing value
```

### 5.4 Recommended Maintenance Schedule

- **Weekly**: Review agent-generated code for convention violations
- **Bi-weekly**: Update AGENTS.md with new patterns or corrections
- **Monthly**: Team review of AGENTS.md effectiveness
- **Quarterly**: Comprehensive audit and refactor

---

## 6. Practical Examples

### 6.1 Python Data Processing Project

```markdown
# AGENTS.md

## Project Context
This project processes large CSV files and exports analytics to Postgres.
Core library: pandas, sqlalchemy, pydantic

## Setup
- Dependencies: `pip install -r requirements.txt`
- Database: `python scripts/init_db.py`
- Test: `pytest tests/ -v`

## Python Style
- Type hints required for all functions
- Docstrings: Google style with Args/Returns
- Format strings: f-strings only
- Max line length: 88 characters (Black default)

## Testing
- Write pytest-style functions (not classes)
- Test file: `tests/module/test_foo.py` mirrors `src/module/foo.py`
- Always test edge cases: empty input, None values, large datasets

## Database Rules
- Never use raw SQL; always use SQLAlchemy ORM
- Always specify explicit column names in SELECT (no SELECT *)
- Never modify test fixtures; create new ones
- Transactions must commit explicitly

## Common Mistakes
- CSV reading without encoding='utf-8': WRONG
- Pandas merge without specifying keys: WRONG
- Hardcoding database credentials: WRONG
```

### 6.2 React Frontend Project

```markdown
# AGENTS.md

## Project Stack
Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS, React Query

## Setup
- Dependencies: `npm install`
- Development: `npm run dev`
- Build: `npm run build && npm run start`
- Tests: `npm test -- --coverage`

## Component Structure
- Components in `src/components/`
- Pages in `src/app/`
- Utilities in `src/lib/`
- Hooks in `src/hooks/`
- Types in `src/types/`

## TypeScript Requirements
- All components must be fully typed
- No `any` types (use `unknown` if unsure)
- Props interface: `interface ComponentProps { ... }`
- Exported types: use `export type`, not `export interface`

## React Conventions
- Functional components only (no class components)
- Custom hooks for reusable logic
- Use React Query for all data fetching (not fetch/axios directly)
- Never useState for server-synced state

## Styling
- Tailwind classes only (no CSS files except globals)
- Responsive: mobile-first (sm: md: lg: prefixes)
- Dark mode: use `dark:` prefix classes
- No inline styles

## Testing with Jest/React Testing Library
- Test user interactions, not implementation
- Use `render()` and `screen` for queries
- No snapshot tests (brittle)
- Each test isolated: don't depend on execution order
```

### 6.3 Multi-Language Monorepo

```markdown
# AGENTS.md - Root Level

## Monorepo Structure
```
├── backend/        (Python microservices)
├── frontend/       (React/Next.js)
├── shared/         (Shared types, utilities)
└── docs/          (Architecture documentation)
```

Each subdirectory may have its own AGENTS.md for specific guidance.

## General Rules (All Languages)
- Never commit environment files (.env, secrets)
- All tests must pass before opening PR: `npm run test:all`
- Documentation: Update docs/ when changing APIs
- Version control: One concern per commit

## Cross-Service Communication
- Backend → Frontend via REST API (OpenAPI-documented)
- Frontend → Backend: Always use type-safe clients generated from OpenAPI
- Avoid tight coupling: Use event streams for non-critical updates

## Database Migrations
- Python: Use Alembic for schema changes
- JavaScript: Use Prisma migrations
- Always test migrations on staging first
- Never write raw SQL; use ORM tools
```

---

## 7. Python-Specific Best Practices

Based on the C# template and adapted for Python ecosystems:

### 7.1 Type Hints and Validation
```markdown
## Type Hints
- Use type hints on all public functions and methods
- Use strict mypy configuration
- Prefer Pydantic models for validation and serialization
- Use `typing` module for complex types (Union, Optional, Literal, etc.)
- Consider using `typing_extensions` for newer features
```

### 7.2 Async Patterns
```markdown
## Async Patterns
- Use `async`/`await` for I/O-bound operations
- Accept `CancellationToken` equivalent (asyncio.Event) for long operations
- Use `async with` for async context managers
- Prefer `asyncio.gather()` for concurrent operations
- Use `asyncio.TaskGroup` (Python 3.11+) for structured concurrency
```

### 7.3 Dependency Management
```markdown
## Dependency Management
- Use Poetry for Python projects
- Check `pyproject.toml` for existing dependencies
- Keep dependencies minimal and justified
- Pin versions in production, flexible in development
- Document why each major dependency is needed
```

### 7.4 Modern Python Features
```markdown
## Modern Python Features (3.11+)
- Use match/case for complex conditionals
- Use | for Union types (str | None instead of Optional[str])
- Use dataclasses or Pydantic models for data structures
- Use pathlib.Path for file operations
- Prefer f-strings for formatting
- Use structural pattern matching where appropriate
```

---

## 8. Maintenance and Evolution

### 8.1 The Feedback Loop

AGENTS.md improves over time through this feedback cycle:

1. **Observe**: Notice repeated mistakes or patterns in agent behavior
2. **Capture**: Ask the agent to update AGENTS.md with the finding
3. **Iterate**: Next session, agent has this guidance built-in
4. **Verify**: Confirm the agent follows the new guidance

### 8.2 Questions to Ask Yourself

- What instructions do I repeat most?
- What mistakes does the agent make repeatedly?
- What conventions are non-obvious to newcomers?
- What would save the agent (and future humans) time?

### 8.3 Maintenance Schedule

- **Weekly**: Review agent-generated code for convention violations
- **Bi-weekly**: Update AGENTS.md with new patterns or corrections
- **Monthly**: Team review of AGENTS.md effectiveness
- **Quarterly**: Comprehensive audit and refactor

---

## 9. Integration with Existing Documentation

AGENTS.md should **complement**, not **replace** existing documentation:

- **README.md**: Human-facing project introduction, setup, contribution guide
- **AGENTS.md**: Machine-readable instructions, commands, conventions
- **ONBOARDING.md**: Detailed human onboarding, context, history
- **docs/**: In-depth technical documentation, architecture decisions
- **.github/copilot-instructions.md**: Can symlink to AGENTS.md or merge content

**Strategy**:
1. Review existing `.github/copilot-instructions.md` if it exists
2. Extract agent-relevant content
3. Merge into AGENTS.md structure
4. Create symlink: `ln -s ../AGENTS.md .github/copilot-instructions.md`
5. Keep AGENTS.md as single source of truth

---

## 10. Pre-Publication Checklist

Before publishing your AGENTS.md:

- [ ] Project setup instructions (dependencies, environment, configuration)
- [ ] How to run tests (exact command, expected behavior)
- [ ] Coding style (naming, formatting, type hints)
- [ ] Key architecture patterns
- [ ] Common mistakes to avoid (with examples)
- [ ] Clear section headings (easy to scan)
- [ ] Reasonable length (300-500 lines for simple projects)
- [ ] Version controlled (in git)
- [ ] Maintenance plan identified (who updates it, how often)

---

## 11. Example: AGENTS.md Evolution

Here's how your AGENTS.md grows organically:

**Week 1** (Initial):
```markdown
## Testing
- Write pytest tests
```

**Week 2** (Agent keeps using unittest):
```markdown
## Testing
- Write pytest-style functions (not unittest classes)
- Use @pytest.fixture for setup (not setUp/tearDown)
```

**Week 3** (Agent creates throwaway test files):
```markdown
## Testing
- Write pytest-style functions (not unittest classes)
- Use @pytest.fixture for setup (not setUp/tearDown)
- Never create throwaway test files (test_quick.py, test_scratch.py)
  All verification must be proper tests providing ongoing value
```

---

## Next Steps

1. **Build your first AGENTS.md**: Use templates from `best-practices-agents-md-structure.md`
2. **Test with agents**: Try one agent interaction; note what was unclear
3. **Update iteratively**: Each week, add one rule based on what you observe
4. **Scale when needed**: If your project grows, see `best-practices-agents-md-scaling.md`

---

**Last Updated**: December 31, 2025
**Purpose**: Foundational guide for writing effective AGENTS.md files
**For**: Teams building their first AGENTS.md or improving existing files
**See Also**: best-practices-agents-md-structure.md (templates), best-practices-agents-md-scaling.md (scaling)
