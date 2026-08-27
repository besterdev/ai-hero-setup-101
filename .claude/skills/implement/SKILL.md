---
name: implement
description: "Implement one ticket. Orchestrator packs context, spawns a sub-agent, then runs the quality gate."
disable-model-invocation: true
---

# Implement (Phase 4)

Implement **one ticket**. Do not gold-plate. Tick every acceptance criterion before reporting done.

The orchestrator runs these steps. The sub-agent writes code and tests; the orchestrator runs the quality gate.

Use TDD at the seams named in `docs/SPEC.md`.

Do not commit unless the user asks.

---

## Step 1 · Read the ticket

Read `ticket/NN-*.md`. Identify:

- User-facing behaviour it delivers
- Every acceptance-criterion checkbox
- Blocking dependencies (are they done?)

Stop if a blocker is not done.

---

## Step 2 · Classify

Choose **all** that apply, then load the matching files:

| Type | When | Rules |
| --- | --- | --- |
| `coding` | Any backend or shared-package change | `.claude/rules/coding.md` (always, for any code change) |
| `security` | Auth, session, hashing, CORS, headers, audit tables | `.claude/rules/security.md` |
| `frontend` | UI component, hook, i18n, layout | `.claude/rules/frontend.md` |
| `schema` | Schema, migration, or seed | `.claude/rules/schema.md` |
| `deploy` | Compose, reverse proxy, env vars, Dockerfile | `.claude/rules/deploy.md` |

---

## Step 3 · Context package (pointers, not paste)

| Component | Source |
| --- | --- |
| Task | `ticket/NN-*.md` — full text |
| Domain vocabulary | Relevant terms from `docs/CONTEXT.md` |
| Rules | Files from Step 2 |
| Architecture / stack / seams | `docs/SPEC.md` Implementation Decisions + Testing Decisions |
| Quality gate | `CLAUDE.md` Quality gate |
| Git state | `git status` + `git log --oneline -10` |
| Test seam | Pick from SPEC (HTTP integration / service unit / component, or the seams the spec names) |
| UI design | `prototype/` **if that folder exists** and this ticket has UI — source of truth for screens, layout, visual language, interaction. Match it. Reimplement in the product stack; do not copy prototype code. Omit this pointer if `prototype/` is absent. |

Ownership is role-specific, inside the service method: fetch the resource, assert the caller matches the owner field defined in `docs/CONTEXT.md` / `docs/SPEC.md`, throw `ForbiddenError` on mismatch. Do not invent a generic `ownerId` unless the spec names that field.

---

## Step 4 · Brief

> You are implementing **[ticket title]**.
> Product name, roles, and vocabulary come from `docs/CONTEXT.md`.
> If `prototype/` exists and this ticket has UI: match that design (screens, layout, visual language, interaction). Do not invent a new look. Reimplement in the product stack; do not copy prototype code.
> Work only within this ticket. When done, every acceptance criterion checkbox must be ticked.
> Do not commit unless asked.

Pass only the package from Step 3 — not all of `CLAUDE.md`.

---

## Step 5 · Spawn

Cursor: Task `subagent_type: generalPurpose`.
Do not use `claude`.

The sub-agent implements and writes tests. It does **not** declare the ticket done.

---

## Step 6 · Quality gate (orchestrator)

Always:

- [ ] Every acceptance criterion in the ticket file is checked off
- [ ] No secret is hardcoded in any new or modified file

When the scripts exist:

- [ ] `npm run lint` — zero warnings/errors
- [ ] `npm run type-check` — zero TypeScript errors
- [ ] `npm run test:unit` — 100% pass
- [ ] `npm run test:integration` — 100% pass
- [ ] Coverage ≥ 80% (critical business logic ≥ 90%)

`schema` / `deploy` tickets only:

- [ ] `docker compose up` starts cleanly (skip if the project has no Compose file)

If any gate fails, send the failure log back to the sub-agent. Do not report the ticket done.

---

## Step 7 · Validate criteria + update records

After the quality gate passes:

1. **Tick every acceptance-criterion checkbox** in `ticket/NN-*.md` — change every `- [ ]` to `- [x]`. Verify each one against the actual files/outputs before ticking; do not tick blindly.

2. **Update the todo list** — mark the corresponding task as `completed` in TodoWrite. The task description should note the criteria count: `T[NN]: [title] — validated [N]/[N] criteria ✅`.

3. **Report to the user**:
   ```
   ✅ T[NN] done — [N]/[N] criteria checked, quality gate passed
   ```
   Then ask: **"Implement T[next] next?"**
