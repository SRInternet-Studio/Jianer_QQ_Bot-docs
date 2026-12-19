# Agent 工具与扩展

JianerAI 内置了一组工具，并支持 Agent Skills 与 MCP 服务。

## 工具开关与权限

一个工具是否可被调用，由以下条件决定：

1. **白名单 `config.json -> others.agent_allowed_tools`**：
   - 不配置：开放所有满足权限和场景条件的工具。
   - 配置为数组或逗号分隔字符串（如 `["web_search", "render_information_card"]`）：只开放清单内的工具；设为 `[]` 时关闭全部工具。
2. **临时禁用**：Bot 主人发送 `~agent.func dis <工具名> [时长]` 临时禁用，`~agent.func en <工具名>` 恢复。
3. **权限与场景**：
   - `perm` 分四级：`member` < `whitelist` < `any_admin` < `bot_owner`。
   - `required_privilege: true`：仅机器人管理员可触发。
   - `scenes`：限定在 `group`、`private` 或 `system` 场景使用。
   - `main_visible` / `sub_visible` / `system_visible`：控制工具对主对话、Sub-Agent、System Context 是否可见。
   - 协议能力：如需要发送图片的工具，仅在支持发图的协议下注册。

## 内置工具

### 日常、记忆、任务与跨会话

| 工具 | 作用 | 权限 / 场景 |
| --- | --- | --- |
| `get_current_time` | 获取当前时间 | `member` / 全部 |
| `calculate_expression` | 计算算术表达式 | `member` / 全部 |
| `get_current_user_profile` | 获取当前发言人资料（不能查询他人） | `member` / 全部 |
| `get_current_chat_info` | 获取当前群或私聊信息 | `member` / 全部 |
| `read_recent_chat` | 读取当前聊天最近消息（默认 20 条，最多 100 条） | `member` / 全部 |
| `search_current_chat` | 搜索当前聊天 90 天内的记录 | `member` / 全部 |
| `list_my_memories` / `create_my_memory` / `update_my_memory` | 查询、创建、更新当前用户或群的长期记忆 | `member` / 全部 |
| `mem_add` / `mem_query` / `mem_list` / `mem_del` | 直接操作长期记忆库 | `member` / 全部 |
| `task_add` / `task_remove` / `task_list` | 管理当前会话的任务列表 | `member` / 全部 |
| `content_read` / `content_search` | 分段读取或搜索过长的工具输出 | `member` / 全部 |
| `sticker_search` / `sticker_list` / `sticker_send` / `sticker_add` / `sticker_delete` | 搜索、发送、增删全局表情包（需 `agent_sticker_enabled: true`） | `member` / 仅 `group`、`private` |
| `context_list` / `context_status` / `context_read` / `context_send` / `context_request` / `context_reply` | 查看其他会话状态、跨会话发送消息 | `member` / 全部；Sub-Agent 不可见，`system` 可见 |
| `summary` / `switch_profile` | 总结上下文、切换人设 | `bot_owner` / 仅 `system`；主对话和 Sub-Agent 不可见 |

### 网页搜索（`web_search`）与以图搜文（`reverse_image_search`）

在根目录 `.env` 中配置（见 `.env.example`）：

| 变量 | 说明 |
| --- | --- |
| `WEB_SEARCH_PROVIDER` | `ddgs`（默认）、`deepseek`（需 `DEEPSEEK_API_KEY`）、`anysearch`（可匿名，或填写 `ANYSEARCH_API_KEY`） |
| `DDGS_BACKEND` | 默认 `bing`，另支持 `zhipu`、`bocha`、`bing_cn` 等 |
| `WEB_SEARCH_FALLBACK_BACKENDS` | DDGS 失败后依次尝试的后端，默认 `zhipu,bocha,bing_cn`，未配置 Key 的后端自动跳过 |
| `BING_VISUAL_SEARCH_KEY` / `SAUCENAO_API_KEY` | 以图搜文可选 Key；未配置 Bing Key 时依次尝试 Yandex / Google Lens / SauceNAO |

两个工具均为 `member` 权限。

### GitHub 仓库查看（`github_repository`）

只读访问 GitHub.com，可查看仓库信息、目录、文本文件、Commit、PR 与 Issue。公开仓库无需配置；在 `.env` 中设置 `GITHUB_TOKEN` 可提高请求额度、访问有权限的私有仓库并使用代码搜索。

### 信息卡出图（`render_information_card`）

仅在支持发送图片的协议下可用，包含 `render_html`（渲染 HTML/SVG，不执行 JS、不访问外网）与 `render_weather`（和风天气卡片）。Linux 需要安装中文字体（如 `fonts-noto-cjk`）。

### 和风天气（11 个只读工具）

在 `.env` 中配置以下四项后自动启用，未配置或私钥无效时自动跳过：

```dotenv
QWEATHER_API_HOST=your-api-host.qweatherapi.com
QWEATHER_PROJECT_ID=your-project-id
QWEATHER_CREDENTIAL_ID=your-credential-id
QWEATHER_PRIVATE_KEY_PATH=secrets/qweather-ed25519-private.pem
```

私钥为 PKCS#8 PEM 格式的 Ed25519 私钥。工具包括 `qweather_geo`、`qweather_weather`、`qweather_minutely`、`qweather_warning`、`qweather_indices`、`qweather_air_quality`、`qweather_time_machine`、`qweather_tropical_cyclone`、`qweather_ocean`、`qweather_solar_radiation`、`qweather_astronomy`。

## 平台 API 工具

`config.json -> others.agent_platform_api_enabled` 默认为 `true`，按当前协议注册对应工具（不开放任意 JSON action）：

- **通用**：`send_message`（全部）、`send_group_msg`（群聊）、`send_private_msg`（私聊）、`collected_send`（群聊/私聊）、`platform_command`（需管理员权限）。
- **协议专用**（均需管理员权限）：OneBot V11（38 个 `onebot_*`）、Milky 1.3（65 个 `milky_*`）、飞书（9 个 `lark_*`）。

`agent_platform_api_cross_conversation_admin_only`（默认 `true`）控制跨会话发消息是否仅限管理员。

## 浏览器（`web_browser`）

基于 Playwright Chromium，支持打开网页、读取页面元素、点击、输入、按键、滚动与等待。使用前需安装浏览器：

```bash
uv run python -m playwright install chromium
```

`config.json -> others` 相关配置：
- `agent_browser_enabled`（默认 `true`）、`agent_browser_headless`（默认 `true`）
- `agent_browser_profile_dir`（默认 `data/jianer_browser/profile`）
- `agent_browser_audit_path`（默认 `data/jianer_browser/audit.jsonl`）
- `agent_browser_max_pages`（默认与上限均为 `16`）、`agent_browser_idle_seconds`（默认 `900`）

::: warning 注意
`web_browser` 默认开启，所有用户共用同一份浏览器 Profile（Cookie 与登录状态跨用户、跨重启保留），也不拦截 `localhost`、内网地址与 `file://`。不需要时将 `agent_browser_enabled` 设为 `false`。
:::

## 命令行工具（`bash`）

默认开启（`agent_bash_enabled: true`），仅机器人管理员可用，且每次执行都需要确认：

1. AI 调用 `bash` 时，机器人将完整命令、工作目录和 `<请求ID>` 发送到当前聊天。
2. 同一聊天中发起请求的本人发送 `~批准Shell <请求ID>` 后才会执行；`~拒绝Shell <请求ID>`、超时（`agent_bash_approval_timeout_seconds`，默认 `120` 秒，范围 5~600）或他人插话都会取消。
3. 单条命令的执行超时由 `agent_bash_command_timeout_seconds` 控制（默认 `60` 秒，范围 1~300）。

## Sub-Agent、Skills 与 MCP

### Sub-Agent

默认开启（`agent_subagent_enabled: true`），最多同时存在 3 个持久子代理（数据位于 `data/jianer_ai/agent/subagents/`）。主对话通过 `sub_create`、`sub_feed`、`sub_status`、`sub_list`、`sub_destroy`、`sub_reply` 管理，子代理通过 `sub_report` 回报结果。

相关配置（`config.json -> others`）：
- `agent_subagent_max_concurrency`（默认 `3`，范围 1~8）
- `agent_subagent_timeout_seconds`（默认 `300`，范围 5~1800）
- `agent_subagent_allowed_tools`（可选，限制子代理可用的工具）
- `agent_subagent_can_send_message`（默认 `false`）、`agent_subagent_can_mutate`（默认 `false`）

### Agent Skills

默认开启（`agent_skills_enabled: true`），扫描 `.agents/skills/`（可通过 `agent_skills_dirs` 修改，单文件大小上限 `agent_skills_max_file_bytes` 默认 `65536` 字节）：

```text
.agents/skills/
  code-review/
    SKILL.md
    references/checklist.md
```

`SKILL.md` 开头用 YAML 声明 `name`（需与目录名一致）和 `description`。模型默认只看到名称与简介，需要时通过 `list_agent_skills`、`load_agent_skill`、`read_agent_skill_resource` 读取，读取范围限定在技能目录内。

### MCP 服务

在 `config.json -> others` 中将 `agent_mcp_enabled` 设为 `true`，并在 `agent_mcp_servers` 中配置 `stdio` 或 `streamable_http` 服务：

```json
{
  "agent_mcp_enabled": true,
  "agent_mcp_servers": {
    "docs": {
      "transport": "stdio",
      "command": "uvx",
      "args": ["--from", "example-mcp-server", "example-mcp-server"]
    },
    "internal_api": {
      "transport": "streamable_http",
      "url": "https://mcp.example.invalid/mcp",
      "headers": { "Authorization": "Bearer your-token" },
      "mutating_tools": ["update_item"]
    }
  }
}
```

接入后的工具命名为 `mcp_<server名>_<工具名>`，默认视为只读；有写入副作用的工具需列入 `mutating_tools`。如果配置了 `agent_allowed_tools` 白名单，需要把对应的 `mcp_*` 工具名加进去。

在自己的插件中为 JianerAI 添加工具，见 [扩展 JianerAI](/next5/dev/jianerai-extensions)。
