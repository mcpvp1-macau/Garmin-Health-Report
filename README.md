<a id="readme-top"></a>

<div align="center">
  <strong>简体中文</strong> ·
  <a href="README.en.md"><strong>English</strong></a>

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
      <th width="33%">认识项目</th>
      <th width="33%">部署与使用</th>
      <th width="33%">社区与支持</th>
    </tr>
    <tr>
      <td align="center">
        <a href="#overview">01 · 项目概览</a><br/>
        <a href="#features">02 · 核心功能</a><br/>
        <a href="#reports">03 · 报告体系</a><br/>
        <a href="#data">04 · 数据覆盖</a><br/>
        <a href="#architecture">05 · 系统架构</a><br/>
        <a href="#stack">06 · 技术栈</a>
      </td>
      <td align="center">
        <a href="#quickstart">07 · 快速开始</a><br/>
        <a href="#automation">08 · 自动化推送</a><br/>
        <a href="#structure">09 · 项目结构</a><br/>
        <a href="#privacy">10 · 隐私安全</a><br/>
        <a href="#faq">11 · 常见问题</a>
      </td>
      <td align="center">
        <a href="#contributing">12 · 参与贡献</a><br/>
        <a href="#contributors">13 · Contributors</a><br/>
        <a href="#license">14 · License</a><br/>
        <a href="#acknowledgements">15 · 致谢</a><br/>
        <a href="Garmin_Health_Report_Technical_Doc.md">技术架构文档 ↗</a>
      </td>
    </tr>
  </table>
</div>

<br/>

> **把 Garmin 里的原始指标，变成每天真正看得懂、能执行的健康建议。**<br/>
> 睡眠、HRV、身体电量、训练负荷与运动表现，不再只是彼此孤立的数字。

<a id="overview"></a>
## 01 · 项目概览

### 01.1 定位｜从 Garmin 原始数据到个人健康智能

**Garmin Health Report 不只是一份自动健康日报，更是一套运行在 Garmin Connect 与多模型 AI 之间的个人健康数据引擎。**

它把睡眠、HRV、心率、身体电量、压力、训练负荷、体成分与运动明细，从手表里分散、冰冷、难以理解的原始指标，转译成**有上下文、有重点、有趋势，也有行动建议的个人健康洞察**。

> **让 Garmin 数据不再只是“记录身体”，而开始真正“解释身体”。**<br/>
> 从原始数据到健康语义，从单日波动到长期趋势，从看见问题到知道下一步怎么做。

### 01.2 痛点｜Garmin 用户不缺数据，缺的是数据背后的答案

Garmin Connect 记录了海量指标，但数据越多，不代表答案越清晰。真正影响体验的，往往是这些断点：

| 真实痛点 | 数据引擎的解决方式 |
|:---|:---|
| **指标彼此分散**：睡眠、HRV、压力和训练记录各看各的，很难拼成完整状态 | 将多维健康与运动数据汇入同一套分析上下文，让指标相互印证 |
| **数字看得见，意义读不懂**：知道 HRV 是 58，却不知道相对自己的基线意味着什么 | 结合历史数据、指标关系和模板约束，把数值翻译为清晰的健康语言 |
| **单日截图很多，长期趋势很少**：每天的波动被放大，真正的恢复与负荷变化反而被忽略 | 通过本地健康记忆与 7 / 14 / 30 天趋势，识别持续改善、异常波动与风险信号 |
| **通用 AI 建议缺少个人上下文**：泛泛而谈的训练建议，无法对应昨天睡了多久、今天恢复如何 | 用真实 Garmin 数据驱动 Prompt，让每次分析都围绕你的身体与运动记录展开 |
| **复盘依赖手动整理**：导出、复制、提问、归档，每一步都在消耗坚持记录的动力 | 自动完成采集、分析、保存与飞书交付，让健康复盘成为稳定运行的日常流程 |

### 01.3 架构｜一套引擎，完成五次价值跃迁

<div align="center">
  <strong>COLLECT 采集</strong> → <strong>ORGANIZE 组织</strong> → <strong>UNDERSTAND 理解</strong> → <strong>REMEMBER 记忆</strong> → <strong>ACT 行动</strong>
</div>

<br/>

| 引擎层级 | 内部能力 | 最终交付 |
|:---|:---|:---|
| **数据感知层** | 通过 `garth` 接入 Garmin Connect，统一采集日常健康、恢复、训练与运动数据 | 把散落的数据变成完整的个人健康输入 |
| **健康语义层** | 清洗指标、计算体重变化与阶段趋势、整理运动明细，将原始字段映射为模板变量 | 把机器可读的数据变成人可以理解的上下文 |
| **AI 认知层** | YAML 模板编排分析任务，DeepSeek / Claude / OpenAI / Gemini 按需协同 | 输出有结构、有依据、有关注重点的健康解读 |
| **个人记忆层** | SQLite 持续沉淀每日指标、运动记录与历史报告，形成可回看的个人基线 | 让每次分析站在历史之上，而不是从零开始 |
| **行动交付层** | 晨间速报、每日复盘、周期趋势、本地文件与飞书定时推送 | 在正确的时间，把下一步建议送到你面前 |

### 01.4 结果｜把复杂指标收敛为三个清晰答案

最终，你得到的不再是一串需要自己研究的指标，而是三个清晰答案：**我现在怎么样、为什么、接下来怎么做。**

这套引擎通过 `garth` 获取数据，以 YAML 模板组织分析逻辑，以 SQLite 建立个人健康记忆，并通过本地 Web 控制台完成账号连接、历史同步、报告生成、趋势图表、模板编辑、飞书推送和数据管理。

<table>
  <tr>
    <td width="25%" align="center"><strong>4</strong><br/><sub>AI 服务商自由切换</sub></td>
    <td width="25%" align="center"><strong>3</strong><br/><sub>晨间 / 日报 / 趋势报告</sub></td>
    <td width="25%" align="center"><strong>7 · 14 · 30</strong><br/><sub>多周期趋势观察</sub></td>
    <td width="25%" align="center"><strong>10</strong><br/><sub>可配置健康图表</sub></td>
  </tr>
</table>

### 01.5 界面｜所有健康数据，在一个本地控制台汇合

<div align="center">
  <img src="docs/assets/dashboard-preview.svg" alt="Garmin Health Report 控制台界面预览，图中为演示数据" width="100%"/>
  <br/>
  <sub>控制台界面结构预览 · 图中所有健康数值均为演示数据</sub>
</div>

<a id="features"></a>
## 02 · 核心功能

### 从数据采集到行动建议

| 能力 | 已实现功能 | 使用价值 |
|:---|:---|:---|
| **Garmin 数据接入** | 支持中国区与国际区登录；优先复用本地 Token；覆盖日常健康、训练与运动记录 | 减少重复登录，把分散指标汇入同一套分析流程 |
| **多模型 AI 路由** | DeepSeek、Claude、OpenAI、Gemini 统一调用入口；支持每次生成时切换模型 | 按分析需求、预算与已有 API Key 灵活选择 |
| **结构化健康日报** | 模板定义角色、章节、数据变量与输出约束；日报包含精简总结和详细分析 | 兼顾快速浏览与完整复盘，避免每次输出结构漂移 |
| **早安健康速报** | 聚焦昨晚睡眠、HRV、身体电量与训练准备度，生成轻量晨间建议 | 在训练前快速了解恢复状态 |
| **纵向趋势分析** | 基于本地历史数据生成 7 / 14 / 30 天趋势；结合运动记录、体重与恢复指标 | 观察单日报表难以呈现的恢复与训练变化 |
| **飞书自动推送** | 自定义 Webhook；晨间、每日、每周独立开关与时间；支持摘要、详细或组合内容 | 让报告在指定时间自动到达手机或群聊 |

### 一个完整、可操作的控制台

- **报告工作台**：选择日期、报告类型、模型和模板，一键生成并复制 Markdown。
- **历史报告**：本地持久化保存，随时回看已生成的日报和趋势分析。
- **趋势图表**：睡眠、心率与血氧、HRV、身体电量、压力、训练准备度、步数、热量与强度、补水与呼吸、体重共 10 组图表。
- **历史数据同步**：支持补拉最近 7 / 14 / 30 / 90 天数据；只同步、不调用 AI，便于先建立趋势基线。
- **可视化模板管理**：直接编辑 YAML 模板，调整分析重点、角色设定和报告结构。
- **个性化外观**：暗夜、明亮、深海、森林四套主题，并支持自定义主色。
- **存储管理**：查看数据库、报告和日志体积；清理旧报告与日志，或重置本地数据库。
- **macOS 状态栏**：通过 `rumps` 提供控制面板入口；Flask 服务在后台线程运行。

<a id="reports"></a>
## 03 · 三类报告，对应三个决策时刻

| 报告 | 主要数据 | 输出重点 | 交付方式 |
|:---|:---|:---|:---|
| **早安健康速报** | 睡眠、HRV、身体电量、训练准备度 | 昨晚恢复如何、今天适合怎样训练 | 控制台生成；可定时推送飞书 |
| **每日健康日报** | 全日健康指标、训练状态、运动明细、体重变化 | 当日训练与恢复复盘、关键异常、可执行建议 | Markdown / HTML 本地保存；飞书摘要或详细推送 |
| **健康趋势报告** | 近 7 / 14 / 30 天历史数据与运动记录 | 睡眠、恢复、负荷、体重的阶段变化与后续建议 | 本地保存、历史回看、每周自动推送 |

> 实际可用指标取决于手表型号、Garmin Connect 数据权限以及当天是否产生对应记录。缺失指标应视为“数据不足”，而不是默认正常。

<a id="data"></a>
## 04 · 健康与运动数据覆盖

<table>
  <tr>
    <th width="18%">数据域</th>
    <th width="44%">代表指标</th>
    <th width="38%">分析场景</th>
  </tr>
  <tr>
    <td><strong>睡眠与恢复</strong></td>
    <td>睡眠评分、总时长、深睡 / REM / 浅睡、睡眠血氧、呼吸、HRV、身体电量</td>
    <td>恢复质量、睡眠阶段结构、晨间训练预判</td>
  </tr>
  <tr>
    <td><strong>心血管与压力</strong></td>
    <td>静息 / 平均 / 最高 / 最低心率、HRV 基线、平均与最高压力、压力时长</td>
    <td>恢复趋势、压力累积、指标之间的变化关系</td>
  </tr>
  <tr>
    <td><strong>训练状态</strong></td>
    <td>训练准备度、训练状态、VO₂max、训练负荷、强度分钟、比赛预测</td>
    <td>训练承载能力、运动结构与负荷复盘</td>
  </tr>
  <tr>
    <td><strong>日常与体成分</strong></td>
    <td>步数、热量、楼层、体重、BMI、体脂、肌肉量、身体水分、饮水记录</td>
    <td>活动量、能量消耗、体重与体成分趋势</td>
  </tr>
  <tr>
    <td><strong>运动明细</strong></td>
    <td>距离、时长、配速、心率、功率、步频、划频、SWOLF、训练效应、分圈及天气等可用字段</td>
    <td>跑步、泳池游泳、室内骑行等单次运动质量分析</td>
  </tr>
</table>

<a id="architecture"></a>
## 05 · 工作流程与模块关系

```mermaid
%%{init: {"theme": "dark", "themeVariables": {"primaryColor": "#131A17", "primaryTextColor": "#EAF5EE", "primaryBorderColor": "#C7F464", "lineColor": "#63E6BE", "secondaryColor": "#151821", "tertiaryColor": "#0B0F0E", "fontFamily": "Inter, Arial"}}}%%
flowchart LR
    A[Garmin Connect] --> B[garth 登录与 Token 复用]
    B --> C[core/garmin.py<br/>健康与运动数据采集]
    C --> D[YAML 模板引擎<br/>变量填充与章节编排]
    D --> E[core/llm.py<br/>统一多模型路由]
    E --> F[DeepSeek / Claude<br/>OpenAI / Gemini]
    F --> G[晨间速报 / 每日日报<br/>趋势报告]
    G --> H[(SQLite<br/>健康数据与历史报告)]
    G --> I[Markdown / HTML<br/>本地报告]
    G --> J[飞书 Webhook<br/>摘要或详细推送]
    H --> K[Flask + Chart.js<br/>本地 Web 控制台]
    K -. 手动生成 / 历史同步 .-> C
    L[APScheduler] -. 晨间 / 每日 / 每周触发 .-> D
```

### 模板驱动的报告引擎

报告结构不只依赖模型自由发挥。`templates/*.yaml` 明确控制：

1. **System Role**：分析师角色、语气和事实边界。
2. **Sections**：章节顺序、分组、标题与分析任务。
3. **Variables**：由真实 Garmin 数据填充的模板变量。
4. **Constraints**：篇幅、输出结构、缺失数据处理与关注重点。
5. **Conditional Sections**：例如没有体重数据时，可跳过对应条件章节。

这意味着调整报告风格通常不需要修改 Python 代码；在控制台打开「模板管理」即可编辑。

<a id="stack"></a>
## 06 · 技术栈与项目依赖

| 层级 | 技术 / 服务 | 在项目中的职责 |
|:---|:---|:---|
| **运行语言** | [Python](https://www.python.org/) | 数据采集、报告编排、定时任务与桌面入口；启动脚本推荐使用 3.12 |
| **Web 服务** | [Flask](https://flask.palletsprojects.com/) | 本地控制台、REST API、配置与模板管理 |
| **Garmin 接入** | [garth](https://github.com/matin/garth) | Garmin Connect 登录、Token 保存与 API 请求 |
| **本地数据库** | [SQLite](https://www.sqlite.org/) | 每日健康数据、运动记录和历史报告持久化 |
| **配置与模板** | [PyYAML](https://pyyaml.org/) | 读取用户配置和模板化 Prompt |
| **定时自动化** | [APScheduler](https://apscheduler.readthedocs.io/) | 晨间、每日与每周报告任务 |
| **macOS 状态栏** | [rumps](https://github.com/jaredks/rumps) | 原生菜单栏应用入口 |
| **数据可视化** | [Chart.js](https://www.chartjs.org/) | 10 组交互式趋势图表 |
| **Markdown 渲染** | [Marked](https://marked.js.org/) + [Python Markdown](https://python-markdown.github.io/) | 控制台报告预览与 HTML 导出 |
| **AI SDK** | [OpenAI Python](https://github.com/openai/openai-python) · [Anthropic Python](https://github.com/anthropics/anthropic-sdk-python) · [Google Generative AI](https://ai.google.dev/) | 多模型统一接入；DeepSeek 使用 OpenAI 兼容接口 |
| **前端** | HTML · CSS · 原生 JavaScript · Jinja2 | 单文件控制台，无 Node.js 构建步骤 |
| **网络请求** | [Requests](https://requests.readthedocs.io/) | 飞书 Webhook 推送 |

<a id="quickstart"></a>
## 07 · 快速开始

### 环境要求

- macOS（当前主入口依赖 `rumps` 状态栏组件）
- Python 3.12（推荐）
- 一个 Garmin Connect 账号
- 至少一个受支持 AI 服务商的 API Key
- 可选：飞书自定义机器人 Webhook

### 1. 获取项目

```bash
git clone https://github.com/mcpvp1-macau/garmin-health-report.git
cd garmin-health-report
```

### 2. 创建独立环境并安装依赖

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install rumps
```

> `rumps` 是当前 macOS 状态栏入口的运行依赖，因此在这里单独安装。

### 3. 启动应用

```bash
python main.py
```

首次启动会自动创建用户配置并初始化 SQLite 数据库。默认打开：

```text
http://localhost:8080
```

进入 **系统设置 → 基础设置 / 大模型配置**，填写 Garmin 账号和至少一个模型 API Key，保存后先测试 Garmin 连接，再返回仪表盘生成报告。

<details>
<summary><strong>也可以手动编辑 config.yaml</strong></summary>

<br/>

macOS 实际用户配置位于：

```text
~/Library/Application Support/GarminHealthReport/config.yaml
```

仓库根目录的 `config.yaml` 是首次启动时复制的默认模板。最小配置示例：

```yaml
garmin:
  email: "your_email@example.com"
  password: "your_garmin_password"
  is_cn: true                  # 国际区设为 false

llm:
  default: "deepseek"
  deepseek:
    api_key: "sk-xxxx"
    model: "deepseek-chat"
    base_url: "https://api.deepseek.com"

report:
  language: "zh"
  focus: "重点关注睡眠、训练恢复和跑步表现"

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

### AI API Key 获取入口

| 服务商 | 获取入口 | 接入方式 |
|:---|:---|:---|
| **DeepSeek** | [DeepSeek Platform](https://platform.deepseek.com/) | OpenAI 兼容接口，默认 `deepseek-chat` |
| **Claude** | [Anthropic Console](https://console.anthropic.com/) | Anthropic Messages API |
| **OpenAI** | [OpenAI Platform](https://platform.openai.com/) | OpenAI Chat Completions；支持自定义 Base URL |
| **Gemini** | [Google AI Studio](https://aistudio.google.com/) | Google Generative AI SDK |

只需配置你实际使用的服务商；可在生成报告时切换已经配置 Key 的模型。

<a id="automation"></a>
## 08 · 飞书同步与定时自动化

### 配置飞书机器人

1. 打开飞书群，进入群设置与机器人管理。
2. 添加「自定义机器人」，复制 Webhook 地址。
3. 在控制台进入 **系统设置 → 自动化与推送**，粘贴 Webhook。
4. 点击「测试飞书推送」，确认连通后再开启定时任务。

不同飞书版本的机器人入口可能有所差异；应用内「帮助指南」还提供了通过飞书机器人助手创建 Webhook 流程的备用步骤。

<details>
<summary><strong>自动化配置示例</strong></summary>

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
    weekly_day: 0              # 0 = 周一，6 = 周日
    weekly_time: "08:30"
```

自动任务到点后会先生成最新报告，再按配置保存或推送。应用需要保持运行，后台定时器才能触发。

</details>

<a id="structure"></a>
## 09 · 项目结构

```text
garmin-health-report/
├── README.md / README.en.md         # 中英文项目首页
├── main.py                         # 应用入口、状态栏、Flask 线程与定时任务
├── config.yaml                     # 首次启动使用的默认配置模板
├── requirements.txt                # Python 依赖
├── start.command / start.bat       # 启动脚本
│
├── core/
│   ├── garmin.py                   # Garmin Connect 数据接入与指标整理
│   ├── report.py                   # 日报 / 趋势报告编排、变量填充、数据入库
│   ├── greeting.py                 # 晨间轻量数据与早安速报
│   ├── llm.py                      # 多模型统一路由
│   └── db.py                       # SQLite 表结构与查询
│
├── templates/
│   ├── daily_default.yaml          # 每日健康日报模板
│   ├── morning_greeting.yaml       # 早安健康速报模板
│   └── trend_weekly.yaml           # 周趋势报告模板
│
├── sync/
│   ├── local.py                    # Markdown / HTML 本地保存
│   └── feishu.py                   # 飞书格式整理、摘要提取与推送
│
├── web/
│   ├── app.py                      # Flask 页面与 API
│   └── templates/index.html        # 控制台、图表、设置与模板编辑器
│
├── docs/assets/                    # README 头图与界面预览
├── Garmin_Health_Report_Technical_Doc.md
└── Garmin_Health_Report_Technical_Doc.en.md
                                    # 中英文架构、API 与二次开发说明
```

<a id="privacy"></a>
## 10 · 数据存储、隐私与安全

### 本地数据位置

| 内容 | macOS 默认位置 |
|:---|:---|
| 用户配置 | `~/Library/Application Support/GarminHealthReport/config.yaml` |
| SQLite 数据库 | `~/Library/Application Support/GarminHealthReport/health.db` |
| 本地报告 | `~/Library/Application Support/GarminHealthReport/reports/` |
| 运行日志 | `~/Library/Logs/GarminHealthReport/app.log` |
| Garmin 登录 Token | `~/.garminconnect` |

### 必须了解的边界

- **本地优先不等于完全离线。** 数据与历史报告默认保存在本机，但获取 Garmin 数据需要连接 Garmin Connect。
- **AI 分析需要传输数据。** 生成报告时，模板中引用的健康与运动指标会发送给你选择的 AI 服务商；请在启用前阅读对应服务商的数据政策。
- **飞书推送会传输报告。** 开启后，所选摘要或详细内容会发送到配置的飞书 Webhook。
- **敏感配置需要保护。** Garmin 密码、API Key 与 Webhook 属于敏感信息，不要分享真实配置、截图或日志，也不要把实际凭据提交到 Git。
- **不要暴露到公网。** 当前控制台没有完整的身份认证与公网安全加固，请仅在本机或可信网络使用，不要直接将 8080 端口映射到互联网。

> 本项目用于个人健康数据整理与运动恢复参考，不构成医疗诊断、治疗建议或紧急健康预警。如有身体不适或疾病风险，请咨询合格医疗专业人员。

<a id="faq"></a>
## 11 · 常见问题

<details>
<summary><strong>Garmin 登录失败怎么办？</strong></summary>

<br/>

先确认账号区域是否正确：中国区使用 `garmin.cn`，国际区使用 `garmin.com`；再在 Garmin Connect 官方页面确认账号可正常登录。若本地 Token 失效，可备份并移除 `~/.garminconnect` 后重新登录。涉及验证码、账号锁定或风控时，需要先完成 Garmin 官方验证。

</details>

<details>
<summary><strong>为什么某些指标显示缺失？</strong></summary>

<br/>

不同手表、地区和账号记录习惯会返回不同字段。例如训练准备度、HRV、血氧、体成分或功率需要相应设备与记录支持。缺失数据不代表数值为零，也不应被 AI 自行补全。

</details>

<details>
<summary><strong>趋势报告为什么提示数据不足？</strong></summary>

<br/>

趋势分析读取本地历史数据库。请先在「系统设置 → 同步历史数据」补拉所需天数，或连续生成数日日报后再试。历史同步本身不会调用 AI。

</details>

<details>
<summary><strong>报告生成需要多久？</strong></summary>

<br/>

时间主要取决于 Garmin 数据量、补拉天数、运动记录数量、网络状况和所选模型响应速度。逐章节生成比单次短消息调用耗时更长。

</details>

<details>
<summary><strong>如何改变报告语气或关注重点？</strong></summary>

<br/>

在「报告偏好」中用自然语言填写关注重点；在「模板管理」中修改 YAML 的 `system_role`、章节 `prompt` 和输出约束。修改前先备份模板，保存后即可用于后续报告。

</details>

<a id="contributing"></a>
## 12 · 参与贡献

欢迎围绕数据指标、报告模板、模型适配、图表体验、文档与兼容性提出建议或贡献。

1. 在 [Issues](https://github.com/mcpvp1-macau/garmin-health-report/issues) 描述问题、复现步骤或功能建议。
2. Fork 仓库并创建独立分支。
3. 保持改动聚焦，避免提交真实账号、API Key、数据库、报告与日志。
4. 提交 Pull Request，说明改动原因、影响范围和验证方式。

二次开发前建议先阅读 [技术架构文档](Garmin_Health_Report_Technical_Doc.md)，其中包含生命周期、核心 API 与模块修改指南。

### 后续可探索方向

- 更多可复用的报告与 Prompt 模板
- 数据备份、导出与恢复体验
- 更完整的自动化测试和发布流程
- 跨平台桌面入口与依赖整理

以上是适合社区讨论的方向，不代表已经实现或固定发布计划。

<a id="contributors"></a>
## 13 · Contributors

感谢每一位让这个项目变得更好的人。项目由作者本人发起、设计并持续维护，核心贡献者身份与 GitHub 账号保持一致。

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
        <sub>项目作者 · 产品设计 · 开发与维护</sub>
      </td>
    </tr>
  </table>
  <sub>Contributors 以 GitHub 实际提交记录为准，欢迎更多开发者加入。</sub>
  <br/><br/>
  <a href="https://github.com/mcpvp1-macau/garmin-health-report/graphs/contributors">
    <img src="https://img.shields.io/badge/VIEW%20ALL%20CONTRIBUTORS-111714?style=flat-square&logo=github&logoColor=C7F464" alt="View all contributors"/>
  </a>
</div>

<a id="license"></a>
## 14 · License

当前仓库尚未提供明确的 License 文件，因此**不应默认视为已授权再分发或商业使用**。如果你希望复用代码、发布衍生版本或用于商业场景，请先通过 [GitHub Issues](https://github.com/mcpvp1-macau/garmin-health-report/issues) 联系项目作者。

<a id="acknowledgements"></a>
## 15 · 致谢

感谢以下项目、服务与开放生态，让这款个人健康分析工具成为可能：

| 项目 / 服务 | 感谢原因 |
|:---|:---|
| [garth](https://github.com/matin/garth) | 提供 Garmin Connect 的 Python 接入能力 |
| [Flask](https://flask.palletsprojects.com/) · [SQLite](https://www.sqlite.org/) · [PyYAML](https://pyyaml.org/) | 构成轻量、透明、易于本地运行的应用基础 |
| [APScheduler](https://apscheduler.readthedocs.io/) · [rumps](https://github.com/jaredks/rumps) | 提供后台调度与 macOS 状态栏体验 |
| [Chart.js](https://www.chartjs.org/) · [Marked](https://marked.js.org/) | 提供趋势可视化与报告渲染 |
| [DeepSeek](https://www.deepseek.com/) · [Anthropic](https://www.anthropic.com/) · [OpenAI](https://openai.com/) · [Google AI](https://ai.google.dev/) | 提供可选的大模型分析能力 |
| [飞书开放平台](https://open.feishu.cn/) | 提供机器人 Webhook 消息入口 |
| [Shields.io](https://shields.io/) | 提供 README 状态徽章 |
| Garmin 用户与开源社区 | 提供真实使用场景、反馈与持续改进的动力 |

本项目是独立的个人项目，与 Garmin Ltd. 及其关联公司没有隶属、赞助或官方合作关系。Garmin 及相关商标归其各自权利人所有。

---

<div align="center">
  <strong>如果这个项目让你的健康数据变得更有价值，欢迎点亮一颗 Star。</strong>
  <br/><br/>
  <a href="https://github.com/mcpvp1-macau/garmin-health-report/stargazers">
    <img src="https://img.shields.io/badge/⭐%20STAR%20THIS%20REPOSITORY-C7F464?style=for-the-badge&labelColor=202623" alt="Star this repository"/>
  </a>
  <br/><br/>
  <sub>YOUR DATA · YOUR MODEL · YOUR RHYTHM</sub>
  <br/>
  <a href="#readme-top">回到顶部 ↑</a>
</div>
