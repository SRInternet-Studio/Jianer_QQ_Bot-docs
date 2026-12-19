# 扩展 JianerAI

给 JianerAI 加能力有四种方式：插件导出 `ToolSpec`、写 Agent Skills、接 MCP 服务，以及理解现有的 Sub-Agent 限制。

## 1. 在插件里注册 Agent 工具（`ToolSpec`）

有两种接法：

1. **自动发现（推荐）**：在插件入口模块里导出 `provide_agent_tools(context)` 或 `create_agent_tool_provider(context)`（同步异步都行，可以不写参数，也可以收一个 `context` 字典：`{"plugin_id", "runtime", "service"}`）。`JianerAI` 启动时会自动扫到并注册。
   - 工具名会自动加上 `plugin_<插件ID>_` 前缀（超过 64 字符会截断并补 8 位 hash）。
   - 如果插件中途被热重载了，旧调用会直接返回 `plugin_generation_unavailable`。
2. **手动注册**：在 `PluginMetadata(requires={"jianerbot-plugin-jianer-ai"})` 之后，调 `JianerAI` 的注册方法。

最小示例：

```python
from plugins.JianerAI.tools import ToolRisk, ToolSpec


def provide_agent_tools(context):
    del context

    async def handle(tool_context, arguments):
        del tool_context
        return {"query": arguments["query"], "result": "ok"}

    return (
        ToolSpec(
            name="lookup",
            description="查询本插件提供的数据。",
            input_schema={
                "type": "object",
                "properties": {"query": {"type": "string"}},
                "required": ["query"],
                "additionalProperties": False,
            },
            handler=handle,
            risk=ToolRisk.READ_ONLY,
        ),
    )
```

### `ToolSpec` 常用字段

| 字段 | 默认值 | 作用 |
| --- | --- | --- |
| `name` | 必填 | 只允许字母、数字、下划线和 `-`，最长 64 字符 |
| `description` | 必填 | 给模型看的工具说明 |
| `input_schema` | 必填 | 顶层 `"type"` 为 `"object"` 的 JSON Schema |
| `handler` | 必填 | `(tool_context, arguments)` 同步或异步函数 |
| `risk` | `ToolRisk.READ_ONLY` | 可选 `READ_ONLY`、`PRESENTATION`、`MUTATING`、`PRIVILEGED`；`MUTATING` 在设置了 `allowed_mutating_tools` 时需要明确放行 |
| `timeout_seconds` | `10.0` | 超时秒数，必须大于 0 |
| `max_output_chars` | `8192` | 返回文字长度上限，最小 `256` |
| `supported_protocols` | `frozenset()` | 非空时仅在指定协议（`"milky"`、`"onebot"`、`"feishu"`）下启用 |
| `required_capabilities` | `frozenset()` | 协议适配器必须支持对应的 `Capability` |
| `required_privilege` | `False` | 设为 `True` 时只有机器人管理员能调 |
| `perm` | `"member"` | 权限等级：`"member"` < `"whitelist"` < `"any_admin"` < `"bot_owner"` |
| `scenes` | `{"group", "private", "system"}` | 允许在哪些场景下调用 |
| `group` | `"general"` | 分组名；`"memory"` 和 `"context"` 分组对 Sub-Agent 自动隐藏 |
| `main_visible` | `True` | 主对话里能不能看到 |
| `sub_visible` | `True` | Sub-Agent 里能不能看到 |
| `system_visible` | `False` | `system` 角色里能不能看到 |

> 通过 `provide_agent_tools` / `create_agent_tool_provider` 自动注册的工具，目前会保留 `risk`、`timeout_seconds`、`max_output_chars`、`supported_protocols`、`required_capabilities` 和 `required_privilege`，其他字段用 `ToolSpec` 默认值。

## 2. Agent Skills（`SKILL.md`）

默认扫描 `.agents/skills/`（可以在 `config.json -> others` 里改 `agent_skills_enabled`、`agent_skills_dirs`、`agent_skills_max_file_bytes`）。

目录结构：

```text
.agents/skills/
└── code-review/
    ├── SKILL.md
    └── references/
        └── checklist.md
```

`SKILL.md` 顶部写好 `name` 和 `description`：

```markdown
---
name: code-review
description: 用于代码审查的检查清单与输出规范。
---

# 审查步骤
1. ...
```

- `name` 只用小写字母、数字和 `-`，必须和文件夹同名。
- AI 默认仅看到技能名和简介，按需调用 `list_agent_skills`、`load_agent_skill`、`read_agent_skill_resource` 读取内容；访问路径限定在技能目录内，不执行其中的代码。

## 3. MCP 服务

在 `config.json -> others` 里打开 `agent_mcp_enabled`，然后配 `agent_mcp_servers`（支持 `stdio` 和 `streamable_http`）：

```json
{
  "others": {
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
        "headers": {
          "Authorization": "Bearer YOUR_TOKEN"
        }
      }
    }
  }
}
```

- 注册后的工具名以 `mcp_<server>_` 开头。
- 默认视为只读工具；有写入副作用的工具需写在 `mutating_tools` 中。设置了 `agent_allowed_tools` 白名单时，需加入对应的 `mcp_*` 工具名。

## 4. Sub-Agent 的默认限制

默认开启 `agent_subagent_enabled: true` 时，主对话可以调用 `spawn_subagents` 并发执行子任务：

- **数量和超时**：一次最多 8 个任务，默认并发 3 个，单个任务超时默认 300 秒（可调 5–1800 秒）。
- **禁止递归派生**：子 Agent 的工具列表中会移除 `spawn_subagents`。
- **记忆只读**：子 Agent 在 `role="sub"` 下运行，看不到 `"memory"` 和 `"context"` 分组的工具，只能读当时的记忆副本，不能改主会话的长期记忆。
