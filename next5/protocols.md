# 协议配置

简儿本身不负责登录账号，启动前需要先自己准备好协议服务端。`config.json` 里的 `protocol` 一次只能选一个。

::: info 说明
这里只写简儿自己 `config.json` 里的连接参数，不写第三方实现端或飞书后台的配置步骤，请自行查找接入方法。
:::

## 支持的协议

| `protocol` | 通信方式 | 平台 | 备注 |
| --- | --- | --- | --- |
| `Milky` | 事件走 `/event` WebSocket，发消息走 HTTP | QQ | 默认推荐，支持 `auth` 鉴权 |
| `OneBot` | 正向 WebSocket（`FWS`） | QQ | 需要外部服务开一个正向 WebSocket 端口 |
| `Feishu` | 飞书长连接（`long_connection`） | 飞书 | 不用公网回调地址 |
| `Kritor` | — | 不可用 | 当前 `jianer-bot 0.93.0` 尚未实现，会报错 |

## Milky

简儿会主动连接 Milky 服务的 `ws://<host>:<port>/event`，并通过同一地址发送 HTTP 请求：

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
| `mode` | 填 `"HTTPC"` |
| `host` / `port` | Milky 服务地址和端口（默认 `127.0.0.1:3010`） |
| `retries` | 断线重连次数，默认 `5` |
| `auth` | Token，要和 Milky 服务端一致；没开鉴权就留空 `""` |

## OneBot 11

简儿用正向 WebSocket（`FWS`）主动连接 OneBot 11 服务：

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

::: info 协议提示
当前 `jianer-bot 0.93.0` 的 OneBot `FWS` 路径不会向 WebSocket 握手注入 `token` / `auth`，推荐优先使用 **Milky**。
:::

## 飞书（Feishu）

获取飞书应用凭据并开启长连接订阅后，填入 `config.json`：

```json
{
  "owner": [123456789],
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
