# 测试与调试

## 测试目录和命令

项目里有两套测试：

- `tests/`：主程序逻辑（`plugin_state`、消息处理、协议路由、权限读写）和内置插件（`Wordle`、`MaimaiDX`、`LikePlugin` 等）。
- `plugins/JianerAI/tests/`：JianerAI、工具注册表、Skills、MCP、Sub-Agent 和长期记忆。

运行命令：

```bash
# 运行全部测试
uv run pytest

# 只跑某个文件
uv run pytest tests/test_plugin_state.py

# 只跑 JianerAI 的测试
uv run pytest plugins/JianerAI/tests/
```

## 常用测试写法

### `conftest.py` 预先加载配置

`jianer.events` 和 `jianer.hyperogger` 导入时会读 `BotConfig.get("jianer-bot")`，所以 `tests/conftest.py` 和 `plugins/JianerAI/tests/conftest.py` 会先载入配置（有 `config.json` 用它，没有就用 `config.example.json`）：

```python
from pathlib import Path
from cfgr.manager import Serializers
from jianer import configurator

_ROOT = Path(__file__).resolve().parents[1]
_CONFIG = _ROOT / "config.json"
if not _CONFIG.is_file():
    _CONFIG = _ROOT / "config.example.json"

configurator.BotConfig.load_from(str(_CONFIG), Serializers.JSON, "jianer-bot")
```

### 在临时目录里测插件

参考 `tests/test_plugin_state.py`，用 `tmp_path` + `monkeypatch.chdir(tmp_path)` 创建临时插件，并用 `SimpleNamespace` 构造 `event` 和 `actions`：

```python
import asyncio
import logging
from types import SimpleNamespace
from bot import plugin_state


def test_my_plugin(tmp_path, monkeypatch):
    plugins_dir = tmp_path / "plugins"
    plugins_dir.mkdir()
    (plugins_dir / "demo.py").write_text(
        '''
from jianer.plugins import PluginMetadata

__plugin_meta__ = PluginMetadata(name="jianerbot-plugin-demo")

async def on_message(event, actions):
    if getattr(event, "msg_str", "") == "~ping":
        actions.replied = True
        return True
    return False
''',
        encoding="utf-8",
    )

    monkeypatch.chdir(tmp_path)
    plugin_state.configure(
        config=SimpleNamespace(protocol="milky", others={}),
        logger=logging.getLogger("test"),
        reminder="~",
        bot_name="Jianer",
        bot_name_en="Jianer",
        one_slogan="",
        confused_word="{bot_name} cannot do that",
        root_users=["1"],
        cooldowns={},
        cooldowns1={},
    )

    result = plugin_state.reload_plugins()
    assert result.failed == []
    assert "jianerbot-plugin-demo" in result.loaded

    event = SimpleNamespace(user_id="100", group_id="200", msg_str="~ping")
    actions = SimpleNamespace(replied=False)
    handled = asyncio.run(plugin_state.dispatch_normal(event, actions))
    assert handled is True
    assert actions.replied is True
```

## 看日志和排查

- **开详细日志**：把 `config.json` 顶层的 `"log_level"` 改成 `"DEBUG"`（或 `"TRACE"`），就能看到原始事件和插件加载细节。
- **使用宿主日志器**：在插件中用 `logger = plugin_state.get_logger()` 输出日志，不要用 `print`。
- **查看插件状态**：群聊发送 `~插件视角` 查看已加载与已禁用的插件；代码中可调用 `plugin_state.failed_plugins()` 与 `plugin_state.plugin_warnings()` 获取失败详情。

## 容易踩的坑

1. **`shutdown` 少写参数**：`shutdown` 调用时会传 `(client, manager)` 两个参数，写成无参的 `async def shutdown():` 会直接报 `TypeError`。
2. **缺少 `alconna` 依赖声明**：使用 `@Command(...)` 时应在 `PluginMetadata` 中声明 `requires={"jianerbot-plugin-alconna"}`，确保加载顺序正确。
3. **在 `async def` 里调了同步 `reload_plugins()`**：存在运行中的事件循环时会抛出 `RuntimeError`，异步函数中应改用 `await plugin_state.reload_plugins_async()`。
4. **没判断协议能力**：飞书上直接调 `actions.custom.get_group_list()` 或群管接口会报错，应先用 `support.supports_group_list(actions)` / `support.supports_group_admin(actions)` 判断。
5. **阻塞事件循环**：不要在 `async` 函数中执行耗时的同步请求或大文件读写，应改用 `httpx.AsyncClient`、`aiofiles` 或 `asyncio.to_thread(...)`。

## 提交 PR 前检查

- [ ] 插件名符合 `jianerbot-plugin-{name}`，并写了 `PluginMetadata`。
- [ ] 改了逻辑就补个测试，`uv run pytest` 全过。
- [ ] 涉及群管或 QQ 专属接口的地方，飞书下不会报错。
- [ ] 没有把 `config.json`、`.env`、`secrets/` 或真实 Key/私钥提交进来。
- [ ] 新增命令时，在 `PluginMetadata.usage` 里用 `{reminder}` 写上用法。
