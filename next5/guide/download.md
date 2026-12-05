# 第一步：获取代码

在这一步，我们把简儿 NEXT 5（`dev` 分支）的代码下载到本地电脑或服务器。

::: danger 分支说明
当前 NEXT 5 位于仓库的 `dev`（Canary）分支，仍在开发中。请先用测试账号和测试群验收，不要直接用于生产环境。
:::

## 方式一：使用 Git 克隆（推荐）

如果本机已安装 [Git](https://git-scm.com/)，在目标目录打开终端执行：

```bash
git clone --branch dev --single-branch https://github.com/SRInternet-Studio/Jianer_QQ_bot.git
cd Jianer_QQ_bot
```

使用 Git 克隆的好处是后续更新只需 `git pull`，无需每次重新下载压缩包。

## 方式二：下载 ZIP 压缩包

如果不熟悉命令行，也可以直接从 GitHub 下载：

1. 打开 [Jianer_QQ_bot 仓库页面](https://github.com/SRInternet-Studio/Jianer_QQ_bot)。
2. 点击左上角的分支下拉框，**切换到 `dev` 分支**。
3. 点击右上角绿色 **Code** 按钮，选择 **Download ZIP**。
4. 下载完成后解压到任意英文路径目录（如 `D:\Jianer_QQ_bot` 或 `/opt/jianer/Jianer_QQ_bot`）。

## 方式三：Fork 后克隆（推荐二次开发者）

如果你计划自己修改源码或提交 PR：

1. 登录 GitHub 后在官方仓库右上角点击 **Fork**。
2. 克隆你自己名下的仓库并切到 `dev` 分支：
   ```bash
   git clone --branch dev --single-branch https://github.com/<你的用户名>/Jianer_QQ_bot.git
   ```

## 检查目录内容

进入项目根目录后，确认至少包含以下关键文件与目录：

- `main.py`（主程序入口）
- `pyproject.toml` 与 `uv.lock`（Python 依赖声明与锁文件）
- `config.example.json` 与 `.env.example`（配置模板）
- `plugins/`（内置与扩展插件目录）
- `aiconfig/`（AI 与 Embedding 配置目录）

确认无误后，进入下一步：👉 [第二步：安装运行环境与依赖](/next5/guide/install-deps)
