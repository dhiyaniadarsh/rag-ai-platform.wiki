# Samarth eGov AI

Samarth eGov AI is a local-first retrieval-augmented chatbot for Samarth eGov PDF and DOCX manuals. It extracts page- and section-aware text, indexes chunks in ChromaDB, retrieves relevant context with cosine search and Maximal Marginal Relevance (MMR), and generates grounded responses with Ollama. The FastAPI app includes a browser chat UI, conversation history, citations, document preview, manual upload and re-indexing, and SSE streaming.

## Stack

- FastAPI and Uvicorn
- Ollama (`qwen2.5:3b` for chat, `nomic-embed-text` for embeddings)
- ChromaDB with a persistent local cosine index
- SQLite via SQLAlchemy (WAL mode)
- PyMuPDF for PDF extraction; `python-docx` for DOCX extraction
- Vanilla JavaScript frontend served by FastAPI

## Wiki pages

- [Getting Started](Getting-Started) — requirements, installation, and running locally
- [Manual Indexing](Manual-Indexing) — ingesting manuals and the local stores
- [API Overview](API-Overview) — endpoints, request example, and limits
- [Configuration](Configuration) — demo settings and `.env` values
- [Evaluation Benchmark](Evaluation-Benchmark) — retrieval benchmark setup and options
- [Load Testing](Load-Testing) — exercising chat endpoints with parallel requests
- [Tests](Tests) — running the test suite and generating Allure reports
