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

## FlexiCapture Export Script

The export script in `src/ExportToPaperless.cs` is an **FC Export Profile script** — not a standalone .NET project. It is pasted into FlexiCapture's Script Editor (Project → Export Settings → Script).

### Constraints
- **.NET Framework 4.8.1** — no .NET Core/5+/6+
- **No async/await** — FC scripts are single-threaded; use `.Result` or `.GetAwaiter().GetResult()` for async APIs
- **On-premises only** — `System.Net.Http` is not available in FC Cloud
- **Script timeout** — FC export scripts have a default 30-second timeout; HTTP calls must complete within it
- **No COM object caching** — FC objects are COM wrappers; access them fresh each execution

### Script Context
- `Document` (IDocument) — the document being exported
- `Processing` (IProcessingCallback) — logging via `ReportMessage`, `ReportWarning`, `ReportError`
- Field paths use **backslash** separators: `Document.Field("Section\\FieldName")`
- PDF export via stream: `Document.SaveAsStream(options)` returns `byte[]`
- Config via FC Environment Variables: `FCTools.ScriptContext.Project.EnvironmentVariables.Get("VarName")`

### FC Environment Variables (set in FlexiCapture Project Settings)
- `PaperlessUrl` — Paperless-ngx base URL (default: http://localhost:8000)
- `PaperlessToken` — API auth token

### Metadata Fields
Field mappings from FlexiCapture to Paperless-ngx are TBD — the script has placeholder comments where mappings will be defined.

## Skills

Use the `flexicapture-scripting` skill when writing or modifying the FC export script. It provides the full FC object model reference, export script patterns, and common gotchas.
