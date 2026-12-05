# 舞萌 DX 配置

简儿 NEXT 5 内置的 `plugins/MaimaiDX` 是 [`nonebot-plugin-maimaidx`](https://github.com/Yuri-YuzuChaN/nonebot-plugin-maimaidx) 的 JianerCore 全量移植（基于上游 `v3.1.4` / `7867b359`），保留上游 MIT 协议与原作者绘图署名。

## 运行要求

- **Python 3.11 / 3.12**（随根目录 `uv sync --frozen --no-dev` 自动安装依赖）。
- **Milky 或 OneBot 11** 协议。
- **Playwright Chromium**：首次启动默认在后台自动安装；Linux 若缺少系统依赖，手动执行：
  ```bash
  uv run python -m playwright install --with-deps chromium
  ```

---

## 静态资源

插件启动时默认在后台自动下载并合并 `Resource CN1.55.7z` 与 `Resource CN1.56 UPDATE.7z`，解压到 `MAIMAIDX_PATH`（默认 `data/maimaidx/static`）。下载期间文字查询仍可正常使用，出图功能会提示“资源准备中”。

如需离线部署或替换镜像源，可在 `.env` 中配置：

- `MAIMAIDX_RESOURCE_ARCHIVE=/path/to/Resource CN1.55.7z`（使用本地 7z 离线包）
- `MAIMAIDX_RESOURCE_URL` / `MAIMAIDX_RESOURCE_UPDATE_URL`（自定义下载链接）
- `MAIMAIDX_RESOURCE_SHA256` / `MAIMAIDX_RESOURCE_UPDATE_SHA256`（可选校验和）

---

## `.env` 配置模板

在仓库根目录 `.env` 中配置（完整字段见 `.env.example`）：

```dotenv
# 资源与状态目录
MAIMAIDX_PATH=data/maimaidx/static
MAIMAIDX_STATE_PATH=data/maimaidx/private
MAIMAIDX_AUTO_DOWNLOAD=true
MAIMAIDX_AUTO_INSTALL_CHROMIUM=true
MAIMAIDX_ALIAS_PUSH=true
MAIMAIDX_ALIAS_PROXY=false
SAVE_IN_MEMORY=true
ASSETS_ONLINE=true

# 水鱼查分器（OAuth 设备授权）
DIVINGFISH_CLIENT_ID=
DIVINGFISH_CLIENT_SECRET=
DIVINGFISH_SCOPE=prober.profile.read
DIVINGFISH_AUTH_URL=https://auth.diving-fish.com
DIVINGFISH_PROBER_PROXY=false

# 落雪查分器（OAuth 无回调）
LXNS_DEV_TOKEN=
LX_CLIENT_ID=
LX_CLIENT_SECRET=
REDIRECT_URI=urn:ietf:wg:oauth:2.0:oob
LXNS_BIND_PRIVATE_ONLY=true
```

---

## 查分器授权配置

### 水鱼查分器（DivingFish）

1. 前往 [auth.diving-fish.com/apps](https://auth.diving-fish.com/apps) 申请 OAuth 应用。
2. 将取得的 `DIVINGFISH_CLIENT_ID` 与 `DIVINGFISH_CLIENT_SECRET` 填入 `.env`（旧版 `DIVINGFISH_TOKEN` 开发者令牌已弃用，使用 OAuth 时请留空）。
3. 用户通过 `dfbind` 使用设备授权码完成绑定，Bot 不保存用户明文密码或长期凭据。

### 落雪查分器（LXNS）

1. 前往落雪查分器开发者后台创建 OAuth 应用，勾选 **“无回调地址”**（`urn:ietf:wg:oauth:2.0:oob`）。
2. 将 `LX_CLIENT_ID`、`LX_CLIENT_SECRET` 和用于同步曲目/别名数据的 `LXNS_DEV_TOKEN` 填入 `.env`。
3. 用户使用 `lxbind` 在私聊中完成 OAuth 授权码或回调链接绑定。

::: warning 凭据保护
用户数据与落雪令牌保存在 `MAIMAIDX_STATE_PATH`（默认 `data/maimaidx/private`）。Windows 下使用当前运行账号的 DPAPI 加密，Linux 下限制文件权限；请定期备份，且不要在 Windows 上随意更换运行服务的系统账号。
:::

---

## 功能入口与联动

- **成绩**：`b50`、`ap50`、`info` / `minfo`、`ginfo`、`分数线`、排名
- **授权**：`dfbind`、`lxbind`、`数据源`、`主题`
- **曲目与别名**：查歌、`id`、今日舞萌、随机曲目、推分建议、别名查询/投票/推送开关
- **猜歌与表格**：猜歌、猜曲绘、定数表、完成表、进度表、等级进度、分数列表

### 与 JianerAI 联动

- 群聊中直接 `@机器人` 的消息由 JianerAI 处理，MaimaiDX 不拦截；但 `b50 @群友` 这类查询他人成绩的指令仍正常生效。
- 启用 JianerAI 时会自动向模型注册 5 个只读舞萌工具：`maimaidx_b50`、`maimaidx_song_search`、`maimaidx_song_info`、`maimaidx_player_song_score`、`maimaidx_rating_ranking`（查他人 B50 只读取水鱼公开视图，不触碰落雪 OAuth 凭据）。
