# 长期记忆与控制台

简儿 NEXT 5 默认使用 **`long_memory`（Jianer Memory）** 长期记忆运行时（位于 `plugins/JianerAI/memorix/`，基于开源项目 A_Memorix 适配，遵循 AGPL-3.0）。

## 存储与检索架构

- **Memorix 长期记忆内核**（默认目录 `data/jianer_ai_memorix/`）：
  - **SQLite**：存储段落元数据、证据、Episode 分段、人物画像快照及 FTS5/BM25 稀疏索引。
  - **FAISS**：存储段落与关系向量索引，与图谱关系（PageRank）做双路融合召回。
- **JianerAI 宿主账本**（默认 `jianer_ai.db`）：
  - 保存各群/私聊近 **90 天**客观聊天原文（单会话单表隔离）、身份绑定映射、`memorix_adapter` 逻辑 ID 映射与回复后记忆审查任务队列（`job_memory_reviews`）。

### 身份与作用域隔离

- OneBot / Milky 协议下的 QQ 号自动归一为 `qq:<id>`；飞书账号通过宿主 `feishu_bindings.json` + 持久 outbox 幂等合并。
- 长期记忆按 **`person`（个人）** 与 **`group`（群聊）** 作用域及当前 **人设（preset）** 隔离，回复前与后台审查均严格限定在当前会话上下文内，不会跨会话泄漏。

---

## Embedding 配置（必配）

长期记忆的 Embedding 与聊天模型独立配置，放在 `aiconfig/embedding.json`（从 `aiconfig/embedding.json.example` 复制）：

```json
{
  "FriendlyName": "JianerAI memory embedding",
  "Provider": "openai",
  "Model": "text-embedding-3-small",
  "ApiKey": "your-api-key",
  "BaseUrl": "https://api.openai.com/v1",
  "Dimension": 1536,
  "BatchSize": 32,
  "MaxConcurrent": 4,
  "TimeoutSeconds": 30,
  "MaxRetries": 3,
  "CacheEnabled": true,
  "FallbackEnabled": false,
  "BackfillEnabled": true
}
```

::: warning 注意
在默认 `memory_backend: "long_memory"` 下，Embedding 接口必须可用；连接失败或维度不一致会直接报告运行时错误，不会静默降级为关键词检索。
:::

---

## `config.json -> others` 记忆配置项

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `memory_backend` | `"long_memory"` | 记忆后端 |
| `memorix_data_dir` | `"data/jianer_ai_memorix"` | 向量库与 Memorix 元数据目录 |
| `embedding_config_path` | `"aiconfig/embedding.json"` | Embedding 配置文件路径 |
| `memory_mode` | — | 记忆提炼与回复后审查使用的模型代码 |
| `memory_episode_segmentation_model` | `"auto"` | Episode 分段模型（`auto` 或指定模型代码） |
| `memory_cleanup_keep_days` | `90` | 原始聊天记录保留天数（最少 1 天），不影响长期记忆 |
| `memory_review_external_context_enabled` | `true` | 是否允许把近期最多 50 条 / 8000 字聊天发给 `memory_mode` 做回复后审查 |
| `memory_auto_inject` | `true` | 每轮 Agent 对话前是否自动注入相关记忆、近期聊天与 Episode |
| `memory_auto_inject_max_chars` | `16000` | 自动注入记忆字符预算 |
| `memory_auto_inject_recent_chat` / `episodes` / `group` / `subagents` | `true` | 分项开关近期聊天、Episode、群记忆与 Sub-Agent 记忆快照注入 |

---

## 日常命令与自动写入

- **对话命令**：`~简儿记忆 [帮助|状态|开启|关闭|间隔|立即生成|列表|删除|清空|恢复]`。
- **回复后异步审查**：每轮 AI 回复成功发送后，由 `memory_mode` 在后台异步提炼长期事实与关系三元组，不增加当前轮回复延迟；任务幂等且支持失败指数退避重试。
- **显式记忆工具**：当用户明确要求“记住”或纠正记忆时，模型可直接调用 `list_my_memories` / `create_my_memory` / `update_my_memory`。

---

## Web 记忆控制台（可选）

在 `config.json -> others` 中开启局域网控制台：

```json
{
  "jianer_ai_memory_console_enabled": true,
  "jianer_ai_memory_console_host": "0.0.0.0",
  "jianer_ai_memory_console_port": 8787
}
```

- 每次启动机器人时会在控制台打印一个**临时随机 Token**（不写入配置或数据库，重启即失效）。
- 浏览器访问 `http://<host>:8787` 后输入该 Token（API 请求携带 `X-Memory-Token` 请求头），即可查看内核状态、语义检索、图谱、画像、Episode、回收站与维护任务。

---

## 维护与迁移脚本

脚本位于 `plugins/JianerAI/memorix/scripts/`，在仓库根目录使用 `uv run python` 运行：

| 命令 | 说明 |
| --- | --- |
| `uv run python plugins/JianerAI/memorix/scripts/runtime_self_check.py --json` | 检查 Embedding 与存储运行时状态 |
| `uv run python -m plugins.JianerAI.memorix.scripts.migrate_jianer_memory jianer_memory.db --target-db jianer_ai.db --data-dir data/jianer_ai_memorix --dry-run` | 预检旧版简儿动态表记忆迁移（确认后去掉 `--dry-run`） |
| `uv run python plugins/JianerAI/memorix/scripts/audit_vector_consistency.py` | 审计向量索引与元数据一致性 |
| `uv run python plugins/JianerAI/memorix/scripts/rebuild_episodes.py` | 按来源重建 Episode |

若部署环境的 SQLite 未编译 `FTS5` 扩展，或调整 Embedding 模型后出现向量维度不一致，可参考[常见问题与排障](/next5/troubleshooting#长期记忆与-embedding)。
