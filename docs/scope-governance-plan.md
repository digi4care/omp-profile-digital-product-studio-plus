# Digital Product Studio Plus — Scope Governance Plan

> **Status:** Implemented
> **Date:** 2026-11-24 (agreed); 2026-11-24 (implemented)
> **Scope:** `topologies/digital-product-studio-plus/` only. Implementation touched `agent/RULES.md`, the six domain charters, the six agent definitions, and this plan; `agent/config.yml`, `agent/WATCHDOG.yml`, `topology.yml`, and the installer/CLI are unchanged.

## 1. Objective

Prevent **scope/feature creep** and **specification drift** in Plus runs without disturbing the topology's approved operating model. ("Doghouse, Moonbase" is OpenRig's coined story about losing intent through a sequence of locally reasonable steps — it is not a general idiom; scope/feature creep and specification drift are the precise terms for the failure modes addressed here.)

Concretely: every assignment, at every planning tier, carries an explicit outcome and non-goals baseline; worker briefs transmit that baseline with the relevant requirement/criterion IDs; and the main agent's final review reconciles **scope conformance** (did the work stay inside the approved outcome/non-goals?) in addition to the existing acceptance-criteria evidence check. Scope changes reach the record only after user approval, preserving append/supersede history.

This plan preserves, unchanged:

- the **proportional small/medium/large-high-risk tiers** in `agent/RULES.md` (planning depth scales with scope, uncertainty, impact, and reversibility; no full document set per task);
- **stable IDs** and **append/supersede traceability** (`FR-n`/`NFR-n`, decision IDs, story/issue IDs, `V-n`; supersede rather than silently rewrite);
- the **continuous Engineering–QA verification loop** inside approved scope, with no per-slice/per-test user approval;
- the **read-only acceptance-scope advisor** as configured today.

## 2. Mechanisms and gap (pre-implementation analysis)

### What already exists

- **Proportional tiers** — `agent/RULES.md` defines small/known (change or requirement ID, affected area, acceptance criteria, issue link, verification reference), medium (requirements, technical delta, architecture views/decisions, risks, epics/stories, independently checkable criteria, dependencies, verification links), and large/high-risk (stakeholder concerns, quality goals, layered views, material decisions, migration/operational risks, complete traceability, recorded review evidence).
- **Approved execution baseline** — the `product-strategy-charter` requires the complete decision-ready baseline (success criteria, acceptance criteria, scope, explicit non-goals, material constraints) presented for a single user approval before any downstream build.
- **Stable IDs and change control** — `engineering-charter` and `qa-charter` require updating only affected records, preserving history (append or supersede; never silently rewrite), and reporting changed IDs; material changes to approved scope are user decisions even when within an agent's technical authority.
- **Continuous Engineering–QA loop** — both charters describe slice-by-slice build–verify circulation inside approved scope without per-step approval.
- **Read-only advisor** — `agent/WATCHDOG.yml` configures a main-scoped, `agent-end` advisor with `read`/`grep`/`glob` tools that audits the QA assignment, QA report, and completion claim against the full approved acceptance-criteria baseline; `agent/config.yml` sets `advisor.enabled: true`. It flags uncovered criteria as `not verified` and never approves work.

### The gap

1. **The small/known tier does not persist a reference to the outcome/non-goals baseline.** For assignments on the approved-brief path, the approval boundary establishes scope before downstream work. The small/known tier records a change or requirement ID, affected area, criteria, issue, and verification reference, but does not explicitly link that record to the approved outcome/non-goals baseline; intent is therefore harder to carry into small-work handoffs.
2. **Worker briefs need not carry outcome/non-goals.** `agent/RULES.md` and the charters require briefs to include source paths/section IDs, bounded scope, deliverable, and the charter pointer (QA briefs add assigned requirement/criterion IDs). "Bounded scope" is not defined as carrying the approved outcome and non-goals, so a leaf worker can execute its slice correctly while the aggregate drifts from intent.
3. **Final review checks criteria evidence, not scope conformance.** The main agent's final review "checks evidence against every applicable acceptance criterion". The advisor likewise audits criterion coverage. Neither explicitly reconciles *scope conformance* — whether delivered work stayed within the approved outcome/non-goals or quietly grew — so added scope can arrive fully "verified" against criteria that never covered it.
4. **Missing/incomplete baselines have no explicit handling rule.** The main agent or advisor should report the gap and ask the main session to establish the proper baseline before scope expands; they must not reconstruct requirements from delivered work.

## 3. Implemented changes (documentation/policy level)

1. **Small/known tier references the concise baseline from the existing record.** The small/known tier in `agent/RULES.md` now requires the change record to link to the approved outcome/non-goals baseline (the approved brief or scope note holding them) or, when the record is itself the concise scope note, to state the outcome and explicit non-goals inline. One source of truth; no new artifact or approval gate was added.
2. **Larger tiers: approved scope/non-goals baseline is the reference.** `agent/RULES.md` now states that for medium and large/high-risk work the approved Product & Strategy execution baseline (scope, acceptance criteria, non-goals) is the single reference that downstream records and briefs cite by ID/link instead of restating.
3. **Worker briefs carry outcome/non-goals plus available references.** The shared worker-brief rule in `agent/RULES.md` (subagent constraints) now requires every brief to state the approved outcome and applicable non-goals from the approved baseline, citing existing requirement/criterion/story/change IDs where defined — a small assignment may use a change ID or unnumbered criteria; no ID scheme is invented. The same clause was added to the per-domain brief rules in all six charters (`product-strategy-charter`, `engineering-charter`, `qa-charter`, `design-charter`, `content-charter`, `marketing-charter`) and in the worker/delegation sections of the six agent definitions, so the rule reaches leaf workers that do not inherit charters. Briefs also state that workers do not infer intent from work already delivered; unclear intent goes back to the main session.
4. **Main reconciles scope conformance.** The main agent's final-review bullet in `agent/RULES.md` now requires reconciling scope conformance alongside the per-criterion evidence check: nothing applicable missed or silently narrowed, nothing beyond the approved outcome/non-goals delivered silently — extras are named as unrequested extras and reported as proposals for the user, with deviations cited by existing ID or reference. Supporting rules: `engineering-charter` reports work beyond the approved outcome/non-goals as a proposal, never silently delivered; `qa-charter` reports delivered work outside the approved outcome/non-goals as a scope finding and leaves conformance reconciliation to the main agent's final review.
5. **User-approved changes only, recorded by append/supersede.** A new bullet in `agent/RULES.md` requires explicit user approval before a material scope change is recorded, after which only the affected criteria, records, and verification links are updated — append or supersede with links to superseded entries, never a silent rewrite; unaffected records stay untouched. Work inside the approved baseline needs no reapproval.
6. **Missing baseline is a finding, not a license.** A new bullet in `agent/RULES.md` requires the main session to treat a missing or unclear outcome/non-goals baseline as a gap: pause expansion of the affected work, report the gap, and establish or clarify the baseline with the user before work expands. Neither the main agent nor the advisor may infer requirements or intent from delivered work to manufacture a baseline retroactively; the advisor stays non-authoritative — it reports gaps, it does not approve, decide scope, or amend the baseline.

## 4. Non-goals

- **No changes to `agent/WATCHDOG.yml`.** The advisor roster (scope, cadence, tools, `syncBacklog`) is untouched.
- **No changes to advisor activation.** `advisor.enabled: true` in `agent/config.yml` and OMP's advisor model resolution stay as configured.
- **No loop, runtime, or watchdog behavior changes.** Loop-engineering findings that motivated this plan are informational only; this plan adds no orchestration loops, runtime gates, or advisor cadence changes.
- **No new agents, roles, tools, permissions, spawn rules, or approval checkpoints.** Per-document/per-slice/per-test user approvals remain excluded.
- **No retroactive paperwork.** Existing approved work is not re-baselined; the baseline rules apply to new assignments from implementation onward.

## 5. Acceptance checks

> **Evidence note (2026-11-27):** the “satisfied” statements below preserve the implementation record captured at the time; this dossier does not record criterion-specific QA evidence for advisor scope, tools, cadence, target identity, or non-approval behavior. Live `/advisor status` was not verified in the captured evidence. The user confirms the Plus profile is ready and complete; these evidence gaps do not state that the profile is unfinished or blocked.

1. The small/known tier record references the approved outcome/non-goals baseline (or serves as that concise baseline itself), with no additional artifact or approval gate introduced — satisfied by the small/known tier bullet in `agent/RULES.md`.
2. `agent/RULES.md` and the domain charters state that worker briefs carry the approved outcome, applicable non-goals, and existing requirement/criterion/story/change IDs or references where defined; small assignments may use a change ID and unnumbered criteria without inventing new IDs — satisfied by the subagent-constraints brief rule in `agent/RULES.md` and the matching clause in all six charters and six agent definitions.
3. `agent/RULES.md` final-review responsibilities include reconciling scope conformance against the approved outcome/non-goals alongside the per-criterion evidence check — satisfied by the extended final-review bullet.
4. Scope changes are recorded only after user approval, by append/supersede with links to superseded entries; unaffected records are untouched — satisfied by the new scope-change bullet in `agent/RULES.md`.
5. A missing baseline is reported as a gap and blocks work expansion; no text permits the main agent or advisor to invent requirements or expand work to fill it — satisfied by the new missing-baseline bullet in `agent/RULES.md`.
6. `agent/WATCHDOG.yml` and the advisor block of `agent/config.yml` are byte-identical to their pre-change versions; advisor behavior (main-scoped, `agent-end`, read-only tools, non-approval) is unchanged — satisfied; neither file was touched.
7. The six-domain roster, tool permissions, spawn policy, recursion/concurrency limits, approval boundaries, and the Engineering–QA continuous loop are unchanged — satisfied; only brief-content and review/reporting clauses were added.

## 6. Source references

- `../agent/RULES.md` — routing, proportional planning tiers, main-session responsibilities, subagent/worker-brief constraints, QA verification rules.
- `../agent/skills/product-strategy-charter/SKILL.md` — decision brief format and the single user approval of the complete execution baseline (scope, acceptance criteria, non-goals, material constraints).
- `../agent/skills/engineering-charter/SKILL.md` — architecture/decision ownership, append/supersede record updates, worker-brief ID requirements, continuous build–verify loop.
- `../agent/skills/qa-charter/SKILL.md` — requirement → criterion → verification traceability, QA-owned verification register, focused-execution limits, worker-brief ID requirements.
- `../agent/WATCHDOG.yml` — read-only acceptance-scope advisor roster (main scope, `agent-end`, `read`/`grep`/`glob`, `syncBacklog: 1`).
- `../agent/config.yml` — `advisor.enabled: true`; task concurrency/recursion limits.
- `spec.md` — approved Plus specification (goals, lifecycle, proportional depth, approval model).
- `requirements-and-traceability.md` — ID classes/statuses, artifact chain, change-impact loop, advisor boundaries (§12).
- Original shared-project reference: `docs/qa-scope-loss-pattern.md` — the verification/reporting gap pattern between assignment and completion that motivates baseline-anchored reconciliation.
