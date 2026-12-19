# memwell

memwell is a small, self-hosted memory store for AI agents. You send it text (facts, chat
turns, notes, document chunks) and later search it by meaning, by keyword, or both. It runs
as one process with an HTTP API and keeps everything on local disk.

- **Vector search** with USearch (HNSW, cosine similarity).
- **Keyword search** with SQLite FTS5 (BM25).
- **Hybrid search** that merges both with reciprocal rank fusion.
- **Metadata** on every memory, with exact-match filters.
- **Chunking** of long texts, grouped by `document_id`.
- **Embeddings** from a built-in hash embedder (no model, no network) or any
  OpenAI-compatible API (OpenAI, Ollama, vLLM, LM Studio, ...).

| Repository | What it is |
| --- | --- |
| [memwell](https://github.com/Skelf-Research/memwell) | Server and Python library |
| [memwell-python](https://github.com/Skelf-Research/memwell-python) | Python client (sync and async) |
| [memwell-docs](https://github.com/Skelf-Research/memwell-docs) | This site |

!!! note "Status"
    memwell is at version 0.1. The API may change before 1.0. Packages are not on PyPI yet;
    install from GitHub.

Start with the [quick start](quickstart.md).
