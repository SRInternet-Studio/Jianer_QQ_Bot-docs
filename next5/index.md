---
layout: home

hero:
  name: "简儿"
  text: "NEXT 5"
  tagline: 基于 JianerCore 的开源模块化多协议聊天机器人（AGPL-3.0）
  image:
    src: /tx.png
    alt: 简儿 QQ 机器人
  actions:
    - theme: brand
      text: 快速开始
      link: /next5/quickstart
    - theme: alt
      text: 开发者指南
      link: /next5/dev/index
    - theme: alt
      text: GitHub
      link: https://github.com/SRInternet-Studio/Jianer_QQ_bot

features:
  - title: 多模型 AI 与 Agent
    details: 支持 OpenAI（Chat Completions / Responses）与 Google Gemini，支持群白名单缓冲合并（Collector）、全局人设、EdgeTTS 语音、回复后缀与可选内容审核。
    link: /next5/jianer-ai
    linkText: JianerAI 对话与模型
  - title: Agent 工具与扩展生态
    details: 内置联网搜索、以图搜文、和风天气、GitHub 查询、HTML 信息卡制图、受控浏览器、Shell 审批、Sub-Agent、Agent Skills 与 MCP 服务。
    link: /next5/ai-tools
    linkText: Agent 工具与扩展
  - title: 长期记忆与控制台
    details: 基于 SQLite + FAISS + FTS5 + 图谱检索的 Memorix 记忆内核，按人设与会话隔离，支持人物画像、Episode 分段与可选局域网控制台。
    link: /next5/memory
    linkText: 长期记忆系统
  - title: 舞萌 DX 与内置插件
    details: 移植 nonebot-plugin-maimaidx v3.1.4（自动下载资源 + 水鱼/落雪 OAuth + Agent 工具），内置 Wordle、名言、群管、群发与飞书绑定插件。
    link: /next5/builtin-plugins
    linkText: 内置插件与命令
  - title: 多协议与三级权限
    details: 支持 Milky、OneBot 11 与飞书长连接，搭配 ROOT / Super / Manage 三级权限体系与飞书 QQ 身份绑定。
    link: /next5/protocols
    linkText: 协议配置
  - title: 插件开发与平滑迁移
    details: 基于 jianer-bot（>= 0.93.0）PluginMetadata + Alconna Command 开发，支持热重载，提供 NEXT 3 到 NEXT 5 迁移指南。
    link: /next5/dev/index
    linkText: 开发者文档
---
