# Changelog

All notable changes to the `digital-product-studio-plus` profile package are
documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this package
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.1.1] - 2026-12-03

### Added

- Added the installer authoring-kit schema aid for the OMP overlay:
  `agent/profile-config.schema.json` is copied verbatim from the kit's
  example package, and `agent/config.yml` now starts with the YAML Language
  Server modeline `# yaml-language-server: $schema=./profile-config.schema.json`
  so editors can validate the overlay against the kit's narrow schema. The
  schema is a kit-owned editor aid for the `extensions` property only, not a
  complete OMP `config.yml` schema. Added the matching `extensions: []`
  declaration to `agent/config.yml` per the kit convention for profiles that
  ship no extensions. Updated the root `README.md` `**Package version:**`
  display from 2.1.0 to 2.1.1 to match the manifest. No behavioral or
  contract change.

## [2.0.9] - 2026-11-30

### Added

- Added [`docs/TRACKER.md`](docs/TRACKER.md), a profile-specific policy that
  makes GitHub Issues on the profile repository the durable, shared tracker
  for execution work handed off from local Beads. Local Beads under
  `.beads/` stays a per-workstation scratch store: the `.beads/` Git
  exclusion is preserved, and Beads data is never committed or synced
  without explicit authorization. Version-controlled requirements and
  decisions remain canonical and are referenced from issues by stable ID.
  Documentation-only clarification; no behavioral or contract change.

## [2.0.8] - 2026-11-30

### Changed

- Replaced the old profile-specific planning dossier documents in `docs/`
  with local reference copies of the installer's
  [`PROFILE-PACKAGE-SPEC.md`](https://github.com/digi4care/omp-profile-installer/blob/main/omp-profile-example/docs/PROFILE-PACKAGE-SPEC.md)
  and
  [`PROFILE-README-TEMPLATE.md`](https://github.com/digi4care/omp-profile-installer/blob/main/omp-profile-example/docs/PROFILE-README-TEMPLATE.md),
  and updated the root `README.md` to link to those local copies.
  Documentation-only clarification; no behavioral or contract change.

## [2.0.7] - 2026-11-30

### Changed

- Updated the root `README.md` to link directly to the installer's
  canonical
  [`PROFILE-PACKAGE-SPEC.md`](https://github.com/digi4care/omp-profile-installer/blob/main/omp-profile-example/docs/PROFILE-PACKAGE-SPEC.md)
  and
  [`PROFILE-README-TEMPLATE.md`](https://github.com/digi4care/omp-profile-installer/blob/main/omp-profile-example/docs/PROFILE-README-TEMPLATE.md)
  instead of duplicating their content, and corrected the displayed README
  version, which was stale at 2.0.5, to the current package version.
  Documentation-only clarification; no behavioral or contract change.

## [2.0.6] - 2026-11-30

### Changed

- Cleaned the planning dossier documentation: removed obsolete
  planning-history details and stale path references that no longer reflect
  the repository, while retaining the current planning guidance. No
  behavioral or contract change.

## [2.0.5] - 2026-11-30

### Changed

- Added a separate `## For AI agents` section to the root `README.md` with
  the CLI-operational guidance required by the installer
  `PROFILE-README-TEMPLATE.md` (§For AI agents), complementing the existing
  profile-rules guidance for coding agents: install `omp-profile` using the
  installer instructions; follow the README `## Installation`/`## Updating`
  sections; use the user-specified source (`--source`) and target profile
  (`--target-profile`) instead of assuming defaults; discover the correct
  existing install ID with `omp-profile profiles list` and ask the user when
  it is unclear; preview installs with `--dry-run`; and install or update
  only when the user explicitly requests it. Documentation-only
  clarification; no behavioral or contract change.

## [2.0.4] - 2026-11-30

### Changed

- Expanded the root `README.md` coding-agent guidance into actionable
  directions grounded in the profile's own source rules: `agent/RULES.md`
  (routing by domain, user-approved brief/baseline as the single source of
  truth, proportional planning depth, main-session cross-domain coordination,
  bounded leaf workers with `maxRecursionDepth: 2` from `agent/config.yml`,
  material scope-change approval, pausing when the baseline is unclear, and
  the read-only advisor boundary) plus the role-specific duties defined in
  `agent/agents/*.md` and `agent/skills/*/SKILL.md`. Documentation-only
  clarification; no behavioral or contract change.

## [2.0.3] - 2026-11-30

### Changed

- Updated the root `README.md` per the latest installer README template:
  added a concise coding-agent orientation noting the README helps coding
  agents orient to the profile's roles, boundaries, and source-of-truth
  files, and removed the sibling-profile comparison claims that are not
  verifiable from this profile's own source files. Documentation-only
  clarification; no behavioral or contract change.

## [2.0.2] - 2026-11-30

### Changed

- Clarified the root `README.md` `## Updating` section: `status` reports
  source freshness, not a package-version increase, and the source
  `config.yml` version must be checked; `--version` is described as an exact
  version assertion with no downgrade, applying to the existing install only.
- Clarified the root `README.md` installation section: `PROFILE_SOURCE` may
  be `github:OWNER/REPO` in addition to `.`. Documentation-only clarification
  only; no behavioral or contract change.

## [2.0.1] - 2026-11-30

### Changed

- Updated the root `README.md` to the current installer README template and
  instructions from
  [`PROFILE-README-TEMPLATE.md`](https://github.com/digi4care/omp-profile-installer/blob/main/omp-profile-example/docs/PROFILE-README-TEMPLATE.md)
  and
  [`PROFILE-PACKAGE-SPEC.md`](https://github.com/digi4care/omp-profile-installer/blob/main/omp-profile-example/docs/PROFILE-PACKAGE-SPEC.md):
  `## Intended use` heading, installation commands using the
  `PROFILE_SLUG`/`PROFILE_SOURCE`/`OMP_PROFILE` environment variables, an
  `## Updating` section, and dedicated `## Docs` guidance. Documentation-only
  clarification only; no behavioral or contract change.

## [2.0.0] - 2026-11-30

### Changed

- **BREAKING:** migrated to the v0.4 standalone package source contract.
  The repository root is now the installer source root, holding `config.yml`,
  this `CHANGELOG.md`, and `agent/` directly; the previous `profile/`
  subdirectory layout is removed. Install from the repository root with
  `--source .` or from GitHub with
  `--source github:digi4care/omp-profile-digital-product-studio-plus`; only
  `agent/` is installed.
- Package overlay payload contents under `agent/` are unchanged.

## [1.0.1] - 2026-11-25

### Fixed

- Hardened the Engineering/QA test boundary: Engineering never authors or
  executes tests, with builds and linters allowed only when the assignment
  explicitly assigns them.
- Restricted QA to narrow, focused tests — full suites, builds, linters, and
  formatters are forbidden — and narrowed the 15-minute pre-approval limit
  to focused commands.
- Worker briefs in the content, design, and marketing charters now instruct
  spawned workers to read their own charter skill, since charter skills are
  not inherited.
