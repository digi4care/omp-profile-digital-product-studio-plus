# Digital Product Studio Plus — Plan


## 1. Objective

Turn the approved specification into a planning-focused variant while preserving the proven six-domain operating model and existing authority boundaries. Add a main-scoped, read-only OMP Advisor as a final acceptance-scope check; it advises but does not approve or replace the main agent.


## 2. Epics and stories

### EPIC DPSP-E2 — Convert brainstorms into stable requirements

**Outcome:** Discovery output becomes durable, reviewable input to design and execution.

- **DPSP-US-2.1:** As a product stakeholder, I can trace each requirement to its originating brainstorm/evidence.
  - AC: source references, status, facts/assumptions, constraints, and open questions remain distinguishable; downstream handoffs cite IDs/sections rather than repeating the brainstorm.
- **DPSP-US-2.2:** As a delivery team, I can tell approved requirements from proposals and superseded statements.
  - AC: stable requirement IDs, clear status, measurable wording where applicable, and links to product decisions; Product Strategy owns meaning and returns structured rows, while the main records them faithfully because Product Strategy has no write tools.

### EPIC DPSP-E3 — Produce layered, proportionate architecture plans

**Outcome:** Engineering creates a maintainable blueprint sized to the actual change.

- **DPSP-US-3.1:** As an engineer, I can select architecture views based on affected boundaries and concerns rather than fill a fixed template.
  - AC: the planning guidance covers relevant context, components, interfaces, data, runtime/deployment, and quality concerns; excluded views have a brief rationale.
- **DPSP-US-3.2:** As a reviewer, I can trace a material technical decision to its requirements, alternatives, rationale, risks, and affected components.
  - AC: decisions have stable references/status and are linked from affected requirements and work items.
- **DPSP-US-3.3:** As a team, I can scale planning up or down as evidence changes.
  - AC: triggers include scope, domains/components, interfaces/dependencies, quality impact, uncertainty, reversibility, migration/operations/compliance; level changes record why.
- **DPSP-US-3.4:** As a reviewer, I can find architecture gaps without making the main agent re-read every design detail.
  - AC: for medium/high-risk plans, Engineering may assign an existing leaf `task` worker a bounded read-only critique of specified views/decisions; the worker returns only IDs, gaps, risks, and rationale. No new agent or approval gate.

### EPIC DPSP-E4 — Derive executable work with end-to-end traceability

**Outcome:** Epics/stories are delivery units linked to requirements and architecture, not substitutes for them.

- **DPSP-US-4.1:** As a delivery team, I can find the requirements and design decisions behind every epic/story.
  - AC: issues/stories reference requirement IDs and relevant architecture/decision IDs; criteria are local to the story where execution needs them; requirement prose is not duplicated.
- **DPSP-US-4.2:** As QA, I can link applicable acceptance criteria to verification methods and evidence.
  - AC: requirement → issue/story → criterion → verification/evidence is navigable; small work uses concise links; QA creates a focused coverage matrix only when planning depth warrants it.

### EPIC DPSP-E5 — Enable continuous Engineering–QA execution without per-step approval

**Outcome:** Approved work moves through implementation and verification without a user sign-off for each artifact or slice.

- **DPSP-US-5.1:** As Engineering, I can implement approved stories in slices while QA prepares verification in parallel.
  - AC: no user approval per plan artifact, epic, story, test, slice, or verification result; existing Engineering test boundaries remain unchanged.
- **DPSP-US-5.2:** As QA, I can verify each available slice and send findings to Engineering for correction and re-verification.
  - AC: QA owns verification and test-only changes; Engineering owns production fixes; the main agent integrates concise status/evidence reports.
- **DPSP-US-5.3:** As a user, I am asked only for a bundled decision when a material scope, product, lasting architecture, or risk decision lies outside existing agent authority.
  - AC: dependent work pauses only when necessary; unaffected work continues; no new blanket approval gate is introduced.

### EPIC DPSP-E7 — Prevent acceptance-scope loss with an OMP Advisor

**Outcome:** A final independent read-only review catches a mismatch between the complete acceptance baseline, delegated QA scope, evidence target, and completion claim.

- **DPSP-US-7.1:** As the main agent, I receive actionable advice when QA's assignment or report covers only part of the approved deliverable.
  - AC: the advisor is configured in `agent/WATCHDOG.yml`, enabled via `agent/config.yml`, scoped to `main`, read-only (`read`, `grep`, `glob`), and reviews at `agent-end`; uncovered criteria remain `not verified`.
- **DPSP-US-7.2:** As a user, I can distinguish advisor advice from verification or approval.
  - AC: the advisor cannot edit, run checks, approve work, or make scope decisions; the main agent remains accountable for full-criteria reconciliation. `syncBacklog: 1` bounds final catch-up waiting to OMP's documented 30-second maximum.
- **DPSP-US-7.3:** As a maintainer, I can install the advisor only with the Plus profile.
  - AC: the roster is bundled under `agent/`, copied by the repository installer to the selected agent directory, and the only enabling override is in the Plus `agent/config.yml`; the original profile remains untouched.


## 3. Approval boundaries

The user approves the complete execution baseline before downstream work. Work within that baseline proceeds without approval per document, epic, story, test, slice, or verification result. Material scope changes and other user-owned decisions go to the user for approval; pause only affected work while the decision is pending. The read-only advisor reports gaps but does not approve work or change scope.

## 4. Artifact ownership and review

- Product Strategy owns product-requirement meaning and produces a concise, ID-anchored handoff. Its current agent has no file-write tools; the main records those structured rows without re-synthesizing or expanding them.
- Engineering owns technical architecture views and decision records. It self-checks; for medium/high-risk work, the Engineering lead can delegate a bounded read-only architecture critique to an existing `task` worker within Engineering.
- QA owns verification records and checks requirement/criterion/verification coverage. A focused QA coverage matrix is warranted for larger plans, not every small change.
- Content may edit approved prose for clarity; it does not change requirement meaning or technical claims.
- Delivery issues remain in the target project’s tracker and link to canonical version-controlled requirements/decisions. Do not rely on this repository’s gitignored `.beads/` as the only durable record.
- The main agent owns routing and cross-domain integration, not every artifact or a line-by-line review. It consumes compact domain gap reports and checks unowned items, broken cross-domain links, contradictions, blocked dependencies, and scope exceptions.
- Every handoff contains artifact path + section/IDs, decisions, changed links, risks, gaps, and unresolved choices. No transcript or full-plan restatement by default.

Review depth follows plan size: owner self-check for small work; relevant QA and in-domain peer checks for medium work; bounded QA coverage workers plus an Engineering read-only architecture critic for large/high-risk work. Existing task recursion/concurrency and domain boundaries remain in force.


## 5. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Review effort shifts back to the main agent | Per-domain artifact ownership, ID-anchored reports, and main review of cross-domain seams only. |
| Product Strategy cannot persist requirements | Main records only Product Strategy’s structured rows; no synthesis duplication and no tool-permission change. |
| Beads issue data is lost across clones in this repository | Git-versioned requirement/decision/verification records remain canonical; tracker issues carry references. |
| Independent review becomes a new approval gate | Read-only critique reports gaps; existing decision authority and user approval boundaries remain unchanged. |
| Planning becomes paperwork for trivial changes | Keep stable links but use the issue itself as the concise record where suitable; scale document depth. |
| Architecture duplication across agents | Product Strategy owns product meaning, Engineering technical design, QA verification coverage, Content editorial clarity, main integration. |
| Decision/requirement links become stale | Each artifact owner updates its affected records; final review checks changed IDs and reported broken links. |
| OMP Advisor runtime is unverified | Provider/model setup prevented confirmation of `/advisor status`. This is a known, non-blocking verification gap; the main agent remains responsible for full baseline-to-evidence reconciliation. |
