# Digital Product Studio Plus Profile

**Package version:** 2.0.9

Planning-focused variant of the six-domain digital product studio for OMP,
with traceable requirements-to-architecture-to-delivery planning and a
read-only OMP acceptance-scope advisor (per `config.yml`).

## Intended use

For product owners and teams that need planning depth scaled to scope,
uncertainty, impact, and reversibility. It supports traceable work from
requirements through architecture to verification, with a read-only advisor
that reports acceptance-scope gaps.

## Roles

- **Product owner or sponsor** — approves the product brief and material
  scope decisions (`agent/RULES.md`).
- **Product & Strategy** — clarifies new or materially unclear product
  direction and prepares the decision brief (`agent/agents/product-strategy.md`).
- **Engineering** — owns approved implementation and technical architecture
  (`agent/agents/engineering.md`).
- **Quality / QA** — maps acceptance criteria to verification and runs focused
  tests when appropriate (`agent/agents/qa.md`).
- **Design** — develops user flows, information architecture, interactions,
  and visual direction (`agent/agents/design.md`).
- **Content** — writes and edits user-facing documentation and copy
  (`agent/agents/content.md`).
- **Marketing** — owns market/customer research, positioning, channels, and
  campaign measurement (`agent/agents/marketing.md`).

## Guidance for coding agents

`agent/RULES.md` and the assigned role definition in `agent/agents/` and
charter in `agent/skills/` are normative. Use the approved scope and
non-goals as the baseline; if intent or the baseline is unclear, pause the
affected work and ask the user to clarify. Do not infer intent from work
already delivered.

Follow `agent/RULES.md` for domain routing, main-session coordination across
domains, and explicit user approval of material scope changes. Delegate only
bounded, independent slices, and respect `task.maxRecursionDepth: 2` in
`agent/config.yml`. The acceptance-scope advisor is read-only: it reports gaps
but cannot approve work or change scope. QA owns verification; Engineering
does not author or run tests.

## Routing and coordination

The main session routes work to the six domain leads above. New or materially
unclear product ideas go to Product & Strategy first; other work goes to the
matching domain. Cross-domain decomposition and integration stay with the
main session. Work is bounded to main → domain lead → leaf worker
(`task.maxRecursionDepth: 2` in `agent/config.yml`); independent slices are
delegated together with disjoint file ownership (`agent/RULES.md`).

Planning depth scales with scope, uncertainty, impact, and reversibility:
small changes get a compact record, while medium and large/high-risk work get
more complete planning and traceability. The profile does not require the full
document set for every task (`agent/RULES.md`).

## Approval boundaries

The user approves the product brief before downstream work. Once approved,
work inside that baseline proceeds without per-document or per-slice approval.
Material user-owned or out-of-scope decisions, including scope changes, go
back to the user for explicit approval. If the baseline or intent is unclear,
the affected work pauses until clarified. The read-only acceptance-scope
advisor reports gaps; it does not approve work, decide scope, or amend the
baseline (`agent/RULES.md`, `agent/WATCHDOG.yml`).

## Installation

Requires the [`omp-profile` CLI](https://github.com/digi4care/omp-profile-installer)
— see the installer repository for CLI installation instructions. Set
`PROFILE_SOURCE` to `.` when running from the repository root, or to
`github:OWNER/REPO` for a GitHub source. Only `agent/` is installed. Its
`agent/config.yml` is an OMP configuration overlay, not a replacement for the
user's full configuration.

```sh
PROFILE_SLUG=digital-product-studio-plus
PROFILE_SOURCE=.
OMP_PROFILE=digital-product-studio-plus

# Preview the planned changes first
omp-profile install --profile "$PROFILE_SLUG" \
  --source "$PROFILE_SOURCE" \
  --target-profile "$OMP_PROFILE" --dry-run

# Install for real
omp-profile install --profile "$PROFILE_SLUG" \
  --source "$PROFILE_SOURCE" \
  --target-profile "$OMP_PROFILE"
```

## Updating

After publishing to the recorded profile source, check source freshness:
`status` reports whether the source is fresh, not whether its package version
is higher. Verify the package version in the source's `config.yml`.

```sh
omp-profile status --install-id <install-id>
omp-profile update --install-id <install-id> --version <exact-version>
```

The update uses the source recorded for the existing installation by default.
`--version` asserts the exact package version to install; updates refuse older
versions and apply only to an existing installation.

## For AI agents

Install the `omp-profile` CLI using the
[installer instructions](https://github.com/digi4care/omp-profile-installer),
then follow this README's [Installation](#installation) and
[Updating](#updating) instructions. Use the source and target profile
specified by the user. For updates, identify the existing install ID with
`omp-profile profiles list`; ask the user if it is unclear which installation
to update. Preview installs with `--dry-run`. Install or update only when the
user requests it.

## Versioning

This profile follows [Semantic Versioning](https://semver.org): every change
to its payload or metadata bumps `version` in [`config.yml`](config.yml) and is
recorded in the one [`CHANGELOG.md`](CHANGELOG.md) beside the manifest. These
versions are independent of the `omp-profile` CLI's own releases. Use
`omp-profile update --install-id <install-id> --version X.Y.Z` to assert the
exact version an update installs.

## Limits

- Spawning is bounded to main → domain lead → leaf worker
  (`task.maxRecursionDepth: 2` in `agent/config.yml`).
- Live `/advisor status` was verified in the active profile on 2026-11-30;
  this does not verify another machine's provider/model setup. Confirm advisor
  status in your own profile after install.
- Model routes in `agent/config.yml` are machine-specific; adjust them when
  applying the overlay on another machine.
- Worktree isolation applies only when an assignment explicitly requests it
  (`agent/config.yml`).

## Non-goals

- The profile does not choose product direction, set the roadmap, or approve
  execution on the user's behalf (`agent/RULES.md`).
- The advisor does not approve work, decide scope, or amend the approved
  baseline; it reports acceptance-scope gaps only (`agent/RULES.md`,
  `agent/WATCHDOG.yml`).

## Source of truth

| File | Contents |
|---|---|
| [`config.yml`](config.yml) | Package manifest: `name`, `version`, `description`, `installable: true` |
| [`CHANGELOG.md`](CHANGELOG.md) | Package version history; one dated entry per `version` bump |
| [`agent/RULES.md`](agent/RULES.md) | Top-level orchestration policy |
| [`agent/config.yml`](agent/config.yml) | Task and model-role overlay installed into the target profile |
| [`agent/WATCHDOG.yml`](agent/WATCHDOG.yml) | Acceptance-scope advisor configuration |
| [`agent/agents/`](agent/agents/) | Six domain agent definitions |
| [`agent/skills/`](agent/skills/) | Domain charter skills |
| [`docs/TRACKER.md`](docs/TRACKER.md) | Durable issue tracking and handoff policy (GitHub Issues canonical; `.beads/` local-only) |

## Docs

These are local reference copies of the installer-maintained examples; the
installer repository is canonical. They are tracked documentation and are not
installed — only `agent/` is.

- [Package specification](docs/PROFILE-PACKAGE-SPEC.md) — local reference copy
  of the [canonical specification](https://github.com/digi4care/omp-profile-installer/blob/main/omp-profile-example/docs/PROFILE-PACKAGE-SPEC.md).
- [README template](docs/PROFILE-README-TEMPLATE.md) — local reference copy
  of the [canonical template](https://github.com/digi4care/omp-profile-installer/blob/main/omp-profile-example/docs/PROFILE-README-TEMPLATE.md).
- [Durable issue tracking and handoff](docs/TRACKER.md) — profile-specific
  policy: GitHub Issues is the durable tracker; local Beads under `.beads/`
  stays scratch-only and out of Git.
