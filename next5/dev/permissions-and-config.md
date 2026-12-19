# 权限与配置

## 三级权限组

权限由 `bot/auth_store.py` 和 `main.py` 里的 `build_auth_groups()` 维护：

1. **`ROOT_User`**：写在 `config.json -> others.ROOT_User`（只读，不会写进 `.ini` 文件），权限最高。
2. **`Super_User`**：存在根目录 `Super_User.ini`，一行一个 ID。
3. **`Manage_User`**：存在根目录 `Manage_User.ini`，一行一个 ID。

每次来事件时都会重新算出当前名单：
- `admins`（`support.is_admin(event)`）：`Super_User + ROOT_User + Manage_User`
- `supers`（`support.is_super(event)`）：`Super_User + ROOT_User`
- 使用飞书协议时，若用户绑定的 QQ 号在管理员名单中，对应的飞书 `open_id` 会自动加入运行时权限集合。

### 在插件中校验权限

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

    # 这里放管理员操作
    ...
    return True
```

其他常用函数：
- `support.is_super(event)`：是不是 `Super_User` 或 `ROOT_User`
- `support.root_user()`：返回第一个 `ROOT_User` ID（没有就返回 `None`）
- `support.admin_ids()` / `support.super_ids()`：返回 ID 集合（`set[str]`）
- `bot.auth_store.read_user_groups()` / `write_user_groups(s, m, root_users=...)`：读写两个 `.ini` 文件（写入时会自动去重并剔除 `ROOT_User`）

## 读取配置

### 1. 读 `config.json`

```python
from bot import plugin_state
from bot import plugin_support as support

config = plugin_state.get_config()
protocol = str(getattr(config, "protocol", "")).lower()

others = support.config_others()
custom_value = others.get("my_plugin_option", "default")
```

### 2. 读 `.env`

```python
import os
from dotenv import load_dotenv

load_dotenv()
api_key = os.getenv("MY_PLUGIN_API_KEY", "").strip()
```

### 3. 插件自己的配置文件

配置项较多时可单独放在 `data/<plugin_name>/config.json`（或 `aiconfig/` 这类目录），仓库中只提交 `.example` 模板。

## 数据目录

| 路径 | 用途 | 说明 |
| --- | --- | --- |
| `data/` | 插件业务数据（如 `data/jianer_ai/`、`data/maimaidx/`） | 按插件创建子目录；JSON 文件建议先写临时文件再替换，结构化数据可使用 SQLite |
| `temps/` | 临时图片、音频文件 | 使用完毕后及时清理 |
| `secrets/` | 私钥、证书 | 不要提交到 Git |
| `Super_User.ini` / `Manage_User.ini` | 管理员名单 | 通过 `bot.auth_store` 读写 |

::: danger 密钥管理
不要把真实 Token、API Key、私钥写进代码、文档或日志，也不要在群聊报错中回显敏感配置。真实凭据放在 `.env`、`config.json` 或 `secrets/` 中，并确认已被 `.gitignore` 忽略。
:::
