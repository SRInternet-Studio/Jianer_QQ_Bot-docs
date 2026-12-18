# 权限与配置

本页介绍简儿 NEXT 5 的三级权限体系、插件权限校验方法、配置读取方式以及数据与密钥的存放规范。

## 三级权限体系

宿主通过 `bot/auth_store.py` 与 `main.py` 中的 `build_auth_groups()` 维护三层权限组：

1. **`ROOT_User`**：配置于 `config.json -> others.ROOT_User`（只读，不会写入 `.ini` 文件）。拥有最高权限。
2. **`Super_User`**：持久化在根目录 `Super_User.ini`，每行一个用户 ID。
3. **`Manage_User`**：持久化在根目录 `Manage_User.ini`，每行一个用户 ID。

每次收到事件时，宿主都会重新构建运行时快照：

- `admins`（对应 `support.is_admin(event)`）：`Super_User + ROOT_User + Manage_User`
- `supers`（对应 `support.is_super(event)`）：`Super_User + ROOT_User`
- **飞书模式自动映射**：当 `config.protocol` 为 `feishu` 时，`build_auth_groups()` 会读取飞书绑定表（`bot/feishu_bindings.py`），若绑定的 QQ 号位于 `admins` 或 `supers` 中，对应的飞书 `open_id` 也会自动加入相应的运行时权限集合。

### 在插件中校验权限

推荐使用 `bot.plugin_support`：

```python
from bot import plugin_state
from bot import plugin_support as support


async def _admin_only_handler(event, actions):
    if not support.is_admin(event):
        runtime = plugin_state.get_runtime()
        template = str(runtime.get("confused_word") or "{bot_name}不能这么做。")
        bot_name = str(runtime.get("bot_name") or "简儿")
        await support.send_text(event, actions, template.format(bot_name=bot_name))
        return True

    # 已通过管理员校验
    ...
    return True
```

其他常用权限辅助函数：

- `support.is_super(event)`：校验是否为 `Super_User` 或 `ROOT_User`。
- `support.root_user()`：返回首个非空 `ROOT_User` ID（无则返回 `None`）。
- `support.admin_ids()` / `support.super_ids()`：返回字符串 ID 集合（`set[str]`）。
- `bot.auth_store.read_user_groups()` / `write_user_groups(s, m, root_users=...)`：读写 `Super_User.ini` 与 `Manage_User.ini`（写入时会自动去重并剔除 `ROOT_User`）。

## 读取配置

### 1. 读取 `config.json`

通过 `plugin_state.get_config()` 获取 `BotConfig` 对象，或用 `support.config_others()` 获取 `others` 字典副本：

```python
from bot import plugin_state
from bot import plugin_support as support

config = plugin_state.get_config()
protocol = str(getattr(config, "protocol", "")).lower()

others = support.config_others()
custom_value = others.get("my_plugin_option", "default")
```

### 2. 读取 `.env` 环境变量

宿主或插件可通过 `python-dotenv`（已在核心依赖中）与 `os.getenv` 读取仓库根目录 `.env` 中的配置（例如第三方 API Key、端点地址）：

```python
import os
from dotenv import load_dotenv

load_dotenv()
api_key = os.getenv("MY_PLUGIN_API_KEY", "").strip()
```

### 3. 插件独立配置文件

较复杂的插件可以将配置存放在独立目录或文件（例如 `aiconfig/` 或 `data/<plugin_name>/config.json`），并在仓库中提供 `.example` 模板文件（如 `aiconfig/embedding.json.example`），避免直接提交包含个人凭据的配置文件。

## 数据存储与密钥安全

| 目录 / 文件 | 用途 | 注意事项 |
| --- | --- | --- |
| `data/` | 持久化业务数据（如 `data/jianer_ai/`、`data/maimaidx/`） | 按插件名划分子目录；结构化数据建议先写临时文件再替换，或使用 SQLite |
| `temps/` | 临时文件（如渲染后的图片、TTS 音频） | 使用完毕后应及时清理，避免磁盘膨胀 |
| `secrets/` | 私钥、PEM 证书等敏感凭据 | **严禁提交到 Git** |
| `Super_User.ini` / `Manage_User.ini` | 运行时权限名单 | 通过 `bot.auth_store` 读写，不要直接覆盖 `ROOT_User` |

::: danger 密钥与隐私保护
1. 永远不要在代码、示例或日志中硬编码真实 Token、API Key、私钥或用户凭据。
2. 不要在群聊/私聊错误提示中回显环境变量或配置文件中的敏感字段。
3. 将真实配置保存在 `.env`、`config.json` 或 `secrets/` 中，并确保它们被 `.gitignore` 忽略。
:::
