# SLDataAPI Wiki

LabAPI 插件：**HTTP 数据查询** · **远程控制** · **语音转发/录音** · **事件 WS**

当前正式版：**2.6.0 PEAK**（`main` · tag [`v2.6.0_PEAK`](https://github.com/DNTOF/SLDataAPI/releases/tag/v2.6.0_PEAK)）。

大版本升级后若遇到边角问题，请带版本号与复现步骤 [开 Issue](https://github.com/DNTOF/SLDataAPI/issues)。

## 导航

| 页面 | 内容 |
|------|------|
| [[Architecture]] | 模块、线程模型、数据流 |
| [[HTTP-API]] | **现行** HTTP / 控制 API（2.6.0 PEAK） |
| [[Old-HTTP-API]] | **历史** 2.5.x（`control_token` + 旧路径，仅对照） |
| [[WS-Control-Protocol]] | 控制 WebSocket（call / 事件） |
| [[Voice-Forwarding]] | 语音 WS（SPY） |
| [[Voice-Recording]] | 分轨 WAV + 时间轴 |
| [[Security-Model]] | 鉴权、fail-closed、远程硬拒绝、DoS |
| [[Configuration]] | `config.yml` / `apikey.config` |
| [[Building]] | 编译、路径、签名、发布 |
| [[Development-Guide]] | 约定、加端点、SSS、测试 |

## 版本

| 版本 | 控制鉴权 | 控制路径 | 文档 |
|------|----------|----------|------|
| **2.6.0 PEAK（现行）** | API Key（`apikey.config`） | RemoteAdmin 对齐分组 | [[HTTP-API]] |
| 2.5.x 及更早 | `control_token` | 扁平路径 | [[Old-HTTP-API]] |

只读 `GET /get_sl_data` 使用强 `verify_token`（弱/出厂值 fail-closed）。控制面、语音、控制 WS 使用 API Key。

## 链接

- 仓库：https://github.com/DNTOF/SLDataAPI
- Issues：https://github.com/DNTOF/SLDataAPI/issues
- 正式包：https://github.com/DNTOF/SLDataAPI/releases/tag/v2.6.0_PEAK
- Wiki：本站
