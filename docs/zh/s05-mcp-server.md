# s05: MCP 接入

> MCP 即接口。

## 问题

你希望让外部 AI 工具通过 MCP 协议调用 BrowserWing。

## 解决方案

把 BrowserWing 作为 MCP Server 注册到工具配置中。

## 最小配置

```json
{
  "mcpServers": {
    "browserwing": {
      "type": "http",
      "url": "http://localhost:8080/api/v1/mcp/message"
    }
  }
}
```

## 试一试

1. 在你的 MCP 工具里添加配置
2. 调用 MCP 方法, 验证能否驱动浏览器
