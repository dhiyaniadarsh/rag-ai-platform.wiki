# Load Testing

With the server running, send parallel requests to the non-streaming endpoint:

```powershell
venv\Scripts\python.exe scripts/load_test.py --url http://127.0.0.1:8000/api/v1/chat --requests 20 --concurrency 8
```

The script reports status counts, HTTP 429 responses, error rate, and p50/p95 latency. To test streaming, point it at the stream endpoint and add `--stream`:

```powershell
venv\Scripts\python.exe scripts/load_test.py --url http://127.0.0.1:8000/api/v1/chat/stream --stream --requests 20 --concurrency 8
```

Use `--question` to change the prompt. Keep request counts modest on a local Ollama instance because model generation is resource intensive.

See [Getting Started](Getting-Started) for starting the server and the [API Overview](API-Overview) for chat endpoint behavior.
