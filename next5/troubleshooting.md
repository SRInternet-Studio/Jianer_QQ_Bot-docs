# 常见问题与排障

## 启动与安装

### 启动报 `IndexError: list index out of range`
`config.json` 的 `owner` 模板默认是 `[]`，部分逻辑会读取 `owner[0]`，请至少填写一个 ID。

### 提示找不到 `config.json`
确认已从 `config.example.json` 复制出 `config.json`，放在项目根目录（与 `main.py` 同级），并在项目根目录启动。

### 依赖报错或 Python 版本不对
- 使用 `uv sync --frozen --no-dev`，或在虚拟环境中执行 `pip install .`。
- Python 必须是 3.11 或 3.12，不支持 3.10 及以下以及 3.13 及以上。

## 协议连接

### `ConnectionRefusedError`
1. 确认协议端已启动并监听对应端口。
2. 核对 `config.json` 中 `protocol` 与 `connections.<协议>` 的 `host`、`port`。
3. Milky 需要 `/event` WebSocket 可访问；OneBot 11 需要协议端开启的是正向 WebSocket。

### Milky 返回 `401` / `403`
`connections.Milky.auth` 必须与协议端的 Token 完全一致，一端留空另一端启用 Token 也会鉴权失败。

### 飞书收不到群消息
确认 `app_id`、`app_secret` 正确，`event_mode` 为 `long_connection`，并且群聊中需要 `@机器人` 才会触发。

## AI 对话与媒体

### AI 不回复
1. 群聊需要在白名单中（`~Agent 开启`），或直接 `@机器人`。
2. 检查该群是否在 `config.json` 的 `black_list` 中。
3. 检查 `default_mode` / `agent_api_profile` 对应的 `aiconfig/<名称>.ai.json` 的文件名、JSON 语法、`ResponseType`、`BaseUrl` 与 `ApiKey`。可用下面的命令检查 JSON 语法：
   ```bash
   uv run --frozen --no-dev python -m json.tool aiconfig/<名称>.ai.json
   ```
4. 开启了 `content_moderation_enabled` 时，确认 `content_moderation_model` 对应的审核模型可用，审核失败会拦截整轮回复。

### 第三方中转站忽略人设
在对应的 `aiconfig/*.ai.json` 中设置 `"SystemPromptMode": "user"`。默认的 `auto` 可能识别不准。

### Gemini 返回空内容
通常是 `MaxTokens` 过小，思考阶段耗尽了输出额度。调大 `MaxTokens`，或调低 `ThinkingLevel`（`"medium"` / `"low"`）。

### 语音、视频或图片异常
- **语音/视频报错**：确认 `ffmpeg` 和 `ffprobe` 在 `PATH` 中。使用 `systemd` 运行时，服务环境也要能找到它们。
- **Playwright 提示缺少浏览器**：用运行机器人的同一个系统账号执行：
  ```bash
  uv run --frozen --no-dev python -m playwright install chromium
  ```
- **Linux 下图片中文显示为方块**：安装中文字体（如 `fonts-noto-cjk`）后重启。

## 长期记忆与 Embedding

### 提示 Embedding 不可用
确认 `aiconfig/embedding.json` 已由 `embedding.json.example` 复制得到，并正确填写了 `ApiKey`、`BaseUrl` 和 `Model`。默认的 `long_memory` 后端在 Embedding 不可用时会直接报错。

### 向量维度不一致
更换 Embedding 模型或修改 `Dimension` 后报维度冲突时，先运行自检：

```bash
uv run python plugins/JianerAI/memorix/scripts/runtime_self_check.py --json
```

然后重建向量，或改回原来的模型和维度。

### 记忆控制台提示 Token 无效
控制台 Token 每次启动随机生成，只输出到终端，不会保存。重启后需要重新从启动日志复制。

## 舞萌 DX 与数据库

### 静态资源不完整或无法出图
检查 `MAIMAIDX_PATH` 目录下是否有 `font/`、`mai/pic/`、`mai/cover/0.png`、`mai/shougou/` 和 `mai/plate_version/`。首次启动的自动下载需要一定时间，下载完成前出图命令会提示资源准备中。

### Windows 下落雪令牌解密失败
令牌与创建时的 Windows 账号绑定。前台测试和计划任务需使用同一个系统账号。

### SQLite 报 `database is locked` 或 `Permission denied`
- 同一份数据库和 `data/` 目录只能有一个简儿进程在运行。
- Linux 下项目目录、`.db*` 与 `data/` 需属于同一个运行账号，避免混用 `root` 与普通账号。
