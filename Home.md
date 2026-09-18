# SLDataAPI Wiki

LabAPI 插件：**HTTP 数据查询** · **远程控制** · **语音转发/录音** · **事件 WS**

## 导航

| 页面 | 内容 |
|------|------|
| [[Architecture]] | 模块、线程模型、数据流 |
| [[HTTP-API]] | **稳定 2.5.x**：REST 参考（`control_token` + 旧路径） |
| [[Preview-HTTP-API]] | **预览 2.6**：API Key、RA 对齐路径、迁移对照 |
| [[WS-Control-Protocol]] | 控制 WebSocket（call / 事件） |
| [[Voice-Forwarding]] | 语音 WS（SPY） |
| [[Voice-Recording]] | 分轨 WAV + 时间轴 |
| [[Security-Model]] | 鉴权、锁定、DoS、责任边界 |
| [[Configuration]] | `config.yml` / `apikey.config` |
| [[Building]] | 编译、路径、签名、发布 |
| [[Development-Guide]] | 约定、加端点、SSS、测试 |

## 版本线

| 分支 | 版本 | 控制鉴权 | 控制路径 |
|------|------|----------|----------|
| `main` | 2.5.4 | `control_token` + `X-Control-Token` | 扁平（见 [[HTTP-API]]） |
| `preview/v2.6.0-DevOnly` | 2.6.0-preview-DevOnly | API Key + `apikey.config` | RA 对齐（见 [[Preview-HTTP-API]]） |

只读 `GET /get_sl_data` 两线均用 `verify_token`。

## 链接

- 仓库：https://github.com/DNTOF/SLDataAPI  
- Issues：https://github.com/DNTOF/SLDataAPI/issues  
