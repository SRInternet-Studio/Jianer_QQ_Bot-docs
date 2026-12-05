# 第五步：常驻运行、备份与升级

前台验收通过后，就可以把机器人交给系统服务在后台长期运行，并建立基本的备份与更新流程。

## 1. 后台常驻运行

::: warning 进程互斥
同一份代码与 SQLite 数据库目录**同一时间只能运行一个简儿主进程**。在启动后台服务前，请先关闭第四步中前台运行的终端窗口。
:::

### 方式 A：Linux `systemd`（推荐）

建议为机器人创建专用低权限账号 `jianer`，并假设代码位于 `/opt/jianer/Jianer_QQ_bot`：

```bash
sudo chown -R jianer:jianer /opt/jianer/Jianer_QQ_bot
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

启用并查看日志：

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now jianer-bot
sudo journalctl -u jianer-bot -f
```

> `KillSignal=SIGINT` 会触发主程序的优雅关闭流程，保证 SQLite 与浏览器资源安全释放。

### 方式 B：Windows 任务计划程序

在**管理员 PowerShell** 中进入项目根目录执行，注册登录时自动启动任务：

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

常用控制命令：

```powershell
Start-ScheduledTask -TaskName "JianerBot"
Get-ScheduledTaskInfo -TaskName "JianerBot"
Stop-ScheduledTask -TaskName "JianerBot"
```

::: warning Windows 账号一致性
Windows 下 MaimaiDX 的部分用户凭据采用当前登录账号的 DPAPI 加密。请确保计划任务与第四步验收使用的是同一个系统账号。
:::

### Docker Compose

如果你更习惯容器化部署，仓库根目录已内置 `Dockerfile` 与 `docker-compose.yml`（预装 Python 3.12、`uv`、`ffmpeg`、`fonts-noto-cjk` 与 Chromium）。完成[第三步：基础配置](/next5/guide/configure)后直接运行：

```bash
docker compose up -d --build
docker compose logs -f bot
```

---

## 2. 数据备份

建议停机后再备份。SQLite 开启 WAL 模式时，**必须把 `.db` 与同名的 `-wal`、`-shm` 文件一起复制**：

| 路径 | 内容说明 |
| --- | --- |
| `config.json`、`.env`、`aiconfig/*.ai.json`、`aiconfig/embedding.json`、`secrets/` | 核心配置与所有 API 密钥 / 私钥 |
| `jianer_ai.db*` | AI 会话记录、身份绑定与审查任务 |
| `data/jianer_ai/`、`data/jianer_ai_memorix/` | 全局人设、Agent 上下文、Sub-Agent 与向量记忆库 |
| `data/maimaidx/private/` | 舞萌用户绑定数据与 Token |
| `Super_User.ini`、`Manage_User.ini`、`feishu_bindings.json`、`suffix_config.json` | 权限名单、飞书绑定与回复后缀 |

---

## 3. 上线前安全核对

- 不要把 `OneBot` / `Milky` 服务端口暴露到公网（详见[协议配置](/next5/protocols)）。
- 使用普通低权限系统账号运行（Linux 账号不要给免密 `sudo`）。
- 若不需要群聊远程执行服务器命令，将 `plugins/RunCommand` 改名为 `plugins/d_RunCommand` 禁用。
- 评估 `web_browser` 的共享登录态与内网访问风险（详见[受控浏览器](/next5/ai-tools#受控浏览器)），必要时通过 `agent_allowed_tools` 收紧开放给模型的工具。

---

## 4. 日常升级步骤

```bash
# 1. 先停止服务并备份数据
sudo systemctl stop jianer-bot

# 2. 拉取更新并同步依赖
cd /opt/jianer/Jianer_QQ_bot
git pull --ff-only origin dev
uv sync --frozen --no-dev
uv run --frozen --no-dev python -m playwright install chromium

# 3. 恢复运行并观察日志
sudo systemctl start jianer-bot
sudo journalctl -u jianer-bot -n 50 --no-pager
```

恭喜，部署流程已全部完成！接下来可以按需阅读 [JianerAI 对话与模型](/next5/jianer-ai)、[Agent 工具与扩展](/next5/ai-tools) 或 [内置插件与命令](/next5/builtin-plugins)。
