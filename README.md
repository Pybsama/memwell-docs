# memwell-docs

[![Docs](https://github.com/Skelf-Research/memwell-docs/actions/workflows/pages.yml/badge.svg)](https://github.com/Skelf-Research/memwell-docs/actions/workflows/pages.yml) [![License](https://img.shields.io/github/license/Skelf-Research/memwell-docs)](LICENSE)

Source for the [memwell](https://github.com/Skelf-Research/memwell) documentation site,
published at <https://skelf-research.github.io/memwell-docs/>.

Built with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) and deployed to
GitHub Pages by the `Docs` workflow on every push to `main`.

## Local preview

```bash
uv run mkdocs serve      # http://127.0.0.1:8000
uv run mkdocs build --strict
```

Corrections are welcome: edit the Markdown under `docs/` and open a pull request. If a page
disagrees with the code in memwell or memwell-python, the code is right and the page is a bug.

Text is MIT licensed; see [LICENSE](LICENSE).

## Releasing

1. Move the `[Unreleased]` entries in `CHANGELOG.md` under a new `## [X.Y.Z] - YYYY-MM-DD` heading and set the same version in `pyproject.toml`.
2. Commit, then tag and push the tag: `git tag vX.Y.Z && git push origin vX.Y.Z`.
3. The Release workflow creates the GitHub Release with that changelog section as its notes. It fails if the section is missing.
