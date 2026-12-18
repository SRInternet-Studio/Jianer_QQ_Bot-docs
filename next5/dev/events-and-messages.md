# 事件与消息

本页介绍 JianerCore（`jianer.events`、`jianer.segments`、`jianer.common`、`UniMessage`）的事件结构、消息段构造、发送动作以及 Milky / OneBot 11 / 飞书协议之间的关键差异。

## 事件体系（`jianer.events`）

所有协议事件均继承自 `jianer.events.Event`，通过 `post_type` 与子类型注册到 `EventManager`。

### 通用事件属性

每个 `Event` 实例包含以下核心属性：

| 属性 | 类型 / 说明 |
| --- | --- |
| `time` | 事件时间戳（原始字段） |
| `time_str` | 由宿主 `main.py` 注入的本地时间字符串（`HH:MM:SS`） |
| `protocol` | 规范化后的小写协议名（如 `"milky"`、`"onebot"`、`"feishu"`） |
| `self_id` | 机器人自身 ID（字符串） |
| `post_type` | `"message"`、`"notice"` 或 `"request"` |
| `user_id` | 触发事件的用户 ID（字符串或 `None`） |
| `group_id` | 群/会话组 ID（私聊消息强制为 `None`） |
| `conversation_id` | 会话标识（群聊默认取 `group_id`，私聊取 `user_id`） |
| `is_owner` / `blocked` / `is_silent` | 根据 `config.json` 中 `owner`、`black_list`、`silents` 计算的布尔标志 |
| `data` | 原始事件字典副本 |

### 消息事件（`MessageEvent`）

`MessageEvent` 在 `Event` 基础上增加：

- `sub_type`：子类型（如 `"normal"`、`"friend"`）
- `message_id`：消息 ID（字符串）
- `message`：`jianer.common.Message` 对象（可迭代的消息段列表）
- `msg_str`：`str(self.message)` 得到的消息文本（在宿主通过 `plugin_dispatch_pipeline` 派发时，会通过代理保留标准化后的命令文本）

具体子类：

- **`PrivateMessageEvent`**（`message.private`）：额外包含 `sender: PrivateSender`（`user_id`、`nickname`、`sex`、`age`）。
- **`GroupMessageEvent`**（`message.group`）：额外包含 `sender: GroupSender`（`user_id`、`nickname`、`card`、`role`、`title` 等）、`anonymous: GroupAnonymous` 以及 `is_mentioned: bool`（消息中是否 @ 了机器人自身）。

### 通知事件（`NoticeEvent`）

`NoticeEvent` 带有 `notice_type`，在 `jianer/events.py` 中注册了以下 13 种具体通知事件（可在 `setup(client, manager)` 中通过 `client.subscribe(handler, events.<Class>)` 订阅）：

| 事件类 | `post_type.notice_type` | 常用特有属性 |
| --- | --- | --- |
| `GroupFileUploadEvent` | `notice.group_upload` | `file` |
| `GroupAdminEvent` | `notice.group_admin` | `sub_type`（`"set"` / `"unset"`） |
| `GroupMemberDecreaseEvent` | `notice.group_decrease` | `sub_type`、`operator_id` |
| `GroupMemberIncreaseEvent` | `notice.group_increase` | `sub_type`、`operator_id` |
| `GroupMuteEvent` | `notice.group_ban` | `sub_type`（`"ban"` 等）、`operator_id`、`duration` |
| `FriendAddEvent` | `notice.friend_add` | — |
| `GroupRecallEvent` | `notice.group_recall` | `operator_id`、`message_id` |
| `FriendRecallEvent` | `notice.friend_recall` | `message_id` |
| `NotifyEvent` | `notice.notify` | `sub_type`（如 `"poke"`）、`target_id`、`honor_type` |
| `GroupEssenceEvent` | `notice.essence` | `sub_type`（`"add"` 等）、`sender_id`、`operator_id`、`message_id` |
| `MessageReactionEvent` | `notice.reaction` | `message_id`、`operator_id`、`sub_type`、`code`、`count` |
| `BotMenuEvent` | `notice.bot_menu` | `operator_id`、`operator_name`、`event_key`、`feishu_event` |
| `BotOnLineEvent` | `notice.bot_online` | `reason` |

### 请求事件（`RequestEvent`）

`RequestEvent` 带有 `comment`（附言）与 `flag`（适配器不透明令牌，用于审批）：

- **`FriendAddRequestEvent`**（`request.friend`）：好友申请。
- **`GroupAddInviteEvent`**（`request.group`）：加群申请或入群邀请，额外包含 `sub_type`（如 `"add"` / `"invite"`）。

### 监听器生命周期通知

- `HyperNotify`、`HyperListenerStartNotify`（含 `connection`）、`HyperListenerStopNotify`：可用于在连接就绪后启动定时任务。

## 消息段与消息构造

### `jianer.segments` 与 `jianer.common.Message`

常用消息段位于 `jianer.segments`：

```python
from jianer import common as Manager, segments as Segments

msg = Manager.Message(
    Segments.Reply(str(event.message_id)),
    Segments.At(str(event.user_id)),
    Segments.Text(" 你好！"),
    Segments.Image.build("assets/bg.jpeg"),
)

await actions.send(group_id=event.group_id, message=msg)
```

常用消息段类型：

- `Segments.Text(text)`：纯文本。
- `Segments.Image(file, summary="[Image]", url=None)`：图片；`Segments.Image.build(path)` 会自动把本地存在的文件路径转为 `file://...` URI，或保留 `http` / `file:` / `base64:`。
- `Segments.At(qq)`：提及某用户。
- `Segments.Reply(id)`：回复指定 `message_id`。
- `Segments.Faces(id)`：QQ 表情。
- `Segments.Record(file)` / `Segments.Video(file)`：语音 / 视频（同样支持 `.build(path)`）。
- `Segments.Poke(type, id)`：戳一戳消息段。
- `Segments.Forward(id)` / `Segments.Node(user_id, nickname, content)` / `Segments.CustomNode(user_id, nick_name, content)`：合并转发相关段。
- `Segments.Json(data)`：JSON 卡片。

也可以通过链式构造器生成消息：

```python
msg = Manager.Message.builder.text("hello").at("123456").build()
```

### `UniMessage` 与 `bot.plugin_support`

在需要跨平台兼容时，推荐使用 `UniMessage`（`jianer.plugins.builtin.alconna`）或 `bot.plugin_support`：

```python
from jianer.plugins.builtin.alconna import Target, UniMessage
from bot import plugin_support as support

# 快速发送文本并回复原消息
await support.send_text(event, actions, "收到！", reply=True)

# 组合文本与图片发送
await support.send_message(
    event,
    actions,
    UniMessage.text("结果如下：\n") + UniMessage.image(local_image_path),
    reply=True,
)

# 主动向指定群或私聊发送
await UniMessage.text("定时通知").send(target=Target.group("123456"), actions=actions)
```

## `actions` 常用接口

`actions`（`jianer.adapters.listener.Actions`）封装了跨平台操作：

| 方法 | 说明 |
| --- | --- |
| `await actions.send(message, group_id=..., user_id=...)` | 发送群聊或私聊消息，返回 `common.Ret[MsgSendRsp]` |
| `await actions.del_message(message_id)` | 撤回消息 |
| `await actions.get_msg(msg_id)` | 获取消息详情 |
| `await actions.get_login_info()` | 获取当前登录机器人信息 |
| `await actions.get_stranger_info(user_id)` | 获取用户信息 |
| `await actions.get_group_info(group_id)` / `get_group_member_info(group_id, user_id)` | 获取群信息 / 群成员信息 |
| `await actions.set_group_kick(group_id, user_id)` / `set_group_ban(group_id, user_id, duration=60)` | 踢出 / 禁言群成员 |
| `await actions.set_essence_msg(message_id)` | 设置精华消息 |
| `await actions.set_group_add_request(flag, sub_type, approve, reason=...)` | 处理加群/邀请请求 |
| `await actions.send_group_forward_msg(group_id, message)` | 发送群合并转发消息 |
| `await actions.resolve_reference(message_id, conversation=...)` | 解析引用消息 |
| `await actions.resolve_media(request, conversation=...)` | 安全解析受控媒体资源 |
| `actions.custom.<api_name>(...)` | 调用底层协议扩展接口（如 `get_group_list()`、`group_poke()`） |

## 协议差异与兼容建议（Milky / OneBot 11 / 飞书）

宿主同时支持 **Milky**、**OneBot 11** 与 **飞书（Feishu）**。编写跨协议插件时应注意以下差异：

1. **能力检测优先于硬编码**：使用 `bot.plugin_support` 提供的检测函数：
   - `support.protocol_name(actions)`：返回小写协议名（`"milky"`、`"onebot"`、`"feishu"`）。
   - `support.is_qq_protocol(actions)` / `support.is_feishu_protocol(actions)`。
   - `support.supports_group_admin(actions)` / `support.supports_group_list(actions)`：目前仅 QQ 协议（Milky / OneBot 11）返回 `True`；飞书下调用群管或群列表操作应返回友好提示（如 `support.UNSUPPORTED_GROUP_ADMIN`）。
   - `support.supports_native_forward(actions)`：检查 `actions.capabilities` 是否包含 `Capability.NATIVE_GROUP_FORWARD`。
2. **群消息文本与 `@` 预处理**：
   - 在 **QQ 协议（Milky / OneBot 11）** 下，宿主传递给插件的 `event.msg_str` 会仅拼接 `Segments.Text` 文本段（不消费 `At` 段，以便插件仍可从 `event.message` 检查 `@` 对象）。
   - 在 **飞书** 下，宿主会剥离消息开头的 `@机器人` 或 `@_user_N` 占位符及零宽字符，并在检测到开头的 `@_user_N` 时自动将 `event.is_mentioned` 设为 `True`。
3. **身份标识格式**：飞书的用户 ID 通常为 `open_id`（字符串），QQ 为数字字符串。因此比较 `user_id`、`group_id` 时**始终按 `str` 比较**，不要强转为 `int`。
