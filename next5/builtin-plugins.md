# 内置插件与命令

简儿 NEXT 5 将所有业务功能模块化为 `plugins/` 下的插件，并通过 `jianer-bot >= 0.93.0` 的 `PluginManager` 管理。

## 插件管理与宿主命令

### JianerCore 内置插件管理命令

- `~重载插件`：并发构建候选实例并原子切换，加载失败时保留旧实例不中断服务。
- `~禁用插件 <插件名>` / `~启用插件 <插件名>`：通过给文件/目录添加或去掉 `d_` 前缀控制启用状态。
- `~插件视角`：查看当前已加载、已禁用或加载失败的插件清单。

### 宿主基础命令

- `~重启` / `~休眠`：仅限管理员（`ROOT_User` / `Super_User` / `Manage_User`），触发时会向 `ROOT_User` 发送通知。

---

## 目录插件一览

| 插件目录 | 插件 ID | 主要功能与常用命令 |
| --- | --- | --- |
| `plugins/HelpInfo` | `jianerbot-plugin-help-info` | `~帮助`、`~用户帮助`、`~设置帮助模式 [图片\|文本]`、`~关于`、`~感知`（查看系统资源与运行时长） |
| `plugins/InteractionEvents` | `jianerbot-plugin-interaction-events` | `ping`、夸赞回复、`~表情复述`（仅管理员）、`~生草`、`~生成`、戳一戳回戳、入群欢迎与 `Auto_approval` 自动审批 |
| `plugins/Admin` | `jianerbot-plugin-admin` | `~添加管理`、`~删除管理`、`~冷静`（禁言）、`~踢人`、`~全体禁言`、`~撤回`（回复目标消息）、`~退群`、`~给他人分配头衔` |
| `plugins/Broadcast` | `jianerbot-plugin-broadcast` | `~群发`（支持图文）、群发黑名单、定时消息广播 |
| `plugins/FeishuBinding` | `jianerbot-plugin-feishu-binding` | 飞书协议专用：`~绑定QQ <QQ号>`、`~我的绑定` |
| `plugins/JianerAI` | `jianerbot-plugin-jianer-ai` | AI 对话、长期记忆与 Agent 工具（详见 [JianerAI 文档](/next5/jianer-ai)） |
| `plugins/MaimaiDX` | `jianerbot-plugin-maimaidx` | 舞萌 DX 查分、曲目、别名与猜歌（详见 [舞萌 DX 文档](/next5/maimaidx)） |
| `plugins/Wordle` | `jianerbot-plugin-wordle` | 猜单词游戏（内置 CET4/CET6/专四/专八/考研/GRE/GMAT/TOEFL/SAT/IELTS 词库，词库来自 `nonebot-plugin-wordle`） |
| `plugins/AdvancedQuote` | `jianerbot-plugin-advanced-quote` | 回复消息后发送 `~名人名言` 生成引用图卡片 |
| `plugins/RunCommand` | `jianerbot-plugin-run-command` | `~runcommand <命令>`：仅限 `ROOT_User`/`Super_User`，在服务器执行命令（自带危险命令过滤，如不需要可加 `d_` 前缀禁用） |

---

## 单文件插件一览

| 插件文件 | 主要功能与常用命令 |
| --- | --- |
| `plugins/CheckAccount.py` | `~开 [@用户/QQ号]`：查询用户资料卡片（通过协议 `get_stranger_info` 获取） |
| `plugins/CheckGroup.py` | `~开群 [群号]`：查询群名称、群号、群人数与上限 |
| `plugins/GenerateFromACG.py` | 随机二次元图片生成（支持冷却时间与 `InteractionEvents` 联动） |
| `plugins/GenerateFromPixiv.py` | `~pixiv <tag1&tag2>`：按标签检索 Pixiv 图片并生成信息截图 |
| `plugins/LikePlugin.py` | 名片点赞插件（状态保存在 `like_data.json`） |

---

## QQ 与飞书平台差异

- **QQ（Milky / OneBot 11）**：支持上述全部插件与群管、戳一戳、合并转发、全群群发功能。
- **飞书（Feishu）**：`HelpInfo`、`JianerAI`、`FeishuBinding`、`Wordle` 等文本/图片类插件正常可用；QQ 专属操作（禁言、踢人、群头衔、戳一戳、全群群发、QQ 查号/查群）会返回不支持提示，不会引发未捕获异常。
