# Samarth eGov AI

> A local-first assistant for finding answers in Samarth eGov manuals.

Samarth eGov AI indexes PDF and DOCX manuals, retrieves relevant passages, and generates grounded responses with Ollama. Its FastAPI app provides browser chat, conversation history, citations, document preview, manual upload and re-indexing, and SSE streaming.

## At a glance

| Area | Details |
| --- | --- |
| **Manuals** | PDF and DOCX |
| **Retrieval** | ChromaDB cosine search, MMR, and hybrid retrieval settings |
| **Chat** | Ollama with `qwen2.5:3b` |
| **Embeddings** | Ollama with `nomic-embed-text` |
| **Application** | FastAPI, Uvicorn, and a vanilla JavaScript frontend |
| **Metadata** | SQLite via SQLAlchemy (WAL mode) |

## Browse the wiki

| Page | What you’ll find |
| --- | --- |
| [Getting Started](Getting-Started) | Requirements, installation, and local run commands |
| [Manual Indexing](Manual-Indexing) | Ingestion, collection, and local storage details |
| [API Overview](API-Overview) | Routes, a chat request example, and request limits |
| [Configuration](Configuration) | Demo settings and common `.env` values |
| [Evaluation Benchmark](Evaluation-Benchmark) | Benchmark format, metrics, and retrieval options |
| [Load Testing](Load-Testing) | Parallel requests against chat endpoints |
| [Tests](Tests) | Pytest and Allure commands |

## Technology stack

| Component | Technology |
| --- | --- |
| Web app | FastAPI and Uvicorn |
| Language models | Ollama (`qwen2.5:3b`, `nomic-embed-text`) |
| Vector index | ChromaDB with persistent local cosine index |
| Document extraction | PyMuPDF for PDF; `python-docx` for DOCX |
| Database | SQLite via SQLAlchemy |
| Frontend | Vanilla JavaScript served by FastAPI |
