# Python client

[memwell-python](https://github.com/Skelf-Research/memwell-python) provides `MemwellClient`
(blocking) and `AsyncMemwellClient` (asyncio). Both have the same methods and depend only on
`httpx`.

```bash
uv add "memwell-client @ git+https://github.com/Skelf-Research/memwell-python"
# or: pip install "git+https://github.com/Skelf-Research/memwell-python"
```

See [Use with LangChain](langchain.md) to connect a collection to a retriever.

## Example

```python
from memwell_client import MemwellClient

with MemwellClient(base_url="http://127.0.0.1:8000") as mw:
    mw.create_collection("assistant")
    mw.add("assistant", [
        {"text": "The user prefers short answers", "metadata": {"kind": "preference"}},
        {"text": "The user is learning Rust and uses Neovim", "document_id": "chat-42"},
    ])
    hits = mw.search("assistant", "what is the user learning?", k=3)
    prefs = mw.search("assistant", "answers", mode="keyword", filter={"kind": "preference"})
    mw.update_metadata("assistant", hits[0]["id"], {"pinned": True})
    mw.delete_document("assistant", "chat-42")
```

Async:

```python
import asyncio
from memwell_client import AsyncMemwellClient

async def main():
    async with AsyncMemwellClient() as mw:
        await mw.add("assistant", "Meeting with Sam moved to Friday", create=True)
        print(await mw.search("assistant", "when is the meeting with Sam?"))

asyncio.run(main())
```

## Methods

| Method | Returns |
| --- | --- |
| `health()` | health dict |
| `list_collections()` | list of collection info dicts |
| `create_collection(name, description="")` | collection info |
| `get_collection(name)` | collection info |
| `delete_collection(name)` | `None` |
| `add(collection, items, *, chunk=True, create=False)` | list of stored memories |
| `search(collection, query, *, k=10, mode="hybrid", filter=None)` | list of results |
| `list_memories(collection, *, limit=50, offset=0, document_id=None)` | `{"memories", "total"}` |
| `get_memory(collection, memory_id)` | memory |
| `update_metadata(collection, memory_id, metadata, *, replace=False)` | memory |
| `delete_memory(collection, memory_id)` | number deleted |
| `delete(collection, *, ids=(), filter=None)` | number deleted |
| `delete_document(collection, document_id)` | number deleted |

`items` can be a string, a dict `{"text", "metadata", "document_id"}`, or a list of either.
Server errors raise `memwell_client.MemwellAPIError` with `status_code` and `detail`.
