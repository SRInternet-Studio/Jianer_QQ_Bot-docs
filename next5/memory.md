# 长期记忆与控制台

简儿默认用 **`long_memory`（Jianer Memory）** 来保存长期记忆。底层代码在 `plugins/JianerAI/memorix/`，改编自开源项目 A_Memorix（AGPL-3.0 协议）。

## 数据存在哪

- **记忆库**（默认 `data/jianer_ai_memorix/`）：
  - **SQLite**：存记忆段落、证据、分段事件（Episode）、人物画像和全文搜索索引。
  - **FAISS**：存向量索引，结合关键词和关系图一起搜。
- **聊天记录库**（默认 `jianer_ai.db`）：
  - 存每个群和私聊近 **90 天** 的原始聊天记录（每个会话一张表）、飞书/QQ 绑定关系以及待处理的后台记忆整理任务。

OneBot / Milky 里的 QQ 号统一写成 `qq:<id>`；飞书账号通过 `feishu_bindings.json` 关联。记忆按**个人 / 群聊**以及**当前人设**分开存，不会串群也不会串人设。

## 配置 Embedding（必填）

长期记忆用的向量模型和聊天模型分开配置，放在 `aiconfig/embedding.json`（从 `aiconfig/embedding.json.example` 复制）：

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
在默认的 `memory_backend: "long_memory"` 下，Embedding 接口必须可用。连接失败或向量维度不匹配时会直接报错，不会回退为关键词搜索。
:::

## `config.json -> others` 里的记忆选项

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `memory_backend` | `"long_memory"` | 记忆后端 |
| `memorix_data_dir` | `"data/jianer_ai_memorix"` | 记忆库目录 |
| `embedding_config_path` | `"aiconfig/embedding.json"` | Embedding 配置文件路径 |
| `memory_mode` | 同 `default_mode` | 负责整理记忆的模型代码 |
| `memory_episode_segmentation_model` | `"auto"` | 事件分段用的模型（`auto` 或指定模型代码） |
| `memory_enabled_default` / `memory_interval_seconds_default` | `true` / `21600`（6 小时） | 默认是否开启记忆、隔多久自动整理一次（秒） |
| `memory_scheduler_tick_seconds` / `memory_min_new_rows_to_generate` / `memory_topk` | `30` / `12` / `6` | 后台调度轮询间隔、触发提炼所需的最少新消息数、每次召回条数 |
| `memory_cleanup_keep_days` | `90` | 原始聊天记录保留天数（最少 1 天），不影响已提炼的长期记忆 |
| `memory_review_external_context_enabled` | `true` | 是否允许把最近最多 50 条 / 8000 字聊天交给 `memory_mode` 做回复后整理 |
| `memory_auto_inject` | `true` | 每轮 Agent 对话前是否自动带上相关记忆、近期聊天和 Episode |
| `memory_auto_inject_max_chars` | `16000` | 自动带入的记忆字数上限（1000~64000） |
| `memory_auto_inject_recent_chat` / `episodes` / `group` / `subagents` / `refresh_after_tool` | `true` | 分别开关近期聊天、Episode、群记忆、子代理状态带入和调完工具后刷新 |

## 常用命令和写入方式

- **命令**：`~简儿记忆 [帮助|状态|开启|关闭|间隔|立即生成|列表|删除|清空|恢复]`（例如 `~简儿记忆 间隔 6h`、`~简儿记忆 删除 <ID>`、`~简儿记忆 恢复 <ID>`）。已删除的条目会保留抑制记录，避免再次生成；清空后会记录时间水位，之前的旧消息不会重新提炼。
- **自动提炼**：每轮 AI 回复发送后，后台使用 `memory_mode` 异步提炼事实与关系，不阻塞当前回复；失败后会自动重试且不会重复写入。
- **工具调用**：要求 AI 记住或修正信息时，模型会直接调用 `list_my_memories` / `create_my_memory` / `update_my_memory` 或 `mem_add` / `mem_query` / `mem_list` / `mem_del`。

## 网页控制台（可选）

在 `config.json -> others` 里加上：

```json
{
  "jianer_ai_memory_console_enabled": true,
  "jianer_ai_memory_console_host": "0.0.0.0",
  "jianer_ai_memory_console_port": 8787
}
```

- 每次启动都会在终端打印一个**临时随机 Token**，不存到文件里，重启就失效。
- 浏览器打开 `http://<host>:8787` 填上 Token（调接口时放在 `X-Memory-Token` 请求头里），就能看记忆状态、搜记忆、看关系图、人物画像、Episode 和回收站。

## 维护脚本

脚本都在 `plugins/JianerAI/memorix/scripts/`，在项目根目录用 `uv run python` 跑：

| 命令 | 说明 |
| --- | --- |
| `uv run python plugins/JianerAI/memorix/scripts/runtime_self_check.py --json` | 检查 Embedding 和记忆库状态 |
| `uv run python -m plugins.JianerAI.memorix.scripts.migrate_jianer_memory jianer_memory.db --target-db jianer_ai.db --data-dir data/jianer_ai_memorix --dry-run` | 试跑旧版记忆库迁移（确认后去掉 `--dry-run`） |
| `uv run python plugins/JianerAI/memorix/scripts/audit_vector_consistency.py` | 检查向量索引与元数据一致性 |
| `uv run python plugins/JianerAI/memorix/scripts/rebuild_episodes.py` | 按来源重建 Episode |

若出现 SQLite 缺少 `FTS5` 扩展或切换模型后向量维度不一致，见 [常见问题与排障](/next5/troubleshooting#长期记忆与-embedding)。
