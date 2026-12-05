# Agent 工具与扩展

JianerAI 在 HypeR Agent 运行时下通过统一的 `ToolRegistry` 向模型提供工具，并支持通过白名单、`~Agent 工具`、Agent Skills 和 MCP Server 灵活扩展。

## 工具白名单与控制

在 `config.json -> others` 中通过 `agent_allowed_tools` 控制可暴露给模型的工具范围：

- **未配置**：允许全部默认放行的内置工具。
- **配置为数组或逗号分隔字符串**（如 `["web_search", "render_information_card", "create_my_memory"]`）：只开放清单中的工具；设为空数组 `[]` 则不向模型暴露任何工具。
- 群聊中还可通过 `~Agent 工具` 或 `~agent.func` 在运行期动态查看与禁用特定工具。

---

## 内置信息与查询工具

### 1. 基础与会话工具

- 当前时间、安全算术、当前发言人资料与会话资料。
- 当前会话聊天检索：`read_recent_chat`（默认 20 条、最多 100 条）、`search_current_chat`（仅限当前会话 90 天内记录，不会跨群/跨私聊读取）。
- 长期记忆工具：`list_my_memories`、`create_my_memory`、`update_my_memory`（`create_my_memory` / `update_my_memory` 属于 `ToolRisk.MUTATING`）。
- 跨会话 Context 工具：`context_list`、`context_status`、`context_read`、`context_send`、`context_request`、`context_reply`、`summary`、`switch_profile`。

### 2. 网页搜索（`web_search`）与以图搜文（`reverse_image_search`）

在仓库根目录 `.env` 中配置：

| 变量 | 可选值 / 说明 |
| --- | --- |
| `WEB_SEARCH_PROVIDER` | `ddgs`（默认）、`deepseek`（需 `DEEPSEEK_API_KEY`）、`anysearch`（支持匿名或配 `ANYSEARCH_API_KEY`） |
| `DDGS_BACKEND` | 默认 `bing`（`ddgs` 9.16+ 无内置 Bing 时自动改用直连 Bing 客户端），也支持 `zhipu`、`bocha`、`bing_cn` 等 |
| `WEB_SEARCH_FALLBACK_BACKENDS` | DDGS 超时或报错后的回退链，默认 `zhipu,bocha,bing_cn`（需对应 `ZHIPUAI_API_KEY` / `BOCHA_API_KEY`） |
| `BING_VISUAL_SEARCH_KEY` / `SAUCENAO_API_KEY` | `reverse_image_search` 可选 Key；未配 Key 的 Bing 自动跳过，继续尝试 Yandex / Google Lens / SauceNAO |

> `web_search`、`reverse_image_search` 均禁止访问本地/内网图片 URL 并限制下载大小；默认回答不展示链接，仅在用户明确要求来源时附带完整 URL。

### 3. GitHub 仓库读取（`github_repository`）

只读访问 GitHub.com REST API，支持查看仓库概况、目录结构、UTF-8 文本文件、Commit、PR 与 Issue。公开仓库可匿名访问；在 `.env` 配置 `GITHUB_TOKEN` 可提升额度、访问授权私有仓库并启用代码搜索。

### 4. 信息卡制图（`render_information_card`）

当适配器支持 `SEND_IMAGE` 时提供，包含 `render_html`（禁用 JS 与外网请求的安全 HTML/SVG 渲染）与 `render_weather`（和风天气卡片模板）。生成 PNG 直接发送后自动删除临时文件。Linux 需安装 `fonts-noto-cjk`。

### 5. 和风天气（11 个只读工具）

在 `.env` 中配置以下四项后自动注册（未配或私钥无效时安全跳过）：

```dotenv
QWEATHER_API_HOST=your-api-host.qweatherapi.com
QWEATHER_PROJECT_ID=your-project-id
QWEATHER_CREDENTIAL_ID=your-credential-id
QWEATHER_PRIVATE_KEY_PATH=secrets/qweather-ed25519-private.pem
```

私钥需为 PKCS#8 PEM 格式的 Ed25519 私钥。工具列表：`qweather_geo`、`qweather_weather`、`qweather_minutely`、`qweather_warning`、`qweather_indices`、`qweather_air_quality`、`qweather_time_machine`、`qweather_tropical_cyclone`、`qweather_ocean`、`qweather_solar_radiation`、`qweather_astronomy`。

---

## 平台 API 工具

当 `agent_platform_api_enabled` 为 `true`（默认）时，按当前协议静态注册对应 API 工具（不开放任意 JSON 透传）：

- **通用消息**：`send_group_msg`、`send_private_msg`、`collected_send`、`send_message`、`platform_command`。
- **协议专用**：OneBot V11（38 个 `onebot_*`）、Milky 1.3（65 个 `milky_*`）、飞书（9 个 `lark_*`）。

> 读写类平台 API 需要群管理员或机器人管理员权限；`agent_platform_api_cross_conversation_admin_only`（默认 `true`）控制跨会话发消息仅限机器人管理员。

---

## 受控浏览器

工具名 `web_browser`，基于 Playwright Chromium，支持打开网页、元素快照、点击、输入、滚动等操作。使用前需安装浏览器：

```bash
uv run python -m playwright install chromium
```

常用配置（`config.json -> others`）：
- `agent_browser_enabled`（默认 `true`）、`agent_browser_headless`（默认 `true`）
- `agent_browser_profile_dir`（默认 `data/jianer_browser/profile`）
- `agent_browser_audit_path`（默认 `data/jianer_browser/audit.jsonl`）
- `agent_browser_max_pages`（默认/上限 `16`）、`agent_browser_idle_seconds`（默认 `900`）

::: warning 安全提醒
`web_browser` 默认启用且对表单提交等外部操作不作二次确认：
1. 所有 Agent 用户**共享同一份持久 Chromium Profile**（Cookie 与登录态跨用户、跨重启共享）。
2. 浏览器不拦截 `localhost`、内网 IP 与 `file://` 地址。
3. 请勿在群聊发送密码；如不需要浏览器能力，请将 `agent_browser_enabled` 设为 `false`。
:::

---

## 管理员 Shell 工具（`bash`）

`bash` 工具（默认 `agent_bash_enabled: true`）**仅对机器人管理员开放**，且每次执行必须人工确认：

1. 模型调用 `bash` 时，机器人会把完整命令、工作目录与 `<请求ID>` 发到当前会话。
2. 只有同一会话的原发言人发送 `~批准Shell <请求ID>`（前缀随 `reminder` 变化）才会执行；`~拒绝Shell <请求ID>`、超时（默认 `120` 秒）或他人插话都会取消。

---

## Sub-Agent、Skills 与 MCP

### 持久 Sub-Agent

默认启用（`agent_subagent_enabled: true`），最多创建 3 个持久子代理（数据保存在 `data/jianer_ai/agent/subagents/`），支持通过 `sub_create`、`sub_feed`、`sub_status`、`sub_list`、`sub_destroy`、`sub_report`、`sub_reply` 协作，并按来源会话隔离所有权（仅 `bot_owner` 可跨会话管理）。

### Agent Skills

默认启用（`agent_skills_enabled: true`），自动扫描 `.agents/skills/`（可通过 `agent_skills_dirs` 修改）：

```text
.agents/skills/
  code-review/
    SKILL.md
    references/checklist.md
```

`SKILL.md` 需在 YAML frontmatter 中声明 `name`（需与目录名一致）和 `description`。模型先看到名称与简介，按需调用 `load_agent_skill` / `read_agent_skill_resource` 读取（路径严格限制在技能目录内）。

### MCP Server

在 `config.json -> others` 中将 `agent_mcp_enabled` 设为 `true`，并在 `agent_mcp_servers` 中配置可信的 `stdio` 或 `streamable_http` 服务：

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
      "headers": { "Authorization": "Bearer ..." },
      "mutating_tools": ["update_item"]
    }
  }
}
```

接入后的工具以 `mcp_<server名>_<工具名>` 注册，默认视为只读；有副作用的工具需声明在对应 server 的 `mutating_tools` 中，若开启 `agent_allowed_tools` 需显式加入白名单。

### 其他插件导出工具

如需在自定义 JianerCore 插件中向 JianerAI 注册工具，参见[插件开发指南](/next5/plugin-dev#向-jianerai-注册-agent-工具)。
