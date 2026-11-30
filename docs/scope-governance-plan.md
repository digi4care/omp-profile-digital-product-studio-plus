# Digital Product Studio Plus — Scope Governance Plan

> **Status:** Approved scope-governance policy for the Plus profile.

## 1. Objective

Prevent **scope/feature creep** and **specification drift** in Plus runs without disturbing the profile's approved operating model.

Concretely: every assignment, at every planning tier, carries an explicit outcome and non-goals baseline; worker briefs transmit that baseline with the relevant requirement/criterion IDs; and the main agent's final review reconciles **scope conformance** (did the work stay inside the approved outcome/non-goals?) in addition to the existing acceptance-criteria evidence check. Scope changes reach the record only after user approval, preserving append/supersede history.

This plan preserves, unchanged:

- the **proportional small/medium/large-high-risk tiers** in `agent/RULES.md` (planning depth scales with scope, uncertainty, impact, and reversibility; no full document set per task);
- **stable IDs** and **append/supersede traceability** (`FR-n`/`NFR-n`, decision IDs, story/issue IDs, `V-n`; supersede rather than silently rewrite);
- the **continuous Engineering–QA verification loop** inside approved scope, with no per-slice/per-test user approval;
- the **read-only acceptance-scope advisor** as configured today.

## 2. Non-goals

- **No changes to `agent/WATCHDOG.yml`.** The advisor roster (scope, cadence, tools, `syncBacklog`) is untouched.
- **No changes to advisor activation.** `advisor.enabled: true` in `agent/config.yml` and OMP's advisor model resolution stay as configured.
- **No loop or runtime behavior changes.** This plan adds no orchestration loops, runtime gates, or advisor cadence changes.
- **No new agents, roles, tools, permissions, spawn rules, or approval checkpoints.** Per-document/per-slice/per-test user approvals remain excluded.
- **No retroactive paperwork.** Existing approved work is not re-baselined; the baseline rules apply to new assignments from implementation onward.

## 3. Source references

- `../agent/RULES.md` — routing, proportional planning tiers, main-session responsibilities, subagent/worker-brief constraints, QA verification rules.
- `../agent/skills/product-strategy-charter/SKILL.md` — decision brief format and the single user approval of the complete execution baseline (scope, acceptance criteria, non-goals, material constraints).
- `../agent/skills/engineering-charter/SKILL.md` — architecture/decision ownership, append/supersede record updates, worker-brief ID requirements, continuous build–verify loop.
- `../agent/skills/qa-charter/SKILL.md` — requirement → criterion → verification traceability, QA-owned verification register, focused-execution limits, worker-brief ID requirements.
- `../agent/WATCHDOG.yml` — read-only acceptance-scope advisor roster (main scope, `agent-end`, `read`/`grep`/`glob`, `syncBacklog: 1`).
- `../agent/config.yml` — `advisor.enabled: true`; task concurrency/recursion limits.
- `spec.md` — approved Plus specification (goals, lifecycle, proportional depth, approval model).
- `requirements-and-traceability.md` — ID classes/statuses, artifact chain, change-impact loop, advisor boundaries (§12).
