<a id="readme-top"></a>

<div align="center">
  <a href="README.md"><strong>简体中文</strong></a> ·
  <strong>English</strong>

  <br/><br/>

  <img src="docs/assets/header.svg" alt="Garmin Health Report — AI-powered health intelligence" width="100%"/>

  <br/><br/>

  <a href="https://github.com/mcpvp1-macau/garmin-health-report/stargazers">
    <img src="https://img.shields.io/github/stars/mcpvp1-macau/garmin-health-report?style=flat-square&color=C7F464&label=STARS&labelColor=202623&logo=github" alt="GitHub stars"/>
  </a>
  <a href="https://github.com/mcpvp1-macau/garmin-health-report/network/members">
    <img src="https://img.shields.io/github/forks/mcpvp1-macau/garmin-health-report?style=flat-square&color=63E6BE&label=FORKS&labelColor=202623&logo=github" alt="GitHub forks"/>
  </a>
  <a href="https://github.com/mcpvp1-macau/garmin-health-report/issues">
    <img src="https://img.shields.io/github/issues/mcpvp1-macau/garmin-health-report?style=flat-square&color=FF8A6A&label=ISSUES&labelColor=202623" alt="GitHub issues"/>
  </a>
  <a href="https://github.com/mcpvp1-macau/garmin-health-report/commits/main">
    <img src="https://img.shields.io/github/last-commit/mcpvp1-macau/garmin-health-report?style=flat-square&color=D8F8AD&label=LAST%20COMMIT&labelColor=202623" alt="Last commit"/>
  </a>
  <br/>
  <img src="https://img.shields.io/badge/PYTHON-3.12%20RECOMMENDED-111714?style=flat-square&logo=python&logoColor=C7F464" alt="Python 3.12 recommended"/>
  <img src="https://img.shields.io/badge/PLATFORM-macOS-111714?style=flat-square&logo=apple&logoColor=63E6BE" alt="macOS"/>
  <img src="https://img.shields.io/badge/STORAGE-LOCAL--FIRST-111714?style=flat-square&logo=sqlite&logoColor=C7F464" alt="Local-first storage"/>
  <img src="https://img.shields.io/badge/AI-4%20PROVIDERS-111714?style=flat-square&logo=openai&logoColor=FF8A6A" alt="Four AI providers"/>

  <br/><br/>

  <table>
    <tr>
      <th width="33%">DISCOVER</th>
      <th width="33%">BUILD & USE</th>
      <th width="33%">COMMUNITY</th>
    </tr>
    <tr>
      <td align="center">
        <a href="#overview">01 · Overview</a><br/>
        <a href="#features">02 · Core Features</a><br/>
        <a href="#reports">03 · Report System</a><br/>
        <a href="#data">04 · Data Coverage</a><br/>
        <a href="#architecture">05 · Architecture</a><br/>
        <a href="#stack">06 · Tech Stack</a>
      </td>
      <td align="center">
        <a href="#quickstart">07 · Quick Start</a><br/>
        <a href="#automation">08 · Automation</a><br/>
        <a href="#structure">09 · Project Structure</a><br/>
        <a href="#privacy">10 · Privacy & Security</a><br/>
        <a href="#faq">11 · FAQ</a>
      </td>
      <td align="center">
        <a href="#contributing">12 · Contributing</a><br/>
        <a href="#contributors">13 · Contributors</a><br/>
        <a href="#license">14 · License</a><br/>
        <a href="#acknowledgements">15 · Acknowledgements</a><br/>
        <a href="Garmin_Health_Report_Technical_Doc.en.md">Technical Guide ↗</a>
      </td>
    </tr>
  </table>
</div>

<br/>

> **Turn raw Garmin metrics into health guidance you can actually understand and act on every day.**<br/>
> Sleep, HRV, Body Battery, training load, and performance should tell one connected story—not remain isolated numbers.

<a id="overview"></a>
## 01 · Overview

### 01.1 Positioning · From raw Garmin data to personal health intelligence

**Garmin Health Report is more than an automated daily health report. It is a personal health data engine that runs between Garmin Connect and multiple AI models.**

It translates scattered, technical metrics—sleep, HRV, heart rate, Body Battery, stress, training load, body composition, and activity details—into **personal health intelligence with context, priorities, trends, and actionable next steps**.

> **Garmin data should do more than record your body. It should help explain your body.**<br/>
> From raw data to health semantics. From daily fluctuations to long-term trends. From seeing a problem to knowing what to do next.

### 01.2 The Problem · Garmin users have plenty of data, but not enough answers

Garmin Connect captures an enormous range of metrics. More data, however, does not automatically produce more clarity. The real friction often comes from these disconnects:

| Real-world pain point | How the data engine responds |
|:---|:---|
| **Metrics live in silos.** Sleep, HRV, stress, and training are viewed separately, making it difficult to understand your overall state. | Brings multidimensional health and activity data into one analytical context so metrics can inform one another. |
| **Numbers are visible, but their meaning is not.** You may know your HRV is 58 without knowing what that means relative to your own baseline. | Uses historical data, metric relationships, and template constraints to translate values into clear health language. |
| **Daily snapshots are easy; long-term patterns are not.** Day-to-day noise can obscure meaningful changes in recovery and training load. | Builds a local health memory and 7 / 14 / 30-day views to surface sustained improvements, abnormal changes, and potential risk signals. |
| **Generic AI advice lacks personal context.** Broad training suggestions cannot account for how you slept last night or how well you recovered today. | Grounds every prompt in real Garmin data so analysis is built around your body and your activity history. |
| **Manual reviews are hard to sustain.** Exporting, copying, prompting, and archiving create friction at every step. | Automates collection, analysis, storage, and Feishu delivery, turning health reviews into a dependable daily workflow. |

### 01.3 The Engine · Five layers, five leaps in value

<div align="center">
  <strong>COLLECT</strong> → <strong>ORGANIZE</strong> → <strong>UNDERSTAND</strong> → <strong>REMEMBER</strong> → <strong>ACT</strong>
</div>

<br/>

| Engine layer | What happens inside | What you receive |
|:---|:---|:---|
| **Data Perception** | Connects to Garmin Connect through `garth` and collects daily health, recovery, training, and activity data. | Scattered records become a complete personal health input. |
| **Health Semantics** | Cleans metrics, calculates weight changes and period trends, organizes activity details, and maps raw fields to template variables. | Machine-readable fields become human-readable context. |
| **AI Cognition** | Orchestrates analytical tasks through YAML templates, with DeepSeek, Claude, OpenAI, or Gemini available on demand. | Structured, evidence-based interpretation with clear priorities. |
| **Personal Memory** | Continuously stores daily metrics, activities, and historical reports in SQLite to create a reviewable personal baseline. | Every new analysis builds on your history instead of starting from zero. |
| **Action Delivery** | Produces morning briefs, daily reviews, period trends, local files, and scheduled Feishu messages. | The right next step reaches you at the right time. |

### 01.4 The Outcome · Three clear answers, not another dashboard to decode

Instead of leaving you with another set of metrics to research, the engine is designed to answer three questions: **How am I doing, why, and what should I do next?**

The engine retrieves data through `garth`, organizes analysis with YAML templates, builds personal health memory in SQLite, and provides a local web console for account connection, historical sync, report generation, trend charts, template editing, Feishu delivery, and data management.

<table>
  <tr>
    <td width="25%" align="center"><strong>4</strong><br/><sub> interchangeable AI providers</sub></td>
    <td width="25%" align="center"><strong>3</strong><br/><sub>morning, daily, and trend reports</sub></td>
    <td width="25%" align="center"><strong>7 · 14 · 30</strong><br/><sub>multi-period trend analysis</sub></td>
    <td width="25%" align="center"><strong>10</strong><br/><sub>configurable health charts</sub></td>
  </tr>
</table>

### 01.5 The Console · Your health data, unified in one local workspace

<div align="center">
  <img src="docs/assets/dashboard-preview.svg" alt="Garmin Health Report console preview with demonstration data" width="100%"/>
  <br/>
  <sub>Console interface preview · All health values shown are demonstration data</sub>
</div>

<a id="features"></a>
## 02 · Core Features

### From data collection to actionable guidance

| Capability | Implemented functionality | Practical value |
|:---|:---|:---|
| **Garmin data integration** | Supports Garmin China and international accounts; reuses local tokens when available; covers daily health, training, and activity records. | Reduces repeated sign-ins and brings scattered metrics into one analytical workflow. |
| **Multi-model AI routing** | A unified interface for DeepSeek, Claude, OpenAI, and Gemini, with model selection available for each generation. | Choose by analytical need, budget, and the API keys you already have. |
| **Structured daily reports** | Templates define the role, sections, data variables, and output constraints; each report includes a concise summary and detailed analysis. | Supports both quick reading and deep reviews while limiting structural drift between outputs. |
| **Morning health brief** | Focuses on last night's sleep, HRV, Body Battery, and Training Readiness to generate lightweight morning guidance. | Understand your recovery state quickly before deciding how to train. |
| **Longitudinal trend analysis** | Generates 7 / 14 / 30-day trends from local history, combining activities, weight, and recovery metrics. | Reveals recovery and training changes that a single-day report cannot show. |
| **Automated Feishu delivery** | Custom webhook support; independent schedules for morning, daily, and weekly reports; summary, detailed, or combined delivery modes. | Delivers reports to your phone or group chat at the time you choose. |

### A complete, operational console

- **Report workspace:** Choose a date, report type, model, and template, then generate and copy Markdown in one place.
- **Report history:** Save generated daily and trend reports locally for future review.
- **Trend charts:** Ten chart groups covering sleep; heart rate and SpO₂; HRV; Body Battery; stress; Training Readiness; steps; calories and intensity; hydration and respiration; and weight.
- **Historical data sync:** Backfill the last 7 / 14 / 30 / 90 days without calling an AI model, making it easier to establish a trend baseline first.
- **Visual template management:** Edit YAML templates directly to adjust analytical priorities, role definitions, and report structures.
- **Personalized appearance:** Four themes—Dark, Light, Ocean, and Forest—plus a custom accent color.
- **Storage management:** Inspect database, report, and log sizes; clean old reports and logs; or reset the local database.
- **macOS menu bar:** A `rumps`-based control panel entry with the Flask service running on a background thread.

<a id="reports"></a>
## 03 · Three Reports for Three Decision Moments

| Report | Primary inputs | What it helps you decide | Delivery |
|:---|:---|:---|:---|
| **Morning Health Brief** | Sleep, HRV, Body Battery, Training Readiness | How well you recovered and how you may want to train today | Generate in the console; optional scheduled Feishu delivery |
| **Daily Health Report** | Full-day health metrics, training status, activity details, weight changes | Daily training and recovery review, notable changes, actionable guidance | Save locally as Markdown / HTML; send a summary or detailed report to Feishu |
| **Health Trend Report** | The last 7 / 14 / 30 days of local history and activities | Period changes in sleep, recovery, load, and weight, plus follow-up suggestions | Save locally, revisit in history, and deliver automatically each week |

> Available metrics depend on your watch model, Garmin Connect data permissions, and whether a given record exists for that day. A missing metric should be treated as insufficient data—not assumed to be normal.

<a id="data"></a>
## 04 · Health & Activity Data Coverage

<table>
  <tr>
    <th width="18%">Data domain</th>
    <th width="44%">Representative metrics</th>
    <th width="38%">Analytical scenarios</th>
  </tr>
  <tr>
    <td><strong>Sleep & Recovery</strong></td>
    <td>Sleep score, total duration, deep / REM / light sleep, sleep SpO₂, respiration, HRV, Body Battery</td>
    <td>Recovery quality, sleep-stage structure, morning training assessment</td>
  </tr>
  <tr>
    <td><strong>Cardiovascular & Stress</strong></td>
    <td>Resting / average / maximum / minimum heart rate, HRV baseline, average and maximum stress, stress duration</td>
    <td>Recovery trends, accumulated stress, relationships between changing metrics</td>
  </tr>
  <tr>
    <td><strong>Training Status</strong></td>
    <td>Training Readiness, Training Status, VO₂max, training load, intensity minutes, race predictions</td>
    <td>Training capacity, workout structure, and load reviews</td>
  </tr>
  <tr>
    <td><strong>Daily Activity & Body Composition</strong></td>
    <td>Steps, calories, floors, weight, BMI, body fat, muscle mass, body water, hydration records</td>
    <td>Activity volume, energy expenditure, weight and body-composition trends</td>
  </tr>
  <tr>
    <td><strong>Activity Details</strong></td>
    <td>Available fields such as distance, duration, pace, heart rate, power, cadence, stroke rate, SWOLF, training effect, laps, and weather</td>
    <td>Session-level analysis for running, pool swimming, indoor cycling, and other supported records</td>
  </tr>
</table>

<a id="architecture"></a>
## 05 · Workflow & Module Relationships

```mermaid
%%{init: {"theme": "dark", "themeVariables": {"primaryColor": "#131A17", "primaryTextColor": "#EAF5EE", "primaryBorderColor": "#C7F464", "lineColor": "#63E6BE", "secondaryColor": "#151821", "tertiaryColor": "#0B0F0E", "fontFamily": "Inter, Arial"}}}%%
flowchart LR
    A[Garmin Connect] --> B[garth authentication<br/>and token reuse]
    B --> C[core/garmin.py<br/>health and activity collection]
    C --> D[YAML template engine<br/>variables and section orchestration]
    D --> E[core/llm.py<br/>unified multi-model routing]
    E --> F[DeepSeek / Claude<br/>OpenAI / Gemini]
    F --> G[Morning Brief / Daily Report<br/>Trend Report]
    G --> H[(SQLite<br/>health data and report history)]
    G --> I[Markdown / HTML<br/>local reports]
    G --> J[Feishu webhook<br/>summary or detailed delivery]
    H --> K[Flask + Chart.js<br/>local web console]
    K -. Manual generation / historical sync .-> C
    L[APScheduler] -. Morning / daily / weekly triggers .-> D
```

### A template-driven report engine

Report structure does not depend entirely on a model's improvisation. `templates/*.yaml` explicitly controls:

1. **System Role:** The analyst role, tone, and factual boundaries.
2. **Sections:** Section order, grouping, headings, and analytical tasks.
3. **Variables:** Template variables populated with real Garmin data.
4. **Constraints:** Length, output structure, missing-data handling, and areas of focus.
5. **Conditional Sections:** For example, a conditional section can be skipped when weight data is unavailable.

As a result, changing the report style usually does not require Python changes. Open **模板管理 (Template Management)** in the console to edit the templates.

<a id="stack"></a>
## 06 · Tech Stack & Dependencies

| Layer | Technology / service | Role in the project |
|:---|:---|:---|
| **Runtime** | [Python](https://www.python.org/) | Data collection, report orchestration, scheduling, and desktop entry point; the launch script recommends Python 3.12 |
| **Web service** | [Flask](https://flask.palletsprojects.com/) | Local console, REST APIs, configuration, and template management |
| **Garmin integration** | [garth](https://github.com/matin/garth) | Garmin Connect authentication, token storage, and API requests |
| **Local database** | [SQLite](https://www.sqlite.org/) | Persistence for daily health data, activities, and historical reports |
| **Configuration & templates** | [PyYAML](https://pyyaml.org/) | User configuration and templated prompts |
| **Scheduled automation** | [APScheduler](https://apscheduler.readthedocs.io/) | Morning, daily, and weekly reporting jobs |
| **macOS menu bar** | [rumps](https://github.com/jaredks/rumps) | Native menu-bar application entry point |
| **Data visualization** | [Chart.js](https://www.chartjs.org/) | Ten interactive trend-chart groups |
| **Markdown rendering** | [Marked](https://marked.js.org/) + [Python Markdown](https://python-markdown.github.io/) | Console report previews and HTML export |
| **AI SDKs** | [OpenAI Python](https://github.com/openai/openai-python) · [Anthropic Python](https://github.com/anthropics/anthropic-sdk-python) · [Google Generative AI](https://ai.google.dev/) | Unified multi-model integration; DeepSeek uses an OpenAI-compatible interface |
| **Frontend** | HTML · CSS · Vanilla JavaScript · Jinja2 | Single-file console with no Node.js build step |
| **HTTP requests** | [Requests](https://requests.readthedocs.io/) | Feishu webhook delivery |

<a id="quickstart"></a>
## 07 · Quick Start

### Requirements

- macOS—the current primary entry point depends on the `rumps` menu-bar component
- Python 3.12 recommended
- A Garmin Connect account
- An API key for at least one supported AI provider
- Optional: a Feishu custom-bot webhook

### 1. Clone the project

```bash
git clone https://github.com/mcpvp1-macau/garmin-health-report.git
cd garmin-health-report
```

### 2. Create an isolated environment and install dependencies

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install rumps
```

> `rumps` is a runtime dependency of the current macOS menu-bar entry point, so it is installed separately here.

### 3. Launch the application

```bash
python main.py
```

On first launch, the application creates a user configuration and initializes the SQLite database. The console opens at:

```text
http://localhost:8080
```

Open **系统设置 (Settings) → 基础设置 / 大模型配置 (General / Model Configuration)**, enter your Garmin account and at least one model API key, save, and test the Garmin connection before returning to the dashboard to generate a report.

<details>
<summary><strong>You can also edit config.yaml manually</strong></summary>

<br/>

On macOS, the active user configuration is located at:

```text
~/Library/Application Support/GarminHealthReport/config.yaml
```

The repository-root `config.yaml` is the default template copied on first launch. A minimal example:

```yaml
garmin:
  email: "your_email@example.com"
  password: "your_garmin_password"
  is_cn: true                  # Set to false for international accounts

llm:
  default: "deepseek"
  deepseek:
    api_key: "sk-xxxx"
    model: "deepseek-chat"
    base_url: "https://api.deepseek.com"

report:
  language: "en"
  focus: "Focus on sleep, training recovery, and running performance"

sync:
  local:
    enabled: true
    format: "markdown"        # markdown / html / both

app:
  port: 8080
  auto_open_browser: true
  data_retention_days: 365
```

</details>

### Where to get AI API keys

| Provider | API key portal | Integration |
|:---|:---|:---|
| **DeepSeek** | [DeepSeek Platform](https://platform.deepseek.com/) | OpenAI-compatible API; defaults to `deepseek-chat` |
| **Claude** | [Anthropic Console](https://console.anthropic.com/) | Anthropic Messages API |
| **OpenAI** | [OpenAI Platform](https://platform.openai.com/) | OpenAI Chat Completions; supports a custom base URL |
| **Gemini** | [Google AI Studio](https://aistudio.google.com/) | Google Generative AI SDK |

Configure only the providers you actually use. You can switch between models whose keys have already been configured when generating a report.

<a id="automation"></a>
## 08 · Feishu Sync & Scheduled Automation

### Configure a Feishu bot

1. Open a Feishu group and enter its group settings and bot management.
2. Add a **Custom Bot** and copy its webhook URL.
3. In the console, open **系统设置 → 自动化与推送 (Settings → Automation & Delivery)** and paste the webhook.
4. Select **测试飞书推送 (Test Feishu Delivery)** and confirm connectivity before enabling scheduled jobs.

The bot entry point can vary between Feishu versions. The in-app **帮助指南 (Help Guide)** also provides an alternative workflow for creating a webhook through the Feishu bot assistant.

<details>
<summary><strong>Automation configuration example</strong></summary>

<br/>

```yaml
greeting:
  morning:
    enabled: true
    time: "07:30"
    feishu_push: true

sync:
  feishu:
    enabled: true
    webhook_url: "https://open.feishu.cn/open-apis/bot/v2/hook/xxxx"

    daily_enabled: true
    daily_push_mode: "both"    # summary / detail / both
    daily_time: "23:30"

    weekly_enabled: true
    weekly_push_mode: "both"   # detail / both
    weekly_day: 0              # 0 = Monday, 6 = Sunday
    weekly_time: "08:30"
```

When a scheduled job is triggered, the application generates the latest report before saving or delivering it according to your configuration. The application must remain running for background schedules to fire.

</details>

<a id="structure"></a>
## 09 · Project Structure

```text
garmin-health-report/
├── README.md / README.en.md         # Chinese and English project homepages
├── main.py                         # Entry point, menu bar, Flask thread, and schedules
├── config.yaml                     # Default configuration copied on first launch
├── requirements.txt                # Python dependencies
├── start.command / start.bat       # Launch scripts
│
├── core/
│   ├── garmin.py                   # Garmin Connect integration and metric preparation
│   ├── report.py                   # Daily / trend orchestration, variables, and persistence
│   ├── greeting.py                 # Lightweight morning data and health brief
│   ├── llm.py                      # Unified multi-model routing
│   └── db.py                       # SQLite schema and queries
│
├── templates/
│   ├── daily_default.yaml          # Daily health report template
│   ├── morning_greeting.yaml       # Morning health brief template
│   └── trend_weekly.yaml           # Weekly trend report template
│
├── sync/
│   ├── local.py                    # Local Markdown / HTML output
│   └── feishu.py                   # Feishu formatting, summary extraction, and delivery
│
├── web/
│   ├── app.py                      # Flask pages and APIs
│   └── templates/index.html        # Console, charts, settings, and template editor
│
├── docs/assets/                    # README hero and interface preview
├── Garmin_Health_Report_Technical_Doc.md
└── Garmin_Health_Report_Technical_Doc.en.md
                                    # Chinese and English architecture, API, and development guides
```

<a id="privacy"></a>
## 10 · Data Storage, Privacy & Security

### Local data locations

| Content | Default macOS location |
|:---|:---|
| User configuration | `~/Library/Application Support/GarminHealthReport/config.yaml` |
| SQLite database | `~/Library/Application Support/GarminHealthReport/health.db` |
| Local reports | `~/Library/Application Support/GarminHealthReport/reports/` |
| Runtime logs | `~/Library/Logs/GarminHealthReport/app.log` |
| Garmin authentication tokens | `~/.garminconnect` |

### Important boundaries

- **Local-first does not mean fully offline.** Data and historical reports are stored on your machine by default, but retrieving Garmin data requires a connection to Garmin Connect.
- **AI analysis transmits data.** When generating a report, the health and activity metrics referenced by the template are sent to your selected AI provider. Review that provider's data policy before enabling analysis.
- **Feishu delivery transmits report content.** When enabled, the selected summary or detailed content is sent to the configured Feishu webhook.
- **Protect sensitive configuration.** Garmin passwords, API keys, and webhooks are sensitive. Never share real configurations, screenshots, or logs, and never commit actual credentials to Git.
- **Do not expose the console to the public internet.** The current console does not include complete authentication and public-network hardening. Use it only on your machine or a trusted network, and do not map port 8080 directly to the internet.

> This project is intended for personal health-data organization and exercise-recovery reference. It does not provide medical diagnosis, treatment advice, or emergency health monitoring. If you feel unwell or may be at risk of illness, consult a qualified medical professional.

<a id="faq"></a>
## 11 · FAQ

<details>
<summary><strong>What should I do if Garmin sign-in fails?</strong></summary>

<br/>

First confirm the account region: Garmin China uses `garmin.cn`, while international accounts use `garmin.com`. Confirm that you can sign in on the official Garmin Connect website. If the local token has expired, back up and remove `~/.garminconnect`, then sign in again. Verification codes, account locks, or risk-control challenges must first be completed through Garmin's official verification process.

</details>

<details>
<summary><strong>Why are some metrics missing?</strong></summary>

<br/>

Available fields vary by watch, region, and recording habits. Training Readiness, HRV, SpO₂, body composition, and power, for example, require compatible devices and records. Missing data does not mean zero and should never be invented by the AI.

</details>

<details>
<summary><strong>Why does a trend report say there is insufficient data?</strong></summary>

<br/>

Trend analysis reads the local historical database. Use **系统设置 → 同步历史数据 (Settings → Sync Historical Data)** to backfill the required number of days, or generate daily reports for several days and try again. Historical sync itself does not call an AI model.

</details>

<details>
<summary><strong>How long does report generation take?</strong></summary>

<br/>

Timing depends primarily on the amount of Garmin data, backfill period, number of activities, network conditions, and the selected model's response speed. Section-by-section generation takes longer than a single short-message API call.

</details>

<details>
<summary><strong>How can I change the report tone or priorities?</strong></summary>

<br/>

Describe your priorities in natural language under **报告偏好 (Report Preferences)**. In **模板管理 (Template Management)**, edit the YAML `system_role`, section `prompt`, and output constraints. Back up templates before editing; saved changes apply to subsequent reports.

</details>

<a id="contributing"></a>
## 12 · Contributing

Suggestions and contributions are welcome across data metrics, report templates, model integrations, chart experiences, documentation, and compatibility.

1. Open an [Issue](https://github.com/mcpvp1-macau/garmin-health-report/issues) describing the problem, reproduction steps, or feature proposal.
2. Fork the repository and create a focused branch.
3. Keep changes scoped, and never commit real accounts, API keys, databases, reports, or logs.
4. Open a Pull Request explaining the motivation, scope of impact, and verification performed.

Before developing further, read the [Technical Architecture Guide](Garmin_Health_Report_Technical_Doc.en.md), which covers the lifecycle, core APIs, and module-modification guidance.

### Directions worth exploring

- More reusable report and prompt templates
- Better data backup, export, and restoration
- More complete automated testing and release workflows
- Cross-platform desktop entry points and dependency cleanup

These are areas for community discussion, not implemented features or a committed release roadmap.

<a id="contributors"></a>
## 13 · Contributors

Thanks to everyone who helps improve this project. It was created, designed, and is continuously maintained by its author; the core contributor identity below matches the author's GitHub account.

<div align="center">
  <table>
    <tr>
      <td align="center" width="220">
        <a href="https://github.com/mcpvp1-macau">
          <img src="https://avatars.githubusercontent.com/u/222738179?v=4" width="104" alt="mcpvp1-macau GitHub avatar"/>
          <br/><br/>
          <strong>@mcpvp1-macau</strong>
        </a>
        <br/>
        <sub>Creator · Product · Engineering</sub>
        <br/>
        <sub>Project author · Product design · Development & maintenance</sub>
      </td>
    </tr>
  </table>
  <sub>Contributors are based on actual GitHub commit history. More developers are welcome.</sub>
  <br/><br/>
  <a href="https://github.com/mcpvp1-macau/garmin-health-report/graphs/contributors">
    <img src="https://img.shields.io/badge/VIEW%20ALL%20CONTRIBUTORS-111714?style=flat-square&logo=github&logoColor=C7F464" alt="View all contributors"/>
  </a>
</div>

<a id="license"></a>
## 14 · License

This repository does not currently include an explicit License file. **It should therefore not be assumed to permit redistribution or commercial use.** If you want to reuse the code, publish a derivative version, or use it commercially, contact the project author through [GitHub Issues](https://github.com/mcpvp1-macau/garmin-health-report/issues) first.

<a id="acknowledgements"></a>
## 15 · Acknowledgements

Thanks to the following projects, services, and open ecosystems for making this personal health-analysis tool possible:

| Project / service | With thanks for |
|:---|:---|
| [garth](https://github.com/matin/garth) | Python access to Garmin Connect |
| [Flask](https://flask.palletsprojects.com/) · [SQLite](https://www.sqlite.org/) · [PyYAML](https://pyyaml.org/) | A lightweight, transparent application foundation that is easy to run locally |
| [APScheduler](https://apscheduler.readthedocs.io/) · [rumps](https://github.com/jaredks/rumps) | Background scheduling and the macOS menu-bar experience |
| [Chart.js](https://www.chartjs.org/) · [Marked](https://marked.js.org/) | Trend visualization and report rendering |
| [DeepSeek](https://www.deepseek.com/) · [Anthropic](https://www.anthropic.com/) · [OpenAI](https://openai.com/) · [Google AI](https://ai.google.dev/) | Optional large-language-model analysis capabilities |
| [Feishu Open Platform](https://open.feishu.cn/) | Bot webhook messaging |
| [Shields.io](https://shields.io/) | README status badges |
| Garmin users and the open-source community | Real-world scenarios, feedback, and motivation to keep improving |

This is an independent personal project with no affiliation, sponsorship, or official partnership with Garmin Ltd. or its affiliates. Garmin and related trademarks belong to their respective owners.

---

<div align="center">
  <strong>If this project makes your health data more valuable, consider giving it a star.</strong>
  <br/><br/>
  <a href="https://github.com/mcpvp1-macau/garmin-health-report/stargazers">
    <img src="https://img.shields.io/badge/⭐%20STAR%20THIS%20REPOSITORY-C7F464?style=for-the-badge&labelColor=202623" alt="Star this repository"/>
  </a>
  <br/><br/>
  <sub>YOUR DATA · YOUR MODEL · YOUR RHYTHM</sub>
  <br/>
  <a href="#readme-top">Back to top ↑</a>
</div>
