# FlexiCapture Export to Paperless-ngx

AI Lunch & Learn demo: export documents from ABBYY FlexiCapture to Paperless-ngx via REST API.

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- ABBYY FlexiCapture (on-premises processing station) with a configured Document Definition

## Quick Start

### 1. Start Paperless-ngx

```bash
docker compose up -d
```

Wait ~30 seconds for initialization, then open http://localhost:8000 and log in with **admin / admin**.

### 2. Generate an API Token

In Paperless-ngx, go to **Settings → Administration** and create an auth token, or use the API:

```bash
curl -X POST http://localhost:8000/api/token/ \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin"}'
```

### 3. Configure FlexiCapture

1. Open your FlexiCapture project
2. Go to **Project Settings → Environment Variables** and add:
   - `PaperlessUrl` = `http://localhost:8000`
   - `PaperlessToken` = *(the token from step 2)*
3. Go to **Project → Export Settings → Script**
4. Paste the contents of `src/ExportToPaperless.cs` into the Script Editor

### 4. Test

Process a document through FlexiCapture. On export, it will POST the document PDF and metadata to Paperless-ngx. Verify it appears in the Paperless-ngx web UI.

## Paperless-ngx Reference

### Access

| Item | Value |
|------|-------|
| **Web UI** | http://localhost:8000 |
| **Admin username** | `admin` |
| **Admin password** | `admin` |
| **API base URL** | http://localhost:8000/api/ |

### Docker Services

Docker Compose project name: **paperless-ngx** (appears as the group name in Docker Desktop)

| Service | Container Name | Image | Port | Purpose |
|---------|---------------|-------|------|---------|
| `webserver` | `paperless-webserver` | `ghcr.io/paperless-ngx/paperless-ngx:latest` | 8000 | Paperless-ngx application |
| `broker` | `paperless-redis` | `docker.io/library/redis:8` | 6379 (internal) | Celery task queue broker |
| `db` | `paperless-db` | `postgres:18` | 5432 (internal) | Document metadata database |

### Environment Configuration (`docker-compose.env`)

| Variable | Value | Description |
|----------|-------|-------------|
| `PAPERLESS_SECRET_KEY` | `change-me-to-a-long-random-string` | Django secret key |
| `PAPERLESS_REDIS` | `redis://broker:6379` | Redis connection string |
| `PAPERLESS_DBENGINE` | `django.db.backends.postgresql` | Database backend |
| `PAPERLESS_DBHOST` | `db` | PostgreSQL service hostname |
| `PAPERLESS_DBNAME` | `paperless` | Database name |
| `PAPERLESS_DBUSER` | `paperless` | Database user |
| `PAPERLESS_DBPASS` | `paperless` | Database password |
| `PAPERLESS_ADMIN_USER` | `admin` | Auto-created admin username |
| `PAPERLESS_ADMIN_PASSWORD` | `admin` | Auto-created admin password |
| `PAPERLESS_TIME_ZONE` | `America/Chicago` | Server timezone |
| `PAPERLESS_URL` | `http://localhost:8000` | Public URL for the instance |

### Data Volumes

**Named volumes** (managed by Docker):

| Volume Name | Container Path | Purpose |
|-------------|---------------|---------|
| `paperless-pgdata` | `/var/lib/postgresql` | PostgreSQL database files |
| `paperless-redisdata` | `/data` | Redis persistence |
| `paperless-data` | `/usr/src/paperless/data` | Paperless-ngx application data (search index, thumbnails) |
| `paperless-media` | `/usr/src/paperless/media` | Stored documents (originals + OCR archive copies) |

**Bind mounts** (local directories in repo root):

| Local Path | Container Path | Purpose |
|------------|---------------|---------|
| `./export` | `/usr/src/paperless/export` | Exported documents |
| `./consume` | `/usr/src/paperless/consume` | Hot folder — files dropped here are auto-ingested |

### API Quick Reference

**Get auth token:**
```bash
curl -X POST http://localhost:8000/api/token/ \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin"}'
```

**Upload a document:**
```bash
curl -X POST http://localhost:8000/api/documents/post_document/ \
  -H "Authorization: Token <token>" \
  -F "document=@invoice.pdf" \
  -F "title=My Document"
```

**Upload form fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `document` | file | Yes | PDF or image file |
| `title` | string | No | Document title |
| `created` | string | No | Date (`YYYY-MM-DD`) |
| `correspondent` | int | No | Correspondent ID |
| `document_type` | int | No | Document type ID |
| `tags` | int | No | Tag ID (repeat for multiple) |
| `archive_serial_number` | string | No | Archive reference number |

**Check processing status:**
```bash
curl http://localhost:8000/api/tasks/?task_id=<uuid> \
  -H "Authorization: Token <token>"
```

**List documents:**
```bash
curl http://localhost:8000/api/documents/ \
  -H "Authorization: Token <token>"
```

## Docker Commands

All commands should be run from the repo root (where `docker-compose.yml` is located).

### Lifecycle

```bash
# Start all services (detached)
docker compose up -d

# Stop all services (data preserved in volumes)
docker compose down

# Stop and delete all data (fresh start)
docker compose down -v

# Restart a single service
docker compose restart webserver

# Rebuild/pull latest images and recreate containers
docker compose pull && docker compose up -d
```

### Status and Logs

```bash
# Show running containers and health status
docker compose ps

# Follow live logs from all services
docker compose logs -f

# Follow logs from a single service
docker compose logs -f webserver
docker compose logs -f db
docker compose logs -f broker

# Show last 50 lines of webserver logs
docker compose logs --tail 50 webserver
```

### Troubleshooting

```bash
# Check if a specific container is healthy
docker inspect --format='{{.State.Health.Status}}' paperless-webserver

# Open a shell inside the Paperless-ngx container
docker exec -it paperless-webserver /bin/bash

# Run a Paperless-ngx management command (e.g., create superuser)
docker exec -it paperless-webserver python3 manage.py createsuperuser

# Check which port is mapped
docker port paperless-webserver

# View volume disk usage
docker system df -v | grep paperless

# List all paperless volumes
docker volume ls --filter name=paperless

# Inspect a specific volume (shows mount point on host)
docker volume inspect paperless-media
```

### Docker Desktop

In Docker Desktop, the stack appears as:
- **Group:** `paperless-ngx`
  - `paperless-webserver` — the main application (port 8000)
  - `paperless-redis` — message broker
  - `paperless-db` — PostgreSQL database

You can start/stop the entire group or individual containers from the Docker Desktop UI. Logs are viewable by clicking on any container.
