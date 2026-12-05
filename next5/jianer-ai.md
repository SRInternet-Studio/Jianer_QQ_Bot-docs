# JianerAI 对话与模型

JianerAI（`jianerbot-plugin-jianer-ai`）是简儿 NEXT 5 的核心 AI 插件，基于 HypeR 风格事件管线，提供多模型对话、持久上下文（Main / System Context）、消息缓冲合并（Collector）、全局人设、EdgeTTS 语音、回复后缀、可选内容审核以及长期记忆接入。

工具与扩展能力（联网搜索、天气、浏览器、Sub-Agent、Skills、MCP 等）详见 [Agent 工具与扩展](/next5/ai-tools)。

---

## 触发规则

- **群聊（按白名单生效）**：
  - 未配置白名单的群**不会缓存**普通消息。
  - 白名单成员发言进入 **Collector** 缓冲合并（默认 5~16 秒）；被 `@机器人` 时跳过等待，立即连同缓存消息一并处理。
  - 非白名单成员的消息仅作为不可执行背景记录进已启用群的缓存，不主动触发回复。
- **私聊**：自动处理。Bot 主人立即响应，其他用户经 Collector 缓冲。
- **群通知**：默认进入缓冲，戳一戳或 Bot 消息被撤回时立即触发。
- **命令前缀**：以 `reminder`（默认 `~`）开头的消息走命令解析，不进入对话。
- **黑名单**：`config.black_list` 仅限制 JianerAI，不影响其他业务插件。
- **飞书**：支持私聊与群内 `@` 提及，不支持 QQ 风格的合并转发。

---

## 常用命令

| 命令 | 说明 | 兼容旧别名 |
| --- | --- | --- |
| `~模型菜单` / `~切换模型 [代码]` | 查看或切换全局 Agent 模型 | `~ai管理菜单`、`~切换AI` |
| `~人设` / `~切换人设 [名称]` | 查看或切换全局人设 | `~角色扮演`、`~切换角色` |
| `~添加人设 [名称] [简介] : [原文]` | 添加全局人设 | — |
| `~删除人设 [名称]` / `~重载人设 [名称]` | 删除或重载人设（`~人设 迁移` 导入旧模板） | — |
| `~简儿记忆 [帮助\|状态\|开启\|关闭\|间隔\|立即生成\|列表\|删除\|清空\|恢复]` | 管理长期记忆 | — |
| `~设置全局后缀` / `~删除全局后缀` | 管理所有会话的 AI 回复后缀 | — |
| `~设置特定后缀` / `~删除特定后缀` | 管理当前会话的 AI 回复后缀 | — |
| `~TTS [开启\|关闭\|状态]` | 开关语音回复（群聊默认开，私聊默认关） | — |
| `~Agent [开启\|关闭\|状态\|工具\|子代理]` | 管理当前群白名单、工具状态与 Sub-Agent | — |
| `~清空上下文` | 清空当前会话 Main Context | `~注销`、`~重置上下文` |
| `~agent.<on\|off\|status\|stop\|profile\|context\|func\|model>` | HypeR 风格快捷命令（如 `~agent.context.summary`、`~agent.stop`） | — |

> 回复后缀只在 AI 回复路径生效，不会修改 `ping`、群发、休眠等宿主消息。

---

## AI 模型配置

模型配置放在 `aiconfig/<模型代码>.ai.json`（可参考仓库中的 `aiconfig/example.ai.json`）。文件名去掉 `.ai.json` 即为模型代码（例如 `aiconfig/grok.ai.json` 对应代码 `grok`）。

```json
{
  "FriendlyName": "Gemini",
  "Model": "gemini-3.8-flash",
  "ResponseType": "Google GenerateContent",
  "ApiKey": "your-api-key",
  "BaseUrl": "https://generativelanguage.googleapis.com",
  "Temperature": 0.5,
  "MaxTokens": 2000,
  "ToolsEnabled": "auto"
}
```

### 支持的协议（`ResponseType`）

::: info 协议说明
NEXT 5 目前仅支持以下三种协议，**Anthropic 协议已不再支持**。若要接入第三方模型，请使用对应的 OpenAI 兼容或 Google GenAI 网关。
:::

| `ResponseType` | 对应接口 | 附件处理能力 |
| --- | --- | --- |
| `OpenAI Chat Completions` | OpenAI `chat.completions` | 图片统一转静态 PNG/JPEG；支持音频的模型可读 MP3/WAV（其余音频自动转 WAV）；不支持视频 |
| `OpenAI Responses` | OpenAI `responses`（固定 `store: false`，本地维护上下文） | 图片；语音经转写接口处理（默认 `gpt-4o-mini-transcribe`，可用 `TranscriptionModel` 覆盖）；视频最多抽 8 帧并转写音轨 |
| `Google GenerateContent` | `google-genai` SDK | 原生支持图片、语音与视频 |

### 常用模型参数

- **`ToolsEnabled`**：`true`、`false` 或 `"auto"`。中转网关明确拒绝 `tools` 参数时会自动降级为普通对话；也兼容返回 DSML 文本工具调用的 DeepSeek 中转站。
- **`SystemPromptMode`**（仅 `OpenAI Chat Completions`）：默认 `auto`（官方 OpenAI / DeepSeek 地址用标准 `system` role，第三方中转站自动改为 `user` 前缀防丢人设）；可强制设为 `"system"` 或 `"user"`。
- **`ThinkingLevel`**：Gemini 3 在工具回合下默认使用 `"medium"`，避免高思考耗尽较小的 `MaxTokens`；可显式设 `minimal` / `low` / `medium` / `high`。
- **图片与音视频预处理**：OpenAI 系列发图前会使用 Pillow 归一化（动图取首帧、最长边限制 2048px、单张 ≤ 2 MiB）。音视频依赖系统 `ffmpeg` 与 `ffprobe`（单视频上限 20 MiB、5 分钟）。
- **历史截断与上下文预算**：普通对话支持 `max_history_messages` 与 `max_history_chars`（默认 `24000`，`0` 不限）；HypeR Agent 模式会自动按当前模型元数据窗口计算压缩预算，未知模型按 32768 token 保守估算。

---

## 全局人设与 TTS

### 全局人设

全局人设存储在 `data/jianer_ai/profiles.json`，由 `config.json -> others.agent_profile` 指定当前项：

```json
{
  "XingYu": {
    "prompt": "原始人设模板全文",
    "inject_master": true
  }
}
```

模板内除 `{self.bot_name}`、`{self.bot_name_en}`、`{self.event_user}`、`{self.event_user_id}` 外，还支持按当前轮次动态生成的 `{agent_tools}` 与 `{agent_tools_info}`。切换人设时，System Context 会先总结已加载的 Main Context 再更新提示词。

### TTS 语音合成

在 `config.json -> others.TTS` 中配置音色、语速、音量和音高（基于 EdgeTTS）：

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
| `content_moderation_enabled` | `false`（示例为 `true`） | 是否开启请求前置审核（在主模型与任何工具之前运行） |
| `content_moderation_ai_reply_enabled` | `false` | 是否在主模型回复（含后缀）发出前再次审核 |
| `content_moderation_model` | — | 审核模型代码（推荐 `OpenAI Chat Completions`、`Temperature: 0`、`ToolsEnabled: false`） |
| `content_moderation_timeout_seconds` | `30` | 单次审核超时（1~120 秒） |

审核遵循 **fail closed** 策略：超时、接口故障、附件格式不受审核模型支持或命中违规时都会拦截本轮，并由审核模型模仿当前人设生成简短拒绝文本（不套用后缀，不写入短期历史和长期记忆，已记录的原聊天替换成 `[内容已由安全审核隐藏]`）。审核放行时，发给主模型的请求保持原样。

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
  "max_message_length": 3,
  "ai_reply_chunk_chars": 350
}
```

- 长期记忆相关配置见[长期记忆与控制台](/next5/memory)。
- 工具开关、白名单、`web_browser`、`bash` 与 MCP 配置见[Agent 工具与扩展](/next5/ai-tools)。
