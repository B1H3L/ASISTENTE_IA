<div align="center">

# AI Assistant

**A REST API that answers natural-language questions about a PostgreSQL database**

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-13%2B-4169E1?logo=postgresql&logoColor=white)

**English** · [Español](README.es.md)

</div>

## Overview

Add natural-language queries to an existing system. The API searches the tables you allow, sends the matching rows to an AI model (Claude or GPT) and returns a plain-language answer with the data, or a PDF report.

```mermaid
flowchart LR
    A[Question] --> B[Security filters]
    B --> C[Search allowed tables]
    C --> D[AI model]
    D --> E[JSON or PDF]
```

## Features

- Claude or GPT (through GitHub Models), with the API key sent in each request.
- Table allow list, so only the tables you configure are searched.
- Rate limit of 30 requests per minute per IP, body size limit and prompt injection filters.
- PDF output when the question asks for a report or a document.
- Extra modes for lesson plans, booklets and forms.
- Optional answer cache, stored in an `_ia_cache` table that the API creates.

## Getting started

```bash
git clone https://github.com/B1H3L/ASISTENTE_IA.git
cd ASISTENTE_IA
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp app/.env.example app/.env      # Windows: copy app\.env.example app\.env
```

Set the database connection and `ALLOWED_TABLES` in `app/.env`, then start the server:

```bash
cd app
uvicorn main:app --host 127.0.0.1 --port 8000
```

## Usage

```bash
curl -X POST http://localhost:8000/api/query \
  -H "Content-Type: application/json" \
  -d '{"question": "How many students are there?", "extra_params": {"api_key": "<your-api-key>"}}'
```

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/query` | Ask a question |
| `GET` | `/ping` | Server status |
| `GET` | `/health/db` | Database connection status |
| `POST` | `/admin/cache/invalidate` | Clear the cache |
| `POST` | `/admin/schema/reload` | Reload the table schema |

## Security

The API has **no authentication**, including the `/admin` routes. Do not expose it directly: publish it behind a reverse proxy that requires authentication and blocks `/admin` from outside.

The rows that match a question are sent to the selected AI provider. Allow only tables whose data you are permitted to share.

## Documentation

- [Installation guide](docs/instalacion.md) (Spanish)

## Author

[Billy Helson Peñaran Vasquez](https://github.com/B1H3L)
