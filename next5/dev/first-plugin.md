# 编写第一个插件

简儿 NEXT 5 的插件由 JianerCore 的 `PluginManager` 统一发现与加载。本页介绍插件的两种目录形态、元数据规范、消息处理方式与生命周期钩子。

## 插件目录形态

所有插件都放置在仓库根目录的 `plugins/` 下：

| 形态 | 路径示例 | 入口文件 | 适用场景 |
| --- | --- | --- | --- |
| 单文件插件 | `plugins/hello.py`（或 `.pyw`） | 文件自身 | 逻辑简单、无额外模块的小型插件 |
| 目录插件 | `plugins/hello/setup.py` | 固定为 `setup.py` | 需要拆分子模块、携带资源或测试的插件 |

- 名称以 `d_` 开头（如 `plugins/d_hello.py` 或 `plugins/d_hello/`）会被视为已禁用，加载器会跳过它。
- 目录插件缺少 `setup.py` 会直接报错并阻止该轮加载完成。

## 元数据 `PluginMetadata`

每个插件必须在模块顶层定义 `__plugin_meta__`，且必须是 `jianer.plugins.PluginMetadata` 实例：

```python
from jianer.plugins import PluginMetadata

__plugin_meta__ = PluginMetadata(
    name="jianerbot-plugin-hello",
    description="向用户打招呼的示例插件。",
    usage="{reminder}你好 —> 回复问候",
    requires={"jianerbot-plugin-alconna"},
)
```

字段说明：

- `name`（必填）：插件唯一 ID，必须匹配正则 `^jianerbot-plugin-[a-z0-9]+(?:-[a-z0-9]+)*$`（即 `jianerbot-plugin-{name}`，仅限小写字母、数字和连字符）。
- `description`：插件简短描述；当 `usage` 为空时，帮助文本会回退使用 `description`。
- `usage`：命令用法说明，支持多行；其中的 `{reminder}` 占位符会在生成帮助文本时自动替换为当前配置的触发前缀（如 `~`）。
- `requires`：依赖的其他插件 ID 集合。若插件使用了 `@Command` 或 `UniMessage`，建议显式声明 `requires={"jianerbot-plugin-alconna"}`，确保 `jianerbot-plugin-alconna` 先于本插件加载。

## 两种消息处理方式

### 方式一：原生消息钩子 `on_message`

`PluginManager` 会在消息派发阶段调用插件模块导出的异步（或同步）钩子函数：

- `async def on_message(event, actions) -> bool`：常规消息处理。
- `async def on_message_observe(event, actions) -> None`：在常规派发前观察每条带 `message` 与 `user_id` 的事件，不阻断后续插件。
- `async def on_message_fallback(event, actions) -> bool`：当所有常规插件与宿主命令都未消费该消息时触发（如 `JianerAI`）。

**返回值约定**：

- 返回 `True`：表示消息已被当前插件消费，停止向后续插件及 `JianerAI` 派发。
- 返回 `False` 或 `None`：表示未处理，继续交给后续插件。

### 方式二：Alconna `@Command` 装饰器

借助内置插件 `jianerbot-plugin-alconna`，可以直接用 `@Command(...).handle()` 声明命令：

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

::: tip `@Command` 的返回值行为
在 `jianer.plugins.builtin.alconna` 中，只要命令匹配成功且处理函数返回值**不是 `False`**（包括返回 `True` 或 `None`），`CommandMatcher.dispatch` 就会将该消息标记为已处理并停止后续插件。若想在匹配后放行给其他插件，需显式 `return False`。
:::

## 生命周期钩子：`setup` 与 `shutdown`

若插件需要在加载时订阅通知/请求事件、启动后台任务，或在重载/退出时释放资源，可导出 `setup` 和 `shutdown`：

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
    # 清理后台任务、关闭连接或刷新缓存
```

::: warning 注意参数签名
- `setup(client, manager)` 是**同步函数**，接收 `(client, manager)` 两个参数；若返回协程对象会被关闭并报错。
- `shutdown(client, manager)` 同样接收 `(client, manager)` 两个参数，可为同步或异步函数。
:::

## 完整可运行示例

下面展示一个同时支持 `@Command` 命令和 `on_message` 原生钩子的目录插件 `plugins/echo_demo/setup.py`：

```python
"""最小可运行目录插件示例：plugins/echo_demo/setup.py"""

from __future__ import annotations

from jianer import common as Manager
from jianer import segments as Segments
from jianer.plugins import PluginMetadata
from jianer.plugins.builtin.alconna import Command

from bot import plugin_state
from bot import plugin_support as support

__plugin_meta__ = PluginMetadata(
    name="jianerbot-plugin-echo-demo",
    description="复读与打招呼示例插件。",
    usage=(
        "{reminder}你好 —> 回复问候\n"
        "{reminder}复读 <内容> —> 原样复读"
    ),
    requires={"jianerbot-plugin-alconna"},
)

_REMINDER = str(plugin_state.get_runtime().get("reminder", "~"))


@Command(f"{_REMINDER}你好").handle()
async def _cmd_hello(event, actions):
    await support.send_text(event, actions, "你好！", reply=True)
    return True


async def on_message(event, actions):
    text = str(getattr(event, "msg_str", "") or "").strip()
    prefix = f"{_REMINDER}复读 "
    if not text.startswith(prefix):
        return False
    content = text[len(prefix):].strip()
    if not content:
        return False
    if getattr(event, "group_id", None) is not None:
        await actions.send(
            group_id=event.group_id,
            message=Manager.Message(Segments.Text(content)),
        )
    else:
        await actions.send(
            user_id=event.user_id,
            message=Manager.Message(Segments.Text(content)),
        )
    return True
```

## 加载与测试

1. 将文件保存到 `plugins/echo_demo/setup.py`（或单文件 `plugins/echo_demo.py`）。
2. 若机器人正在运行，管理员可在群聊发送 `~重载插件` 完成热重载，再发送 `~插件视角` 确认 `jianerbot-plugin-echo-demo` 出现在已加载列表中。
3. 本地无协议端时，可使用 `pytest` 配合 `bot.plugin_state.reload_plugins()` 和 `dispatch_normal()` 进行单元测试，详见 [测试与调试](/next5/dev/testing)。
