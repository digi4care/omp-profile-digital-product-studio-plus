# Changelog

All notable changes to the `digital-product-studio-plus` profile package are
documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this package
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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
