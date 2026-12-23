# Garmin Health Report Technical Architecture

<div align="center">
  <a href="Garmin_Health_Report_Technical_Doc.md"><strong>简体中文</strong></a> ·
  <strong>English</strong>
  <br/>
  <a href="README.en.md">Back to project homepage</a>
</div>

<br/>

This document explains the technical architecture, runtime behavior, module boundaries, and core APIs of `Garmin Health Report`. It also provides implementation paths for extending report templates, data metrics, model integrations, and console functionality.

> This document describes the current source implementation, not an unimplemented roadmap. The project is intended for a local machine or trusted network and should not be exposed directly to the public internet.

---

## 1. Project Positioning & Core Mechanisms

### 1.1 Project positioning

This project is a personal health data engine for Garmin watch users. It retrieves health and activity data through Garmin Connect and uses DeepSeek, Claude, OpenAI, or Gemini to produce structured daily health reports, morning health briefs, and 7 / 14 / 30-day trend reports. It supports local storage, historical review, and automated Feishu delivery.

### 1.2 Core mechanisms

- **Data-driven:** `garth` authenticates with Garmin Connect and retrieves raw JSON data, while `core/garmin.py` normalizes health, recovery, training, and activity metrics.
- **Template-driven analysis:** YAML templates define report roles, sections, variables, and output constraints. `core/report.py` inserts real data and calls the model section by section, reducing structural drift caused by unconstrained generation.
- **Unified multi-model routing:** `core/llm.py` abstracts provider-specific SDKs and APIs, allowing each report to use any configured model.
- **Single-process, dual-thread desktop architecture:** The main thread runs `rumps` for the macOS menu-bar entry point, while a background daemon thread runs Flask for the local web console and APIs.
- **Scheduled background automation:** `APScheduler`'s `BackgroundScheduler` handles morning, daily, and weekly jobs. The weekly schedule always generates a seven-day trend report; other periods can be generated manually through the console or API.
- **Separation of code and user data:** Configuration, databases, reports, and logs are written to user directories rather than the source tree, simplifying upgrades, backups, and packaging.

---

## 2. Project Structure & Modules

```text
garmin-health-report/
├── README.md / README.en.md          # Chinese and English project homepages
├── main.py                           # Entry point: environment, scheduler, Flask, and rumps
├── config.yaml                       # Default template; active configuration lives in the user directory
├── requirements.txt                  # Python dependencies
│
├── templates/                        # AI prompt and report-structure templates (YAML)
│   ├── daily_default.yaml            # Daily health report
│   ├── morning_greeting.yaml         # Morning health brief
│   └── trend_weekly.yaml             # Trend report
│
├── core/                             # Core business logic
│   ├── db.py                         # SQLite schema, historical data, and report persistence
│   ├── garmin.py                     # Garmin authentication, collection, and metric preparation
│   ├── llm.py                        # Unified multi-model API wrapper
│   ├── report.py                     # Variables, generation, and persistence for daily / trend reports
│   └── greeting.py                   # Lightweight morning data and health briefs
│
├── sync/                             # Output and delivery
│   ├── feishu.py                     # Feishu formatting, summary extraction, and webhook delivery
│   └── local.py                      # Local Markdown / HTML rendering and storage
│
├── web/                              # Local console service
│   ├── app.py                        # Flask pages, routes, and APIs
│   └── templates/
│       └── index.html                # Single-page console: UI, charts, settings, and templates
│
├── docs/assets/                      # README hero and console illustration
├── Garmin_Health_Report_Technical_Doc.md
└── Garmin_Health_Report_Technical_Doc.en.md
                                      # Chinese and English technical architecture guides
```

---

## 3. Core Runtime Lifecycle

### 3.1 Environment initialization

1. `main.py` determines whether the application is running from source or a packaged bundle and resolves the resource directory.
2. On macOS, user data is stored in `~/Library/Application Support/GarminHealthReport/` and logs in `~/Library/Logs/GarminHealthReport/`. Other systems fall back to `~/.garmin-health-report/`.
3. If the user directory has no `config.yaml`, the default configuration is copied from the project resources.
4. The YAML configuration is loaded and the SQLite schema is initialized.

### 3.2 Service startup

1. The configuration is injected into the Flask module.
2. Scheduled jobs are registered according to `greeting.morning` and `sync.feishu`.
3. Flask starts on a background daemon thread using `app.port`, which defaults to `8080`.
4. Optionally, a background thread opens the browser after a short delay.
5. The main thread starts `rumps.App`, showing the `📈 Garmin` menu-bar item with **打开控制面板 (Open Dashboard)** and **退出 (Quit)** actions.

### 3.3 Report-generation pipelines

**Daily health report:**

```text
Target date → Garmin data collection → SQLite persistence → Template variables
→ Load daily_*.yaml → Call the selected model section by section → Assemble Markdown
→ Save report history → Save a local file according to configuration
```

**Trend report:**

```text
Read N days of local health history and activities → Build trend table, period statistics, and weight note
→ Load trend_*.yaml → Call the selected model section by section → Assemble Markdown
→ Save report history → Save a local file according to configuration
```

Trend analysis depends on local historical data and does not automatically recollect every missing date. Use `/api/sync_history` or the console's historical-sync function to establish a baseline first. Historical sync itself does not call an AI model.

### 3.4 Shutdown

When the user selects **退出 (Quit)**, the application sends `SIGTERM` to the current process, terminating the main process and its background daemon threads—including Flask and the scheduler—so the service does not continue occupying the port.

---

## 4. Backend API Reference (`web/app.py`)

The frontend communicates with Flask through `fetch`. These endpoints serve the local console and secondary development; they are not a public API with complete authentication.

### 4.1 Report & data endpoints

| Method and path | Purpose | Key parameters / response |
|:---|:---|:---|
| `GET /api/reports` | Retrieve the 50 most recent historical reports | Returns fields such as report ID, date, type, preview, and model |
| `GET /api/report/<id>` | Retrieve one report | Returns the full Markdown content and metadata |
| `GET /api/trend?days=N` | Query N days of structured health data | Defaults to 30 days; supplies the Chart.js trend charts |
| `GET /api/activities?days=N` | Query N days of activity records | Defaults to 30 days |
| `POST /api/generate` | Generate a daily or trend report | `type`, `date`, `days`, `model`, `template` |
| `POST /api/sync_history` | Backfill historical data without generating an AI report | `days`, `date`; collects and stores each day backwards from the target date |
| `POST /api/greeting/morning` | Generate a morning health brief | `model`, `push_feishu`; delivery also depends on the Feishu configuration |

Example daily-report request for `POST /api/generate`:

```json
{
  "type": "daily",
  "date": "2026-04-06",
  "model": "deepseek",
  "template": "daily_default.yaml"
}
```

Example trend-report request:

```json
{
  "type": "trend",
  "days": 7,
  "model": "deepseek",
  "template": "trend_weekly.yaml"
}
```

Template filenames are corrected according to report type: daily reports use `daily_*.yaml`, and trend reports use `trend_*.yaml`. The manual-generation endpoint saves a local copy according to `sync.local`; scheduled Feishu delivery for daily and trend reports is handled separately by the scheduler.

### 4.2 Template, configuration & connection-test endpoints

| Method and path | Purpose | Notes |
|:---|:---|:---|
| `GET /api/template/<filename>` | Read the raw YAML template | Returns 404 when the file does not exist |
| `PUT /api/template/<filename>` | Validate and save a YAML template | Body: `{"content": "..."}`; invalid YAML is not saved |
| `GET /api/settings` | Read the current in-memory configuration | May contain passwords, API keys, or webhooks; use only locally |
| `PUT /api/settings` | Merge and save configuration | Updates in-memory configuration and overwrites `config.yaml` in the user directory |
| `POST /api/garmin/test` | Test Garmin authentication | Parameters: `email`, `password`, `is_cn`; saved values are used when omitted |
| `POST /api/test_push` | Test Feishu or morning-message delivery | `type` is `feishu` or `morning`; requires a valid webhook |

The settings endpoint merges only known top-level domains: `garmin`, `llm`, `schedule`, `sync`, `report`, `greeting`, and `app`.

### 4.3 Data-management & cleanup endpoints

**`GET /api/data/stats`**

Scans the application data locations and returns estimated sizes in MB for the SQLite database, local reports, and logs:

```json
{
  "ok": true,
  "db_size": "2.50",
  "reports_size": "0.15",
  "logs_size": "1.20",
  "path": "..."
}
```

**`POST /api/data/cleanup`**

Request body: `{"type": "reports" | "logs" | "db"}`.

| Type | Actual behavior | Risk |
|:---|:---|:---|
| `reports` | Deletes `.md` and `.html` reports whose modification time is more than 30 days ago | Deleted local files cannot be restored through the API |
| `logs` | Truncates matching `*.log*` files | Log history is lost |
| `db` | Closes the connection, deletes `health.db`, and recreates empty tables | **Destructive: health data and report history in the database are reset** |

---

## 5. Developer Modification Guide

| Modification goal | Recommended path |
|:---|:---|
| **Change report layout, analytical focus, or tone** | Start with `system_role`, section `prompt`, grouping, and output constraints in `templates/*.yaml`; Python changes are usually unnecessary |
| **Add a Garmin metric** | Collect and normalize it in `core/garmin.py`; update the schema, writes, and queries in `core/db.py`; expose it as a template variable in `core/report.py` or `core/greeting.py`; add migration logic where necessary |
| **Replace or add a model provider** | Add unified invocation and availability handling in `core/llm.py`; add the corresponding fields to configuration merging in `web/app.py` and the settings UI in `web/templates/index.html` |
| **Change trend charts or console interactions** | Edit `web/templates/index.html`; charts use Chart.js, with data primarily from `/api/trend` and `/api/activities` |
| **Change local reports or Feishu delivery** | Edit `sync/local.py` and `sync/feishu.py` respectively; shared scheduled-delivery dispatch is in `main.py` |
| **Add a backend API** | Register the route in `web/app.py`, keep JSON error structures consistent, and update both language versions of this document |

### Pre- and post-change checklist

1. **Missing data:** New metrics must support null values. Missing data must not be treated as `0` or invented by a model.
2. **Template compatibility:** Check variable names, conditional sections, YAML syntax, and `daily_` / `trend_` filename prefixes.
3. **Database compatibility:** When changing fields, account for both new-database initialization and upgrades for existing user databases.
4. **Credential safety:** Never commit real `config.yaml` files, tokens, API keys, webhooks, databases, reports, or logs.
5. **Network boundary:** Flask currently listens on `0.0.0.0` but does not include complete public-network authentication and hardening. Use it only on a local machine or trusted network, including during development.
6. **Documentation synchronization:** When endpoints, configuration, or module responsibilities change, update both READMEs and both technical guides together.

---

*Last updated: 2026-12-24*
