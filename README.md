# FLEXCUBE Offline RAG MVP

Local-first RAG chatbot starter for FLEXCUBE manuals/FSDs/BRDs.

## What this MVP does
- Ingests `.pdf`, `.docx`, `.txt`, `.md` documents from `data/raw/`.
- Chunks and embeds content using a local embedding model.
- Stores vectors in local Chroma DB at `data/chroma/`.
- Exposes a FastAPI `/chat` endpoint that retrieves context and queries a local Ollama model.
- Returns answer + citations (source/chunk).

## Prerequisites
1. Python 3.11+
2. Ollama installed and running locally
3. Pull a local chat model (default in config: `llama3.1:8b`)

Example:
```bash
ollama pull llama3.1:8b
```

## Setup
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Add documents
Copy FLEXCUBE manuals into:
```bash
data/raw/
```

## Ingest documents
```bash
python -m app.ingest
```

## Run API
```bash
uvicorn app.main:app --reload --port 8000
```

## Test chat
```bash
curl -X POST "http://127.0.0.1:8000/chat" \
  -H "Content-Type: application/json" \
  -d '{"question":"How to process term deposit closure in FLEXCUBE?"}'
```

## Notes for bank migration
- Keep model and vector DB inside bank network.
- Add AD/LDAP SSO before UAT.
- Add immutable audit logging and role-based retrieval filters.
