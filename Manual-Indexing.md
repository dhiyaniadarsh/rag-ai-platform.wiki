[← Wiki home](Home)

# Manual Indexing

## Add manuals

Put manuals in `data/manuals/`, or upload them through the web UI after starting the app.

## Run ingestion

From the repository root, run:

```powershell
python -m app.ingest
```

## Local storage

| Data | Location |
| --- | --- |
| Vectors | `chroma_db/` |
| Document metadata | `data/samarth_ai.db` |
| Default collection | `samarth_manuals_cosine` |

The default collection is created with cosine distance. ChromaDB cannot change an existing collection's distance metric in place. When upgrading from the old `samarth_manuals` collection, the new collection will be populated when you run ingestion. The embedding model remains `nomic-embed-text`.

Manual upload and re-indexing endpoints are listed in the [API Overview](API-Overview). Storage paths and the collection name can be changed through [Configuration](Configuration).
