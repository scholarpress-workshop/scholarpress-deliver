# scholarpress-deliver

One-command deployment for the ScholarPress ecosystem.

## Quick start

```bash
git clone https://github.com/scholarpress-workshop/scholarpress-catalog
```

The `sp-mcp` binary (from [`scholarpress-backend`](https://github.com/scholarpress-workshop/scholarpress-backend))
replaces the previous Docker-based publish service. Configure it in your agent
harness's MCP settings. See [sp-mcp README](https://github.com/scholarpress-workshop/scholarpress-backend/tree/main/crates/sp-mcp)
for setup instructions.

## Architecture

The previous publish service (Docker images `scholarpress-publish-ui` and
`scholarpress-backend-publish-service`) has been deprecated. The new
architecture uses `sp-mcp` as an stdio MCP server, consumed directly by
any MCP-compliant agent harness (OpenCode, Claude Code, Cursor, etc.).

The catalog is mounted as a local directory at runtime — update catalog
data without rebuilding.

## Environment

| Variable | Default | Purpose |
|----------|---------|---------|
| `SCHOLARPRESS_CATALOG_PATH` | `../scholarpress-catalog` | Path to a local catalog checkout |
| `SCHOLARPRESS_WORKSPACE_ROOT` | `~/.scholarpress/workspaces` | Root for per-job scratch directories |
