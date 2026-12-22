# Use with LangChain

Use a memwell collection as a LangChain vector store or retriever. The server embeds
the text and runs the search, so your Python app does not need an embedding model.

## Install

Start a server using the [quick start](quickstart.md). From a checkout of
[memwell-python](https://github.com/Skelf-Research/memwell-python) that includes
the `langchain` extra, run the following in your virtual environment.

```bash
python -m pip install '.[langchain]'
```

The [Python client](client.md) connects to `http://127.0.0.1:8000` by default.
For another server, set `MEMWELL_URL`. If it requires an API key, set
`MEMWELL_API_KEY` in the client environment.

## Store and retrieve notes

This example writes two notes to a demo collection. The retriever limits its search
to notes with an exact match on the top-level metadata key `kind`.

```python
from memwell_client import MemwellClient
from memwell_client.langchain import MemwellVectorStore

with MemwellClient() as client:
    store = MemwellVectorStore(client, "langchain-demo")
    ids = store.add_texts(
        ["Take the train to Lyon", "Book an aisle seat"],
        metadatas=[{"kind": "plan"}, {"kind": "preference"}],
    )
    retriever = store.as_retriever(
        search_kwargs={"k": 1, "filter": {"kind": "preference"}}
    )
    for document in retriever.invoke("seat"):
        print(document.page_content)

    store.delete(ids=ids)
```

On an empty collection this prints `Book an aisle seat`. The final call removes the
two new notes. Keep the client open while using the retriever.

- `add_texts` creates the collection if needed and sends each text as one memory.
  Pass `create=False` to the store if the collection must already exist.
- Search results expose the server ID as `Document.id` and the numeric value in
  `Document.metadata["memwell_id"]`. Custom IDs passed to `add_texts` are returned
  to the caller and stored in `metadata["lc_id"]`. Choose distinct names such as
  `trip-42` to avoid collisions with numeric server IDs.
- `get_by_ids` and `delete(ids=...)` check for ambiguous matches by paging through
  the collection. To delete by metadata, pass a filter separately.

## Choose a score

Use `similarity_search_with_score` for raw scores. The default hybrid mode combines
rankings using reciprocal rank fusion. A hybrid score has a different scale from
cosine similarity. For a retriever with a relevance threshold, construct the store
with `mode="vector"`. It maps cosine similarity from [−1, 1] to [0, 1].

## Async applications

```python
import asyncio

from memwell_client import AsyncMemwellClient
from memwell_client.langchain import MemwellVectorStore


async def main():
    async with AsyncMemwellClient() as client:
        store = MemwellVectorStore(client, "langchain-demo")
        ids = await store.aadd_texts(["The train leaves at noon"])
        docs = await store.as_retriever(search_kwargs={"k": 1}).ainvoke("train")
        print(docs[0].page_content)
        await store.adelete(ids=ids)


asyncio.run(main())
```
