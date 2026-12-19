# 编写第一个插件

插件统一放在 `plugins/` 目录下，支持单文件和文件夹两种写法。

## 目录形式

| 形式 | 示例 | 入口 | 什么时候用 |
| --- | --- | --- | --- |
| 单文件 | `plugins/hello.py`（或 `.pyw`） | 文件本身 | 代码不多、不用拆模块 |
| 文件夹 | `plugins/hello/setup.py` | 固定叫 `setup.py` | 需要拆多个文件或带资源文件 |

- 名字以 `d_` 开头（如 `plugins/d_hello.py` 或 `plugins/d_hello/`）会被跳过，相当于禁用。
- 文件夹插件里如果没有 `setup.py`，加载会直接报错。

## 定义 `__plugin_meta__`

每个插件顶部都要放一个 `__plugin_meta__`：

```python
from jianer.plugins import PluginMetadata

__plugin_meta__ = PluginMetadata(
    name="jianerbot-plugin-hello",
    description="向用户打招呼的示例插件。",
    usage="{reminder}你好 —> 回复问候",
    requires={"jianerbot-plugin-alconna"},
)
```

- `name`（必填）：必须符合 `jianerbot-plugin-{name}`（只用小写字母、数字和连字符 `-`）。
- `description`：简短介绍；没写 `usage` 时，帮助菜单会直接用它。
- `usage`：命令说明，支持多行；里面的 `{reminder}` 会自动换成当前配置的命令前缀（比如 `~`）。
- `requires`：依赖的其他插件 ID。用到 `@Command` 或 `UniMessage` 时，加上 `"jianerbot-plugin-alconna"`，保证它先加载。

## 收消息的两种写法

### 写法一：直接写 `on_message`

```python
async def on_message(event, actions) -> bool:
    ...
```

还可以按需要写另外两个：
- `async def on_message_observe(event, actions) -> None`：每条带 `message` 和 `user_id` 的消息都会调用该函数，不会中断后续插件派发。
- `async def on_message_fallback(event, actions) -> bool`：前面所有插件和命令都没处理时才触发（`JianerAI` 就是用它接聊天的）。

返回值：
- 返回 `True`：这条消息已经处理完了，后面的插件和 `JianerAI` 不会再收到。
- 返回 `False` 或 `None`：继续往下传给后面的插件。

### 写法二：用 `@Command` 装饰器

```python
from jianer.plugins import PluginMetadata
from jianer.plugins.builtin.alconna import Command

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

::: tip 关于 `@Command` 的返回值
只要命令匹配成功，且返回值**不是 `False`**（包括未显式 `return` 时的 `None`），框架都会视作已处理并停止后续派发。匹配后若要继续交给其他插件，需显式 `return False`。
:::

## 启动与关闭：`setup` 与 `shutdown`

如果要在加载时订阅通知/请求事件、开后台任务，或者在重载/退出时清理资源，可以导出 `setup` 和 `shutdown`：

```python
from jianer import events


async def _on_notify(event, actions):
    if isinstance(event, events.NotifyEvent) and event.sub_type == "poke":
        ...


def setup(client, manager):
    del manager
    client.subscribe(_on_notify, events.NotifyEvent)


async def shutdown(client, manager):
    del client, manager
    # 取消后台任务、关闭连接等
```

::: warning 注意参数
- `setup(client, manager)` 必须是**普通函数**（不能加 `async`），接收 `(client, manager)` 两个参数。
- `shutdown(client, manager)` 同样接收 `(client, manager)` 两个参数，加不加 `async` 都行。
:::

## 完整例子

下面是一个同时用了 `@Command` 和 `on_message` 的文件夹插件 `plugins/echo_demo/setup.py`：

```python
"""plugins/echo_demo/setup.py 示例"""

from __future__ import annotations

from jianer import common as Manager
from jianer import segments as Segments
from jianer.plugins import PluginMetadata
from jianer.plugins.builtin.alconna import Command

from bot import plugin_state
from bot import plugin_support as support

__plugin_meta__ = PluginMetadata(
    name="jianerbot-plugin-echo-demo",
    description="复读示例插件。",
    usage="{reminder}复读 <内容> —> 原样回复",
    requires={"jianerbot-plugin-alconna"},
)

_REMINDER = str(plugin_state.get_runtime().get("reminder", "~"))


@Command(f"{_REMINDER}复读").handle()
async def _echo_command(event, actions):
    text = str(getattr(event, "msg_str", "") or "").strip()
    prefix = f"{_REMINDER}复读"
    content = text[len(prefix) :].strip() if text.startswith(prefix) else ""
    if not content:
        await support.send_text(event, actions, f"用法：{prefix} 你好", reply=True)
        return True

    msg = Manager.Message(
        Segments.Reply(str(event.message_id)),
        Segments.Text(content),
    )
    await actions.send(group_id=event.group_id, user_id=event.user_id, message=msg)
    return True


async def on_message(event, actions):
    if str(getattr(event, "msg_str", "") or "").strip() == "echo-ping":
        await support.send_text(event, actions, "echo-pong")
        return True
    return False
```

### 加载与测试

1. 把文件存成 `plugins/echo_demo/setup.py`。
2. 重启机器人，或者让管理员在群里发 `~重载插件`。
3. 没有连协议端也能用 `pytest` 调 `bot.plugin_state.reload_plugins()` 和 `dispatch_normal()` 来测，写法见 [测试与调试](/next5/dev/testing)。
