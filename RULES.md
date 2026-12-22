# Conventions of the research works

What a research work of [oresearchlab](https://github.com/oresearchlab) promises its readers, version after version: how it is versioned, what each stage guarantees, how its review and its use of AI are stated, how it is published. They apply to every work of the organisation (article, book, lecture notes published as research), for the author and for agents.

How to work in a repository (language, branches, commits, pull requests, licenses, shared pieces) is not here: it is in the shared rules, [agent-rules](https://github.com/ocots/agent-rules), which every work follows too. These conventions cite them instead of restating them.

Every rule has a stable identifier (`VER2`, `STA1`): cite it rather than copy it.

---

## Openness (`OPEN`)

- **OPEN1. An open project, not a frozen article.** A work follows the shared rules on [open documents](https://github.com/ocots/agent-rules/blob/main/open-documents.md): what it says of its checks (`OPN`), its formal proofs (`FRM`), how a reader reproduces it (`RPR`), how they contribute (`CTB`).
- **OPEN2. An article in a journal is one version of the work.** It names the version it comes from, and that version links to it. The work goes on after it.

## Repositories (`REPO`)

- **REPO1. Two repositories.** A work has a private repository `<name>.dev`, where it is written (the single source and its tools), and a public one `<name>`, its showcase. The public repository receives only what the publication tool puts there, by pull request: nothing is written in it by hand.
- **REPO2. What is public.** The public repository holds what a reader needs to read, check and reproduce the work: a README, the page `REPRODUCE.md` and its script (`RPR1`, `RPR2`), the PDF, the site and the slides, the code, the data and the formal proofs. The sources of the text, the views and the tools stay in `.dev`: the text is whole in the PDF and on the site (`OPN5`).
- **REPO3. These conventions are pinned.** A work includes this repository as the submodule `conventions/`, pinned on a tag, as every shared piece (agent-rules, *Principles*).

## Versions (`VER`)

- **VER1. One version.** A single number `X.Y.Z` for the whole work: PDF, site, slides, code, data, formal proofs. The tag `vX.Y.Z` is put on both repositories.
- **VER2. Every version is self-contained and consistent.** It builds from its tag with every check passing; every reference resolves; the published sections read as a whole without the others. What is unfinished stays in sections marked as drafts, which the public edition leaves out.
- **VER3. The public API.** The API of a work is the numbering of its objects (theorems, sections, figures, equations) and the meaning of its statements. Links between pages and between works use labels, never numbers.
- **VER4. Numbers in `0.x`.** Minor when published content is added or the numbering changes; patch otherwise.
- **VER5. Numbers from `1.0.0`.** Major when a number changes, an object disappears or a statement changes meaning; minor for an addition that renumbers nothing; patch otherwise.
- **VER6. The author releases.** Tools may propose the next number (by comparing labels, numbers and statements with the previous version); the author decides whether a statement changed meaning, chooses the number and tags. An agent never tags nor publishes.

## Stages (`STG`)

The stage of a build is computed from its version; [`stages.toml`](stages.toml) gives its name and the sentence that states it.

- **STG1. Three stages.**
  - *Development*: a build that is not made from a version tag. Never published.
  - *Working version*: a version `0.x.y`.
  - *Reviewed version*: a version `1.0.0` or later.
- **STG2. A working version** satisfies VER2, but its published sections may be only partly reviewed by the author (REV) and may carry `TODO` marks, which are shown to the reader, not hidden.
- **STG3. Version `1.0.0`** requires every published section to be reviewed by the author (REV1), no `TODO` in published content, and the statement on AI (AI1). It is deposited on HAL (PUB2).

## Review (`REV`)

- **REV1. Recorded per section.** The author's review is recorded per section, with the date and what was reviewed (a fingerprint of the content). A section changed since its review is no longer reviewed: the status is computed, never kept by hand.
- **REV2. Only the author reviews.** Only the author marks a section as reviewed. An agent may prepare a review (a list of points, a diff since the last one); it never records one.
- **REV3. The review is about the text.** It does not cover the formal statements (Lean) linked to a section, unless the record says so: whether they say the same as the text is checked by other means (`FRM2`), and any reader can take part.

## Status (`STA`)

- **STA1. A work declares the conventions it follows.** Once, in its metadata: `conventions = "X.Y.Z"`, the version of these conventions; the submodule `conventions/` is pinned on the tag `vX.Y.Z`. A check verifies that they agree; a version cannot be released when they do not.
- **STA2. The status is stated once, and generated.** The build writes it from the version of the work, the version of these conventions and [`stages.toml`](stages.toml): on the home page of the site, on the title page of the PDF, and in the README of the public repository. It names the stage, the version, and links to these rules at the version followed. No disclaimer is written or copied by hand.

## Use of AI (`AI`)

- **AI1. A generated statement.** Every released version states how AI was used, generated from a single file of the work: either no AI was used, or what AI did (writing, proofs, formal proofs, code, experiments, figures…) and what the author did (ideas, structure, choices…), with the roles of the [CRediT](https://credit.niso.org/) taxonomy, and the review status (REV). It appears in the PDF, on the site and in the README; it is never written by hand.
- **AI2. AI is not an author.** An agent appears in the statement on AI, never among the authors.

## Publication (`PUB`)

- **PUB1. A versioned site.** The site keeps every released version at `/vX.Y.Z/`, plus `/latest/`, with a selector of versions in its bar.
- **PUB2. Identifiers.** A working version has no DOI: its tag and its versioned site identify it. From `1.0.0`, every version gets a Zenodo DOI (the concept DOI and the version DOI are printed in the PDF), and the PDF is deposited on HAL at `1.0.0` and at every major version.
- **PUB3. Metadata written once.** Title, authors, ORCID, affiliations, keywords and abstract are written once in the work; they feed the PDF, the site, the README, `CITATION.cff`, Zenodo and HAL.
- **PUB4. Licenses.** As in agent-rules (*Licenses*): the content under CC BY 4.0, the code and the data under MIT; the README of the public repository says which part is under which.

---

## Versions of these conventions

[SemVer](https://semver.org/), as every shared piece (agent-rules, *Versions of a shared piece*), read from the side of a work: **major** when a work must change to keep following them (a rule removed, or changed in meaning); **minor** when a rule or a stage is added, or the sentence of a stage changes; **patch** for wording. A work moves its pin in a commit of its own, after checking that it follows the new version.
