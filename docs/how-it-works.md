# How it works

## Storage layout

Each collection is a directory under `MEMWELL_DATA_DIR/collections/<name>/`:

| File | Contents |
| --- | --- |
| `collection.json` | Name, description, embedder name, vector size. |
| `memories.db` | SQLite (WAL mode): text, metadata JSON, document id, chunk index, plus an FTS5 index over the text. |
| `vectors.usearch` | USearch HNSW index (cosine), keyed by the SQLite row id. |

Back up a collection by copying its directory while the server is stopped.

## Adding

1. Each item's text is split into chunks of up to `MEMWELL_CHUNK_SIZE` characters, preferring
   paragraph, line and sentence breaks, with `MEMWELL_CHUNK_OVERLAP` characters of overlap.
2. All chunks are embedded in one batch.
3. Rows are inserted into SQLite (triggers keep FTS5 in sync), vectors are added to USearch
   under the same ids, and the index file is saved. If anything fails the SQLite transaction
   is rolled back and the vectors are removed.

## Searching

- **vector**: embed the query, take the nearest neighbours from USearch, report
  `1 - cosine distance`.
- **keyword**: drop common stopwords, OR the remaining words in an FTS5 `MATCH`, rank by BM25.
- **hybrid**: run both for `2k` candidates and order the union by reciprocal rank fusion,
  `sum(1 / (60 + rank))`.

Filters are applied in SQL for keyword search. For vector search memwell fetches `10k`
neighbours and filters them, so a very selective filter can return fewer than `k` results.

## Embedders

- `hash`: words and adjacent word pairs (minus stopwords) are hashed into a fixed-size signed
  vector and L2-normalised. It is deterministic and needs nothing installed, which makes it
  good for tests and demos. It does not know that "editor" and "Neovim" are related.
- `openai`: `POST {MEMWELL_EMBED_BASE_URL}/embeddings` with `{"model", "input"}`, in batches
  of 64. The vector size is detected from the first response.

## Limits

- One server process per data directory; writes to a collection are serialised.
- The vector index is written to disk after every add or delete, which suits interactive agent
  workloads more than bulk loading millions of vectors.
