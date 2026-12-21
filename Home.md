![Samarth eGov AI documentation banner](images/wiki-banner.svg)

# Samarth eGov AI

Samarth eGov AI is a local-first retrieval-augmented chatbot for Samarth eGov PDF and DOCX manuals. It extracts page- and section-aware text, indexes chunks in ChromaDB, retrieves relevant context with cosine search and Maximal Marginal Relevance (MMR), and generates grounded responses with Ollama. The FastAPI app includes a browser chat UI, conversation history, citations, document preview, manual upload and re-indexing, and SSE streaming.

Use the guide index below or the sidebar to browse the project documentation.

## Explore the wiki

| Guide | What you'll find |
| --- | --- |
| [Getting Started](Getting-Started) | Requirements, installation, and running locally |
| [Manual Indexing](Manual-Indexing) | Ingesting manuals and the local stores |
| [API Overview](API-Overview) | Endpoints, request examples, and limits |
| [Configuration](Configuration) | Demo settings and `.env` values |
| [Evaluation Benchmark](Evaluation-Benchmark) | Retrieval benchmark setup and options |
| [Load Testing](Load-Testing) | Exercising chat endpoints with parallel requests |
| [Tests](Tests) | Running the test suite and generating Allure reports |

## Technology stack

| Layer | Technology |
| --- | --- |
| Web app | FastAPI and Uvicorn |
| Language models | Ollama (`qwen2.5:3b` for chat, `nomic-embed-text` for embeddings) |
| Vector index | ChromaDB with a persistent local cosine index |
| Database | SQLite via SQLAlchemy (WAL mode) |
| Document extraction | PyMuPDF for PDF; `python-docx` for DOCX |
| Frontend | Vanilla JavaScript served by FastAPI |
