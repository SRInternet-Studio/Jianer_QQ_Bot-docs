# JianerAI 对话与模型

JianerAI（`plugins/JianerAI`）负责简儿的 AI 对话、多模型切换、人设、语音回复、后缀、表情包、内容审核和长期记忆。工具列表和扩展方法见 [Agent 工具与扩展](/next5/ai-tools)。

## 什么时候会回复

- **群聊**：
  - 未开启白名单的群不会缓存普通消息，但直接 `@机器人` 仍会立即回复。
  - 开启白名单的群中，白名单成员发言会经过 Collector 缓冲（5~16 秒合并处理，冷却期内仅作背景记录）；直接 `@机器人` 会跳过等待立即回复。
  - 非白名单成员的消息仅作为群聊背景记录，不主动触发回复。
- **私聊**：自动回复。机器人主人（`owner`）的消息立即处理，其他用户的消息经 Collector 缓冲后合并处理。
- **戳一戳与撤回**：在私聊或开启白名单的群中，戳一戳机器人或撤回机器人消息也会触发处理。
- **命令与黑名单**：以命令前缀（默认 `~`）开头的消息只按命令处理，不进入 AI 对话；`config.json` 中 `black_list` 里的群 JianerAI 不会处理。
- **飞书**：支持私聊和群里 `@机器人`，不支持 QQ 的合并转发。

## 常用命令

下面以默认前缀 `~` 为例，修改了 `config.json -> others.reminder` 则替换为对应前缀。

| 命令 | 说明 | 别名 | 权限 |
| --- | --- | --- | --- |
| `~模型菜单` | 看当前模型和所有可用模型 | `~ai管理菜单` | 所有人 |
| `~切换模型 [代码]` | 切换全局使用的模型 | `~切换AI` | 管理员 |
| `~人设` | 查看可用人设和用法 | `~角色扮演` | 所有人 |
| `~切换人设 [名称]` | 切换全局人设 | `~切换角色` | 管理员 |
| `~添加人设 [名称] [简介] : [原文]` | 新建一个人设 | `~添加预设` | 管理员 |
| `~删除人设 [名称]` | 删除人设（当前在用的不能删） | `~删除预设` | 管理员 |
| `~重载人设 [名称]` | 从原始模板重新读取人设 | `~重建人格` | 管理员 |
| `~人设 迁移 [强制]` | 把旧模板导进 `profiles.json` | `~人格 迁移` | 管理员 |
| `~设置全局后缀 <后缀>` / `~删除全局后缀` | 设置/删除所有会话的 AI 回复后缀 | — | 管理员 |
| `~设置特定后缀 <后缀>` / `~删除特定后缀` | 设置/删除当前账号的 AI 回复后缀 | — | 所有人 |
| `~TTS [开启\|关闭\|状态]` | 开关语音回复（群聊默认开，私聊默认关） | `~更改TTS状态` | 所有人 |
| `~偷表情 [关键词]` | 把当前图片或引用的图片收进表情包库 | `~表情包 添加 [关键词]` | 所有人 |
| `~表情包 [状态\|列表 页码\|查看 编号]` | 查看表情包库 | — | 所有人 |
| `~表情包 删除 <编号>` | 删掉某张表情包 | — | 管理员 |
| `~清空上下文` | 清空当前聊天的对话上下文和短期历史 | `~重置上下文`、`~注销` | 群里要群管或管理员；私聊所有人 |
| `~Agent [开启\|关闭\|状态\|工具\|子代理]` | 把自己加进/移出当前群白名单，或查看状态 | — | 所有人 |
| `~agent.on` / `~agent.off` `[QQ号\|@用户]` | 把自己或别人加进/移出当前群白名单 | — | 操作自己：所有人；操作别人：群管或主人 |
| `~agent.status` / `~agent.stop` | 查看状态或中止当前轮次 | — | `stop` 默认群管或主人可用；超过 `agent_stop_open_after`（默认 10 秒）后所有人可用 |
| `~agent.context [clear\|summary]` | 查看、清空或总结当前上下文 | `~agent.context.clear` / `.summary` | 群里要群管或主人；私聊要主人 |
| `~agent.model [代码\|reload]` | 查看、切换或重新加载 `aiconfig` 里的模型 | `~agent.api` | 主人 |
| `~agent.func [en\|dis <名称> [时长]]` | 查看或临时开关某个 AI 工具 | `~agent.function` | 主人 |
| `~agent.profile [名称]` / `.add` / `.remove` / `.master` | 查看或修改全局人设和 `inject_master` | — | 查看：所有人；修改：主人 |
| `~批准Shell <请求ID>` / `~拒绝Shell <请求ID>` | 确认或拒绝 AI 申请执行的 Shell 命令 | — | 仅限同一聊天里发起请求的本人 |
| `~简儿记忆 [帮助\|状态\|开启\|关闭\|间隔\|立即生成\|列表\|删除\|清空\|恢复]` | 管理当前人设下的长期记忆 | — | 所有人 |

> 回复后缀只加在 AI 回复后面，不会影响 `ping`、群发、休眠这类普通命令的回复。

## 配置模型

模型文件放在 `aiconfig/<模型代码>.ai.json`，参考仓库里的 `aiconfig/example.ai.json`。文件名去掉 `.ai.json` 就是模型代码（比如 `aiconfig/grok.ai.json` 对应代码 `grok`）。

```json
{
  "FriendlyName": "example",
  "Model": "gemini-3.8-flash",
  "ResponseType": "Google GenerateContent",
  "ApiKey": "your-api-key",
  "BaseUrl": "https://api.example.invalid/",
  "Temperature": 0.7,
  "MaxTokens": 2000,
  "max_history_messages": 20,
  "max_history_chars": 24000,
  "SystemPromptMode": "auto",
  "ToolsEnabled": "auto"
}
```

### 支持的接口类型（`ResponseType`）

::: info 说明
NEXT 5 只支持下面这三种接口，**不再支持 Anthropic 接口**。第三方模型请填 OpenAI 兼容或 Gemini 接口。
:::

| `ResponseType` | 接口 | 图片 / 语音 / 视频 |
| --- | --- | --- |
| `OpenAI Chat Completions` | OpenAI `chat.completions` | 图片会转成 PNG/JPEG；支持的模型可听 MP3/WAV（其他音频会转 WAV）；不支持视频 |
| `OpenAI Responses` | OpenAI `responses`（不保存云端状态，本地自己管上下文） | 支持图片；语音先转文字（默认 `gpt-4o-mini-transcribe`，可用 `TranscriptionModel` 改）；视频最多抽 8 帧并转写音轨 |
| `Google GenerateContent` | `google-genai` SDK | 图片、语音、视频都原生支持 |

### 常用字段

- **`FriendlyName` / `Model` / `ApiKey` / `BaseUrl`**：显示名、模型名、Key 和接口地址。
- **`Temperature` / `MaxTokens` / `TopP`**：随机度（默认 `0.5`）、最大输出长度（默认 `1000`）、`TopP`（默认 `1`）。
- **`ToolsEnabled`**：`true`、`false` 或 `"auto"`（默认 `"auto"`）。遇到不支持工具调用的中转站会自动改成普通聊天，也兼容返回 DSML 格式工具调用的 DeepSeek 中转站。
- **`SystemPromptMode`**（仅 `OpenAI Chat Completions`）：默认 `"auto"`（官方 OpenAI / DeepSeek 走 `system` 角色，自定义中转会自动放在 `user` 开头免得人设被丢掉），也可以手动改成 `"system"` 或 `"user"`。
- **`ThinkingLevel`**：可选 `minimal`、`low`、`medium`、`high`。Gemini 3 调工具时默认用 `"medium"`，避免思考用光 `MaxTokens`。
- **`TranscriptionModel`**（仅 `OpenAI Responses`）：语音转文字模型，默认 `"gpt-4o-mini-transcribe"`。
- **`max_history_messages` / `max_history_chars`**：普通聊天最多带多少条历史（默认 `20`）和多少字（默认 `24000`，`0` 为不限）。Agent 模式会按模型上下文大小自动压缩，不认识的模型按 `32768` token 估算。
- **`if_return_none` / `RequestTimeoutSeconds` / `EndpointStyle` / `other` / `Extra_Body`**：模型空回复时的默认文案、请求超时秒数、接口风格，以及要额外附带给接口的参数。
- **媒体处理限制**：OpenAI 系列发图前会把动图截第一帧、缩到最长边不超过 `2048px`、大小不超过 `2 MiB`。音视频需要电脑上装有 `ffmpeg` 和 `ffprobe`，最长处理 `5` 分钟（视频最多抽 `8` 帧）。

## 人设与语音（TTS）

### 全局人设

人设写在 `data/jianer_ai/profiles.json`，用 `config.json -> others.agent_profile` 指定当前用哪一个：

```json
{
  "XingYu": {
    "prompt": "人设内容",
    "inject_master": true
  }
}
```

模板里可以用 `{self.bot_name}`、`{self.bot_name_en}`、`{self.event_user}`、`{self.event_user_id}`，也能用 `{agent_tools}`（可用工具名）和 `{agent_tools_info}`（可用工具简介）。切换人设时会先总结当前聊天内容，再换上新人设。

### 语音回复（EdgeTTS）

在 `config.json -> others.TTS` 里填音色、语速、音量和音高：

```json
"TTS": {
  "voiceColor": "zh-CN-XiaoyiNeural",
  "rate": "+0%",
  "volume": "+0%",
  "pitch": "+0Hz"
}
```

## 内容审核

可以在 `config.json -> others` 里配一个单独的审核模型：

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `content_moderation_enabled` | `false`（`config.example.json` 里是 `true`） | 发给主模型和调工具之前先审一遍 |
| `content_moderation_ai_reply_enabled` | `false` | AI 回复发出去之前再审一遍 |
| `content_moderation_model` | — | 审核模型代码（推荐 `OpenAI Chat Completions`、`Temperature: 0`、`ToolsEnabled: false`） |
| `content_moderation_timeout_seconds` | `30` | 单次审核超时（1~120 秒） |

审核超时、接口报错、附件格式不支持或判定违规时，都会拦截本轮回复，由审核模型按当前人设生成一句简短的拒绝文本（不加后缀，不写入历史和长期记忆，原有聊天记录会被替换为 `[内容已由安全审核隐藏]`）。

## `config.json -> others` 常用项

```json
{
  "default_mode": "grok",
  "agent_api_profile": "grok",
  "agent_profile": "XingYu",
  "agent_white": {
    "milky:123456:987654": ["111111"]
  },
  "agent_heartbeat": false,
  "agent_max_concurrency": 0,
  "agent_collector_max_buffer": 80,
  "agent_collector_keep_after_compress": 60,
  "agent_collector_max_summary_chars": 8000,
  "agent_core_idle_hours": 12,
  "agent_stop_perm": "any_admin",
  "agent_stop_open_after": 10,
  "agent_reply_cooldown_seconds": 30,
  "max_message_length": 3,
  "ai_reply_chunk_chars": 350
}
```

- 长期记忆的配置见 [长期记忆与控制台](/next5/memory)。
- 工具开关、浏览器、`bash`、Skills 和 MCP 见 [Agent 工具与扩展](/next5/ai-tools)。
