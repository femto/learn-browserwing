# s01: 安装与启动

> 先启动。

## 问题

首次使用时, 你需要快速把服务跑起来, 并确保 UI 可访问。

## 解决方案

使用官方包管理器安装并启动。

## 最小步骤

```bash
npm install -g browserwing
browserwing --port 8080
```

打开浏览器:

```
http://localhost:8080
```

## 试一试

1. 换成 `pnpm add -g browserwing`
2. 如果是 macOS, 需要时执行 `xattr -d com.apple.quarantine $(which browserwing)`
