# 第三步：基础配置

在这一步，我们从示例模板创建运行所需的本地配置文件。

::: danger 切勿提交密钥
真实配置文件（`config.json`、`.env`、`aiconfig/*.ai.json`、`aiconfig/embedding.json`）均包含密钥或账号信息，已被 `.gitignore` 忽略，请勿手动上传到公开仓库。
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

用编辑器打开 `config.json`，至少完成以下四项：

1. **`owner`**：填入你的账号 ID（例如 `[123456789]`），**不要留空数组**。
2. **`protocol` 与 `connections.<协议>`**：一次启用一个协议（QQ 推荐 `Milky` 或 `OneBot`，飞书填 `Feishu`），详细字段见[协议配置](/next5/protocols)。
3. **`others.ROOT_User`**：填入至少一个根管理员账号（例如 `["123456789"]`）。
4. **`others.default_mode` 与 `others.agent_api_profile`**：保持与 `aiconfig/<代码>.ai.json` 的文件名一致（例如都填 `"grok"`）。

::: warning 官方账号与名称规范
自行部署时**请勿使用与官方简儿机器人相同的个人信息**：不要使用 `简儿`、`简儿机器人`、`简 • 以莉贝芬`、`是简儿吖` 等作为昵称，也不要使用官方头像或本项目图标作为机器人头像。

官方简儿机器人 QQ 号：`2399451783`。
:::

## 3. 配置 AI 与长期记忆（使用 AI 时必配）

- **对话模型**：打开刚刚复制的 `aiconfig/grok.ai.json`（或自定文件名，如 `deepseek.ai.json`），填入真实 `Model`、`ResponseType`（支持 `OpenAI Chat Completions` / `OpenAI Responses` / `Google GenerateContent`）、`BaseUrl` 和 `ApiKey`。详见 [JianerAI 对话与模型](/next5/jianer-ai)。
- **Embedding 接口**：打开 `aiconfig/embedding.json` 填入可用的 Embedding 接口与 `ApiKey`。默认 `memory_backend: "long_memory"` 需要有效的 Embedding 服务，详见[长期记忆与控制台](/next5/memory)。
- **内容审核（可选）**：`config.example.json` 默认开启 `content_moderation_enabled: true` 并指向 `"deepseek"`；如果暂不配审核模型，可先把它改为 `false`，或新增 `aiconfig/deepseek.ai.json`。

## 4. 填写 `.env`（可选）

若需要**网页搜索后端**（DeepSeek / 智谱 / 博查 / AnySearch）、**和风天气**、**GitHub 私有仓库**或 **舞萌 DX 查分器**，按注释填写 `.env` 对应项（舞萌配置见[舞萌 DX](/next5/maimaidx)）。

基础配置完成后，进入下一步：👉 [第四步：启动与验收](/next5/guide/launch)
