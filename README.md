# SOTA Fullstack App Builder

This repository showcases the AI-generated PowerShell script that scaffolds a production-ready fullstack application. The script was produced during a single agentic coding session in Cursor to demonstrate what automated tooling can create end-to-end.

## Highlights
- Generates React + TypeScript + Chakra UI frontend
- Builds FastAPI backend with PostgreSQL, Redis, and Prometheus wiring
- Emits Docker Compose, monitoring stack, and helper scripts
- Includes MCP server CLI documentation and Windows-safe Unicode handling

## Usage
```powershell
# Run from the directory where you want the new project folder
.\new-fullstack-app.ps1 -AppName "MyApp" [-OutputPath "C:\Projects"]
# -OutputPath is optional; when omitted the script writes to the current directory.
```

> **Note**: The generator assumes Windows with Docker Desktop available. A fresh `docker-compose up` smoke test is recommended after generation to validate the scaffold.

## Run the Generated App
```powershell
# From the generated project root (e.g., .\MyApp)
.\START.ps1
```

The starter script checks Docker Desktop, brings up the full stack with `docker-compose up -d`, waits a few seconds, and then launches the browser.

- Dashboard/UI: `http://localhost:9132`
- FastAPI backend: `http://localhost:8888` (API docs at `/api/v1/docs`)
- Grafana monitoring: `http://localhost:3191` (admin/admin)
- Prometheus: `http://localhost:9191`, Loki: `http://localhost:3199`

> The generated `START.ps1` prints `8000` for the backend (its container-internal port) and `3001` for Grafana (not used anywhere). The host ports above are the ones `docker-compose.yml` actually publishes.

Stop the stack when you are done:
```powershell
# From the same project root
docker-compose down
```

## Provenance
- Script location: `new-fullstack-app.ps1`
- Source: AI-assisted session using Cursor
- Reference docs: `mcp-central-docs/FULLSTACK_BUILDER.md`

## Analysis

A line-by-line static review of the script (revised 2026-12-20) is in **[ANALYSIS.md](ANALYSIS.md)**, with a one-page version in [SUMMARY.txt](SUMMARY.txt) and a discussion draft in [DISCUSSION.md](DISCUSSION.md).

In short, the script writes 55 files and a large, coherent UI with working metrics and logging, plus MCP client and server support. However:

- Only the default run and the Enterprise bundle produce a frontend that builds; other selections leave imports pointing at files that were never generated.
- The backend does not use Postgres or Redis, and has no login (2FA endpoints only).
- 6 of the 17 feature flags have no effect.
- No tests are generated, so the generated CI fails.
- Pinned dependencies are 1–3 major versions behind as of late 2026.

