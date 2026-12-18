# Changelog

One section per version, the most recent first. The section "Unreleased" collects the changes of the pull requests; it becomes `## vX.Y.Z — YYYY-MM-DD` in the pull request that releases the version, and merging that pull request tags it.

---

## v0.1.0 — 2026-12-18

### Added

- `RULES.md`: repositories (`REPO`), versions (`VER`), stages (`STG`), review (`REV`), status (`STA`), use of AI (`AI`), publication (`PUB`), and the versions of these conventions. Extracted from `docs/design.md` of `oresearchlab/adjoint-method-unconstrained.dev` (sections 8, 9 and 11), with the decisions of 2026-12-18: every version self-contained, `TODO` marks shown in working versions, the status stated once and generated, no DOI before `1.0.0`.
- `stages.toml`: the three stages (development, working, reviewed), their label and sentence, and the link to the rules, for the builds of the works.
- Release workflow: merging the pull request that turns "Unreleased" into a version tags it and creates its GitHub release.
