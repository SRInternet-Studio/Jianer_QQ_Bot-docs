# Linux（Debian 系发行版）部署

本篇面向 **Debian / Ubuntu** 及其衍生发行版，涵盖从环境准备、获取代码、配置到 `systemd` 常驻运行的完整部署流程。

::: danger 分支说明
这里是简儿的 **Canary（`dev`）分支**，**仍在开发中**。请不要直接投入生产环境使用，出现任何问题我们均不负任何责任。
:::

## 1. 准备运行环境

简儿 NEXT 5 要求 **Python >= 3.11 且 < 3.13**（推荐 Python 3.12），使用 **[uv](https://docs.astral.sh/uv/)** 管理虚拟环境与依赖。

安装基础系统包（含音视频所需的 `ffmpeg` 与中文字体 `fonts-noto-cjk`）并安装 `uv` 与 Python 3.12：

```bash
sudo apt update
sudo apt install -y git curl ffmpeg fonts-noto-cjk

curl -LsSf https://astral.sh/uv/install.sh | sh
source "$HOME/.local/bin/env"
uv --version
uv python install 3.12
```

## 2. 获取代码

建议将项目放在 `/opt/jianer/Jianer_QQ_bot` 或当前用户的独立工作目录：

```bash
git clone --branch dev --single-branch https://github.com/SRInternet-Studio/Jianer_QQ_bot.git
cd Jianer_QQ_bot
```

> 如果后续使用专门的低权限用户（如 `jianer`）通过 `systemd` 运行，建议直接以该用户或将目录所有权交给该用户后再同步虚拟环境，避免 Playwright 浏览器路径不一致。

## 3. 安装依赖与 Chromium

### 方式 A：使用 `uv`（推荐，按 `uv.lock` 锁定版本）

在项目根目录执行：

```bash
uv sync --frozen --no-dev
```

如果访问 PyPI 较慢，可临时指定国内镜像：

```bash
UV_DEFAULT_INDEX=https://pypi.tuna.tsinghua.edu.cn/simple uv sync --frozen --no-dev
```

### 方式 B：使用 `pip install .`

如果系统已有 **Python 3.11 或 3.12** 且不想使用 `uv`，可在项目根目录创建虚拟环境并通过 `pip install .` 安装 `pyproject.toml` 中的依赖（需先安装 `python3-venv`）：

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -U pip
pip install .
```

如需使用国内镜像，可执行 `pip install -i https://pypi.tuna.tsinghua.edu.cn/simple .`。使用 `pip` 方式时，下文中的 `uv run --frozen --no-dev python ...` 可直接替换为 `.venv/bin/python ...`。

### 安装 Chromium（网页工具与制图必需）

如需使用 JianerAI 的受控浏览器、HTML 信息卡制图或 `MaimaiDX` 舞萌出图功能，安装 Playwright Chromium 及其系统运行库：

```bash
uv run --frozen --no-dev python -m playwright install chromium
sudo .venv/bin/python -m playwright install-deps chromium
```

## 4. 复制并填写配置文件

复制示例模板：

```bash
cp config.example.json config.json
cp .env.example .env
cp aiconfig/embedding.json.example aiconfig/embedding.json
cp aiconfig/example.ai.json aiconfig/grok.ai.json
```

依次核对以下配置：

1. **`config.json`**：
   - `owner`：填入你的账号 ID（例如 `[123456789]`）。
   - `protocol` 与 `connections.<协议>`：一次启用一个协议（`Milky`、`OneBot` 或 `Feishu`），字段详见 [协议配置](/next5/protocols)。
   - `others.ROOT_User`：填入至少一个根管理员 ID（例如 `["123456789"]`），详见 [用户组与权限](/next5/user-groups)。
   - `others.default_mode` 与 `others.agent_api_profile`：保持与 `aiconfig/<代码>.ai.json` 文件名一致（模板默认均为 `"grok"`）。
   - 内容审核（可选）：模板默认启用 `content_moderation_enabled: true` 且 `content_moderation_model` 为 `"deepseek"`；暂不配置审核模型时，可先将 `content_moderation_enabled` 设为 `false`，或新增 `aiconfig/deepseek.ai.json`。
2. **`aiconfig/grok.ai.json`**：填写 `Model`、`ResponseType`（支持 `OpenAI Chat Completions`、`OpenAI Responses`、`Google GenerateContent`）、`BaseUrl` 与 `ApiKey`。详见 [JianerAI 对话与模型](/next5/jianer-ai)。
3. **`aiconfig/embedding.json`**：填写可用的 Embedding 接口与 `ApiKey`。默认 `memory_backend: "long_memory"` 依赖有效的 Embedding 服务，详见 [长期记忆系统](/next5/memory)。
4. **`.env`（可选）**：按 `.env.example` 注释按需填写联网搜索、以图搜文、和风天气或舞萌 DX 查分器密钥，舞萌配置见 [舞萌 DX](/next5/maimaidx)。

::: warning 官方账号与名称规范
自行部署时请勿使用与官方简儿机器人相同的个人信息：不要使用 `简儿`、`简儿机器人`、`简 • 以莉贝芬`、`是简儿吖` 等昵称，也不要使用官方头像或本项目图标作为机器人头像。

官方简儿机器人 QQ 号：`2399451783`。
:::

## 5. 启动与验证

简儿不包含协议端实现。启动前请先自行准备并运行对应的 Milky、OneBot 11（正向 WebSocket）或飞书接入端点，确保与 `config.json` 配置一致。

在项目根目录执行前台启动：

```bash
uv run --frozen --no-dev python main.py
```

首次启动且启用 `MaimaiDX` 时，后台会自动下载舞萌静态资源。观察终端日志与聊天端回复，确认：

1. 日志输出 JianerCore（`jianer-bot >= 0.93.0`）启动信息，插件加载无 `failed`。
2. 所选协议连接成功，无持续 `ConnectionRefusedError`。
3. 在私聊或测试群发送 `~帮助`，机器人正常回复；已配置 AI 模型时，在群内 `@机器人 你好` 或私聊可正常对话。
4. 在终端按 `Ctrl + C` 确认能够优雅退出。

## 6. 后台常驻、备份与更新

### 使用 `systemd` 常驻（推荐）

建议为机器人创建低权限专用账号 `jianer`（假设项目位于 `/opt/jianer/Jianer_QQ_bot`）：

```bash
sudo useradd --system --create-home --shell /usr/sbin/nologin jianer || true
sudo chown -R jianer:jianer /opt/jianer/Jianer_QQ_bot
sudo -u jianer /opt/jianer/Jianer_QQ_bot/.venv/bin/python -m playwright install chromium
```

新建 `/etc/systemd/system/jianer-bot.service`：

```ini
[Unit]
Description=Jianer NEXT 5 Bot
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
User=jianer
Group=jianer
WorkingDirectory=/opt/jianer/Jianer_QQ_bot
Environment=PYTHONUNBUFFERED=1
Environment=PYTHONDONTWRITEBYTECODE=1
Environment=TZ=Asia/Shanghai
EnvironmentFile=-/opt/jianer/Jianer_QQ_bot/.env
ExecStart=/opt/jianer/Jianer_QQ_bot/.venv/bin/python /opt/jianer/Jianer_QQ_bot/main.py
Restart=on-failure
RestartSec=5
KillSignal=SIGINT
TimeoutStopSec=90
UMask=0077
NoNewPrivileges=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

加载并启动服务：

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now jianer-bot
sudo journalctl -u jianer-bot -f
```

> `KillSignal=SIGINT` 会触发主程序的优雅关闭流程，确保插件与 SQLite 资源正常清理。

### 使用 Docker Compose（可选）

仓库根目录已提供 `Dockerfile` 与 `docker-compose.yml`（基于 `python:3.12-slim`，预装 `uv`、`ffmpeg`、`fonts-noto-cjk` 与 Chromium）。完成第 4 步配置后执行：

```bash
docker compose up -d --build
docker compose logs -f bot
```

### 备份与日常更新

停止服务后再做一致性备份（SQLite 开启 WAL 模式时，须将 `.db` 与同名 `-wal`、`-shm` 一起复制）：

- `config.json`、`.env`、`aiconfig/*.ai.json`、`aiconfig/embedding.json`、`secrets/`
- `jianer_ai.db*`、`data/jianer_ai/`、`data/jianer_ai_memorix/`、`data/maimaidx/private/`
- `Super_User.ini`、`Manage_User.ini`、`feishu_bindings.json`、`suffix_config.json`

日常更新步骤：

```bash
sudo systemctl stop jianer-bot
cd /opt/jianer/Jianer_QQ_bot
sudo -u jianer git pull --ff-only origin dev
sudo -u jianer uv sync --frozen --no-dev
sudo -u jianer uv run --frozen --no-dev python -m playwright install chromium
sudo systemctl start jianer-bot
sudo journalctl -u jianer-bot -n 50 --no-pager
```

接下来可按需阅读 [JianerAI 对话与模型](/next5/jianer-ai)、[Agent 工具与扩展](/next5/ai-tools) 或 [内置插件与命令](/next5/builtin-plugins)。
