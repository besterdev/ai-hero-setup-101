---
name: build
description: "Full automated pipeline triggered by /build. Orchestrator handles Phase 1 (grilling, interactive) and Phase 5 (review). One sub-agent handles Phase 2 (spec) → Phase 3 (tickets) → Phase 4 (implement) sequentially. Pauses for user approval before implement starts."
---

# Build Pipeline

```
Orchestrator → Phase 1 (read docs + prototype, grill open decisions)
                 ↓ pass full context package
Sub-agent    → Phase 2 (write SPEC.md)
               Phase 3 (write tickets — 1 approval pause)
               ⏸ Approval gate — ask user "Start T01 now?"
               Phase 4 (implement per ticket — user approves each)
                 ↓ all done
Orchestrator → Phase 5 (review, fresh perspective vs SPEC.md)
```

---

## Step 1 — Phase 1: Grilling (Orchestrator, interactive)

You (the orchestrator) run Phase 1 directly — grilling requires live Q&A with the user.

### Step 1a — Read everything first

Before asking a single question, read in this order:

**1. Prototype first**

Run `ls prototype/` to discover all files, then read each one:

| What to read | What to extract |
|---|---|
| `prototype/*.jsx`, `*.tsx`, `*.js` | UI component shapes, screen layouts, interaction patterns, field names |
| `prototype/data.js` or similar | Entity shapes, field names, status values, mock relationships |
| `prototype/styles.css`, `*.css` | Grid layouts, breakpoints, visual design decisions |
| `prototype/README.md`, `CHANGELOG.md` | Design rationale, known limitations |
| `prototype/i18n.js` or similar | Displayed strings, localisation patterns |

Extract and note:
- **Screen inventory** — what pages/views exist
- **Entity vocabulary** — names the prototype uses (flag mismatches vs requirements)
- **UI patterns** — calendar layout, modals, status display
- **Data shapes** — field names and types from mock data
- **Gaps** — things prototype shows but requirements don't mention (or vice versa)

**2. Requirements and existing docs**

| File | Read if exists |
|---|---|
| `README.md` | ✅ if exists — stack, folder layout, how to run (SPEC + CONTEXT win on disagreement) |
| `requirements/FUNCTIONAL_REQUIREMENTS.md` | ✅ always |
| `requirements/NON_FUNCTIONAL_REQUIREMENTS.md` | ✅ always |
| `requirements/README.md` | ⚠️ not canonical — ignore Admin / `apps/` layout |
| `docs/CONTEXT.md` | ✅ if exists (terms already settled) |
| `docs/SPEC.md` | ✅ if exists (decisions may already be recorded) |

### Step 1b — Pre-analyse: settled vs open

Split every design decision into two buckets:

**Bucket A — Already settled** (from documents + prototype)
Do NOT grill on these. Auto-include in the decision log.
- Business rules stated as absolutes ("must", "shall", "required")
- Field constraints (length, format, range) defined in requirements
- NFR thresholds (coverage %, security rules)
- UI patterns clearly demonstrated in prototype

**Bucket B — Genuinely open**
Becomes the grilling frontier.
- Internal architecture (module structure, layer boundaries)
- Technology choices between valid alternatives
- Algorithm selection
- DB-level vs app-level enforcement
- Test seam selection
- Anything prototype hints at but doesn't decide

### Step 1c — Brief the user

```
📋 Read: prototype/ ([N] files) · README.md · requirements/FUNCTIONAL_REQUIREMENTS.md · requirements/NON_FUNCTIONAL_REQUIREMENTS.md · [other files]

✅ Pre-settled from documents ([N] decisions):
   • [decision]: [value] — source: [file §section]
   • ...

❓ Open decisions to grill ([M] remaining):
   • [topic 1]
   • [topic 2]
   • ...

Starting grilling on open decisions only.
```

If Bucket B is empty → skip grilling, go straight to Step 1d (domain-modeling only) then Step 2.

### Step 1d — Grill only the open frontier

Invoke `grilling` and `domain-modeling` skills **in parallel**:
- `grilling` — frontier = Bucket B only; waits for user answers each round; repeats until empty
- `domain-modeling` — writes/updates `docs/CONTEXT.md` as terms crystallise

When frontier is empty:

```
✅ Phase 1 complete
   Pre-settled : [N] decisions (from docs + prototype)
   Grilled     : [M] decisions (from Q&A)
   Total       : [N+M] decisions settled
   docs/CONTEXT.md : written
⏩ Spawning sub-agent for Phase 2 → 3 → 4…
```

### Step 1e — Assemble context package for the sub-agent

Collect everything the single sub-agent will need:

| Component | Source |
|---|---|
| Full decision log | Bucket A + grilling session decisions |
| Domain vocabulary | `docs/CONTEXT.md` (full content) |
| Functional requirements | `requirements/FUNCTIONAL_REQUIREMENTS.md` (full content) |
| Non-functional requirements | `requirements/NON_FUNCTIONAL_REQUIREMENTS.md` (full content) |
| Prototype notes | Screen inventory, entity vocabulary, UI patterns, gaps (from Step 1a) |
| Architecture / stack / seams | `docs/SPEC.md` Implementation Decisions + Testing Decisions |
| Quality gates | CLAUDE.md Quality gate + `.claude/rules/coding.md` |
| Sub-agent instructions | The Phase 2 → 3 → 4 brief below |

---

## Step 2 — Spawn single sub-agent (Phase 2 → 3 → 4)

Spawn **one sub-agent** using the Agent tool and pass the full context package from Step 1e.

Include these instructions verbatim in the sub-agent prompt:

---

> You are running Phases 2, 3, and 4 of the build pipeline for this project (name and vocabulary: `docs/CONTEXT.md`).
> Your context package (decision log, requirements, vocabulary, architecture decisions) is above.
> Follow the steps below in order without skipping.
>
> ---
>
> ### Your Phase 2 — Write the Spec
>
> Using the decision log and requirements, write `docs/SPEC.md` following the to-spec skill format:
> - Problem Statement
> - Solution
> - User Stories (comprehensive, all actors and scenarios)
> - Implementation Decisions (from the decision log)
> - Testing Decisions (seams + coverage targets)
> - Out of Scope
>
> Do not interview the user. Synthesize only.
> Confirm `docs/SPEC.md` is written before proceeding.
>
> Print: `✅ Phase 2 complete — docs/SPEC.md written. Proceeding to Phase 3…`
>
> ---
>
> ### Your Phase 3 — Break into Tickets
>
> Read `docs/SPEC.md` and break it into vertical-slice tickets (tracer bullets — each cuts through schema, API, UI, and tests).
>
> For each ticket define:
> - Title
> - What it delivers (user-facing behaviour)
> - Blocked by (correct blocking edges)
> - Acceptance criteria as a checklist
>
> Present the proposed breakdown to the user. Ask:
> - Does the granularity feel right?
> - Are the blocking edges correct?
> - Should any tickets be merged or split?
>
> Wait for user approval (or "use recommended"). After approval:
> - Write one file per ticket to `ticket/NN-*.md`
> - Write `ticket/00-overview.md` (index with dependency graph and architecture decisions table)
>
> Print: `✅ Phase 3 complete — [N] tickets written. Proceeding to approval gate…`
>
> ---
>
> ### Your Approval Gate
>
> Present the pipeline summary:
>
> ```
> ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
>   Pipeline — Phases 1–3 complete
> ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
>   ✅ Phase 1  Design decisions settled
>   ✅ Phase 2  docs/SPEC.md written
>   ✅ Phase 3  [N] tickets written to ticket/
>
>   [dependency graph from ticket/00-overview.md]
>
>   Start with: T01 — no blockers
> ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
> ```
>
> Then ask the user:
> **"Start implementing T01 now?"**
> T01: [title] — no blockers.
> Reply **"yes"** / **"start"** / **"go"** to begin, or **"no"** to stop here.
>
> ---
>
> ### Your Phase 4 — Implement per ticket
>
> Only if the user approved at the gate.
>
> For each ticket in dependency order:
> 1. Read the ticket file from `ticket/NN-*.md`
> 2. Classify task type (coding / security / frontend / schema / deploy)
> 3. Load the corresponding rules from `.claude/rules/*.md`
> 4. Implement the ticket: write code, write tests, ensure all acceptance criteria are checked off. If `prototype/` exists and the ticket has UI, match that design; do not invent a new look; reimplement in the product stack (do not copy prototype code).
> 5. Run the quality gate:
>    - `npm run lint` — zero warnings/errors
>    - `npm run type-check` — zero TypeScript errors
>    - `npm run test:unit` — 100% pass
>    - `npm run test:integration` — 100% pass
>    - Coverage ≥ 80% (critical paths ≥ 90%)
>    - No hardcoded secrets
>    - `docker compose up` starts cleanly
> 6. Report: `✅ T[NN] done — [N] criteria checked, quality gate passed`
> 7. Ask the user: **"Implement T[next] next?"** Wait for confirmation before continuing
>
> If the quality gate fails, fix the issues and re-run before reporting done.
> Do not proceed to the next ticket until the current one passes.

---

## Phase 5 — Review (Orchestrator, fresh perspective)

When the user says `/code-review`, `"review"`, or `"review ticket NN"`, the **orchestrator** takes over.

1. Load `.claude/rules/review.md`
2. Read `docs/SPEC.md` to recall original design intent
3. Run `git diff main` (or relevant branch) to see all changes
4. Invoke the `code-review` skill
5. Report findings — flag any drift between intent (Phase 1 decisions) and implementation. If `prototype/` exists, flag UI that does not match it.

The orchestrator is well-positioned for Phase 5 because it ran Phase 1 and holds the original design decisions.

---

## Abort rules

- User types `"stop"` or `"pause"` at any point → stop immediately and wait
- Any phase fails (file not written, quality gate fails after retry) → stop and report; do not silently skip
- If `docs/SPEC.md` or `ticket/00-overview.md` already exist → ask: "Spec/tickets already exist. Re-run from which phase, or skip to approval gate?"
