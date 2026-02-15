# Reference Documentation Index

**Purpose**: Navigation hub + Context Alignment Protocol
**Last Updated**: 2026-02-05
**Total Files**: 57 best-practices files
**Reading Times**: Calculated at 50 lines/minute

> **For agents**: Use this index to quickly find relevant documentation based on your current task. Match your task to the use cases below, then read the corresponding file(s).

---

## 📋 Table of Contents

- [Quick Reference: Common Questions](#quick-reference-common-questions)
- [Context Alignment Protocol](#context-alignment-protocol)
- [Context Alignment: Edge Cases](#context-alignment-edge-cases)
- [Quick Lookup by Task Type](#quick-lookup-by-task-type)
- [Quick Lookup by Error/Symptom](#quick-lookup-by-errorsymptom)
- [Quick Lookup by Technology](#quick-lookup-by-technology)
- [Complete File Catalog (By Category)](#complete-file-catalog)
  - [Foundation & Meta](#1-foundation--meta-documentation)
  - [Python Development](#2-python-development)
  - [TypeScript/React Development](#3-typescriptreact-development)
  - [Database Technologies](#4-database-technologies)
  - [Infrastructure/DevOps](#5-infrastructure--devops)
  - [Security & Multi-Tenancy](#6-security--multi-tenancy)
  - [Workflows & Process](#7-workflows--process)
  - [Specialized Tools](#8-specialized-tools)
  - [LLM & AI](#9-llm--ai-operations)
  - [General](#10-general-practices)
- [Workflow Chains (Read Multiple Files)](#workflow-chains)
- [Maintenance & Updates](#maintenance)

---

## Quick Reference: Common Questions

| Question | Answer | Where |
|----------|--------|-------|
| How do I align technical context? | Read INDEX.md, identify required files, present checklist, read with progress updates | [Context Alignment Protocol](#context-alignment-protocol) |
| User says "consider but take no action"? | Summarize understanding, ask questions, WAIT - do NOT plan or read code for implementation | [Action Intent Detection](#action-intent-detection) |
| How do I prevent scope creep? | Follow blueprint-driven development; log improvements to `.agents/work/`, don't implement | `best-practices-preventing-scope-creep.md` |
| How do I ensure multi-tenant safety? | Depends on isolation strategy — discriminator-based stores require tenant_id; connection-isolated stores (AGE, PGVector) do not | `best-practices-multi-tenancy.md` |
| How do I write async code? | Always `await` I/O operations; use `async def` and `AsyncSession` | `best-practices-python-async.md` |
| What's the naming convention? | `snake_case` for functions, `PascalCase` for classes, `UPPER_SNAKE_CASE` for constants | `best-practices-python-conventions.md` |
| How do I run tests? | `make test` for all, `make test-coverage` for coverage | `best-practices-testing-python-react.md` |
| How do I debug code in k8s? | Use remote debugging setup; see debugging guide | `best-practices-debugging-python-k8s-skaffold.md` |
| Where do I put business logic? | Service layer (`services/`), not in routers | `best-practices-architecture.md` |
| How do I use the graph database? | Use CypherEscaping for special characters | `best-practices-age-character-encoding.md` |
| How do I search the codebase? | Use `rg` (ripgrep) not `grep` | See AGENTS.md |
| What do I do with out-of-scope improvements? | Log to `.agents/work/` in session notes - don't implement them | `best-practices-preventing-scope-creep.md` |
| How do I handle errors? | Use custom exception classes in `exceptions.py` | `best-practices-python-conventions.md` |
| How do I start local development? | `make krun` starts everything; `make kp4` enables port forwarding | `best-practices-devops.md` |
| How do I commit changes? | Always ask user for permission first | `best-practices-git-workflow.md` |
| How do I cut a release or hotfix? | Use `make gitflow-*` targets; see Git Flow guide | `best-practices-git-flow-development.md` |
| How do I backport a fix? | Branch from target, merge commit hash, PR with merge commit | `best-practices-git-flow-development.md` |

---

## Context Alignment Protocol

**MANDATORY**: Before performing code review, analysis, implementation, or debugging tasks, align your technical context by consulting this INDEX and relevant domain-specific documentation.

### Step 1: Action Intent Detection

**CRITICAL: Before context alignment, determine if user wants ACTION or CONSIDERATION.**

**ACTION signals** (proceed with context alignment):
- "implement", "fix", "add", "create", "modify", "refactor", "build"
- "review" (code review), "analyze", "investigate", "debug"
- Clear instruction to do something
- No explicit hold/wait instruction

**CONSIDERATION signals** (HALT - do NOT plan implementation):
- "consider", "think about", "what do you think of this"
- "take no action", "don't do anything yet", "but wait"
- "I'll give more details", "I'll clarify later"
- Pasting content with "but don't act on it yet"

**When CONSIDERATION detected**:
1. ✅ Summarize what you understood from the request
2. ✅ Ask clarifying questions if the request is ambiguous
3. ✅ **Offer to align technical/domain context**: "Would you like me to align technical context now?"
4. ❌ Do NOT start context alignment for implementation without user approval
5. ❌ Do NOT plan how to implement or refactor existing code
6. ❌ Do NOT read existing codebase to plan modifications
7. ⏸️ STOP and wait for explicit "go ahead", "implement", or context alignment instruction

### Step 2: Choose Protocol Tier

**Decision Tree**:
```
Is this a trivial task? (read file, list directory, explain existing code)
├─ YES → Skip context alignment (document reason)
└─ NO → Is this COMPREHENSIVE or FULL tier? (multi-file features, architecture, security-sensitive)
    ├─ YES → Full Protocol (Steps 3-8 below)
    └─ NO → Default Protocol (3 steps):
              1. Read GUARDRAILS.md
              2. Read 1-2 domain files (use Quick Lookup tables below)
              3. Implement
```

**Budget override**:
- User says "give me full context" → Full Protocol
- User says "quick fix" or "skip context" → GUARDRAILS.md only
- Agent hits context gap mid-task → Escalate to Full Protocol

### Default Protocol (TRIVIAL / STANDARD tier)

Most tasks use the Default Protocol:

1. **Read** `GUARDRAILS.md` (all enforceable rules, ~150 lines)
2. **Read** 1-2 domain files matching task type (use [Quick Lookup by Task Type](#quick-lookup-by-task-type))
3. **Implement** following loaded patterns

This is sufficient for single-file changes, known-scope fixes, bug fixes in one service, and similar bounded work.

### Full Protocol (COMPREHENSIVE / FULL tier)

For multi-file features, cross-cutting changes, architecture changes, or security-sensitive work:

**Step 3: Navigate INDEX.md**

1. **Read TABLE OF CONTENTS** (this file - progressive disclosure)
   - Identify relevant quick lookup section(s)
   - Check for matching workflow chain
   - Note priority indicators (🔴 CRITICAL, ⚠️ HIGH, etc.)

2. **Extract File List**:
   - All 🔴 CRITICAL files (always required)
   - Task-specific files based on task type
   - Related files based on cross-references
   - Workflow chain files (if applicable)

3. **Estimate Reading Time**:
   - Sum reading times from file catalog
   - Account for caching (skip already-read files in same session)

**Step 4: Present Pre-Task Checklist**

```
Before proceeding with "[TASK DESCRIPTION]", I need to read:

Required (CRITICAL):
☐ best-practices-preventing-scope-creep.md
☐ best-practices-multi-tenancy.md

Task-specific:
☐ [domain-specific file 1]
☐ [domain-specific file 2]

Estimated reading time: ~X minutes

Proceed with context alignment? [Y/n]
```

**Step 5: Read Files with Progress Updates**

**Reading Order**:
1. **Phase 1: CRITICAL files** (parallel read)
2. **Phase 2: Task-specific files** (parallel read)
3. **Phase 3: Related files** (just-in-time during implementation)

**Step 6: Implement Following Patterns**

- Apply patterns from reference files
- Note deviations (ask permission if significant)
- For large tasks, read context just-in-time per phase:
  - Phase 1 (schema): Read DB patterns → implement
  - Phase 2 (API): Read API patterns → implement
  - Phase 3 (tests): Read test patterns → implement

**Step 7: Self-Check Validation**

After reading, verify:
- All required CRITICAL files read
- All task-specific files read
- Key patterns identified
- No conflicting guidance (resolve before proceeding)

**Step 8: Create Review Notes**

After implementation, document:
- Files read for context
- Patterns followed
- Any deviations and reasons
- Test coverage achieved

### Coherence Pipeline Mapping

For the full Focus Model methodology (7-stage coherence pipeline, optical analogy, artifact checkpoints, failure mode taxonomy), read:

→ **`focus-model.md`** 🔴 CRITICAL (when explicitly requested)

The Context Alignment Protocol implements the Focus Model's staged approach:
- **Divergent Focus** (Stages 1-4): Scope verification, context loading, gap identification
- **Convergent Focus** (Stages 5-7): Design, planning, implementation

Human review has maximum leverage in divergent stages (1-4).

### Context Caching

- **Cache scope**: Same conversation session only
- **Cache invalidation**: New session, user requests "re-read", file modified, domain changes

### Context Budget Tiers

Match context loading to task complexity:

| Tier | Files | Protocol | Examples |
|------|-------|----------|----------|
| **TRIVIAL** | 0-2 | Default (or skip) | "What does this function do?", "List files in X" |
| **STANDARD** | 3-5 | Default | Bug fix in one service, add parameter |
| **COMPREHENSIVE** | 6-10 | Full | New API endpoint, database migration |
| **FULL** | 10+ | Full | New service, auth system, data model changes |

---

## Context Alignment: Edge Cases

### Multiple Task Types in Single Request

When user requests multiple things (e.g., "Debug query AND add endpoint"):
- Read union of all required contexts upfront
- Present combined reading list
- Implement tasks sequentially applying relevant patterns

### Conflicting Guidance Between Files

**Resolution Priority**:
1. 🔴 CRITICAL files override ℹ️ MEDIUM/✓ LOW files
2. More specific files override general files
3. EYQAB-specific overrides generic best practices

### Emergency/Hotfix Situations

Even for production emergencies, context alignment is REQUIRED.
Use expedited protocol: minimal CRITICAL set only.

### Reference File Unavailable

**Fallback Hierarchy**:
1. Try INDEX.md → If works, use for navigation
2. Try AGENTS.md → Use main guidance document
3. Try cached knowledge → Use previous session's context
4. Ask user → Escalate if all fallbacks fail

### Context for Subagents/Droids

Each subagent reads context independently (no inheritance from parent).

### Learning from Mistakes

If agent makes mistake that would've been prevented by skipped file:
1. Auto-correct: Read relevant file and fix
2. Log mistake to `.agents/reports/baselines/[date]-corrections.md`
3. Continue with corrected implementation

### Dependency Resolution (HCM)

When a file has `requires:` frontmatter, the loader:
1. Reads frontmatter `requires:` list
2. Recursively resolves dependencies (DAG traversal)
3. Builds topological load order
4. Caches entire dependency cluster for session

**Example**:
```
Request: best-practices-asyncpg.md
  → Resolves requires: [python-async.md, multi-tenancy.md]
  → Load order: [python-async] → [multi-tenancy] → [asyncpg]
  → All 3 files cached for session
```

Files without HCM frontmatter load independently (backward compatible).

---

## Quick Lookup by Task Type

**When you need to...**

### Universal Prerequisites
- **Prevent scope creep** → 🔴 **CRITICAL** `best-practices-preventing-scope-creep.md`
- **Avoid common mistakes** → 🔴 **CRITICAL** `best-practices-common-mistakes.md`
- **Enforce tenant isolation** → ⚠️ **HIGH** `best-practices-multi-tenancy.md`

### Governance & Process Improvement
- **Improve agent guardrails** → `AGENTS.md`, `GUARDRAILS.md`, `best-practices-agents-md.md`
- **Review lessons learned** → `best-practices-common-mistakes.md`, `.agents/work/` findings
- **Debug governance failure** → `best-practices-preventing-scope-creep.md`, `best-practices-agents-md.md`

### Planning & Architecture
- **Design a new feature** → `best-practices-architecture.md`, `best-practices-agents-md.md`
- **Understand system structure** → `best-practices-architecture.md`, `best-practices-devops.md`
- **Build custom droids** → `best-practices-droid-subagents.md`, `best-practices-droid-skills.md`
- **Plan agent handoffs** → `best-practices-agent-handoffs.md`
- **Use Factory.ai platform** → `best-practices-factory-ai.md`

### Writing Code
- **Write async Python code** → `best-practices-python-async.md`, `best-practices-asyncpg.md`
- **Write React components** → `best-practices-typescript-react-conventions.md`, `best-practices-react.md`, `best-practices-common-mistakes.md`
- **Query databases** → `best-practices-asyncpg.md`, `best-practices-multi-tenancy.md`, `best-practices-python-async.md`
- **Query graph database** → `best-practices-age-graph-database.md`, `best-practices-age-character-encoding.md`
- **Work with vectors** → `best-practices-pgvector.md`
- **Handle Temporal workflows** → `best-practices-temporal.md`
- **Use regex patterns** → `best-practices-python-regex.md`

### Code Review & Quality
- **Review any code** → `best-practices-code-review.md`
- **Review AI-generated code** → `best-practices-code-review.md` (AI-Generated Code section)
- **Assess review severity** → `best-practices-code-review.md` (Severity-Driven Review Framework)
- **OWASP agentic security** → `best-practices-code-review.md` (OWASP Agentic Security Checklist)
- **Review Python code** → `best-practices-python-code-review.md`, `best-practices-python-static-analysis.md`
- **Refactor Python code** → `best-practices-python-refactoring.md`
- **Follow coding standards** → `best-practices-python-conventions.md`, `best-practices-typescript-react-conventions.md`
- **Write secure code** → `best-practices-security-and-owasp.md`, `best-practices-python-logging-security.md`
- **PR checklist** → `best-practices-pull-request-checklist.md`

### Testing
- **Write tests** → `best-practices-testing-python-react.md`
- **Debug in Kubernetes** → `best-practices-debugging-python-k8s-skaffold.md`
- **Test async code** → `best-practices-python-async.md` (testing section)

### DevOps & Deployment
- **Deploy locally** → `best-practices-devops.md`
- **Manage Kubernetes** → `best-practices-kubernetes-deployment.md`, `best-practices-kubernetes-persistent-storage.md`
- **Use Make targets** → `best-practices-makefile.md`
- **Configure Terraform** → `best-practices-terraform.md`, `best-practices-terraform-azure.md`
- **Debug deployments** → Use **k8s-local-deployment-diagnostician** droid
- **Configure pre-commit hooks** → `best-practices-precommit-hooks.md`
- **Sync or validate local secrets** → `.factory/skills/secrets/SKILL.md` (invoke `secrets` skill)

### Documentation
- **Maintain AGENTS.md** → `best-practices-agents-md.md`, `best-practices-agents-md-structure.md`
- **Scale AGENTS.md** → `best-practices-agents-md-optimization.md`
- **Write markdown** → `best-practices-markdown.md`
- **Write white papers** → `best-practices-white-papers.md`

---

## Quick Lookup by Error/Symptom

**When you encounter...**

### Runtime Errors
- **"coroutine was never awaited"** → `best-practices-python-async.md`, `best-practices-common-mistakes.md`
- **SQL injection vulnerability** → `best-practices-asyncpg.md`, `best-practices-common-mistakes.md`
- **Cypher query syntax error** → `best-practices-age-character-encoding.md`, `best-practices-age-graph-database.md`
- **Invalid JSON escape sequence** → `best-practices-age-character-encoding.md` (JSON validation section)
- **TypeError: object is not iterable** → `best-practices-python-async.md` (async iteration)
- **Connection pool exhausted** → `best-practices-asyncpg.md` (pool configuration)

### Security Issues
- **Tenant data leak** → ⚠️ **HIGH** `best-practices-multi-tenancy.md`
- **Missing tenant_id filter** → ⚠️ **HIGH** `best-practices-multi-tenancy.md`
- **Hardcoded secrets** → `best-practices-python-logging-security.md`
- **OWASP vulnerability** → `best-practices-security-and-owasp.md`

### Secrets & Authentication Issues
- **"Not authenticated" / Azure CLI expired** → Invoke `secrets` skill → `az login`
- **"Wrong subscription"** → Invoke `secrets` skill → `az account set --subscription`
- **"Cannot reach vault"** → Invoke `secrets` skill → check VPN connection
- **Missing or stale secrets-local.yaml** → Invoke `secrets` skill → `sync from cache` or `sync secrets`
- **Validation false positives (colon in values)** → Uses Python validator (`validate_secret_configs.py`)

### Deployment Issues
- **ImagePullBackOff** → Use **k8s-local-deployment-diagnostician** droid, `best-practices-devops.md`
- **CrashLoopBackOff** → Use **k8s-local-deployment-diagnostician** droid, `best-practices-debugging-python-k8s-skaffold.md`
- **Pod not starting** → `best-practices-devops.md`, `best-practices-kubernetes-deployment.md`
- **Port forwarding issues** → `best-practices-devops.md` (port reference section)

### Development Issues
- **Tests failing** → `best-practices-testing-python-react.md`, `best-practices-common-mistakes.md`
- **Type errors** → `best-practices-python-conventions.md`, `best-practices-typescript-react-conventions.md`
- **Linting errors** → `best-practices-python-static-analysis.md`
- **Import errors** → Check service dependencies in `best-practices-architecture.md`

### Performance Issues
- **Slow queries** → `best-practices-asyncpg.md` (performance tuning)
- **N+1 query problem** → `best-practices-asyncpg.md`
- **Graph traversal slow** → `best-practices-age-graph-database.md` (performance section)

### LLM Integration Issues
- **json.loads failed on LLM output** → `best-practices-common-mistakes.md` (Mistake 17)
- **Temporal retry exhausted on parse error** → `best-practices-temporal.md`, `best-practices-common-mistakes.md` (Mistake 18)
- **Phantom file/skill reference in docs** → `AGENTS.md` (File Maintenance validation)

---

## Quick Lookup by Technology

### Python
- **General conventions** → `best-practices-python-conventions.md`
- **Async/await patterns** → `best-practices-python-async.md`
- **Code review** → `best-practices-python-code-review.md`
- **Static analysis** → `best-practices-python-static-analysis.md`
- **Regex usage** → `best-practices-python-regex.md`
- **Logging & security** → `best-practices-python-logging-security.md`
- **MCP servers** → `best-practices-python-mcp-server.md`

### TypeScript/React
- **React conventions** → `best-practices-typescript-react-conventions.md`
- **Component patterns** → `best-practices-react.md`
- **TypeScript 5/ES2022** → `best-practices-typescript-5-es2022.md`

### Databases
- **PostgreSQL (AsyncPG)** → `best-practices-asyncpg.md`
- **Graph DB (Apache AGE)** → `best-practices-age-graph-database.md`, `best-practices-age-character-encoding.md`
- **Vector DB (pgvector)** → `best-practices-pgvector.md`
- **SQL generation** → `best-practices-sql-sp-generation.md`

### Infrastructure
- **Kubernetes** → `best-practices-kubernetes-deployment.md`, `best-practices-kubernetes-persistent-storage.md`
- **Terraform** → `best-practices-terraform.md`, `best-practices-terraform-azure.md`
- **Docker/Skaffold** → `best-practices-debugging-python-k8s-skaffold.md`
- **Make/Build** → `best-practices-makefile.md`

### LLM/AI
- **Prompting** → `best-practices-llm-prompting.md`
- **Microsoft Teams export** → `best-practices-microsoft-teams-export.md`

---

## Complete File Catalog

Files organized by domain with priority indicators:
- 🔴 **CRITICAL** = Must read before working in this area (security/data integrity)
- ⚠️ **HIGH** = Read before implementation (common issues)
- ℹ️ **MEDIUM** = Useful reference during implementation
- ✓ **LOW** = Optional optimization/advanced patterns

---

### 1. Foundation & Meta Documentation

#### 🔴 **Guardrails Fast-Path**
Minimum viable guardrails for token-constrained sessions.

- **`GUARDRAILS.md`** 🔴 CRITICAL (150 lines)
  - **Use when**: Token budget is constrained, repeat tasks in known domains, or as minimum viable context
  - **Topics**: All enforceable rules from AGENTS.md in compact form — scope, security, multi-tenancy, output checks, operational limits
  - **Reading time**: 3 minutes
  - **Related**: `AGENTS.md`, `INDEX.md` (for full context alignment)
  - **Triggers**: "quick fix", "skip full context", "fast path", token-constrained sessions

#### 🔴 **Focus Model & Methodology**
Framework for effective human-AI collaboration in software development.

- **`focus-model.md`** 🔴 CRITICAL (1200+ lines)
  - **Use when**: User explicitly requests "align focus model", "coherence pipeline", or similar
  - **Topics**: 7-stage coherence pipeline, optical analogy, artifact checkpoints, failure modes (hallucination as aberration), human-in-the-loop correction, PDLC alignment
  - **Reading time**: 45 minutes
  - **Related**: `best-practices-preventing-scope-creep.md`, `best-practices-agents-md.md`
  - **Triggers**: "align focus model", "coherence pipeline", "focus methodology", "staged development"

#### ⚠️ **Agentic Product Development Lifecycle (APDLC)**
Framework for building products where LLMs sit at the core of behavior, not at the edges.

- **`best-practices-apdlc.md`** ⚠️ HIGH (342 lines)
  - **Use when**: Designing agentic products, planning APDLC phases, or understanding how traditional SDLC maps to AI-native development
  - **Topics**: APDLC vs SDLC, probabilistic behavior, continuous evaluation, recursive feedback loops, human-as-supervisor, agent orchestration, deployment as active monitoring
  - **Reading time**: 7 minutes
  - **Related**: `focus-model.md`, `best-practices-agents-md.md`, `best-practices-droid-subagents.md`
  - **Triggers**: "APDLC", "agentic lifecycle", "product development lifecycle", "SDLC vs APDLC", "agentic product", "probabilistic behavior"

#### 🔴 **AGENTS.md Maintenance**
Understand how to structure and maintain agent instructions.

- **`best-practices-agents-md.md`** ⚠️ HIGH (650 lines)
  - **Use when**: Creating or improving AGENTS.md files
  - **Topics**: Writing effective agent instructions, feedback loops, structure templates
  - **Reading time**: 30 minutes
  - **Related**: `best-practices-agents-md-structure.md`, `best-practices-agents-md-optimization.md`
  - **Triggers**: "How do I write AGENTS.md?", "agent guidelines", "project instructions"

- **`best-practices-agents-md-structure.md`** ℹ️ MEDIUM (550 lines)
  - **Use when**: Need templates and structural patterns for AGENTS.md
  - **Topics**: Templates for simple/monorepo/hierarchical projects, validation checklists
  - **Reading time**: 20 minutes
  - **Related**: `best-practices-agents-md.md`, `best-practices-agents-md-optimization.md`
  - **Triggers**: "AGENTS.md template", "how to structure", "validation checklist"

- **`best-practices-agents-md-optimization.md`** ℹ️ MEDIUM (1100 lines)
  - **Use when**: Scaling AGENTS.md for large monorepos (20+ services)
  - **Topics**: Modularization, hierarchical structure, preventing merge conflicts
  - **Reading time**: 45 minutes
  - **Related**: `best-practices-agents-md.md`, `best-practices-agents-md-structure.md`
  - **Triggers**: "AGENTS.md too large", "monorepo structure", "merge conflicts"

#### Agent Collaboration
- **`best-practices-agent-handoffs.md`** ℹ️ MEDIUM (700 lines)
  - **Use when**: Delegating tasks between specialized agents
  - **Topics**: Context preservation, state management, handoff patterns
  - **Reading time**: 30 minutes
  - **Related**: `best-practices-droid-subagents.md`
  - **Triggers**: "agent handoff", "delegation", "context transfer"

#### Factory.ai Extensions
- **`best-practices-droid-subagents.md`** ⚠️ HIGH (718 lines)
  - **Use when**: Building autonomous droids for complex workflows
  - **Topics**: Subagent design patterns, orchestration, production readiness
  - **Reading time**: 35 minutes
  - **Related**: `best-practices-droid-skills.md`, `best-practices-agent-handoffs.md`
  - **Triggers**: "build droid", "autonomous agent", "task delegation", "subagent"

- **`best-practices-droid-skills.md`** ℹ️ MEDIUM (632 lines)
  - **Use when**: Creating reusable agent capabilities (skills)
  - **Topics**: Skill anatomy, prompt templates, domain expertise
  - **Reading time**: 25 minutes
  - **Related**: `best-practices-droid-subagents.md`, `best-practices-custom-slash-commands.md`
  - **Triggers**: "skill creation", "agent capabilities", "domain expertise"

- **`best-practices-custom-slash-commands.md`** ℹ️ MEDIUM (450 lines)
  - **Use when**: Creating slash commands for workflow automation
  - **Topics**: Command structure, markdown vs executable, argument handling
  - **Reading time**: 20 minutes
  - **Related**: `best-practices-droid-skills.md`
  - **Triggers**: "slash command", "custom command", "/command", "workflow automation"

- **`best-practices-github-copilot-agent-skills.md`** ℹ️ MEDIUM (1849 lines)
  - **Use when**: Integrating GitHub Copilot with agent skills and workflows
  - **Topics**: Copilot API integration, skill invocation patterns, context sharing, extension development
  - **Reading time**: 37 minutes
  - **Related**: `best-practices-droid-skills.md`, `best-practices-agent-handoffs.md`
  - **Triggers**: "GitHub Copilot", "Copilot agent", "agent integration", "skill extension", "Copilot API"

- **`best-practices-factory-ai.md`** ⚠️ HIGH (558 lines)
  - **Use when**: Working with Factory.ai platform features
  - **Topics**: Security patterns, cost optimization, automation, custom droids, batch processing, MCP integration
  - **Reading time**: 11 minutes
  - **Related**: `best-practices-droid-subagents.md`, `best-practices-droid-skills.md`
  - **Triggers**: "Factory.ai", "Factory platform", "API key management", "batch processing"

#### Secrets Management (Factory Skill)
- **`.factory/skills/secrets/SKILL.md`** ⚠️ HIGH
  - **Use when**: Managing Azure Key Vault secrets, syncing local `secrets-local.yaml` files, validating secret configs, or troubleshooting missing/stale secrets in local k3d development
  - **Topics**: Azure KV list/get/set, L2 cache populate/sync, secrets-local.yaml validation, pre-flight checks (VPN, subscription, vault), production vault blocking
  - **Reading time**: 10 minutes
  - **Related**: `best-practices-devops.md`, `best-practices-kubernetes-deployment.md`
  - **Triggers**: "secrets", "key vault", "secrets-local.yaml", "sync secrets", "L2 cache", "populate cache", "validate secrets", "missing secret", "VPN", "az login"
  - **Error keywords**: "Not authenticated", "Wrong subscription", "Cannot reach vault", "Secret not found"

---

### 2. Python Development

#### Core Python Patterns
- **`best-practices-python-conventions.md`** ⚠️ HIGH (808 lines)
  - **Use when**: Writing any Python code (foundational standards)
  - **Topics**: Naming, type hints, string formatting, async patterns, line length
  - **Reading time**: 16 minutes
  - **Related**: `best-practices-python-async.md`, `best-practices-python-code-review.md`
  - **Triggers**: "Python style", "naming conventions", "type hints", "f-strings"

- **`best-practices-python-async.md`** 🔴 CRITICAL (1004 lines)
  - **Use when**: Working with async/await, coroutines, AsyncSession
  - **Topics**: Event loop, coroutines, async context managers, common pitfalls
  - **Reading time**: 20 minutes
  - **Related**: `best-practices-asyncpg.md`, `best-practices-temporal.md`
  - **Triggers**: "async", "await", "coroutine", "asyncio", "event loop", "async with"
  - **Error keywords**: "coroutine was never awaited", "RuntimeWarning"

- **`best-practices-python.md`** ℹ️ MEDIUM (250 lines)
  - **Use when**: General Python patterns and idioms
  - **Topics**: Pythonic patterns, common idioms, best practices
  - **Reading time**: 10 minutes
  - **Related**: `best-practices-python-conventions.md`
  - **Triggers**: "Python idioms", "pythonic", "general patterns"

#### Code Quality & Analysis
- **`best-practices-python-code-review.md`** ⚠️ HIGH (1200 lines)
  - **Use when**: Reviewing Python code for quality and correctness
  - **Topics**: Review checklist, common anti-patterns, security issues
  - **Reading time**: 40 minutes
  - **Related**: `best-practices-python-static-analysis.md`, `best-practices-common-mistakes.md`
  - **Triggers**: "code review", "review checklist", "review Python"

- **`best-practices-python-static-analysis.md`** ℹ️ MEDIUM (750 lines)
  - **Use when**: Setting up linters, type checkers, code quality tools
  - **Topics**: mypy, ruff, black, pylint configuration and usage
  - **Reading time**: 30 minutes
  - **Related**: `best-practices-python-code-review.md`
  - **Triggers**: "mypy", "ruff", "pylint", "type checking", "linting"

- **`best-practices-python-refactoring.md`** ℹ️ MEDIUM (1203 lines)
  - **Use when**: Refactoring Python code to improve quality, readability, and maintainability
  - **Topics**: Refactoring techniques, code smells detection, Boy Scout Rule, automation strategies, incremental improvements, metrics
  - **Reading time**: 45 minutes
  - **Related**: `best-practices-python-code-review.md`, `best-practices-python-static-analysis.md`, `best-practices-common-mistakes.md`
  - **Triggers**: "refactor", "refactoring", "code smell", "technical debt", "improve code quality", "restructure code"

- **`best-practices-python-regex.md`** ℹ️ MEDIUM (950 lines)
  - **Use when**: Writing or debugging regular expressions
  - **Topics**: Regex patterns, compilation, performance, security
  - **Reading time**: 35 minutes
  - **Triggers**: "regex", "regular expression", "pattern matching", `re.compile`

#### Security & Logging
- **`best-practices-python-logging-security.md`** 🔴 CRITICAL (550 lines)
  - **Use when**: Implementing logging or handling sensitive data
  - **Topics**: Secret handling, PII redaction, secure logging patterns
  - **Reading time**: 20 minutes
  - **Related**: `best-practices-security-and-owasp.md`, `best-practices-multi-tenancy.md`
  - **Triggers**: "logging", "secrets", "PII", "sensitive data", "credentials"

#### Specialized Python
- **`best-practices-python-mcp-server.md`** ✓ LOW (200 lines)
  - **Use when**: Building Model Context Protocol (MCP) servers
  - **Topics**: MCP architecture, server implementation, tool registration
  - **Reading time**: 10 minutes
  - **Triggers**: "MCP", "Model Context Protocol", "mcp server"

---

### 3. TypeScript/React Development

- **`best-practices-typescript-react-conventions.md`** ⚠️ HIGH (250 lines)
  - **Use when**: Writing React components or TypeScript code
  - **Topics**: Component typing, React Query, Tailwind CSS, testing patterns
  - **Reading time**: 10 minutes
  - **Related**: `best-practices-react.md`, `best-practices-typescript-5-es2022.md`
  - **Triggers**: "React", "TypeScript", "component", "props", "hooks"

- **`best-practices-react.md`** ℹ️ MEDIUM (250 lines)
  - **Use when**: React-specific patterns and component design
  - **Topics**: Component architecture, hooks, state management
  - **Reading time**: 10 minutes
  - **Related**: `best-practices-typescript-react-conventions.md`
  - **Triggers**: "React patterns", "component design", "hooks"

- **`best-practices-typescript-5-es2022.md`** ✓ LOW (180 lines)
  - **Use when**: Using TypeScript 5 or ES2022 features
  - **Topics**: New TS5 features, ES2022 syntax, modern JavaScript
  - **Reading time**: 8 minutes
  - **Triggers**: "TypeScript 5", "ES2022", "modern JavaScript"

---

### 4. Database Technologies

#### PostgreSQL
- **`best-practices-asyncpg.md`** 🔴 CRITICAL (970 lines)
  - **Use when**: Writing database queries with AsyncPG
  - **Topics**: Connection pooling, query patterns, transactions, performance tuning
  - **Reading time**: 19 minutes
  - **Related**: `best-practices-python-async.md`, `best-practices-multi-tenancy.md`
  - **Triggers**: "database", "PostgreSQL", "AsyncSession", "query", "transaction"
  - **Error keywords**: "connection pool exhausted", "timeout", "PoolEmptyError"

#### Graph Database (Apache AGE)
- **`best-practices-age-graph-database.md`** ⚠️ HIGH (250 lines)
  - **Use when**: Writing Cypher queries for Apache AGE
  - **Topics**: Cypher patterns, relationships, graph traversal, performance
  - **Reading time**: 10 minutes
  - **Related**: `best-practices-age-character-encoding.md`, `best-practices-multi-tenancy.md`
  - **Triggers**: "Cypher", "graph", "Apache AGE", "MATCH", "relationship"

- **`best-practices-age-character-encoding.md`** ⚠️ HIGH (450 lines)
  - **Use when**: Handling special characters in Cypher queries
  - **Topics**: CypherEscaping utility, string escaping, JSON validation, injection prevention
  - **Reading time**: 18 minutes
  - **Related**: `best-practices-age-graph-database.md`, `best-practices-common-mistakes.md`
  - **Triggers**: "Cypher escape", "quote", "special characters", "injection"
  - **Error keywords**: "Invalid \\escape", "parse error", "syntax error"

- **`best-practices-age-cypher.md`** ⚠️ HIGH (1608 lines)
  - **Use when**: Writing complex Cypher queries for Apache AGE
  - **Topics**: Advanced Cypher patterns, query optimization, complex traversals, aggregations
  - **Reading time**: 60 minutes
  - **Related**: `best-practices-age-graph-database.md`, `best-practices-age-character-encoding.md`
  - **Triggers**: "complex Cypher", "query optimization", "graph traversal", "aggregation"

#### Vector Database
- **`best-practices-pgvector.md`** ℹ️ MEDIUM (750 lines)
  - **Use when**: Working with embeddings and vector similarity search
  - **Topics**: pgvector setup, indexing, similarity queries, performance
  - **Reading time**: 30 minutes
  - **Triggers**: "pgvector", "embedding", "similarity", "vector search"

#### SQL Generation
- **`best-practices-sql-sp-generation.md`** ✓ LOW (120 lines)
  - **Use when**: Generating SQL stored procedures
  - **Topics**: SP templates, parameter handling, T-SQL patterns
  - **Reading time**: 5 minutes
  - **Triggers**: "stored procedure", "SQL generation"

---

### 5. Infrastructure & DevOps

#### Kubernetes Operations
- **`best-practices-devops.md`** ⚠️ HIGH (684 lines)
  - **Use when**: Working with local k3d cluster or deploying services
  - **Topics**: Make targets, port forwarding, service deployment, troubleshooting
  - **Reading time**: 25 minutes
  - **Related**: `best-practices-kubernetes-deployment.md`, `best-practices-debugging-python-k8s-skaffold.md`
  - **Triggers**: "deploy", "kubernetes", "k3d", "make", "port forward", "pod"

- **`best-practices-kubernetes-deployment.md`** ℹ️ MEDIUM (450 lines)
  - **Use when**: Creating or modifying Kubernetes deployments
  - **Topics**: Deployment manifests, resource limits, health checks, ConfigMaps
  - **Reading time**: 18 minutes
  - **Related**: `best-practices-devops.md`, `best-practices-kubernetes-persistent-storage.md`
  - **Triggers**: "deployment", "manifest", "pod spec", "container"

- **`best-practices-kubernetes-persistent-storage.md`** ℹ️ MEDIUM (950 lines)
  - **Use when**: Managing persistent volumes and storage in Kubernetes
  - **Topics**: PV/PVC, StatefulSets, storage classes, volume mounts
  - **Reading time**: 35 minutes
  - **Related**: `best-practices-kubernetes-deployment.md`
  - **Triggers**: "persistent volume", "PVC", "storage", "StatefulSet"

#### Debugging & Development
- **`best-practices-debugging-python-k8s-skaffold.md`** ⚠️ HIGH (850 lines)
  - **Use when**: Need to debug Python code running in Kubernetes pods
  - **Topics**: Remote debugging, debugpy, Skaffold debug mode, VS Code configuration
  - **Reading time**: 35 minutes
  - **Related**: `best-practices-devops.md`, `best-practices-python-async.md`
  - **Triggers**: "debug", "debugpy", "breakpoint", "remote debugging", "Skaffold"

#### Infrastructure as Code
- **`best-practices-terraform.md`** ℹ️ MEDIUM (220 lines)
  - **Use when**: Writing general Terraform configurations
  - **Topics**: Module structure, state management, best practices
  - **Reading time**: 10 minutes
  - **Related**: `best-practices-terraform-azure.md`
  - **Triggers**: "terraform", "IaC", "infrastructure as code"

- **`best-practices-terraform-azure.md`** ℹ️ MEDIUM (420 lines)
  - **Use when**: Deploying Azure infrastructure with Terraform
  - **Topics**: Azure-specific patterns, AKS, networking, resource groups
  - **Reading time**: 18 minutes
  - **Related**: `best-practices-terraform.md`
  - **Triggers**: "Azure", "AKS", "terraform Azure"

#### Build & Automation
- **`best-practices-makefile.md`** ℹ️ MEDIUM (380 lines)
  - **Use when**: Creating or modifying Makefiles
  - **Topics**: Make patterns, phony targets, variable handling
  - **Reading time**: 15 minutes
  - **Related**: `best-practices-devops.md`
  - **Triggers**: "Makefile", "make target", "build automation"

#### CI/CD & Artifact Management
- **`best-practices-azdo-service-connection.md`** ℹ️ MEDIUM (643 lines)
  - **Use when**: Setting up Azure DevOps service connections
  - **Topics**: Service principal authentication, pipeline integration, OIDC setup
  - **Reading time**: 25 minutes
  - **Triggers**: "Azure DevOps", "service connection", "pipeline auth", "service principal"

- **`best-practices-jfrog-oidc-azure-devops.md`** ℹ️ MEDIUM (673 lines)
  - **Use when**: Configuring JFrog Artifactory authentication in Azure DevOps pipelines
  - **Topics**: OIDC token exchange, Artifactory permissions, secure artifact access
  - **Reading time**: 28 minutes
  - **Related**: `best-practices-azdo-service-connection.md`
  - **Triggers**: "JFrog", "Artifactory", "Azure DevOps auth", "OIDC", "artifact registry"

- **`best-practices-jfrog-oidc-github-actions.md`** ℹ️ MEDIUM (493 lines)
  - **Use when**: Configuring JFrog Artifactory authentication in GitHub Actions workflows
  - **Topics**: OIDC workflow, GitHub secrets, artifact publishing, token management
  - **Reading time**: 10 minutes
  - **Related**: `best-practices-jfrog-oidc-azure-devops.md`
  - **Triggers**: "JFrog", "GitHub Actions", "artifact auth", "OIDC", "Artifactory"

- **`best-practices-precommit-hooks.md`** ℹ️ MEDIUM (938 lines)
  - **Use when**: Setting up or configuring pre-commit hooks
  - **Topics**: Pre-commit installation, hook configuration, language-specific hooks, CI integration
  - **Reading time**: 18 minutes
  - **Related**: `best-practices-python-static-analysis.md`, `best-practices-ci-cd-pipeline.md`
  - **Triggers**: "pre-commit", "git hooks", "linting automation", "code quality hooks"

---

### 6. Security & Multi-Tenancy

- **`best-practices-multi-tenancy.md`** 🔴 CRITICAL (1345 lines)
  - **Use when**: Writing ANY database query or graph query
  - **Topics**: Tenant isolation, tenant_id filtering, security patterns, testing
  - **Reading time**: 27 minutes
  - **Related**: `best-practices-asyncpg.md`, `best-practices-age-graph-database.md`, `best-practices-security-and-owasp.md`
  - **Triggers**: "tenant", "multi-tenant", "tenant_id", "data isolation"
  - **Error keywords**: "data leak", "cross-tenant", "missing tenant filter"

- **`best-practices-security-and-owasp.md`** ⚠️ HIGH (280 lines)
  - **Use when**: Implementing security controls or reviewing for vulnerabilities
  - **Topics**: OWASP Top 10, injection prevention, authentication, authorization
  - **Reading time**: 12 minutes
  - **Related**: `best-practices-multi-tenancy.md`, `best-practices-python-logging-security.md`
  - **Triggers**: "security", "OWASP", "vulnerability", "authentication", "authorization"

---

### 7. Workflows & Process

#### Code Quality & Review
- **`best-practices-code-review.md`** 🔴 CRITICAL (1908 lines)
  - **Use when**: Conducting code reviews for any language or framework, especially AI-generated code
  - **Topics**: Review process, communication best practices, technical guidelines, author/reviewer responsibilities, EYQAB-specific patterns, AI-generated code review, OWASP agentic security checklist, severity-driven review framework
  - **Reading time**: 38 minutes
  - **Related**: `best-practices-python-code-review.md`, `best-practices-common-mistakes.md`, `best-practices-preventing-scope-creep.md`, `best-practices-security-and-owasp.md`
  - **Triggers**: "code review", "review PR", "review process", "reviewer guidelines", "author checklist", "review comments", "AI-generated code", "agentic security", "OWASP agentic", "severity-driven review"

- **`best-practices-pull-request-checklist.md`** ⚠️ HIGH (1029 lines)
  - **Use when**: Creating or reviewing pull requests
  - **Topics**: PR creation best practices, review process, author/reviewer checklists, common pitfalls, team culture
  - **Reading time**: 20 minutes
  - **Related**: `best-practices-code-review.md`, `best-practices-git-workflow.md`
  - **Triggers**: "PR checklist", "pull request best practices", "PR creation", "PR review process"

#### Scope & Planning
- **`best-practices-preventing-scope-creep.md`** 🔴 CRITICAL (1172 lines)
  - **Use when**: Before ANY implementation work
  - **Topics**: YAGNI principle, blueprint-driven development, scope boundaries
  - **Reading time**: 23 minutes
  - **Related**: `best-practices-agents-md.md`, `best-practices-agent-handoffs.md`
  - **Triggers**: "scope", "requirements", "implementation plan", "blueprint"

#### Development Process
- **`best-practices-git-flow-development.md`** ⚠️ HIGH (200 lines)
  - **Use when**: Working with branches, releases, hotfixes, backporting
  - **Topics**: Git Flow branching, release process, hotfix workflow, backporting, merge methods
  - **Reading time**: 8 minutes
  - **Related**: `best-practices-git-workflow.md`, `best-practices-ci-cd-pipeline.md`
  - **Triggers**: "release", "hotfix", "backport", "git flow", "merge to main", "cut release", "release branch"
  - **Canonical source**: `docs/workflows/DEVELOPMENT_WORKFLOW.md`

- **`best-practices-git-workflow.md`** ⚠️ HIGH (140 lines)
  - **Use when**: Committing changes or creating PRs
  - **Topics**: Commit governance, branch naming, PR requirements, permission workflow
  - **Reading time**: 5 minutes
  - **Related**: `best-practices-git-flow-development.md`, `best-practices-ci-cd-pipeline.md`
  - **Triggers**: "commit", "git", "PR", "pull request", "branch"

- **`best-practices-ci-cd-pipeline.md`** ℹ️ MEDIUM (120 lines)
  - **Use when**: Modifying build/test/deploy configuration
  - **Topics**: Pipeline synchronization, CI/CD alignment, build config
  - **Reading time**: 5 minutes
  - **Related**: `best-practices-git-workflow.md`, `best-practices-testing-python-react.md`
  - **Triggers**: "CI/CD", "pipeline", "build config", ".github/workflows"

- **`best-practices-testing-python-react.md`** ⚠️ HIGH (196 lines)
  - **Use when**: Writing tests for Python or React code
  - **Topics**: Pytest patterns, React Testing Library, coverage requirements
  - **Reading time**: 4 minutes
  - **Related**: `best-practices-python-conventions.md`, `best-practices-typescript-react-conventions.md`
  - **Triggers**: "test", "pytest", "Jest", "testing", "coverage"

#### Common Issues
- **`best-practices-common-mistakes.md`** ⚠️ HIGH (484 lines)
  - **Use when**: Before implementation or during code review
  - **Topics**: Catalog of frequent errors with fixes and prevention
  - **Reading time**: 9 minutes
  - **Related**: `best-practices-python-conventions.md`, `best-practices-typescript-react-conventions.md`
  - **Triggers**: "mistake", "error", "anti-pattern", "wrong", "avoid"

#### Fallback & Redundancy
- **`best-practices-fallback-patterns.md`** ⚠️ HIGH (450 lines)
  - **Use when**: Implementing fallback/redundancy logic for any operation
  - **Topics**: Success tracking, failure vs unavailability, testing fallbacks, monitoring
  - **Reading time**: 18 minutes
  - **Related**: `best-practices-temporal.md`, `best-practices-python-async.md`
  - **Triggers**: "fallback", "redundancy", "retry logic", "Temporal failure", "workflow failed"
  - **Error keywords**: "fallback not executing", "data loss", "partial failure"

---

### 8. Specialized Tools

- **`best-practices-temporal.md`** ⚠️ HIGH (751 lines)
  - **Use when**: Working with Temporal workflows or activities
  - **Topics**: Workflow patterns, determinism, activity design, error handling
  - **Reading time**: 15 minutes
  - **Related**: `best-practices-python-async.md`
  - **Triggers**: "Temporal", "workflow", "activity", "orchestration"

- **`best-practices-microsoft-teams-export.md`** ✓ LOW (980 lines)
  - **Use when**: Exporting data from Microsoft Teams
  - **Topics**: Teams API, authentication, export patterns
  - **Reading time**: 35 minutes
  - **Triggers**: "Microsoft Teams", "Teams export", "Teams API"

---

### 9. LLM & AI Operations

- **`best-practices-llm-prompting.md`** ℹ️ MEDIUM (720 lines)
  - **Use when**: Writing prompts for LLMs or designing agent interactions
  - **Topics**: Prompt engineering, context management, few-shot learning
  - **Reading time**: 30 minutes
  - **Related**: `best-practices-droid-skills.md`, `best-practices-agent-handoffs.md`
  - **Triggers**: "prompt", "LLM", "AI model", "prompt engineering"

---

### 10. General Practices

- **`best-practices-architecture.md`** ⚠️ HIGH (450 lines)
  - **Use when**: Understanding overall system architecture
  - **Topics**: Service overview, microservices, data flow, deployment layers
  - **Reading time**: 18 minutes
  - **Related**: `best-practices-devops.md`
  - **Triggers**: "architecture", "system design", "services", "overview"

- **`best-practices-markdown.md`** ✓ LOW (120 lines)
  - **Use when**: Writing markdown documentation
  - **Topics**: Markdown syntax, formatting, best practices
  - **Reading time**: 5 minutes
  - **Triggers**: "markdown", "documentation format"

- **`best-practices-shell.md`** ✓ LOW (160 lines)
  - **Use when**: Writing shell scripts
  - **Topics**: Bash patterns, error handling, script structure
  - **Reading time**: 3 minutes
  - **Triggers**: "bash", "shell script", "sh"

- **`best-practices-white-papers.md`** ✓ LOW (600 lines)
  - **Use when**: Creating white papers, technical reports, or thought leadership content
  - **Topics**: White paper structure, types (problem/solution, backgrounder, numbered list), research, writing style
  - **Reading time**: 12 minutes
  - **Triggers**: "white paper", "technical report", "thought leadership", "long-form content"

---

## Workflow Chains

**Common task sequences requiring multiple files:**

### 1. Implementing New Database Feature
**Reading order** (30-45 minutes total):
0. `focus-model.md` *(optional - if user requests focus alignment)*
1. `best-practices-preventing-scope-creep.md` (verify scope)
2. `best-practices-asyncpg.md` (database patterns)
3. `best-practices-multi-tenancy.md` (ensure tenant isolation)
4. `best-practices-python-async.md` (async patterns)
5. `best-practices-testing-python-react.md` (write tests)

### 2. Building New Graph Query
**Reading order** (25-35 minutes total):
0. `focus-model.md` *(optional - if user requests focus alignment)*
1. `best-practices-age-graph-database.md` (Cypher patterns)
2. `best-practices-age-character-encoding.md` (escaping)
3. `best-practices-multi-tenancy.md` (tenant filtering)
4. `best-practices-asyncpg.md` (execution patterns)

### 3. Creating React Component
**Reading order** (20-30 minutes total):
0. `focus-model.md` *(optional - if user requests focus alignment)*
1. `best-practices-typescript-react-conventions.md` (conventions)
2. `best-practices-react.md` (patterns)
3. `best-practices-testing-python-react.md` (testing)
4. `best-practices-common-mistakes.md` (avoid pitfalls)

### 4. Deploying New Service
**Reading order** (30-40 minutes total):
0. `focus-model.md` *(optional - if user requests focus alignment)*
1. `best-practices-devops.md` (deployment commands)
2. `best-practices-kubernetes-deployment.md` (manifests)
3. `best-practices-architecture.md` (service integration)
4. `best-practices-debugging-python-k8s-skaffold.md` (troubleshooting)

### 5. Building Custom Droid
**Reading order** (60-90 minutes total):
0. `focus-model.md` *(optional - if user requests focus alignment)*
1. `best-practices-droid-subagents.md` (droid architecture)
2. `best-practices-droid-skills.md` (skill creation)
3. `best-practices-agent-handoffs.md` (delegation patterns)
4. `best-practices-preventing-scope-creep.md` (scope control)

### 6. Debugging Production Issue
**Reading order** (varies by issue):
0. `focus-model.md` *(optional - if user requests focus alignment)*
1. `best-practices-common-mistakes.md` (check common issues)
2. Domain-specific file (asyncpg, age, temporal, etc.)
3. `best-practices-debugging-python-k8s-skaffold.md` (if k8s)
4. `best-practices-devops.md` (diagnostic commands)

### 7. Implementing Fallback/Redundancy Logic
**Reading order** (20-25 minutes total):
0. `focus-model.md` *(optional - if user requests focus alignment)*
1. `best-practices-fallback-patterns.md` (fallback principles)
2. `best-practices-temporal.md` (if using Temporal workflows)
3. `best-practices-testing-python-react.md` (testing all 3 scenarios)
4. `best-practices-python-logging-security.md` (monitoring fallback usage)

### 8. Implementing API Endpoint
**Reading order** (35-45 minutes total):
0. `focus-model.md` *(optional - if user requests focus alignment)*
1. `best-practices-preventing-scope-creep.md` (verify scope)
2. `best-practices-python-conventions.md` (coding standards)
3. `best-practices-asyncpg.md` (database patterns)
4. `best-practices-multi-tenancy.md` (tenant filtering)
5. `best-practices-testing-python-react.md` (write tests)

### 9. Debugging Async Issue
**Reading order** (25-35 minutes total):
0. `focus-model.md` *(optional - if user requests focus alignment)*
1. `best-practices-python-async.md` (async patterns)
2. `best-practices-common-mistakes.md` (check pitfalls)
3. `best-practices-debugging-python-k8s-skaffold.md` (k8s debugging)

### 10. Security Review
**Reading order** (30-40 minutes total):
0. `focus-model.md` *(optional - if user requests focus alignment)*
1. `best-practices-multi-tenancy.md` (tenant isolation)
2. `best-practices-security-and-owasp.md` (OWASP checks)
3. `best-practices-python-logging-security.md` (secure logging)

### 11. Adding Temporal Activity
**Reading order** (35-45 minutes total):
0. `focus-model.md` *(optional - if user requests focus alignment)*
1. `best-practices-temporal.md` (workflow patterns)
2. `best-practices-python-async.md` (async patterns)
3. `best-practices-fallback-patterns.md` (failure handling)
4. `best-practices-testing-python-react.md` (activity tests)

### 12. Release or Hotfix Operations
**Reading order** (15-20 minutes total):
0. `focus-model.md` *(optional - if user requests focus alignment)*
1. `best-practices-git-flow-development.md` (branching strategy, release/hotfix commands)
2. `best-practices-git-workflow.md` (commit governance)
3. `best-practices-ci-cd-pipeline.md` (pipeline sync requirements)

### 13. Retrospective / Lessons Learned Review
**Reading order** (15-20 minutes total):
1. `best-practices-common-mistakes.md` (known failure catalog)
2. `best-practices-preventing-scope-creep.md` (governance patterns)
3. `.agents/work/[latest]-findings-*.md` (recent findings)
4. `AGENTS.md` (to identify gaps for updates)

---

## Maintenance

### Updating This Index

**When to update:**
- New reference file added to `.agents/reference/`
- Existing file renamed or reorganized
- File content significantly changes (new sections, deprecated patterns)
- Workflow chains identified through repeated usage

**How to update:**
1. Add new file to appropriate category
2. Update "Total Files" count at top
3. Add relevant triggers/error keywords
4. Update workflow chains if needed
5. Update checksum (see below)

### File Integrity Check

**Current checksum**: `SHA256:${timestamp}-${file_count}`
- **Last verified**: 2026-01-23
- **File count**: 51 files
- **Verification command**: `ls .agents/reference/*.md | wc -l`

**To regenerate checksum:**
```bash
cd .agents/reference
find . -name "*.md" -type f | sort | xargs sha256sum | sha256sum
```

### Index Template for New Files

When adding a new reference file to the index, use this template:

```markdown
- **`filename.md`** [PRIORITY MARKER] (line count)
  - **Use when**: Brief description of when to consult
  - **Topics**: Key topics covered (comma-separated)
  - **Reading time**: X minutes
  - **Related**: Other files to read before/after
  - **Triggers**: Keywords that suggest reading this file
  - **Error keywords**: (if applicable) Error messages that point here
```

---

## Related Resources

- **Main coding guidelines**: [`../../AGENTS.md`](../../AGENTS.md)
- **Active work context**: [`../handoff.md`](../handoff.md)
- **Local development setup**: [`../../LOCAL_DEVELOPMENT.md`](../../LOCAL_DEVELOPMENT.md)
- **System architecture**: [`best-practices-architecture.md`](best-practices-architecture.md)

---

**Index Maintained By**: Development team
**Review Frequency**: Monthly (or when 3+ files change)
**Next Review**: 2026-02-12
**Contact**: See AGENTS.md for team contacts
