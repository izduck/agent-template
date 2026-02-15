# AGENTS.md: Structural Templates & Reference Guide

**For**: Teams implementing AGENTS.md files
**Purpose**: Quick-reference templates, checklists, and validation for AGENTS.md structure
**Status**: Operational reference (use alongside best-practices-agents-md.md)

---

## Quick Start: Choose Your Template

| Situation | Template | Size | Effort |
|-----------|----------|------|--------|
| Single project (Python/Node) | [Simple Project](#simple-project-template) | 300-500 lines | 2 hours |
| Growing monorepo (5+ services) | [Service-Based](#service-based-monorepo-template) | 400 lines (root) + service-specific | 4 hours |
| Large org (20+ services) | [Hierarchical](#hierarchical-monorepo-template) | 300 lines (root) + modular | 8+ hours |
| Existing file needs refactor | [Migration](#migration-checklist) | Varies | N/A |

---

## Template 1: Simple Project

**Use when**: Single codebase, <50k lines, one language, one team

```markdown
# AGENTS.md: [Project Name]

## Quick Start
- Setup: `[exact command]`
- Test: `[exact command]`
- Lint: `[exact command]`

## Tech Stack
[List key technologies and versions]

## Coding Standards

### Naming
- Functions/variables: `snake_case`
- Classes: `PascalCase`
- Constants: `UPPER_SNAKE_CASE`

### Type Hints (REQUIRED)
All functions must have complete type hints.
✅ Example: See `[path/to/good/example.py]`

### [Language-Specific Standards]
[2-3 more conventions specific to your language/framework]

## Project Structure
- `src/` - Source code
- `tests/` - Test files
- `docs/` - Documentation

## Testing
- Command: `[exact test command]`
- Coverage minimum: [percentage]%
- Test file location: `tests/module/test_[filename].py`

## Common Commands

\`\`\`bash
# Build
[exact command]

# Test
[exact command]

# Lint
[exact command]

# Format
[exact command]
\`\`\`

## Do's & Don'ts

### Do
- [Rule 1 with why]
- [Rule 2 with why]
- [Rule 3 with why]

### Don't
- ❌ [Anti-pattern 1 with why]
- ❌ [Anti-pattern 2 with why]

## When Stuck
1. Check this file (Quick Ctrl+F search)
2. Look at similar working code: `[path/to/examples]`
3. Check documentation: `[doc file]`
4. Ask in: `[communication channel]`

## Maintenance
- Updated: [Date]
- Next review: [Date 3 months out]
- Maintained by: [@person or @team]
```

**Size**: ~300 lines
**Time to completion**: 2 hours
**Test**: Try one agent interaction, verify they follow your standards

---

## Template 2: Service-Based Monorepo

**Use when**: 5-20 services, multiple languages, some specialization per service

### Root AGENTS.md

```markdown
# AGENTS.md: [Project Name]

## Quick Navigation

### Learning Paths
- **New to project?** See [ARCHITECTURE.md] and [LOCAL_DEVELOPMENT.md]
- **Python best practices**: See `.agents/reference/best-practices-async-python.md`
- **Testing patterns**: See `.agents/reference/best-practices-testing.md`
- **Active work**: See `.agents/handoff.md`

### By Service
See service-specific AGENTS.md for patterns:
- `api-service/AGENTS.md` (FastAPI)
- `worker-service/AGENTS.md` (Celery tasks)
- `frontend-app/AGENTS.md` (React)

## Universal Standards

### Naming
- Variables/functions: `snake_case`
- Classes: `PascalCase`
- Constants: `UPPER_SNAKE_CASE`

### Type Hints (REQUIRED)
All functions must have type hints. See `.agents/reference/best-practices-async-python.md`

### String Formatting
- Python: f-strings only
- JavaScript: template literals only

## Common Commands

\`\`\`bash
make test              # All tests
make test-coverage     # With coverage
make lint              # Lint and type check
make build             # Production build
\`\`\`

## Project Structure

- `api-service/` - Core REST API
- `worker-service/` - Background jobs
- `frontend-app/` - Web UI
- `.agents/reference/` - Domain-specific best practices
- `.agents/handoff.md` - Active work context

For service-specific guidance, see the service's own AGENTS.md

## Getting Help
1. Check this file
2. See service-specific AGENTS.md (e.g., `api-service/AGENTS.md`)
3. Check `.agents/reference/` for domain patterns
4. See `.agents/handoff.md` for active work
```

**Size**: ~300 lines
**Time to completion**: 2 hours (root only; services added iteratively)

### Service-Specific AGENTS.md Template

```markdown
# [Service Name]/AGENTS.md

## Service Overview
[2-3 sentences on what this service does]

## Tech Stack
- [Framework/language and version]
- [Key dependencies]
- [Any specialized tech]

## Common Commands

\`\`\`bash
make test m=[service-name]
make build m=[service-name]
[other service-specific commands]
\`\`\`

## Service-Specific Patterns

### [Pattern 1]
✅ **Good** - See `path/to/good/example.py`:
[Code snippet or description]

❌ **Avoid** - See `path/to/bad/example.py`:
[Code snippet or description]

### [Pattern 2]
[Repeat pattern]

## Critical Gotchas
- [Gotcha 1 specific to this service]
- [Gotcha 2 specific to this service]

## Dependencies
- See `pyproject.toml` or `package.json` for full list
- Adding new dependencies: contact [owner/team]

For general patterns, see root AGENTS.md or `.agents/reference/`
```

**Size**: ~200-300 lines per service
**Note**: Create as needed, don't force on small services

---

## Template 3: Hierarchical Monorepo

**Use when**: 20+ services, strong specialization, multiple teams, complex infrastructure

### Root AGENTS.md (Minimal)

```markdown
# AGENTS.md: [Large Project Name]

## Quick Navigation

### Learning Resources
- **New to project?** Start with [ARCHITECTURE.md] and [LOCAL_DEVELOPMENT.md]
- **Active work**: See `.agents/handoff.md`
- **Domain-specific**: See `.agents/reference/` subdirectory

### By Layer
- **Python services**: Shared patterns in `.agents/reference/best-practices-async-python.md`
- **Frontend apps**: Shared patterns in `.agents/reference/best-practices-react.md`
- **Infrastructure**: See `infra/AGENTS.md`
- **Temporal workflows**: See `temporal/AGENTS.md`

### By Service
Each major service has its own AGENTS.md:
- `services/response-orchestration/AGENTS.md`
- `services/conversation/AGENTS.md`
- `apps/client-portal/AGENTS.md`
- [List all major services]

## Universal Standards

### Naming
- Python: `snake_case` functions/variables, `PascalCase` classes
- TypeScript: `camelCase` functions, `PascalCase` components
- All: `UPPER_SNAKE_CASE` constants

### Type Hints (REQUIRED)
All functions must have type hints.

### Multi-Tenant Awareness
All database queries must include tenant_id. No exceptions.

See `.agents/reference/best-practices-multi-tenancy.md` for patterns.

## Common Commands

\`\`\`bash
make krun                    # Start full local environment
make test                    # Run all tests
make test m=service-name     # Test single service
make lint                    # Lint all
\`\`\`

## Getting Started
1. See [LOCAL_DEVELOPMENT.md] for setup
2. Choose your service in directory list
3. Read its AGENTS.md for specific patterns
4. Check `.agents/reference/` for shared patterns
5. Reference actual working code in codebase

---

## Directory Structure

\`\`\`
services/
├── service-1/
│   ├── AGENTS.md
│   └── src/
├── service-2/
│   ├── AGENTS.md
│   └── src/
└── [more services]

apps/
├── frontend-1/
│   ├── AGENTS.md
│   └── src/
└── [more apps]

infra/
├── AGENTS.md
└── [infrastructure config]

temporal/
├── AGENTS.md
├── worker-1/
│   ├── AGENTS.md
│   └── temporal_code/
└── [more workers]

.agents/
├── handoff.md
└── reference/
    ├── best-practices-async-python.md
    ├── best-practices-asyncpg.md
    ├── best-practices-react.md
    ├── best-practices-testing.md
    ├── best-practices-multi-tenancy.md
    └── [more domain guides]
\`\`\`
```

**Size**: ~250 lines (root) + service-specific files
**Time to completion**: 8+ hours (start with root + 3-5 major services)

---

## Reference Files Organization (`.agents/reference/`)

### Recommended Files (by domain)

```
best-practices-async-python.md          (Python async/await patterns)
best-practices-asyncpg.md               (Database query patterns)
best-practices-testing.md               (Test structure and patterns)
best-practices-[framework].md           (React, FastAPI, Next.js, etc.)
best-practices-multi-tenancy.md         (Tenant isolation patterns)
best-practices-temporal.md              (Workflow orchestration)
best-practices-graphdb.md               (Graph queries if applicable)
style-guide.md                          (Code formatting, naming)
security.md                             (Secret handling, data protection)
performance.md                          (Optimization, profiling)
```

### Each Reference File Structure

```markdown
# Best Practices: [Domain]

## When to Use This Guide
[What problem does this solve?]
[What role/team should read this?]

## Core Principles
1. [Principle 1 - why it matters]
2. [Principle 2 - why it matters]
3. [Principle 3 - why it matters]

## Patterns

### Pattern 1: [Name]
✅ **Good** - Why this works:
[Code snippet]

❌ **Avoid** - Why not:
[Code snippet]

**When to use**: [Conditions]
**Trade-offs**: [Any downsides?]

### Pattern 2: [Name]
[Repeat structure]

## Common Mistakes

### Mistake 1: [Common error]
Problem: [What goes wrong]
Solution: [How to fix]
Prevention: [How to avoid]

### Mistake 2: [Common error]
[Repeat structure]

## Testing This Pattern
[How to verify you've applied it correctly]

## References
[Links to related guides or external docs]

---
Last updated: [Date]
Maintained by: [@person or @team]
```

---

## Handoff Document Template

**Location**: `.agents/handoff.md`
**Purpose**: Maintain context between sessions without full history review

```markdown
# Handoff: Active Work & Context

**Last Updated**: [Date]
**Current Focus**: [What's being worked on]

## What Was Done (Last Session)

### Completed
- ✅ [Task 1]
- ✅ [Task 2]
- ✅ [Task 3]

### Context
[Brief 2-3 sentence summary of why these changes matter]

## What's In Progress

### Currently Working On
[Description of active work]

**Files Modified**: [List changed files]
**Status**: [Percentage complete, blockers, next steps]

## What's Blocked/Waiting

### Blocker 1: [Name]
- **Issue**: [What's blocking progress]
- **Who/what is blocking**: [External dependency, decision needed, etc.]
- **Impact**: [How does this affect other work]
- **Next step**: [What needs to happen to unblock]

## Key Decisions Made
- [Decision 1]: [Why chosen]
- [Decision 2]: [Why chosen]

## Critical Context for Next Session

### Code Changes
- Service 1: [What changed and why]
- Service 2: [What changed and why]

### Configuration
- [Any configuration changes needed]
- [Environment variables added/changed]

### Dependencies
- [New dependencies added and why]
- [Breaking changes to existing dependencies]

### Testing Status
- [What's been tested]
- [What still needs testing]
- [Known test failures and why]

## Useful Commands

\`\`\`bash
# [Command 1]
[exact command]

# [Command 2]
[exact command]
\`\`\`

## Next Steps (Priority Order)

1. [Next immediate task]
2. [Task after that]
3. [Follow-up task]

## Known Issues
- [Issue 1]: [Impact and workaround]
- [Issue 2]: [Impact and workaround]
- None currently

---

**By**: [@person]
**Estimated time for next session**: [hours]
```

---

## Validation Checklist

Use this when your AGENTS.md is complete:

### Structure
- [ ] Quick navigation section at top (for large files)
- [ ] Clear section headings (good for Ctrl+F)
- [ ] Related files linked (docs/, README, other AGENTS.md files)
- [ ] Maximum line count respected (300-500 for simple, 400 for root of monorepo)

### Content Quality
- [ ] All commands are exact and copy-pasteable
- [ ] Examples reference real files in codebase
- [ ] Rules have "why" explanation, not just "don't do this"
- [ ] No contradictory guidance
- [ ] No outdated information (version numbers are current)

### Comprehensiveness
- [ ] Naming conventions included
- [ ] Build/test/lint commands included
- [ ] Type hints requirement stated
- [ ] Key technologies listed
- [ ] Project structure explained
- [ ] Testing approach defined
- [ ] 3-5 critical gotchas listed

### Maintainability
- [ ] Clear ownership (who maintains this?)
- [ ] Review schedule (when to update?)
- [ ] Version control (changes tracked with why)
- [ ] Easy to scan (good for agents reading quickly)

### Links & References
- [ ] All external links valid
- [ ] File paths accurate (use absolute or relative from root)
- [ ] No broken cross-references to other AGENTS.md files
- [ ] References to docs/ files exist

---

## Decision Tree: What Goes in AGENTS.md?

Use this to determine if content belongs in AGENTS.md or elsewhere:

```
Does this guidance apply to agents/developers working on the codebase?
├─ NO → Put it somewhere else (docs/, README, comments)
└─ YES → Does the agent need it for EVERY file they edit?
    ├─ NO → Specialized reference file (`.agents/reference/domain.md`)
    ├─ YES → Does it vary by service/module?
    │   ├─ NO → Root AGENTS.md
    │   └─ YES → Service-specific AGENTS.md
    └─ Is this a one-time setup instruction?
        ├─ YES → LOCAL_DEVELOPMENT.md (not AGENTS.md)
        └─ NO → AGENTS.md
```

### Examples

**What goes in AGENTS.md**:
- Naming conventions (applies everywhere)
- Type hint requirements (applies everywhere)
- Build/test/lint commands (agents use daily)
- Critical gotchas (prevent common mistakes)
- Link to specialized guidance (for deeper patterns)

**What goes in `.agents/reference/`**:
- Database query patterns (deep expertise)
- React component patterns (specific to React)
- Testing strategies (conditional on project type)
- Performance optimization (optional reading)

**What goes in `docs/`**:
- Architecture decisions (historical context)
- API reference (autogenerated if possible)
- Database schema (autogenerated if possible)
- Deployment procedures (operational)

**What goes in `README.md`**:
- What the project does (human-facing)
- How to contribute (for humans)
- Links to documentation (navigation)

**What goes in code comments**:
- Why this specific implementation (not the obvious "what")
- Known limitations (context for future changes)
- References to external specs (where to learn more)

---

## Migration Checklist: Refactoring Existing AGENTS.md

Use this when converting a monolithic AGENTS.md to modular structure:

### Phase 1: Audit (1-2 hours)
- [ ] Count lines in current AGENTS.md
- [ ] List all major sections
- [ ] Identify which sections are duplicated/overlapping
- [ ] Note any service-specific content mixed in

### Phase 2: Plan (1 hour)
- [ ] Decide on target structure (simple/service-based/hierarchical)
- [ ] Identify which sections → root, which → reference files, which → service-specific
- [ ] List all reference files to create
- [ ] Plan service-specific files to create

### Phase 3: Extract (2-4 hours)
- [ ] Create `.agents/reference/` directory structure
- [ ] Extract domain-specific content to reference files
- [ ] Extract service-specific content to service AGENTS.md files
- [ ] Create `.agents/handoff.md` template

### Phase 4: Consolidate (1-2 hours)
- [ ] Keep only high-level guidance in root AGENTS.md
- [ ] Add "Quick Navigation" section linking to everything
- [ ] Add cross-references between files
- [ ] Verify no content is orphaned

### Phase 5: Validate (30 minutes)
- [ ] Run validation checklist on each file
- [ ] Test cross-references (follow all links)
- [ ] Verify no duplication between files
- [ ] Get team feedback

### Phase 6: Commit (15 minutes)
```bash
git add AGENTS.md .agents/reference/ [service]/AGENTS.md
git commit -m "refactor(AGENTS.md): Modularize into hierarchical structure

- Root AGENTS.md: Essential guidance only (~400 lines)
- .agents/reference/: Domain-specific best practices
- Service AGENTS.md: Service-specific patterns
- .agents/handoff.md: Context continuity between sessions

See .agents/reference/best-practices-agents-md-structure.md for templates"
```

---

## Common Mistakes in AGENTS.md Structure

### ❌ Mistake: Too Many Nested AGENTS.md Files

```
src/
├── AGENTS.md              # Root
├── components/
│   ├── AGENTS.md          # OK - component-level
│   ├── buttons/
│   │   └── AGENTS.md      # TOO SPECIFIC
│   └── forms/
│       └── AGENTS.md      # TOO SPECIFIC
```

**Problem**: Agents waste time finding relevant guidance

**Solution**: Max 2-3 levels
```
src/
├── AGENTS.md              # Root
├── components/
│   └── AGENTS.md          # One level deep is enough
└── utils/
    └── AGENTS.md          # One level deep is enough
```

---

### ❌ Mistake: Inconsistent Section Names

```
File 1: "## Testing"
File 2: "## Test Strategy"
File 3: "## How to Test"
```

**Problem**: Agents can't find sections consistently

**Solution**: Standardize across all AGENTS.md files
```
All files use: "## Testing" consistently
```

---

### ❌ Mistake: Broken Links Between Files

```
root/AGENTS.md says: "See `services/api/AGENTS.md` for details"
But file doesn't exist, or path is wrong
```

**Problem**: Agents follow broken references, get confused

**Solution**: Validate all paths before committing
```bash
# Check all relative links exist
grep -r "AGENTS.md\|\.md" root/AGENTS.md | while read link; do
  file=$(echo "$link" | sed 's/.*`\([^`]*\).*/\1/')
  test -f "$file" || echo "BROKEN: $file"
done
```

---

### ❌ Mistake: Stale "Last Updated" Dates

```
"Last Updated: August 2024"  # But it's December now, and content changed
```

**Problem**: Agents don't know if guidance is current

**Solution**: Update dates when you update content
```markdown
---
Last Updated: 2024-12-31
Next Review: 2025-03-31
Maintained by: @backend-team
```

---

## Size Guidelines by File Type

| File Type | Min | Target | Max | Notes |
|-----------|-----|--------|-----|-------|
| Root AGENTS.md (simple) | 200 | 400 | 500 | Concise, links to details |
| Root AGENTS.md (monorepo) | 250 | 350 | 500 | Navigation-heavy, links out |
| Service AGENTS.md | 150 | 250 | 400 | Service-specific only |
| Reference file (domain) | 300 | 600 | 1,000 | Deep expertise, multiple patterns |
| Handoff document | 200 | 400 | 600 | Status updates, context |

**If your file is larger**: Extract content to reference files or external docs.

**If your file is smaller**: Okay! Not all services/domains need AGENTS.md.

---

## Integration with Root AGENTS.md Example

Here's how your root AGENTS.md should reference these templates:

```markdown
# AGENTS.md: [Project Name]

## Quick Navigation

### For Agent Guidance
- **How should I structure AGENTS.md?** See `.agents/reference/best-practices-agents-md-structure.md`
- **How do I write effective AGENTS.md?** See `.agents/reference/best-practices-agents-md.md`
- **How do I scale AGENTS.md for a large monorepo?** See `.agents/reference/best-practices-agents-md-scaling.md`

### For Project Guidance
[... rest of your guidance]
```

---

## Quick Reference: Which File to Read

| Question | Read This | Time |
|----------|-----------|------|
| "How do I write my first AGENTS.md?" | best-practices-agents-md.md | 30 min |
| "What should go in my AGENTS.md?" | This file (templates) | 15 min |
| "How do I structure root AGENTS.md?" | Section 2 (templates) | 10 min |
| "How do I organize a monorepo?" | best-practices-agents-md-scaling.md | 45 min |
| "What's my next task?" | .agents/handoff.md | 5 min |
| "How do I write async Python?" | .agents/reference/best-practices-async-python.md | 20 min |

---

## Support & Feedback

These templates are starting points. Adapt them to your project:
- Add sections specific to your tech stack
- Remove sections not relevant to your team
- Create new service-specific templates as needed
- Update examples to reference your actual codebase

Keep your AGENTS.md living and evolving with your project.

---

**Last Updated**: 2025-12-31
**Purpose**: Structural reference and templates for AGENTS.md files
**See Also**: 
- best-practices-agents-md.md (foundational guide)
- best-practices-agents-md-scaling.md (scaling patterns)
