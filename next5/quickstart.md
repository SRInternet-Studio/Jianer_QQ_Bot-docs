# 快速开始

简儿 NEXT 5 对应代码仓库的 `dev`（Canary）分支。核心运行时已迁移至 `jianer-bot >= 0.93.0`（JianerCore），依赖通过 `uv` 管理，采用 AGPL-3.0 开源协议。

::: danger 分支说明
这里是简儿的 **Canary（`dev`）分支**，**仍在开发中**。请不要直接投入生产环境使用，出现任何问题我们均不负任何责任。
:::

## 按平台选择部署教程

请根据你的服务器或本机系统，选择对应的完整部署指南：

| 系统平台 | 适用环境 | 指南 |
| --- | --- | --- |
| **Windows 10/11** | 64 位 Windows 桌面或服务器（PowerShell + 任务计划程序） | [Windows 10/11 部署](/next5/guide/windows) |
| **Linux（Debian 系）** | Debian / Ubuntu 及其衍生发行版（`apt` + `systemd`） | [Linux（Debian 系发行版）部署](/next5/guide/linux-debian) |
| **Linux（Red Hat 系）** | Fedora / RHEL / Rocky Linux / AlmaLinux（`dnf` + `systemd`） | [Linux（Fedora/RHEL 等 Red Hat 系发行版）部署](/next5/guide/linux-redhat) |
| **Linux（Arch 系）** | Arch Linux / Manjaro / EndeavourOS（`pacman` + `systemd`） | [Linux（Arch 系发行版）部署](/next5/guide/linux-arch) |
| **MacOS（Intel 芯片）** | `x86_64` Mac（`/usr/local` Homebrew + `launchd`） | [MacOS（Intel 芯片）部署](/next5/guide/macos-intel) |
| **MacOS（Apple Silicon）** | M1 / M2 / M3 / M4 `arm64` Mac（`/opt/homebrew` + `launchd`） | [MacOS（Apple Silicon）部署](/next5/guide/macos-apple-silicon) |

如果打算使用 **Docker Compose** 容器化运行，只需克隆仓库并参照对应平台指南的第 4 步完成 `config.json`、`.env`、`aiconfig/*.ai.json` 与 `aiconfig/embedding.json` 配置，随后执行：

```bash
docker compose up -d --build
docker compose logs -f bot
```

::: warning 部署前安全核对
- 不要把 `OneBot` / `Milky` 服务端口直接暴露到公网（详见 [协议配置](/next5/protocols)）。
- 使用普通低权限系统账号运行（Linux 账号不要授予免密 `sudo`）。
- 同一份代码与 SQLite 数据库目录同一时间只能运行一个简儿主进程。
- 若不需要在群聊中远程执行服务器命令，可将 `plugins/RunCommand` 改名为 `plugins/d_RunCommand` 禁用。
:::

## 准备清单

开始部署前，建议先准备好以下信息（均可在部署过程中按指引填写）：

1. **Python 3.11 / 3.12（`uv` 或 `pip`）**：推荐通过 `uv` 同步 `uv.lock` 锁定依赖，也可在 Python 3.11 / 3.12 虚拟环境中使用 `pip install .` 安装 `pyproject.toml` 中的依赖。
2. **外部协议端点**：简儿不包含协议端实现，需自行准备 Milky、OneBot 11（正向 WebSocket）或飞书长连接服务端，详见 [协议配置](/next5/protocols)。
3. **AI 模型与 Embedding（可选）**：如需启用 JianerAI 与长期记忆，需准备对话模型与 Embedding 接口，详见 [JianerAI 对话与模型](/next5/jianer-ai) 与 [长期记忆系统](/next5/memory)。

## 常用文档直达

- [协议配置](/next5/protocols) · [用户组与权限](/next5/user-groups)
- [JianerAI 对话与模型](/next5/jianer-ai) · [Agent 工具与扩展](/next5/ai-tools) · [长期记忆系统](/next5/memory)
- [内置插件与命令](/next5/builtin-plugins) · [舞萌 DX](/next5/maimaidx)
- [常见问题与排障](/next5/troubleshooting) · [从旧版迁移](/next5/migration)
- [开发者指南](/next5/dev/index)
