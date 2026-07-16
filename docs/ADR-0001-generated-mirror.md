# ADR 0001 — This repository is a generated mirror

**Status:** accepted · 2026-07-16
**Deciders:** Frank Bültge (based on the repository audit in
`research-ecology/docs/REPOSITORY-SEMANTIC-ALIGNMENT.md` §4 and its recommendation;
executed per the same-day implementation handoff)

## Context

This repository has described itself in three ways at once: as a one-way export, as the
auditable source of the site's measurement method, and — implicitly, through sentences like
"committed daily records are never edited" — as a place where the archive itself lives. The
2026-07-16 audit established the facts: this repo has **no workflows of its own**, holds
**no daily archive JSONs**, is synced **manually and irregularly** from the website
repository, and exists so outside readers can inspect the method without wading through the
site repo. Two identity options were on the table: a sovereign instrument/data repository
(source of truth for data, versions and corrections) or a generated mirror.

## Decision

**This repository is a generated mirror** — a one-way, manually triggered export of the
`pipelines/` directory of the public website repository,
[frankbueltge/frankbueltge.de](https://github.com/frankbueltge/frankbueltge.de).

- **Source of truth:** always `pipelines/` in the site repository. Between exports this
  mirror can lag, and says so in its README, which names the last export (commit + date).
- **Sync direction:** site repo → here. Never the reverse. Nothing in the site's build or
  the nightly pipelines reads from this repository.
- **Correction authority:** none here. The daily archive JSONs live in the site repository
  and are never edited after commit; a correction is a new, dated rendering in the site's
  presentation layer (the register rendering is versioned) — a traceable supersession,
  never a silent overwrite. This mirror carries method, not record, and inherits
  corrections only through the next export.
- **Not decided now (offered as a future option in the audit):** a scheduled workflow in the
  site repository that re-exports `pipelines/` here on a cadence — "manually synced" would
  become "automatically synced, still one-way." To be adopted only if the manual cadence
  becomes a real problem.

## Consequences

Readers get one honest sentence instead of three conflicting ones: *the method is auditable
here; the record and its corrections live in the site repository.* Turning this repo into a
sovereign data repository would require the site's pipelines to read from here — a real
architecture change nothing currently asks for; if that ever changes, it needs a new ADR,
not a README edit.
