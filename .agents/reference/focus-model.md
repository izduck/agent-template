# Bringing Ideas into Focus: A Framework for Effective Agentic Software Development

## A Mental Model for Human-AI Collaboration in the Product Development Lifecycle

---

## Executive Brief

> For leaders responsible for AI-assisted delivery outcomes. No technical background required. ~3 minutes.

Organizations adopting AI coding assistants and agentic development tools face a predictable failure pattern: initial productivity gains erode as teams discover that AI interactions drift from requirements, lose context, and produce inconsistent output across sessions. These failures are not caused by model limitations — they are caused by a mismatch between how teams interact with AI and how AI actually works.

The Focus Model is a lightweight framework that corrects this mismatch. It provides:

- **Five composable operations** that structure AI interactions from simple prompts to full development workflows, scaled to task complexity. Teams adopt incrementally — no process overhaul required.
- **A checkpoint system** that preserves decisions, requirements, and design state as durable documents. When AI sessions are interrupted or context is lost, teams resume from checkpoints rather than starting over. The litmus test: *"If I gave this artifact to a fresh session with no other context, would the agent produce output consistent with our requirements?"*
- **A failure-mode vocabulary** that names common AI interaction failures (drift, hallucination, context loss) and pairs each with a specific correction. Teams diagnose problems faster because they have a shared language for what went wrong.

**What to expect**: Reduced rework from AI drift, faster time from requirements to working code, and fewer incidents where context loss forces teams to re-derive earlier decisions.

**What it costs**: Zero tooling investment. The framework operates through prompt discipline and document artifacts. It layers onto existing workflows and AI tools without requiring new infrastructure.

**Governance implication**: The checkpoint artifacts create an auditable trail of requirements, design decisions, and implementation rationale — a side effect of the methodology, not an additional compliance burden.

**Next step**: Ask your engineering leads to pilot the framework on one feature or bug-fix cycle using the measurement template in §10, then compare correction cycles, time-to-implementation, and context-loss incidents against a baseline task.

> For the technical methodology, continue to [Section 1](#1-introduction) below.

> **Validation status**: The framework is based on observed patterns in agentic software development but has not yet been validated through controlled study. The measurement starter kit in §10 provides a template for teams to generate their own before/after data.

### For Executives and Engineers

- **For executives**: A lightweight governance model for improving delivery predictability and reducing rework from AI drift.
- **For engineers**: A composable toolkit of focus operations and an artifact system for keeping agentic work aligned from requirements to implementation.

### Reader guide (choose a path)

- **Exec 7-minute read**: §1 (Problem) → §4 (Five primitives) → §6 (Recovery protocol) → §10 (Recommendations)
- **Engineer deep dive**: §1–§10 + Appendices

If you only take one thing from this paper: separate **think** (analysis) from **do** (action), serialize decisions into **artifacts**, and test each checkpoint with the Coherence Gate: *"Would a fresh session stay aligned from this artifact alone?"*

### Key terms (30-second glossary)

- **Focus**: intentionally shaping model output toward a target outcome using prompts, context, and constraints.
- **Coherence**: how aligned outputs are with the target (operationally: fewer correction cycles and less drift).
- **Primitive**: one atomic focus operation (system prompt, analysis prompt, action prompt, artifact/checkpoint, REPL loop).
- **Stage**: one step in the 7-stage Coherence Pipeline (a full “projector” assembly).
- **Artifact / checkpoint**: a durable document that captures the current coherence state and decisions.
- **REPL**: iterative loop within a stage (read output → correct → re-run) until “good enough.”

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Background: How LLMs Actually Work](#2-background-how-llms-actually-work)
   - [Related Work](#25-related-work)
3. [The Focus Model: Core Framework](#3-the-focus-model-core-framework)
4. [Atomic Focus Operations](#4-atomic-focus-operations)
5. [The Coherence Pipeline: Staged Development](#5-the-coherence-pipeline-staged-development)
6. [Context Window Recovery](#6-context-window-recovery)
7. [Diagnosis and Correction: When Focus Fails](#7-diagnosis-and-correction-when-focus-fails)
8. [Anti-Patterns: Common Mistakes](#8-anti-patterns-common-mistakes)
9. [Worked Examples](#9-worked-examples)
10. [Conclusion and Recommendations](#10-conclusion-and-recommendations)
11. [Appendix A: Optics Primer for Engineers](#appendix-a-optics-primer-for-engineers)
12. [Appendix B: The Mathematics of LLM Inference](#appendix-b-the-mathematics-of-llm-inference)
13. [References](#references)

---

## 1. Introduction

### The Problem with "Conversation"

When we describe interactions with Large Language Models as "conversations," we import assumptions from human dialogue: turn-taking, shared memory, mutual understanding, progressive relationship building. These assumptions are misleading.

An LLM has no memory between API calls. It builds no relationship with you. Each response is computed fresh from the full input context. What feels like a conversation is actually a series of independent function evaluations where you, the human, manage continuity by carefully constructing each input.

This mismatch between mental model and reality produces predictable failures:

- Teams often assume the model "remembers" earlier context (it only sees what's in the current window)
- Teams often assume the model "understands" their intent (it predicts likely continuations)
- Teams often assume corrections accumulate (they may be lost if context is truncated)

### Problem Statement

**Core problem**: Teams treat LLM interaction as conversation, but the model operates as stateless inference over the current context window.

**Contributing factors**:

- Misleading conversational metaphors that imply memory, shared understanding, and continuity
- Context window limits that drop early decisions and requirements
- Lack of structured checkpoints to preserve and reapply coherence

**Impact**:

- Drift from requirements and repeated correction cycles
- Lost context leading to contradictory outputs
- Slower delivery and reduced trust in agentic workflows

### A Better Mental Model

This white paper proposes an alternative: **the Focus Model**. Instead of conversation, think of each interaction as applying focus to undifferentiated potential.

Consider a light source. Unfocused, it illuminates everything dimly. Pass that light through a lens, and it concentrates on a specific point. Pass it through a series of lenses and filters, and you can project a precise image. Imagine an analog film projector.

An LLM's capacity is like that unfocused light—vast but diffuse. Each prompt acts as a lens, focusing the model's latent knowledge toward a specific output. A well-designed interaction is like a well-designed optical system: each element contributes to bringing the final image into sharp focus.

But you do not always need the full projector. A single lens held up to the light is already a focusing tool—simpler, faster, immediately useful. The Focus Model works the same way. Its simplest application is a single well-crafted prompt. Its most comprehensive is a seven-stage development pipeline. Everything in between is a valid assembly of the same underlying primitives. Structure is opt-in, scaled to task complexity: a flashlight for a quick fix, a projector for a feature epic.

### Composition Over Configuration

The Focus Model favors composition over configuration. Rather than prescribing a fixed process, it provides five atomic operations that practitioners compose to match task complexity. The operations are independently useful, composable in arrangements matched to the task, and incrementally adoptable. You are already using the Focus Model every time you write a system prompt—you are just applying one primitive. Adding more primitives adds more structure. None is mandatory.

This opt-in philosophy means the Focus Model has zero minimum overhead. It meets practitioners where they are and scales with them as tasks grow in complexity and risk.

### Who This Paper Is For

This paper targets software engineers learning to work effectively with AI coding assistants and agentic development tools. It assumes:

- Basic familiarity with LLMs (you've used ChatGPT, Claude, or similar)
- Software development experience (you understand requirements, design, implementation)
- No prior knowledge of optics (we provide a primer in [Appendix A](#appendix-a-optics-primer-for-engineers))

### What This Looks Like in Practice

Before introducing the framework, here is what unfocused interaction looks like — and why it fails.

**Task**: Add a date filter to the invoice query endpoint.

```text
User: Add a date filter to the invoice endpoint.

Agent: Here's the updated code:

def get_invoices(start_date=None, end_date=None):
    query = "SELECT * FROM invoices"
    if start_date:
        query += f" WHERE date >= '{start_date}'"
    if end_date:
        query += f" AND date <= '{end_date}'"
    return db.execute(query)

User: This has SQL injection. Also, we use an ORM, not raw SQL.

Agent: Sorry! Here's the ORM version:

def get_invoices(start_date=None, end_date=None):
    query = session.query(Invoice)
    if start_date:
        query = query.filter(Invoice.date >= start_date)
    if end_date:
        query = query.filter(Invoice.date <= end_date)
    return query.all()

User: You forgot access control. We're multi-tenant.

Agent: Right, here's the updated version...
```

**Diagnosis**: Skipped collimator (no requirements clarification), no domain context (didn't know about the ORM, multi-tenancy), diffraction (filled gaps with assumptions — raw SQL, single-tenant), multiple correction cycles wasted. Sections 3-5 introduce the framework that prevents these failure modes. Section 9, Example 3 shows the same task completed with focused interaction — zero correction cycles.

---

## 2. Background: How LLMs Actually Work

### The f(x) Abstraction

Under the hood, LLM inference is linear algebra—embedding, attention, feed-forward layers, repeated dozens to hundreds of times (see Appendix B for the full forward-pass walkthrough). For our purposes, we can skip the internals and focus on what matters for practitioners, a prompt and response cycle can be abstracted as a function:

```math
response = f(x; θ, s)
```

Where:

- **x** = full input (system prompt + conversation history + current message + injected context)
- **θ** = model weights (fixed after training)
- **s** = sampling parameters (temperature, top-p, etc.)
- **f(x)** = the model's transformation function

With deterministic sampling (temperature=0), this becomes a pure function: identical inputs always produce identical outputs. The apparent creativity comes from the combinatorial explosion of possible inputs, not from randomness in the function itself.

**Key insight:** The model is stateless at inference time. There is no hidden memory, no accumulating relationship. "Memory" is simulated by including conversation history in x, while system-level tooling can persist state externally. If history is truncated or lost, so is the model's effective "memory."

---

## 2.5. Related Work

The Focus Model builds on several lines of prior research. This section consolidates the relevant work; subsequent sections reference it by citation number.

**Function composition.** The idea of treating LLM interactions as function composition has precedent. The **Graph of Thoughts** framework (Besta et al., 2023) models LLM outputs as vertices in a graph, with composition operations as edges [1]. **LangChain's composition module** explicitly supports chaining prompts as composed functions [2]. The **Chameleon framework** (Lu et al., 2023) synthesizes programs from composed LLM calls and external tools [3]. The Focus Model extends this idea from individual reasoning steps to entire conversations, and grounds it in an intuitive visual analogy for practitioners.

**Iterative refinement.** Work such as **Self-Refine** (Madaan et al., 2023) [4] and **ReAct** (Yao et al., 2023) [5] shows that staged feedback loops improve alignment and correctness. The Focus Model aligns with these findings while providing a more intuitive visual framework for practitioners.

**Multi-agent coordination and human-in-the-loop.** Multi-agent frameworks like **AutoGen** (Wu et al., 2023) provide coordinated agent roles and orchestration patterns [6]. **LangGraph's interrupt system** provides state management during human-in-the-loop pauses [7]. Human-in-the-loop research (e.g., Amershi et al., 2014) highlights review-and-approve workflows, active learning loops, and confidence-threshold escalation [8]. The Focus Model frames these mechanisms through the focus/correction analogy, making the *purpose* of each mechanism intuitive, and connects them to the PDLC structure via the "checkpoint as coherence serialization" mental model.

**Long-context behavior.** Research on long-context behavior — including the **"lost in the middle" phenomenon** where attention to mid-context tokens decays (Liu et al., 2023) [9] — underscores how coherence degrades without intentional focus maintenance.

---

## 3. The Focus Model: Core Framework

### The Optical Analogy

```text
Optical model (intuition)
  [Bulb] -> [Reflector] -> [Condenser] -> [Film] -> [Lens] -> [Aperture] -> [Screen]

LLM interaction mapping
  Model capacity
    -> System prompt (direction)
    -> Requirements (scope focus)
    -> Domain context (specific content)
    -> Implementation details (sharpen)
    -> Constraints/guardrails (limit)
    -> Output
```

*Figure 1: Focus Model system diagram (optical analogy).*

Imagine a film projector. The bulb produces raw light — high energy, undifferentiated, illuminating nothing in particular. That light passes through a series of optical elements (reflector, condenser, film frame, projection lens, aperture), each transforming the signal before it reaches the screen. The final image is the cumulative result of all transformations applied in sequence.

The minimal assembly — model capacity plus a system prompt — is already applying focus. The full projector uses every element. Both are valid applications of the same framework; the practitioner chooses how many lenses the task requires. The table mapping each optical element to its LLM equivalent, and the composition formula that formalizes this sequence, appear in Section 4.

### Coherence State

We define **coherence** as the degree to which a model's outputs align with the target outcome established in the requirements and prior artifacts. High coherence means the model is producing outputs that advance the goal. Low coherence means outputs are scattered across the possibility space — plausible but not useful.

Coherence is not directly measurable (there is no "coherence meter"), but it is observable through three proxy metrics:

1. **Correction cycles** — fewer corrections per stage means higher coherence. If the human rarely needs to redirect, the focus is sharp.
2. **Recovery fidelity** — after a context-loss event and artifact reload, how many corrective turns are needed before the agent is back on track? Fewer turns means coherence was well-serialized in the artifacts.
3. **First-pass acceptance** — does the artifact produced by a stage satisfy its acceptance criteria on the first iteration of the REPL loop? Consistent first-pass acceptance is the strongest practical signal of high coherence.

These are not coherence itself — they are how practitioners detect its presence or absence.

#### Coherence Gradient

For communication between practitioners — and between practitioners and agents — it helps to name coherence levels rather than treat it as a binary:

| Level | Signal | Example |
|-------|--------|---------|
| **Incoherent** | Output contradicts requirements or prior artifacts | Agent ignores access control requirements after they were specified in the design doc |
| **Drifting** | Output is plausible but diverging from target | Agent uses correct patterns but applies them to the wrong feature or scope |
| **Aligned** | Output tracks requirements; minor corrections needed | Implementation is close but misses an edge case identified in gap analysis |
| **Locked** | Output matches target; corrections are cosmetic | Code matches design doc; only naming or formatting adjustments remain |

When a practitioner says "coherence dropped after the context recovery," they can now say "we went from Locked to Drifting" — a more precise diagnosis that points toward specific corrections (re-read the design artifact, verify the agent loaded it).

This gradient is also useful for **agentic tools consuming the Focus Model as methodology**. An agent operating under Focus Model conventions can self-assess: "My output references a database pattern not established in any loaded artifact — I may be Drifting. I should ask the human to confirm or load additional context." The gradient provides a shared vocabulary between human and agent for negotiating coherence state during the REPL loop.

#### The Coherence Gate (checkpoint test)

At each checkpoint, apply this decision test:

> *"If I gave this artifact to a fresh session with no other context, would the agent produce output consistent with our requirements?"*

If yes, the artifact encodes sufficient coherence to serve as a recovery point. If no, the artifact is under-specified — it doesn't carry enough state to survive a context loss event. This test is the operational definition of "sufficient coherence" referenced in the REPL termination condition (Section 4): a REPL loop is complete when its checkpoint document passes the coherence gate.

The test is also literally executable: you can start a new session, feed it only the artifact, ask the agent to continue, and see whether it stays aligned. This makes coherence empirically testable, not just intuitively assessed.

The analogy describes the *structure* of focusing — elements in sequence, each transforming the signal. The next section provides the *formalism*: a composition formula and five atomic operations that make this structure actionable.

---

## 4. Atomic Focus Operations

### The Five Primitives

The Focus Model is not a single workflow. It is a set of composable primitives. The seven-stage Coherence Pipeline (Section 5) is one assembly of these primitives — the full projector. A one-shot prompt is another assembly — a flashlight. The full case is the seven-stage pipeline. Everything in between is a valid application of the model.

The five primitives are discrete operations a practitioner can choose to apply:

| # | Primitive | What It Does | Optical Analogy | Constraint |
|---|-----------|-------------|-----------------|------------|
| 1 | **System prompt / agent instructions** | Foundation layer — establishes behavioral direction, guardrails, identity | Reflector | Exactly one per session; always present |
| 2 | **Analysis prompt** ("think") | Agent reads, reasons, assesses, diagnoses — produces understanding | Condenser lens | Output is a document, not code |
| 3 | **Action prompt** ("do") | Agent implements, builds, executes — produces working artifacts | Projection lens | Consumes prior analysis output |
| 4 | **Checkpoint document** | Written artifact capturing coherence state, persisted to disk | Film frame | Always serialized; never ephemeral |
| 5 | **REPL loop** (Read-Execute-Print) | Human or agent iteration within a phase — verification and correction | Adaptive optics | Operates within a single phase |

**Key properties of the primitives:**

- **Independently useful.** You do not need all five to apply the Focus Model. A system prompt plus a single action prompt (primitives 1 + 3) is the simplest valid assembly.
- **Composable.** Primitives combine in different arrangements to address tasks of varying complexity.
- **Scalable.** More primitives, more structure, larger and riskier tasks. Fewer primitives, lighter process, smaller tasks.
- **The PDLC is one assembly.** The seven-stage Coherence Pipeline (Section 5) is what you get when you compose all five primitives into a full product development cycle. It is one valid — and the most comprehensive — assembly. It is not the Focus Model itself.

#### Optical Element Mapping

The five primitives correspond — though not 1:1 — to the optical elements introduced in Section 3. Some optical elements map to a single primitive (reflector maps to system prompt); others map to a combination of primitives (condenser and projection lens map to the interplay of analysis and action prompts). The analogy builds intuition; the primitives are the practical toolkit.

| Optical Element | LLM Equivalent | Function | Flashlight? |
| --------------- | -------------- | -------- | ----------- |
| Light source (bulb) | Model capacity | Raw potential—all possible outputs | Always present |
| Reflector | System prompt | Establishes primary direction | Yes (minimum) |
| Condenser lens | Requirements | Concentrates on target outcome | Optional |
| Film frame | Domain context | Provides specific content/knowledge | Optional |
| Projection lens | Implementation details | Sharpens toward actionable output | Optional |
| Aperture | Constraints/guardrails | Limits what can pass through | Optional |
| Final image | Model output | Realized coherent response | Always present |

### The Composition Formula

At its simplest, a focus operation is a single transformation:

```math
output = f₁(x₀)
```

Where x₀ is the system prompt and f₁ is your prompt. This is the flashlight—one lens, one transformation. Add a second operation and you get:

```math
output = f₂(f₁(x₀))
```

Where f₁ might be an analysis prompt ("read this code and explain the defect") and f₂ an action prompt ("implement the fix"). This is already a two-stage workflow with meaningful structure. The general case composes arbitrarily:

```math
output = fₙ(fₙ₋₁(...f₂(f₁(x₀))))
```

Where:

- **x₀** = initial state (system prompts + guardrails)
- **fₙ** = the nth conversation turn (user prompt + assistant response)
- Each f applies focus, transforming the coherence state

**Properties of this composition:**

1. **Order matters** — f₂(f₁(x)) ≠ f₁(f₂(x)); the sequence of focus operations affects the outcome
2. **Bidirectional focus** — Early turns may expand (explore possibilities), later turns collapse (converge on solution), like a semantic map-reduce operation
3. **Cumulative transformation** — Each turn builds on (and is constrained by) previous turns
4. **Lossy transmission** — Information can be lost or distorted at each step (see Section 7, Failure Mode Taxonomy)

### Think vs. Do: The Fundamental Distinction

The most practically useful distinction a new practitioner can learn is the difference between analysis prompts and action prompts.

**Analysis prompts** widen the beam. They ask the agent to read, assess, compare, diagnose, or plan. The output is a document — an understanding of the problem, not a solution to it. Analysis prompts correspond to divergent focus: exploring the possibility space, loading context, identifying gaps. When you ask an agent to "read this code and explain the defect," that is an analysis prompt.

**Action prompts** narrow the beam. They ask the agent to implement, fix, build, refactor, or execute. The output is working artifacts — code, configuration, scripts. Action prompts correspond to convergent focus: collapsing toward a specific implementation. When you ask an agent to "implement the fix described in the plan," that is an action prompt.

Mixing analysis and action in a single prompt tends to produce **scattering** — the agent tries to reason and build simultaneously, often producing shallow analysis and unfocused implementation. Separating them is not overhead — in practice, it is one of the most effective ways to maintain coherence. Think first, then do. The documents produced by thinking become the input consumed by doing.

### The REPL: Iteration Within Phases

No phase is one-shot. Within any phase — whether analysis or action — the human (or the agent itself) reads output, evaluates it, corrects it, and re-runs. This is the REPL loop: Read the output, Execute a correction (edit the document, re-prompt, ask a clarifying question), Print the revised result, and Loop until coherence is sufficient.

The REPL is the mechanism by which each phase achieves *enough* coherence before producing a checkpoint document. Without it, phases would be fire-and-forget — a single pass with no verification. The REPL is why the Focus Model produces reliable results: each primitive application is iteratively refined, not blindly trusted.

Two forms of the REPL exist:

- **Human-in-the-loop REPL.** The human reads the agent's output, edits the document or provides corrective feedback, and the agent re-reads and adjusts. This is adaptive optics — real-time correction of observed distortion.
- **Agent-based REPL.** The agent runs tests, reads error output, self-corrects, and re-runs. This is automated aberration detection within a phase. The human reviews the final result rather than each intermediate step.

Both forms serve the same function: iterative convergence toward sufficient coherence before the checkpoint document is written. Coherence is sufficient when the human judges the artifact ready to serve as input to the next stage — or, for agent-based REPLs, when the relevant tests pass and the agent's output matches the acceptance criteria established in the prior checkpoint.

### Composition: From One-Shot to Full PDLC

The primitives compose. Task complexity determines how many you use and how you arrange them. The following spectrum illustrates valid assemblies from simplest to most comprehensive:

```
One-shot prompt:
  [1: system prompt] → [3: action prompt]

Small in-flight fix:
  [1: system prompt] → [2: analysis] → [5: REPL] → [4: plan doc]
  → [3: action] → [5: REPL]

Medium bug fix:
  [1: system prompt] → [2: analysis] → [5: REPL] → [4: defect doc]
  → [2: analysis] → [5: REPL] → [4: plan doc]
  → (optional: new session)
  → [3: action] → [5: REPL] → repeat until resolved

Full feature (PDLC — Section 5):
  [1: system prompt] → ([2: analysis] → [5: REPL] → [4: artifact]) × 7 stages
  → [3: action] → [5: REPL]
```

The Coherence Pipeline (Section 5) is what you get when you compose all five primitives into a full development cycle aligned with the product development lifecycle. It aligns naturally with the projector metaphor because the primitives *are* the optical elements. But you do not need the whole projector to shine a flashlight — and a flashlight is still applying focus.

### Worked Primitive Assemblies

The following compact examples demonstrate Focus Model usage without the full PDLC pipeline. Full narrative walkthroughs appear in Section 9.

#### Assembly 1: Small In-Flight Fix

A developer notices a small defect while working — not in an active agentic session. A handful of lines across a handful of files, clear pattern.

1. **Analysis prompt**: Developer describes the defect and points at the code. "Analyze this and write a fix plan." → Agent produces `fix-plan.md`.
2. **REPL**: Human reads the plan, makes corrections.
3. **Action prompt**: "Re-read the plan and implement it." → Agent implements the fix.
4. **REPL**: Human verifies the result.

**Primitive inventory**: System prompt (implicit, always loaded), one analysis prompt, one action prompt, one checkpoint document, two REPL loops. The simplest non-trivial assembly — and still recognizably the Focus Model.

#### Assembly 2: Medium Bug Fix

A developer receives a bug ticket and enters an agentic session. All five primitives are active, but no seven-stage pipeline is invoked.

1. **Analysis prompt**: "Read the bug ticket and the relevant code. Analyze the defect and write your findings as a document. Ask me any clarifying questions." → Agent produces `defect-analysis.md`.
2. **REPL**: Human reads the analysis, validates reasoning, edits the document where the agent's understanding is wrong.
3. **Analysis prompt**: "Re-read the defect analysis. Derive an implementation plan from it. Ask me any questions before proceeding." → Agent produces `fix-plan.md`.
4. **REPL**: Human reads the plan, validates approach, corrects any missteps.
5. *(Optional)*: Human starts a new session if the plan is large — fresh context window, better repeatability. Loads `defect-analysis.md` and `fix-plan.md` into the new session.
6. **Action prompt**: "Read the bug ticket, the defect analysis, and the action plan. Execute the plan." → Agent implements the fix.
7. **REPL**: Human verifies results. If defects remain, cycle repeats from step 1 or step 3.

**Primitive inventory**: System prompt (always active), two analysis prompts, one action prompt, two checkpoint documents, three REPL loops. Zero PDLC stages. The Focus Model at work.

---

## 5. The Coherence Pipeline: Staged Development

The Coherence Pipeline is the **full assembly** of the five atomic focus operations (Section 4), arranged as a seven-stage product development lifecycle. It represents the most comprehensive composition — appropriate for features, epics, and complex multi-file changes. For smaller tasks, lighter assemblies of the same primitives suffice (see Section 4, "Composition: From One-Shot to Full PDLC").

Section 1 described why unstructured LLM interactions fail. The Coherence Pipeline is the structural remedy — a seven-stage workflow that applies the five primitives (Section 4) in a product development lifecycle sequence. Complex development tasks fail without it because:

1. **Insufficient context** — The model lacks information needed for a good answer
2. **Ambiguous intent** — The model guesses what you want (often incorrectly)
3. **No checkpoint recovery** — If context is lost, you start over
4. **No correction opportunity** — Errors compound through the interaction

### The REPL-PDLC Model

```ascii
Divergent Focus                       Convergent Focus
Goal → Details → Context → Gap   ||   Design → Plan → Implement
```

We propose structuring agentic development as a **staged coherence pipeline** aligned with the first half of the Product Development Lifecycle:

| Stage | Purpose | Artifact | Focus Operation |
| ----- | ------- | -------- | --------------- |
| 1. Goal/Requirements | Establish what "focused" means | Requirements doc | Collimate (align toward target) |
| 2. Starting Details | Anchor current state | Context brief | Ground (establish position) |
| 3. Domain Context | Load relevant knowledge | Domain primer | Expand (broaden coverage) |
| 4. Gap Analysis | Identify delta to target | Gap report | Differentiate (separate known/unknown) |
| 5. Solution Design | Map transformation path | Design doc | Converge (narrow to approach) |
| 6. Implementation Plan | Sequence the work | Plan/tasklist | Sequence (order operations) |
| 7. Implement | Execute | Code/artifacts | Realize (produce output) |

### Phase Characteristics

#### Stages 1-4: Divergent Focus (Exploration)

Early stages intentionally expand the coherence space. You're exploring possibilities, loading context, identifying gaps. The "lens" is widening the beam to capture more relevant information.

This is where **human bandwidth is highest**. Corrections here have maximum leverage—a misaligned requirement in Stage 1 propagates through all subsequent transformations.

#### Stages 5-7: Convergent Focus (Execution)

Later stages collapse toward implementation. The design narrows options, the plan sequences work, implementation produces artifacts. The "lens" is concentrating the beam to a sharp point.

Human corrections decrease as coherence locks in. By Stage 7, you're making micro-adjustments, not fundamental redirections.

### The Checkpoint Mechanism

```text
[Human edits artifact_N]
      |
      v
[Agent reads artifact_N]
      |
      v
[Stage N+1 executes]
      |
      v
[artifact_N+1 produced]
      |
      v
[Human edits artifact_N+1] → (loop)
```

Each stage produces a **document artifact** that captures the coherence state:

```ascii
Stage N produces: artifact_N.md

Human reviews artifact_N.md
Human edits artifact_N.md (optional)
Agent re-reads artifact_N.md

Stage N+1 begins with: x₀' = system_prompt + artifact_N.md
```

**Properties of artifacts:**

1. **Serialized coherence** — The document encodes "where we are" in the focus process
2. **Human-editable** — Corrections redirect focus (like adjusting a mirror)
3. **Context-recoverable** — If conversation resets, re-reading artifacts restores state
4. **Format-flexible** — Usually markdown files, but format adapts to function. With appropriate tooling, agents can generate PDLC artifacts directly in standard project management tools like Atlassian Jira and GitHub.

---

## 6. Context Window Recovery

Context windows are finite. Long conversations eventually exceed the limit, forcing truncation. This is where artifacts become critical — and where most practitioners make their costliest mistake.

### The Problem

**Without artifacts:**

```text
Conversation truncated at turn 50
Turns 1-20 lost (including requirements, context, early decisions)
Model now operating without foundational context
Coherence collapses
```

**With artifacts:**

```text
Conversation truncated at turn 50
Start new conversation
Agent reads: requirements.md, context.md, design.md, plan.md
Coherence restored from checkpoints
Continue from Stage 6
```

The artifacts act as **optical bench alignment points**—calibrated references that let you resume the focus process without replaying every prior transformation.

### The Fresh Session Doctrine

**Context Window Recovery is not summarization — it is session replacement.** When context is exhausted, the recommended practice is to start a new session rather than asking the model to "summarize the conversation so far" and continuing. Summarization is lossy in ways that specifically destroy the Focus Model's structural properties: guardrails encoded in system prompts are flattened into prose, the ordering of focus operations is collapsed, and the early semantic alignment that shaped the agent's "reflector" and "condenser" is corrupted. Truncation is equally destructive—it silently drops the earliest turns, which are precisely where foundational directives and requirements live.

Both failure modes produce a degraded coherence state that *appears* functional but drifts in subtle, hard-to-diagnose ways. The agent continues generating plausible output, but that output is no longer anchored to the original requirements or constrained by the original guardrails. This is the most insidious form of focus loss: the image looks sharp but is projected from the wrong film frame.

### Conversations as Cattle, Not Pets

The Focus Model inverts the typical relationship between conversations and artifacts. In conventional usage, the conversation is the "work" and artifacts are optional byproducts. In the Focus Model, **artifacts are the durable state; conversations are disposable execution environments**.

A conversation is a transient compute substrate—valuable while active, discardable when exhausted. The PDLC artifacts it produces carry the coherence state forward. This means there is no reason to preserve a long conversation for its own sake. When it fills, discard it and start fresh. Everything worth preserving is already serialized in your artifacts.

This is analogous to cloud infrastructure philosophy: treat servers as cattle (replaceable, stateless), not pets (precious, hand-configured). In infrastructure, "cattle" are identical, replaceable instances; "pets" are hand-configured, irreplaceable servers. Treat conversations the same way. Your artifacts are the persistent volume; the conversation is the ephemeral container.

### Structural Compression

A natural concern: if loading artifacts restores the coherence state, doesn't the recovered window just fill up again? No. Each PDLC artifact is a *compacted refinement*, not a transcript replay. A 50-turn conversation that produced `requirements.md` might consume 20,000 tokens as dialogue history. The artifact itself carries the distilled coherence state in perhaps 2,000 tokens. Across a full pipeline, five artifacts totaling 8,000-12,000 tokens can encode coherence that took 100,000+ tokens of conversation to develop. (These figures are order-of-magnitude estimates based on the authors' experience with the pipeline described in Section 5. Actual compression ratios depend on task complexity, artifact granularity, and conversation verbosity.) This compression is structural — a side effect of staged refinement — not algorithmic. No summarization model is involved.

### Recovery Protocol

When context is exhausted, follow this procedure:

1. **Stop.** The recommended practice is to avoid continuing in the current session. Avoid summarizing or truncating.
2. **Open a new session.** System prompts and agent instruction files re-inject automatically, restoring guardrails and behavioral constraints.
3. **Load PDLC artifacts in order.** Feed the agent: requirements → context → gap analysis → design → plan, in sequence. Order matters — each artifact assumes the prior ones as context, mirroring the original focus pipeline.
4. **Verify coherence.** Ask the agent to summarize its understanding of the current state. Compare against your own understanding. Correct any misalignment before proceeding.
5. **Continue from the last completed stage.** The agent is now "refocused"—operating with the same coherence state as before the context loss, minus the conversational noise.

Models with larger context windows (e.g., Claude Opus 4.6 with 200K tokens) will defer recovery events, but the protocol remains identical regardless of window size. A larger window is not an excuse to skip artifact creation—you are merely deferring the inevitable, and when it arrives, you will be grateful for checkpoints.

---

## 7. Diagnosis and Correction: When Focus Fails

Every optical system has aberrations—imperfections that distort the final image. LLM interactions have analogous failure modes. Naming them — and pairing each with its correction — helps diagnose and fix problems quickly.

### Failure Mode Taxonomy

| Optical Phenomenon | LLM Failure Mode | Description | Symptom |
| ------------------ | ---------------- | ----------- | ------- |
| **Aberration** | Hallucination | Output distorted from true signal | Confident but factually wrong statements |
| **Absorption** | Lost-in-the-middle | Information present but not attended | Model ignores context from middle of long inputs |
| **Diffraction** | Unstated assumptions | Coherence bends around gaps | Model fills gaps with implicit (often wrong) assumptions |
| **Scattering** | Topic drift | Coherence disperses across directions | Response wanders away from the question |
| **Chromatic aberration** | Conflation | Distinct concepts blurred together | Two similar requirements merged incorrectly |
| **Vignetting** | Context truncation | Edges of context receive less influence | Early tokens in long context are effectively ignored |
| **Flare** | Overfitting to examples | Spurious patterns from bright sources | Model over-applies patterns from few-shot examples |
| **Opacity** | REPL bypass | Verification loop skipped or stalled | Errors compound silently through subsequent stages |

### Diagnosing Failures

#### Aberration (Hallucination)

- *Symptom*: Model states facts confidently that are wrong
- *Cause*: Insufficient grounding in source material; model extrapolates beyond knowledge
- *Correction*: Provide authoritative sources; ask model to cite evidence; reduce temperature

#### Absorption (Lost-in-the-middle)

- *Symptom*: Model ignores information you provided
- *Cause*: Attention patterns favor beginning/end of context; middle content "absorbed"
- *Correction*: Move critical information to beginning or end; repeat key points; use structured headers

#### Diffraction (Unstated assumptions)

- *Symptom*: Model proceeds confidently based on assumptions you didn't provide
- *Cause*: Gaps in context filled with training distribution priors
- *Correction*: Explicitly state assumptions; ask model to list its assumptions before proceeding

#### Scattering (Topic drift)

- *Symptom*: Response starts relevant but wanders off-topic. On the Coherence Gradient (§3), scattering typically manifests as a drop from *Aligned* to *Drifting* — the output remains plausible but diverges from the target.
- *Cause*: Weak focus; multiple possible directions; model follows tangent
- *Correction*: Constrain scope explicitly; use structured output format; interrupt and redirect. The goal is to restore coherence from *Drifting* back to *Aligned* or *Locked*.

#### Chromatic Aberration (Conflation)

- *Symptom*: Model treats two distinct things as one
- *Cause*: Similar concepts not clearly differentiated in context
- *Correction*: Explicitly distinguish concepts; use different terminology; separate into different sections

#### Vignetting (Context truncation)

- *Symptom*: Model "forgets" early context in long conversations
- *Cause*: Context window limits; early tokens have diminished influence
- *Correction*: Use artifact checkpoints; summarize and re-inject key context; start fresh with artifacts

#### Opacity (REPL bypass)

- *Symptom*: Errors from early stages surface only during implementation or testing, long after the defective artifact was produced
- *Cause*: Human skipped review of an intermediate artifact, or agent self-correction looped without converging
- *Correction*: Treat each checkpoint document as a gate — no stage proceeds until the prior artifact has been read and validated. For agent-based REPLs, set a maximum iteration count and escalate to human review if the loop does not converge

### Correction Mechanisms

The Focus Model provides correction mechanisms analogous to optical compensation for aberrations.

#### Correction Taxonomy

| Optical Mechanism | Agentic Equivalent | Function | When Applied |
|-------------------|-------------------|----------|------------- |
| **Adaptive optics** | Human edits mid-conversation | Real-time correction responding to observed distortion | During any stage |
| **Fixed corrective lens** | Agent instruction files / system prompts | Permanent bias correction for known distortions | Always active |
| **Optical bench alignment** | Artifact checkpoints | Calibration points verifying coherence | Between stages |
| **Aperture stop** | Guardrails / constraints | Limits what information can pass | Always active |
| **Collimator** | Requirements document | Aligns divergent possibilities into parallel direction | Stage 1 |
| **Beam expander** | Domain context injection | Widens coverage to capture more of target | Stage 3 |
| **Spatial filter** | Scope constraints | Removes noise and artifacts from signal | Any stage |
| **Reference beam** | Few-shot examples | Provides interference pattern for coherent reconstruction | Any stage |

#### Human Edits as Adaptive Optics

```text
[Agent output]
      |
      v
[Human detects aberration]
      |
      v
[Edit (deformable mirror)]
      |
      v
[Corrected focus path] → (back to agent output)
```

When you edit an artifact, you're applying real-time correction:

```text
Agent produces: design.md
Human reads: "This design assumes PostgreSQL, but we use MySQL"
Human edits: Changes database references to MySQL
Agent re-reads: design.md (now with MySQL)
Coherence redirected
```

This is like adaptive optics in telescopes—sensors detect atmospheric distortion, and deformable mirrors adjust in real-time to correct it.

**Key principle**: Human edits are **mirrors**, not forks. They redirect the coherence beam, not split it into parallel paths. (Though sub-agents can act as beam splitters—see below.)

#### System Prompts as Fixed Corrective Lenses

Agent instruction files and system prompts apply permanent corrections:

```text
System prompt: "Always follow the project's naming conventions"
```

This corrects a known tendency (inconsistent naming) without requiring per-interaction adjustment. Like eyeglasses correct vision defects, system prompts correct model behavioral biases.

**Architecture**: Guardrails live in system prompts, not artifacts. Artifacts carry coherence state; system prompts carry behavioral constraints. On context recovery, re-inject system prompts fresh.

#### Sub-Agents as Beam Splitters

Complex tasks may benefit from parallel focus paths:

```text
Parent agent: "Implement user authentication"
  ├── Sub-agent A: "Design database schema" → schema.md
  ├── Sub-agent B: "Design API endpoints" → api.md
  └── Sub-agent C: "Design frontend components" → components.md
Parent agent: reads schema.md, api.md, components.md → synthesizes
```

This is a **map-reduce** pattern:

- **Map**: Split coherence into parallel specialized paths
- **Reduce**: Parent reads all artifacts, synthesizes into unified coherence

The "reduce" step is itself a focus transformation—the parent applies focus to merge parallel coherence states.

---

## 8. Anti-Patterns: Common Mistakes

Section 7 described what failure modes look like and how to correct them once observed. This section describes the behavioral patterns that *produce* those failures — the mistakes that allow aberrations into the optical system in the first place. Where Section 7 is diagnostic ("the image is blurry — here is the aberration type and its correction"), Section 8 is preventive ("here is the alignment error that introduced the aberration").

The anti-patterns below apply when a Focus Model primitive or pipeline stage *should* have been used but was skipped or misapplied. They are not a checklist requiring every stage on every task. For lighter assemblies (see Section 4, "Composition: From One-Shot to Full PDLC"), fewer primitives are expected—and that is correct usage, not an anti-pattern. The question is: *did you apply enough focus for the task's complexity and risk?*

### Anti-Pattern 1: Skipping the Collimator

**Mistake**: Jumping to implementation without establishing requirements.

```text
User: "Write me a user authentication system"
Agent: [Produces 500 lines of code with JWT, OAuth, sessions, password hashing...]
User: "No, I just needed a simple username/password check"
```

**Optical analogy**: Light never collimated—enters optical system divergent, produces blurry, scattered image.

**Correction**: Teams that begin with Stage 1 (requirements) report fewer correction cycles downstream. Effective requirements prompts include: "What specifically do you need? What's in scope? What's explicitly out of scope?"

### Anti-Pattern 2: No Checkpoints

**Mistake**: Long conversation with no artifacts, then context truncates.

```text
Turn 1-50: Detailed requirements discussion, design decisions, implementation choices
Turn 51: Context window exceeded, turns 1-30 truncated
Turn 52: Agent contradicts earlier decisions (which it can no longer see)
```

**Optical analogy**: Optical bench with no alignment markers—when bumped, impossible to restore configuration.

**Correction**: Creating artifacts at each stage — even brief summaries — preserves coherence for recovery.

### Anti-Pattern 3: Insufficient Domain Context

**Mistake**: Assuming the model knows your codebase, conventions, or constraints.

```text
User: "Add error handling to the payment service"
Agent: [Produces generic try/catch patterns that don't match codebase conventions]
User: "We use our custom ErrorBoundary class"
Agent: [Still doesn't know what ErrorBoundary looks like]
```

**Optical analogy**: Projecting without the film frame—light focused but no content to project.

**Correction**: Including relevant code samples, conventions, and constraints in Stage 3 (domain context) reduces the gap between the model's assumptions and the codebase's reality. The model only knows what is in context.

### Anti-Pattern 4: Ignoring Feedback Density Curve

**Mistake**: Minimal engagement in early stages, heavy correction in late stages.

```text
Stage 1: User accepts requirements doc without review
Stage 2: User accepts context brief without review
Stage 3: User accepts domain primer without review
Stage 7: "Wait, this is all wrong! You misunderstood the requirements!"
```

**Optical analogy**: Allowing misalignment through the entire optical train, then trying to correct at the final lens.

**Correction**: Front-loading human attention yields the highest return. Corrections in Stage 1 have maximum leverage; by Stage 7, corrections tend to be damage control rather than steering.

### Anti-Pattern 5: Treating Sub-Agents as Inherited Context

**Mistake**: Assuming sub-agents share the parent's context.

```text
Parent agent: [Has read requirements.md, design.md, extensive discussion]
Parent: Spawn sub-agent for "database schema"
Sub-agent: [Starts fresh with no context]
Sub-agent: [Produces schema inconsistent with design.md]
```

**Optical analogy**: Splitting a beam but forgetting to align the daughter beams with the original.

**Correction**: Passing relevant artifacts explicitly to sub-agents avoids this failure. Each sub-agent reads its own context — there is no inheritance.

### Anti-Pattern 6: Over-Constraining Early

**Mistake**: Applying narrow constraints before exploration.

```text
User: "Design a caching system. It must use Redis, TTL of 5 minutes, LRU eviction."
Agent: [Produces exactly what was specified]
User: [Later realizes memcached would be better, TTL needs to vary, LFU is more appropriate]
```

**Optical analogy**: Aggressive aperture stop before the beam expander—blocks potentially useful light.

**Correction**: Stages 1-4 benefit from exploration before constraining. Divergent focus identifies options; convergent stages apply constraints.

### Anti-Pattern 7: No Guardrails

**Mistake**: Relying on conversation history for behavioral constraints.

```text
Turn 5: User says "Use TypeScript, not JavaScript"
Turn 45: Context truncated, turn 5 lost
Turn 46: Agent produces JavaScript code
```

**Optical analogy**: Relying on ambient conditions instead of fixed corrective lenses.

**Correction**: Permanent constraints belong in system prompts or agent instruction files, where they are re-injected on every context recovery.

### Anti-Pattern 8: Ignoring Response Signals

**Mistake**: Not monitoring agent output for signs of context gaps.

```text
Agent: Here's the database query:
       query = f"SELECT * FROM invoices WHERE user_id = '{user_id}'"

[No intervention—SQL injection vulnerability ships to production]
```

**Optical analogy**: Ignoring sensor readings in adaptive optics—distortion accumulates uncorrected.

**Correction**: Monitoring agent output for critical signals (SQL string concatenation, missing access control filters, bare exception handlers) catches aberrations early. Proactive correction — catching the symptom as it emerges rather than after the code is committed — reduces downstream rework. System prompts and agent instruction files can encode known signal patterns as permanent guardrails. Future tooling may automate this scanning (see Response Chain Inference in §10, Future Directions).

### Anti-Pattern 9: Summarizing Instead of Restarting

**Mistake**: Context window fills, user asks the model to "summarize the conversation so far" and continues in the same session.

```text
Turn 1-5: System prompt establishes guardrails, coding conventions, security rules
Turn 6-15: Requirements refined through back-and-forth
Turn 16-30: Domain context loaded, design decisions made
Turn 31-50: Implementation in progress
Turn 51: Context window exceeded
Turn 52: User says "Summarize everything so far so we can continue"
Turn 53: Agent produces a 500-token summary. Guardrails flattened to prose.
         Requirement nuances lost. Design rationale collapsed.
         Session continues with degraded coherence state.
Turn 60: Agent violates a coding convention from Turn 3 (no longer in context).
         Output looks correct but has drifted from original constraints.
```

**Optical analogy**: Replacing the entire optical train—reflector, condenser, film frame, projection lens, aperture—with a single dirty lens. Technically light passes through and an image appears on screen, but the precise focusing that each element contributed is gone. The image is recognizable but blurry, distorted, and missing fine detail.

**Correction**: Start a fresh session. Re-inject system prompts (they load automatically). Read PDLC artifacts in pipeline order. Verify coherence before continuing. Conversations are cattle, not pets — the artifacts carry the state, not the chat history. See **Context Window Recovery: The Fresh Session Doctrine** (Section 6) for the full recovery protocol.

---

## 9. Worked Examples

### Example 1: Small In-Flight Fix (Minimal Primitive Assembly)

**Task**: Developer notices that a log message in the API gateway service is printing a user identifier in plain text instead of using the sanitized logger.

```text
=== Primitive 1 (always active): System prompt ===

Agent instruction files loaded. Security guardrails active (never log sensitive data).

=== Analysis prompt ===

User: In the API gateway's request handler at line 47,
there's a logger.info(f"Processing request for user {user_id}").
This should use our sanitized logging pattern. Analyze this and write
a fix plan.

Agent: The issue is straightforward. Line 47 uses an f-string that
embeds user_id directly in the log message. Per the project's
logging security conventions, user identifiers should be passed
as structured fields to the sanitized logger, not interpolated
into message strings.

Fix plan:
1. Replace logger.info(f"Processing request for user {user_id}")
   with logger.info("Processing request for user",
   extra={"user_id": sanitize_id(user_id)})
2. Verify sanitize_id is imported from the logging security utility
3. Check for similar patterns in the same file

[fix-plan.md created]

=== REPL: Human reviews ===

User reads the plan. Correct. No edits needed. "Go."

=== Action prompt ===

User: Re-read the plan and implement it.

Agent: [Changes line 47, adds import, finds and fixes two more
instances on lines 82 and 134 in the same file]

=== REPL: Human verifies ===

User reviews diff. Three changes, all following the same pattern.
Correct. Done.
```

**Diagnosis**:

- Three active primitives (plus implicit system prompt): one analysis prompt, one action prompt, one checkpoint document, two REPL loops
- The simplest non-trivial assembly — and still recognizably the Focus Model
- Total interaction: four turns. No pipeline overhead. Focus applied, coherence maintained, security pattern enforced

**Composition notation** (from §4): This assembly maps to:

```math
output = f_action(f_REPL(f_analysis(x_system)))
```

Where `x_system` is the system prompt (agent instruction files + security guardrails), `f_analysis` is the analysis prompt producing `fix-plan.md`, `f_REPL` is the human review pass that validated the plan, and `f_action` is the action prompt that implemented the fix. Three composed transformations; one focused output.

### Example 2: Medium Bug Fix (Compact Primitive Assembly)

**Task**: Fix a race condition in the user provisioning workflow reported in a bug ticket.

```text
=== Primitive 1 (always active): System prompt ===

Agent instruction files loaded. Guardrails, conventions, and behavioral
constraints are in effect for the session.

=== Analysis prompt ===

User: Here's the bug ticket and the relevant code in
the provisioning service's workflow module. Read both,
analyze the defect, and write your findings as a document. Ask me
any clarifying questions.

Agent: I've analyzed the race condition. The issue is that
create_database and seed_default_roles execute concurrently
via asyncio.gather, but seed_default_roles assumes the database
already exists. When create_database is slow (>2s),
seed_default_roles fails with a ConnectionRefusedError.

Questions:
1. Should these be sequential, or should seed_default_roles
   retry with backoff?
2. Is there a health-check endpoint for the database?

[defect-analysis.md created]

=== REPL: Human reviews ===

User reads defect-analysis.md. The analysis correctly identifies
the race condition but misses that the same pattern exists in
create_search_index. User edits the document to add
the second instance.

=== Analysis prompt ===

User: Re-read the defect analysis (I've edited it). Derive an
implementation plan. Ask me any questions before proceeding.

Agent: Based on the updated analysis, here's the plan:
1. Replace asyncio.gather with sequential execution for
   dependent operations (database, then roles; search index, then config)
2. Keep independent operations parallel (database setup || search setup)
3. Add health-check wait before dependent steps
4. Add regression tests for both race conditions

[fix-plan.md created]

=== REPL: Human reviews ===

User reads fix-plan.md. Approves the approach but notes that the
health-check utility already exists in the shared utilities module. Edits
the plan to reference the existing utility instead of creating a
new one.

=== New session (optional — user judges plan is large enough) ===

User starts a fresh session. Agent instruction files re-load automatically.
Feeds defect-analysis.md and fix-plan.md to the new session.

=== Action prompt ===

User: Read the bug ticket, the defect analysis, and the action plan.
Execute the plan.

Agent: [Implements the fix: restructures asyncio.gather, adds
health-check waits using existing utility, adds two regression
tests]

=== REPL: Human verifies ===

User runs tests, reviews diff. One test has an incorrect assertion.
User points it out. Agent corrects. Tests pass. Done.
```

**Diagnosis**:

- All five primitives active: system prompt, two analysis prompts, one action prompt, two checkpoint documents (`defect-analysis.md`, `fix-plan.md`), three REPL loops
- Zero PDLC stages invoked — no requirements doc, no gap analysis, no solution design phase
- The Focus Model applied at a scale appropriate to the task
- Two correction cycles (human edits to analysis, human correction of test assertion) — both caught by REPL loops, not by post-hoc review
- **Coherence trajectory** (§3, Coherence Gradient): The initial analysis was *Aligned* — it tracked the requirements but missed the second race condition, a gap the human caught during REPL review. After the human edited `defect-analysis.md`, coherence moved to *Locked* through the plan and implementation stages. The incorrect test assertion briefly dropped coherence to *Drifting* before the REPL loop corrected it back to *Locked*.

### Example 3: Good Focus (Full Pipeline Demonstration)

**Task**: Add a date filter to the invoice query endpoint.

*(This walkthrough highlights Stages 1, 3, 5, and 7 for brevity. In practice, Stages 2 (starting details), 4 (gap analysis), and 6 (implementation plan) occur as part of the conversational flow between the stages shown.)*

```text
=== Stage 1: Requirements ===

User: I need to add a date filter to the invoice query endpoint. Before
implementing, let's clarify requirements.

Agent: I'll help you add a date filter. Let me confirm the requirements:

**Questions:**
1. Filter by invoice creation date, due date, or payment date?
2. Support date ranges (start AND end) or single date comparisons?
3. Should missing dates return all invoices or empty results?
4. Any timezone considerations?

User:
1. Creation date
2. Date ranges, both optional
3. Missing dates = all invoices (no filter applied)
4. Store as UTC, accept local time in API

Agent: **Requirements artifact:**
[requirements-date-filter.md created]

=== Stage 3: Domain Context ===

Agent: I need to understand your existing codebase. Please share:
1. Current invoice query endpoint code
2. Your ORM model for Invoice
3. Any existing date handling utilities
4. Access control pattern used

User: [Provides code samples]

Agent: **Domain context captured:**
- ORM with async sessions
- Invoice model with created_at (DateTime, UTC)
- Using a timezone library for UTC conversion
- Access control via organization_id on all queries
[context-invoice-service.md created]

=== Stage 5: Solution Design ===

Agent: Based on requirements and context, here's my design:

**Approach:**
- Add optional `start_date` and `end_date` query params (ISO 8601)
- Convert to UTC using existing timezone utilities
- Add to existing query builder pattern
- Maintain organization_id filter (critical for access control)

**Changes:**
1. `routes/invoice.py`: Add query params
2. `services/invoice.py`: Add date filters to query builder
3. `tests/test_invoice.py`: Add date filter test cases

[design-date-filter.md created]

User: Looks good. Proceed.

=== Stage 7: Implement ===

Agent: [Produces implementation matching design, with access control,
proper timezone handling, ORM patterns, and tests]
```

**Analysis**:

- Collimator applied (requirements clarified before implementation)
- Domain context loaded (agent knows the ORM, access control patterns, existing conventions)
- Artifacts created (recoverable if context lost)
- Single implementation pass (no correction cycles needed)
- Focus maintained throughout (coherence high at each stage)

### Example 4: Context Recovery

**Scenario**: Conversation exceeds context window during Stage 6.

```text
[Previous conversation truncated]

User: Let's continue. The context was truncated.

Agent: I'll recover context from artifacts. Reading:
- requirements-auth-system.md ✓
- context-user-service.md ✓
- gap-analysis-auth.md ✓
- design-auth-system.md ✓
- plan-auth-implementation.md ✓

**Recovered state:**
- Building OAuth2 + JWT authentication
- 12 implementation tasks planned
- Tasks 1-5 completed (user model, token service, login endpoint,
  refresh endpoint, middleware)
- Currently on Task 6: logout endpoint

Ready to continue with Task 6. Should I proceed?

User: Yes, continue.

Agent: [Implements logout endpoint consistent with earlier decisions]
```

**Analysis**:

- Artifacts preserved coherence through context loss
- Recovery was clean (no repeated decisions, no contradictions)
- Human verified recovery before proceeding
- Implementation consistent with design (focus maintained)

---

## 10. Conclusion and Recommendations

### Summary

The Focus Model reframes LLM interactions from "conversations" to "progressive coherence transformations." This shift in mental model:

1. **Explains why conversations fail** — Focus aberrations (hallucination, drift, conflation) have named causes and corrections
2. **Provides composable primitives and a structured methodology** — Five atomic operations compose into workflows scaled to task complexity, from a single prompt to the seven-stage PDLC pipeline
3. **Enables recovery** — Artifact checkpoints preserve coherence through context loss
4. **Optimizes human effort** — Front-loading attention in divergent stages maximizes correction leverage

### Recommendations for Practitioners

**For Individual Engineers:**

1. **Adopt the mental model** — Think "applying focus," not "having a conversation"
2. **Learn the five primitives first** — System prompt, analysis prompt, action prompt, checkpoint document, REPL loop. These are your building blocks; the PDLC pipeline is one assembly
3. **Scale structure to risk** — A one-shot prompt is the Focus Model with one primitive. A full PDLC pipeline is the Focus Model with all five. Match your investment in structure to the task's complexity and blast radius. The framework is opt-in—start light, add structure when you need it.
4. **Create artifacts** — Even brief summaries preserve coherence
5. **Front-load review** — Your attention is most valuable in Stages 1-4
6. **Diagnose failures by type** — Name the aberration, apply the correction

**For Teams:**

1. **Standardize artifact formats** — Consistent structure enables recovery by any team member
2. **Establish guardrails in system prompts** — Team conventions are most effective when permanent, not conversational
3. **Document checkpoint recovery procedures** — When context is lost, how do we resume?
4. **Train on failure modes** — Teams that can diagnose aberrations correct faster

**For Organizations:**

1. **Build focus-aware tooling** — IDEs and platforms should support staged workflows and artifact management
2. **Measure coherence** — Track conversation success rates, correction cycles, recovery incidents
3. **Invest in Stage 1-4 templates** — Good requirements and context templates reduce downstream rework

### Summary Principles

- Scope, constraints, and success metrics are most effective when established before Stage 1 begins.
- Artifacts produced and versioned per stage (requirements, context, design, plan) serve as both working documents and recovery points; each should pass the Coherence Gate ("Would a fresh session stay aligned from this artifact alone?").
- Human review in Stages 1-4 yields the highest correction leverage; later stages tend to be execution-focused.
- Recovering from checkpoints rather than replaying history preserves coherence more reliably; re-injecting guardrails and system prompts on every resume restores behavioral constraints.
- Tracking correction cycles per task, time-to-implementation, and context-loss incidents provides a baseline for evaluating framework effectiveness (see Measurement Starter Kit below).

### Measurement starter kit (pilot template)

The Focus Model's claims — fewer correction cycles, faster implementation, reduced context loss — are hypotheses, not established findings. Use this template to test them in your own environment. Even a single before/after comparison on a real task contributes evidence.

The metrics below are organized by the section of the framework they validate. All are observable without tooling — a practitioner can track them with a notepad.

**Pipeline metrics** (§5: Coherence Pipeline):

- **Correction cycles per task**: count "major redirects" after Stage 4 (e.g., requirement/design reversals) and total iterations of plan, implement, fix.
- **Time-to-implementation**: time from Stage 1 start to first working artifact (e.g., merged PR or passing test suite for the task).
- **First-pass acceptance rate**: percentage of stages where the artifact was accepted on the first REPL iteration.

**Recovery metrics** (§6: Context Window Recovery):

- **Context-loss incidents**: number of times a session was restarted because the window filled or early decisions were lost.
- **Recovery time**: time from "context lost" to "ready to continue" after reloading artifacts.
- **Post-recovery correction cycles**: number of corrective turns needed after recovery (these tend to decrease as artifact quality improves).

**Failure-mode metrics** (§7: Diagnosis and Correction):

- **Aberration frequency by type**: which failure modes appear most often (hallucination, drift, conflation, etc.).
- **Mean turns to correction**: after a failure mode is detected, how many turns to restore coherence.

```text
Task type: [bugfix | feature | refactor]
Complexity: [small | medium | large]

Baseline (previous similar tasks):
  - Correction cycles per task: [#]
  - Time-to-implementation: [duration]
  - Context-loss incidents: [#]
  - First-pass acceptance rate: [%]

With Focus Model artifacts + staged pipeline:
  - Correction cycles per task: [#]
  - Time-to-implementation: [duration]
  - Context-loss incidents: [#]
  - First-pass acceptance rate: [%]
  - Recovery time (if applicable): [duration]
  - Post-recovery correction cycles: [#]
  - Most common failure mode: [type]

Notes:
  - What changed? [artifact quality, prompt structure, review timing]
  - What failed? [where coherence dropped, which failure mode]
```

### Call to Action

Put the Focus Model to work on your next agentic task. It is a practical antidote
to unfocused output and a straightforward way to unlock the multiplier effect teams expect
from agentic development. Try it on one real workflow and track correction
cycles, time-to-implementation, and context-loss incidents.

### Future Directions

The Focus Model suggests several areas for further development:

#### 1. Quantitative Coherence Metrics

Can we measure focus quality automatically? Semantic intent graphs — where each artifact and prompt is embedded in vector space — could make coherence measurable as cosine similarity between the current conversation state and the target outcome embedding. Thresholds could trigger alerts when coherence drops below a configured level, prompting the practitioner to re-read the requirements artifact. A natural extension is optimal checkpoint placement: predicting when coherence state has changed enough to warrant serialization, but before context window pressure forces lossy truncation.

#### 2. Automated Aberration Detection (Response Chain Inference)

Agent output could be scanned as it is generated to detect emerging context gaps — a mechanism we call Response Chain Inference (RCI). RCI would pattern-match against known signals in the agent's response stream (e.g., raw SQL concatenation, missing access control filters, bare exception handlers) and either inject corrective context mid-response or queue it for the next turn. Future systems could maintain a running "aberration score" that automatically escalates to human review when it exceeds a threshold, transforming human-in-the-loop from reactive to proactive.

#### 3. Adaptive Context Budgets

Not all tasks need full context alignment. A budget system could allocate context window tokens based on task complexity — the aperture analogy applies: narrow aperture (small budget) for simple tasks maintains sharp focus; wide aperture (large budget) for complex tasks captures more context at the cost of some precision. Automated phase detection and dependency-aware artifact loading could further reduce the manual context-alignment ceremony by classifying the current development phase from prompt semantics and resolving artifact dependency graphs on recovery.

#### 4. Sub-Agent Coordination Patterns

The beam-splitter model (Section 7) needs formalization. Open questions include: How should parent agents partition coherence for sub-agents? What minimal context must each sub-agent receive? How should conflicting sub-agent outputs be reconciled?

---

## Appendix A: Optics Primer for Engineers

This appendix provides minimal optical background for engineers unfamiliar with the domain. The Focus Model uses optics as a *structural analogy*—you don't need deep optical knowledge, just enough to understand the correspondences.

### Light as Information

Light is electromagnetic radiation. For our analogy:

- **Brightness** ≈ Amount of information
- **Direction** ≈ Semantic alignment (toward target vs. scattered)
- **Color** ≈ Type/category of information
- **Focus** ≈ Coherence/precision of information

### Basic Optical Elements

**Lens**: Bends light rays. Converging lens focuses to a point; diverging lens spreads out.

- *In Focus Model*: Prompts that narrow (converge) or expand (diverge) the possibility space

**Mirror**: Redirects light without changing its character.

- *In Focus Model*: Human edits that redirect without adding new information

**Filter**: Blocks certain wavelengths while passing others.

- *In Focus Model*: Constraints that exclude certain outputs (guardrails)

**Aperture**: Opening that controls how much light passes.

- *In Focus Model*: Scope constraints that limit breadth of response

**Prism/Splitter**: Divides light into components.

- *In Focus Model*: Sub-agents splitting work into parallel streams

### Optical Aberrations

**Spherical aberration**: Edges of lens focus differently than center → blurry image.

- *In Focus Model*: Edge cases handled differently than core cases

**Chromatic aberration**: Different colors focus at different distances → color fringing.

- *In Focus Model*: Conflation of distinct concepts

**Coma**: Off-axis points appear comet-shaped.

- *In Focus Model*: Tangential topics distorting the main point

**Distortion**: Straight lines appear curved.

- *In Focus Model*: Systematic bias warping outputs

**Vignetting**: Edges of image darker than center.

- *In Focus Model*: Context edges (early tokens) receiving less attention

### The Film Projector Model

Our primary analogy is the film projector:

```text
[Bulb] → [Reflector] → [Condenser] → [Film] → [Lens] → [Screen]
   ↓          ↓            ↓           ↓         ↓          ↓
 Model    System       Requirements  Domain   Details    Output
capacity   prompt                    context
```

Each element transforms the light. The film provides content; the optics focus it; the screen displays the result. No single element produces the image alone—it's the composed system that works.

---

## Appendix B: The Mathematics of LLM Inference

For readers who want to understand the mechanics behind the `f(x; θ, s)` abstraction in Section 2, this appendix sketches the forward pass. For an accessible visual walkthrough, see Jay Alammar's "The Illustrated Transformer" (2018). For formal treatment, see Vaswani et al., "Attention Is All You Need" (2017) [10].

### The Forward Pass (Sketch)

The forward pass transforms an input sequence into an output token through four stages, repeated across dozens to hundreds of layers:

1. **Embedding.** Each input token is mapped to a high-dimensional vector. Positional encoding is added so the model knows token order. The result is a matrix where each row represents one token's initial state.

2. **Self-Attention.** Each token "attends" to every other token in the sequence, computing relevance scores. This is where context is built — a token's representation becomes a weighted blend of all tokens it finds relevant. Multi-head attention runs this process in parallel across several independent "attention heads," each learning different relevance patterns (e.g., one head might attend to syntactic structure, another to semantic similarity).

3. **Feed-Forward Network.** Each token's attention-blended representation passes through a small neural network (two linear transformations with a nonlinearity between them). This is where the model applies learned knowledge — pattern matching, factual recall, reasoning heuristics.

4. **Repeat.** Steps 2-3 repeat for every layer in the model (e.g., 96 layers in a large model). Each layer refines the representation, building progressively more abstract and context-aware token states.

After the final layer, the model projects the last token's representation into a probability distribution over the vocabulary. The sampling parameters (temperature, top-p) determine how that distribution is collapsed into a single output token. The process repeats autoregressively — each generated token is appended to the input, and the forward pass runs again to produce the next token.

### The Focus Model Implication

The key takeaway: the entire forward pass is a deterministic function. Given the same input, weights, and sampling parameters, it produces the same output. The "intelligence" is in the weights (learned during training) and the input (constructed by the practitioner). The Focus Model operates on the input — the only variable the practitioner controls at inference time.

---

## About the Author

Iz Evans is a software engineering leader specializing in AI-assisted development workflows and agentic system design. With experience building and scaling multi-service platforms that integrate LLMs into the product development lifecycle, Iz developed the Focus Model from observed patterns in production agentic development — where the gap between how teams interact with AI and how AI actually works produces measurable, preventable failures.

---

## References

**Citation style**: Endnotes.
[1] Besta, M., et al. "Graph of Thoughts: Solving Elaborate Problems with Large Language Models." arXiv preprint arXiv:2308.09687 (2023). [Link](https://arxiv.org/abs/2308.09687)

[2] LangChain. "Composition Module Documentation." (2024). [Link](https://python.langchain.com/docs/modules/composition/)

[3] Lu, P., et al. "Chameleon: Plug-and-Play Compositional Reasoning with Large Language Models." arXiv preprint arXiv:2304.09842 (2023). [Link](https://arxiv.org/abs/2304.09842)

[4] Madaan, A., et al. "Self-Refine: Iterative Refinement with Self-Feedback." arXiv preprint arXiv:2303.17651 (2023). [Link](https://arxiv.org/abs/2303.17651)

[5] Yao, S., et al. "ReAct: Synergizing Reasoning and Acting in Language Models." arXiv preprint arXiv:2210.03629 (2023). [Link](https://arxiv.org/abs/2210.03629)

[6] Wu, T., et al. "AutoGen: Enabling Next-Gen LLM Applications through Multi-Agent Conversation." arXiv preprint arXiv:2308.08155 (2023). [Link](https://arxiv.org/abs/2308.08155)

[7] LangChain. "LangGraph Interrupts: Human-in-the-Loop." (2025). [Link](https://langchain-ai.github.io/langgraph/agents/human-in-the-loop/)

[8] Amershi, S., et al. "Power to the People: The Role of Humans in Interactive Machine Learning." CHI (2014). [Link](https://onlinelibrary.wiley.com/doi/abs/10.1609/aimag.v35i4.2513)

[9] Liu, N., et al. "Lost in the Middle: How Language Models Use Long Contexts." arXiv preprint arXiv:2307.03172 (2023). [Link](https://arxiv.org/abs/2307.03172)

[10] Vaswani, A., et al. "Attention Is All You Need." Advances in Neural Information Processing Systems 30 (NeurIPS 2017). [Link](https://arxiv.org/abs/1706.03762)



---

## Document Information

- **Title**: Bringing Ideas into Focus: A Framework for Effective Agentic Software Development
- **Version**: 1.9 (Draft — Thought Leadership Edition)
- **Date**: 2026-02-15
- **Author**: Iz Evans
- **Status**: Draft for review
- **Canonical status**: This white paper is the authoritative source for the Focus Model's current scope and feature status. Concepts described in the Future Directions section (§10) — including Response Chain Inference, Automated Phase Detection, and Dependency-Aware Context Loading — are research directions, not current capabilities. Earlier internal drafts may reflect a different status for these features; this document supersedes them.

---

*This white paper was developed through the Focus Model methodology it describes—staged requirements gathering, domain context loading, gap analysis, and iterative refinement with human-in-the-loop checkpoints.*
