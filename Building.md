# 构建与开发

## 编译

```
dotnet build -c Release
```

产物 `bin/Release/net48/SLDataAPI.dll`，部署到 `LabAPI/plugins/global/`。

## 依赖路径

编译期引用本机游戏程序集，可用 `-p:` 覆盖：
- SCPSL_DIR — 游戏程序集目录
- LABAPI_DIR — LabAPI 运行时数据目录

## 强名称签名

本地存在 key.snk 时自动启用。产物公钥令牌：3ec73bb20070fa9c。

## 目录结构

见 [[Architecture]]。
