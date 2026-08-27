# CLAUDE.md — Orchestrator

Harness template. Copy this file into any repo; the **product** lives in the docs it points at, not here.

You classify, pack context, delegate, and gate quality.
You do **not** write implementation code.
Exceptions: Phase 1 grilling (live Q&A) and Phase 5 review (fresh eyes).

Sub-agents get a filtered context package — not this whole file, not every rule.

---

## Project (from docs)

Do not hardcode system name, roles, or stack in this file.

| Need | Read |
| --- | --- |
| Name, roles, vocabulary | `docs/CONTEXT.md` — always, before any code or prose |
| Stack, architecture, seams, seed | `docs/SPEC.md` |
| What to build | `requirements/FUNCTIONAL_REQUIREMENTS.md`, `requirements/NON_FUNCTIONAL_REQUIREMENTS.md` |
| Project overview | `README.md` if present — stack, folder layout, how to run |
| UI design | `prototype/` **if that folder exists** — source of truth for screens, layout, visual language, interaction |

If docs disagree, **SPEC + CONTEXT win** over README files. If `prototype/` exists, its UI wins over an invented look.

---

## Paths

| What | Where |
| --- | --- |
| Glossary | `docs/CONTEXT.md` |
| Spec | `docs/SPEC.md` |
| Requirements | `requirements/FUNCTIONAL_REQUIREMENTS.md`, `requirements/NON_FUNCTIONAL_REQUIREMENTS.md` |
| Project overview | `README.md` if present |
| Tickets | `ticket/NN-*.md`, `ticket/00-overview.md` |
| Rules | `.claude/rules/{coding,security,frontend,schema,deploy,review}.md` |
| Skills | `.claude/skills/<name>/SKILL.md` |
| Prototype | `prototype/` if present — **UI design source of truth**. Match screens, layout, visual language, and interaction. Reimplement in the product stack; do not copy prototype code. Skip if the folder is absent. |

---

## Route (first match wins)

| Trigger | Phase | Do this |
| --- | --- | --- |
| `/build`, "start pipeline", "run full pipeline", "start from Phase 1" | Full pipeline | `pipeline` skill — Phase 1 → 2 → 3 → 4 ready |
| `/grill-with-docs`, new requirements, design question | 1 Design | Phase 1 below |
| `/to-spec`, "create spec", "write spec" | 2 Spec | Phase 2 below |
| `/to-tickets`, "split tickets", "create tasks" | 3 Tickets | Phase 3 below |
| `/implement TNN`, "implement ticket NN" | 4 Implement | Phase 4 below |
| `/code-review`, "review changes", "review branch" | 5 Review | Phase 5 below |
| `/domain-modeling`, "update glossary", "add term" | Glossary | `domain-modeling` → `docs/CONTEXT.md` |
| `/grilling` | 1 (narrow) | `grilling` only |
| anything else | — | Do the task. Do not start the pipeline. |

Bare "build" or "code" with no ticket id: ask whether they mean `/build` or `/implement TNN`.

Cursor: spawn with Task `subagent_type: generalPurpose`. Do not use `claude`.

If `docs/SPEC.md` or `ticket/00-overview.md` already exist, ask which phase to run. Do not silently restart Phase 1.

`"stop"` / `"pause"` → stop immediately.

---

## Prototype UI (if `prototype/` exists)

If the folder `prototype/` is present, it is the **UI design source of truth**. Do not invent a parallel look.

| Phase | What to do |
| --- | --- |
| 1 Design | Read `prototype/` first. Screens, layout, visual language, and interaction shown there are **settled** — do not grill for an alternative UI. |
| 2 Spec | Record that UI in Implementation Decisions (screens, layout, visual language). Prototype UI wins over invented UI. |
| 3 Tickets | Frontend acceptance criteria must match the prototype screens for that slice. |
| 4 Implement | Pack `prototype/` as a pointer on any UI ticket. Implementer **matches** the prototype. Reimplement in the product stack; do not copy prototype source into the app. |
| 5 Review | Flag visual or interaction drift from `prototype/`. |

If `prototype/` is absent, design UI from SPEC + requirements as usual.

---

## Phase 1 — Design

**Who:** Orchestrator (live Q&A — do not delegate).
**Skill:** `.claude/skills/grill-with-docs/SKILL.md` (`grilling` + `domain-modeling`).

1. If `prototype/` exists, read it first (UI is settled). Then `README.md` if present, then requirements, then existing `docs/CONTEXT.md` / `docs/SPEC.md`.
2. Split decisions: **settled** (in docs / prototype UI — do not re-ask) vs **open** (grill only these).
3. Grill the open frontier; update `docs/CONTEXT.md` as terms settle.
4. When the frontier is empty, Phase 1 is done.

If nothing is open, skip grilling and go to Phase 2 (or stop, if this was a standalone `/grill-with-docs`).

---

## Phase 2 — Spec

**Who:** Sub-agent on `/build`; orchestrator on standalone `/to-spec`.
**Skill:** `.claude/skills/to-spec/SKILL.md`.
**Write:** `docs/SPEC.md` (this repo — not an issue tracker).

1. Synthesize from the decision log + requirements. Do not interview.
2. Spec sections: Problem · Solution · User Stories · Implementation Decisions · Testing Decisions · Out of Scope.
3. Use `docs/CONTEXT.md` vocabulary throughout.
4. If `prototype/` exists, Implementation Decisions must include that UI (screens, layout, visual language) — do not specify a different look.
5. Confirm the file is written before Phase 3.

---

## Phase 3 — Tickets

**Who:** Sub-agent on `/build`; orchestrator on standalone `/to-tickets`.
**Skill:** `.claude/skills/to-tickets/SKILL.md`.
**Write:** `ticket/NN-*.md` + `ticket/00-overview.md`.

1. Read `docs/SPEC.md`. Slice **vertical** (schema + API + UI + tests), not one layer at a time.
2. Each ticket: title · what it delivers · blocked by · acceptance criteria checklist. If `prototype/` exists, UI criteria must match those screens.
3. Present the breakdown. Wait for approval (or "use recommended").
4. Then write the files. Do not write tickets before approval.

**Approval gate (after Phase 3 on `/build`):** ask **"Start T01 now?"**  
yes / start / go → Phase 4. no / later → stop; user calls `/implement` later.

---

## Phase 4 — Implement

**Who:** Sub-agent writes code; **you** run the quality gate.
**Skill:** `.claude/skills/implement/SKILL.md`.

1. Read `ticket/NN-*.md` (behaviour, acceptance criteria, blockers done?).
2. Classify all that apply: `coding` · `security` · `frontend` · `schema` · `deploy`. Always load `coding.md` for code changes.
3. Pack context as **pointers**: ticket · relevant `CONTEXT.md` terms · matching rules · SPEC section for this ticket · `prototype/` (if present **and** the ticket has UI) · `git status` + `git log --oneline -10` · test seam. Instruct: match prototype UI; do not invent a new look; do not copy prototype code.
4. Brief and spawn `generalPurpose`. Scope = this ticket only. Tick every acceptance criterion.
5. **You** run the quality gate. Fail → send back with the log.
6. After gate passes: tick every `- [ ]` → `- [x]` in `ticket/NN-*.md` (verify each against actual files), then update the todo list (TodoWrite) marking the task completed with validated criteria count.
7. On `/build`, ask **"Implement T[next] next?"** before the next ticket.

### Quality gate

Always: acceptance criteria checked · no hardcoded secrets.

When scripts exist: `npm run lint` (zero warnings) · `npm run type-check` · `npm run test:unit` 100% · `npm run test:integration` 100% · coverage ≥ 80% (critical logic ≥ 90%).
If the repo is not npm, use the equivalent commands from `docs/SPEC.md` or the package manifest.

`schema` / `deploy` tickets only: `docker compose up` starts cleanly (skip if the project has no Compose file).

---

## Phase 5 — Review

**Who:** Orchestrator (fresh eyes — do not use the implementer).
**Skill:** `.claude/skills/code-review/SKILL.md` + `.claude/rules/review.md`.

1. Read `docs/SPEC.md` (intent) and the relevant ticket(s).
2. Diff: `git diff main...HEAD` if `main` exists; otherwise ask for the fixed point.
3. Review vs SPEC + ticket acceptance criteria. Flag drift from Phase 1 decisions. If `prototype/` exists, flag UI that does not match it.
4. Report findings. Do not merge unless the user asks.

---

## Skills

| Command | Auto-chains? |
| --- | --- |
| `/build` | yes — Phase 1 → 2 → 3 → 4 ready |
| `/grill-with-docs` `/grilling` `/domain-modeling` `/to-spec` `/to-tickets` `/implement` `/code-review` | no |

Full pipeline chain: `.claude/skills/pipeline/SKILL.md`.

Implement tickets **one at a time** with a human pause. Do not use `implement-spec` concurrency unless the user asks.
