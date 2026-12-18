# 测试与调试

本页介绍简儿 NEXT 5 的 `pytest` 测试结构、常用测试夹具模式、日志调试技巧、常见开发陷阱以及提交 PR 前的检查清单。

## 测试目录与运行命令

仓库包含两套测试目录：

- `tests/`：宿主核心流程（`plugin_state`、消息派发、协议路由、权限存储）及内置插件（`Wordle`、`MaimaiDX`、`LikePlugin` 等）的测试。
- `plugins/JianerAI/tests/`：JianerAI Agent 运行时、工具注册表、Skills、MCP、Sub-Agent 与记忆内核测试。

运行方式：

```bash
# 运行全部测试
uv run pytest

# 仅运行宿主插件状态测试
uv run pytest tests/test_plugin_state.py

# 仅运行 JianerAI 测试
uv run pytest plugins/JianerAI/tests/
```

## `conftest.py` 与测试编写模式

### 配置预加载（`conftest.py`）

`jianer.events` 与 `jianer.hyperogger` 在导入时会读取 `BotConfig.get("jianer-bot")`。因此 `tests/conftest.py` 与 `plugins/JianerAI/tests/conftest.py` 会在测试导入任何框架模块前执行配置加载（优先 `config.json`，不存在时回退到 `config.example.json`）：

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

### 临时插件加载与派发测试

参考 `tests/test_plugin_state.py`，可以用 `tmp_path` + `monkeypatch.chdir(tmp_path)` 隔离测试临时插件，并用 `SimpleNamespace` 构造伪造的 `event` 与 `actions`：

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

## 日志与在线调试

- **日志级别**：在 `config.json` 顶层设置 `"log_level": "DEBUG"`（或 `"TRACE"`）可查看事件原始数据与插件加载细节。
- **使用宿主日志器**：插件内通过 `logger = plugin_state.get_logger()` 输出日志，避免直接 `print`。
- **在线排查状态**：群聊发送 `~插件视角` 检查插件是否成功加载或被 `d_` 禁用；调用 `plugin_state.failed_plugins()` 与 `plugin_state.plugin_warnings()` 可获取精确失败原因。

## 常见开发陷阱

1. **`shutdown` 参数不匹配**：`PluginManager.shutdown()` 会以 `shutdown_hook(client, manager)` 调用关闭钩子，因此必须定义为 `async def shutdown(client, manager):`（或同步双参函数），无参 `async def shutdown():` 会触发 `TypeError`。
2. **忘记声明 `alconna` 依赖**：使用 `@Command(...)` 时必须在 `PluginMetadata` 中设置 `requires={"jianerbot-plugin-alconna"}`，否则加载顺序不确定。
3. **在异步函数内调用同步 `reload_plugins()`**：`plugin_state.reload_plugins()` 在检测到运行中事件循环时会抛出 `RuntimeError`；异步上下文必须使用 `await plugin_state.reload_plugins_async()`。
4. **未做协议能力判断**：在飞书协议下直接调用 `actions.custom.get_group_list()` 或群管 API 会失败，应先通过 `support.supports_group_list(actions)` / `support.supports_group_admin(actions)` 判断。
5. **阻塞事件循环**：插件钩子运行在主 `asyncio` 事件循环中，耗时同步网络请求或文件读写应使用 `httpx.AsyncClient`、`aiofiles` 或 `asyncio.to_thread(...)`。

## 提交 PR 前检查清单

- [ ] 新增或修改的插件使用正确的 `jianerbot-plugin-{name}` 命名与 `PluginMetadata`。
- [ ] 已为关键逻辑补充单元测试，且 `uv run pytest` 全量通过。
- [ ] 跨协议逻辑已在 Milky / OneBot 11 / 飞书能力边界下做过防护。
- [ ] 未提交 `config.json`、`.env`、`secrets/` 或任何真实 Token / 私钥。
- [ ] 如新增用户可见命令，已在 `PluginMetadata.usage` 中使用 `{reminder}` 占位符补充说明。
