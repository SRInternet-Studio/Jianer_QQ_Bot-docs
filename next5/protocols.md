# 协议配置

简儿 NEXT 5 本身不负责登录账号，运行前需要由你自行准备可用的协议服务端。一次只在 `config.json` 的 `protocol` 字段中启用一个协议。

::: info 文档范围说明
本文档仅说明简儿自身 `config.json` 中的连接参数与平台差异，不提供第三方协议实现端或平台应用的下载、推荐与配置教程，请自行寻找兼容的接入方式。
:::

## 协议总览

| `protocol` | 通信方式 | 适用场景 | 备注 |
| --- | --- | --- | --- |
| `Milky` | 事件走 `/event` WebSocket，操作走 HTTP API | QQ | 模板默认协议，支持 `auth` Bearer Token |
| `OneBot` | 正向 WebSocket（`FWS`） | QQ | 需外部服务开放正向 WebSocket 端口供简儿连接 |
| `Feishu` | 飞书长连接（`long_connection`） | 飞书 | 无需暴露公网回调端口 |
| `Kritor` | — | 不适用 | 当前 `jianer-bot 0.93.0` 的 `KritorConnection` 仍会抛出 `NotImplementedError` |

---

## Milky 协议

Milky 由简儿主动连接外部 Milky 服务的事件 WebSocket（`ws://<host>:<port>/event`），并通过同地址 HTTP 接口调用 API。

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
| `host` / `port` | 外部 Milky 服务地址与端口（模板默认 `127.0.0.1:3010`） |
| `retries` | 断线重连次数，默认 `5` |
| `auth` | Bearer Token，需与外部服务设置一致；未启用鉴权时留空 `""` |

---

## OneBot 11 协议

简儿使用 **正向 WebSocket（`FWS`）** 主动连接外部 OneBot 11 服务。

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

::: info 协议提示
当前 `jianer-bot 0.93.0` 的 OneBot `FWS` 路径不会向 WebSocket 握手注入 `token` / `auth`，推荐优先使用 **Milky**。
:::

---

## 飞书（Feishu）

自行准备飞书应用凭据与事件订阅后，在 `config.json` 中填入对应配置（推荐 `long_connection` 长连接模式）：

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
