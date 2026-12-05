# 快速开始

欢迎使用 **简儿 NEXT 5**（对应代码仓库 `dev` / Canary 分支）。相比早期版本，NEXT 5 已全面迁移到 **JianerCore**（`jianer-bot >= 0.93.0`）与 **`uv`** 依赖管理，并内置重构后的 JianerAI、长期记忆与舞萌 DX 插件。

::: danger 分支说明
`dev` 分支处于持续开发阶段，请先在测试群与测试账号验证，不要直接未测试投入生产环境。
:::

## 五步上线流程

按顺序完成以下五步即可启动机器人：

| 步骤 | 说明 | 参考文档 |
| --- | --- | --- |
| 1. 准备环境 | 安装 Python 3.11 / 3.12、`uv` 与 Git（音视频/制图另需 FFmpeg 与中文字体） | [环境要求](/next5/deployment#环境要求) |
| 2. 获取代码 | 克隆 `dev` 分支或准备发布压缩包 | [获取代码](/next5/deployment#获取代码) |
| 3. 同步依赖 | 使用 `uv sync --frozen --no-dev` 创建隔离 `.venv` | [同步依赖](/next5/deployment#同步-python-依赖) |
| 4. 填写配置 | 复制并填写 `config.json`、`.env`、`aiconfig/*.ai.json` 与 `embedding.json` | [配置准备](/next5/deployment#配置准备) |
| 5. 启动验收 | 运行 `uv run --frozen --no-dev python main.py` 并测试 `~帮助` | [启动与验收](/next5/deployment#前台启动与验收) |

## NEXT 5 核心变化

- **核心框架升级**：运行时由内置 `Hyper` 迁至 PyPI 包 `jianer-bot >= 0.93.0`，依赖统一由 `pyproject.toml` 与 `uv.lock` 锁定。
- **多协议接入**：同时支持 **Milky**（推荐用于 QQ）、**OneBot 11** 与 **飞书长连接**。
- **原生功能插件化**：原宿主内的帮助、互动、群管、群发和飞书绑定已拆分为 `HelpInfo`、`InteractionEvents`、`Admin`、`Broadcast`、`FeishuBinding` 等目录插件，支持原子热重载。
- **JianerAI 重构**：采用 HypeR 风格持久上下文与 Collector 缓冲机制，默认集成 **Memorix** 长期记忆内核（SQLite + FAISS + 图谱检索），内置联网搜索、和风天气、信息卡制图、Sub-Agent、Skills 与 MCP。
- **舞萌与小游戏**：内置 `nonebot-plugin-maimaidx` `v3.1.4` 移植版与 `Wordle` 猜词插件。

## 下一步阅读

- 选协议端与填连接参数 → [协议配置](/next5/protocols)
- Linux `systemd` / Windows 计划任务 / Docker 部署 → [部署与运维](/next5/deployment)
- 配置大模型、人设、语音与审核 → [JianerAI 对话与模型](/next5/jianer-ai)
- 开放联网搜索、天气、浏览器、MCP 等工具 → [Agent 工具与扩展](/next5/ai-tools)
- 查看所有内置命令与插件开关 → [内置插件与命令](/next5/builtin-plugins)
- 从 NEXT 3 升级 → [从旧版迁移](/next5/migration)

::: warning 官方账号与名称规范
自行部署简儿时，**请勿使用与官方简儿机器人相同的个人信息**：不要使用 `简儿`、`简儿机器人`、`简 • 以莉贝芬`、`是简儿吖` 等昵称，也不要使用官方头像或本项目图标作为机器人头像，以免引起混淆或侵权。

官方简儿机器人 QQ 号：`2399451783`。
:::
