# 扩展 JianerAI

本页介绍扩展 JianerAI Agent 能力的四种方式：插件导出 `ToolSpec`、Agent Skills、MCP Server 配置以及 Sub-Agent 基础机制。以下内容严格对应当前代码实现。

## 1. 编写 Agent 工具（`ToolSpec`）

### 接入方式

其他 JianerCore 插件可以通过以下任意一种方式向 JianerAI 注册工具：

1. **自动发现（推荐）**：在插件入口模块导出 `provide_agent_tools(context)` 或 `create_agent_tool_provider(context)`（可同步或异步，无参或接收 `context` 字典 `{"plugin_id", "runtime", "service"}`）。`JianerAI` 启动加载时会自动发现并注册到 `ToolRegistry`。
   - 注册后的工具名会自动加上 `plugin_<插件ID>_` 前缀（非 `[A-Za-z0-9_-]` 字符替换为 `_`，超过 64 字符时截断并附加 8 位 SHA-256 后缀）。
   - 调用时会自动持有 `plugin_manager_lease`，若插件已被热重载则安全返回 `plugin_generation_unavailable` 错误。
2. **显式注册**：在 `PluginMetadata(requires={"jianerbot-plugin-jianer-ai"})` 后，调用 `JianerAI` 提供的注册接口。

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

### `ToolSpec` 字段与当前语义

`plugins/JianerAI/tools/contracts.py` 与 `plugins/JianerAI/tools/registry.py` 定义了以下核心字段与过滤规则：

| 字段 | 默认值 | 当前代码语义 |
| --- | --- | --- |
| `name` | 必填 | 仅允许 `[A-Za-z0-9_-]{1,64}` |
| `description` | 必填 | 非空字符串，展示给模型 |
| `input_schema` | 必填 | 根 `"type"` 必须为 `"object"` 的 JSON Schema |
| `handler` | 必填 | `(tool_context, arguments)` 同步或异步函数 |
| `risk` | `ToolRisk.READ_ONLY` | 可选 `READ_ONLY`、`PRESENTATION`、`MUTATING`、`PRIVILEGED`；`ToolRegistry.available` 会按 `allowed_risks` 过滤，`MUTATING` 若设置了 `allowed_mutating_tools` 则需显式放行 |
| `timeout_seconds` | `10.0` | 必须为正数 |
| `max_output_chars` | `8192` | 最小 `256` |
| `supported_protocols` | `frozenset()` | 非空时仅在匹配协议（如 `"milky"`、`"onebot"`、`"feishu"`）下可用 |
| `required_capabilities` | `frozenset()` | 适配器 `actions.capabilities` 必须包含所声明的 `Capability` |
| `required_privilege` | `False` | 为 `True` 时要求 `actor.is_privileged` 为真 |
| `perm` | `"member"` | 权限等级校验，按顺序为 `"member"`(0) < `"whitelist"`(1) < `"any_admin"`(2) < `"bot_owner"`(3)；`available()` 与 `dispatch()` 会拒绝高于当前 `context.perm_group` 的调用 |
| `scenes` | `{"group", "private", "system"}` | 适用场景集合；`available()` 按会话类型（`group`/`private`）过滤，`dispatch()` 按 `context.ev_type` 校验 |
| `group` | `"general"` | 工具分组；当 `role == "sub"` 时，属于 `"memory"` 或 `"context"` 分组的工具会自动对 Sub-Agent 隐藏 |
| `main_visible` | `True` | 主 Agent（`role == "main"`）是否可见 |
| `sub_visible` | `True` | Sub-Agent（`role == "sub"`）是否可见（同时受 `group not in {"memory", "context"}` 约束） |
| `system_visible` | `False` | 系统角色（`role == "system"`）是否可见 |

::: info 自动发现插件工具的当前行为
通过 `provide_agent_tools` / `create_agent_tool_provider` 自动接入的插件工具在 `_namespace_spec` 包装后，会透传 `risk`、`timeout_seconds`、`max_output_chars`、`supported_protocols`、`required_capabilities` 和 `required_privilege`，其余可见性与权限字段使用 `ToolSpec` 默认值。
:::

## 2. Agent Skills（`SKILL.md`）

`AgentSkillManager`（`plugins/JianerAI/tools/agent_skills.py`）支持按需读取外部技能说明，默认扫描 `.agents/skills/`（可通过 `config.json -> others` 中的 `agent_skills_enabled`、`agent_skills_dirs`、`agent_skills_max_file_bytes` 配置）。

目录结构约定为 `<技能目录>/<skill-name>/SKILL.md`：

```text
.agents/skills/
└── code-review/
    ├── SKILL.md
    └── references/
        └── checklist.md
```

`SKILL.md` 顶部需使用 YAML frontmatter 声明 `name` 和 `description`：

```markdown
---
name: code-review
description: 用于代码审查的检查清单与输出规范。
---

# 审查步骤
1. ...
```

- `name` 必须匹配 `^[a-z0-9]+(?:-[a-z0-9]+)*$`，且必须与所在目录名一致。
- 模型默认仅在提示词 `<available_agent_skills>` 中看到技能名和简介，需要时通过 `list_agent_skills`、`load_agent_skill`、`read_agent_skill_resource` 三个只读工具按需读取。
- 技能文本被视为不可信参考材料：路径严格限制在对应技能目录内，不执行代码，也无法覆盖系统规则或提升工具权限。

## 3. MCP Server 配置

在 `config.json -> others` 中将 `agent_mcp_enabled` 设为 `true` 并在 `agent_mcp_servers` 中配置 `stdio` 或 `streamable_http`（别名 `http`）服务：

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

- 接入后的工具统一以 `mcp_<server>_` 为前缀注册到 `ToolRegistry`。
- MCP 工具默认按只读处理；具有副作用的工具需要在对应服务配置的 `mutating_tools` 中声明，并在 `agent_allowed_tools` 白名单中放行。

## 4. Sub-Agent 基础机制

当 `agent_subagent_enabled` 为 `true`（默认）时，主 Agent 可通过 `spawn_subagents` 工具将多个独立子任务并发派发给子 Agent（`plugins/JianerAI/tools/subagent.py`）：

- **并发与规模上限**：单次最多 8 个子任务（`_MAX_TASKS = 8`），默认最大并发数为 3（`_DEFAULT_MAX_CONCURRENCY = 3`），单个子任务超时范围 5–1800 秒（默认 300 秒）。
- **禁止递归**：子 Agent 的可用工具白名单会自动移除 `spawn_subagents`，防止无限嵌套派生。
- **权限与状态隔离**：
  - 子 Agent 运行在 `role="sub"` 下，受 `ToolSpec.sub_visible` 过滤，且 `"memory"` 与 `"context"` 分组的工具会自动隐藏。
  - 子 Agent 仅获得只读的 `memory_snapshot` 视图，无法修改主会话的长期记忆存储。
