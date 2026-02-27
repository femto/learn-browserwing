# s09: 源码构建

> 源码构建。

## 问题

你需要从源码构建并部署 BrowserWing。

## 解决方案

使用内置 Makefile 构建前后端并生成可执行文件。

## 最小步骤

```bash
# 安装依赖
make install

# 构建集成版本
make build-embedded
./build/browserwing --port 8080
```

## 试一试

1. 尝试 `make build-all`
2. 用构建产物替换已有二进制
