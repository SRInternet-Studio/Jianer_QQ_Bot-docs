# 插件管理与分发

本页说明简儿 NEXT 5 的插件启用/禁用规则、群聊管理命令、依赖解析顺序、热重载机制以及分发与开源协议要求。

## 启用与禁用（`d_` 前缀）

`PluginManager` 扫描 `plugins/` 目录时，会跳过所有以 `d_` 开头的文件或目录：

- 启用状态：`plugins/my_plugin.py` 或 `plugins/my_plugin/setup.py`
- 禁用状态：`plugins/d_my_plugin.py` 或 `plugins/d_my_plugin/`

## 运行时管理命令

JianerCore 内置的 `CoreCommandRouter`（`jianer/core_commands.py`）在群聊中提供以下 4 条核心命令（前缀随 `reminder` 变化）：

| 命令 | 权限要求 | 说明 |
| --- | --- | --- |
| `~插件视角` | 所有人 | 列出已加载插件与已禁用插件（含 `d_` 前缀项） |
| `~重载插件` | 管理员 | 触发两阶段原子热重载 |
| `~启用插件 <名称>` | 管理员 | 去除 `d_` 前缀并重载插件 |
| `~禁用插件 <名称>` | 管理员 | 添加 `d_` 前缀并重载插件 |

其中 `<名称>` 支持传入目录/文件名（不含 `.py`）、去除 `jianerbot-plugin-` 前缀的短名或完整的 `PluginMetadata.name`（由 `bot.plugin_state.find_plugin_path` 解析）。

## 加载顺序与依赖解析

`PluginManager` 根据 `PluginMetadata.requires` 进行拓扑排序并记录在 `manager.dependency_order` 中：

- 若插件 A 声明 `requires={"jianerbot-plugin-alconna"}`，则 `jianerbot-plugin-alconna` 会先加载并排在前面。
- 若存在缺失依赖或循环依赖（如 `A -> B -> A`），对应插件会被标记为加载失败并终止该轮加载。
- 卸载/关闭阶段（`shutdown`）会按 `reversed(dependency_order)` 逆序执行。

## 原子热重载与错误隔离

宿主通过 `bot.plugin_state.reload_plugins_async()` 实现两阶段原子热重载：

1. **Staging（预加载）**：在后台线程创建新的 `PluginManager`，执行发现、导入、依赖校验与 `setup(client, manager)`。若任何插件加载或 `setup` 失败，新代会立即回滚清理，**正在运行的旧代不受影响**。
2. **Swap & Retire（原子切换与排空）**：切换 `client` 上的活动 `PluginManager`，等待旧代正在进行的派发租约（`PluginDispatchPipeline`）排空后，逆序调用旧代插件的 `shutdown(client, manager)`，并清理旧模块与 Alconna 匹配器。
3. **重放启动通知**：若之前记录过 `HyperListenerStartNotify`，新代激活后会重放该事件以恢复 `setup` 阶段依赖它的后台任务。

**错误隔离**：在 `on_message` / `on_message_observe` / `on_message_fallback` 派发期间，单个插件抛出的未捕获异常会被 `PluginManager` 捕获并记录堆栈日志，不会导致宿主消息循环崩溃。

## 命名与分发规范

- **唯一 ID**：`PluginMetadata.name` 必须满足 `^jianerbot-plugin-[a-z0-9]+(?:-[a-z0-9]+)*$`。
- **目录插件结构建议**：
  ```text
  plugins/my_plugin/
  ├── setup.py          # 固定入口，导出 __plugin_meta__ 与钩子
  ├── README.md         # 用法与配置说明
  └── ...               # 内部子模块
  ```
- **依赖声明**：若插件引入了 `pyproject.toml` 之外的第三方库，应在插件说明中明确列出安装方式；若依赖其他插件（如 `jianerbot-plugin-alconna`、`jianerbot-plugin-jianer-ai`），务必写入 `PluginMetadata.requires`。

## 开源协议说明（AGPL-3.0）

简儿 QQ 机器人仓库采用 **GNU Affero General Public License v3.0（AGPL-3.0）**（见仓库根目录 `LICENSE`）。

- 基于本仓库修改或与宿主代码紧密耦合分发的插件/衍生作品，需遵守 AGPL-3.0 的源码公开与许可传递要求（包括通过网络提供交互服务时的源码提供义务）。
- 移植或集成第三方开源插件时，请保留原作者版权声明并在插件头部或 `NOTICE` 中注明上游许可证兼容性。
