# 开发者指南总览

给简儿 NEXT 5 写插件、给 JianerAI 加工具，或者改主程序代码，看这一组文档就行。底层框架是 `jianer-bot >= 0.93.0`（JianerCore）。

## 结构

项目分三层：

1. **JianerCore（`jianer`）**：协议连接（Milky、OneBot 11、飞书）、事件定义（`jianer.events`）、消息段和发送接口（`jianer.segments` / `jianer.common` / `UniMessage`）、插件加载器（`PluginManager`）和内置插件管理命令。
2. **主程序（`main.py` 和 `bot/`）**：读取 `config.json`、建立协议连接、维护管理员名单，并通过 `bot.plugin_state` 和 `bot.plugin_support` 向插件提供接口。
3. **插件（`plugins/`）**：内置功能（`Admin`、`Broadcast`、`HelpInfo`、`InteractionEvents`、`FeishuBinding`、`Wordle`、`MaimaiDX`、`JianerAI` 等）和自定义插件都放在这里。

### 一条消息怎么走

收到消息后，`main.py` 会按这个顺序处理：

1. **订阅监听**：先交给 `client.subscribe(...)` 注册过的监听函数。
2. **前置观察**：带 `message` 和 `user_id` 的事件，依次执行所有插件的 `on_message_observe(event, actions)`（不中断后续派发）。
3. **正常插件**：按依赖顺序调各插件的 `on_message(event, actions)`（包括 `@Command`）。哪个插件返回 `True` 就停在这里。
4. **管理命令**：群里没人处理时，再试试内置的插件管理命令（`~重载插件`、`~启用插件`、`~禁用插件`、`~插件视角`）和 `~重启`、`~休眠`。
5. **兜底处理**：仍无人处理时调用 `on_message_fallback(event, actions)`（如 `JianerAI` 的聊天回复）。

## 目录说明

| 路径 | 用途 |
| --- | --- |
| `main.py` | 启动入口：读配置、连协议、加载插件、收发消息 |
| `bot/` | 公共模块：`plugin_state.py`、`plugin_support.py`、`auth_store.py`、`protocol.py`、`feishu_bindings.py`、`misc_commands.py`、`utils.py` |
| `plugins/` | 所有插件（单文件 `.py`/`.pyw` 或带 `setup.py` 的文件夹），`d_` 开头表示禁用 |
| `plugins/JianerAI/` | AI 插件源码（`tools/` 里有内置工具、Skills、MCP、Sub-Agent） |
| `Tools/` | 公共小工具（查用户信息、看系统资源、TTS、截图等） |
| `tests/` | 主程序和内置插件测试 |
| `data/` | 运行时数据（记忆库、表情包、舞萌数据等） |
| `aiconfig/` | AI 模型和 Embedding 配置 |
| `assets/` | 静态图片和资源 |
| `config.example.json` / `.env.example` | 配置模板 |
| `pyproject.toml` | 依赖和 `pytest` 配置（要求 Python `>=3.11,<3.13`） |

## 搭开发环境

```bash
# 安装运行依赖和测试依赖（pytest、pytest-asyncio）
uv sync --group dev

# 尚无配置文件时先复制模板
cp config.example.json config.json
cp .env.example .env

# 运行测试确认环境正常
uv run pytest
```

::: tip 无需真实账号即可运行测试
`tests/conftest.py` 会自动加载 `config.json`（不存在时回退至 `config.example.json`），拉取代码后可直接运行 `uv run pytest`。
:::

## 推荐阅读顺序

1. [编写第一个插件](/next5/dev/first-plugin) — 插件结构、`PluginMetadata`、命令和消息函数
2. [事件与消息](/next5/dev/events-and-messages) — 事件字段、消息段、`UniMessage`、`actions` 和协议差异
3. [运行时上下文与工具集](/next5/dev/runtime-context) — `bot.plugin_state`、`bot.plugin_support` 和 `Tools`
4. [权限与配置](/next5/dev/permissions-and-config) — 管理员判断、读配置、放数据和密钥
5. [插件管理与分发](/next5/dev/plugin-management) — 启用/禁用、热重载、依赖顺序和 AGPL-3.0 说明
6. [扩展 JianerAI](/next5/dev/jianerai-extensions) — 注册 `ToolSpec`、写 Agent Skills、接 MCP 和 Sub-Agent
7. [测试与调试](/next5/dev/testing) — `pytest` 写法、日志、常见坑位和提交前检查
