# Garmin Health Report 技术架构文档

<div align="center">
  <strong>简体中文</strong> ·
  <a href="Garmin_Health_Report_Technical_Doc.en.md"><strong>English</strong></a>
  <br/>
  <a href="README.md">返回项目首页</a>
</div>

<br/>

本文档帮助开发者理解 `Garmin Health Report` 的技术架构、运行机制、模块边界与核心 API，并为报告模板、数据指标、模型接入和控制台功能的二次开发提供修改路径。

> 本文描述当前源码实现，不代表尚未完成的功能规划。项目面向本机或可信网络运行，不应直接暴露到公网。

---

## 1. 项目定位与核心机制

### 1.1 项目定位

本项目是一个面向 Garmin 运动手表用户的个人健康数据引擎。它通过 Garmin Connect 获取健康与运动数据，结合 DeepSeek、Claude、OpenAI 或 Gemini，生成结构化的每日健康日报、早安健康速报和 7 / 14 / 30 天趋势报告，并支持本地保存、历史回看与飞书自动化推送。

### 1.2 核心机制

- **数据驱动**：通过 `garth` 登录 Garmin Connect 并获取原始 JSON 数据，由 `core/garmin.py` 统一整理健康、恢复、训练与运动指标。
- **模板驱动分析**：报告角色、章节、变量和输出约束定义在 YAML 模板中；`core/report.py` 填充真实数据后逐章节调用模型，降低自由生成造成的结构漂移。
- **多模型统一路由**：`core/llm.py` 屏蔽不同服务商 SDK 与接口的差异，允许在生成报告时选择已配置的模型。
- **单进程、双线程桌面架构**：主线程运行 `rumps`，提供 macOS 状态栏入口；后台守护线程运行 Flask，提供本地 Web 控制台与 API。
- **后台定时自动化**：`APScheduler` 的 `BackgroundScheduler` 负责晨间、每日和每周任务。每周自动任务固定生成最近 7 天的趋势报告；其他周期可通过控制台或 API 手动生成。
- **代码与用户数据分离**：配置、数据库、报告与日志默认写入用户目录，而不是源码目录，便于升级、备份和打包。

---

## 2. 项目目录结构与模块说明

```text
garmin-health-report/
├── README.md / README.en.md          # 中英文项目首页
├── main.py                           # 主入口：环境、调度器、Flask 线程与 rumps 状态栏
├── config.yaml                       # 默认配置模板；真实配置复制到用户目录
├── requirements.txt                  # Python 依赖
│
├── templates/                        # AI Prompt 与报告结构模板（YAML）
│   ├── daily_default.yaml            # 每日健康日报
│   ├── morning_greeting.yaml         # 早安健康速报
│   └── trend_weekly.yaml             # 趋势报告
│
├── core/                             # 核心业务逻辑
│   ├── db.py                         # SQLite 表结构、历史数据与报告持久化
│   ├── garmin.py                     # Garmin Connect 登录、数据采集与指标整理
│   ├── llm.py                        # 多模型 API 统一封装
│   ├── report.py                     # 日报与趋势报告的变量构建、生成和入库
│   └── greeting.py                   # 轻量晨间数据与早安健康速报
│
├── sync/                             # 输出与交付
│   ├── feishu.py                     # 飞书 Webhook 格式整理、摘要提取与消息推送
│   └── local.py                      # 本地 Markdown / HTML 渲染与保存
│
├── web/                              # 本地控制台服务
│   ├── app.py                        # Flask 页面、路由与 API
│   └── templates/
│       └── index.html                # 单页控制台：交互、图表、设置与模板管理
│
├── docs/assets/                      # README 头图与控制台示意图
├── Garmin_Health_Report_Technical_Doc.md
└── Garmin_Health_Report_Technical_Doc.en.md
                                      # 中英文技术架构文档
```

---

## 3. 核心运行流程（Lifecycle）

### 3.1 环境初始化

1. `main.py` 判断源码运行或打包运行，并确定资源目录。
2. macOS 用户数据目录为 `~/Library/Application Support/GarminHealthReport/`，日志目录为 `~/Library/Logs/GarminHealthReport/`；其他系统回退到 `~/.garmin-health-report/`。
3. 如果用户目录没有 `config.yaml`，则从项目资源目录复制默认配置。
4. 加载 YAML 配置并初始化 SQLite 表结构。

### 3.2 服务启动

1. 将配置注入 Flask 模块。
2. 根据 `greeting.morning` 与 `sync.feishu` 配置注册定时任务。
3. 根据 `app.port` 启动 Flask 后台守护线程，默认端口为 `8080`。
4. 可选地在后台线程延时打开浏览器。
5. 主线程启动 `rumps.App`，显示 `📈 Garmin` 状态栏菜单，提供“打开控制面板”和“退出”。

### 3.3 报告生成链路

**每日健康日报**：

```text
目标日期 → Garmin 数据采集 → SQLite 入库 → 构建模板变量
→ 加载 daily_*.yaml → 按章节调用所选模型 → 合并 Markdown
→ 保存报告历史 → 按配置保存本地文件
```

**趋势报告**：

```text
读取本地 N 天历史数据与运动记录 → 构建趋势表、阶段统计和体重说明
→ 加载 trend_*.yaml → 按章节调用所选模型 → 合并 Markdown
→ 保存报告历史 → 按配置保存本地文件
```

趋势分析依赖本地历史数据，不会为了补齐历史而自动重新采集所有日期。可先用 `/api/sync_history` 或控制台的历史同步功能建立基线；历史同步本身不调用 AI。

### 3.4 安全退出

用户点击状态栏“退出”后，应用向当前进程发送 `SIGTERM`，结束主进程及其中的 Flask、调度器等后台守护线程，避免服务继续占用端口。

---

## 4. 后端 API 接口文档（`web/app.py`）

前端通过 `fetch` 与 Flask 通信。以下接口用于本机控制台和二次开发，不是带完整身份认证的公网 API。

### 4.1 报告与数据接口

| 方法与路径 | 用途 | 关键参数 / 返回 |
|:---|:---|:---|
| `GET /api/reports` | 获取最近 50 篇历史报告 | 返回报告 ID、日期、类型、预览和模型等字段 |
| `GET /api/report/<id>` | 获取单篇报告详情 | 返回完整 Markdown 内容及元数据 |
| `GET /api/trend?days=N` | 查询近 N 天结构化健康数据 | 默认 30 天；供 Chart.js 趋势图使用 |
| `GET /api/activities?days=N` | 查询近 N 天运动记录 | 默认 30 天 |
| `POST /api/generate` | 生成日报或趋势报告 | `type`、`date`、`days`、`model`、`template` |
| `POST /api/sync_history` | 补拉历史数据，不生成 AI 报告 | `days`、`date`；从目标日期向前逐日采集并入库 |
| `POST /api/greeting/morning` | 生成早安健康速报 | `model`、`push_feishu`；是否推送还受飞书配置影响 |

`POST /api/generate` 的日报请求示例：

```json
{
  "type": "daily",
  "date": "2026-04-06",
  "model": "deepseek",
  "template": "daily_default.yaml"
}
```

趋势报告请求示例：

```json
{
  "type": "trend",
  "days": 7,
  "model": "deepseek",
  "template": "trend_weekly.yaml"
}
```

模板文件名会按报告类型校正：日报使用 `daily_*.yaml`，趋势报告使用 `trend_*.yaml`。手动生成接口会根据 `sync.local` 保存本地副本；日报与趋势报告的飞书定时推送由调度器单独处理。

### 4.2 模板、配置与连接测试接口

| 方法与路径 | 用途 | 注意事项 |
|:---|:---|:---|
| `GET /api/template/<filename>` | 读取 YAML 模板原文 | 文件不存在时返回 404 |
| `PUT /api/template/<filename>` | 校验并保存 YAML 模板 | 请求体为 `{"content": "..."}`；YAML 解析失败时不保存 |
| `GET /api/settings` | 读取当前内存中的配置 | 可能包含密码、API Key 或 Webhook，仅应在本机使用 |
| `PUT /api/settings` | 合并并保存配置 | 更新内存配置，并覆写用户目录下的 `config.yaml` |
| `POST /api/garmin/test` | 测试 Garmin 登录 | 参数为 `email`、`password`、`is_cn`；缺省时使用已保存配置 |
| `POST /api/test_push` | 测试飞书或晨间消息推送 | `type` 为 `feishu` 或 `morning`；需要有效 Webhook |

配置保存接口只合并已知顶层配置域，包括 `garmin`、`llm`、`schedule`、`sync`、`report`、`greeting` 和 `app`。

### 4.3 数据管理与清理接口

**`GET /api/data/stats`**

扫描应用数据目录，返回 SQLite 数据库、本地报告和日志的估算体积（MB）：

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

请求体为 `{"type": "reports" | "logs" | "db"}`：

| 类型 | 实际行为 | 风险 |
|:---|:---|:---|
| `reports` | 删除修改时间距今超过 30 天的 `.md` 和 `.html` 报告 | 被删除的本地文件不可通过接口恢复 |
| `logs` | 将匹配的 `*.log*` 日志文件内容清空 | 日志历史会丢失 |
| `db` | 关闭连接、删除 `health.db` 并重建空表 | **危险操作：数据库中的健康数据与报告历史会被重置** |

---

## 5. 开发者修改指南

| 修改目标 | 推荐修改路径 |
|:---|:---|
| **调整报告排版、分析重点或语气** | 优先修改 `templates/*.yaml` 中的 `system_role`、章节 `prompt`、分组和输出约束，通常无需修改 Python |
| **新增 Garmin 数据指标** | 在 `core/garmin.py` 采集并整理字段；在 `core/db.py` 更新表结构、写入和查询；在 `core/report.py` 或 `core/greeting.py` 注入模板变量；必要时补充数据库迁移逻辑 |
| **更换或新增模型服务商** | 在 `core/llm.py` 增加统一调用与可用模型判断；在 `web/app.py` 的配置合并逻辑和 `web/templates/index.html` 的配置面板中补充对应字段 |
| **调整趋势图或控制台交互** | 修改 `web/templates/index.html`；图表使用 Chart.js，数据主要来自 `/api/trend` 与 `/api/activities` |
| **修改本地报告或飞书交付** | 分别修改 `sync/local.py` 与 `sync/feishu.py`；定时任务的统一分发逻辑位于 `main.py` |
| **新增后台 API** | 在 `web/app.py` 注册路由，保持 JSON 错误结构一致，并同步更新本文件中英文版本 |

### 修改前后的检查清单

1. **缺失数据**：新指标必须允许为空，不应把缺失值当作 `0` 或让模型自行补全。
2. **模板兼容**：检查变量名、条件章节、YAML 语法和 `daily_` / `trend_` 文件前缀。
3. **数据库兼容**：修改字段时同时考虑新库初始化与已有用户数据库升级。
4. **凭据安全**：不要提交真实 `config.yaml`、Token、API Key、Webhook、数据库、报告或日志。
5. **网络边界**：Flask 当前监听 `0.0.0.0`，但没有完整公网认证与加固；调试时仍应仅在本机或可信网络使用。
6. **文档同步**：接口、配置或模块职责发生变化时，同时更新中英文 README 与中英文技术文档。

---

*文档更新日期：2026-12-24*
