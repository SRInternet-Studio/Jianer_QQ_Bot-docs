# 事件与消息

这里整理了 `jianer.events`、`jianer.segments`、`UniMessage`、`actions` 的常用字段和方法，以及 Milky / OneBot 11 / 飞书三端写插件时容易遇到的差异。

## 事件（`jianer.events`）

### 通用字段

| 字段 | 说明 |
| --- | --- |
| `time` | 原始时间戳 |
| `time_str` | 本地时间字符串（`HH:MM:SS`） |
| `protocol` | 小写协议名（`"milky"`、`"onebot"`、`"feishu"`） |
| `self_id` | 机器人自己的 ID（字符串） |
| `post_type` | `"message"`、`"notice"` 或 `"request"` |
| `user_id` | 触发事件的用户 ID（字符串或 `None`） |
| `group_id` | 群 ID（私聊时是 `None`） |
| `conversation_id` | 会话 ID（群聊取 `group_id`，私聊取 `user_id`） |
| `is_owner` / `blocked` / `is_silent` | 根据 `config.json` 里的 `owner`、`black_list`、`silents` 算出来的布尔值 |
| `data` | 原始事件字典 |

### 消息事件（`MessageEvent`）

在通用字段之外多了：
- `sub_type`：比如 `"normal"`、`"friend"`
- `message_id`：消息 ID（字符串）
- `message`：`jianer.common.Message` 对象（可遍历里面的消息段）
- `msg_str`：消息纯文本

两个常用子类：
- **`PrivateMessageEvent`**（`message.private`）：多了 `sender: PrivateSender`（`user_id`、`nickname`、`sex`、`age`）。
- **`GroupMessageEvent`**（`message.group`）：多了 `sender: GroupSender`（`user_id`、`nickname`、`card`、`role`、`title` 等）、`anonymous: GroupAnonymous` 和 `is_mentioned: bool`（是不是 `@` 了机器人）。

### 通知事件（`NoticeEvent`）

带 `notice_type`，在 `setup(client, manager)` 里用 `client.subscribe(handler, events.<类名>)` 订阅：

| 事件类 | `post_type.notice_type` | 常用属性 |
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

带 `comment`（验证附言）和 `flag`（审批用的标识）：
- **`FriendAddRequestEvent`**（`request.friend`）：好友申请。
- **`GroupAddInviteEvent`**（`request.group`）：加群申请或入群邀请，带 `sub_type`（`"add"` / `"invite"`）。

### 连接状态通知

- `HyperNotify`、`HyperListenerStartNotify`（带 `connection`）、`HyperListenerStopNotify`：想等连接连上再启动定时任务时可以订阅它。

## 拼消息和发消息

### `jianer.segments` 与 `jianer.common.Message`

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

常用消息段：
- `Segments.Text(text)`：文本
- `Segments.Image(file, summary="[Image]", url=None)`：图片。用 `.build(path)` 可以自动把本地路径转成 `file://...`
- `Segments.At(qq)`：`@` 某人
- `Segments.Reply(id)`：引用回复
- `Segments.Faces(id)`：QQ 表情
- `Segments.Record(file)` / `Segments.Video(file)`：语音 / 视频（同样支持 `.build(path)`）
- `Segments.Poke(type, id)`：戳一戳
- `Segments.Forward(id)` / `Segments.Node(...)` / `Segments.CustomNode(...)`：合并转发
- `Segments.Json(data)`：JSON 卡片

也可以链式拼：

```python
msg = Manager.Message.builder.text("hello").at("123456").build()
```

### `UniMessage` 与 `bot.plugin_support`

需要同时兼容 QQ 和飞书时，推荐用 `UniMessage` 或 `bot.plugin_support`：

```python
from jianer.plugins.builtin.alconna import Target, UniMessage
from bot import plugin_support as support

# 发文字并回复原消息
await support.send_text(event, actions, "收到！", reply=True)

# 文字 + 图片一起发
await support.send_message(
    event,
    actions,
    UniMessage.text("结果如下：\n") + UniMessage.image(local_image_path),
    reply=True,
)

# 主动发到指定群
await UniMessage.text("定时通知").send(target=Target.group("123456"), actions=actions)
```

## `actions` 常用方法

| 方法 | 说明 |
| --- | --- |
| `await actions.send(message, group_id=..., user_id=...)` | 发群聊或私聊消息 |
| `await actions.del_message(message_id)` | 撤回消息 |
| `await actions.get_msg(msg_id)` | 查消息详情 |
| `await actions.get_login_info()` | 查机器人账号信息 |
| `await actions.get_stranger_info(user_id)` | 查用户资料 |
| `await actions.get_group_info(group_id)` / `get_group_member_info(group_id, user_id)` | 查群信息 / 群成员信息 |
| `await actions.set_group_kick(group_id, user_id)` / `set_group_ban(group_id, user_id, duration=60)` | 踢人 / 禁言 |
| `await actions.set_essence_msg(message_id)` | 设精华消息 |
| `await actions.set_group_add_request(flag, sub_type, approve, reason=...)` | 处理加群/邀请 |
| `await actions.send_group_forward_msg(group_id, message)` | 发群合并转发 |
| `await actions.resolve_reference(message_id, conversation=...)` | 读取被引用的消息 |
| `await actions.resolve_media(request, conversation=...)` | 读取消息里的图片/音视频资源 |
| `actions.custom.<api_name>(...)` | 调底层协议自有接口（如 `get_group_list()`、`group_poke()`） |

## 三端写插件时的注意点

1. **先判能力再调接口**：用 `bot.plugin_support` 的工具函数：
   - `support.protocol_name(actions)`：`"milky"`、`"onebot"` 或 `"feishu"`
   - `support.is_qq_protocol(actions)` / `support.is_feishu_protocol(actions)`
   - `support.supports_group_admin(actions)` / `support.supports_group_list(actions)`：目前只有 QQ 协议返回 `True`；飞书里遇到不支持的功能，直接回 `support.UNSUPPORTED_GROUP_ADMIN` 之类提示就行
   - `support.supports_native_forward(actions)`：看支不支持原生合并转发
2. **群消息文本和 `@`**：
   - **QQ（Milky / OneBot 11）**：`event.msg_str` 只拼纯文本段，插件想查 `@` 谁要去 `event.message` 里看。
   - **飞书**：框架会自动去掉消息开头的 `@机器人` / `@_user_N` 和看不见的空白字符，检测到开头的 `@_user_N` 时把 `event.is_mentioned` 设为 `True`。
3. **ID 一律按字符串比**：飞书用户 ID 是 `open_id` 字符串，QQ 是数字字符串。比较 `user_id`、`group_id` 时不要转成 `int`，统一按 `str` 比较。
