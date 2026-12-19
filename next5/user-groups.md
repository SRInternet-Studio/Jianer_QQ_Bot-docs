# 用户组与权限

简儿把管理员分成三级：`ROOT_User`、`Super_User` 和 `Manage_User`。

## 三级权限

| 权限组 | 写在什么地方 | 能不能在群里改 | 说明 |
| --- | --- | --- | --- |
| `ROOT_User` | `config.json` -> `others.ROOT_User` | 不能 | 最高权限，接收各种敏感操作和启停通知（通常填 1 个就行，填多个也只有第一个收启停通知） |
| `Super_User` | 根目录 `Super_User.ini`（一行一个 ID） | 可以 | 超级管理员，可以增删管理员和执行高级命令 |
| `Manage_User` | 根目录 `Manage_User.ini`（一行一个 ID） | 可以 | 普通管理员，负责群管理与日常运维命令 |

`config.json` 示例：

```json
{
  "others": {
    "ROOT_User": ["123456789"]
  }
}
```

::: warning 注意
`ROOT_User` 只能改 `config.json` 后重启生效。在群里用 `~删除管理` 删 `ROOT_User` 会被拦下来，并给 `ROOT_User` 发一条提示。
:::

## 在群里管理管理员

由 `Super_User` 或 `ROOT_User` 发送：

- `~管理 M <QQ或@用户>`：加为 `Manage_User`
- `~管理 S <QQ或@用户>`：加为 `Super_User`
- `~删除管理 <QQ或@用户>`：移除对方的 `Manage_User` / `Super_User` 权限
- `~让我访问`：看当前各级管理员名单（`Manage_User` 及以上可用）

## 飞书绑定 QQ

用飞书协议时，可以通过 `FeishuBinding` 把飞书账号（`open_id`）绑到 QQ 号上，这样记忆能互通：

- `~绑定QQ <QQ号>`：绑定当前飞书账号到指定 QQ
- `~我的绑定`：查看已绑定的 QQ

::: warning 限制
1. 普通飞书用户不能自己绑定 `ROOT_User`、`Super_User` 或 `Manage_User` 的 QQ 号。
2. 已被其他账号绑定的 QQ 号不能被普通用户重复绑定。
3. 管理员要关联自己的飞书账号，需由 `Super_User` 代为配置，或直接将飞书 `open_id` 写入管理员名单。
:::
