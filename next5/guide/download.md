# 第一步：获取代码

本步将简儿 NEXT 5（`dev` 分支）的源码下载到本地电脑或服务器。

::: danger 分支说明
`dev` 分支处于持续开发阶段，请先使用测试账号与测试群验证，不要直接用于生产环境。
:::

## 方式一：使用 Git 克隆（推荐）

如果本机已安装 [Git](https://git-scm.com/)，在目标目录打开终端执行：

```bash
git clone --branch dev --single-branch https://github.com/SRInternet-Studio/Jianer_QQ_bot.git
cd Jianer_QQ_bot
```

使用 Git 克隆后，后续更新可以直接通过 `git pull` 拉取。

## 方式二：下载 ZIP 压缩包

如果不使用 Git 命令行，可以从 GitHub 页面下载：

1. 打开 [Jianer_QQ_bot 仓库](https://github.com/SRInternet-Studio/Jianer_QQ_bot)。
2. 点击左上角分支下拉框，切换到 `dev` 分支。
3. 点击右上角 **Code** 按钮，选择 **Download ZIP**。
4. 解压到不含特殊字符的英文路径目录（例如 `D:\Jianer_QQ_bot` 或 `/opt/jianer/Jianer_QQ_bot`）。

## 方式三：Fork 后克隆（适合二次开发）

如果计划自行修改源码：

1. 在 GitHub 官方仓库页面点击右上角 **Fork**。
2. 克隆自己名下的仓库并切换到 `dev` 分支：
   ```bash
   git clone --branch dev --single-branch https://github.com/<你的用户名>/Jianer_QQ_bot.git
   ```

## 检查目录内容

进入项目根目录后，确认至少包含以下文件与目录：

- `main.py`（主程序入口）
- `pyproject.toml` 与 `uv.lock`（Python 依赖声明与锁文件）
- `config.example.json` 与 `.env.example`（配置模板）
- `plugins/`（内置与扩展插件目录）
- `aiconfig/`（AI 模型与 Embedding 配置目录）

下一步：[第二步：安装运行环境与依赖](/next5/guide/install-deps)。
