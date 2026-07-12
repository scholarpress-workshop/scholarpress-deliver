# scholarpress-deliver

One-command deployment for the ScholarPress ecosystem. Pulls pre-built images from GHCR — no source builds required.

## Quick start

```bash
git clone https://github.com/scholarpress-workshop/scholarpress-catalog ../scholarpress-catalog
docker-compose up
```

Open http://localhost:3000.

## Architecture

Pulls two images from GitHub Container Registry:

| Service | Image | Port |
|---------|-------|------|
| Web UI | `ghcr.io/scholarpress-workshop/scholarpress-publish-ui:latest` | 3000 |
| Doc Service | `ghcr.io/scholarpress-workshop/scholarpress-backend-publish-service:latest` | 4000 |

The catalog is mounted as a read-only volume at runtime — update catalog data without rebuilding images.

## Environment

| Variable | Default | Service |
|----------|---------|---------|
| `LLM_BASE_URL` | `https://reallms.rescloud.iu.edu/direct/v1` | web |
| `LLM_MODEL` | `gemma-4-31B-it` | web |
| `CATALOG_PATH` | `/app/catalog` | rust-doc-service |
