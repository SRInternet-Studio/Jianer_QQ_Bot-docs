# Agent 工具与扩展

JianerAI 通过统一的 `ToolRegistry` 向模型注册和过滤工具，并支持通过配置白名单、`~agent.func`、Agent Skills 和 MCP Server 进行控制与扩展。

## 工具过滤与权限机制

工具是否向模型暴露，由以下条件共同决定：

1. **工具白名单（`config.json -> others.agent_allowed_tools`）**：
   - 未配置：开放全部满足权限与场景条件的内置工具。
   - 配置为数组或逗号分隔字符串（如 `["web_search", "render_information_card", "create_my_memory"]`）：仅开放清单中的工具；设为空数组 `[]` 时不向模型暴露任何工具。
2. **运行期禁用表（`agent_func_disabled`）**：Bot 主人可通过 `~agent.func dis <名称> [时长]` 临时禁用工具，或通过 `~agent.func en <名称>` 恢复。
3. **角色可见性与权限**：
   - `perm` 分级：`member` < `whitelist` < `any_admin` < `bot_owner`。
   - `required_privilege: true`：仅限机器人管理员（privileged actor）调用。
   - `scenes`：限制工具仅在 `group`、`private` 或 `system` 场景生效。
   - `main_visible` / `sub_visible` / `system_visible`：控制工具对主代理、Sub-Agent 还是 System Context 可见。
   - `required_capabilities` / `supported_protocols`：按当前协议或连接能力动态过滤（例如需要 `SEND_IMAGE`）。

---

## 内置工具清单

### 1. 基础、记忆、任务与会话工具

| 工具 | 说明 | 权限 / 场景 / 备注 |
| --- | --- | --- |
| `get_current_time` | 获取机器人主机当前时区时间 | `member` / 全场景 |
| `calculate_expression` | 安全计算基础算术表达式 | `member` / 全场景 |
| `get_current_user_profile` | 获取当前发言人资料（不可跨用户） | `member` / 全场景 |
| `get_current_chat_info` | 获取当前群或私聊会话信息 | `member` / 全场景 |
| `read_recent_chat` | 读取当前会话最近聊天（默认 20，最多 100 条） | `member` / 全场景（仅当前会话） |
| `search_current_chat` | 搜索当前会话 90 天内聊天记录 | `member` / 全场景（仅当前会话） |
| `list_my_memories` / `create_my_memory` / `update_my_memory` | 读取、创建或更新当前角色对当前用户/群的长期记忆 | `member` / 全场景（写操作为 `MUTATING`） |
| `mem_add` / `mem_query` / `mem_list` / `mem_del` | 直接读写或检索 `memorix` 长期记忆 | `member` / 全场景（增删为 `MUTATING`） |
| `task_add` / `task_remove` / `task_list` | 管理当前 Agent Context 任务列表 | `member` / 全场景 |
| `content_read` / `content_search` | 分段读取或检索超长工具输出缓存 | `member` / 全场景 |
| `sticker_search` / `sticker_list` / `sticker_send` / `sticker_add` / `sticker_delete` | 检索、发送或管理全局表情包库（需 `agent_sticker_enabled: true`） | `member` / 仅 `group` 与 `private`（`add`/`delete` 为 `MUTATING`，`send` 为 `PRESENTATION`） |
| `context_list` / `context_status` / `context_read` / `context_send` / `context_request` / `context_reply` | 跨会话 Context 查看与消息协作 | `member` / 全场景 / `sub_visible: false`、`system_visible: true` |
| `summary` / `switch_profile` | 由 System Context 总结 Main Context 或全局切换人设 | `bot_owner` / 仅 `system` 场景 / `main_visible: false`、`sub_visible: false`、`system_visible: true` |

### 2. 网页搜索（`web_search`）与以图搜文（`reverse_image_search`）

在仓库根目录 `.env` 中配置（参考 `.env.example`）：

| 变量 | 说明 |
| --- | --- |
| `WEB_SEARCH_PROVIDER` | `ddgs`（默认）、`deepseek`（需 `DEEPSEEK_API_KEY`）、`anysearch`（支持匿名或配 `ANYSEARCH_API_KEY`） |
| `DDGS_BACKEND` | 默认 `bing`（`ddgs` 无内置 Bing 时自动改用直连 Bing 客户端），另支持 `zhipu`、`bocha`、`bing_cn` 等 |
| `WEB_SEARCH_FALLBACK_BACKENDS` | DDGS 超时或报错后的回退链，默认 `zhipu,bocha,bing_cn`（未配对应 Key 的付费后端自动跳过） |
| `BING_VISUAL_SEARCH_KEY` / `SAUCENAO_API_KEY` | `reverse_image_search` 可选 Key；未配 Key 的 Bing 自动跳过，继续尝试 Yandex / Google Lens / SauceNAO |

> `web_search` 与 `reverse_image_search` 均为 `member` 权限、全场景可用；禁止访问本地/内网图片 URL 并限制下载大小。

### 3. GitHub 仓库读取（`github_repository`）

只读访问 GitHub.com REST API，支持查看仓库概况、目录结构、UTF-8 文本文件、Commit、PR 与 Issue。公开仓库可匿名访问；在 `.env` 配置 `GITHUB_TOKEN` 可提升额度、访问授权私有仓库并启用代码搜索。

### 4. 信息卡制图（`render_information_card`）

仅当当前适配器支持 `SEND_IMAGE` 能力时可用，包含 `render_html`（禁用 JS 与外网请求的安全 HTML/SVG 渲染）与 `render_weather`（和风天气卡片模板）。生成 PNG 直接发送后自动清理临时文件。Linux 环境需安装中文字体（如 `fonts-noto-cjk`）。

### 5. 和风天气（11 个只读工具）

在 `.env` 中配置以下四项后自动注册，未配置或私钥无效时自动跳过：

```dotenv
QWEATHER_API_HOST=your-api-host.qweatherapi.com
QWEATHER_PROJECT_ID=your-project-id
QWEATHER_CREDENTIAL_ID=your-credential-id
QWEATHER_PRIVATE_KEY_PATH=secrets/qweather-ed25519-private.pem
```

私钥需为 PKCS#8 PEM 格式的 Ed25519 私钥。工具列表：`qweather_geo`、`qweather_weather`、`qweather_minutely`、`qweather_warning`、`qweather_indices`、`qweather_air_quality`、`qweather_time_machine`、`qweather_tropical_cyclone`、`qweather_ocean`、`qweather_solar_radiation`、`qweather_astronomy`。

---

## 平台 API 工具

当 `config.json -> others.agent_platform_api_enabled` 为 `true`（默认）时，按当前协议静态注册对应工具（不开放任意 JSON action 透传）：

- **通用消息**：`send_message`（全场景）、`send_group_msg`（仅 `group`）、`send_private_msg`（仅 `private`）、`collected_send`（`group`/`private`）、`platform_command`（需 `required_privilege: true`）。
- **协议专用**（均要求 `required_privilege: true`）：OneBot V11（38 个 `onebot_*`）、Milky 1.3（65 个 `milky_*`）、飞书（9 个 `lark_*`）。

`agent_platform_api_cross_conversation_admin_only`（默认 `true`）控制跨会话发消息是否仅限管理员。

---

## 受控浏览器（`web_browser`）

基于 Playwright Chromium，支持打开网页、元素快照、点击、输入、按键、滚动与等待等操作。首次使用前需安装浏览器内核：

```bash
uv run python -m playwright install chromium
```

常用配置（`config.json -> others`）：
- `agent_browser_enabled`（默认 `true`）、`agent_browser_headless`（默认 `true`）
- `agent_browser_profile_dir`（默认 `data/jianer_browser/profile`）
- `agent_browser_audit_path`（默认 `data/jianer_browser/audit.jsonl`）
- `agent_browser_max_pages`（默认与上限均为 `16`）、`agent_browser_idle_seconds`（默认 `900`）

::: warning 安全提醒
`web_browser` 属于高权限风险等级（`ToolRisk.PRIVILEGED`），默认启用且对表单提交等外部操作不做二次确认：
1. 所有 Agent 用户**共享同一份持久 Chromium Profile**（Cookie 与登录态跨用户、跨重启共享）。
2. 浏览器不拦截 `localhost`、内网 IP 与 `file://` 地址。
3. 请勿在群聊发送敏感凭据；不需要浏览器能力时，请将 `agent_browser_enabled` 设为 `false`。
:::

---

## 管理员 Shell 工具（`bash`）

`bash` 工具（默认 `agent_bash_enabled: true`）要求 `required_privilege: true`（仅对机器人管理员开放），且每次执行必须经过人工确认：

1. 模型调用 `bash` 时，机器人会把完整命令、工作目录与 `<请求ID>` 发到当前会话。
2. 只有同一会话的原发言人发送 `~批准Shell <请求ID>`（前缀随 `reminder` 变化）才会执行；`~拒绝Shell <请求ID>`、超时（`agent_bash_approval_timeout_seconds`，默认 `120` 秒，范围 5~600）或他人插话都会取消。
3. 单次命令执行超时由 `agent_bash_command_timeout_seconds` 控制（默认 `60` 秒，范围 1~300）。

---

## Sub-Agent、Skills 与 MCP

### 持久 Sub-Agent

默认启用（`agent_subagent_enabled: true`），最多创建 3 个持久子代理（数据保存在 `data/jianer_ai/agent/subagents/`）。主代理通过 `sub_create`、`sub_feed`、`sub_status`、`sub_list`、`sub_destroy`、`sub_reply` 管理，子代理通过 `sub_report` 上报结果（仅 `sub_report` 对子代理可见，其余 `sub_*` 仅主代理可见）。

子代理运行受以下 `config.json -> others` 参数约束：
- `agent_subagent_max_concurrency`（默认 `3`，范围 1~8）
- `agent_subagent_timeout_seconds`（默认 `300`，范围 5~1800）
- `agent_subagent_allowed_tools`（可选的子代理工具白名单）
- `agent_subagent_can_send_message`（默认 `false`）、`agent_subagent_can_mutate`（默认 `false`）

### Agent Skills

默认启用（`agent_skills_enabled: true`），自动扫描 `.agents/skills/`（可通过 `agent_skills_dirs` 修改，单文件上限 `agent_skills_max_file_bytes` 默认 `65536` 字节）：

```text
.agents/skills/
  code-review/
    SKILL.md
    references/checklist.md
```

`SKILL.md` 需在 YAML frontmatter 中声明 `name`（需与目录名一致）和 `description`。模型先看到名称与简介，按需调用 `list_agent_skills`、`load_agent_skill`、`read_agent_skill_resource` 读取内容（路径严格限制在技能目录内）。

### MCP Server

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

接入后的工具以 `mcp_<server名>_<工具名>` 注册，默认风险为只读；有副作用的工具需声明在对应 server 的 `mutating_tools` 中。若配置了 `agent_allowed_tools` 白名单，需显式加入对应的 `mcp_*` 工具名。

### 开发者扩展

如需在自定义插件中为 JianerAI 编写并注册工具、Skills 或 MCP 服务，见 [JianerAI 扩展开发](/next5/dev/jianerai-extensions)。
