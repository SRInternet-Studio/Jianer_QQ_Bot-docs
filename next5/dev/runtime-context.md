# 运行时上下文与工具集

NEXT 5 插件通过 `bot.plugin_state`、`bot.plugin_support` 和 `Tools/` 获取共享状态与公共函数，不再依赖旧版的函数参数自动注入。

## `bot.plugin_state`

```python
from bot import plugin_state
```

### 常用函数

| 函数 | 说明 |
| --- | --- |
| `get_runtime() -> dict[str, Any]` | 获取全局共享的 `runtime` 字典（字段见下表） |
| `get_config() -> Any` | 获取当前加载的配置对象（`config.protocol`、`config.owner`、`config.others` 等） |
| `get_logger() -> Any` | 获取主程序 `Logger` |
| `get_plugin_module(plugin_id: str) -> Any \| None` | 按插件 ID（如 `"jianerbot-plugin-jianer-ai"`）获取已加载的插件模块 |
| `loaded_plugins() -> list[str]` | 已加载的插件 ID 列表 |
| `disabled_plugins() -> list[str]` | 被 `d_` 禁用的插件列表 |
| `failed_plugins() -> list[str]` | 上次加载失败的插件报错列表 |
| `plugin_warnings() -> list[str]` | 上次加载产生的警告列表 |
| `plugin_help_text(exclude=None) -> str` | 按依赖顺序拼出所有插件的帮助文本（自动替换 `{reminder}`） |
| `find_plugin_path(plugin_name: str, *, enable: bool) -> Path \| None` | 按名字或插件 ID 找待启用/待禁用的插件路径 |
| `reload_plugins(logger=None)` | 同步重载插件（**不要在 `async def` 中调用**，异步环境使用 `await reload_plugins_async()`） |

### `runtime` 字典里的常用键

| 键名 | 类型 | 说明 |
| --- | --- | --- |
| `reminder` | `str` | 命令前缀（默认 `"~"`） |
| `bot_name` | `str` | 机器人中文名 |
| `bot_name_en` | `str` | 机器人英文名 |
| `one_slogan` | `str` | 标语（`config.others["slogan"]`） |
| `confused_word` | `str` | 无权限时的提示模板（带 `{bot_name}`） |
| `root_users` | `list` | `config.others["ROOT_User"]` |
| `super_users` | `list` | `Super_User.ini` 里的名单（每次来消息时刷新） |
| `manage_users` | `list` | `Manage_User.ini` 里的名单（每次来消息时刷新） |
| `admins` | `list[str]` | 合并 `Super_User + ROOT_User + Manage_User`（含飞书绑定的 `open_id`） |
| `supers` | `list[str]` | 合并 `Super_User + ROOT_User`（含飞书绑定的 `open_id`） |
| `cooldowns` | `dict` | ACG 生图冷却表 |
| `cooldowns1` | `dict` | Pixiv 生图冷却表 |
| `generating` | `bool` | 生图占用标记（也可用 `plugin_state.is_generating()` / `set_generating()`） |
| `config` | `Any` | 当前配置对象 |
| `logger` | `Any` | 当前日志器 |
| `started_at` | `float` | 启动时间戳（`time.time()`） |
| `emoji_repeat_enabled` | `bool` | 单 emoji 复述开关（默认 `True`） |
| `emoji_send_count` | `Any` | 表情复述节流时间戳 |
| `self_service_titles` | `bool` | 自助头衔开关（默认 `False`） |
| `wait_for_add_in` | `bool` | 自动同意入群后跳过重复欢迎的标记 |

## `bot.plugin_support`

常用发送、权限和协议判断函数都在这里：

```python
from bot import plugin_support as support
```

- **权限**：`is_admin(event)`、`is_super(event)`、`root_user()`、`admin_ids()`、`super_ids()`
- **协议**：`protocol_name(*sources)`、`is_qq_protocol(*sources)`、`is_feishu_protocol(*sources)`、`supports_group_admin(actions)`、`supports_group_list(actions)`、`supports_native_forward(actions)`
- **发消息**：
  - `await support.send_text(event, actions, text, reply=False)`
  - `await support.send_message(event, actions, payload, reply=False, mention=None)`
  - `await support.send_root_text(text, actions=None)` / `await support.send_root_message(payload, actions=None)`
- **群管与查询**：
  - `await support.nickname(uid, actions, sender=None)`
  - `await support.group_list(actions)`（非 QQ 协议直接返回 `[]`）
  - `await support.set_group_whole_ban(actions, group_id, enable)`、`await support.leave_group(actions, group_id)`、`await support.poke(actions, event)`
- **其他**：`support.target_for(event)`、`support.config_others()`、`support.help_mode_default()`、`support.has_emoji(text)`

## `Tools/` 里的常用函数

| 函数 | 导入路径 | 说明 |
| --- | --- | --- |
| `get_user_nickname(uid, Manager, actions, sender=None)` | `Tools.tools` | 获取昵称（先看 `sender`，没有再调接口查） |
| `get_user_info(uid, Manager, actions)` | `Tools.tools` | 返回 `(是否成功, 信息字典或错误文本)` |
| `get_system_info()` | `Tools.tools` | 查 CPU、内存和 GPU 占用 |
| `seconds_to_hms(total_seconds)` | `Tools.tools` | 秒数转 `Xh, Ym, Zs` |
| `deal_image(image_bytes)` | `Tools.tools` | 把图片压到 10MB 以内（JPEG） |
| `amain(TEXT, voiceColor, rate, volume, pitch)` | `Tools.tools` | 用 `edge_tts` 生成语音并返回文件路径 |
| `verfiy_pixiv(file_path)` | `Tools.tools` | 用 Pillow 检查图片是否损坏 |
