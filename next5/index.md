---
layout: home

hero:
  name: "简儿"
  text: "NEXT 5"
  tagline: 多协议聊天机器人（AGPL-3.0）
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
  - title: 多模型 AI 对话
    details: 支持 OpenAI（Chat Completions / Responses）与 Google Gemini，带群白名单、多条消息合并回复、人设切换、EdgeTTS 语音和表情包。
    link: /next5/jianer-ai
    linkText: JianerAI 对话与模型
  - title: 内置 AI 工具与扩展
    details: 自带联网搜索、以图搜文、和风天气、GitHub 查询、信息卡出图、浏览器操作、命令行审批、子任务代理、Skills 和 MCP。
    link: /next5/ai-tools
    linkText: Agent 工具与扩展
  - title: 长期记忆
    details: 基于 SQLite + FAISS + 图谱检索，按人和群分开记录聊天记忆与人物画像，可选配网页控制台查看。
    link: /next5/memory
    linkText: 长期记忆系统
  - title: 舞萌 DX 与常用插件
    details: 内置舞萌 DX 查分查歌（自动下载资源、支持水鱼和落雪），还有 Wordle、名人名言、群管、群发和飞书绑定。
    link: /next5/builtin-plugins
    linkText: 内置插件与命令
  - title: 多协议与权限管理
    details: 支持 Milky、OneBot 11 和飞书长连接，内置三级管理员权限和飞书账号绑定 QQ。
    link: /next5/protocols
    linkText: 协议配置
  - title: 插件开发与迁移
    details: 支持热重载；旧版 NEXT 3 用户可按迁移说明升级。
    link: /next5/dev/index
    linkText: 开发者文档
---
