# Durable issue tracking and handoff

This document defines how execution issues are tracked durably for this
profile repository while keeping the local Beads database out of Git.
It resolves issue `dpsp-durable-beads-handoff-xuw`.

## Mechanism

**GitHub Issues on this repository is the durable, shared tracker.** Local
Beads (`br`, data under `.beads/`) is a per-workstation scratch store for
in-flight execution work only; nothing in `.beads/` is canonical or shared.

Rationale:

- The repository is hosted on GitHub and already works PR-based, so GitHub
  Issues needs no new service, account, or tooling.
- The root `.gitignore` excludes `.beads/`; Beads state therefore can never
  travel with the repository, which makes a Git-adjacent but off-Git store
  unsuitable as the durable record.
- Beads' own sync/export (`br sync`, `issues.jsonl`) is deliberately unused:
  syncing or committing Beads data is out of bounds without explicit
  authorization.

## Handoff workflow

1. Create and work issues locally in Beads as usual. Treat them as
   ephemeral session state.
2. When an issue must be shared, persisted beyond the local machine, or
   drive version-controlled work, file a GitHub Issue on
   [`digi4care/omp-profile-digital-product-studio-plus`](https://github.com/digi4care/omp-profile-digital-product-studio-plus/issues).
   From that point the GitHub issue is the canonical execution record.
3. Reference stable IDs from version-controlled documents in the issue body:
   requirement, decision, and story IDs live in tracked docs (`docs/`,
   `agent/RULES.md`, or the project's approved baseline records) and are
   cited as `ID @ path`. The GitHub issue references those IDs; the
   version-controlled documents remain canonical and are never amended from
   tracker content. A local Beads ID may be noted for provenance, but it is
   never the durable reference.
4. Close the loop in both places: reference the issue from commits/PRs
   (`Closes #N`), then close the GitHub issue and the local Beads issue
   independently. There is no automated synchronization between them.

## Guardrails

- The `.beads/` entry in the root `.gitignore` stays; never commit or push
  `.beads/`, `issues.jsonl`, or any Beads export.
- Do not run `br sync` or otherwise publish Beads state without explicit
  user authorization.
- The acceptance-scope advisor remains read-only regardless of tracker
  content: tracker issues never approve work, decide scope, or amend the
  approved baseline.
