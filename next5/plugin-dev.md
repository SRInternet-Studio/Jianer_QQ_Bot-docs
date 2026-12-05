# 插件开发指南

简儿 NEXT 5 基于 **JianerCore**（`jianer-bot >= 0.93.0`）的插件系统，使用 `PluginMetadata`、`Alconna Command` 和跨平台 `UniMessage` 开发，支持单文件与目录插件以及原子热重载。

## 插件结构与生命周期

| 形态 | 路径示例 | 入口约定 |
| --- | --- | --- |
| 单文件插件 | `plugins/hello.py` | 文件自身 |
| 目录插件 | `plugins/hello/setup.py` | 固定为 `setup.py` |

- 文件或目录名以 `d_` 开头会被视为禁用插件，不会加载。
- 管理员可通过 `~重载插件`、`~启用插件 <名称>`、`~禁用插件 <名称>`、`~插件视角` 在线管理。

---

## 编写一个插件

### 最小命令插件示例

```python
from jianer.plugins import PluginMetadata
from jianer.plugins.builtin.alconna import Command, UniMessage

from bot import plugin_state
from bot import plugin_support as support

__plugin_meta__ = PluginMetadata(
    name="jianerbot-plugin-hello",
    description="向用户打招呼的示例插件。",
    usage="{reminder}你好 —> 回复问候",
    requires={"jianerbot-plugin-alconna"},
)

_REMINDER = str(plugin_state.get_runtime().get("reminder", "~"))


@Command(f"{_REMINDER}你好").handle()
async def _hello(event, actions):
    await support.send_text(event, actions, "你好！我是简儿。", reply=True)
    return True
```

::: tip 命名规范
`PluginMetadata.name` 建议使用 `jianerbot-plugin-<name>`，便于 `~启用插件` / `~禁用插件` 和依赖声明解析。`UniMessage` 与 `bot.plugin_support` 会自动兼容 Milky、OneBot 11 与飞书协议。
:::

---

## 常用项目上下文 API

插件通过 `bot.plugin_state` 与 `bot.plugin_support` 获取运行期上下文和跨平台工具（不再通过旧式参数反射注入）：

### `bot.plugin_state`

- `get_runtime()`：获取运行时状态字典，常用键：
  - `reminder`、`bot_name`、`bot_name_en`、`confused_word`
  - `root_users`、`super_users`、`manage_users`、`admins`、`supers`
  - `started_at`、`cooldowns`、`cooldowns1`
- `get_config()`：获取当前加载的宿主配置对象。
- `get_logger()`：获取宿主日志器。
- `get_plugin_module(plugin_id)`：获取其他已加载插件模块。

### `bot.plugin_support`

- 权限判断：`is_admin(event)`、`is_super(event)`、`root_user()`
- 协议能力：`protocol_name(actions)`、`is_qq_protocol(actions)`、`is_feishu_protocol(actions)`、`supports_group_admin(actions)`、`supports_native_forward(actions)`
- 消息发送：`send_text(event, actions, text, reply=...)`、`send_message(event, actions, payload, ...)`、`send_root_text(text, actions=...)`

---

## 事件订阅与清理

若插件需要监听非命令消息或系统通知（如入群、戳一戳、启动完成），可以在 `setup(client, manager)` 中订阅事件，并在 `shutdown()` 中释放资源：

```python
from jianer import events


async def _on_notify(event, actions):
    if isinstance(event, events.NotifyEvent) and event.sub_type == "poke":
        ...


def setup(client, manager):
    del manager
    client.subscribe(_on_notify, events.NotifyEvent)


async def shutdown():
    # 清理后台任务或打开的句柄
    ...
```

> 仅消息事件流中，返回 `True` 表示已消费并停止向后续插件/JianerAI 派发；返回 `False` 或 `None` 表示继续传递给后续处理器。

---

## 向 JianerAI 注册 Agent 工具

其他 JianerCore 插件可以显式导出 `provide_agent_tools(context)`（或 `create_agent_tool_provider(context)`），JianerAI 加载时会自动发现并以 `plugin_<插件ID>_<工具名>` 注册到 `ToolRegistry`：

```python
from plugins.JianerAI.tools import ToolRisk, ToolSpec


def provide_agent_tools(context):
    del context

    async def handle(tool_context, arguments):
        del tool_context
        return {"query": arguments["query"], "result": "ok"}

    return (
        ToolSpec(
            name="lookup",
            description="查询本插件提供的数据。",
            input_schema={
                "type": "object",
                "properties": {"query": {"type": "string"}},
                "required": ["query"],
                "additionalProperties": False,
            },
            handler=handle,
            risk=ToolRisk.READ_ONLY,
        ),
    )
```

注册的工具同样受 `agent_allowed_tools` 白名单、风险等级（`ToolRisk.MUTATING` 需在白名单显式放行）和超时策略约束。
