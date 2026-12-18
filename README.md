# conventions

The conventions of the research works of [oresearchlab](https://github.com/oresearchlab): what a work promises its readers, version after version. They are in [`RULES.md`](RULES.md); the stages and the sentences that state them are in [`stages.toml`](stages.toml), read by the build of each work.

| Repository | Question it answers |
| --- | --- |
| [agent-rules](https://github.com/ocots/agent-rules) | how do we work in any repository: language, branches, pull requests, licenses, shared pieces? |
| `conventions` (here) | what does a version of a research work promise: versions, stages, review, statement on AI, publication? |
| [latex-template](https://github.com/ocots/latex-template), [design-tokens](https://github.com/ocots/design-tokens) | how is it composed and styled? |

## In a work

As a submodule pinned on a tag (REPO3):

```bash
git submodule add https://github.com/oresearchlab/conventions conventions
git -C conventions checkout vX.Y.Z
```

Then the work declares, once, the version it follows (STA1), in its metadata:

```toml
conventions = "X.Y.Z"
```

Its build checks that the declaration and the pinned tag agree, and states the status of every build (STA2), for instance:

> **Working version 0.2.0** · follows the [oresearchlab conventions v0.1.0](RULES.md) · Self-contained and consistent, but only partly reviewed by the author: statements, proofs and references may still contain errors.

The `AGENTS.md` of the work points to these rules next to the shared ones:

```markdown
The shared rules are in `rules/RULES.md` (agent-rules) and the conventions of research works in `conventions/RULES.md`: read both first.
```

## Versions

SemVer, read from the side of a work: see the end of [`RULES.md`](RULES.md). The changes are in [`CHANGELOG.md`](CHANGELOG.md); merging the pull request that turns its section "Unreleased" into `## vX.Y.Z — YYYY-MM-DD` tags the version and creates its GitHub release, with that section as notes.

## License

[MIT](LICENSE).
