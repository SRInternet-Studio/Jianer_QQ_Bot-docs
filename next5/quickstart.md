# 快速开始

简儿 NEXT 5 对应代码仓库的 `dev`（Canary）分支。核心运行时已迁移至 `jianer-bot >= 0.93.0`（JianerCore），依赖通过 `uv` 管理，采用 AGPL-3.0 开源协议。

::: danger 分支说明
`dev` 分支处于持续开发阶段，请先在测试账号与测试群完成验收，再决定是否长期运行。
:::

## 五步上线流程

安装与部署流程分为五个步骤，按顺序操作即可完成上线：

| 步骤 | 内容 | 链接 |
| --- | --- | --- |
| 第一步 | 克隆 `dev` 分支或下载源码压缩包 | [获取代码](/next5/guide/download) |
| 第二步 | 准备 Python 3.11 / 3.12、`uv`、`uv sync` 与 Chromium | [安装运行环境与依赖](/next5/guide/install-deps) |
| 第三步 | 复制并填写 `config.json`、`.env`、`aiconfig/*.ai.json` 与 `embedding.json` | [基础配置](/next5/guide/configure) |
| 第四步 | 前台运行 `main.py`，验收基础指令与对话 | [启动与验收](/next5/guide/launch) |
| 第五步 | 配置 `systemd` / Windows 计划任务 / Docker、备份与更新 | [常驻运行、备份与升级](/next5/guide/daemon) |

从第一步开始：[获取代码](/next5/guide/download)，或先阅读 [部署方式总览](/next5/deployment)。

## NEXT 5 核心变化

- **核心框架升级**：运行时由内置 `Hyper` 迁移至 PyPI 包 `jianer-bot >= 0.93.0`，依赖由 `pyproject.toml` 与 `uv.lock` 锁定。
- **多协议接入**：支持 **Milky**、**OneBot 11** 与 **飞书长连接**。
- **原生功能插件化**：帮助、互动、群管、群发、飞书绑定拆分为 `HelpInfo`、`InteractionEvents`、`Admin`、`Broadcast`、`FeishuBinding` 等目录插件，支持原子热重载。
- **JianerAI 重构**：采用持久上下文与 Collector 缓冲机制，默认集成 Memorix 长期记忆（`long_memory`），支持联网搜索、天气、信息卡制图、Sub-Agent、Skills 与 MCP。
- **舞萌与内置插件**：内置 `nonebot-plugin-maimaidx` `v3.1.4` 移植版与 `Wordle` 等插件。

## 相关文档

- 协议连接字段说明：[协议配置](/next5/protocols)
- 大模型、人设、语音与审核：[JianerAI 对话与模型](/next5/jianer-ai)
- 联网搜索、天气、浏览器与 MCP：[Agent 工具与扩展](/next5/ai-tools)
- 内置命令与插件开关：[内置插件与命令](/next5/builtin-plugins)
- 从旧版升级：[从旧版迁移](/next5/migration)
- 插件二次开发：[开发者文档](/next5/dev/)

::: warning 官方账号与名称规范
自行部署简儿时，请勿使用与官方简儿机器人相同的个人信息：不要使用 `简儿`、`简儿机器人`、`简 • 以莉贝芬`、`是简儿吖` 等昵称，也不要使用官方头像或本项目图标作为机器人头像。

官方简儿机器人 QQ 号：`2399451783`。
:::
