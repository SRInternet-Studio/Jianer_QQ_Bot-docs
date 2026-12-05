# 从旧版迁移（NEXT 3 → NEXT 5）

本文帮助维护者把现有的 **NEXT 3** 部署、人设、记忆数据和自定义插件平稳迁移到 **NEXT 5**。

## 核心架构差异对照

| 项目 | NEXT 3 | NEXT 5 |
| --- | --- | --- |
| 协议框架 | 内置 `Hyper` | PyPI 包 `jianer-bot >= 0.93.0`（JianerCore） |
| 依赖管理 | `pip install -r requirements.txt` | `pyproject.toml` + `uv.lock`（`uv sync`） |
| AI 运行时 | 宿主内置脚本 + `Tools/` | 目录插件 `plugins/JianerAI/`（HypeR 管线 + 工具注册表） |
| AI 协议 | 含 Claude / Anthropic | `OpenAI Chat Completions`、`OpenAI Responses`、`Google GenerateContent` |
| 长期记忆 | 无 / 早期动态表 | 默认 `long_memory`（Memorix：SQLite + FAISS + 图谱） |
| 舞萌 DX | 早期移植 / 可选 | 移植 `v3.1.4`（自动下载资源 + 水鱼/落雪 OAuth + Agent 工具） |
| 插件体系 | 关键词/反射注入 | `PluginMetadata` + `Alconna` + `UniMessage` + 原子重载 |

---

## 迁移步骤

### 1. 环境与代码

建议新建目录拉取 `dev` 分支并使用 `uv` 创建全新虚拟环境，不要直接覆盖旧环境：

```bash
git clone --branch dev --single-branch https://github.com/SRInternet-Studio/Jianer_QQ_bot.git
cd Jianer_QQ_bot
uv sync --frozen --no-dev
```

### 2. 迁移配置文件

1. **主配置 `config.json`**：以仓库最新的 `config.example.json` 为模板，把旧的 `owner`、`protocol`、`connections`、`ROOT_User`、`reminder`、`bot_name`、`TTS` 迁入。注意：
   - 请确保 `owner` 和 `others.ROOT_User` 均不为空。
   - 协议如选 `Milky` / `OneBot` / `Feishu`，按[协议配置](/next5/protocols)填写 `connections`。
2. **AI 模型配置 `aiconfig/*.ai.json`**：
   - 将旧密钥迁移到新目录，参考 `aiconfig/example.ai.json` 检查 `ResponseType`（若原用了 Anthropic 协议，需切换为 OpenAI 兼容或 Gemini 接口）。
3. **Embedding 配置**：
   - 复制 `aiconfig/embedding.json.example` 为 `aiconfig/embedding.json` 并填好向量接口。
4. **权限名单**：
   - 直接复制旧的 `Super_User.ini` 和 `Manage_User.ini` 到新项目根目录。

### 3. 迁移人设模板

如果你保留了旧 `prerequisites/` 下的自定义人设，可在机器人启动后由管理员在聊天中执行：

```text
~人设 迁移
```

这会把原始模板批量导入到 `data/jianer_ai/profiles.json`。

### 4. 迁移历史记忆数据（可选）

- **旧动态表 `jianer_memory.db` 迁往 Memorix**：
  ```bash
  # 先预检表和计数
  uv run python -m plugins.JianerAI.memorix.scripts.migrate_jianer_memory \
    jianer_memory.db --target-db jianer_ai.db --data-dir data/jianer_ai_memorix --dry-run

  # 确认无误后去掉 --dry-run 执行
  uv run python -m plugins.JianerAI.memorix.scripts.migrate_jianer_memory \
    jianer_memory.db --target-db jianer_ai.db --data-dir data/jianer_ai_memorix
  ```
- **SQLite v4 数据库升级到 v5**：v5 不在普通启动时静默改库，如需迁移请停机后显式调用 `JianerMemoryStore(..., initialize=False).migrate_to_v5()`（内部会自动备份并校验）。

### 5. 升级自研旧插件

旧版依赖 `Hyper` 模块或宿主参数注入的插件需按以下三点改写（详见[插件开发指南](/next5/plugin-dev)）：

1. 定义 `__plugin_meta__ = PluginMetadata(name="jianerbot-plugin-...", ...)`。
2. 改用 `@Command(...)`（Alconna）或 `setup(client, manager)` 订阅事件，发送消息使用 `UniMessage` 或 `bot.plugin_support`。
3. 所有上下文（`reminder`、权限名单、`logger`、`config`）统一从 `bot.plugin_state` 读取，不再引用已删除的 `current_stage()`、`current_order()`、`websocket_url()`。
