# Quick start

## 1. Run the server

With [uv](https://docs.astral.sh/uv/):

```bash
git clone https://github.com/Skelf-Research/memwell
cd memwell
uv run memwell serve        # http://127.0.0.1:8000, data in ./data
```

Or with Docker Compose:

```bash
git clone https://github.com/Skelf-Research/memwell
cd memwell
docker compose up -d        # http://localhost:8000, data in a named volume
```

Check it is up:

```bash
curl -s localhost:8000/health
# {"status":"ok","version":"0.1.0","embedder":"hash-384"}
```

## 2. Store and search memories with curl

```bash
curl -s -X POST localhost:8000/v1/collections \
  -H 'content-type: application/json' -d '{"name": "assistant"}'

curl -s -X POST localhost:8000/v1/collections/assistant/memories \
  -H 'content-type: application/json' -d '{
    "items": [
      {"text": "The user prefers short answers", "metadata": {"kind": "preference"}},
      {"text": "The user is learning Rust and uses Neovim", "document_id": "chat-42"}
    ]}'

curl -s -X POST localhost:8000/v1/collections/assistant/search \
  -H 'content-type: application/json' -d '{"query": "what is the user learning?", "k": 1}'
```

The search returns the Rust/Neovim memory with its scores.

## 3. Or use the Python client

```bash
uv add "memwell-client @ git+https://github.com/Skelf-Research/memwell-python"
```

```python
from memwell_client import MemwellClient

with MemwellClient() as mw:          # $MEMWELL_URL or http://127.0.0.1:8000
    mw.add("assistant", "Meeting with Sam moved to Friday", create=True)
    for hit in mw.search("assistant", "when is the meeting with Sam?", k=3):
        print(hit["score"], hit["text"])
```

## 4. Use a real embedding model

The default hash embedder matches shared words, not meaning. For semantic search, use an
OpenAI-compatible embeddings API. With a local [Ollama](https://ollama.com):

```bash
ollama pull nomic-embed-text
MEMWELL_EMBEDDER=openai \
MEMWELL_EMBED_BASE_URL=http://localhost:11434/v1 \
MEMWELL_EMBED_MODEL=nomic-embed-text \
uv run memwell serve
```

A collection records the embedder that built it; use a new collection after switching.
