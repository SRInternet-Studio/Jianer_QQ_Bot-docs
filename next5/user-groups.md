# 用户组与权限

简儿 NEXT 5 采用三级权限体系管理命令与运维操作，并对飞书身份绑定与高危命令做了额外隔离。

## 三级权限组

| 权限组 | 配置位置 | 运行时修改 | 说明 |
| --- | --- | --- | --- |
| `ROOT_User` | `config.json` -> `others.ROOT_User` | 只读 | 最高权限，接收审计通知与启停通知（通常填 1 个即可，多个时仅第一个接收启停通知） |
| `Super_User` | 根目录 `Super_User.ini`（每行一个 ID） | 支持 | 超级管理员，可任免管理员与执行高级命令 |
| `Manage_User` | 根目录 `Manage_User.ini`（每行一个 ID） | 支持 | 常规管理员，负责日常群管与运维 |

示例 `config.json`：

```json
{
  "others": {
    "ROOT_User": ["123456789"]
  }
}
```

::: warning 注意
`ROOT_User` 仅能通过编辑 `config.json` 并重启机器人变更。尝试在群聊中用 `~删除管理` 移除 `ROOT_User` 会被阻止，并向 `ROOT_User` 发送告警通知。
:::

## 运行时管理操作

在群聊中由 `Super_User` 或 `ROOT_User` 执行：

- `~管理 M <QQ或@用户>`：将目标用户加入 `Manage_User`。
- `~管理 S <QQ或@用户>`：将目标用户加入 `Super_User`。
- `~删除管理 <QQ或@用户>`：移除目标用户的 `Manage_User` / `Super_User` 权限。
- `~让我访问`：查看当前各权限组名单（`Manage_User` 及以上可用）。

## 飞书身份绑定

当机器人以 `Feishu` 协议运行时，用户可通过 `FeishuBinding` 插件把飞书账号（`open_id`）绑定到 QQ 号，以便跨平台共享长期记忆：

- `~绑定QQ <QQ号>`：绑定当前飞书账号到指定 QQ 号。
- `~我的绑定`：查看当前飞书账号绑定的 QQ 号。

::: warning 安全限制
1. 普通飞书用户不能自助绑定任何 `ROOT_User`、`Super_User` 或 `Manage_User` 的 QQ 号，防止越权继承管理员权限。
2. 已被其他飞书账号绑定的 QQ 号不能被普通用户重复抢绑。
3. 管理员自己的飞书账号如需关联管理员 QQ，应由已具备 `Super_User` 权限的管理员代为配置，或直接把飞书 `open_id` 写入管理员列表。
:::
