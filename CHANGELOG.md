# Changelog

One section per version, the most recent first. The section "Unreleased" collects the changes of the pull requests; it becomes `## vX.Y.Z — YYYY-MM-DD` in the pull request that releases the version, and merging that pull request tags it.

---

## v0.2.0 — 2026-12-22

### Added

- `OPEN1`, `OPEN2`: a work is an open and reproducible project that evolves; it follows the shared rules on open documents of agent-rules, and an article in a journal is one of its versions.
- `REV3`: the author's review is about the text, not about the formal statements, unless it says so.

### Changed

- `REPO2`: the public repository also holds `REPRODUCE.md` and its script.

---

## v0.1.0 — 2026-12-18

### Added

- `RULES.md`: repositories (`REPO`), versions (`VER`), stages (`STG`), review (`REV`), status (`STA`), use of AI (`AI`), publication (`PUB`), and the versions of these conventions. Extracted from `docs/design.md` of `oresearchlab/adjoint-method-unconstrained.dev` (sections 8, 9 and 11), with the decisions of 2026-12-18: every version self-contained, `TODO` marks shown in working versions, the status stated once and generated, no DOI before `1.0.0`.
- `stages.toml`: the three stages (development, working, reviewed), their label and sentence, and the link to the rules, for the builds of the works.
- Release workflow: merging the pull request that turns "Unreleased" into a version tags it and creates its GitHub release.
