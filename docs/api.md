# HTTP API

All `/v1` endpoints take and return JSON. If the server has `MEMWELL_API_KEY` set, send
`Authorization: Bearer <key>`. Errors return `{"detail": "..."}` with a 4xx status:
400 bad input, 401 bad key, 404 not found, 409 conflict, 422 schema validation.

A running server also serves interactive OpenAPI docs at `/docs`.

## Memory object

```json
{
  "id": 2,
  "text": "The user is learning Rust and uses Neovim",
  "metadata": {},
  "document_id": "chat-42",
  "chunk_index": 0,
  "created_at": 1797641333.07
}
```

`created_at` is a Unix timestamp in seconds. `chunk_index` counts chunks within one added item.

## Health

`GET /health` (never needs a key)

```json
{"status": "ok", "version": "0.1.0", "embedder": "hash-384"}
```

## Collections

Collection names use letters, digits, `-` and `_`, up to 64 characters.

| Method | Path | Body | Returns |
| --- | --- | --- | --- |
| GET | `/v1/collections` | - | `{"collections": [info, ...]}` |
| POST | `/v1/collections` | `{"name", "description"?}` | `info` (201), 409 if it exists |
| GET | `/v1/collections/{name}` | - | `info` |
| DELETE | `/v1/collections/{name}` | - | `{"deleted": name}` |

`info` is `{"name", "description", "embedder", "dimensions", "count", "created_at"}`.

## Memories

### Add

`POST /v1/collections/{name}/memories[?create=true]`

```json
{
  "items": [
    {"text": "...", "metadata": {"kind": "note"}, "document_id": "doc-1"}
  ],
  "chunk": true
}
```

Up to 1000 items per call. With `chunk: true` (the default) long texts are split into chunks
of `MEMWELL_CHUNK_SIZE` characters; each chunk is stored as its own memory with the item's
metadata and `document_id`. `create=true` creates the collection if missing. Returns
`{"memories": [memory, ...]}` with status 201.

### List

`GET /v1/collections/{name}/memories?limit=50&offset=0&document_id=doc-1`

Returns `{"memories": [...], "total": n}`, ordered by id. `limit` is 1-1000.

### Get, update, delete one

| Method | Path | Body | Returns |
| --- | --- | --- | --- |
| GET | `/v1/collections/{name}/memories/{id}` | - | `memory` |
| PATCH | `/v1/collections/{name}/memories/{id}` | `{"metadata": {...}, "replace": false}` | `memory` |
| DELETE | `/v1/collections/{name}/memories/{id}` | - | `{"deleted": 1}` |

`PATCH` merges the given keys into the existing metadata, or replaces it with `replace: true`.

### Delete many

`POST /v1/collections/{name}/delete`

```json
{"ids": [1, 2], "filter": {"document_id": "doc-1"}}
```

Deletes the union of the listed ids and the memories matching the filter. At least one of them
is required. Returns `{"deleted": n}`.

## Search

`POST /v1/collections/{name}/search`

```json
{"query": "what is the user learning?", "k": 10, "mode": "hybrid", "filter": {"kind": "note"}}
```

| Field | Default | Meaning |
| --- | --- | --- |
| `query` | required | Free text. |
| `k` | `10` | Max results, 1-1000. |
| `mode` | `hybrid` | `vector`, `keyword` or `hybrid`. |
| `filter` | `{}` | Exact match on top-level metadata keys and/or `document_id`, ANDed. |

Returns `{"results": [...], "mode": "hybrid"}`. Each result is a memory plus:

- `score` - the ranking score. For `vector` it is cosine similarity; for `keyword` it is the
  negated BM25 rank (higher is better); for `hybrid` it is the reciprocal-rank-fusion score.
- `scores` - the parts that contributed, e.g. `{"vector": 0.58, "keyword": 1.8e-06}`.
