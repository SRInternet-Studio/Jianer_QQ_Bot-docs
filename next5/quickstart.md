# 快速开始

::: danger 分支说明
这里是简儿的 **Canary（`dev`）分支**，**仍在开发中**。请不要直接投入生产环境使用，出现任何问题我们均不负任何责任。
:::

## 选择系统

| 系统 | 环境 | 指南 |
| --- | --- | --- |
| Windows 10/11 | 64 位，PowerShell + 任务计划程序 | [Windows 10/11 部署](/next5/guide/windows) |
| Linux（Debian 系） | Debian / Ubuntu 等，`apt` + `systemd` | [Linux（Debian 系发行版）部署](/next5/guide/linux-debian) |
| Linux（Red Hat 系） | Fedora / RHEL / Rocky / AlmaLinux，`dnf` + `systemd` | [Linux（Fedora/RHEL 等 Red Hat 系发行版）部署](/next5/guide/linux-redhat) |
| Linux（Arch 系） | Arch Linux / Manjaro / EndeavourOS，`pacman` + `systemd` | [Linux（Arch 系发行版）部署](/next5/guide/linux-arch) |
| MacOS（Intel 芯片） | `x86_64`，`/usr/local` Homebrew + `launchd` | [MacOS（Intel 芯片）部署](/next5/guide/macos-intel) |
| MacOS（Apple Silicon） | `arm64`，`/opt/homebrew` Homebrew + `launchd` | [MacOS（Apple Silicon）部署](/next5/guide/macos-apple-silicon) |

使用 Docker Compose 时，按对应系统指南的第 4 步填写配置文件后执行：

```bash
docker compose up -d --build
docker compose logs -f bot
```

## 前置条件

1. Python 3.11 或 3.12。推荐使用 `uv`，也可以在虚拟环境中执行 `pip install .`。
2. 一个协议端：简儿本身不登录账号，需自行准备 Milky、OneBot 11 或飞书接入端，见 [协议配置](/next5/protocols)。
3. AI 对话模型与 Embedding 接口（可选）：使用 JianerAI 与长期记忆时需要，见 [JianerAI 对话与模型](/next5/jianer-ai) 与 [长期记忆系统](/next5/memory)。

## 其他文档

- [协议配置](/next5/protocols) · [用户组与权限](/next5/user-groups)
- [JianerAI 对话与模型](/next5/jianer-ai) · [Agent 工具与扩展](/next5/ai-tools) · [长期记忆系统](/next5/memory)
- [内置插件与命令](/next5/builtin-plugins) · [舞萌 DX](/next5/maimaidx)
- [常见问题与排障](/next5/troubleshooting) · [从旧版迁移](/next5/migration)
- [开发者指南](/next5/dev/index)
