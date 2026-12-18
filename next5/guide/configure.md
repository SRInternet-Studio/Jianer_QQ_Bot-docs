# 第三步：基础配置

本步从示例模板创建运行所需的本地配置文件。

::: danger 切勿提交密钥
真实配置文件（`config.json`、`.env`、`aiconfig/*.ai.json`、`aiconfig/embedding.json`）包含密钥或账号信息，已被 `.gitignore` 忽略，请勿上传到公开仓库。
:::

## 1. 复制配置模板

在项目根目录执行：

::: code-group
```powershell [Windows PowerShell]
Copy-Item config.example.json config.json
Copy-Item .env.example .env
Copy-Item aiconfig\embedding.json.example aiconfig\embedding.json
Copy-Item aiconfig\example.ai.json aiconfig\grok.ai.json
```

```bash [Linux / macOS]
cp config.example.json config.json
cp .env.example .env
cp aiconfig/embedding.json.example aiconfig/embedding.json
cp aiconfig/example.ai.json aiconfig/grok.ai.json
```
:::

## 2. 填写主配置 `config.json`

打开 `config.json`，至少核对以下四项：

1. **`owner`**：填入你的账号 ID（例如 `[123456789]`），不要保留空数组。
2. **`protocol` 与 `connections.<协议>`**：一次启用一个协议（`Milky`、`OneBot` 或 `Feishu`），详细字段见 [协议配置](/next5/protocols)。
3. **`others.ROOT_User`**：填入至少一个根管理员 ID（例如 `["123456789"]`），详见 [用户组与权限](/next5/user-groups)。
4. **`others.default_mode` 与 `others.agent_api_profile`**：保持与 `aiconfig/<代码>.ai.json` 的文件名一致（模板默认均为 `"grok"`）。

::: warning 官方账号与名称规范
自行部署时请勿使用与官方简儿机器人相同的个人信息：不要使用 `简儿`、`简儿机器人`、`简 • 以莉贝芬`、`是简儿吖` 等昵称，也不要使用官方头像或本项目图标作为机器人头像。

官方简儿机器人 QQ 号：`2399451783`。
:::

## 3. 配置 AI 与长期记忆

- **对话模型**：打开 `aiconfig/grok.ai.json`（或自定义文件名，如 `deepseek.ai.json`），填写 `Model`、`ResponseType`（支持 `OpenAI Chat Completions`、`OpenAI Responses`、`Google GenerateContent`）、`BaseUrl` 与 `ApiKey`。详见 [JianerAI 对话与模型](/next5/jianer-ai)。
- **Embedding 接口**：打开 `aiconfig/embedding.json` 填写可用的 Embedding 接口与 `ApiKey`。默认 `memory_backend: "long_memory"` 依赖有效的 Embedding 服务，详见 [长期记忆系统](/next5/memory)。
- **内容审核（可选）**：`config.example.json` 默认启用 `content_moderation_enabled: true` 且 `content_moderation_model` 为 `"deepseek"`。若暂不配置审核模型，可先将 `content_moderation_enabled` 设为 `false`，或新增 `aiconfig/deepseek.ai.json`。

## 4. 填写 `.env`（可选）

如果需要网页搜索后端（DeepSeek / 智谱 / 博查 / AnySearch）、以图搜文、和风天气或舞萌 DX 查分器，按 `.env.example` 中的注释填写对应变量。舞萌配置见 [舞萌 DX](/next5/maimaidx)。

下一步：[第四步：启动与验收](/next5/guide/launch)。
