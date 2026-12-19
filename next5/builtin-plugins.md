# 内置插件与命令

所有内置功能都在 `plugins/` 目录里，支持热重载；`main.py` 和 `bot/misc_commands.py` 只留了重启和休眠这两个命令。

- **命令前缀**：由 `config.json -> others.reminder` 决定，默认是 `~`。下面没写“无前缀”的命令一般都要带前缀。
- **权限**：从高到低是 `ROOT_User`、`Super_User`、`Manage_User` 和普通用户，见 [用户组与权限](/next5/user-groups)。

## 命令速查

### 管理与重启命令

| 命令 | 权限 | 说明 | 来源 |
| --- | --- | --- | --- |
| `~重载插件` | `Manage_User` 及以上 | 热重载插件（加载失败时保留原来的） | JianerCore |
| `~禁用插件 <插件名>` | `Manage_User` 及以上 | 给插件加 `d_` 前缀并重载 | JianerCore |
| `~启用插件 <插件名>` | `Manage_User` 及以上 | 去掉插件的 `d_` 前缀并重载 | JianerCore |
| `~插件视角` | `Manage_User` 及以上 | 看已加载、已禁用和加载失败的插件 | JianerCore |
| `~重启` | `Manage_User` 及以上 | 群里发，通知 `ROOT_User` 并重启（生成 `restart.temp`） | `main.py` |
| `~休眠` | `Manage_User` 及以上 | 群里发，通知 `ROOT_User` 并进入休眠 | `bot/misc_commands.py` |

### 内置插件一览

| 插件路径 | 插件 ID | 主要命令 | 权限 |
| --- | --- | --- | --- |
| `plugins/HelpInfo` | `jianerbot-plugin-help-info` | `~帮助`、`~用户帮助`、`~设置帮助模式`、`~关于`、`~感知` | `~感知` 要 `Manage_User` 及以上，其余所有人 |
| `plugins/InteractionEvents` | `jianerbot-plugin-interaction-events` | `ping`、`~生草`、`~生成`、`~表情复述` | `~表情复述` 要 `Manage_User` 及以上，其余所有人 |
| `plugins/Admin` | `jianerbot-plugin-admin` | `~让我访问`、`~管理`、`~删除管理`、`~冷静`、`~取消冷静`、`~送飞机票`、`~退出本群`、`撤回`、`~分配头衔`、`~给他人分配头衔`、`~更改分配头衔开放状态` | 按子命令区分 `Manage_User` / `Super_User` / 自助开关 |
| `plugins/Broadcast` | `jianerbot-plugin-broadcast` | `~群发`、`~群发黑名单`、`~列出黑名单`、`~添加黑名单`、`~删除黑名单`、`~修改` | `~群发黑名单` 所有人；其余 `Manage_User` 及以上 |
| `plugins/FeishuBinding` | `jianerbot-plugin-feishu-binding` | `~绑定QQ <QQ号>`、`~我的绑定` | 仅飞书；普通用户不能绑管理员 QQ |
| `plugins/JianerAI` | `jianerbot-plugin-jianer-ai` | `@机器人`、`~Agent`、`~切换模型`、`~人设`、`~简儿记忆` 等 | 见 [JianerAI](/next5/jianer-ai) 和 [AI 工具](/next5/ai-tools) |
| `plugins/MaimaiDX` | `jianerbot-plugin-maimaidx` | `~帮助maimaiDX`、`~b50`、`~查歌`、`~lxbind`、`~dfbind` 等 | 见 [舞萌 DX](/next5/maimaidx) |
| `plugins/Wordle` | `jianerbot-plugin-wordle` | `~wordle` / `~猜单词` | 所有人 |
| `plugins/AdvancedQuote` | `jianerbot-plugin-advanced-quote` | `~名人名言`（需回复消息） | 所有人 |
| `plugins/RunCommand` | `jianerbot-plugin-run-command` | `~runcommand <命令>` | `ROOT_User` / `Super_User` |
| `plugins/CheckAccount.py` | `jianerbot-plugin-check-account` | `~开 [@用户/QQ号]` | 所有人 |
| `plugins/CheckGroup.py` | `jianerbot-plugin-check-group` | `~开群 [群号]` | 所有人 |
| `plugins/GenerateFromACG.py` | `jianerbot-plugin-generate-acg` | `~生图 ACG [类型]` | 所有人（非管理员冷却 18 秒） |
| `plugins/GenerateFromPixiv.py` | `jianerbot-plugin-generate-pixiv` | `~生图 Pixiv <标签>` | 所有人（个人冷却 18 秒，同时只能出一张） |
| `plugins/LikePlugin.py` | `jianerbot-plugin-like` | `赞我`、`超我`、`超湿我`、`~点赞信息`、`~超信息` | 所有人 |

## 目录插件说明

### HelpInfo（帮助与状态）

- `~帮助`：普通用户发看用户帮助；管理员在群里发看管理员帮助。
- `~用户帮助`：强制发普通用户帮助。
- `~设置帮助模式 <图片|文本>`：仅限 QQ（OneBot / Milky），按用户记住偏好；群里的文本模式用合并转发发。
- `~关于`：仅限群聊，把 `static/about_template.html` 截图发出来。
- `~感知`：仅限群聊，`Manage_User` 及以上可用。显示运行时间、系统版本、CPU/内存和 GPU 占用。
- **配置与依赖**：`config.json -> others.help_mode_default`（默认 `"图片"`）；图片模式和 `~关于` 需要 `assets/bg.jpeg`、`static/about_template.html` 和 Playwright Chromium。

### InteractionEvents（群聊互动）

- `ping`（无前缀，仅群聊）：回 `pong`。
- `~生草`（仅群聊）：发 `🌿`。
- `~生成`（仅群聊）：发本地 `assets/sc114.png`。
- `~表情复述`（仅群聊，`Manage_User` 及以上）：开关单条 emoji 复述（默认开，冷却 15 秒）。
- **文字触发**：群里消息包含 `{bot_name}真棒` 且不带命令前缀时，随机回复一句夸赞；包含 `zzzz...涩图...嘿嘿...` 时调用 `GenerateFromACG`。
- **事件响应**：戳一戳会回戳并随机回复一条拒绝语；群成员增减时发送欢迎（带头像）与告别消息；加群验证信息包含 `Auto_approval` 关键词时自动同意；重启后如果根目录存在 `restart.temp`，会向 `ROOT_User` 和原触发群发送重启成功通知并删除该文件。
- **配置项（`config.json -> others`）**：`compliment`、`poke_rejection_phrases`、`Auto_approval`。

### Admin（群管与权限）

全部命令只在群里生效。禁言、踢人、退群、头衔依赖 QQ 接口，飞书上会提示不支持。

| 命令 | 权限 | 说明 |
| --- | --- | --- |
| `~让我访问` | `Manage_User` 及以上 | 看当前三级管理员名单 |
| `~管理 S <QQ号/@用户>` | `Super_User` 及以上 | 加为 `Super_User`，并通知 `ROOT_User` |
| `~管理 M <QQ号/@用户>` | `Super_User` 及以上 | 加为 `Manage_User`，并通知 `ROOT_User` |
| `~删除管理 <QQ号/@用户>` | `Super_User` 及以上 | 移除管理员（`ROOT_User` 删不掉） |
| `~冷静 @用户 <秒数>` / `~冷静 @all` | `Manage_User` 及以上 | 禁言成员或全员禁言（不能禁言自己） |
| `~取消冷静 @用户` / `~取消冷静 @all` | `Manage_User` 及以上 | 解禁成员或解除全员禁言 |
| `~送飞机票 @用户` | `Manage_User` 及以上 | 踢出群聊，并通知 `ROOT_User` |
| `撤回`（无前缀，需回复消息） | `Manage_User` 及以上 | 撤回引用的那条消息 |
| `~退出本群` | `Super_User` 及以上 | 发告别语 3 秒后退群，并通知 `ROOT_User` |
| `~给他人分配头衔 <QQ号> <头衔>` | `Super_User` 及以上 | 给指定群友设头衔（最多 6 个字） |
| `~分配头衔 <头衔>` | `Super_User` 及以上，或开启自助后所有人 | 给自己设头衔（最多 6 个字） |
| `~更改分配头衔开放状态` | `Super_User` 及以上 | 开关普通成员自助改头衔（默认关） |

### Broadcast（群发与定时消息）

仅限群聊：
- `~群发 <内容>`（`Manage_User` 及以上）：向未在黑名单的所有群发送消息，并通知 `ROOT_User`。飞书协议无法获取群列表时会返回不支持提示。
- `~群发黑名单`（所有人）：看黑名单菜单。
- `~列出黑名单`（`Manage_User` 及以上）：看黑名单群号（存在根目录 `blacklist.sr`）。
- `~添加黑名单 <群号>` / `~删除黑名单 <群号>`（`Manage_User` 及以上）：增删黑名单，并通知 `ROOT_User`。
- `~修改 HH:MM <内容>`（`Manage_User` 及以上）：设置每天定时群发（存在根目录 `timing_message.ini`）。

### FeishuBinding（飞书绑 QQ）

仅限飞书，群聊和私聊都能用：
- `~绑定QQ <QQ号>`：把当前飞书账号绑到指定 QQ 号。普通用户不能绑管理员 QQ，也不能抢绑别人已经绑过的 QQ；`Super_User` 及以上不受限。
- `~我的绑定`：查看已绑定的 QQ 号。

### Wordle（猜单词）

所有人可用，群聊共享一局，私聊独立一局，600 秒无操作自动结束。
- `~wordle [-l 长度] [-d 词典]` 或 `~猜单词 [-l 长度] [-d 词典]`：开局，默认 5 个字母（支持 3–8）、默认词典 `CET4`。
- `~wordle 猜 <单词>` / `~wordle 提示` / `~wordle 状态` / `~wordle 结束` / `~wordle 帮助`。
- 游戏进行中可直接发送对应长度的英文单词，或发送 `提示` / `状态` / `结束`，无需再带 `~wordle`。
- 内置词典：`CET4`、`CET6`、`专四`、`专八`、`考研`、`GRE`、`GMAT`、`TOEFL`、`SAT`、`IELTS`。
- 棋盘默认用 Pillow 画图；没装或画失败时自动发文字版。

### AdvancedQuote（名人名言）

`~名人名言`（仅群聊，所有人可用）：回复一条带文字或图片的消息，把头像和内容做成名言卡片图发出来。

### RunCommand（服务器命令）

`~runcommand <命令>`（仅群聊，仅 `ROOT_User` 和 `Super_User`）：
- 每次执行前会私聊 `ROOT_User[0]` 发日志。
- `plugins/RunCommand/DANGEROUS_PATTERNS.py` 里带了危险命令拦截。
- 不需要时发送 `~禁用插件 RunCommand`，或将目录重命名为 `d_RunCommand`。

### JianerAI 与 MaimaiDX

- `plugins/JianerAI`：见 [JianerAI](/next5/jianer-ai)、[AI 工具](/next5/ai-tools)、[长期记忆](/next5/memory)。
- `plugins/MaimaiDX`：见 [舞萌 DX](/next5/maimaidx)。

## 单文件插件

| 文件 | 插件 ID | 命令 | 说明 |
| --- | --- | --- | --- |
| `plugins/CheckAccount.py` | `jianerbot-plugin-check-account` | `~开 [@用户/QQ号]`（不填或 `@机器人` 查自己） | 仅群聊，所有人；依赖 `get_stranger_info`，兼容常见协议端返回字段 |
| `plugins/CheckGroup.py` | `jianerbot-plugin-check-group` | `~开群 [群号]`（不填查当前群） | 仅群聊，所有人；依赖 `get_group_info` |
| `plugins/GenerateFromACG.py` | `jianerbot-plugin-generate-acg` | `~生图 ACG [随机\|电脑壁纸\|手机壁纸\|头像\|背景\|帮助]` | 仅群聊，所有人；普通用户冷却 18 秒，管理员无冷却 |
| `plugins/GenerateFromPixiv.py` | `jianerbot-plugin-generate-pixiv` | `~生图 Pixiv <标签1&标签2>` | 仅群聊，所有人；个人冷却 18 秒，全局同时只出一张；过滤 R-18/NSFW 标签，走 lolicon API + Playwright 截图 |
| `plugins/LikePlugin.py` | `jianerbot-plugin-like` | 无前缀：`赞我`、`超我`、`超湿我`；带前缀：`~点赞信息`、`~超信息` | 所有人；仅 QQ（OneBot / Milky），每人每天最多 10 次，记录在根目录 `like_data.json` |

需要编写插件或给 JianerAI 添加工具，见 [开发者指南](/next5/dev/index)。
