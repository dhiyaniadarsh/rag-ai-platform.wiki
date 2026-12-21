![Samarth eGov AI documentation banner](images/wiki-banner.svg)

[← Wiki home](Home)

# Configuration

> **Quick setup** — The `.env.example` demo defaults use `MIN_RELEVANCE_SCORE=0.60`, `CONTEXT_SCORE_MARGIN=0.0`, `MAX_HISTORY_CHARS=1000`, `OLLAMA_MAX_CONCURRENT=1`, and `OLLAMA_KEEP_ALIVE=24h`. Copy the file to `.env` and adjust these values for local runs.

## Common settings

| Setting | Default | Purpose |
| --- | --- | --- |
| `OLLAMA_BASE_URL` | `http://127.0.0.1:11434` | Local Ollama API address |
| `LLM_MODEL` | `qwen2.5:3b` | Chat model |
| `EMBEDDING_MODEL` | `nomic-embed-text` | Embedding model; keep the same model for existing vectors |
| `OLLAMA_TIMEOUT_SECONDS` | `120` | Chat request timeout |
| `OLLAMA_EMBED_TIMEOUT_SECONDS` | `30` | Embedding request timeout |
| `OLLAMA_MAX_CONCURRENT` | `1` | Maximum concurrent Ollama chat pipelines |
| `OLLAMA_KEEP_ALIVE` | `24h` | How long Ollama keeps a model loaded after a request |
| `OLLAMA_QUEUE_WAIT_SECONDS` | `15` | Maximum wait for an Ollama concurrency slot |
| `RATE_LIMIT_REQUESTS` | `20` | Chat requests allowed per client in the window |
| `RATE_LIMIT_WINDOW_SECONDS` | `60` | Sliding-window duration in seconds |
| `COLLECTION_NAME` | `samarth_manuals_cosine` | ChromaDB collection name |
| `TOP_K` / `FETCH_K` | `4` / `30` | Final retrieval count / vector and keyword candidate count |
| `HYBRID_RETRIEVAL_ENABLED` | `true` | Fuse vector and keyword candidates with RRF |
| `MMR_LAMBDA` | `0.65` | MMR relevance-diversity balance (0–1) |
| `MIN_RELEVANCE_SCORE` | `0.60` | Minimum cosine relevance for vector-only candidates in hybrid mode |
| `CHUNK_SIZE` / `CHUNK_OVERLAP` | `1000` / `200` | Chunking settings |
| `EMBEDDING_BATCH_SIZE` | `16` | Chunks embedded per Ollama request during ingestion |
| `MEMORY_WINDOW_TURNS` / `MAX_HISTORY_CHARS` | `6` / `1000` | Conversation context limits |
| `MAX_UPLOAD_SIZE_MB` | `25` | Maximum manual upload size |
| `DATA_DIR` | `data/manuals` | Source manual directory |
| `CHROMA_DIR` | `chroma_db` | Persistent vector-store directory |
| `DATABASE_URL` | `sqlite:///./data/samarth_ai.db` | SQLAlchemy database URL |
| `CORS_ORIGINS` | `*` | Comma-separated allowed origins |

SQLite connections enable WAL, a 5-second busy timeout, normal synchronous mode, and foreign keys.

See [Manual Indexing](Manual-Indexing) for how the collection and embedding model relate to ingestion.
