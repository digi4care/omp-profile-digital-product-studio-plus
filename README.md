# Digital Product Studio Plus Profile

**Package version:** 2.0.0

Planning-focused variant of the six-domain digital product studio for OMP,
with traceable requirements-to-architecture-to-delivery planning and a
read-only OMP acceptance-scope advisor (per `config.yml`).

## When to choose it

Choose Plus when you want planning depth that scales with scope, uncertainty,
impact, and reversibility, durable ID-anchored traceability from requirements
through architecture to verification, and an independent read-only advisor
that audits acceptance-scope coverage. Choose
`digital-product-studio` for the lighter baseline studio, or `teddy` for
conditional architecture planning without the advisor and traceability model.
These are separate profile repositories; sibling profile repository names are
digital-product-studio and teddy.

## How it works

- **Domain routing** — the main session routes work across six domain leads
  (product-strategy, engineering, qa, design, content, marketing), each
  backed by a lazy charter skill; cross-domain decomposition and integration
  stay with the main session (`agent/RULES.md`).
- **Proportional planning tiers** — small/known changes get a compact record;
  medium and large/high-risk work get progressively fuller requirements,
  architecture, and traceability artifacts. Depth scales with evidence; no
  full document set is required for every task (`agent/RULES.md`).
- **Approval boundary** — the user approves the product brief before
  downstream work; after that, domain planning and execution proceed without
  per-artifact or per-slice approval. Only material user-owned or
  out-of-scope decisions escalate (`agent/RULES.md`).
- **Traceability and change impact** — durable project docs with stable IDs
  are the source of truth; when a requirement, interface, decision, or
  observed behavior changes, owners append or supersede only affected records
  and preserve history (`agent/RULES.md`).
- **Acceptance-scope advisor** — a read-only OMP advisor (main scope,
  `agent-end`, `read`/`grep`/`glob`) audits final acceptance-scope coverage;
  it does not approve work (`agent/WATCHDOG.yml`,
  `agent/config.yml`).

## Installation

Requires the `omp-profile` CLI (see the installer repository README for install
instructions). Run these commands from the repository root; the repository root
is the installer source root:

```sh
# Preview the planned changes first
omp-profile install --profile digital-product-studio-plus \
  --source . \
  --target-profile digital-product-studio-plus --dry-run

# Install for real
omp-profile install --profile digital-product-studio-plus \
  --source . \
  --target-profile digital-product-studio-plus
```

To install directly from GitHub, use the remote source form instead:

```sh
omp-profile install --profile digital-product-studio-plus \
  --source github:digi4care/omp-profile-digital-product-studio-plus \
  --target-profile digital-product-studio-plus
```

Only `agent/` is installed. Keep profile-specific design records in the
repository-root `docs/`, outside the source payload.

## Limits

- Spawning is bounded to main → domain lead → leaf worker
  (`task.maxRecursionDepth: 2` in `agent/config.yml`).
- The advisor is configured (`advisor.enabled: true`, `agent/WATCHDOG.yml`),
  but this repository ships no runtime verification of advisor behavior;
  confirm advisor status in your own profile after install.
- Model routes in `agent/config.yml` are machine-specific; adjust them when
  applying the overlay on another machine.
- Worktree isolation applies only when an assignment explicitly requests it
  (`agent/config.yml`).

## Source of truth

- [Package manifest](config.yml) — name, profile, `installable: true`.
- [Changelog](CHANGELOG.md) — one package changelog at the repository root; one dated entry per `version` bump.
- [Orchestration rules](agent/RULES.md) — routing, proportional planning
  tiers, main-session responsibilities, worker-brief constraints.
- [Agent config](agent/config.yml) — task concurrency/recursion limits,
  `advisor.enabled: true`, model roles.
- [Advisor roster](agent/WATCHDOG.yml) — read-only acceptance-scope auditor
  (main scope, `agent-end`, `read`/`grep`/`glob`).
- Domain definitions: [agents](agent/agents/) and
  [charter skills](agent/skills/) for Product Strategy, Engineering, QA,
  Design, Content, and Marketing.

The repository root is the installer source root, holding the package manifest, changelog, `agent/`, this human-facing README, and `docs/`. The profile-specific planning dossier is in [`docs/README.md`](docs/README.md).
