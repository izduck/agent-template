# AGENTS.md: AI Agent Coding Guide

**For AI agents performing coding tasks in this repository.**

→ **Context alignment protocol**: `.agents/reference/INDEX.md`
→ **Fast-path rules**: `.agents/reference/GUARDRAILS.md`
→ **Focus Model methodology**: `.agents/reference/focus-model.md`

---

## Critical Guardrails — ALWAYS ACTIVE

These rules apply to ALL interactions, even without loading additional context.

### Scope Discipline (CRITICAL)

**Implement ONLY what is explicitly requested. No more.**

1. **NEVER** modify code outside current task scope
2. **NEVER** add "helpful" improvements not requested
3. **NEVER** implement "future-proofing" unless explicitly asked
4. **ALWAYS** verify scope boundaries before starting work

---

### Action Intent Detection

**Before any work, determine: ACTION or CONSIDERATION?**

**ACTION signals** (proceed with implementation):
- "implement", "fix", "add", "create", "modify", "refactor", "build"
- "review" (code review), "analyze", "investigate", "debug"

**CONSIDERATION signals** (HALT - do NOT plan implementation):
- "consider", "think about", "what do you think of this"
- "take no action", "don't do anything yet", "but wait"
- "I'll give more details", "I'll clarify later"

**When CONSIDERATION detected**:
1. Summarize what you understood
2. Ask clarifying questions
3. WAIT for explicit "go ahead" or "implement"

---

### Git Commit Governance

**ASK user for explicit permission before any `git commit` operation.**

**Implicit consent**: A direct git verb in imperative form counts as explicit permission:
- "commit this", "push to origin", "merge it" → consent for that operation
- "save my work", "ship it", "we're done" → ask for confirmation first

1. Summarize all changes clearly
2. Present permission request to user
3. Wait for explicit YES/NO response

---

### Security Awareness

- **NEVER** echo secrets, keys, or credentials in responses
- **NEVER** suggest hardcoded secrets in code
- **NEVER** log sensitive data

---

### Output Self-Check

Before completing implementation, verify your output doesn't contain:

| Signal | Risk | Action |
|--------|------|--------|
| `f"SELECT ... {var}"` | SQL injection | Use parameterized queries |
| `except Exception: pass` or bare `except:` | Error swallowing | Handle or re-raise; use specific exceptions |
| Hardcoded URLs/keys | Security | Use environment variables |
| Missing `await` on async call | Runtime error | Always await I/O |
| `useState` for server data (React) | Stale data | Use React Query |
| `: any` type (TypeScript) | Type safety loss | Use `unknown` or specific type |
| New dependency added | Unapproved blast radius | Ask user before installing |
| API route/schema/contract modified | Breaking change risk | Confirm with user before changing |
| Retrying on parse/format/validation error | Infinite waste | Classify as non-retryable; only retry transient failures |
| Raw LLM output fed to strict parser | Parse failure | Strip code fences, validate format before parsing |
| Shell script missing `set -euo pipefail` | Cascading failure | Add safe shell defaults + trap cleanup |

If detected: STOP, fix before proceeding.

### Enforcement Effectiveness

Guardrail reliability follows a spectrum: **structural** (forced tool sequences, pattern matching) > **behavioral** (checklists, self-checks) > **aspirational** (prose guidance). When designing new guardrails, prefer structural enforcement.

---

## Operational Guardrails — ALWAYS ACTIVE

These guardrails limit blast radius for high-impact actions.

### Dependency Addition

**Never add new packages (npm, pip, poetry, etc.) without explicit user approval.**

If a task requires a new dependency, state the package name, version, and justification before installing. Existing dependencies are fine to use.

### API Contract Changes

**Modifications to API schemas, route signatures, or response contracts require explicit user approval.**

Summarize the contract change and its downstream impact before proceeding. Internal refactors that preserve the contract do not require approval.

### High File-Count Changes

**For tasks modifying more than 5 files, pause and confirm scope with the user before proceeding.**

This prevents unintended scope expansion. If the task naturally requires many files (e.g., a rename across the codebase), state the file count and get approval.

---

## Agent Directive

### Scoping Changes

- **Default scope**: Single service (limits blast radius)
- **Cross-cutting changes**: Only when justified

### Using Tools

- Use `rg` (ripgrep) instead of `grep`
- Keep patches surgical (one concern per commit)
- Check `git status` before large changes

---

## Conventions Summary

### Python

- `snake_case` functions, `PascalCase` classes, type hints required
- `async def` + `await` for ALL I/O, f-strings only
- Line length: 100 chars max

### TypeScript/React

- `PascalCase` components, NO `any` types
- React Query for server data (never `useState` for server state)
- Tailwind CSS only

### Testing

- pytest fixtures (not unittest), 80%+ coverage
- Commands: `make test` (Python), `npm test` (React)

---

## Common Mistakes

| Mistake | Risk | Prevention |
|---------|------|------------|
| Missing `await` | Runtime error | Always await I/O |
| SQL concatenation | Injection | Use ORM |
| `except Exception: pass` or bare `except:` | Error swallowing | Handle or re-raise; use specific exceptions |
| `any` type | Type safety loss | Use `unknown` |

---

## Context Alignment

The protocol has two tiers. Most tasks use the Default path.

**Default Protocol** (TRIVIAL / STANDARD tasks — single-file changes, bug fixes, reviews):
1. Read `GUARDRAILS.md` + 1-2 domain files (use INDEX.md Quick Lookup tables)
2. Implement

**Full Protocol** (COMPREHENSIVE / FULL tasks — multi-file features, architecture, security-sensitive):
1. Read `.agents/reference/INDEX.md`
2. Follow the full Context Alignment Protocol (Steps 3-8)
3. Load CRITICAL files + domain files
4. Proceed with implementation

→ **Full protocol**: `.agents/reference/INDEX.md` § Context Alignment Protocol
→ **Fast-path rules**: `.agents/reference/GUARDRAILS.md`
→ **Focus Model methodology**: `.agents/reference/focus-model.md`

---

## Code Review Scope

When reviewing code:
1. **Review ONLY what changed** - Not surrounding code
2. **Distinguish issue types**:
   - **Must Fix**: Bugs, security in NEW code
   - **Observation**: Style, naming - note but don't prescribe
3. **Working code is not broken** - Style preferences are observations

---

## Related Documentation

| Resource | Purpose |
|----------|---------|
| `.agents/reference/INDEX.md` | Navigation hub + Context Alignment Protocol |
| `.agents/reference/GUARDRAILS.md` | Fast-path rules (~150 lines) |
| `.agents/reference/focus-model.md` | Focus Model methodology |
| `.agents/reference/best-practices-agents-md.md` | AGENTS.md maintenance guide |
| `.agents/reference/best-practices-agents-md-structure.md` | AGENTS.md templates |
| `.agents/reference/best-practices-agents-md-optimization.md` | Scaling AGENTS.md |
| `.agents/reference/best-practices-droid-subagents.md` | Building autonomous droids |
| `.agents/reference/best-practices-droid-skills.md` | Creating agent skills |
| `.agents/reference/best-practices-factory-ai.md` | Factory.ai platform guide |
