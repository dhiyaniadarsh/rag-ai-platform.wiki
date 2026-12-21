[← Wiki home](Home)

# API Overview

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/v1/chat` | Non-streaming chat response |
| `POST` | `/api/v1/chat/stream` | SSE chat stream |
| `POST` | `/chat` | Legacy non-streaming chat route |
| `GET`, `POST` | `/api/v1/conversations` | Conversation collection operations |
| `GET`, `PATCH`, `DELETE` | `/api/v1/conversations/{id}` | Conversation management |
| `POST` | `/api/v1/messages/{id}/feedback` | Submit thumbs feedback and an optional comment |
| `GET` | `/api/v1/documents` | List indexed manuals |
| `POST` | `/api/v1/documents/upload` | Upload a PDF or DOCX manual |
| `POST` | `/api/v1/documents/ingest` | Index manuals from `data/manuals/` |
| `POST` | `/api/v1/documents/{filename}/reingest` | Re-index one manual |
| `GET` | `/api/v1/documents/{filename}/file` | Retrieve a manual file |
| `DELETE` | `/api/v1/documents/{filename}` | Delete a manual and its vectors |
| `GET` | `/api/v1/jobs/{job_id}` | Check ingestion job progress |

## Chat limits

Chat requests use an in-memory sliding-window limit per client IP. Ollama work is bounded by an async concurrency limiter; when the queue stays full past its wait limit, non-streaming chat returns HTTP 429 and streaming chat sends an SSE error event. Both limits are process-local and reset when the app restarts.

## Example request

Non-streaming chat:

```powershell
curl.exe -X POST http://127.0.0.1:8000/api/v1/chat `
  -H "Content-Type: application/json" `
  -d '{"question":"How do I import students?"}'
```

The local app URLs are listed on [Getting Started](Getting-Started).
