![Samarth eGov AI documentation banner](images/wiki-banner.svg)

[← Wiki home](Home)

# Manual Indexing

> **Purpose** — Add source manuals to the local knowledge base and refresh their indexed content.

## Ingest manuals

Put manuals in `data/manuals/`, or upload them through the web UI after starting the app.

Run ingestion from the repository root:

```powershell
python -m app.ingest
```

## Storage and collection

The app stores vectors in `chroma_db/` and document metadata in `data/samarth_ai.db`.

The default collection is `samarth_manuals_cosine`, created with cosine distance. ChromaDB cannot change an existing collection's distance metric in place. When upgrading from the old `samarth_manuals` collection, the new collection will be populated when you run ingestion. The embedding model remains `nomic-embed-text`.

Manual upload and re-indexing endpoints are listed in the [API Overview](API-Overview). Storage paths and the collection name can be changed through [Configuration](Configuration).
