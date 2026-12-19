# MacOS（Apple Silicon）部署

::: danger 分支说明
这里是简儿的 **Canary（`dev`）分支**，**仍在开发中**。请不要直接投入生产环境使用，出现任何问题我们均不负任何责任。
:::

## 1. 准备运行环境

需要 Python 3.11 或 3.12（推荐 3.12），本文使用 [uv](https://docs.astral.sh/uv/) 管理环境与依赖。

请确保使用原生 ARM64 终端（不要在 Rosetta 2 转译模式下打开终端），执行 `uname -m` 应输出 `arm64`。通过 [Homebrew](https://brew.sh/) 安装 Git、FFmpeg 与 `uv`，并安装原生 ARM64 版 Python 3.12：

```bash
uname -m
brew install git ffmpeg uv
uv --version
uv python install 3.12
```

> Apple Silicon 上 Homebrew 默认安装路径为 `/opt/homebrew/bin`。如果终端尚未配置 Homebrew 环境变量，请先执行 `eval "$(/opt/homebrew/bin/brew shellenv)"`。

## 2. 获取代码

克隆 `dev` 分支到工作目录：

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

如果本机已安装原生 ARM64 的 **Python 3.11 或 3.12**（例如通过 `brew install python@3.12`）且不想使用 `uv`，可在项目根目录创建虚拟环境并通过 `pip install .` 安装：

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -U pip
pip install .
```

如需使用国内镜像，可执行 `pip install -i https://pypi.tuna.tsinghua.edu.cn/simple .`。使用 `pip` 方式时，下文中的 `uv run --frozen --no-dev python ...` 可直接替换为 `.venv/bin/python ...`。

### 安装 Chromium（可选）

如需使用 JianerAI 的浏览器、HTML 信息卡制图或 `MaimaiDX` 舞萌出图功能，安装 Playwright Chromium（会自动下载 `mac-arm64` 版本）：

```bash
uv run --frozen --no-dev python -m playwright install chromium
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

### 使用 `launchd` 常驻

假设项目位于 `/Users/你的用户名/Jianer_QQ_bot`，新建 `~/Library/LaunchAgents/cn.sr-studio.jianer-bot.plist`（将 `<USER>` 替换为你的用户名）：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>cn.sr-studio.jianer-bot</string>
  <key>WorkingDirectory</key>
  <string>/Users/<USER>/Jianer_QQ_bot</string>
  <key>ProgramArguments</key>
  <array>
    <string>/Users/<USER>/Jianer_QQ_bot/.venv/bin/python</string>
    <string>main.py</string>
  </array>
  <key>EnvironmentVariables</key>
  <dict>
    <key>PATH</key>
    <string>/opt/homebrew/bin:/usr/bin:/bin:/usr/sbin:/sbin</string>
    <key>PYTHONUNBUFFERED</key>
    <string>1</string>
  </dict>
  <key>RunAtLoad</key>
  <true/>
  <key>KeepAlive</key>
  <true/>
  <key>StandardOutPath</key>
  <string>/Users/<USER>/Jianer_QQ_bot/jianer.stdout.log</string>
  <key>StandardErrorPath</key>
  <string>/Users/<USER>/Jianer_QQ_bot/jianer.stderr.log</string>
</dict>
</plist>
```

加载并启动服务：

```bash
launchctl load -w ~/Library/LaunchAgents/cn.sr-studio.jianer-bot.plist
tail -f jianer.stdout.log jianer.stderr.log
```

停止与卸载服务：

```bash
launchctl unload ~/Library/LaunchAgents/cn.sr-studio.jianer-bot.plist
```

### 使用 Docker Compose（可选）

已安装 Docker Desktop 时，完成第 4 步配置后在项目根目录执行：

```bash
docker compose up -d --build
docker compose logs -f bot
```
