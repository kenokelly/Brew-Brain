# AGENTS.md — Brew Brain

Shared instructions for every coding agent (Claude Code, Gemini CLI, Antigravity, Jules, Codex). `CLAUDE.md` points here. `GEMINI.md` holds the core engineering guidelines (think first, simplest change, surgical edits, verify locally) and they apply to every agent, not only Gemini. `agent.md` adds frontend style and workflow rules.

## What this is

A Dockerised brewery monitor that runs on a Raspberry Pi next to InfluxDB, Telegraf and Grafana.

- `app/` — Flask backend (eventlet). Routes in `app/api/` (`batches`, `taps`, `ml`, `automation`, `untappd`, `water`, `kiosk`, `labels`, `calculators`, `settings`, `ai`), logic in `app/services/`, `app/core/`, `app/ml/`.
- `web/` — Next.js (App Router) frontend in strict TypeScript, exported statically and served by nginx; Capacitor wrappers in `web/android` and `web/ios`.
- `tests/` — Python tests. `pytest.ini` sets `pythonpath = . app` and a mock `INFLUX_TOKEN`.
- `docker-compose.yml`, `telegraf.conf`, `grafana/` — the stack definition.
- `scripts/` — operational scripts for the Pi (backup, restore, watchdog, retention).

## Commands

- Backend tests: `pytest tests` from the repo root.
- Backend lint: `ruff check app`.
- Frontend (in `web/`): `npm run lint`, `npm test` (Vitest), `npm run test:e2e` (Playwright), `npm run build`.
- Local stack: `docker compose up -d --build`.

## Rules that prevent breakage

1. **CI's "Lint and Test" workflow does not currently test anything.** `.github/workflows/lint-and-test.yml` points at `brew-brain/app` and `brew-brain/tests`, which do not exist (the real paths are `app` and `tests`), and misspells `python-version`. It fails at the Ruff step on every run, so a red or green tick says nothing about the code. Run the commands above locally and report the real results. Fix the workflow only as its own change: with the paths corrected, `ruff check app` reports several hundred existing findings that need a decision first.
2. **Frontend and backend must agree.** When the frontend calls an endpoint, find the Flask route (`git grep` the exact path) and confirm method, path and payload match. When changing a route, find every caller in `web/`.
3. **Prove it locally before calling it fixed.** For any endpoint added or changed, call it and show the response. A health check passing only shows the server started.
4. **Deployment is `./deploy_and_verify.sh`**, which rsyncs with `--delete` to the Pi and rebuilds containers. It syncs exactly `.env`, `docker-compose.yml`, `telegraf.conf`, `grafana/`, `app/` and `web/`. Never rename or move those. Do not run the script, or SSH to the Pi, unless Ken asks for a deploy in that conversation.
5. **Docker build contexts are `./app` and `./web`** (both the compose file and `docker-publish.yml`). Everything inside them ships in the image; keep scratch files out.
6. **Never commit `.env`, `brain_data/`, `influxdb_data/` or `grafana_data/`.**
7. **Branch and open a pull request; never push to `main`.** A push to `main` publishes Docker images.
8. Batch related changes: plan, implement both sides, test the integration locally, then ask for one deploy.

## Known leftovers at the repo root

`old_*.tsx`, `fix_*.py`, `web_chunk_*`, `page.b64`, `web_patch.b64`, `web_patch.tar.gz`, `actions_taken.md` and `session_log/` are artefacts of earlier agent sessions. Nothing in the build, CI, Docker images or deploy script reads them. Do not import from them or add more; put throwaway work in an untracked folder. `scratch/` is referenced by `docs/AUDIT_OBSERVATIONS.md`.

## Related project

PGBM (Pro-Grade Brew Day) is a separate repo with its own FastAPI backend and Flutter app. The two share no code. Do not copy code across without being asked.
