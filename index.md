---
# https://vitepress.dev/reference/default-theme-home-page
layout: home

hero:
  name: "简儿"
  text: "QQ 机器人"
  tagline: 开源 · 模块化 · 多协议 —— 新一代聊天机器人框架
  image:
    src: /tx.png
    alt: 简儿 QQ 机器人
  actions:
    - theme: brand
      text: 🆕 NEXT 5 快速开始
      link: /next5/quickstart
    - theme: alt
      text: 📦 NEXT 5 部署与运维
      link: /next5/deployment
    - theme: alt
      text: NEXT 3 文档
      link: /faststart

features:
  - icon: 🆕
    title: NEXT 5 - 全新架构升级
    details: 基于 JianerCore（jianer-bot >= 0.93.0）重构运行时，使用 uv 锁定依赖，支持目录插件原子热重载与 Docker Compose 部署。
    link: /next5/index
    linkText: 了解 NEXT 5 →
  - icon: 🤖
    title: 多模型 AI 与 Agent
    details: 支持 OpenAI（Chat Completions / Responses）与 Google Gemini，内置联网搜索、以图搜文、和风天气、GitHub、信息卡制图、Sub-Agent 与 MCP。
    link: /next5/jianer-ai
    linkText: JianerAI 与工具 →
  - icon: 🧠
    title: 长期记忆与控制台
    details: 默认基于 SQLite + FAISS + 图谱检索实现双路召回，按人设与会话隔离，支持人物画像、Episode 分段与可选 Web 控制台。
    link: /next5/memory
    linkText: 长期记忆 →
  - icon: 🎮
    title: 舞萌 DX 与内置插件
    details: 移植 nonebot-plugin-maimaidx v3.1.4，支持自动资源下载、水鱼/落雪 OAuth 与 Agent 工具；内置 Wordle、名言、群管与群发等插件。
    link: /next5/builtin-plugins
    linkText: 查看内置插件 →
  - icon: 🔌
    title: 插件与工具扩展
    details: 基于 PluginMetadata 与 Alconna Command 开发，支持注册 JianerAI Agent 工具、Agent Skills 与 MCP 服务。
    link: /next5/plugin-dev
    linkText: 开发插件 →
  - icon: 🌐
    title: 多协议适配与权限
    details: 支持 Milky、OneBot 11 与飞书长连接（含 QQ 身份绑定），搭配三级权限体系与完善的排障迁移指引。
    link: /next5/protocols
    linkText: 协议与权限 →
---
