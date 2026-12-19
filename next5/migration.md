# 从旧版迁移（NEXT 3 → NEXT 5）

从 **NEXT 3** 升到 **NEXT 5** 时，主要变化在这几块：

| 项目 | NEXT 3 | NEXT 5 |
| --- | --- | --- |
| 协议库 | 内置 `Hyper` | PyPI 包 `jianer-bot >= 0.93.0` |
| 依赖安装 | `pip install -r requirements.txt` | `pyproject.toml` + `uv.lock`（支持 `uv sync` 或 `pip install .`） |
| AI 功能 | 散在主程序和 `Tools/` 里 | 独立插件 `plugins/JianerAI/` |
| AI 接口协议 | 含 Claude / Anthropic | `OpenAI Chat Completions`、`OpenAI Responses`、`Google GenerateContent` |
| 长期记忆 | 无 / 旧版动态表 | 默认 `long_memory`（SQLite + FAISS + 图谱） |
| 舞萌 DX | 早期版本 | `v3.1.4`（自动下资源、水鱼/落雪 OAuth、带 AI 工具） |
| 插件写法 | 关键词 / 函数参数注入 | `PluginMetadata` + `Alconna` + `UniMessage` + 热重载 |

## 迁移步骤

### 1. 获取代码并创建环境

建议新建目录克隆 `dev` 分支，避免覆盖旧环境：

```bash
git clone --branch dev --single-branch https://github.com/SRInternet-Studio/Jianer_QQ_bot.git
cd Jianer_QQ_bot
uv sync --frozen --no-dev
```

### 2. 迁移配置

1. **`config.json`**：从最新的 `config.example.json` 复制并迁入旧的 `owner`、`protocol`、`connections`、`ROOT_User`、`reminder`、`bot_name`、`TTS`：
   - `owner` 和 `others.ROOT_User` 均需填写。
   - 协议配置按 [协议配置](/next5/protocols) 写在 `connections.<协议>` 下。
2. **AI 模型 `aiconfig/*.ai.json`**：参照 `aiconfig/example.ai.json` 迁移配置。原 Anthropic 协议需替换为 OpenAI 兼容或 Gemini 接口。
3. **Embedding 配置**：把 `aiconfig/embedding.json.example` 复制成 `aiconfig/embedding.json`，填上向量模型接口。
4. **管理员名单**：将旧的 `Super_User.ini` 和 `Manage_User.ini` 复制到新项目根目录。

### 3. 迁移人设

如果以前在 `prerequisites/` 下写过自己的人设，启动后用管理员账号在聊天里发：

```text
~人设 迁移
```

会将旧模板导入 `data/jianer_ai/profiles.json`。

### 4. 迁移记忆库（可选）

如果以前用过旧版 `jianer_memory.db`：

```bash
# 先用 --dry-run 预检表和数量
uv run python -m plugins.JianerAI.memorix.scripts.migrate_jianer_memory \
  jianer_memory.db --target-db jianer_ai.db --data-dir data/jianer_ai_memorix --dry-run

# 确认没问题再去掉 --dry-run
uv run python -m plugins.JianerAI.memorix.scripts.migrate_jianer_memory \
  jianer_memory.db --target-db jianer_ai.db --data-dir data/jianer_ai_memorix
```

### 5. 改写自己的旧插件

依赖旧 `Hyper` 模块或自动注入参数的插件，需要按新写法改一下（详细见 [开发者指南](/next5/dev/index)）：

1. 在插件顶层加 `__plugin_meta__ = PluginMetadata(name="jianerbot-plugin-...", ...)`。
2. 改用 `@Command(...)` 或事件订阅收消息，发消息用 `UniMessage` 或 `bot.plugin_support`。
3. `reminder`、管理员名单、`logger`、`config` 统一从 `bot.plugin_state` 拿，以前删掉的 `current_stage()`、`current_order()`、`websocket_url()` 不能再用了。
