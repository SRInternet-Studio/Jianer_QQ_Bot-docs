# Linux（Fedora/RHEL 等 Red Hat 系发行版）部署

::: danger 分支说明
这里是简儿的 **Canary（`dev`）分支**，**仍在开发中**。请不要直接投入生产环境使用，出现任何问题我们均不负任何责任。
:::

## 1. 准备运行环境

需要 Python 3.11 或 3.12（推荐 3.12），本文使用 [uv](https://docs.astral.sh/uv/) 管理环境与依赖。

安装基础系统包与 `uv`、Python 3.12：

```bash
sudo dnf install -y git curl google-noto-sans-cjk-ttc-fonts
# 可选：若需要语音/视频理解，安装 ffmpeg（Fedora 需启用 RPM Fusion；RHEL/Rocky/Alma 需 EPEL + RPM Fusion）
# sudo dnf install -y ffmpeg

curl -LsSf https://astral.sh/uv/install.sh | sh
source "$HOME/.local/bin/env"
uv --version
uv python install 3.12
```

## 2. 获取代码

克隆 `dev` 分支到目标目录：

```bash
git clone --branch dev --single-branch https://github.com/SRInternet-Studio/Jianer_QQ_bot.git
cd Jianer_QQ_bot
```

## 3. 安装依赖与 Chromium

### 方式 A：使用 `uv`（推荐）

在项目根目录执行：

```bash
uv sync --frozen --no-dev
```

访问 PyPI 较慢时可指定国内镜像：

```bash
UV_DEFAULT_INDEX=https://pypi.tuna.tsinghua.edu.cn/simple uv sync --frozen --no-dev
```

### 方式 B：使用 `pip install .`

如果系统已有 **Python 3.11 或 3.12** 且不想使用 `uv`，可在项目根目录创建虚拟环境并通过 `pip install .` 安装依赖：

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -U pip
pip install .
```

如需使用国内镜像，可执行 `pip install -i https://pypi.tuna.tsinghua.edu.cn/simple .`。使用 `pip` 方式时，下文中的 `uv run --frozen --no-dev python ...` 可直接替换为 `.venv/bin/python ...`。

### 安装 Chromium（可选）

如需使用 JianerAI 的浏览器、HTML 信息卡制图或 `MaimaiDX` 舞萌出图功能，安装 Playwright Chromium 与常用系统运行库：

```bash
uv run --frozen --no-dev python -m playwright install chromium
sudo dnf install -y nss atk at-spi2-atk cups-libs libdrm libXcomposite libXdamage libXrandr mesa-libgbm alsa-lib pango cairo
```

## 4. 复制并填写配置文件

复制示例模板：

```bash
cp config.example.json config.json
cp .env.example .env
cp aiconfig/embedding.json.example aiconfig/embedding.json
cp aiconfig/example.ai.json aiconfig/grok.ai.json
```

修改以下配置：

1. **`config.json`**：
   - `owner`：填入你的账号 ID（例如 `[123456789]`）。
   - `protocol` 与 `connections.<协议>`：一次启用一个协议（`Milky`、`OneBot` 或 `Feishu`），字段详见 [协议配置](/next5/protocols)。
   - `others.ROOT_User`：填入至少一个根管理员 ID（例如 `["123456789"]`），详见 [用户组与权限](/next5/user-groups)。
   - `others.default_mode` 与 `others.agent_api_profile`：保持与 `aiconfig/<代码>.ai.json` 文件名一致。
   - 内容审核（可选）：模板默认启用 `content_moderation_enabled: true` 且 `content_moderation_model` 为 `"deepseek"`；暂不配置审核模型时，可先将 `content_moderation_enabled` 设为 `false`，或新增 `aiconfig/deepseek.ai.json`。
2. **`aiconfig/grok.ai.json`**：填写 `Model`、`ResponseType`（支持 `OpenAI Chat Completions`、`OpenAI Responses`、`Google GenerateContent`）、`BaseUrl` 与 `ApiKey`。详见 [JianerAI 对话与模型](/next5/jianer-ai)。
3. **`aiconfig/embedding.json`**：填写可用的 Embedding 接口与 `ApiKey`。默认 `memory_backend: "long_memory"` 依赖有效的 Embedding 服务，详见 [长期记忆系统](/next5/memory)。
4. **`.env`（可选）**：按 `.env.example` 注释按需填写联网搜索、以图搜文、和风天气或舞萌 DX 查分器密钥，舞萌配置见 [舞萌 DX](/next5/maimaidx)。

::: warning 官方账号与名称规范
自行部署时请勿使用与官方简儿机器人相同的个人信息：不要使用 `简儿`、`简儿机器人`、`简 • 以莉贝芬`、`是简儿吖` 等昵称，也不要使用官方头像或本项目图标作为机器人头像。

官方简儿机器人 QQ 号：`2399451783`。
:::

## 5. 启动

启动前需要先运行好协议端（Milky、OneBot 11 正向 WebSocket 或飞书），其地址和端口与 `config.json` 保持一致。

在项目根目录启动：

```bash
uv run --frozen --no-dev python main.py
```

## 6. 后台常驻

### 使用 `systemd` 常驻（推荐）

创建专用系统账号 `jianer` 并同步 Playwright 浏览器到该账号目录（假设项目位于 `/opt/jianer/Jianer_QQ_bot`）：

```bash
sudo useradd --system --create-home --shell /sbin/nologin jianer || true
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

### 使用 Docker / Podman Compose（可选）

仓库根目录已提供 `Dockerfile` 与 `docker-compose.yml`。完成第 4 步配置后执行：

```bash
docker compose up -d --build
docker compose logs -f bot
```
