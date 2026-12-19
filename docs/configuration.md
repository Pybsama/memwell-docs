# Configuration

The server reads environment variables. Copy `.env.example` to `.env` in the memwell
checkout to set them for `docker compose`, or export them before `memwell serve`.
`memwell serve` also accepts `--host`, `--port` and `--data-dir`.

| Variable | Default | Meaning |
| --- | --- | --- |
| `MEMWELL_DATA_DIR` | `./data` | Where collections are stored. |
| `MEMWELL_API_KEY` | unset | If set, `/v1/*` requires `Authorization: Bearer <key>`. |
| `MEMWELL_EMBEDDER` | `hash` | `hash` or `openai` (any OpenAI-compatible API). |
| `MEMWELL_HASH_DIMENSIONS` | `384` | Vector size for the hash embedder. |
| `MEMWELL_EMBED_BASE_URL` | `https://api.openai.com/v1` | Base URL of the embeddings API. |
| `MEMWELL_EMBED_MODEL` | `text-embedding-3-small` | Embedding model name. |
| `MEMWELL_EMBED_API_KEY` | value of `OPENAI_API_KEY` | Key for the embeddings API, if needed. |
| `MEMWELL_CHUNK_SIZE` | `1000` | Max characters per chunk. |
| `MEMWELL_CHUNK_OVERLAP` | `100` | Characters shared between neighbouring chunks. |
| `MEMWELL_HOST` | `127.0.0.1` | Bind address. Docker sets `0.0.0.0`. |
| `MEMWELL_PORT` | `8000` | Port. With Docker Compose, set `MEMWELL_PUBLISH_PORT` to change the host port. |

## Security

With no `MEMWELL_API_KEY`, anyone who can reach the port can read and change all data. The
server binds to `127.0.0.1` by default. Before exposing it to a network, set an API key and
put it behind a TLS-terminating proxy.

## Client settings

| Setting | Argument | Environment variable | Default |
| --- | --- | --- | --- |
| Server URL | `base_url` | `MEMWELL_URL` | `http://127.0.0.1:8000` |
| API key | `api_key` | `MEMWELL_API_KEY` | none |
| Timeout (seconds) | `timeout` | - | `30` |
