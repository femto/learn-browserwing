<p align="center">
  <img width="600" alt="BrowserWing" src="https://raw.githubusercontent.com/browserwing/browserwing/main/docs/assets/banner.svg">
</p>

# Learn BrowserWing —— 从 0 到 1 搭建可复用的浏览器自动化

[English](./README.md) | [教程](./README-zh.md) | [简体中文(原文档)](./README.zh-CN.md)

```
                 BROWSERWING 核心路径
                 =====================

安装 -> 启动服务 -> UI 录制脚本
   |                 |
   v                 v
MCP / Skills      AI Agent
   |                 |
   v                 v
外部工具集成      导出复用
```

**9 个递进式教程, 从安装启动到 MCP/Skills 与自动化集成。**
**每一节只加一个机制, 保持心智模型清晰。**

> **s01** &nbsp; *"先启动"* &mdash; 本地安装与启动
>
> **s02** &nbsp; *"先录制"* &mdash; UI 录制脚本
>
> **s03** &nbsp; *"脚本即流程"* &mdash; 编辑与回放
>
> **s04** &nbsp; *"Skills 即能力"* &mdash; 导出 SKILL.md
>
> **s05** &nbsp; *"MCP 即接口"* &mdash; MCP Server 接入
>
> **s06** &nbsp; *"内置 AI Agent"* &mdash; 直接对话操作
>
> **s07** &nbsp; *"HTTP API"* &mdash; 用 API 批量自动化
>
> **s08** &nbsp; *"数据抽取"* &mdash; 语义抽取与结构化
>
> **s09** &nbsp; *"源码构建"* &mdash; 本地构建与发布

---

## 快速开始

```bash
npm install -g browserwing
browserwing --port 8080
```

打开浏览器:

```
http://localhost:8080
```

## 学习路径

```
Phase 1: 安装与录制                 Phase 2: 集成与复用
======================              ============================
s01  安装启动            [1]        s04  Skills 导出       [2]
     npm/pnpm/install               SKILL.md
     |
     +-> s02  UI 录制       [2]      s05  MCP 接入         [2]
             record + save          /api/v1/mcp/message
     |
     +-> s03  脚本回放       [2]      s06  AI Agent         [2]

Phase 3: 能力与部署
==================
s07  HTTP API            [2]
s08  数据抽取            [2]
s09  构建发布            [2]

[N] = 关键 API 数量
```

## 项目结构

```
browserwing/
|
|-- backend/        # 服务端
|-- frontend/       # 前端 UI
|-- docs/           # 文档与素材
|-- SKILL.md        # Skills 描述
+-- README.md       # English 介绍
```

## 文档

| 课程 | 主题 | 格言 |
|------|------|------|
| [s01](./docs/zh/s01-install-run.md) | 安装与启动 | *先启动* |
| [s02](./docs/zh/s02-ui-record.md) | UI 录制脚本 | *先录制* |
| [s03](./docs/zh/s03-edit-replay.md) | 编辑与回放 | *脚本即流程* |
| [s04](./docs/zh/s04-skill-export.md) | Skills 导出 | *Skills 即能力* |
| [s05](./docs/zh/s05-mcp-server.md) | MCP 接入 | *MCP 即接口* |
| [s06](./docs/zh/s06-ai-agent.md) | 内置 AI Agent | *内置 AI Agent* |
| [s07](./docs/zh/s07-http-api.md) | HTTP API | *HTTP API* |
| [s08](./docs/zh/s08-extraction.md) | 语义抽取 | *数据抽取* |
| [s09](./docs/zh/s09-build.md) | 源码构建 | *源码构建* |

## 许可证

MIT
