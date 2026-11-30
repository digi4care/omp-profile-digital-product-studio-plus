# Digital Product Studio Plus — Specification

> Status: approved Plus profile. Live `/advisor status` is unverified pending provider/model setup; this is a known, non-blocking verification gap.
> Profile sources: this repository's `agent/` subtree; companion documents are [plan.md](plan.md) and [requirements-and-traceability.md](requirements-and-traceability.md).


## 1. Purpose

Strengthen the existing six-domain OMP topology so substantial or uncertain software work produces professional, layered, traceable plans before execution. Preserve the existing effective operating model: same agents, role boundaries, tools, spawning rules, runtime overrides, and approval authority.

The design must support work from early brainstorm through requirements, architecture, epics, stories, implementation, tests, verification, and evidence. It must not turn every artifact or delivery slice into a user approval checkpoint.

## 2. Established baseline

The original topology has six domain leads: Product Strategy, Engineering, QA, Design, Content, and Marketing. `agent/RULES.md` assigns cross-domain decomposition and integration to the main orchestrator. All six leads may spawn generic `task` workers within their own domain; workers are leaves under `task.maxRecursionDepth: 2`.

Current charters establish these boundaries:
- Product Strategy owns product discovery and leaves product choices to the user.
- Engineering owns production implementation, not testing or cross-domain coordination; material choices outside its briefing go to the main agent.
- QA owns verification and test-only changes; it does not modify production code or give final approval.
- The main agent owns integration and final review. Product-brief approval before downstream build remains in force.

Repository examples include linked FR/NFR requirements, decision, and verification registers in `docs/federation-design/`. Beads is used for issues in this repository, but the root `.gitignore` ignores `.beads/`; its issue data is not a Git-versioned source here. Do not rely on it as the canonical requirements record. No topology-wide requirements tool or mandatory ADR directory was found. Product Strategy has no `edit`/`write` tools in its current agent definition.

## 3. Goals and non-goals

### Goals
- Preserve the brainstorm and make its transition into managed requirements explicit.
- Keep requirements, architecture elements/decisions, epics, stories, acceptance criteria, verification, and evidence linked by stable IDs.
- Scale architecture depth to scope, uncertainty, impact, and reversibility while keeping traceability at every level.
- Give each domain a distinct planning deliverable and avoid multiple competing plans.
- Add one read-only OMP acceptance-scope advisor on the main session as an independent final check; the main agent remains accountable for completion.
- Escalate only decisions outside existing agent authority or material changes to approved scope; batch user decisions and pause only dependent work.

### Non-goals
- No new topology agents, domain roles, or agent types.
- No changes to topology agent tool permissions, `spawns`, concurrency, recursion, or existing approval authority.
- The OMP advisor is advisory only: it cannot approve work, mutate files, or replace main-agent completion responsibility.
- No change to QA execution limits or final-integration ownership.
- No mandated heavyweight document set or architecture diagram for every task.
- No new issue tracker or requirements-management product.
- No implementation of planning behavior beyond this approved Plus topology change.

## 4. Planning lifecycle

1. **Capture:** retain the brainstorm/source note as dated, version-controlled input in the consuming project’s established docs location. Preserve source references; do not replace the brainstorm with a summary.
2. **Synthesize:** Product Strategy returns a compact, structured handoff with source anchors, needs, candidate requirement IDs, facts/evidence, assumptions, constraints, options, decisions, and unresolved questions. Downstream agents receive relevant IDs/sections, not the whole transcript.
3. **Validate and baseline:** Product Strategy owns requirement meaning and recommendations; product choices remain with the user. It cannot persist files with its current tools; the main agent records its structured requirements faithfully in the canonical requirements register without re-synthesizing them. Before build, Product Strategy presents the complete decision-ready execution baseline — scope, acceptance criteria, non-goals, and material constraints — and the user approves it once; no approval is required per row or artifact.
4. **Design:** Engineering owns and writes the technical architecture package. Select relevant context/boundary, component, interface/dependency, data, runtime/deployment, security, operations, and quality views. Mark excluded views with a short reason. Capture material decisions with alternatives, rationale, consequences, status, and requirement links.
5. **Plan delivery:** derive epics, user stories, and implementation work from approved requirements and architecture. Keep project-specific acceptance criteria on stories/issues; link them to requirement and architecture IDs rather than copying full requirement prose. Use the project’s existing tracker for execution, not as the sole durable requirements store unless its persistence/versioning is established.
6. **Build, test, verify:** Engineering implements slices; QA prepares verification in parallel and verifies each available slice. Findings circulate between Engineering and QA without user approval per step. QA owns the verification register; main integrates status and unresolved gaps at the existing final-review boundary.
7. **Change control:** artifact owners update only their affected records and links when new evidence changes the design. Material changes to approved scope go to the user for decision even when the change is otherwise within an agent's technical authority; affected work waits for that decision while unaffected work continues. Also escalate user-owned product decisions or lasting decisions outside current authority. Bundle related decisions.

## 5. Proportional depth

Traceability is required at all levels; the artifact volume and architectural depth scale.

| Level | Triggers (indicative, not a checklist) | Minimum planning output |
|---|---|---|
| Small/known | One bounded change; existing interface and dependencies; low uncertainty and impact; easy to reverse | Requirement/change ID, affected area, acceptance criteria, issue/story link, suitable verification/evidence link. No separate architecture document when the existing design suffices. |
| Medium | Several components or domains; changed/new interface or dependency; meaningful uncertainty; bounded impact on quality or operations | Requirements and constraints, technical delta, relevant architecture views, material decisions/trade-offs, risks, epics/stories, acceptance criteria, verification links. |
| Large/high-risk | Broad or hard-to-reverse change; migration; new system boundary; material security, reliability, performance, cost, operational, or compliance impact | Stakeholders/concerns, quality goals, relevant layered views, alternatives and decisions, risk/migration/operational analysis, complete traceability and review evidence. |

Escalate planning depth when scope, uncertainty, impact, dependency count, migration burden, or reversal cost grows. De-escalate when investigation establishes a smaller, known, reversible change. Record why the level changed. Planning depth does not itself create a user approval gate.

## 6. Ownership, handoffs, and gap review

| Artifact / concern | Content owner | Physical writer | Gap reviewer |
|---|---|---|---|
| Brainstorm source and evidence | User/main preserves the source | User or main in the project’s existing docs location | Product Strategy checks provenance and unresolved assumptions during synthesis |
| Product needs and requirements | Product Strategy owns meaning and recommendations | Main records Product Strategy’s structured output because Product Strategy has no write tools; no permission changes | QA checks testability/traceability under the proposed QA charter; Product Strategy checks product coherence |
| Architecture views, decisions, technical risks | Engineering | Engineering | Engineering self-checks; for medium/high-risk work, an existing in-domain `task` worker can perform a bounded read-only gap review. QA checks verification-relevant concerns, not technical approval |
| Epics/stories/issues | Owning delivery domain; Engineering for technical breakdown | Existing project tracker, with canonical requirement text kept in version-controlled docs | Owning lead checks links; QA inspects criterion-to-verification coverage |
| Verification plan/register and evidence | QA | QA | QA self-check or non-overlapping QA workers; main reviews the consolidated gaps/status, not every test detail |
| Editorial clarity of project documents | Content, when engaged | Content edits against an approved brief | Content checks clarity and consistency; domain owners remain responsible for factual/technical correctness |

Handoffs carry a compact result: artifact path and section/IDs, decisions, changed links, gaps, risks, and unresolved choices. Workers receive the relevant source sections and ID references plus their charter pointer; workers do not receive full transcripts by default. Existing charter delivery formats remain the output contract.

Requirements, decisions, and verification records link directly to related IDs. Do not require a central prose plan or a manually duplicated all-to-all matrix for every task. For large/high-risk work, QA may maintain a focused coverage matrix for requirements → criteria → verification. The main agent consumes domain gap reports and checks cross-domain joins, unowned requirements, contradictory decisions, blocked dependencies, and out-of-scope changes. It does not re-author or line-review every domain artifact.

Scale reviews with planning depth: small work gets owner self-check and a concise traceability check; medium work adds relevant QA and domain peer checks; large/high-risk work may use bounded QA workers for independent coverage checks and an Engineering worker for a read-only technical gap review. Workers remain leaves, within the sponsoring domain, under existing concurrency/recursion limits. These are reviews, not approval gates.

Engineering and QA operate as a continuous delivery loop after the applicable existing briefing/scope approval. QA may verify completed slices as they arrive; Engineering addresses production defects; QA verifies corrections. Existing limits on focused test execution, expensive/broad runs, and final integration remain unchanged.

## 7. Approval and escalation model

- The Plus profile is approved. Live `/advisor status` remains unverified pending provider/model setup; this is a known, non-blocking verification gap.
- Once a software assignment’s applicable brief/scope is approved, the agents proceed within it; there is no user approval per document, epic, story, test, slice, or verification result.
- Existing Product Strategy approval of a product brief before downstream build remains unchanged: it is one approval of the complete execution baseline (scope, acceptance criteria, non-goals, material constraints); no build starts before approval and no per-artifact approvals are added.
- Main agent routes material decisions outside current authority and material changes to approved scope to the user, groups related decisions, lets unaffected work proceed, and pauses work affected by an open decision.
- Existing main-agent approvals for broad/long QA runs remain internal execution controls, not additional user approval gates.


## 8. Open decisions

- Reuse each consuming project's docs layout and status vocabulary where practical; where none exists, create only the registers required by the selected planning level.
- Use the target project’s existing issue tracker for delivery. Do not treat Beads as the canonical requirements store unless its data is versioned/persistent in that target environment.
- Requirement ID prefix follows the consuming project's existing convention; otherwise use a short project prefix and distinct functional/quality classes.
- Keep cross-artifact links distributed in the canonical owner records. A central coverage matrix is optional and QA-owned for large/high-risk work, not a mandatory main-agent-maintained graph.
- OMP Advisor model resolution is not pinned in the topology. With no explicit `modelRoles.advisor`, OMP uses its documented advisor-role fallback; the effective provider/model must be checked in the active Plus profile before relying on live reviews.
