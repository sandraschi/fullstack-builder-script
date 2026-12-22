# Script Analysis: new-fullstack-app.ps1

**Revised:** 2026-12-20 (replaces the 2025-11-26 version)
**Script state:** analysed at commit `1b04d59` (unchanged since the initial commit `dd94098`, 7,538 lines). The frontend import defect in section 5.1 has since been fixed. **Line numbers below refer to `1b04d59`**, the pre-fix script.
**Method:** static reading of the script; every claim cites a line number. Section 5.1 was also confirmed by running the generator (PowerShell 7.7.1) and building the frontend; everything else is static.

---

## 1. Summary

The script is a single PowerShell file that writes **exactly 55 files** (plus a `package-lock.json` via `npm install --package-lock-only`) for a React + FastAPI app with a Docker Compose stack of seven services. It is a striking demonstration of how much one agentic session can emit, and the UI layer in particular is large and fairly polished.

It is, however, much less of a "production-ready fullstack app" than its header and the first version of this analysis claimed:

- **The backend never touches the database or cache.** Postgres and Redis containers start, but no generated Python code connects to them. SQLAlchemy and Alembic appear only as example text inside the Help modal (lines 1241, 1248).
- **There is no login or JWT auth.** `python-jose` and `passlib` are installed but never imported. The only auth endpoints are `/api/v1/auth/2fa/setup` and `/2fa/verify` (lines 5254, 5289).
- **Most non-default feature selections produced a frontend that could not build** (section 5.1; now fixed).
- **6 of the 17 feature flags do nothing** (section 4).
- **No tests are generated**, so the generated CI workflow fails on its test step (section 5.3).
- **Every pinned dependency is now 1–3 major versions behind** (section 6).

Best read as a showcase of agent-generated scaffolding and a good UI starting point, not as a working app generator.

---

## 2. Corrections to the 2025-11-26 analysis

The first version over-stated several things by describing the script's header comments and menu text rather than its actual output.

| Earlier claim | Actual |
|---|---|
| "PostgreSQL database with migrations", SQLAlchemy ORM | Postgres container only; no models, no engine, no migrations generated |
| "Custom JWT auth", "Basic Auth" | No login flow; only TOTP 2FA setup/verify endpoints |
| Generates `api/v1/auth.py`, models, schemas, tests, `CONTRIBUTING.md`, `docs/*/README.md`, `.dockerignore` | None of these files are written. `backend/app/` contains only `main.py` and `email.py`; the `docs/`, `tests/`, `models/` etc. directories are created empty |
| "Conditional feature composition — no dead code" | Core files import feature files that are only conditionally written; 6 flags are cosmetic |
| "Comprehensive testing", "test frameworks configured" | Test dependencies are listed; zero test files are generated |
| Backend on `:8000`, Grafana on `:3001` | Compose publishes backend `8888:8000` and Grafana `3191:3000` (lines 6372–6509). The generated `START.ps1` prints the wrong ports (lines 6281–6283); the script's final summary prints the right ones (lines 7492–7498) |
| Jaeger tracing "referenced but not fully implemented" | Mentioned only in the header comment (line 10); nothing generated |
| `.env.example` recommended as missing | It is generated (line 7468), with placeholder API keys and a `localhost:5432` DATABASE_URL that matches neither the compose network nor the published port 5439 |
| Star ratings (4/5 overall, 5/5 prototyping) | Dropped; they were not grounded in a run of the generator |

---

## 3. What the script does

1. **Parameters** (lines 16–83): `-AppName` (required, validated against `^[a-zA-Z][a-zA-Z0-9_-]*$`), `-Description`, `-Author` (unused in output), `-OutputPath`, `-Interactive`, and 17 `-Include*` switches.
2. **Defaults** (lines 89–106): in non-interactive mode, 13 flags default to on. `IncludeAdvancedAnalytics`, `IncludeEmail`, `IncludeRealtime` and `IncludeMultiUser` have no default and stay off.
3. **Interactive menu** (lines 112–270): bundles A (Minimal), B (Standard), C (Enterprise), D (custom numbers). The Minimal and Standard hashtables omit the Electron, PromptEngineering, MultiUser and UsageAnalytics keys, so those resolve to `$null` (off).
4. `$ErrorActionPreference = "Stop"` and `Set-StrictMode` are set **after** the menu (lines 292–293).
5. Create 35 directories (lines 319–360), then write files top to bottom, with 11 `if ($Include…)` blocks gating some of them.
6. Print a summary and next steps (lines 7476–7538).

---

## 4. Feature flags: what each one really controls

| Flag | Gates generation? | What it gates |
|---|---|---|
| `IncludePWA` | yes (558) | manifest, service worker, register script |
| `IncludeAI` | yes (1608) | `ChatBot.tsx`, `AISettings.tsx` |
| `IncludeMCP` | yes (2373) | `MCPDashboard.tsx` |
| `IncludeFileUpload` | yes (2755) | `FileUpload.tsx` |
| `IncludeVoice` | yes (2968) | `VoiceInterface.tsx` |
| `IncludePromptEngineering` | yes (3218) | `PromptEngineering.tsx` |
| `IncludeAnalytics` | yes (3476) | `UsageAnalytics.tsx` |
| `Include2FA` | yes (3774) | `TwoFactorSetup.tsx` (backend 2FA endpoints are always generated) |
| `IncludeMCPServer` | yes (5837) | `mcp_server.py`, `mcp-config.json`, run script |
| `IncludeElectronWrapper` | yes (6076) | `electron/main.js`, `electron/package.json` |
| `IncludeCI` | yes (7002) | `.github/workflows/ci.yml` |
| `IncludeMonitoring` | **no** | only changes printed text; the Loki/Promtail/Prometheus/Grafana stack is always generated |
| `IncludeAdvancedAnalytics` | **no** | printed text only |
| `IncludeEmail` | **no** | printed text only; `email.py` is always generated |
| `IncludeRealtime` | **no** | printed text only; no WebSocket code exists anywhere |
| `IncludeMultiUser` | **no** | never read after assignment |
| `IncludeTesting` | **no** | never read after its default is set |

Backend code is **not** gated at all: `main.py` always contains the AI, MCP-client, file-upload, 2FA and Gradio endpoints, and `requirements.txt` always includes the full ML stack (torch, diffusers, transformers, accelerate).

---

## 5. Defects (ranked)

### 5.1 Disabling features breaks the frontend build (high, **fixed**)

The defect:

- `TopBar.tsx` is always written (line 1000) and imports `./AISettings` (line 888). `AISettings.tsx` is only written inside `if ($IncludeAI)` (lines 1608–2367, written at 2365). **Without AI, the core layout fails to compile.**
- `App.tsx` (always written, line 710) imports `./components/ChatBot` (line 678), which is also AI-only.
- `routes.tsx` (always written, line 4348) lazy-imports `MCPDashboard`, `FileUpload`, `VoiceInterface`, `TwoFactorSetup`, `PromptEngineering` and `UsageAnalytics`, all of which are conditional.
- The frontend `build` script is `tsc && vite build`, and the frontend Dockerfile runs `npm run build` (line 4415), so `docker-compose up` fails for the Minimal bundle, the Standard bundle, and any custom selection missing one of these features.

Confirmed by running the original script with all features off: `npm run build` fails with 8 `TS2307: Cannot find module` errors (one each for `ChatBot` and `AISettings`, plus the six route modules).

The fix:

- The `ChatBot` import and element in `App.tsx`, and the `AISettings` import, menu item and modal in `TopBar.tsx`, are now emitted only with `-IncludeAI`.
- A single `$featurePages` table drives both the lazy imports and routes in `routes.tsx` and the matching Sidebar nav items. Disabled features no longer get dead links, and the FEATURES heading is omitted when the section is empty.

Verified with PowerShell 7.7.1 and `npm run build`:

- All features off (non-interactive), interactive bundle A, and a Standard-like selection (AI + 2FA + PWA) now build.
- The all-on default run still builds. Its output differs from the original only in whitespace, route order and a one-line menu item.

### 5.2 Backend is a facade over unused infrastructure (high)

Postgres and Redis run, but no generated code connects to them (no `create_engine`, `Redis(`, `DATABASE_URL` or `REDIS_URL` use in `main.py`). The `/api/v1/status` endpoint hard-codes `"database": "operational"` and `"cache": "operational"`. Unused dependencies include `sqlalchemy`, `alembic`, `psycopg2-binary`, `redis`, `celery`, `python-jose` and `passlib`.

### 5.3 Generated CI fails (medium)

`ci.yml` runs `pytest tests/ -v --cov=app` (line 7049), but `backend/tests/` is empty. pytest exits with code 5 (no tests collected), which fails the job. The workflow also never lints, type-checks or tests the frontend, and its "Push to registry" step only echoes.

### 5.4 Wrong ports in the generated `START.ps1` (medium, **fixed**)

As noted in section 2, it told users the backend was on 8000 and Grafana on 3001. It now prints the published host ports, 8888 and 3191; this was checked by regenerating an app and parsing its `START.ps1`. This repository's README had repeated the old values and has also been corrected.

The in-app Help modal and the generated README had the same wrong ports, and also listed Prometheus as 9090 and Loki as 3100 instead of the published 9191 and 3199. Both are now fixed. The generated README also notes that the manual (non-Docker) setup serves the backend on 8000.

Also fixed since:

- `scripts/dev.sh` printed a Grafana link on 3001, but it only starts `db` and `redis` (Grafana is published on 3191 and only by the full `docker-compose up`). The line has been removed; dev.sh still prints backend 8000, which is right because it runs uvicorn on the host.
- `docker-compose.yml` configured the Loki Docker logging driver with `loki-url: http://localhost:3100/...` for backend, db and redis (lines 6420, 6439, 6452). The driver is a managed plugin running in the host's network namespace, so `localhost` is the host, where Loki is published on 3199, and it cannot resolve the compose service name `loki`. The URL is now `http://localhost:3199/loki/api/v1/push`.

Both were checked by regenerating an app with PowerShell 7.7.1 and reading its `docker-compose.yml` and `scripts/dev.sh` (`bash -n` passes). Log delivery itself has not been tested against a running stack with the plugin installed. Containers that start before Loki is up rely on the driver's retry/backoff for their first log lines.

Not yet fixed: the AI chat system prompt in the generated `main.py` (line 4737) still describes the stack as Prometheus 9090, Grafana 3001, Loki 3100.

### 5.5 Silent failure of lockfile generation (medium)

`npm install --package-lock-only --silent 2>&1 | Out-Null` (line 422) discards all output. If npm is missing or the registry is unreachable, no `package-lock.json` is written, and the frontend Dockerfile's `npm ci` then fails much later, with no hint about the cause.

### 5.6 Error-handling gaps in the generator (low)

The 15 `try` blocks in the file are all inside generated code, not the PowerShell itself. `ErrorActionPreference`/`StrictMode` are only enabled after the interactive menu. A failure mid-run leaves a partial project directory, and a re-run then refuses because the directory exists (line 303).

### 5.7 Encoding (low)

`Out-File -Encoding UTF8` writes a BOM on Windows PowerShell 5.1 but not on PowerShell 7. BOM-prefixed `package.json`, `.sh` or `Dockerfile` files can trip some tools. The README's "Windows-safe Unicode handling" claim depends on which PowerShell runs the script.

---

## 6. Dependency staleness (checked 2026-12-20)

npm ranges use `^`, so they resolve to the newest release **within** the pinned major version. Python pins use `==`, so pip installs exactly these, now-old, versions. Whether the exact Python pins still co-resolve was not tested.

### Frontend (`package.json`, lines 369–414)

| Package | Pinned | Latest | Note |
|---|---|---|---|
| react / react-dom | ^18.2.0 | 19.3.1 | one major behind |
| @chakra-ui/react | ^2.8.2 | 3.38.0 | v3 is a breaking API rewrite; all generated UI targets v2 |
| react-router-dom | ^6.8.1 | 7.18.8 | |
| react-query | ^3.39.3 | (unmaintained) | superseded by `@tanstack/react-query` 5.108.9 |
| framer-motion | ^10.16.4 | 15.0.3 | |
| vite | ^5.0.8 | 8.4.4 | |
| typescript | ^5.2.2 | 7.1.2 | |
| eslint | ^8.55.0 | 10.17.0 | the lint script assumes ESLint 8 conventions, and no ESLint config file is generated, so `npm run lint` fails either way |
| vitest | ^1.0.4 | 5.1.2 | |
| recharts / date-fns / react-icons | ^2 / ^2 / ^4 | 3.11 / 4.4 / 5.7 | |

### Backend (`requirements.txt`, lines 4495–4534)

| Package | Pinned | Latest |
|---|---|---|
| fastapi | 0.115.7 | 0.168.3 |
| openai | 1.54.0 | 3.74.1 |
| anthropic | 0.39.0 | 2.23.0 |
| fastmcp | 2.12.5 | 4.2.10 |
| gradio | 5.7.1 | 6.34.0 |
| torch | 2.1.0 | 2.16.0 |
| transformers | 4.36.0 | 5.27.1 |
| diffusers | 0.25.0 | 0.43.0 |
| Pillow | 10.1.0 | 13.0.0 |
| PyPDF2 | 3.0.1 | deprecated; successor `pypdf` 7.4.2 |
| redis (client) | 5.0.1 | 8.2.1 |
| pytest | 7.4.3 | 9.2.0 |

Older Pillow, torch and transformers pins carry published CVEs; running `pip-audit` on a generated project is advisable.

### Images

- `node:18-alpine` (line 4401): Node 18 reached end of life in April 2025.
- `python:3.11-slim`, `postgres:15-alpine`, `redis:7-alpine`: still supported.
- Loki, Promtail, Prometheus and Grafana use `:latest` (lines 6453–6487), so builds are not reproducible. Grafana has also deprecated Promtail in favour of Alloy.

---

## 7. Security notes

- Hard-coded credentials: `POSTGRES_PASSWORD=password` (line 6426), Grafana `admin/admin` (line 6491).
- `setup-loki` scripts run `docker plugin install … --grant-all-permissions` (lines 7336, 7357) on the host.
- No `USER` directive in either Dockerfile, so both containers run as root.
- CORS is scoped to two localhost origins (fine for development).
- The MCP client endpoint (`/api/v1/mcp/connect`, line 5095) takes `command`, `args` and `env` from the request body and passes them to `StdioServerParameters` (line 4928), which launches that command as a subprocess. With no authentication on the API, anyone who can reach port 8888 can run commands in the backend container. This is the most serious issue if the stack is ever exposed beyond localhost.

---

## 8. What is genuinely good

- **Breadth of UI:** sidebar/top-bar layout, help modal, log viewer, AI chat with four providers (OpenAI, Anthropic, Ollama, LM Studio), MCP client dashboard, file upload, voice, prompt templates, usage analytics, 2FA setup and a monitoring page. All are coherent Chakra v2 components.
- **MCP in both directions:** an MCP client UI plus an optional FastMCP server with a ready-to-paste Claude Desktop config. This was unusual for a generator in 2025.
- **Observability wiring that works:** a Prometheus middleware with request/latency metrics, a provisioned Grafana datasource and dashboard, and Loki/Promtail log shipping.
- **Sensible structure and good UX:** clear output layout, input validation of the app name, a refusal to overwrite an existing directory, readable coloured progress output, and an interactive bundle menu.

---

## 9. Recommendations (priority order)

1. ~~**Make imports match generation**~~ (done, see section 5.1).
2. **Remove or implement the six cosmetic flags,** and gate backend endpoints and heavy Python deps per feature (a CPU-only install without torch/diffusers is a few hundred MB instead of several GB).
3. ~~Fix the ports shown in `START.ps1`, the Help modal and the generated README~~ (done). ~~Fix the Loki logging-driver URL and the `dev.sh` Grafana link~~ (done). Fix the `.env.example` database URL and the ports in the AI chat system prompt.
4. **Generate at least one backend and one frontend test** so the CI workflow passes, and add a frontend job.
5. **Stop discarding npm output;** fail fast with a clear message if npm is missing.
6. **Protect `/api/v1/mcp/connect`** (auth, or an allowlist of servers from `mcp-servers.json` only).
7. **Refresh dependencies.** The Chakra v3 and ESLint 9+ moves are the expensive ones; pin the monitoring images to explicit tags.
8. **Then split the file into modules** (already TODO item 1). Most of the bugs above are cross-section consistency errors that a monolith makes easy to introduce.

---

## 10. Generated file inventory (55 files)

**Frontend (29):** `package.json`, `vite.config.ts`, `index.html`, `tsconfig.json`, `Dockerfile`, `nginx.conf`, `src/main.tsx`, `src/index.css`, `src/App.tsx`, `src/routes.tsx`, `src/theme/index.ts`, `src/pages/{Dashboard,Monitoring,TwoFactorSetup}.tsx`, `src/components/{Layout,Sidebar,TopBar,HelpModal,LogViewer,ChatBot,AISettings,MCPDashboard,FileUpload,VoiceInterface,PromptEngineering,UsageAnalytics}.tsx`, `public/{manifest.json,sw.js,register-sw.js}`. Also `package-lock.json`, written by npm rather than the script.

**Backend (6):** `requirements.txt`, `Dockerfile`, `app/main.py`, `app/email.py`, `mcp-servers.json`, `mcp_server.py`

**Infrastructure (7):** `docker-compose.yml`, `infrastructure/monitoring/{loki-config.yaml,promtail-config.yaml,prometheus.yml}`, `grafana/datasources/datasources.yaml`, `grafana/dashboards/{dashboards.yaml,application-dashboard.json}`

**Scripts, config and docs (13):** `START.ps1`, `scripts/{create-shortcut.ps1,run-mcp-server.ps1,dev.sh,setup-loki.sh,setup-loki.ps1}`, `mcp-config.json`, `electron/{main.js,package.json}`, `.github/workflows/ci.yml`, `README.md`, `.gitignore`, `.env.example`

Directories created but left empty: `frontend/{tests,src/hooks,src/services,src/utils,src/types}`, `backend/{migrations,tests/*,app/api/v1,app/core,app/db,app/models,app/schemas,app/services,app/utils}`, `infrastructure/{docker,nginx}`, `docs/{api,deployment,development}`.
