# 部署方式总览

简儿 NEXT 5 本身不负责登录账号。运行时至少包含两个部分：**外部协议服务端**（由部署者自行选择与准备）与 **简儿主程序**（`main.py`，负责业务逻辑与插件）。

```text
[外部协议服务端] <--- Milky / OneBot 11 / Feishu ---> [Jianer_QQ_bot (main.py)]
                                                            ├── 本地状态 (SQLite / JSON / INI)
                                                            └── 外部服务 (AI / 和风天气 / 查分器)
```

::: danger Canary 分支提醒
`dev` 分支仍在持续开发中，请先在测试账号与测试群验证后再考虑长期运行；账号登录与平台风控风险需要部署者自行评估。
:::

## 分步安装教程

完整上线流程拆分为五个步骤，覆盖 Windows 与 Debian / Ubuntu Linux：

1. **[第一步：获取代码](/next5/guide/download)** — Git 克隆 `dev` 分支或下载压缩包，核对目录结构。
2. **[第二步：安装运行环境与依赖](/next5/guide/install-deps)** — 准备 Python 3.11 / 3.12、`uv`、FFmpeg 与字体，执行 `uv sync --frozen --no-dev` 与 Chromium 安装。
3. **[第三步：基础配置](/next5/guide/configure)** — 准备 `config.json`、`.env`、`aiconfig/*.ai.json` 与 `aiconfig/embedding.json`。
4. **[第四步：启动与验收](/next5/guide/launch)** — 确认外部协议服务就绪后前台运行 `main.py`，验收基础指令与对话。
5. **[第五步：常驻运行、备份与升级](/next5/guide/daemon)** — 配置 Linux `systemd`、Windows 任务计划程序或 Docker Compose，并建立 WAL 备份与更新流程。

## 部署方式对比

| 部署方式 | 适用场景 | 环境要求 |
| --- | --- | --- |
| **原生 `uv` 部署（推荐）** | Windows / Linux 本机或云服务器，排障直接 | Python 3.11 / 3.12、`uv`、FFmpeg（音视频用）、中文字体 |
| **Docker Compose** | 已有容器宿主机，希望省去系统字体、FFmpeg 与 Chromium 手动配置 | Docker + Docker Compose（完成 [第三步：基础配置](/next5/guide/configure) 后按 [Docker Compose](/next5/guide/daemon#docker-compose) 启动） |

## 常用关联文档

- 协议选型与连接字段：[协议配置](/next5/protocols)
- 权限分级与 `ROOT_User` / 管理员设置：[用户组与权限](/next5/user-groups)
- 常见报错与排查：[常见问题与排障](/next5/troubleshooting)
- 从 NEXT 3 升级：[从旧版迁移](/next5/migration)
