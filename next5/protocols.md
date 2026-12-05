# 协议配置

简儿 NEXT 5 本身不负责登录 QQ，需要搭配外部协议实现端（QQ）或飞书开放平台使用。一次只在 `config.json` 的 `protocol` 字段中启用一个协议。

## 协议总览

| `protocol` | 推荐实现端 | 适用场景 | 备注 |
| --- | --- | --- | --- |
| `Milky` | [LLBot](https://luckylillia.com/) | **QQ 首选** | 事件走 `/event` WebSocket，操作走 HTTP API，原生支持 `auth` Bearer Token |
| `OneBot` | LLBot、[NapCatQQ](https://github.com/NapNeko/NapCatQQ) | QQ 通用兼容 | 使用正向 WebSocket（`FWS`），生态插件丰富 |
| `Feishu` | 飞书开放平台 | 飞书企业机器人 | 推荐 `long_connection` 长连接，无需暴露公网回调端口 |
| `Kritor` | — | **不推荐** | 当前 JianerCore 0.93.0 的 `KritorConnection` 仍会抛出 `NotImplementedError` |

---

## Milky 协议（QQ 推荐）

Milky 由简儿主动连接协议端的事件 WebSocket（`ws://<host>:<port>/event`），并通过同地址 HTTP 接口调用 API。

在 `config.json` 中配置：

```json
{
  "owner": [123456789],
  "protocol": "Milky",
  "uin": 987654321,
  "connections": {
    "Milky": {
      "mode": "HTTPC",
      "host": "127.0.0.1",
      "port": 3010,
      "listener_host": "127.0.0.1",
      "listener_port": 5003,
      "retries": 5,
      "auth": "your-milky-token"
    }
  }
}
```

| 字段 | 说明 |
| --- | --- |
| `mode` | 固定填 `"HTTPC"` |
| `host` / `port` | 协议端（如 LLBot）的 Milky 服务地址与端口，默认 `127.0.0.1:3010` |
| `retries` | 断线重连次数，默认 `5` |
| `auth` | Bearer Token，必须与协议端设置逐字一致；若协议端未启用鉴权则留空 `""` |

---

## OneBot 11 协议

简儿使用 **正向 WebSocket（`FWS`）** 主动连接 OneBot 11 协议端。

在 `config.json` 中配置：

```json
{
  "owner": [123456789],
  "protocol": "OneBot",
  "uin": 987654321,
  "connections": {
    "OneBot": {
      "mode": "FWS",
      "host": "127.0.0.1",
      "port": 5004,
      "listener_host": "127.0.0.1",
      "listener_port": 8081,
      "retries": 5,
      "token": null,
      "auth": null
    }
  }
}
```

::: warning OneBot 安全提示
当前 JianerCore 0.93.0 的 OneBot `FWS` 路径不会向 WebSocket 握手注入 `token` / `auth`。请务必：
- 优先在同一台机器使用 `127.0.0.1` 回环地址；
- 跨机部署时放在可信内网、VPN 或 SSH 隧道内，**切勿把无鉴权的 OneBot 端口直接暴露到公网**。
:::

---

## 飞书（Feishu）

先在[飞书开放平台](https://open.feishu.cn/)创建企业自建应用，启用机器人能力，选择**长连接**接收事件并订阅消息事件，授予收发消息、读取用户信息等必要权限后发布版本。

在 `config.json` 中配置：

```json
{
  "owner": [],
  "protocol": "Feishu",
  "uin": 0,
  "connections": {
    "Feishu": {
      "mode": "HTTPC",
      "host": "0.0.0.0",
      "port": 8081,
      "listener_host": "0.0.0.0",
      "listener_port": 8081,
      "retries": 5,
      "event_mode": "long_connection",
      "app_id": "cli_xxx",
      "app_secret": "xxx",
      "verification_token": "",
      "encrypt_key": "",
      "callback_path": "/feishu/callback",
      "base_url": "https://open.feishu.cn",
      "token_refresh_skew_seconds": 300,
      "bot_open_id": ""
    }
  }
}
```

### 飞书平台差异说明

- **支持**：私聊对话、群内 `@机器人` 触发、文本/图片/回复/At、帮助、JianerAI 工具与长期记忆。
- **不支持**：QQ 风格的原生合并转发、群禁言/踢人/头衔、戳一戳、全群群发（QQ 专属操作会返回明确的不支持提示）。
- **身份绑定**：支持通过 `FeishuBinding` 插件（`~绑定QQ` / `~我的绑定`）将飞书账号与 QQ 记忆身份关联；详细权限限制见[用户组与权限](/next5/user-groups#飞书身份绑定)。

---

## 快速排障

- **连接被拒绝**：先确认协议端已登录 QQ 并开启对应服务，核对 `host` 与 `port`。
- **Milky 返回 401 / 403**：核对 `connections.Milky.auth` 与协议端配置是否完全一致（不能一端有密码一端留空）。
- **切回 OneBot 后仍连 Milky**：检查是否有旧配置残留在顶层 `connection` 字段，请统一更新或删除多余旧字段，保留 `connections.<协议>`。

更多异常排查请看[常见问题与排障](/next5/troubleshooting)。
