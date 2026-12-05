# 常见问题与排障

本文汇总简儿 NEXT 5 在启动、协议连接、AI 对话、长期记忆与舞萌插件中的常见问题。

## 启动与配置

### 启动报 `IndexError: list index out of range`
- 检查 `config.json -> owner`。`config.example.json` 默认是空数组 `[]`，但部分宿主逻辑会读取 `owner[0]`，请至少填入一个维护者 ID。

### 找不到 `config.json` 或提示文件缺失
- 确认你是从 `config.example.json` 复制并保留在项目根目录（与 `main.py` 同级），并通过 `uv run --frozen --no-dev python main.py` 启动。

### 依赖报错或版本不兼容
- 不要用系统全局 `pip install -r requirements.txt` 安装依赖，统一使用 `uv sync --frozen --no-dev`。
- 确认 Python 版本为 **3.11 或 3.12**（`python --version` / `.venv` 内解释器版本）。

---

## 协议连接

### 协议连接被拒绝（`ConnectionRefusedError`）
1. 确认协议实现端（LLBot / NapCatQQ）已登录 QQ 且对应 API 服务已启动。
2. 核对 `config.json` 中 `protocol` 与 `connections.<协议>` 的 `host`、`port` 是否和协议端一致。
3. Milky 需确认 `/event` WebSocket 可连通；OneBot 11 需确认协议端开启的是**正向 WebSocket（Server）**。

### Milky 返回 `401` / `403`
- 核对 `connections.Milky.auth` 与协议端的 Bearer Token 是否完全一致。一方留空另一方启用 Token 也会鉴权失败。

### 飞书账号无法收到群消息
- 确认飞书开放平台应用已发布、已订阅接收消息事件、启用**长连接**模式，且群聊中需要 `@机器人` 才会触发。

---

## AI 模型与媒体处理

### 收到消息但 AI 不回复
1. 群聊默认要求配置白名单（`~Agent 开启`）或明确 `@机器人`。
2. 检查目标群是否在 `config.json -> black_list`。
3. 检查 `default_mode` / `agent_api_profile` 对应的 `aiconfig/<代码>.ai.json` 文件名、JSON 语法、`ResponseType`、`BaseUrl` 与 `ApiKey`（可用 `python -m json.tool aiconfig/<代码>.ai.json` 校验）。
4. 若开启了 `content_moderation_enabled`，检查审核模型 `content_moderation_model` 是否可用——审核故障会按 **fail closed** 拦截整轮。

### 自定义中转站忽略系统人设
- 在对应的 `aiconfig/*.ai.json` 中显式设置 `"SystemPromptMode": "user"`（默认 `auto` 会自动判断，部分特殊中转站仍需手动指定）。

### Gemini 返回空回复
- 检查 `MaxTokens` 是否过小而高思考预算耗尽了输出额度，可在 `aiconfig/*.ai.json` 中将 `ThinkingLevel` 设为 `"medium"` 或 `"low"`。

### 语音、视频或制图异常
- **语音/视频报错**：确认系统 `PATH` 中存在 `ffmpeg` 与 `ffprobe`（Linux `systemd` 需确保服务环境能找到它们）。
- **Playwright 提示缺少浏览器**：使用运行机器人的同一个系统账号执行：
  ```bash
  uv run --frozen --no-dev python -m playwright install chromium
  ```
- **Linux 图片中文显示方块**：安装 `fonts-noto-cjk` 后重启机器人。

---

## 长期记忆与 Embedding

### 启动或对话提示 Embedding 不可用
- 检查 `aiconfig/embedding.json` 是否已从 `embedding.json.example` 复制并填写有效的 `ApiKey`、`BaseUrl` 与 `Model`。默认 `long_memory` 模式不会静默降级。

### 向量维度不一致
- 更换 Embedding 模型或调整 `Dimension` 后若报维度冲突，先运行自检：
  ```bash
  uv run python plugins/JianerAI/memorix/scripts/runtime_self_check.py --json
  ```
  然后按需重建向量或改回原模型维度。

### 环境 SQLite 不支持 FTS5
- 可在对应记忆配置中关闭稀疏检索（`[retrieval.sparse]` `enabled = false`）。

### 记忆控制台提示 Token 无效
- `jianer_ai_memory_console_enabled: true` 每次启动都会在终端打印**新的临时 Token**，不会持久化；每次重启后请从最新启动日志重新复制。

---

## 舞萌 DX 与数据库

### 提示静态资源不完整或出图失败
- 检查 `.env -> MAIMAIDX_PATH` 目录是否完整包含 `font/`、`mai/pic/`、`mai/cover/0.png`、`mai/shougou/` 与 `mai/plate_version/`。首次启动自动下载需要一定时间，下载未完成时出图会提示资源准备中。

### Windows 下落雪绑定数据无法解密
- 落雪 Token 使用 Windows DPAPI 与运行账号绑定。请保持前台验收与计划任务使用同一系统账号。

### SQLite `database is locked` 或 `Permission denied`
- 确保同一份数据库与 `data/` 目录只运行**一个**机器人主进程。
- Linux 下确保项目目录、`.db*` 与 `data/` 全部归同一个服务账号所有，不要混用 `root` 与普通账号启动。
