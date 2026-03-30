# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Two-part AI Lunch & Learn demo:
1. **Paperless-ngx** — Document management system running in Docker (PostgreSQL + Redis + webserver)
2. **ABBYY FlexiCapture Export Script** — C# export profile script (.NET Framework 4.8.1) that sends captured documents to Paperless-ngx via its REST API

## Docker

```bash
docker compose up -d       # start
docker compose down        # stop (data preserved)
docker compose down -v     # stop and delete all data
docker compose logs -f webserver  # follow webserver logs
```

Compose project name: `paperless-ngx`. Containers: `paperless-webserver`, `paperless-redis`, `paperless-db`. Volumes: `paperless-data`, `paperless-media`, `paperless-pgdata`, `paperless-redisdata`.

## Paperless-ngx

- **URL:** http://localhost:8000
- **Credentials:** admin / admin
- **API base:** http://localhost:8000/api/

### API Authentication

Token-based. Get a token:
```bash
curl -X POST http://localhost:8000/api/token/ \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin"}'
```
Use in requests: `Authorization: Token <token>`

### Key API Endpoint

`POST /api/documents/post_document/` (multipart/form-data)
- `document` (file, required) — PDF or image file
- `title` (string) — document title
- `created` (string) — date in YYYY-MM-DD format
- `correspondent` (int) — correspondent ID
- `document_type` (int) — document type ID
- `tags` (int, repeatable) — tag IDs

Returns a task UUID. Check status: `GET /api/tasks/?task_id=<uuid>`

## FlexiCapture Workflow Script

The script in `src/ExportToPaperless.cs` is a **Document Processing Workflow script** — not a standalone .NET project. It is pasted into FlexiCapture's Script Editor (Workflow → Processing Stage → Script).

**Architecture:** Fire-and-forget. Upload PDF + all metadata in a single `POST /api/documents/post_document/` call with custom_fields as a JSON object.

### Constraints
- **.NET Framework 4.8.1** — no .NET Core/5+/6+
- **No async/await** — FC scripts are single-threaded; use `.Result` or `.GetAwaiter().GetResult()` for async APIs
- **On-premises only** — `System.Net.Http` is not available in FC Cloud
- **.NET references** — `System.Net` and `System.Net.Http` must be added to the batch type's .NET assembly references

### Script Context
- `Document` (IDocument) — the document being processed
- `Processing` (IProcessingCallback) — logging via `ReportMessage`, `ReportWarning`, `ReportError`. `ReportError()` fails the task → Exceptions.
- Field paths use **backslash** separators: `Document.Field("Page 1\\Name\\First Name")`
- Image saving options: `FCTools.NewImageSavingOptions()` — use this to create export options (not `Document.CreateExportImageSavingOptions()`)
- PDF export via stream: `Document.SaveAsStream(options)` returns `byte[]`
- Config via FC Environment Variables: `FCTools.ScriptContext.Project.EnvironmentVariables.Get("VarName")`

### FC Environment Variables (set in FlexiCapture Project Settings)
- `PaperlessUrl` — Paperless-ngx base URL (default: http://localhost:8000)
- `PaperlessToken` — API auth token

### Field Mapping (FC Banking Project → Paperless-ngx)

| FC Field Path | Paperless-ngx Custom Field | ID | Type |
|---|---|---|---|
| `Page 1\Addressing` | Addressing | 1 | string |
| `Page 1\Name\First Name` | First Name | 2 | string |
| `Page 1\Name\Last Name` | Last Name | 3 | string |
| `Page 1\Name\Initial` | Initial | 4 | string |
| `Page 1\Birth Date` | Birth Date | 5 | date |
| `Page 1\SSN` | SSN | 6 | string |
| `Page 1\Address\Address type` | Address Type | 7 | string |
| `Page 1\Address\Country` | Country | 8 | string |
| `Page 1\Address\ZIP` | ZIP | 9 | string |
| `Page 1\Address\State` | State | 10 | string |
| `Page 1\Address\Street` | Street | 11 | string |
| `Page 1\Address\City` | City | 12 | string |
| `Page 1\Address\House` | House | 13 | string |
| `Page 1\Address\Apartment` | Apartment | 14 | string |
| `Page 1\Address\Building` | Building | 15 | string |

Document Type: **Bank Account Application** (ID: 1)

## Skills

Use the `flexicapture-scripting` skill when writing or modifying the FC export script. It provides the full FC object model reference, export script patterns, and common gotchas.
