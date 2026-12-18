# 运行时上下文与工具集

简儿 NEXT 5 不再使用旧式的函数参数反射注入，而是通过 `bot.plugin_state`、`bot.plugin_support` 与 `Tools` 向插件提供统一的运行时上下文和工具能力。

## `bot.plugin_state`

导入方式：

```python
from bot import plugin_state
```

### 核心读取与查询接口

| 函数 | 返回值 / 说明 |
| --- | --- |
| `get_runtime() -> dict[str, Any]` | 获取宿主共享运行时状态字典（见下文完整字段表） |
| `get_config() -> Any` | 获取当前加载的 `BotConfig` 对象（`config.protocol`、`config.owner`、`config.others` 等） |
| `get_logger() -> Any` | 获取宿主 `Logger` 实例 |
| `get_plugin_module(plugin_id: str) -> Any \| None` | 按插件 ID（如 `"jianerbot-plugin-jianer-ai"`）获取已加载插件的模块对象 |
| `loaded_plugins() -> list[str]` | 返回当前已加载的插件 ID 列表 |
| `disabled_plugins() -> list[str]` | 返回当前被禁用（`d_` 前缀）的插件显示名列表 |
| `failed_plugins() -> list[str]` | 返回最近一次加载失败的插件错误信息列表 |
| `plugin_warnings() -> list[str]` | 返回最近一次加载产生的警告信息列表 |
| `plugin_help_text(exclude=None) -> str` | 按 `dependency_order` 渲染所有已加载插件的帮助文本（自动替换 `{reminder}`） |
| `find_plugin_path(plugin_name: str, *, enable: bool) -> Path \| None` | 根据插件名或 `PluginMetadata.name` 查找待启用（`enable=True`，带 `d_` 前缀）或待禁用（`enable=False`）的路径 |
| `reload_plugins(logger=None)` | 在**无运行中事件循环**时同步加载/重载插件（切勿在异步命令处理函数内直接调用，异步场景请使用 `await reload_plugins_async()`） |

### `runtime` 字典真实字段清单

`plugin_state.get_runtime()` 返回的字典包含宿主与内置插件共享的状态字段（已在 `main.py` 与 `bot/plugin_state.py` 中核实）：

| 键名 | 类型 | 说明 |
| --- | --- | --- |
| `reminder` | `str` | 命令触发前缀（来自 `config.others["reminder"]`，默认如 `"~"`） |
| `bot_name` | `str` | 机器人中文名称 |
| `bot_name_en` | `str` | 机器人英文名称 |
| `one_slogan` | `str` | 标语（`config.others["slogan"]`） |
| `confused_word` | `str` | 无权限时的提示模板（含 `{bot_name}` 占位符） |
| `root_users` | `list` | `ROOT_User` 名单（来自 `config.others["ROOT_User"]`） |
| `super_users` | `list` | `Super_User.ini` 中的用户列表（每次收到事件时刷新） |
| `manage_users` | `list` | `Manage_User.ini` 中的用户列表（每次收到事件时刷新） |
| `admins` | `list[str]` | 合并 `Super_User + ROOT_User + Manage_User`（含飞书绑定 `open_id`）后的管理员 ID 快照 |
| `supers` | `list[str]` | 合并 `Super_User + ROOT_User`（含飞书绑定 `open_id`）后的超级用户 ID 快照 |
| `cooldowns` | `dict` | ACG 生图冷却状态表 |
| `cooldowns1` | `dict` | Pixiv 生图冷却状态表 |
| `generating` | `bool` | 生图并发占用标记（可通过 `plugin_state.is_generating()` / `set_generating()` 访问） |
| `config` | `Any` | 当前配置对象引用 |
| `logger` | `Any` | 当前日志器引用 |
| `started_at` | `float` | 宿主启动时间戳（`time.time()`），用于计算运行时长 |
| `emoji_repeat_enabled` | `bool` | 单 emoji 复述功能开关（默认 `True`） |
| `emoji_send_count` | `Any` | 表情复述节流时间戳 |
| `self_service_titles` | `bool` | 自助分配群头衔开关（默认 `False`） |
| `wait_for_add_in` | `bool` | 入群邀请自动审批后的欢迎跳过标记 |

## `bot.plugin_support`

`bot.plugin_support` 封装了常用的跨平台能力检测、权限判断与消息发送函数：

```python
from bot import plugin_support as support
```

- **权限判断**：`is_admin(event)`、`is_super(event)`、`root_user()`、`admin_ids()`、`super_ids()`。
- **协议与能力**：`protocol_name(*sources)`、`is_qq_protocol(*sources)`、`is_feishu_protocol(*sources)`、`supports_group_admin(actions)`、`supports_group_list(actions)`、`supports_native_forward(actions)`。
- **消息发送**：
  - `await support.send_text(event, actions, text, reply=False)`
  - `await support.send_message(event, actions, payload, reply=False, mention=None)`
  - `await support.send_root_text(text, actions=None)` / `await support.send_root_message(payload, actions=None)`
- **群管与信息封装**：
  - `await support.nickname(uid, actions, sender=None)`：获取用户展示昵称。
  - `await support.group_list(actions)`：获取群列表（非 QQ 协议安全返回 `[]`）。
  - `await support.set_group_whole_ban(actions, group_id, enable)`、`await support.leave_group(actions, group_id)`、`await support.poke(actions, event)`。
- **其他辅助**：`support.target_for(event)`、`support.config_others()`、`support.help_mode_default()`、`support.has_emoji(text)`。

## `Tools/` 宿主工具函数

插件也可以复用 `Tools/tools.py` 与 `Tools/user_info.py` 中的基础工具函数：

| 函数 | 导入路径 | 说明 |
| --- | --- | --- |
| `get_user_nickname(uid, Manager, actions, sender=None)` | `Tools.tools` | 异步获取用户昵称（优先 `sender` 字段，再回退适配器查询） |
| `get_user_info(uid, Manager, actions)` | `Tools.tools` | 返回 `(success: bool, info_dict \| error_str)` |
| `get_system_info()` | `Tools.tools` | 获取 CPU、内存与 GPU（`pynvml` / `nvidia-smi`）使用率 |
| `seconds_to_hms(total_seconds)` | `Tools.tools` | 将秒数格式化为 `Xh, Ym, Zs` |
| `deal_image(image_bytes)` | `Tools.tools` | 将图片字节压缩至 10MB 以内（JPEG） |
| `amain(TEXT, voiceColor, rate, volume, pitch)` | `Tools.tools` | 使用 `edge_tts` 合成语音文件并返回路径 |
| `verfiy_pixiv(file_path)` | `Tools.tools` | 使用 Pillow 校验图片文件完整性 |
