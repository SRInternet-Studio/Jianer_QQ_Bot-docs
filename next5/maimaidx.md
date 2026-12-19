# 舞萌 DX 配置

`plugins/MaimaiDX` 移植自 [`nonebot-plugin-maimaidx`](https://github.com/Yuri-YuzuChaN/nonebot-plugin-maimaidx)（`v3.1.4`），保留原仓库 MIT 协议和图片里的原作者署名。

## 运行要求

- **Python 3.11 / 3.12**：舞萌依赖已包含在项目依赖中，无需单独安装。
- **协议**：仅支持 OneBot 11 和 Milky（群聊、私聊均可），不支持飞书。
- **Playwright Chromium**：首次启动默认在后台自动安装（可通过 `MAIMAIDX_AUTO_INSTALL_CHROMIUM` 关闭）。Linux 缺少系统依赖时执行：
  ```bash
  uv run python -m playwright install --with-deps chromium
  ```

## 资源与数据目录

启动时默认会在后台下载并合并 `Resource CN1.55.7z` 与 `Resource CN1.56 UPDATE.7z`，解压到 `MAIMAIDX_PATH`（默认 `data/maimaidx/static`）。

- 下载期间文字类命令可正常使用，需要出图的命令（如 `b50`、谱面、表格）会提示资源准备中。
- 离线部署或更换下载源时，在 `.env` 中配置 `MAIMAIDX_RESOURCE_ARCHIVE`（本地 7z 文件）或 `MAIMAIDX_RESOURCE_URL` / `MAIMAIDX_RESOURCE_UPDATE_URL`。

目录说明：
- **`MAIMAIDX_PATH`（默认 `data/maimaidx/static`）**：
  - `font/`：出图用字体。
  - `data/`：曲目、谱面、别名、牌子数据与群开关 JSON。
  - `mai/`：封面（`cover/`）、牌子（`plate/`、`plate_version/`）、称号（`shougou/`）、表格缓存（`plate_table/`、`rating_table/`）与背景图（`pic/`）。
- **`MAIMAIDX_STATE_PATH`（默认 `data/maimaidx/private`）**：用户绑定库与落雪 OAuth 令牌。

::: warning 注意
`MAIMAIDX_STATE_PATH` 中的令牌在 Windows 下与当前登录的系统账号绑定加密。更换运行账号后将无法解密，请定期备份。
:::

## `.env` 配置

参考根目录 `.env.example` 填写：

```dotenv
# 资源与数据目录
MAIMAIDX_PATH=data/maimaidx/static
MAIMAIDX_STATE_PATH=data/maimaidx/private
MAIMAIDX_AUTO_DOWNLOAD=true
MAIMAIDX_AUTO_INSTALL_CHROMIUM=true
MAIMAIDX_ALIAS_PUSH=true
MAIMAIDX_ALIAS_PROXY=false
SAVE_IN_MEMORY=true
ASSETS_ONLINE=true

# 水鱼查分器（OAuth）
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

## 配置查分器 OAuth

### 水鱼（DivingFish）

1. 在 [auth.diving-fish.com/apps](https://auth.diving-fish.com/apps) 创建 OAuth 应用。
2. 将 `DIVINGFISH_CLIENT_ID` 和 `DIVINGFISH_CLIENT_SECRET` 填入 `.env`（使用 OAuth 时旧的 `DIVINGFISH_TOKEN` 留空）。
3. 用户发送 `~dfbind`（或 `~绑定水鱼` / `~绑定df`）获取授权链接，在网页确认授权后，将确认码发回即可完成绑定。

### 落雪（LXNS）

1. 在落雪开发者后台创建 OAuth 应用。使用无回调模式时勾选 **"无回调地址"**（对应 `REDIRECT_URI=urn:ietf:wg:oauth:2.0:oob`）。
2. 将 `LX_CLIENT_ID`、`LX_CLIENT_SECRET` 以及用于同步曲目/别名的 `LXNS_DEV_TOKEN` 填入 `.env`。
3. 默认 `LXNS_BIND_PRIVATE_ONLY=true`，无回调模式下只能私聊绑定：用户私聊发送 `~lxbind`（或 `~绑定落雪` / `~绑定lx`）打开授权链接，再将授权码或回调链接发回。

## 命令列表

::: tip 前缀说明
`config.json -> others.reminder` 不为空时（默认 `~`），**所有**舞萌命令（包括 `~什么歌`、`~今日舞萌`）都要带这个前缀。
:::

| 分类 | 命令与别名 | 限制 | 说明 |
| --- | --- | --- | --- |
| 帮助 | `~帮助maimaiDX` / `~帮助maimaidx`、`~项目地址maimaiDX` | 所有人 | 看帮助图或上游仓库地址 |
| 绑定与设置 | `~dfbind` / `~绑定水鱼` / `~绑定df`、`~lxbind` / `~绑定落雪` / `~绑定lx` | 所有人（`lxbind` 默认限私聊） | 绑定查分器；`~数据源` 切换水鱼/落雪；`~主题` 切换图片主题 |
| 查分 | `~b50 [@群友\|QQ号\|用户名]`、`~ap50`（仅落雪，限本人） | 所有人 | 生成 B50 / AP50 图；支持 `@群友` 或 QQ 号查别人公开的水鱼 B50 |
| 谱面与排行 | `~info <曲目>` / `~minfo <曲目>`、`~ginfo [绿黄红紫白]<曲目>`、`~分数线`、`~查看排名`、`~我的排名` | 所有人 | 单曲成绩、统计、容错分数线和排名 |
| 查歌推荐 | `~查歌`、`~定数查歌`、`~bpm查歌`、`~曲师查歌`、`~谱师查歌`、`~id <ID>`、`~今日舞萌`、`~...mai...什么`、`~随个[dx\|sd][颜色]<等级>`、`~我要在<等级>上<分>` | 所有人 | 条件查歌、运势和随机推歌 |
| 别名 | `~<别名>是什么歌`、`~[id] <曲目>有什么别名`、`~添加别名` / `~申请别名`、`~同意别名`、`~当前投票`、`~添加本地别名 <ID> <别名>` | `添加别名`/`同意别名` 仅群聊 | 查别名、投票、加本地别名 |
| 别名推送 | `~开启别名推送` / `~关闭别名推送` | 群管或 `Super_User`/`ROOT_User`（仅群聊） | 开关本群别名推送 |
| 全局别名推送 | `~全局开启别名推送` / `~全局关闭别名推送` | `ROOT_User` / `Super_User` | 全局开关别名推送 |
| 猜歌 | `~猜歌`、`~猜曲绘` | 所有人（仅群聊） | 开局后发送 `~<id/曲名/别名>` 作答（需带前缀） |
| 猜歌管理 | `~重置猜歌`、`~开启mai猜歌`、`~关闭mai猜歌` | 群管或 `Super_User`/`ROOT_User`（仅群聊） | 重置或开关本群猜歌 |
| 表格与进度 | `~<等级>定数表`、`~<等级>[fc\|ap]完成表`、`~<版本><牌子><完成\|进度>表`、`~<等级><评价>[进度]`、`~<定数>分数列表`、`~牌子条件` | 所有人 | 定数表、完成表和牌子进度 |
| 更新数据 | `~更新maimai数据`、`~更新别名库`、`~更新定数表`、`~更新完成表` | `ROOT_User` / `Super_User`（前两项限私聊） | 手动刷新曲目、别名或表格图片 |

## 与 JianerAI 联动

- 群里直接 `@机器人` 的消息交给 [JianerAI](/next5/jianer-ai) 处理；`~b50 @群友` 这类 `@` 他人的查询命令仍由舞萌处理。
- 启用 JianerAI 时，舞萌会自动注册 5 个只读工具：`maimaidx_b50`（仅 QQ 且支持发图时可用）、`maimaidx_song_search`、`maimaidx_song_info`、`maimaidx_player_song_score`、`maimaidx_rating_ranking`。查询他人 B50 仅调用水鱼公开接口，不读取目标用户的落雪 OAuth 凭据。
