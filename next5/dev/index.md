# 开发者指南总览

本节面向希望为简儿 NEXT 5 编写插件、扩展 JianerAI 工具或参与宿主项目开发的开发者。内容以当前仓库代码与 JianerCore（`jianer-bot >= 0.93.0`）实现为准。

## 整体架构

简儿 NEXT 5 采用“核心框架 + 宿主运行时 + 插件目录”的三层结构：

1. **JianerCore（`jianer`）**：提供底层协议适配器（Milky、OneBot 11、飞书）、统一事件模型（`jianer.events`）、消息段与发送接口（`jianer.segments` / `jianer.common` / `UniMessage`）、依赖感知插件管理器（`PluginManager`）以及内置管理命令（`CoreCommandRouter`）。
2. **宿主项目（`main.py` 与 `bot/`）**：加载 `config.json` 与适配器，维护权限组快照、运行时状态（`bot.plugin_state`）与跨平台辅助函数（`bot.plugin_support`），并驱动消息事件派发。
3. **插件生态（`plugins/`）**：包含官方内置插件（如 `Admin`、`Broadcast`、`HelpInfo`、`InteractionEvents`、`FeishuBinding`、`Wordle`、`MaimaiDX`、`JianerAI` 等）以及开发者自定义的第三方插件。

### 消息与事件派发顺序

当一条消息进入宿主 `handler`（`main.py`）时，处理流程如下：

1. **生命周期与订阅广播**：`bot.plugin_state.dispatch_subscriptions(event, actions)` 将事件投递给通过 `client.subscribe(...)` 注册的监听器。
2. **观察者钩子**：若事件包含 `message` 与 `user_id`，所有插件的 `on_message_observe(event, actions)` 按依赖拓扑顺序执行（不中断后续流程）。
3. **常规插件派发**：`execute_plugins` 按 `dependency_order` 依次调用各插件的 `on_message(event, actions)`（包括内置 `jianerbot-plugin-alconna` 命令匹配器）。任意插件返回 `True` 即停止后续派发。
4. **核心管理命令与宿主命令**：群聊中若未被插件消费，依次尝试 JianerCore 内置的插件管理命令（`~重载插件`、`~启用插件`、`~禁用插件`、`~插件视角`）以及宿主命令（`~重启`、`~休眠`）。
5. **兜底钩子**：若仍未被处理，`execute_plugin_fallback` 调用 `on_message_fallback(event, actions)`（例如 `JianerAI` 的对话与 Agent 响应）。

## 仓库目录结构

| 路径 | 说明 |
| --- | --- |
| `main.py` | 宿主主入口：初始化配置、适配器、插件与消息派发循环 |
| `bot/` | 宿主运行时模块：`plugin_state.py`、`plugin_support.py`、`auth_store.py`、`protocol.py`、`feishu_bindings.py`、`misc_commands.py`、`utils.py` |
| `plugins/` | 插件目录（支持单文件 `.py`/`.pyw` 与含 `setup.py` 的目录插件），以 `d_` 开头表示禁用 |
| `plugins/JianerAI/` | JianerAI 插件源码，含 `tools/`（`ToolRegistry`、内置工具、Skills、MCP、Sub-Agent）与 `agent_runtime/` |
| `Tools/` | 宿主工具函数（用户信息查询、系统监控、TTS、截图等） |
| `tests/` | 宿主与内置插件的 `pytest` 测试套件 |
| `data/` | 运行时持久化数据目录（如记忆库、表情包库、MaimaiDX 数据） |
| `aiconfig/` | AI 预设与 Embedding 配置目录 |
| `assets/` | 静态资源（图片、模板等） |
| `config.example.json` / `.env.example` | 宿主配置与环境变量模板 |
| `pyproject.toml` | `uv` 依赖与 `pytest` 配置（要求 Python `>=3.11,<3.13`） |

## 开发环境搭建

项目使用 `uv` 管理依赖与虚拟环境：

```bash
# 同步运行依赖与开发测试依赖（pytest、pytest-asyncio）
uv sync --group dev

# 准备配置文件（如尚未配置）
cp config.example.json config.json
cp .env.example .env

# 运行测试套件验证环境
uv run pytest
```

::: tip 无需真实账号即可跑通单测
`tests/conftest.py` 会在测试导入框架前自动加载 `config.json`（若不存在则回退到 `config.example.json`），因此在干净的本地开发分支上可以直接运行 `uv run pytest`。
:::

## 阅读顺序建议

1. [编写第一个插件](/next5/dev/first-plugin) — 了解插件结构、`PluginMetadata`、命令与消息钩子。
2. [事件与消息](/next5/dev/events-and-messages) — 掌握事件类型、消息段、`UniMessage`、`actions` 与多协议差异。
3. [运行时上下文与工具集](/next5/dev/runtime-context) — 使用 `bot.plugin_state`、`bot.plugin_support` 与 `Tools`。
4. [权限与配置](/next5/dev/permissions-and-config) — 校验三层权限组、读写配置与管理敏感数据。
5. [插件管理与分发](/next5/dev/plugin-management) — 启用/禁用、热重载、依赖顺序、错误隔离与 AGPL-3.0 合规。
6. [扩展 JianerAI](/next5/dev/jianerai-extensions) — 为 AI 注册 `ToolSpec`、编写 Agent Skills、接入 MCP 与了解 Sub-Agent。
7. [测试与调试](/next5/dev/testing) — 使用 `pytest` 编写测试、排查常见坑位与 PR 检查清单。
