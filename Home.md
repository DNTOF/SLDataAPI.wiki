# SLDataAPI Wiki

LabAPI 插件：**HTTP 数据查询** · **远程控制** · **语音转发/录音** · **事件 WS**

## 🎉 正式发布：2.6.0 PEAK

**SLDataAPI 2.6.0（开发代号 PEAK）已在 `main` 正式发布。**

- Release：https://github.com/DNTOF/SLDataAPI/releases/tag/v2.6.0_PEAK  
- 这是一次跨大版本升级（鉴权、控制路径、配置习惯都有变化）。尽管已做安全硬化与本地冒烟，**真实服 / 第三方客户端仍可能踩坑**——请先在测试服验证，发现问题请积极开 [Issues](https://github.com/DNTOF/SLDataAPI/issues)（附版本号 `v2.6.0 PEAK`、LabAPI/游戏版本、日志与复现步骤；勿贴明文 API Key / `verify_token` / WebDAV 密码）。

中秋快乐。愿你这边的服务器也团圆、少炸服。

## 导航

| 页面 | 内容 |
|------|------|
| [[Architecture]] | 模块、线程模型、数据流 |
| [[Preview-HTTP-API]] | **2.6.0 PEAK（现行）**：HTTP/控制 API（页名历史遗留） |
| [[HTTP-API]] | **历史 2.5.x**：`control_token` + 旧扁平路径（仅供对照） |
| [[WS-Control-Protocol]] | 控制 WebSocket（call / 事件） |
| [[Voice-Forwarding]] | 语音 WS（SPY） |
| [[Voice-Recording]] | 分轨 WAV + 时间轴 |
| [[Security-Model]] | 鉴权、fail-closed、远程硬拒绝、DoS |
| [[Configuration]] | `config.yml` / `apikey.config` |
| [[Building]] | 编译、路径、签名、发布 |
| [[Development-Guide]] | 约定、加端点、SSS、测试 |

## 版本线

| 分支 / 标签 | 版本 | 控制鉴权 | 控制路径 |
|-------------|------|----------|----------|
| `main` · tag `v2.6.0_PEAK` | **2.6.0 PEAK（现行正式）** | API Key + `apikey.config` | RA 对齐（见 [[Preview-HTTP-API]]） |
| 历史 | 2.5.x Nexus 及更早 | `control_token` | 扁平（见 [[HTTP-API]]） |
| 历史预览 | `v2.6.0-preview-DevOnly` | API Key（已由 PEAK 取代） | 同 2.6 路径 |

只读 `GET /get_sl_data` 使用强 `verify_token`（fail-closed）；控制面 / 语音 / 控制 WS 使用 API Key。

## 链接

- 仓库：https://github.com/DNTOF/SLDataAPI  
- Issues：https://github.com/DNTOF/SLDataAPI/issues  
- 正式包：https://github.com/DNTOF/SLDataAPI/releases/tag/v2.6.0_PEAK  
