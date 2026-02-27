# s07: HTTP API

> HTTP API。

## 问题

你希望在 CI 或脚本里批量触发自动化, 而不是手动操作 UI。

## 解决方案

使用 BrowserWing 的 HTTP API。

## 示例: 导出 Skills

```bash
curl -X POST 'http://localhost:8080/api/v1/scripts/export/skill' \
  -H 'Content-Type: application/json' \
  -d '{"script_ids": []}' \
  -o MY_CUSTOM_SCRIPTS.md
```

## 试一试

1. 替换为你自己的脚本 ID
2. 把导出的 Skills 导入到 AI 工具
