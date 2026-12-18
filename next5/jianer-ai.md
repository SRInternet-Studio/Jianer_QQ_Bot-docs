# JianerAI 对话与模型

JianerAI（`jianerbot-plugin-jianer-ai`）是简儿 NEXT 5 的核心 AI 对话与 Agent 插件，提供多模型接入、持久上下文（Main / System Context）、消息缓冲合并（Collector）、全局人设、EdgeTTS 语音、回复后缀、表情包库、可选内容审核以及长期记忆接入。

工具与扩展能力（联网搜索、天气、浏览器、Sub-Agent、Skills、MCP 等）见 [Agent 工具与扩展](/next5/ai-tools)。

---

## 触发规则

- **群聊（按白名单生效）**：
  - 未配置白名单的群**不会缓存**普通消息；但如果群内成员直接 `@机器人`，仍会立即触发一次回复。
  - 已配置白名单的群中，白名单成员发言会进入 **Collector** 缓冲合并（默认 5~16 秒，若处于回复冷却期则仅作背景记录）；被 `@机器人` 时跳过等待，连同缓存消息一并立即处理。
  - 非白名单成员的消息仅作为被动背景记录进已启用群的缓存，不会主动触发回复。
- **私聊**：自动处理。Bot 主人（`owner`）立即响应，其他用户经 Collector 缓冲（若处于冷却期则等待冷却结束）。
- **群通知**：仅在私聊或已配置白名单的群中接收；默认进入缓冲，戳一戳（`NotifyEvent`）或 Bot 消息被撤回时立即触发。
- **命令前缀**：以 `reminder`（默认 `~`）开头的消息走命令解析，不进入 AI 对话。
- **黑名单**：`config.black_list` 中的群会被 JianerAI 拒绝处理，不影响其他业务插件。
- **飞书**：支持私聊与群内 `@` 提及，不支持 QQ 风格的合并转发。

---

## 常用命令

以下示例以默认命令前缀 `~` 为准；如修改了 `config.json -> others.reminder`，请替换为对应前缀。

| 命令 | 说明 | 兼容别名 | 权限要求 |
| --- | --- | --- | --- |
| `~模型菜单` | 查看当前与可用模型列表 | `~ai管理菜单` | 所有人 |
| `~切换模型 [代码]` | 切换全局 Agent 模型 | `~切换AI` | Bot 管理员 |
| `~人设` | 查看可用全局人设与用法 | `~角色扮演` | 所有人 |
| `~切换人设 [名称]` | 切换全局人设 | `~切换角色` | Bot 管理员 |
| `~添加人设 [名称] [简介] : [原文]` | 添加全局人设 | `~添加预设` | Bot 管理员 |
| `~删除人设 [名称]` | 删除全局人设（不可删除当前使用项） | `~删除预设` | Bot 管理员 |
| `~重载人设 [名称]` | 从原始模板重新加载人设 | `~重建人格` | Bot 管理员 |
| `~人设 迁移 [强制]` | 将原始模板导入 `profiles.json` | `~人格 迁移` | Bot 管理员 |
| `~设置全局后缀 <后缀>` / `~删除全局后缀` | 管理所有会话的 AI 回复后缀 | — | Bot 管理员 |
| `~设置特定后缀 <后缀>` / `~删除特定后缀` | 管理当前账号的 AI 回复后缀 | — | 所有人 |
| `~TTS [开启\|关闭\|状态]` | 开关语音回复（群聊默认开，私聊默认关） | `~更改TTS状态` | 所有人 |
| `~偷表情 [关键词]` | 收藏当前或引用图片到全局表情包库 | `~表情包 添加 [关键词]` | 所有人 |
| `~表情包 [状态\|列表 页码\|查看 编号]` | 查看全局表情包库 | — | 所有人 |
| `~表情包 删除 <编号>` | 从全局表情包库删除指定条目 | — | Bot 管理员 |
| `~清空上下文` | 清空当前会话 Main Context 与短期历史 | `~重置上下文`、`~注销` | 群聊需群管或 Bot 管理员；私聊所有人 |
| `~Agent [开启\|关闭\|状态\|工具\|子代理]` | 将自己加入/移出当前群白名单，或查看状态、工具与 Sub-Agent | — | 所有人 |
| `~agent.on` / `~agent.off` `[QQ号\|@用户]` | 加入/移出当前群白名单（不带目标时操作自己） | — | 操作自己：所有人；操作他人：群管或 Bot 主人 |
| `~agent.status` / `~agent.stop` | 查看状态或中止当前处理 | — | `stop` 默认需群管或 Bot 主人；超过 `agent_stop_open_after`（默认 10 秒）后所有人可用 |
| `~agent.context [clear\|summary]` | 查看、清空或总结当前会话上下文 | `~agent.context.clear` / `.summary` | 群聊需群管或 Bot 主人；私聊需 Bot 主人 |
| `~agent.model [代码\|reload]` | 查看、切换或重载 `aiconfig` 模型 | `~agent.api` | Bot 主人 |
| `~agent.func [en\|dis <名称> [时长]]` | 查看或临时启禁用 Agent 工具 | `~agent.function` | Bot 主人 |
| `~agent.profile [名称]` / `.add` / `.remove` / `.master` | 查看或管理全局人设与 `inject_master` | — | 查看：所有人；修改：Bot 主人 |
| `~批准Shell <请求ID>` / `~拒绝Shell <请求ID>` | 审批 `bash` 工具发起的命令 | — | 仅限同一会话内发起该请求的原发言人 |
| `~简儿记忆 [帮助\|状态\|开启\|关闭\|间隔\|立即生成\|列表\|删除\|清空\|恢复]` | 管理当前角色下的长期记忆 | — | 所有人 |

> 回复后缀仅在 AI 回复路径生效，不会修改 `ping`、群发、休眠等宿主消息。

---

## AI 模型配置

模型配置文件放在 `aiconfig/<模型代码>.ai.json`（参考仓库中的 `aiconfig/example.ai.json`）。文件名去掉 `.ai.json` 即为模型代码（例如 `aiconfig/grok.ai.json` 对应代码 `grok`）。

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

### 支持的协议（`ResponseType`）

::: info 协议说明
NEXT 5 仅支持以下三种协议，**Anthropic 协议已不再支持**。如需接入第三方模型，请使用对应的 OpenAI 兼容或 Google GenAI 接口。
:::

| `ResponseType` | 对应接口 | 附件处理能力 |
| --- | --- | --- |
| `OpenAI Chat Completions` | OpenAI `chat.completions` | 图片统一转静态 PNG/JPEG；支持音频的模型可读 MP3/WAV（其余音频自动转 WAV）；不支持视频 |
| `OpenAI Responses` | OpenAI `responses`（固定 `store: false`，本地维护上下文） | 图片；语音经转写接口处理（默认 `gpt-4o-mini-transcribe`，可用 `TranscriptionModel` 覆盖）；视频最多抽 8 帧并转写音轨 |
| `Google GenerateContent` | `google-genai` SDK | 原生支持图片、语音与视频 |

### 常用模型字段

- **`FriendlyName` / `Model` / `ApiKey` / `BaseUrl`**：显示名称、模型 ID、接口密钥与基础地址。
- **`Temperature` / `MaxTokens` / `TopP`**：采样温度（默认 `0.5`）、最大输出 Token（默认 `1000`）与核采样（默认 `1`）。
- **`ToolsEnabled`**：`true`、`false` 或 `"auto"`（默认 `"auto"`）。中转网关明确拒绝 `tools` 参数时会自动降级为普通对话；同时兼容返回 DSML 文本工具调用的 DeepSeek 中转站。
- **`SystemPromptMode`**（仅 `OpenAI Chat Completions`）：默认 `"auto"`（官方 OpenAI / DeepSeek 地址使用标准 `system` role，自定义中转自动改为 `user` 前缀防止丢失人设）；可强制设为 `"system"` 或 `"user"`。
- **`ThinkingLevel`**：可选 `minimal`、`low`、`medium`、`high`。Gemini 3 在包含工具的回合中默认使用 `"medium"`，避免高思考预算耗尽较小的 `MaxTokens`。
- **`TranscriptionModel`**（仅 `OpenAI Responses`）：语音转写模型，默认 `"gpt-4o-mini-transcribe"`。
- **`max_history_messages` / `max_history_chars`**：普通对话历史条数上限（默认 `20`）与字符上限（默认 `24000`，`0` 为不限）。HypeR Agent 模式会根据当前模型上下文窗口自动计算压缩预算，未知模型按 `32768` token 保守估算。
- **`if_return_none` / `RequestTimeoutSeconds` / `EndpointStyle` / `other` / `Extra_Body`**：空回复兜底文案、单次请求超时（秒）、接口风格覆写以及透传给接口的额外参数字典。
- **图片与音视频预处理**：OpenAI 系列发图前会使用 Pillow 归一化（动图取首帧、最长边不超过 `2048px`、单张不超过 `2 MiB`）。音视频处理依赖系统 `ffmpeg` 与 `ffprobe`，语音与视频时长上限为 `5` 分钟（视频最多抽取 `8` 帧）。

---

## 全局人设与 TTS

### 全局人设

全局人设存储在 `data/jianer_ai/profiles.json`，由 `config.json -> others.agent_profile` 指定当前生效项：

```json
{
  "XingYu": {
    "prompt": "原始人设模板全文",
    "inject_master": true
  }
}
```

模板中除 `{self.bot_name}`、`{self.bot_name_en}`、`{self.event_user}`、`{self.event_user_id}` 外，还支持按当前轮次动态生成的 `{agent_tools}`（可用工具名列表）与 `{agent_tools_info}`（可用工具简要目录）。切换人设时，System Context 会先总结已加载的 Main Context 再更新提示词。

### TTS 语音合成

在 `config.json -> others.TTS` 中配置音色、语速、音量与音高（基于 EdgeTTS）：

```json
"TTS": {
  "voiceColor": "zh-CN-XiaoyiNeural",
  "rate": "+0%",
  "volume": "+0%",
  "pitch": "+0Hz"
}
```

---

## 内容审核

可选的旁路内容审核机制，配置在 `config.json -> others`：

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `content_moderation_enabled` | `false`（`config.example.json` 中为 `true`） | 是否开启请求前置审核（在主模型与任何工具之前运行） |
| `content_moderation_ai_reply_enabled` | `false` | 是否在主模型回复（含后缀）发出前再次审核 |
| `content_moderation_model` | — | 审核模型代码（开启审核时必填，推荐 `OpenAI Chat Completions`、`Temperature: 0`、`ToolsEnabled: false`） |
| `content_moderation_timeout_seconds` | `30` | 单次审核超时（1~120 秒） |

审核遵循 **fail closed** 策略：超时、接口故障、附件格式不受审核模型支持或命中违规时都会拦截本轮，并由审核模型按当前人设生成简短拒绝文本（不套用后缀，不写入短期历史和长期记忆，已记录的原聊天内容替换为 `[内容已由安全审核隐藏]`）。审核放行时，发给主模型的请求保持原样。

---

## `config.json -> others` 核心配置参考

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

- 长期记忆相关配置见 [长期记忆与控制台](/next5/memory)。
- 工具开关、白名单、`web_browser`、`bash` 与 MCP 配置见 [Agent 工具与扩展](/next5/ai-tools)。
