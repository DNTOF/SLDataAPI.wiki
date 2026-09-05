# SLDataAPI Wiki

**LabAPI 原生插件 · 数据查询 + 远程管理 + 语音取证**

## 页面导航

| 页面 | 内容 |
|------|------|
| [[Architecture]] | 架构概览：模块划分、线程模型、数据流 |
| [[HTTP-API]] | REST 接口完整参考（数据查询 + 全部控制端点） |
| [[WS-Control-Protocol]] | WebSocket 长连接协议（call / events 双通道） |
| [[Voice-Recording]] | 录音取证：文件格式、频道分轨、时间轴日志 |
| [[Voice-Forwarding]] | 语音转发（SPY）：端点、帧格式、实现要点 |
| [[Security-Model]] | 安全模型：鉴权、锁定分表、DoS 防护、责任边界 |
| [[Configuration]] | 配置项完整参考（snake_case 键名 + 默认值） |
| [[Building]] | 构建指南：依赖路径、签名、目录结构 |
| [[Development-Guide]] | 开发者上手指南：结构、约定、端点流程、SSS UI、发布 |
| [[Preview-HTTP-API]] | **Preview / DevOnly（v2.6 Kerckhoffs）**：双轨鉴权 + RA 重对齐控制路径（勿用于生产自动更新） |

## 当前版本

**稳定线 `main`：** **v2.5.4**（代号 GIS,GNSS,RS!）· LabAPI 原生插件 · .NET Framework 4.8

**预览线 `preview/v2.6.0-DevOnly`：** **v2.6.0-preview-DevOnly**（代号 Kerckhoffs）· 见 [[Preview-HTTP-API]] · 11 月计划合入正式 2.6.0

## 相关链接

- Issue: https://github.com/DNTOF/SLDataAPI/issues
- Discussions: https://github.com/DNTOF/SLDataAPI/discussions