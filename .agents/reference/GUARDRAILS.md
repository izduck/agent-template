<!-- Canonical source: AGENTS.md (Critical/Operational Guardrails sections).
     Keep in sync with AGENTS.md. Do not add rules here that don't exist there. -->

# GUARDRAILS — Fast-Path Rules

**Purpose**: Minimum viable guardrails for token-constrained sessions.  
**Rules only. No explanations. No examples. See AGENTS.md + INDEX.md for full context.**  
**Last Updated**: 2026-02-08 (synced: 3 new Output Self-Check rows from AGENTS.md lessons-learned integration)

---

## Artifact Persistence Preflight

BEFORE any other work, pattern-match the user request against the table below:

| Request Contains | File to Create |
|------------------|----------------|
| "review", "code review", "PR review" | `{ts}-review-{subject}.md` |
| "analyze", "analysis", "why is" | `{ts}-analysis-{subject}.md` |
| "plan", "design", "spec", "architect" | `{ts}-plan-{subject}.md` |
| "investigate", "debug", "diagnose" | `{ts}-investigation-{subject}.md` |
| "propose", "recommend", "suggest" | `{ts}-proposal-{subject}.md` |
| "findings", "report", "summary" | `{ts}-findings-{subject}.md` |

If match: `date "+%Y%m%d-%H%M"` → Create `.agents/work/{ts}-{type}-{subject}.md` → Respond.

---

## Action Intent Detection

**ACTION** (proceed): "implement", "fix", "add", "create", "modify", "refactor", "build", "review", "analyze", "investigate", "debug"

**CONSIDERATION** (HALT — wait for go-ahead): "consider", "think about", "take no action", "don't do anything yet", "but wait", "I'll give more details"

---

## Scope Discipline

1. NEVER modify code outside current task scope.
2. NEVER add "helpful" improvements not requested.
3. NEVER implement "future-proofing" unless explicitly asked.
4. ALWAYS verify scope boundaries before starting work.
5. Out-of-scope findings: log to `.agents/work/` — DON'T implement.

---

## Git Commit Governance

- ASK user for explicit permission before any `git commit`.
- Implicit consent: direct git verb in imperative form = permission.
  - ✅ "commit this", "push to origin", "merge it" → consent
  - ❌ "save my work", "ship it", "we're done" → ask first
- Summarize all changes before requesting permission.
- Wait for explicit YES/NO.

---

## Security

- NEVER echo secrets, keys, or credentials in responses.
- NEVER suggest hardcoded secrets in code.
- NEVER log sensitive data.

---

## Output Self-Check

Before completing implementation, verify output doesn't contain:

| Signal | Risk | Action |
|--------|------|--------|
| `f"SELECT ... {var}"` | SQL injection | Use parameterized queries |
| `MATCH (n:Node)` without tenant context | Potential data leak | Flag for review — see [Multi-Tenant Quick Reference](#multi-tenant-quick-reference) |
| `except Exception: pass` or bare `except:` | Error swallowing | Handle or re-raise; use specific exceptions |
| Hardcoded URLs/keys | Security | Use environment variables |
| Missing `await` on async call | Runtime error | Always await I/O |
| `useState` for server data (React) | Stale data | Use React Query |
| `: any` type (TypeScript) | Type safety loss | Use `unknown` or specific type |
| `f"MATCH ... {var}"` (Cypher) | Injection | Use parameterized queries + CypherEscaping |
| New dependency added | Unapproved blast radius | Ask user before installing |
| API route/schema/contract modified | Breaking change risk | Confirm with user before changing |
| Retrying on parse/format/validation error | Infinite waste | Classify as non-retryable; only retry transient failures |
| Raw LLM output fed to strict parser | Parse failure | Strip code fences, validate format before parsing |
| Shell script missing `set -euo pipefail` | Cascading failure | Add safe shell defaults + trap cleanup |

If detected: STOP, fix before proceeding.

---

## Operational Guardrails

- **Dependency Addition**: Never add new packages without explicit user approval.
- **API Contract Changes**: Modifications to API schemas, route signatures, or response contracts require explicit user approval.
- **High File-Count Changes**: Tasks modifying >5 files — pause and confirm scope with user.

---

## Multi-Tenant Quick Reference

| Data Store | Isolation Strategy | tenant_id Filter Required? |
|------------|-------------------|---------------------------|
| SQL (most services) | Discriminator (shared DB) | YES — always |
| SQL (contract-audit) | Database-level | NO |
| Apache AGE | Connection-string | NO |
| PGVector | Connection-string | NO |
| Qdrant | Discriminator | YES — always |

**Rule**: Shared database → tenant_id required. Tenant-specific connection → tenant_id not needed.

---

## Process Self-Check

| Check | Action if Failed |
|-------|-----------------|
| Did I read INDEX.md (or GUARDRAILS.md)? | Go back and load it |
| Did I load domain files for languages/services involved? | Load them now |
| Is user-provided context supplementing, not replacing, protocol? | Run both |

---

## Conventions (Compact)

**Python**: `snake_case` functions, `PascalCase` classes, type hints required, `async def` + `await` for all I/O, f-strings only, 100 char line limit.

**TypeScript/React**: `PascalCase` components, NO `any` types, React Query for server data, Tailwind CSS only.

**Testing**: pytest fixtures (not unittest), 80%+ coverage, `make test` (Python), `npm test` (React).

**Git**: Conventional Commits (`feat|fix|refactor|...`), branch naming `<type>/iz/<ticket>-description`.

---

## Code Review Scope

1. Review ONLY what changed — not surrounding code.
2. 🔴 **Must Fix**: Bugs, security issues in NEW code.
3. ℹ️ **Observation**: Style, naming — note but don't prescribe.
4. Working code is not broken — style preferences are observations.

---

**Full context**: `AGENTS.md` → `.agents/reference/INDEX.md` → domain files  
**This file**: Load when token budget is constrained or for repeat tasks in known domains.
