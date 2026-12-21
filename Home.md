# API Overview

- `POST /api/v1/chat` — non-streaming chat response
- `POST /api/v1/chat/stream` — SSE chat stream
- `POST /chat` — legacy non-streaming chat route
- `GET/POST /api/v1/conversations`, `GET/PATCH/DELETE /api/v1/conversations/{id}` — conversation management
- `POST /api/v1/messages/{id}/feedback` — submit thumbs feedback and an optional comment
- `GET /api/v1/documents` — list indexed manuals
- `POST /api/v1/documents/upload` — upload a PDF or DOCX manual
- `POST /api/v1/documents/ingest` — index manuals from `data/manuals/`
- `POST /api/v1/documents/{filename}/reingest` — re-index one manual
- `GET /api/v1/documents/{filename}/file` — retrieve a manual file
- `DELETE /api/v1/documents/{filename}` — delete a manual and its vectors
- `GET /api/v1/jobs/{job_id}` — check ingestion job progress

Chat requests use an in-memory sliding-window limit per client IP. Ollama work is bounded by an async concurrency limiter; when the queue stays full past its wait limit, non-streaming chat returns HTTP 429 and streaming chat sends an SSE error event. Both limits are process-local and reset when the app restarts.

Example non-streaming request:

```powershell
curl.exe -X POST http://127.0.0.1:8000/api/v1/chat `
  -H "Content-Type: application/json" `
  -d '{"question":"How do I import students?"}'
```

The local app URLs are listed on [Getting Started](Getting-Started).
