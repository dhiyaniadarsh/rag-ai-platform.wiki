![Samarth eGov AI documentation banner](images/wiki-banner.svg)

[← Wiki home](Home)

# Getting Started

> **Start here** — Install the local requirements, configure the models, and run the app.

## Requirements

- Python 3.10 or later
- [Ollama](https://ollama.com/) installed and running locally
- The chat and embedding models listed below

Pull the models once:

```powershell
ollama pull qwen2.5:3b
ollama pull nomic-embed-text
```

## Install and configure

From the repository root, create and activate a virtual environment, then install the application dependencies:

```powershell
python -m venv venv
venv\Scripts\Activate.ps1
python -m pip install fastapi "uvicorn[standard]" ollama chromadb pymupdf python-docx sqlalchemy httpx python-dotenv numpy
```

Copy `.env.example` to `.env` if you want to change the local defaults. The app reads settings from `app/core/config.py`; `.env` values override those defaults. Put manuals in `data/manuals/`, or upload them through the web UI after starting the app.

See [Manual Indexing](Manual-Indexing) for ingestion details and [Configuration](Configuration) for settings.

## Run locally

Start one Uvicorn process from the repository root:

```powershell
venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

For development with automatic reload:

```powershell
venv\Scripts\python.exe -m uvicorn app.main:app --reload
```

Use a single process. Do not add Uvicorn workers: ChromaDB `PersistentClient` is not safe for multiple application processes.

- Chat UI: <http://127.0.0.1:8000>
- API docs: <http://127.0.0.1:8000/docs>
- Liveness: <http://127.0.0.1:8000/health/live>
- Readiness: <http://127.0.0.1:8000/health/ready>

See the [API Overview](API-Overview) for application endpoints.
