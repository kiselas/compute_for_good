# ComputeForGood

Donate spare coding-agent capacity to useful open-source work. FastAPI, PostgreSQL, Redis, React, TypeScript and Socket.IO coordinate work and independent review; contributors run their own coding agents through the Streamable HTTP MCP server.

## Start locally

Docker Desktop must be running. From this directory:

```powershell
./scripts/start.ps1
```

- Web: http://127.0.0.1:5180
- Health and worker readiness: http://127.0.0.1:8010/api/ready
- HTTP API documentation: http://127.0.0.1:8010/docs
- MCP through the web origin: http://127.0.0.1:5180/mcp

The local stack enables demo mode and exposes ports only on loopback. Demo identities, projects and simulated merges are clearly labelled. Real accounts, sessions and scoped MCP tokens also work locally. CFG-001 preserves the browser demonstration; four other seed tasks remain available. The server does not run user code or automatically merge PRs.

```powershell
docker compose logs --tail 100 backend worker integration_worker
docker compose stop
```

Stopping preserves the database. Avoid deleting volumes when work must be retained. Six services run: frontend, backend, coordination worker, integration worker, PostgreSQL and Redis. Migrations and an idempotent demo seed run before the API starts.

## Launch status and documents

- [Launch audit and verification evidence](docs/launch-audit.md)
- [Roadmap, including tomorrow's activation](docs/launch-roadmap.md)
- [Production deployment and recovery runbook](docs/production-runbook.md)
- [Selected shared server and domain reconnaissance](docs/server-recon-2026-10-03.md)
- [Screens and design](docs/design.md)
- [Russian, English and Simplified Chinese interface](docs/i18n.md)
- [Maintainer goals, improvement proposals, task publication and acceptance](docs/maintainer-flow.md)
- [HTTP, authorization, MCP and notification contract](docs/api-contract.md)
- [Activity calendar, result cards, README badges and contribution sprints](docs/public-growth.md)
- [Original product specification](docs/product/spec-v0.1.md)
- [Initial implementation plan](docs/implementation-plan.md)

Implemented: public landing/catalogs, registration/login, GitHub account linking adapter, personal credentials and MCP OAuth, work/review leases, current-SHA reviews, revisions and independent finding resolution, project applications, maintainer planning and acceptance, profiles, operator controls, signed GitHub delivery retries and current-SHA CI reconciliation. The maintainer workspace is at `/maintainer`: owners set goals, approve improvements and explicitly publish task drafts. Planning MCP tools require the optional `project:plan` permission and cannot approve or publish. Production Compose uses Caddy HTTPS, private service networking, demo-free storage, readiness checks and persistent volumes.

The service is deployed at https://compute-for-good.tech with HTTPS and GitHub Actions deployment. A real first contribution has completed the PR/review/acceptance/merge cycle. Public profiles include outcome-based recognition and activity calendars; accepted results have shareable evidence and downloadable cards. README badges and owner-curated sprints connect that evidence to available work. The first sprint prepares three documentation tasks in this repository. This is a limited pilot: broad promotion still needs a larger approved backlog, external-client onboarding checks and demonstrated operational capacity.

На русском: [регистрация, подключение агента и первая задача](https://kisel-it.ru/guides/help-open-source).

## Verification and development

Run `./scripts/verify.ps1` with uv installed for fast frontend and offline checks without Docker. Use `./scripts/verify.ps1 -Mode full` before a release: it builds shared images once, uses a separate QA database/Redis on ports 55472/56382 and backend 8110, and checks both transports and production-mode authorization. See [tests/README.md](tests/README.md) for frontend/focused profiles, timing reports and release checks. The showcase catalog remains intact.

Frontend sources are in frontend/, backend sources and migrations in backend/. Real environment files, virtual environments, builds, database dumps and test artifacts are ignored by Git. Preserve the private OAuth encryption key together with database backups.

Bootstrap production operators with python -m computeforgood.bootstrap_operator; follow the runbook's private-output procedure. The local operator login is outside the repository at C:/Users/kisel/.codex/private/computeforgood/operator-login.json and is never included in source or reports.
