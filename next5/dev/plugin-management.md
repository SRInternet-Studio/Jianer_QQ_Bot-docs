# 插件管理与分发

这里说明插件怎么启用/禁用、群里管理命令有哪些、依赖顺序怎么算，以及分享插件时的注意事项。

## 启用与禁用（`d_` 前缀）

`PluginManager` 扫 `plugins/` 时会跳过所有 `d_` 开头的文件或目录：

- 启用：`plugins/my_plugin.py` 或 `plugins/my_plugin/setup.py`
- 禁用：`plugins/d_my_plugin.py` 或 `plugins/d_my_plugin/`

## 群聊管理命令

群聊里默认带 `~` 前缀（跟着 `reminder` 走）：

| 命令 | 权限 | 作用 |
| --- | --- | --- |
| `~插件视角` | 所有人 | 看已加载和已禁用的插件 |
| `~重载插件` | 管理员 | 热重载插件 |
| `~启用插件 <名称>` | 管理员 | 去掉 `d_` 前缀并重载 |
| `~禁用插件 <名称>` | 管理员 | 加上 `d_` 前缀并重载 |

`<名称>` 可以写文件名（不带 `.py`）、文件夹名、去掉 `jianerbot-plugin-` 后的短名，或者完整的 `PluginMetadata.name`。

## 加载顺序

`PluginManager` 会按 `PluginMetadata.requires` 排加载顺序，记在 `manager.dependency_order` 里：

- 插件 A 写了 `requires={"jianerbot-plugin-alconna"}`，`alconna` 就会先加载。
- 缺少依赖或存在循环依赖（`A -> B -> A`）时，加载会报错并中止该轮加载。
- 关闭时（`shutdown`）会按加载顺序反过来依次调用。

## 热重载与报错处理

`bot.plugin_state.reload_plugins_async()` 的重载步骤很简单：

1. **预加载新版本**：新建 `PluginManager`，完成扫描、导入、依赖检查和 `setup(client, manager)`。任何插件出错则取消本次重载，**正在运行的旧插件不受影响**。
2. **切换并清理旧实例**：新实例就绪后切换为活动实例，等待进行中的消息处理完成，再按逆序调用旧插件的 `shutdown(client, manager)` 并清理旧模块与命令。
3. **补发启动通知**：如果之前已经触发过 `HyperListenerStartNotify`，切换完会再发一次，让依赖启动事件的后台任务恢复。

单个插件在消息处理期间抛出的未捕获异常会被 `PluginManager` 捕获并记录日志，不影响主循环继续运行。

## 打包和命名建议

- `PluginMetadata.name` 要符合 `^jianerbot-plugin-[a-z0-9]+(?:-[a-z0-9]+)*$`。
- 文件夹插件建议这样放：
  ```text
  plugins/my_plugin/
  ├── setup.py      # 入口文件，放 __plugin_meta__ 和处理函数
  ├── README.md     # 用法和配置说明
  └── ...           # 其他模块
  ```
- 用了 `pyproject.toml` 以外的第三方包，请在插件的 `README.md` 中说明安装方式。依赖其他插件时写入 `PluginMetadata.requires`。

## 开源协议（AGPL-3.0）

简儿主体采用 **AGPL-3.0** 协议。修改简儿本身或将其部署为对外网络服务时，需按 AGPL-3.0 要求公开修改并保留原有的 LICENSE 与说明文件。
