# CLAUDE.md: personal fork of Planet Maiko

This is a personal fork of Planet Maiko, a local, single-user Flask + React developer dashboard and agent orchestrator. It is being retrofitted for a **Jira / Slack / Datadog / Fullstory / Google Calendar / GitHub / PagerDuty** workflow, with a calm, neutral, woodland-creature look. The full roadmap and per-step prompts are in `docs/fork/ROADMAP.md`. Read it before you start.

## Hard rules

1. **User-facing rebrand only.** Never rename the `planet_maiko` package, the `maiko` CLI, the `~/.maiko` data dir, DB tables and columns, API routes, or internal "pupdate" identifiers. Change only what a user sees: UI copy, prompts, art and colors. User-facing strings belong in `frontend/src/copy.js` / `src/planet_maiko/copy.py` once step E1 lands.
2. **No employer data in the repo.** Never commit company names, Jira project keys, Slack channel names, Datadog monitor/service names, hostnames, emails, tokens, or real API payloads. Test fixtures use invented data. Real values live only in `~/.maiko/config.yaml` on the work machine.
3. **No integration may require the employer's IT or tool admins to act.** "Admin" here means company IT and workspace admins (Slack, Jira/Atlassian, Google Workspace, Datadog, Fullstory). If an integration needs them to approve, install or enable anything, it's out. Anything a regular user can do on their own is fine. Use personal tokens (Jira API token, Google "secret iCal address", personal Datadog/Fullstory keys), or reach the tool through the user's Claude MCP connectors via the Claude bridge (ROADMAP Track C). No OAuth apps, Slack apps or webhooks that need an admin.
4. **Bridges are read-only.** Anything that runs headless Claude against MCP tools passes an explicit allowlist of read-only tools. Never send, post, react, create or delete in an external system, and never use skip-permissions.
5. **Linear stays but is dormant.** Don't delete Linear code; hide it unless `linear.enabled` is true.

## Toolchain

- Python 3.10+ (this machine: `uv venv --python 3.12 .venv && uv pip install --python .venv/bin/python -e ".[dev]"`). The system `python3` here is 3.9 and too old.
- Node 20+ (this machine: `export PATH=$HOME/.nvm/versions/node/v22.14.0/bin:$PATH`).
- Run the app: `maiko up` (backend on :8420 plus the Vite frontend).

## Checks before you finish a step

```
.venv/bin/python -m pytest -q
cd frontend && npm run lint && npm run build
```

Upstream already had failing tests and lint errors. They're listed in `docs/fork/BASELINE.md`. Until ROADMAP step 0.3 lands, the bar is **no new failures or lint errors**. New code needs its own passing tests.

## Where things live

- **Integrations:** subclass `PollerPlugin` (`src/planet_maiko/plugins/poller.py`) and implement `poll()`, `to_pupdates()` and optionally `_after_sync()`.
  - Templates: `plugins/builtin/pagerduty.py` (small) and `plugins/builtin/linear.py` (full read/write).
  - HTTP clients go in `plugins/clients/`.
  - The Settings UI is generated from `get_config_schema()`.
- **Dedup:** `emit_pupdates()` in `plugins/base.py` derives ids from `(plugin, source_id)`. Always give a stable `source_id`.
- **Config defaults:** `DEFAULT_CONFIG` in `src/planet_maiko/config.py`.
- **Schema:** there is no Alembic. New tables come from `db.create_all()`. New columns go in `_ensure_new_columns` in `src/planet_maiko/app.py`.
- **Ingest:** `POST /api/pupdates` and `POST /api/proposals` (`src/planet_maiko/api/pupdates.py`).
- **Headless Claude:** `src/planet_maiko/agents/runtimes/claude_code.py` (`send`, `send_json`, `allowed_tools`).
- **Theme tokens:**
  - `frontend/src/index.css` `:root`
  - `frontend/src/utils/themes.js`
  - `src/planet_maiko/themes/__init__.py`
- **Personality:**
  - `src/planet_maiko/prompts/voice.md`
  - `src/planet_maiko/data/cards/cards.yaml`
  - `frontend/public/{avatars,cards,sprites}/`

## Parallel-work etiquette

Several agents work at once, one branch and one PR per roadmap step (`<step-id>-<slug>`). Some files are shared hot spots:
- `config.py` `DEFAULT_CONFIG`
- the `app.py` column list
- `frontend/src/api/client.js`
- the builtin plugin registry

**Append to these; don't reorder or reformat them.** Keep diffs scoped to your step.
