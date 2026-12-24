# Fork plan: Planet Maiko → work-workflow dashboard

## Context

This fork of Planet Maiko (a local, single-user developer dashboard and agent orchestrator by a former HubSpot coworker) gets retrofitted for Josh's workflow at their current employer:

- **Jira** replaces Linear as the issue tracker.
- **Slack** activity becomes tasks and dashboard updates. Hard rule: **nothing that needs the employer's IT or tool admins (Slack, Jira, Google Workspace, Datadog, Fullstory workspace admins) to approve or install anything.** The way in is the Slack MCP already on the work machine's Claude, run headless.
- **Datadog** (prod errors) and **Fullstory** (product analytics) feed a metrics view. Breaches turn into action items.
- **Google Calendar** stays: the existing iCal poller, made Google-friendly.
- **GitHub and PagerDuty stay.** Linear code stays in the repo but is hidden by default.
- **Look and feel:** drop the space-dog flavor and neon palette. Use natural, neutral colors. Keep the pixel font and the agent-personality system, but recast it as **woodland creatures** (art and inspiration come from Josh later).

**Constraints**
- Development happens on the personal machine with personal Claude. Use and testing happen on the work machine. Updates flow through `git pull`.
- The rebrand is **user-facing only.** The `planet_maiko` package, the `maiko` CLI, `~/.maiko`, and the internal "pupdate" naming stay as they are.
- **Never commit employer internals** (Jira project keys, channel names, monitor names, hostnames, tokens). All of that lives in `~/.maiko/config.yaml` on the work machine.
- No-admin access paths, each to be confirmed in Step 0.2:
  - Jira: personal API token from id.atlassian.com.
  - Google Calendar: the per-calendar "Secret address in iCal format".
  - Datadog: personal Application key plus an API key, or the Datadog MCP.
  - Fullstory: Josh's API key, or the Fullstory MCP.
  - Slack: MCP only.

## Codebase facts agents should reuse

- **Integration pattern:** `PollerPlugin` in `src/planet_maiko/plugins/poller.py`. Implement `poll()`, `to_pupdates()`, and optionally `_after_sync()`. Config comes from `get_config_defaults()` and `get_config_schema()`. Settings UI is generated from the schema in `frontend/src/components/settings/PluginsSection.jsx`.
  - Templates: `plugins/builtin/pagerduty.py` (small) and `plugins/builtin/linear.py` (full read/write).
  - Clients go in `plugins/clients/`.
  - Built-in defaults go in `DEFAULT_CONFIG` in `src/planet_maiko/config.py`.
- **Dedup:** `emit_pupdates()` in `plugins/base.py` builds deterministic ids from `(plugin, source_id)`. Always set a stable `source_id`.
- **Ingest API:**
  - `POST /api/pupdates` (create)
  - `POST /api/proposals` (suggested task, approved by the user)
  - Approve flow lives in `src/planet_maiko/api/pupdates.py`.
- **Headless Claude:** `agents/runtimes/claude_code.py`. `send()` and `send_json()` take `allowed_tools` and `permission_mode`. `_get_allowed_tools()` already merges MCP tools.
- **Linear coupling to abstract:**
  - Backend: `api/tasks.py` (`_maybe_push_close_to_linear`, `POST /tasks/<id>/linear`), `api/projects.py`, `plugins/clients/linear_client.py`, `brain/overview.py`, `brain/automations/*`.
  - Frontend: `TaskCard.jsx`, `LinearCreateModal.jsx`, `Tasks.jsx`, `api/client.js`.
  - Task linkage is stored in `task.extra` (`linear_id`, `linear_identifier`, `linear_team_id`, `linear_sync_close`).
- **Schema changes:** there is no Alembic. New tables come from `db.create_all()`. New columns go in the idempotent `_ensure_new_columns` list in `src/planet_maiko/app.py`.
- **Theming:**
  - Palette tokens: `frontend/src/index.css` `:root`.
  - Custom-theme runtime: `frontend/src/utils/themes.js`.
  - Built-in theme definitions: `src/planet_maiko/themes/__init__.py`.
  - World art: `frontend/public/world-*.svg`.
- **Personality:**
  - Host voice: `src/planet_maiko/prompts/voice.md`.
  - Agent archetypes: `src/planet_maiko/data/cards/cards.yaml`. Art goes in `frontend/public/{avatars,cards}/<id>.png`, with a procedural SVG fallback.
  - Mascot sprites: `frontend/public/sprites/maiko-*.png`.
- **Tests:** `pytest` (see `tests/`, `conftest.py`). Frontend: `npm run lint` and `npm run build` in `frontend/`. Run: `maiko up`.

## Work breakdown and parallelism

```
0.1 Baseline + CLAUDE.md ──┬─> Track B: B1 tracker abstraction → B2 Jira read → B3 Jira write
(blocks everything)        ├─> Track C: C1 Claude bridge → C2 Slack sweep;  C3 Google Calendar (independent)
                           ├─> Track D: D1 metrics store+page → D2 Datadog → D3 Fullstory
                           ├─> Track E: E1 copy+voice → E2 palette → E3 woodland roster → E4 host/art (needs Josh's inspiration)
                           └─> Track F (last): F1 automations+overview, F2 setup/doctor, F3 work-machine update flow
0.2 Access discovery (Josh, work machine) and 0.3 test-suite repair. Run both in parallel. 0.2 gates the API-vs-MCP choice in C3, D2 and D3.
```

- Tracks B, C, D and E can run at the same time, in separate worktrees or branches. Each step is one branch and one PR into `main`.
- Conflict hot spots:
  - `config.py` `DEFAULT_CONFIG`, `app.py` column list, and `api/client.js`. Agents should append to them and not reorder.
  - Track E touches many frontend files. Merge E1 early, before the B and D frontend work.

**Shared preamble.** Every prompt below assumes the agent starts with this: *"Read `CLAUDE.md` and `docs/fork/ROADMAP.md` first. Work on a new branch named `<step-id>-<slug>`. Don't commit company-specific names or secrets. When finished, run `.venv/bin/python -m pytest -q` and `cd frontend && npm run lint && npm run build`. Add no new failures or lint errors beyond `docs/fork/BASELINE.md`. Then summarize what changed and anything left undone."*

---

## Phase 0: Foundation

### 0.1 Fork baseline and agent guide (do first, alone)

```markdown
You're setting up a personal fork of Planet Maiko (a local Flask + React developer dashboard with agent orchestration) so that other agents can work on it in parallel.

1. Create a branch `0.1-baseline`. Install with `make install`. Run `pytest` and `cd frontend && npm run lint && npm run build`. Record any failures that already exist, and fix only trivial ones.
2. Write a root `CLAUDE.md` for the fork:
   - Purpose: retrofit for a Jira, Slack, Datadog, Fullstory and Google Calendar workflow, with a calm woodland look.
   - The rebrand is USER-FACING ONLY. Never rename the `planet_maiko` package, the `maiko` CLI, `~/.maiko`, or internal "pupdate" identifiers.
   - NEVER commit employer-specific data (project keys, channel names, hostnames, tokens). Those belong in `~/.maiko/config.yaml`.
   - No integration may require approval or installation by the employer's IT or tool admins (Slack, Jira, Google Workspace, Datadog, Fullstory). Things a regular user can do themselves are fine. Use personal tokens, or reach the tool through Claude MCP via the "Claude bridge" (`docs/fork/ROADMAP.md`, Track C).
   - How to add an integration: `PollerPlugin` in `plugins/poller.py`, using `plugins/builtin/pagerduty.py` as the template. Add defaults to `DEFAULT_CONFIG` in `config.py`, and add new columns to `_ensure_new_columns` in `app.py`. Settings UI is generated from `get_config_schema()`.
   - Test and lint commands, and the `maiko up` run command.
   - Append-only etiquette for the shared files: `config.py`, `app.py`, `api/client.js`.
3. Copy the approved roadmap into `docs/fork/ROADMAP.md`. Josh will paste it in, or you can ask for it.
4. Add `docs/fork/WORK_MACHINE.md` with the deploy loop: on the work machine run `git pull && make install && maiko up`. Config lives in `~/.maiko/`.
Commit, then open a PR.
```

### 0.2 Access discovery (Josh, on the work machine, about 30 min)

This is a checklist, not an agent task, though work Claude can help with item 1. Record **only yes/no answers and tool-name patterns** in `docs/fork/ACCESS.md`. Never record secrets.

1. Paste this to work Claude: *"List every MCP server and tool you have access to, grouped by server, with the exact tool names. For Slack, Datadog, Fullstory and Google Calendar, say which tools are read-only."* Then run `claude -p "list your MCP tools" --output-format json` from a terminal. That confirms connectors also load headlessly, which C1 depends on.
2. Jira: create a token at id.atlassian.com → Security → API tokens, then test with `curl -u you@company:TOKEN https://<site>.atlassian.net/rest/api/3/myself`.
3. Google Calendar: go to Settings → your calendar → Integrate calendar and check whether "Secret address in iCal format" is present. An admin may have disabled it.
4. Datadog: Personal settings → Application keys (can you create one?). Organization settings → API keys (can you view or create one?). Note your site (us1, us3, us5, eu1, ...).
5. Fullstory: Settings → API keys (can you create one, and at what role?).

### 0.3 Repair the upstream test suite and lint (any time after 0.1, parallel with everything)

```markdown
Upstream left the test suite and lint broken. `docs/fork/BASELINE.md` lists 2 collection errors, 38 failing tests and 82 lint errors. Most come from tests that still import or patch code upstream deleted ("Rip dead code ..." commits), for example `brain.pupdates.auto_investigate` and `brain.awareness.conflicts.UnionFind`.
- For each failing test, use `git log -S` to find out whether the code under test was removed or moved. If it moved, update the test. If it was deliberately removed, delete the test. Never "fix" a test by weakening a real assertion about live behavior. If a test exposes a real bug, fix the bug in its own commit.
- Fix the frontend lint errors (`npm run lint`) mechanically. Make no behavior changes.
- End state: `pytest` and `npm run lint` are fully green. Update `docs/fork/BASELINE.md` to say so, and update the "no new failures" rule in `CLAUDE.md` to "all green".
- Keep this PR free of feature work. It touches many test files, so merge it quickly.
```

---

## Track B: Jira

### B1 Tracker abstraction (refactor; no behavior change)

```markdown
Goal: decouple tasks and projects from Linear so Jira can plug in. There should be no user-visible behavior change for Linear.

- Introduce `src/planet_maiko/plugins/trackers.py` with an `IssueTracker` interface:
  - `name`
  - `create_issue(task, description, **opts)`
  - `transition(task, state_type)` where state_type is "completed" or "canceled"
  - `fetch_projects()`
  - `import_issues()`
  - a registry `get_active_tracker()` driven by a new config key `tracker.active` ("linear" | "jira" | "none", default "none")
- Make Linear implement it. Wrap the existing static helpers in `plugins/builtin/linear.py` and `plugins/clients/linear_client.py`.
- Generalize how tasks link to issues. Write `task.extra["tracker"] = {"kind", "id", "key", "url", "sync_close"}`. Keep reading the legacy `linear_*` keys, with a read shim plus a one-time startup backfill in `app.py`.
- Replace the Linear-specific call sites with tracker calls:
  - `api/tasks.py`: `_maybe_push_close_to_linear` becomes `_maybe_push_close_to_tracker`. Add `POST /tasks/<id>/tracker` and keep `/linear` as an alias.
  - `api/projects.py`, `brain/overview.py`, and `brain/automations/*`.
- Frontend: rename `LinearCreateModal.jsx` to `TrackerCreateModal.jsx`, with labels driven by the active tracker's name. Update `TaskCard.jsx`, `Tasks.jsx` and `api/client.js` to match. Hide tracker buttons when `tracker.active` is "none".
- Add pytest coverage for the shim and for close-sync dispatch.
```

### B2 Jira read path (poller)

```markdown
Prerequisite: B1 is merged. Build a Jira Cloud poller that needs no admin rights: REST API v3 with Basic auth (email + personal API token).

- `plugins/clients/jira_client.py` with search via JQL (`/rest/api/3/search/jql`, paginated), `myself`, issue get, comments, transitions list, and project list.
- `plugins/builtin/jira.py` as a `PollerPlugin`. Model it on `pagerduty.py` and `linear.py`.
  - Config:
    - `site` (https://x.atlassian.net), `email`, `api_token` (secret), `poll_interval_minutes` (15)
    - `jql_assigned`, default `assignee = currentUser() AND statusCategory != Done`
    - `jql_watching`, optional
    - `project_keys` (list)
  - Setup action: "Test connection" calls `myself`.
  - Pupdates, each with a stable `source_id`:
    - `jira_assigned` (issue newly assigned)
    - `jira_status_changed`
    - `jira_mentioned` (ADF body or comment mentioning the user's accountId)
    - `jira_comment` (new comment on a watched issue)
    - `jira_due_soon`
    - `jira_sprint_started` (if the board/sprint fields are present; skip gracefully otherwise)
  - Priority mapping: Highest/High → urgent/high, Medium → normal, Low/Lowest → low.
  - Write a small ADF-to-markdown helper for bodies.
  - `_after_sync`: sync Jira status onto linked tasks, mirroring `LinearPlugin.sync_statuses`.
- Register it in the builtin plugin list and `DEFAULT_CONFIG` (disabled by default). Add pupdate types to `pupdate_types.py`.
- Tests: mock HTTP with recorded JSON fixtures and invented data, then check the pupdate shapes, dedup, and ADF parsing.
```

### B3 Jira write path and making Jira the default

```markdown
Prerequisite: B2 is merged. Implement `IssueTracker` for Jira:
- `create_issue`: project key, issue type (configurable, default Task), summary, ADF description, priority, and an optional epic/parent.
- `transition`: list the issue's transitions and pick the one whose target status category is Done (for "completed") or a configurable "canceled" status name.
- `import_issues`: create Maiko tasks from the assigned JQL.
- `fetch_projects`: Jira epics you own, mapped to Maiko Projects with `source_type="jira"`.
- Add a Jira project and issue-type picker to `TrackerCreateModal`, plus a "Sync close to Jira" toggle on tasks.
- Set `tracker.active` to "jira" in `DEFAULT_CONFIG`. Hide Linear from the setup wizard and Settings unless `linear.enabled` is true. Don't delete the Linear code.
- Tests for transition selection and payload construction.
```

---

## Track C: Claude bridge (data from MCP-only sources)

### C1 Claude bridge framework

```markdown
Problem: some sources (Slack, and possibly Calendar, Datadog and Fullstory) can only be reached through MCP connectors on the user's work Claude, with no admin approval. Build a generic "bridge" that runs headless Claude with those MCP tools and turns its structured output into dashboard data.

- `src/planet_maiko/plugins/bridge.py`: a `BridgePlugin(MaikoPlugin)` base with interval scheduling. Copy the throttle from `plugins/poller.py`.
  - Subclasses provide `build_prompt(since, config)`, `allowed_tools(config)` and `ingest(result)`.
  - The runner calls the existing headless runtime (`agents/runtimes/claude_code.py` `send_json`, or `send` with `--output-format json`), passing ONLY an explicit allowlist of READ-ONLY MCP tools. Never use skip_permissions. No Bash, Write or Edit.
  - The prompt demands a strict JSON schema: `{items:[{kind:"proposal"|"update"|"memo"|"task_update", source_id, title, body, url, priority, task_ref?, ...}]}`. Validate it, and drop invalid items with a log entry.
  - `ingest` creates pupdates and proposals through the same code paths as `POST /api/pupdates` and `POST /api/proposals` (`api/pupdates.py`). Dedup comes from `source_id`.
- Track a watermark (last successful run time) per bridge, persisted in a small `bridge_runs` table: start, end, status, item counts, error, and cost if available.
- API: `POST /api/bridges/<name>/run` (run now, async) and `GET /api/bridges` (status and history).
- UI: a "Sources" section in Settings that lists bridges with enabled, interval, last run, a "Run now" button, and the latest error.
- Add a config option `bridge.claude_bin` and `bridge.model` (default to a cheap, fast model).
- Tests: stub the runtime and check schema validation, dedup, the watermark, and that the allowlist never includes write tools. Write tools are matched by name patterns like `send`, `post`, `create`, `update`, `delete`, `react`.
- Document in `docs/fork/BRIDGE.md` how to find your MCP tool names (`claude -p "list your MCP tools"`).
```

### C2 Slack sweep

```markdown
Prerequisite: C1 is merged. Implement `SlackBridge(BridgePlugin)` in `plugins/builtin/slack_bridge.py`.
- Config:
  - `enabled`, `interval_minutes` (30), `tool_pattern` (glob of read-only Slack MCP tool names, configurable)
  - `channels` (list of names to scan), `include_dms` (true), `include_mentions` (true)
  - `lookback_hours_max` (24), `my_slack_handle`
  - `ignore_channels`, `ignore_bots` (true)
- Prompt (store it as `prompts/slack-sweep.md`). Since the watermark, find messages that:
  - (a) ask the user to do something, or
  - (b) mention or DM the user and need a reply, or
  - (c) discuss a Jira key or PR that already has a dashboard task.
  - Output: proposals for (a), memo-type updates for (b), and `task_update` items for (c), with the Jira key or PR URL as `task_ref`.
  - Include the Slack permalink as `url`. Use `channel_id:ts` as `source_id`.
  - Instruct it never to send, react or post.
- Include current open tasks (title, Jira key, PR URL) in the prompt so the model can match (c). Use `ingest` to attach `task_update` items as notes or activity on the matched task.
- Add a "Sweep Slack now" button to the Home page next to the memos.
- Tests with canned bridge JSON.
```

### C3 Google Calendar

```markdown
The existing iCal poller (`plugins/builtin/calendar.py`) already parses ICS and meeting links. Make it first-class for Google Calendar without OAuth:
- Settings help text and setup wizard copy: walk the user through Google Calendar → Settings → [calendar] → Integrate calendar → "Secret address in iCal format". Support several URLs with per-calendar labels and colors.
- Check Google-specific ICS quirks:
  - recurring events with EXDATE/RECURRENCE-ID overrides
  - all-day events
  - declined events, if the attendee PARTSTAT for the user's email is present. Hide declined events, with a config toggle.
  - Google Meet links in `X-GOOGLE-CONFERENCE` / description
  - timezones
- Add tests with an invented Google-style ICS fixture.
- Fallback (only if `docs/fork/ACCESS.md` says the secret iCal address is disabled): add `GoogleCalendarBridge(BridgePlugin)` that uses the read-only Google Calendar MCP tools to fetch today's and tomorrow's events. It should emit them in the same shape the calendar plugin produces, so the Home page needs no changes.
```

---

## Track D: Metrics and prod errors

### D1 Metrics store and Metrics page

```markdown
Build a source-agnostic metrics layer that Datadog and Fullstory will feed.
- Models:
  - `MetricSeries`: id, source, key, label, unit, direction ("up_good"/"down_good"), config JSON
  - `MetricPoint`: series_id, ts, value
  - `MetricRule`: series_id, comparator, threshold, window, severity, enabled, cooldown_minutes
- A helper `record_metric(source, key, value, ts, label=None, unit=None)` for plugins and bridges to call.
- Rule evaluation in a brain-cycle phase. On a breach, emit a `metric_breach` pupdate (actionable, with priority from severity, and a `source_id` that includes the rule and window so repeats dedupe). Automations can then turn it into a task (F1 seeds that rule).
- API:
  - `GET /api/metrics` (series with recent points)
  - `GET /api/metrics/<id>?range=24h|7d|30d`
  - CRUD for rules
- Frontend: a new "Metrics" page in the sidebar showing tiles with the current value, delta versus the prior period, and an inline-SVG sparkline (no new chart dependency). Add a range switcher and a per-series rule editor. Add a small "Metrics at a glance" card on Home that shows only series in breach.
- Retention: prune points older than 90 days in the existing shutdown/prune path.
- Tests for rule evaluation, cooldown and dedup.
```

### D2 Datadog (prod errors, then metrics)

```markdown
Prerequisites: D1 is merged; read `docs/fork/ACCESS.md` to choose the API or MCP path.
API path: `plugins/clients/datadog_client.py` and `plugins/builtin/datadog.py` (`PollerPlugin`).
- Config:
  - `site` (e.g. datadoghq.com, us5.datadoghq.com), `api_key` (secret), `app_key` (secret), `poll_interval_minutes` (5)
  - `monitor_tags` (e.g. team:x, service:y), `services` (list)
  - `error_tracking` (bool), `metric_queries` (list of {key, label, query, unit})
- Pupdates:
  - `datadog_monitor_alert` / `datadog_monitor_warn` for monitors in Alert/Warn matching the tags. Use `source_id` = monitor id + group + triggered timestamp. Map priority: P1/P2 → urgent, else high.
  - `datadog_monitor_recovered`: auto-dismiss the matching alert pupdate.
  - `datadog_error_issue` for new or regressed Error Tracking issues on the configured services, if the endpoint is available to the key.
  - `datadog_incident` for active incidents, if accessible.
- Metrics: for each `metric_queries` entry, query timeseries (`/api/v1/query`) and call `record_metric("datadog", key, ...)`.
- Setup action: "Test connection" calls `/api/v1/validate`.
MCP path (if keys aren't available): `DatadogBridge(BridgePlugin)` with the same outputs via read-only Datadog MCP tools.
Tests with invented fixtures.
```

### D3 Fullstory (analytics metrics)

```markdown
Prerequisites: D1 is merged; read `docs/fork/ACCESS.md`.
First, read Fullstory's current public API docs (developer.fullstory.com) and pick endpoints that work with a non-admin API key. Write the findings to `docs/fork/FULLSTORY.md` before coding.
Goal: product-health metrics for configured segments or funnels. Examples: error clicks, rage clicks, dead clicks, conversion on a key flow, session counts. Record them with `record_metric("fullstory", key, ...)`. Proposed default rules (disabled until configured):
- error-click rate up more than X% day over day → high
- a key funnel's conversion down more than Y% → high
API path: `plugins/clients/fullstory_client.py` and `plugins/builtin/fullstory.py`, with a config list of `{key, label, segment_id|query, metric}`. Exports are async, so handle them with polling across brain cycles rather than blocking.
MCP path: `FullstoryBridge(BridgePlugin)` asks the Fullstory MCP for the same metrics in the bridge JSON schema, extended with a `kind:"metric"` item that `ingest` routes to `record_metric`. Add that item type in C1's validator.
Each breach pupdate links to the Fullstory segment or session URL so the action item is one click from evidence.
```

---

## Track E: Look and feel (calm and woodland)

### E1 Centralize UI copy and calm the voice

```markdown
Goal: a calm, neutral product voice with light warmth, and every user-facing string in one place so the final product name is a one-line change.
- Create `frontend/src/copy.js` exporting `APP_NAME` (placeholder "Grove"), `HOST_NAME` (placeholder "Host"), and a nouns map:
  - pack → "Crew" (placeholder)
  - pupdates → "Updates"
  - Pack Insights → "Retro"
  - Ask Maiko → `Ask ${HOST_NAME}`
  - and so on
  Replace hardcoded user-facing strings across `frontend/src/pages` and `frontend/src/components`: titles, empty states, toasts, tooltips, wizard text, ConceptsModal. Mirror the backend-visible strings (overview headings, CLI help text shown to the user) in `src/planet_maiko/copy.py`. DO NOT rename code identifiers, routes or DB fields.
- Remove gimmick flavor text: space and planet references, dog puns, "pupdate" in the UI, and jokey empty states. Replace them with short, plain, friendly copy.
- Rewrite `prompts/voice.md` as a calm, concise guide. The host is a gentle woodland creature (species TBD): warm, brief, observational, an occasional small nature image at most, never theatrical, informative before funny. Update `maiko-chat.md`, `home-overview.md` and `checkin.md` to match, and keep their data contracts unchanged.
- Delete the extra pages `docs/testimonials.html`, `docs/popularity.html` and `docs/sludge.html`. Rewrite `README.md` briefly for the fork, crediting the original author and keeping the LICENSE.
```

### E2 Natural, neutral palette

```markdown
Prerequisite: E1 is merged. Replace the "Cosmic" palette in `frontend/src/index.css` `:root`, keeping every token name.
- Default theme "Oak & Oat" (light): warm off-white/oat backgrounds, bark-brown text, moss green primary (the `--pink` token slot), muted slate-blue secondary (`--blue`), and ochre/rust/clay for high/urgent. Low saturation, no neon, no glows.
- Dark theme "Night Forest": deep spruce/charcoal backgrounds, parchment text, and the same accents desaturated.
- Check WCAG AA contrast for text and badges in both themes. Add a tiny script or test that checks the token pairs.
- Update the built-in themes in `src/planet_maiko/themes/__init__.py` and the fallback maps in `frontend/src/utils/themes.js` (`WORLD_TOPBAR_GRADIENT`, `WORLD_PANE_BG`). Remove neon gradients and glow box-shadows sitewide (grep for `glow`, `box-shadow` with bright colors, and `text-shadow`).
- Keep the pixel font (`--font-display`). Keep Atkinson Hyperlegible for body text.
- Weather and seasons may stay. Retint the weather overlay particles to match.
- World backgrounds: until new art arrives, set `world_background` default to "none" and use a subtle paper or linen texture. CSS only, no image.
- Take before and after screenshots of Home, Tasks, Crew and Settings in both themes, and put them in the PR.
```

### E3 Woodland creature roster

```markdown
Prerequisite: E1 is merged. Replace the space-dog archetypes in `src/planet_maiko/data/cards/cards.yaml` with about 14 woodland archetypes, keeping the schema. Suggested roster: Red Fox, Badger, Barn Owl, Hedgehog, Hare, Fawn, River Otter, Raccoon, Mole, Red Squirrel, Wren, Beaver, Toad, and Moth (rare). Give each:
- a calm `tagline`
- a `bio_seed` that nudges naming toward natural or folk names and an unhurried, competent demeanor
- a rarity and a `vibe`
- Keep rarity cosmetic.
- Delete the old dog card and avatar PNGs in `frontend/public/{cards,avatars}` and `docs/cards`. Make sure the procedural SVG fallback renders something tasteful in the new palette: a simple silhouette or monogram on a muted tile. Update that fallback in `CardArt.jsx`/`CardAvatar.jsx`.
- Existing agent profiles store `avatar` = old card id. Add a startup migration that remaps old ids to new ones deterministically, so nothing renders broken.
- Strip dog/space language from the agent bio-generation and profile prompts (grep `prompts/` and `agents/profiles.py`, `agents/cards.py`).
```

### E4 Host character and art pass (blocked on Josh's inspiration)

```markdown
Josh will provide inspiration images or references for the woodland style in `docs/fork/inspiration/`. Using them:
- Decide the host species and name with Josh, then set `HOST_NAME` and `APP_NAME` in `copy.js` and `copy.py`.
- Replace the `frontend/public/sprites/maiko-*.png` states (avatar, greeting, sitting, sleeping, proud, yawn, walk, ...) with the new host's sprites. Keep the filenames as they are, or add a mapping in one place.
- Commission or generate the archetype card and avatar art for the E3 roster, sized like the originals.
- Replace the `world-*.svg` scenes with woodland scenes (forest morning, day, dusk, night), and re-enable them as theme options.
- Replace the app icon (`frontend/public/icon.svg`, `src-tauri/icons`) and the favicon.
```

---

## Track F: Glue (after B2, C2, D2)

### F1 Default automations and the Home overview

```markdown
- Seed default automations (`brain/automations/seeding.py`):
  - `datadog_monitor_alert` (urgent) → create an urgent task plus a memo, linking the monitor.
  - `metric_breach` → create a task with evidence links.
  - Slack proposals → stay as proposals. Never auto-create a task from Slack.
  - `jira_assigned` → create a task linked to the issue, if one isn't already linked.
  - PagerDuty stays as is.
  Remove the Linear-specific seeds unless `linear.enabled` is true.
- Update `brain/overview.py` and `prompts/home-overview.md` so the morning narrative covers:
  - Jira (assigned, in progress, blocked)
  - Slack asks waiting on you
  - Datadog alerts
  - metric breaches
  - today's meetings
  Keep it in the E1 calm voice.
```

### F2 Setup wizard and `maiko doctor`

```markdown
- Rework `SetupWizard.jsx` steps: Name/timezone → GitHub → Jira → Google Calendar → Slack bridge (detect MCP tools by running a test bridge call) → Datadog → Fullstory → PagerDuty. Every step is skippable.
- Add a `maiko doctor` CLI command (`cli/admin_cmds.py`). It runs each enabled integration's "Test connection" setup action and a dry-run of each bridge, then prints a pass/fail table. Expose the same checks in Settings → System health.
```

### F3 Work-machine update loop

```markdown
- Add a `make update` target: `git pull --ff-only && pip install -e . && (cd frontend && npm install)`, then print "restart with maiko up".
- Show the running git SHA in the UI footer, so it's obvious which build the work machine is running.
- Finish `docs/fork/WORK_MACHINE.md`:
  - first-time setup
  - where config and secrets live (`~/.maiko/config.yaml`, never the repo)
  - how to back up `~/.maiko`
  - how to report a bug back to the personal machine: run `maiko doctor` and paste the output, scrubbed.
```

---

## Verification

- **Per step:** `pytest`, then `cd frontend && npm run lint && npm run build`. New plugins need fixture-based tests with invented data, never real company payloads.
- **Personal machine (no company access):** `maiko up`. Integrations are checked against fixtures or mocked clients. Run C1 with a stub runtime. Visual steps include screenshots in both themes.
- **Work machine (end to end, after `make update`):**
  1. `maiko doctor` is all green.
  2. A Jira issue assigned to you appears as an update, then as a task. Closing the task transitions the issue when "sync close" is on.
  3. "Sweep Slack now" produces proposals with permalinks, and nothing is ever posted to Slack. Check the bridge allowlist in the run log.
  4. Today's Google Calendar meetings show on Home with join links.
  5. A Datadog monitor in Alert creates an urgent task. Recovery dismisses its alert update.
  6. A Fullstory or Datadog metric appears on the Metrics page. A temporary low threshold produces a breach action item.
- **Open decisions for Josh:**
  - final app and host name (E4)
  - crew noun ("Crew"/"Burrow"/"Den")
  - woodland art inspiration (E4)
  - the API-vs-MCP choice per source, from 0.2
