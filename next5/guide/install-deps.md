# 第二步：安装运行环境与依赖

简儿 NEXT 5 要求 **Python >= 3.11 且 < 3.13**（即 Python 3.11 或 3.12），使用 **[uv](https://docs.astral.sh/uv/)** 通过仓库内的 `pyproject.toml` 与 `uv.lock` 管理虚拟环境与依赖。

::: warning 不要使用 `pip install -r requirements.txt`
NEXT 5 的依赖锁定在 `pyproject.toml` 与 `uv.lock` 中，请勿把依赖直接安装到系统全局 Python。
:::

## 1. 准备基础系统环境

::: code-group
```powershell [Windows]
# 确认已安装 64 位 Python 3.11 或 3.12（推荐 3.12）
py -3.12 --version

# 安装 uv
winget install --id=astral-sh.uv -e
uv --version
```

```bash [Debian / Ubuntu Linux]
# 确认系统 python3 为 3.11 或 3.12
python3 --version

# 安装基础系统依赖（包含音视频所需的 ffmpeg 与中文字体）
sudo apt update
sudo apt install -y git python3 python3-venv ffmpeg fonts-noto-cjk

# 安装 uv
curl -LsSf https://astral.sh/uv/install.sh | sh
source "$HOME/.local/bin/env"
uv --version
```
:::

::: tip Windows 音视频支持
如果计划在 Windows 上启用 JianerAI 的语音或视频理解功能，请安装 [FFmpeg](https://ffmpeg.org/) 并将其 `bin` 目录加入系统 `PATH`，确认终端可直接运行：

```powershell
ffmpeg -version
ffprobe -version
```
:::

## 2. 同步 Python 依赖

在项目根目录（包含 `pyproject.toml` 的目录）执行：

```bash
uv sync --frozen --no-dev
```

`uv` 会在项目根目录创建独立的 `.venv` 虚拟环境并安装锁定的全部运行依赖。

::: tip 国内网络镜像（可选）
如果访问 PyPI 较慢，可在执行前临时设置镜像地址：

::: code-group
```powershell [Windows PowerShell]
$env:UV_DEFAULT_INDEX = "https://pypi.tuna.tsinghua.edu.cn/simple"
uv sync --frozen --no-dev
```

```bash [Linux / macOS]
UV_DEFAULT_INDEX=https://pypi.tuna.tsinghua.edu.cn/simple uv sync --frozen --no-dev
```
:::
:::

## 3. 安装 Chromium（网页工具与制图必需）

如果需要使用 JianerAI 的受控浏览器、HTML 信息卡制图或 `MaimaiDX` 舞萌出图功能，需安装 Playwright Chromium：

```bash
uv run --frozen --no-dev python -m playwright install chromium
```

Linux 如果提示缺少浏览器运行库，再以管理员权限补充安装系统依赖：

```bash
sudo .venv/bin/python -m playwright install-deps chromium
```

::: warning 运行账号一致性
Playwright 默认把浏览器安装到当前系统账号的用户目录。如果后续使用 `systemd` 专用账号运行机器人，请使用同一账号执行 `playwright install chromium`。
:::

下一步：[第三步：基础配置](/next5/guide/configure)。
