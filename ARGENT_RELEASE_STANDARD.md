# ARGENT Release Standard

**Standard:** ARC-1.0
**Status:** active
**First applied:** A-01 · ATLAS (`v0.1.0`)

This document defines how Argent releases are named, classified and ordered. It
is a naming and progression layer on top of SemVer, not a replacement for it.

---

## Two numbers, two questions

| Number | Answers | Example |
| --- | --- | --- |
| SemVer | what changed, and is it compatible? | `0.1.0` |
| ARC | which development stage are we in? | `A-01` |

A release carries both. `pip` installs by SemVer. Release notes and the roadmap
speak in ARC. Neither number is derived from the other, and ARC never appears in
package names, imports or `pyproject.toml`.

## Families

| Code | Family | Stage | Scope |
| --- | --- | --- | --- |
| `A` | ATLAS | Foundation | first architecture, core modules, core infrastructure, first usable release |
| `N` | NEXUS | Integration | module communication, integrations, extensible architecture |
| `R` | RESEARCH | Research | analysis features, research workflows, data validation, researcher tooling |
| `S` | SENTINEL | Security | security checks, data integrity, audit mechanisms, secure defaults |
| `V` | VECTOR | Expansion | new modules, performance, user experience, community integration |
| `X` | EXCELSIOR | Next generation | large architectural change, next-generation infrastructure, long-term scale |

Family names are fixed. The list is closed: a new family is a new standard
revision (`ARC-2.0`), not an ad-hoc code.

## Identifier format

```
[CATEGORY]-[RELEASE NUMBER]
```

`A-01` · `A-02` · `A-03` · `N-10` · `N-11` · `R-20` · `R-21` · `S-30` · `V-40` · `X-50`

1. The first letter names the family.
2. The two-digit number is the release identity inside that family.
3. Numbers increase within a family and are never reused.
4. A family changes only when its stage goals are complete — not on a date.
5. The ARC code is a label, not an API: it does not appear in code.

## Progression

`A → N → R → S → V → X` is the default path. Each step is an assessment, not an
automatic promotion.

| Step | Gate |
| --- | --- |
| A → N | the base architecture is complete and stable |
| N → R | the integration surface is mature enough to build analysis on |
| R → S | analysis behaviour is settled; reliability becomes the priority |
| S → V | security requirements are met; the ecosystem can grow |
| V → X | the current architecture has reached its limits |

A family stays open for as many releases as it needs (`A-01`, `A-02`, `A-03`).
Skipping a family requires a written reason in the release notes.

## Release titles

```
ARGENT A-01 | ATLAS
ARGENT N-10 | NEXUS
```

The GitHub release title is `ARGENT <ARC> | <FAMILY>`. The git tag stays SemVer
(`v0.1.0`), because tooling reads tags, not titles.

## Plan, not history

| ARC | SemVer | Name |
| --- | --- | --- |
| A-01 | 0.1.0 | Initial Core |
| A-02 | 0.2.0 | Core Expansion |
| A-03 | 0.3.0 | Architecture Update |
| N-10 | 0.5.0 | Modular Integration |
| N-11 | 0.6.0 | Module Communication |
| R-20 | 0.8.0 | Research Framework |
| R-21 | 0.9.0 | Analysis Expansion |
| S-30 | 1.0.0 | Security Baseline |
| V-40 | 1.5.0 | Ecosystem Expansion |
| X-50 | 2.0.0 | Next Generation |

Only the first row exists today: `A-01` is `v0.1.0`. Everything below it is a
plan and is labelled as such wherever it is shown.

## Release checklist

1. `argent --version`, `pytest` and `ruff` are clean.
2. The benchmark table in the README matches `bench/results.json`.
3. The ARC code is consistent with the stage gates above.
4. Title, tag, wheel and notes are published together.
5. Limits are stated in the notes. A release note that claims more than the
   replay contract proves is a defect.

## Precedence

If a release label and the replay contract disagree, the contract wins. No
version number turns an unverified result into a verified one.
