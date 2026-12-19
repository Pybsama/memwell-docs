# memwell-docs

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
