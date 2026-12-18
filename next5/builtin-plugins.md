# 内置插件与命令

简儿 NEXT 5 将核心宿主与业务功能分离：所有内置业务功能位于 `plugins/` 目录，由 `jianer-bot`（`>= 0.93.0`）的 `PluginManager` 统一加载与热重载；`main.py` 与 `bot/misc_commands.py` 仅保留少量宿主级命令。

## 命令前缀与权限说明

- **命令前缀（`reminder`）**：由 `config.json` 中 `others.reminder` 配置，默认为 `~`。下文以 `~` 代指该前缀；未标注"无前缀"的命令在群聊中通常需要携带 `~` 前缀（私聊中部分插件如 `MaimaiDX` 同样检查 `reminder` 前缀）。
- **权限组**：由高到低为 `ROOT_User`、`Super_User`、`Manage_User` 与普通用户，详见 [用户组与权限](/next5/user-groups)。

---

## 命令与权限总览

### 宿主与内核管理命令

| 命令 | 触发前缀 | 所需权限 | 说明 | 来源 |
| --- | --- | --- | --- | --- |
| `~重载插件` | `~` | `Manage_User` 及以上 | 并发构建候选插件实例并原子切换，失败时保留旧实例 | JianerCore |
| `~禁用插件 <插件名>` | `~` | `Manage_User` 及以上 | 为插件文件或目录添加 `d_` 前缀并重载 | JianerCore |
| `~启用插件 <插件名>` | `~` | `Manage_User` 及以上 | 移除插件文件或目录的 `d_` 前缀并重载 | JianerCore |
| `~插件视角` | `~` | `Manage_User` 及以上 | 查看已加载、已禁用、加载失败与警告的插件列表 | JianerCore |
| `~重启` | `~` | `Manage_User` 及以上 | 群聊触发，向 `ROOT_User` 发送通知并重启进程（生成 `restart.temp`） | `main.py` |
| `~休眠` | `~` | `Manage_User` 及以上 | 群聊触发，向 `ROOT_User` 发送通知并进入休眠状态 | `bot/misc_commands.py` |

### 内置插件速查表

| 插件路径 | 插件 ID | 核心命令 | 权限要求 |
| --- | --- | --- | --- |
| `plugins/HelpInfo` | `jianerbot-plugin-help-info` | `~帮助`、`~用户帮助`、`~设置帮助模式`、`~关于`、`~感知` | `~感知` 需 `Manage_User` 及以上；其余所有人 |
| `plugins/InteractionEvents` | `jianerbot-plugin-interaction-events` | `ping`、`~生草`、`~生成`、`~表情复述` | `~表情复述` 需 `Manage_User` 及以上；其余所有人 |
| `plugins/Admin` | `jianerbot-plugin-admin` | `~让我访问`、`~管理`、`~删除管理`、`~冷静`、`~取消冷静`、`~送飞机票`、`~退出本群`、`撤回`、`~分配头衔`、`~给他人分配头衔`、`~更改分配头衔开放状态` | 依子命令区分 `Manage_User` / `Super_User` / 自助开关 |
| `plugins/Broadcast` | `jianerbot-plugin-broadcast` | `~群发`、`~群发黑名单`、`~列出黑名单`、`~添加黑名单`、`~删除黑名单`、`~修改` | `~群发黑名单` 所有人；其余需 `Manage_User` 及以上 |
| `plugins/FeishuBinding` | `jianerbot-plugin-feishu-binding` | `~绑定QQ <QQ号>`、`~我的绑定` | 仅飞书；普通用户不可自助绑定管理员 QQ |
| `plugins/JianerAI` | `jianerbot-plugin-jianer-ai` | `@机器人`、`~Agent`、`~切换模型`、`~人设`、`~简儿记忆` 等 | 详见 [JianerAI](/next5/jianer-ai) 与 [AI 工具](/next5/ai-tools) |
| `plugins/MaimaiDX` | `jianerbot-plugin-maimaidx` | `~帮助maimaiDX`、`~b50`、`~查歌`、`~lxbind`、`~dfbind` 等 | 详见 [舞萌 DX](/next5/maimaidx) |
| `plugins/Wordle` | `jianerbot-plugin-wordle` | `~wordle` / `~猜单词` | 所有人 |
| `plugins/AdvancedQuote` | `jianerbot-plugin-advanced-quote` | `~名人名言`（需回复消息） | 所有人 |
| `plugins/RunCommand` | `jianerbot-plugin-run-command` | `~runcommand <命令>` | `ROOT_User` / `Super_User` |
| `plugins/CheckAccount.py` | `jianerbot-plugin-check-account` | `~开 [@用户/QQ号]` | 所有人 |
| `plugins/CheckGroup.py` | `jianerbot-plugin-check-group` | `~开群 [群号]` | 所有人 |
| `plugins/GenerateFromACG.py` | `jianerbot-plugin-generate-acg` | `~生图 ACG [类型]` | 所有人（非管理员有 18 秒冷却） |
| `plugins/GenerateFromPixiv.py` | `jianerbot-plugin-generate-pixiv` | `~生图 Pixiv <标签>` | 所有人（18 秒个人冷却 + 全局串行生成锁） |
| `plugins/LikePlugin.py` | `jianerbot-plugin-like` | `赞我`、`超我`、`超湿我`、`~点赞信息`、`~超信息` | 所有人 |

---

## 目录插件详解

### HelpInfo（帮助与运行状态）

- **插件 ID**：`jianerbot-plugin-help-info`
- **命令与权限**：
  - `~帮助`：所有人可用。普通用户返回用户帮助；管理员（`Manage_User` 及以上）在群聊中返回管理员帮助。
  - `~用户帮助`：所有人可用，强制返回普通用户帮助（群聊中以回复形式发送）。
  - `~设置帮助模式 <图片|文本>`：所有人可用，仅限 QQ（OneBot / Milky）。按用户持久化在帮助模式配置中；文本模式在群聊下使用合并转发消息发送。
  - `~关于`：所有人可用，仅限群聊。渲染 `static/about_template.html` 并截图发送。
  - `~感知`：仅限群聊，需 `Manage_User` 及以上权限。返回运行时间、系统版本、架构、CPU/内存与 GPU 占用。
- **配置与依赖**：
  - `config.json` 中 `others.help_mode_default`（默认 `"图片"`）控制默认帮助样式。
  - `~关于` 与图片模式帮助依赖 `assets/bg.jpeg`、`static/about_template.html` 及 Playwright Chromium（`Tools/capture_screenshot.py`）。

### InteractionEvents（互动与生命周期事件）

- **插件 ID**：`jianerbot-plugin-interaction-events`
- **命令与触发**：
  - `ping`（无前缀，仅群聊）：所有人可用，回复 `pong` 文本。
  - `~生草`（仅群聊）：所有人可用，发送 `🌿`。
  - `~生成`（仅群聊）：所有人可用，发送本地 `assets/sc114.png`（文件缺失时返回提示）。
  - `~表情复述`（仅群聊）：需 `Manage_User` 及以上权限，切换单条 emoji 复述开关（默认开启，冷却 15 秒）。
  - 文本触发（仅群聊）：消息包含 `{bot_name}真棒` 且不含 `reminder` 时随机回复夸赞词；包含 `zzzz...涩图...嘿嘿...` 时联动调用 `GenerateFromACG`。
- **事件订阅**：
  - 戳一戳机器人：回戳并随机发送一条拒绝词。
  - 群成员增减：发送入群欢迎（带头像）与退群告别消息。
  - 入群邀请审批：入群申请验证信息包含 `Auto_approval` 关键词时自动同意并欢迎。
  - 重启通知：启动时若存在 `restart.temp`，向 `ROOT_User` 和原触发群发送重启成功通知并删除该文件。
- **配置项（`config.json` -> `others`）**：`compliment`（夸赞回复列表）、`poke_rejection_phrases`（戳一戳回复列表，缺失时跳过回复）、`Auto_approval`（自动审批关键词列表）。

### Admin（权限与群管）

- **插件 ID**：`jianerbot-plugin-admin`
- **注意**：本插件全部命令仅限群聊；其中禁言、踢人、退群、群头衔依赖 QQ 协议接口，飞书平台会返回不支持提示。
- **命令与权限**：

| 命令 | 所需权限 | 说明 |
| --- | --- | --- |
| `~让我访问` | `Manage_User` 及以上 | 列出当前的 `Manage_User`、`Super_User`、`ROOT_User` |
| `~管理 S <QQ号/@用户>` | `Super_User` 及以上 | 为用户授予 `Super_User` 权限，并通知 `ROOT_User` |
| `~管理 M <QQ号/@用户>` | `Super_User` 及以上 | 为用户授予 `Manage_User` 权限，并通知 `ROOT_User` |
| `~删除管理 <QQ号/@用户>` | `Super_User` 及以上 | 移除用户权限（`ROOT_User` 为只读，不可删除） |
| `~冷静 @用户 <秒数>` / `~冷静 @all` | `Manage_User` 及以上 | 禁言指定成员或开启全员禁言（不能对自己使用） |
| `~取消冷静 @用户` / `~取消冷静 @all` | `Manage_User` 及以上 | 解除指定成员禁言或关闭全员禁言 |
| `~送飞机票 @用户` | `Manage_User` 及以上 | 将成员移出群聊，并通知 `ROOT_User` |
| `撤回`（无前缀，需回复目标消息） | `Manage_User` 及以上 | 撤回被引用的消息 |
| `~退出本群` | `Super_User` 及以上 | 发送告别语 3 秒后退出当前群聊，并通知 `ROOT_User` |
| `~给他人分配头衔 <QQ号> <头衔>` | `Super_User` 及以上 | 为指定成员设置群专属头衔（不超过 6 个字） |
| `~分配头衔 <头衔>` | `Super_User` 及以上，或开启自助后所有人 | 为自己设置群专属头衔（不超过 6 个字） |
| `~更改分配头衔开放状态` | `Super_User` 及以上 | 切换普通成员是否可使用 `~分配头衔`（默认关闭） |

### Broadcast（群发与定时消息）

- **插件 ID**：`jianerbot-plugin-broadcast`
- **命令与权限**（仅限群聊）：
  - `~群发 <内容>`（`Manage_User` 及以上）：向未在黑名单的所有群聊发送图文消息，并通知 `ROOT_User`。飞书协议不支持获取群列表时返回不支持提示。
  - `~群发黑名单`（所有人）：查看黑名单管理面板。
  - `~列出黑名单`（`Manage_User` 及以上）：列出黑名单群号（持久化在根目录 `blacklist.sr`）。
  - `~添加黑名单 <群号>` / `~删除黑名单 <群号>`（`Manage_User` 及以上）：增删黑名单群号，并通知 `ROOT_User`。
  - `~修改 HH:MM <内容>`（`Manage_User` 及以上）：设置每日定时群发（持久化在根目录 `timing_message.ini`）。

### FeishuBinding（飞书账号绑定 QQ）

- **插件 ID**：`jianerbot-plugin-feishu-binding`
- **命令与权限**（仅限飞书平台，支持群聊与私聊）：
  - `~绑定QQ <QQ号>`：将当前飞书账号绑定到指定 QQ 号以同步权限与上下文。普通用户不能自助绑定已属于 `ROOT_User` / `Super_User` / `Manage_User` 的 QQ 号，也不能抢绑已被其他飞书账号绑定的 QQ 号；`Super_User` 及以上不受此限制。
  - `~我的绑定`：查询当前飞书账号已绑定的 QQ 号。

### Wordle（猜单词）

- **插件 ID**：`jianerbot-plugin-wordle`
- **命令与权限**：所有人可用，支持群聊与私聊（群聊共享一局，私聊独立一局；无操作 600 秒自动超时）。
  - `~wordle [-l 长度] [-d 词典]` 或 `~猜单词 [-l 长度] [-d 词典]`：开局，默认长度 5（支持 3–8）、默认词典 `CET4`。
  - `~wordle 猜 <单词>` / `~wordle 提示` / `~wordle 状态` / `~wordle 结束` / `~wordle 帮助`。
  - **开局后快捷输入**：游戏进行中时，群内或私聊中直接发送对应长度的纯英文字母单词、或直接发送 `提示` / `状态` / `结束`（无需带 `~wordle` 前缀）即可响应。
- **内置词典**：`CET4`、`CET6`、`专四`、`专八`、`考研`、`GRE`、`GMAT`、`TOEFL`、`SAT`、`IELTS`。
- **依赖**：使用 Pillow 渲染棋盘图片；未安装或渲染失败时自动回退为字符棋盘。

### AdvancedQuote（名人名言）

- **插件 ID**：`jianerbot-plugin-advanced-quote`
- **命令与权限**：`~名人名言`（仅限群聊，所有人可用）。必须回复一条包含文字或图片的消息，将发言者头像与消息内容渲染为引用卡片图片；未引用消息或引用内容不支持时会返回提示。

### RunCommand（服务器命令执行）

- **插件 ID**：`jianerbot-plugin-run-command`
- **命令与权限**：`~runcommand <命令>`（仅限群聊，仅 `ROOT_User` 与 `Super_User` 可用）。
- **安全与审计**：
  - 每次执行前会向 `ROOT_User[0]` 私聊发送执行日志。
  - 内置 `plugins/RunCommand/DANGEROUS_PATTERNS.py` 危险命令正则拦截。
  - 如无需远程执行系统命令，可通过 `~禁用插件 RunCommand` 或将目录重命名为 `d_RunCommand` 禁用。

### JianerAI 与 MaimaiDX

- **`plugins/JianerAI`**（`jianerbot-plugin-jianer-ai`）：AI 对话、长期记忆与工具调用，详见 [JianerAI](/next5/jianer-ai)、[AI 工具](/next5/ai-tools) 与 [记忆系统](/next5/memory)。
- **`plugins/MaimaiDX`**（`jianerbot-plugin-maimaidx`）：舞萌 DX 查分、查歌、别名与猜歌，详见 [舞萌 DX](/next5/maimaidx)。

---

## 单文件插件详解

| 文件 | 插件 ID | 命令与机制 | 权限与限制 |
| --- | --- | --- | --- |
| `plugins/CheckAccount.py` | `jianerbot-plugin-check-account` | `~开 [@用户/QQ号]`（省略目标时查自己；`@机器人` 时查发起者自己） | 仅群聊，所有人可用；依赖协议 `get_stranger_info`，兼容常见协议实现端返回字段 |
| `plugins/CheckGroup.py` | `jianerbot-plugin-check-group` | `~开群 [群号]`（省略群号时查当前群） | 仅群聊，所有人可用；依赖协议 `get_group_info` |
| `plugins/GenerateFromACG.py` | `jianerbot-plugin-generate-acg` | `~生图 ACG [随机\|电脑壁纸\|手机壁纸\|头像\|背景\|帮助]` | 仅群聊，所有人可用；普通用户 18 秒冷却，`ROOT_User` / `Super_User` / `Manage_User` 无冷却 |
| `plugins/GenerateFromPixiv.py` | `jianerbot-plugin-generate-pixiv` | `~生图 Pixiv <标签1&标签2>` | 仅群聊，所有人可用；18 秒个人冷却，同一时间全局仅允许生成一张（`is_generating` 锁）；过滤 R-18/NSFW 标签；通过 lolicon API 获取后由 Playwright 截图发送 |
| `plugins/LikePlugin.py` | `jianerbot-plugin-like` | 无前缀：`赞我`、`超我`、`超湿我`；带前缀：`~点赞信息`、`~超信息` | 所有人可用；仅支持 QQ（OneBot / Milky），每人每日上限 10 次，记录保存在根目录 `like_data.json` |

---

## 平台与开发者说明

- **QQ 与飞书差异**：`HelpInfo`、`JianerAI`、`FeishuBinding`、`Wordle` 等文本/图片类插件在飞书上可正常使用；依赖 QQ 专属能力的功能（禁言、踢人、群头衔、戳一戳、全群群发、QQ 名片点赞、QQ 查号/查群）在飞书上会返回不支持提示或跳过处理。
- **自定义插件开发**：如需编写新插件或扩展 JianerAI 工具，请参阅 [插件开发指南](/next5/dev/)。
