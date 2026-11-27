# Digital Product Studio Plus — Requirements and Traceability

> Approved Plus guidance. The topology is installed in the isolated Plus user-level agent directory. `/advisor status` remains unverified because startup stopped at provider/model setup.
> Dossier location history (2026-11-24): moved from the tracked root path `docs/digital-product-studio-plus/` to `topologies/digital-product-studio-plus/docs/` (then local-only/ignored by design). On 2026-11-27, it was relocated into this profile repository's `profiles/standalone/omp-profile-digital-product-studio-plus/docs/`; its current repository-relative location is `docs/`. References to the original root path below are historical.

## 1. Principle

Traceability is mandatory; heavyweight documentation is not. Every change, including a small one, has a stable source/requirement reference, a delivery reference, applicable acceptance criteria, and a link to a verification record stating the outcome or why verification is not applicable. Use the project’s existing documentation and issue conventions where they work.

## 2. Artifact chain

```text
Brainstorm / source evidence
  → Product need / constraint
  → Requirement ID
  → Architecture view / decision (when relevant)
  → Epic → Story / issue
  → Acceptance criterion
  → Verification method and evidence
```

A reference is a link or stable ID, not repeated prose. One requirement may map to multiple architecture elements and stories; one story may satisfy multiple requirements. Capture these relationships rather than forcing one-to-one mapping.

## 3. Identifiers and status

Proposed classes (exact prefix can follow a consuming project convention):
- `FR-n`: functional requirement.
- `NFR-n`: quality requirement/constraint (security, reliability, performance, cost, operability, compliance, maintainability, etc.).
- `ADR-n` or project decision ID: material architectural decision. Do not require an ADR for routine reversible implementation choices.
- `EPIC-n`, `US-n`, or existing tracker IDs: delivery hierarchy.
- `V-n`: verification record when a stable verification register is useful.

Keep IDs stable when wording changes. Mark prior versions `superseded` and link the replacement rather than silently recycling an ID. Recommended statuses: `proposed`, `approved`, `rejected`, `superseded`; project vocabulary takes precedence.

## 4. Brainstorm transition and compact handoff

Retain the original brainstorm once as dated, version-controlled source in the consuming project’s established docs location. Do not send its full transcript to every agent.

Product Strategy synthesizes the source into a compact, structured handoff containing:
- source path and relevant item/section anchors;
- user need, intended outcome, constraints, and options;
- candidate requirement IDs and status;
- evidence/facts separated from assumptions and uncertainty;
- product decisions and unresolved questions, including which work depends on them.

Downstream assignments carry only the relevant artifact paths, IDs/sections, scope/non-goals, decisions, and open gaps. Each agent reads the linked source sections it needs. A handoff is a navigational digest, not another full restatement of the brainstorm.

Product Strategy owns requirement meaning but its current agent has no file-write tools. The main records its structured rows in the canonical requirements register without re-synthesizing or expanding them. Content may edit approved prose for clarity without changing requirement meaning. Engineering and QA own their respective technical and verification records. Before build begins, the user approves one complete execution baseline covering scope, acceptance criteria, non-goals, and material constraints. This approval is for the baseline as a whole, not individual paragraphs, requirement rows, or criteria.

## 5. Requirement record fields and ownership

Use fields proportional to the requirement:
- ID, short title, statement;
- source/brainstorm reference;
- type (functional, quality, constraint, migration, operational);
- rationale and measurable success/acceptance condition;
- status, semantic owner, priority if the project uses it;
- assumptions, dependencies, affected stakeholders;
- related architecture views/decisions;
- epic/story/issue references;
- verification record ID(s) only (for example, `V-08`); do not duplicate mutable verification method, evidence, or status here.

Product Strategy is the semantic owner. The main agent is the bounded physical writer only because Product Strategy has no `edit`/`write` tools; it records the lead’s structured output, not a second interpretation. Content may edit approved prose for clarity without changing requirement meaning. Engineering and QA own their respective technical and verification records.

For small work, these fields may be a concise issue/change record with links; do not create a document just to fill a template. For larger work, canonical registers live in version-controlled project docs.

## 6. Architecture and decision traceability

Engineering links each relevant requirement to affected system boundary/component/interface/data/runtime concerns. Material decisions record context, alternatives, rationale, consequences, risks, status, and linked requirements. Views use stable element labels where practical.

Select views by scope. An API change may need context, component/interface, sequence/error behavior, security, and verification views; it may not need deployment or data migration views. Record excluded concerns briefly when a reviewer might otherwise mistake omission for a gap.

Engineering performs the domain-owner completeness check. For medium/high-risk plans, it may delegate a bounded, read-only critique of specified views/decisions to an existing `task` worker in Engineering; the worker returns IDs, gaps, risks, and rationale, not a replacement design. QA checks verification consequences, not technical approval.

## 7. Epics, stories, and issues

- **Epic:** groups a coherent outcome and references the requirements/design package it implements.
- **Story:** describes a user/system outcome within an epic, references applicable requirement and decision IDs, lists dependencies, and has independently checkable acceptance criteria.
- **Task/subtask:** implementation detail linked to its parent story; do not turn technical tasks into untraceable scope.
- **Issue tracker:** use the target project’s existing system. If Beads is used, link requirement IDs in issue descriptions and keep story-local criteria and execution status there.

In this repository, `.gitignore` ignores `.beads/`, so Beads data is not the durable, version-controlled requirements source. Keep canonical requirements and material decisions in Git docs; treat issues as execution records that reference them. In other projects, confirm tracker persistence before relying on it as the only record.

Creating/updating issues inside the approved execution baseline does not itself require user approval; approval is for the complete baseline, not individual rows or issues. Any material change to approved scope goes to the user for approval, even if it is within a domain's technical authority.

## 8. Continuous Engineering–QA verification and review

For each story:
1. QA checks the linked requirement/acceptance criteria for testability and identifies suitable verification early. The Plus charter should make this criteria-to-verification coverage review an explicit QA deliverable.
2. Engineering implements the slice and supplies implementation context/narrow verification entry points; Engineering does not take over QA-owned tests under current topology rules.
3. QA verifies the ready slice with tests or other suitable evidence and links results to criterion and requirement IDs.
4. A failure is routed to the owning domain; Engineering fixes production faults, QA maintains test-only changes and verifies the correction.
5. Main integrates concise status/evidence and checks cross-domain gaps at the existing final-review boundary.

No user approval is needed at these steps for work inside scope. Existing restrictions on expensive/full QA execution and approval authority remain unchanged.

The QA-owned verification register is the sole canonical source for verification status, method, evidence, conditions, and limitations. Record the linked requirement/criterion IDs and outcome (`met`, `not met`, `not verified`, or `not applicable`, with rationale) there; a green check proves only the claim it exercised. Requirement records carry verification IDs only, never duplicate mutable status or evidence.

## 9. Change-impact loop

When a requirement, interface, architecture decision, or observed behavior changes:
- the artifact owner updates only affected canonical requirement/design/decision rows and links, preserving history;
- QA updates only affected mappings and verification details in its canonical register, preserving history, and makes test-only changes within its existing authority; QA does not edit canonical requirement/design/decision records;
- QA reports changed requirement/decision IDs and verification gaps to the canonical artifact owners and main, who update their own records;
- issues reference the stable IDs and are updated in the existing tracker;
- the main agent consumes the changed-ID/gap summary and checks broken cross-domain joins, unowned requirements, contradictions, blocked dependencies, and scope exceptions;
- material changes to approved scope go to the user for approval even when within a domain's technical authority; pause only the affected work while that decision is pending, while unaffected work continues; route other user-owned or out-of-scope decisions to the user;

This is continuous configuration/change control, not a mandatory stop after every discovery. A material change to the approved execution baseline requires user approval before affected work resumes; routine implementation clarification within that baseline does not require reapproval.
Main does not rebuild the whole traceability graph from memory or re-review every line. Review effort is proportional to the changed IDs and risk.

## 10. Example mapping

| Source | Requirement | Design | Delivery | Verification record |
|---|---|---|---|---|
| `brainstorm/checkout.md#refunds` | `FR-12` refund request can be submitted by an authorized operator | `ADR-03`, `Container: Billing API`, `Interface: POST /refunds` | `EPIC-04`, issue `PAY-217`, AC-2 | `V-08` |
| `brainstorm/latency.md#p95` | `NFR-04` checkout p95 stays under agreed target at stated load | `Component: Checkout`, `Runtime view: queue boundary` | `EPIC-02`, issue `PAY-198` | `V-03` |

Illustrative only; IDs and paths must come from the actual consuming project. The linked verification register records each V record’s method, evidence, and status. Never copy example claims as requirements or verification evidence.

## 11. Context and review efficiency

- Keep one canonical record per fact/requirement/decision; connect records with stable IDs and links, not duplicated prose.
- Requirements link to affected architecture/delivery IDs and QA-owned verification IDs; decisions link to affected requirements and delivery IDs. The verification register alone holds mutable verification mappings, methods, evidence, and status. Do not create a central all-to-all matrix for every task.
- Each domain lead reviews its own artifact against its charter's done-when criteria. QA checks traceability/verification coverage; for larger plans it may use non-overlapping QA workers for bounded coverage checks. Engineering may use an in-domain worker for a bounded architecture critique on medium/high-risk work.
- Main reads the concise reports and changed IDs, not worker transcripts or the whole plan. Its review checks joins between domains, ownerless gaps, contradictory decisions, dependencies, and whether open choices are routed correctly.
- Existing `task.maxConcurrency: 4` and `task.maxRecursionDepth: 2` bound fan-out. Use workers only where independent review reduces risk more than the handoff cost; small work gets no extra worker.
- Workers do not inherit the sponsoring lead’s charter. Each worker brief includes the relevant source paths/IDs, a concise question and deliverable, domain boundary, and the `skill://<domain>-charter` pointer.

## 12. OMP acceptance-scope advisor

The Plus topology includes one read-only OMP Advisor for the main session. It is an independent advisory check, not a topology agent, verifier, approver, or substitute for the main agent's closure check.

Its final review compares:
- the full approved acceptance-criteria baseline;
- the QA assignment and the criterion IDs actually reported;
- status and evidence for each applicable criterion;
- the exact topology/profile, changed paths, and revision or other available target identity;
- any pre-build review against later post-build changes.

If QA's assignment/report is narrower than the baseline, the advisor flags the report as partial and lists uncovered IDs as `not verified`. A positive partial result cannot establish whole-deliverable completion. Not-applicable criteria need a rationale and remain visible in the baseline.

The roster is `agent/WATCHDOG.yml`, copied by this repository's installer into the selected OMP agent directory. The Plus overlay enables the advisor with `advisor.enabled: true` in `agent/config.yml`; no model is pinned, so OMP uses its documented `advisor` role resolution. Configure/check that role in the active Plus profile before relying on live advisor output.

The advisor runs at `agent-end`, only for the main session, with `read`/`grep`/`glob` access and `includeReasoning: false`. `syncBacklog: 1` bounds OMP's wait for a final review to 30 seconds. If no advisor note is delivered, the main still performs the full baseline-to-evidence reconciliation; advisor absence or timeout never converts `not verified` into `met`.
