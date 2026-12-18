# 舞萌 DX 配置

简儿 NEXT 5 内置的 `plugins/MaimaiDX` 是 [`nonebot-plugin-maimaidx`](https://github.com/Yuri-YuzuChaN/nonebot-plugin-maimaidx) 的 JianerCore 移植版（基线为上游 `v3.1.4` / `7867b359`），保留上游 MIT 许可证与生成图片中的原作者署名。

## 运行要求

- **Python 3.11 / 3.12**：依赖已包含在根目录 `pyproject.toml` 与 `uv.lock` 中，通过 `uv sync --frozen --no-dev` 安装。
- **协议限制**：仅支持 **OneBot 11** 与 **Milky**（群聊与私聊均可使用，飞书协议不支持）。
- **Playwright Chromium**：首次启动默认会在后台自动安装（由 `MAIMAIDX_AUTO_INSTALL_CHROMIUM` 控制）；Linux 若缺少系统依赖，需手动执行：
  ```bash
  uv run python -m playwright install --with-deps chromium
  ```

---

## 静态资源与数据目录

### 自动下载与合并

插件启动时默认在后台自动下载并合并 `Resource CN1.55.7z` 与 `Resource CN1.56 UPDATE.7z`，解压到 `MAIMAIDX_PATH`（默认 `data/maimaidx/static`）。

- 下载与解压期间，纯文本查询可正常使用；需要出图（如 `b50`、谱面信息、表格）的命令会提示资源准备中。
- 如需离线部署或替换镜像源，可在 `.env` 中配置 `MAIMAIDX_RESOURCE_ARCHIVE`（指向本地 7z 压缩包）或 `MAIMAIDX_RESOURCE_URL` / `MAIMAIDX_RESOURCE_UPDATE_URL`。

### 目录结构

- **`MAIMAIDX_PATH`（默认 `data/maimaidx/static`）**：
  - `font/`：绘图所需字体文件（`ResourceHanRoundedCN-Bold.ttf`、`ShangguMonoSC-Regular.otf`、`Torus SemiBold.otf`、`FOT-NewRodin Pro EB.otf`）。
  - `data/`：曲目、谱面、别名、牌子数据及群开关 JSON（如 `music_data.json`、`music_alias.json`、`local_music_alias.json`、`group_guess_switch.json`、`group_alias_switch.json` 等）。
  - `mai/`：曲绘封面（`cover/`）、牌子（`plate/`、`plate_version/`）、称号（`shougou/`）、表格缓存（`plate_table/`、`rating_table/`）与背景素材（`pic/`）。
- **`MAIMAIDX_STATE_PATH`（默认 `data/maimaidx/private`）**：保存用户绑定数据库与落雪 OAuth 令牌。

::: warning 凭据与权限保护
`MAIMAIDX_STATE_PATH` 在 Windows 下使用当前运行账号的 DPAPI 加密存储令牌，在 Linux 下限制文件访问权限。请定期备份该目录，且不要在 Windows 上随意更换运行服务的系统账号。
:::

---

## `.env` 配置项

在仓库根目录 `.env` 中配置（完整注释见仓库 `.env.example`）：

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

# 落雪查分器（OAuth）
LXNS_DEV_TOKEN=
LX_CLIENT_ID=
LX_CLIENT_SECRET=
REDIRECT_URI=urn:ietf:wg:oauth:2.0:oob
LXNS_BIND_PRIVATE_ONLY=true
```

---

## 查分器 OAuth 授权配置

### 水鱼查分器（DivingFish）

1. 前往 [auth.diving-fish.com/apps](https://auth.diving-fish.com/apps) 创建 OAuth 应用。
2. 将取得的 `DIVINGFISH_CLIENT_ID` 与 `DIVINGFISH_CLIENT_SECRET` 填入 `.env`。代码仍保留了可选的旧版 `DIVINGFISH_TOKEN` 读取，但使用 OAuth 时请留空。
3. 用户发送 `~dfbind`（或 `~绑定水鱼` / `~绑定df`）获取授权链接，在网页同意授权后将确认码发回 QQ 即可完成绑定。Bot 采用设备授权码流程，不保存用户明文密码或长期凭据。

### 落雪查分器（LXNS）

1. 前往落雪查分器开发者后台创建 OAuth 应用。使用无回调模式时勾选 **"无回调地址"**（对应 `REDIRECT_URI=urn:ietf:wg:oauth:2.0:oob`）。
2. 将 `LX_CLIENT_ID`、`LX_CLIENT_SECRET` 以及用于同步曲目/别名数据的 `LXNS_DEV_TOKEN` 填入 `.env`。
3. 默认 `LXNS_BIND_PRIVATE_ONLY=true`，且无回调模式下强制仅限私聊：用户需私聊 Bot 发送 `~lxbind`（或 `~绑定落雪` / `~绑定lx`）获取授权链接，完成后发回授权码或完整回调链接。

---

## 命令列表与触发规则

::: tip 触发前缀要求
当宿主的 `others.reminder` 非空（默认为 `~`）时，**所有** MaimaiDX 命令（含自然语言查询如 `~什么歌`、`~今日舞萌`）都必须以 `reminder` 开头才会触发。下文以默认前缀 `~` 为例。
:::

| 分类 | 命令与别名 | 权限与场景限制 | 说明 |
| --- | --- | --- | --- |
| 帮助与信息 | `~帮助maimaiDX` / `~帮助maimaidx`、`~项目地址maimaiDX` | 所有人 | 查看插件内置帮助图或上游仓库地址 |
| 绑定与设置 | `~dfbind` / `~绑定水鱼` / `~绑定df`、`~lxbind` / `~绑定落雪` / `~绑定lx` | 所有人（`lxbind` 默认限私聊） | 发起 OAuth 绑定；`~数据源` 切换水鱼/落雪；`~主题` 切换绘图主题 |
| 成绩查询 | `~b50 [@群友\|QQ号\|用户名]`、`~ap50`（仅落雪，限本人） | 所有人 | 生成 Best 50 / AP 50 图；支持 `@群友` 或 QQ 号查他人水鱼公开 B50 |
| 谱面与排行 | `~info <曲目>` / `~minfo <曲目>`、`~ginfo [绿黄红紫白]<曲目>`、`~分数线`、`~查看排名`、`~我的排名` | 所有人 | 个人单曲成绩、全服统计、容错分数线与 Rating 排名 |
| 曲目与推荐 | `~查歌`、`~定数查歌`、`~bpm查歌`、`~曲师查歌`、`~谱师查歌`、`~id <ID>`、`~今日舞萌`、`~...mai...什么`、`~随个[dx\|sd][颜色]<等级>`、`~我要在<等级>上<分>` | 所有人 | 多条件搜歌、今日运势与随机/推分推荐 |
| 别名功能 | `~<别名>是什么歌`、`~[id] <曲目>有什么别名`、`~添加别名` / `~申请别名`、`~同意别名`、`~当前投票`、`~添加本地别名 <ID> <别名>` | `添加别名`/`同意别名` 仅群聊 | 查询别名、提交或参与社区投票、添加本地别名 |
| 别名推送开关 | `~开启别名推送` / `~关闭别名推送` | 群管理员或 `Super_User`/`ROOT_User`（仅群聊） | 控制本群别名 SSE 推送开关 |
| 全局别名推送 | `~全局开启别名推送` / `~全局关闭别名推送` | `ROOT_User` / `Super_User` | 全局开关所有群的别名推送 |
| 猜歌游戏 | `~猜歌`、`~猜曲绘` | 所有人（仅群聊） | 开局后直接发送 `~<id/曲名/别名>` 猜歌（仍需 `reminder` 前缀） |
| 猜歌管理 | `~重置猜歌`、`~开启mai猜歌`、`~关闭mai猜歌` | 群管理员或 `Super_User`/`ROOT_User`（仅群聊） | 重置当前猜歌或开关本群猜歌功能 |
| 表格与进度 | `~<等级>定数表`、`~<等级>[fc\|ap]完成表`、`~<版本><牌子><完成\|进度>表`、`~<等级><评价>[进度]`、`~<定数>分数列表`、`~牌子条件` | 所有人 | 各类定数表、牌子/等级完成进度与分数列表 |
| 数据维护 | `~更新maimai数据`、`~更新别名库`、`~更新定数表`、`~更新完成表` | `ROOT_User` / `Super_User`（前两项限私聊） | 手动刷新曲目、别名或表格图片缓存 |

---

## 与 JianerAI 联动

- **消息路由隔离**：在群聊中直接 `@机器人` 的消息交由 [JianerAI](/next5/jianer-ai) 处理，MaimaiDX 不会拦截；但 `~b50 @群友` 这类 `@` 他人的查询指令仍由 MaimaiDX 正常响应。
- **只读 AI 工具**：当检测到 `jianerbot-plugin-jianer-ai` 已启用时，MaimaiDX 会自动向其注册 5 个只读工具：
  - `maimaidx_b50`（仅当协议为 OneBot / Milky 且适配器支持发送图片时提供）
  - `maimaidx_song_search`
  - `maimaidx_song_info`
  - `maimaidx_player_song_score`
  - `maimaidx_rating_ranking`
- 查询他人 B50 的 AI 工具仅调用水鱼公开接口，不会读取目标用户的落雪 OAuth 凭据。
