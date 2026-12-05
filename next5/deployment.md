# 部署与运维

本文覆盖简儿 NEXT 5（`dev` 分支）在 Windows、Debian/Ubuntu Linux 与 Docker 下的完整部署、常驻、备份和升级流程。

::: danger 重要提示
`dev` 分支为 Canary 开发分支，不保证生产稳定性。请先使用测试账号与测试群验收，再长期运行。QQ 协议端不属于本仓库，账号风控风险需自行评估。
:::

## 部署结构

QQ 部署至少包含两个进程：**协议实现端**负责登录账号并暴露 API，**简儿主程序**负责业务逻辑与插件。

```text
[QQ 协议端 (LLBot / NapCat)] <-- Milky / OneBot --> [Jianer_QQ_bot (main.py)]
[飞书开放平台长连接]          <---- Lark OAPI ---->          ├── 本地状态 (SQLite / JSON / INI)
                                                             └── 外部服务 (AI / 和风天气 / 查分器)
```

---

## 环境要求

- **Python 3.11 或 3.12**（`pyproject.toml` 限定 `>=3.11,<3.13`，推荐 **3.12**；暂不建议直接用 3.13/3.14）。
- **Git** 与 **[uv](https://docs.astral.sh/uv/)**。
- **FFmpeg + FFprobe**（JianerAI 处理语音和视频时必需）。
- **Playwright Chromium**（`web_browser`、信息卡制图与 MaimaiDX 绘图使用）。
- **中文字体**（Linux 推荐安装 `fonts-noto-cjk`，避免图片渲染乱码/方块）。
- **独立低权限系统账号**（Linux 请勿使用 `root` 运行机器人）。

### 安装系统依赖

::: code-group
```powershell [Windows]
# 确认 Python 3.12 与 Git
py -3.12 --version
git --version

# 安装 uv
winget install --id=astral-sh.uv -e
uv --version

# 如需音视频能力，安装 FFmpeg 后确认以下两条命令在当前用户 PATH 中可用
ffmpeg -version
ffprobe -version
```

```bash [Debian / Ubuntu]
sudo apt update
sudo apt install -y git python3 python3-venv ffmpeg fonts-noto-cjk

# 安装 uv
curl -LsSf https://astral.sh/uv/install.sh | sh
source "$HOME/.local/bin/env"
uv --version
```
:::

---

## 获取代码

```bash
git clone --branch dev --single-branch https://github.com/SRInternet-Studio/Jianer_QQ_bot.git
cd Jianer_QQ_bot
```

---

## 同步 Python 依赖

仓库使用 `pyproject.toml` 与 `uv.lock` 锁定全部依赖，**不要使用旧的 `pip install -r requirements.txt` 安装到系统 Python**：

```bash
uv sync --frozen --no-dev
```

如果启用了网页工具、信息卡制图或舞萌 DX 出图，继续安装 Chromium：

```bash
uv run --frozen --no-dev python -m playwright install chromium
# Linux 如缺少浏览器系统依赖，再执行一次：
# sudo .venv/bin/python -m playwright install-deps chromium
```

---

## 配置准备

在仓库根目录复制示例文件（**切勿把含真实密钥的配置提交到 Git**）：

```bash
cp config.example.json config.json
cp .env.example .env
cp aiconfig/embedding.json.example aiconfig/embedding.json
cp aiconfig/example.ai.json aiconfig/grok.ai.json
```

至少需要修改：

1. **`config.json`**：
   - `owner`：填入维护者 ID（**不能为空数组**，否则部分宿主流程会越界）。
   - `protocol` 与 `connections.<协议>`：按[协议配置](/next5/protocols)填写。
   - `others.ROOT_User`：填入至少一个根管理员账号。
   - `others.default_mode` / `others.agent_api_profile`：对应 `aiconfig/<代码>.ai.json` 的文件名（如 `grok`）。
2. **`aiconfig/<代码>.ai.json`**：填入真实 `BaseUrl`、`Model`、`ApiKey`、`ResponseType`（详见 [JianerAI 配置](/next5/jianer-ai#ai-模型配置)）。
3. **`aiconfig/embedding.json`**：默认启用 `long_memory` 时必须填入可用的 Embedding 接口（详见[长期记忆系统](/next5/memory)）。
4. **`.env`**：按需填写联网搜索、和风天气、舞萌 DX 查分器凭据。

---

## 前台启动与验收

确保协议端已登录并开启服务后，在项目根目录执行：

```bash
uv run --frozen --no-dev python main.py
```

验收检查点：

1. 终端显示 JianerCore（`0.93.0`）启动且插件加载无 `failed`。
2. 日志提示协议连接成功（无持续 `ConnectionRefusedError`）。
3. 在私聊或测试群发送 `~帮助`，机器人正常回复。
4. 若启用 AI，在群内 `@机器人 你好`，确认模型正常返回。
5. 按 `Ctrl+C` 停止，确认插件关闭流程正常退出。

---

## Docker Compose 部署（可选）

仓库内置 `Dockerfile` 与 `docker-compose.yml`（默认已预装 Python 3.12、`uv`、`ffmpeg`、`fonts-noto-cjk` 与 Chromium）。完成本地配置准备后可直接启动：

```bash
docker compose up -d --build
docker compose logs -f bot
```

---

## 常驻运行

### Linux `systemd`

建议创建专用用户 `jianer`，项目放在 `/opt/jianer/Jianer_QQ_bot`：

```bash
sudo chown -R jianer:jianer /opt/jianer/Jianer_QQ_bot
```

创建 `/etc/systemd/system/jianer-bot.service`：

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

启用并查看日志：

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now jianer-bot
sudo journalctl -u jianer-bot -f
```

::: tip 关于优雅关闭
`KillSignal=SIGINT` 会触发主程序的 `finally` 插件卸载流程，确保 SQLite、浏览器与后台任务安全收尾。
:::

### Windows 任务计划程序

在前台验收通过后，在管理员 PowerShell 中注册登录自启任务：

```powershell
$Repo = (Resolve-Path .).Path
$UserId = [System.Security.Principal.WindowsIdentity]::GetCurrent().Name
$Python = Join-Path $Repo ".venv\Scripts\python.exe"

$Action = New-ScheduledTaskAction -Execute $Python -Argument "main.py" -WorkingDirectory $Repo
$Trigger = New-ScheduledTaskTrigger -AtLogOn -User $UserId
$Principal = New-ScheduledTaskPrincipal -UserId $UserId -LogonType Interactive -RunLevel Limited
$Settings = New-ScheduledTaskSettingsSet -StartWhenAvailable -RestartCount 5 -RestartInterval (New-TimeSpan -Minutes 1) -ExecutionTimeLimit ([TimeSpan]::Zero) -MultipleInstances IgnoreNew

Register-ScheduledTask -TaskName "JianerBot" -Description "Jianer Bot" -Action $Action -Trigger $Trigger -Principal $Principal -Settings $Settings
```

::: warning 运行账号一致性
Windows 下 MaimaiDX 的部分用户凭据使用 DPAPI 加密，与当前系统账号绑定。请保持前台测试与计划任务使用**同一个 Windows 账号**，且不要同时运行两个进程。
:::

---

## 数据备份与安全检查

### 建议停机备份的文件

SQLite 使用 WAL 模式时，请将 `.db` 与同名 `-wal` / `-shm` 一并打包：

| 路径 | 说明 |
| --- | --- |
| `config.json`、`.env`、`aiconfig/*.ai.json`、`aiconfig/embedding.json`、`secrets/` | 核心配置与密钥 |
| `jianer_ai.db*` | AI 会话记录、身份绑定与后台任务 |
| `data/jianer_ai/`、`data/jianer_ai_memorix/` | 人设、Agent 上下文、Sub-Agent 与长期记忆向量库 |
| `data/maimaidx/private/` | 舞萌用户绑定数据与 Token |
| `Super_User.ini`、`Manage_User.ini`、`feishu_bindings.json`、`suffix_config.json` | 权限名单、绑定表与后缀 |

### 上线前安全检查

- 不要把 `OneBot` / `Milky` 端口直接暴露到公网。
- 运行账号使用普通低权限账号（Linux 不要给 `sudo`）。
- `RunCommand` 默认启用，允许 `ROOT_User` / `Super_User` 执行服务器命令；若不需要，将 `plugins/RunCommand` 重命名为 `plugins/d_RunCommand`。
- 明确评估是否启用 `web_browser`（详见 [Agent 工具安全提示](/next5/ai-tools#受控浏览器)），并善用 `agent_allowed_tools` 做工具白名单。
- 同一份数据库只允许运行一个主进程。

---

## 日常更新

```bash
sudo systemctl stop jianer-bot
cd /opt/jianer/Jianer_QQ_bot
# 先完成备份，并确认 git status 无意外改动
git pull --ff-only origin dev
uv sync --frozen --no-dev
uv run --frozen --no-dev python -m playwright install chromium
sudo systemctl start jianer-bot
```
