# SLDataAPI Wiki

LabAPI 插件：**HTTP 数据查询** · **远程控制** · **语音转发/录音** · **事件 WS**

| | 版本 | tag |
|---|------|-----|
| **稳定版** | **2.6.0 PEAK** | [`v2.6.0_PEAK`](https://github.com/DNTOF/SLDataAPI/releases/tag/v2.6.0_PEAK) |
| **预发布** | **2.6.1 RIDGE**（Pre-release，含默认关闭的内测功能） | [`v2.6.1_RIDGE`](https://github.com/DNTOF/SLDataAPI/releases/tag/v2.6.1_RIDGE)（正式发布后可用） |

源码在 `main`（当前为 2.6.1 RIDGE）。自动更新只认稳定版，不会把 2.6.0 推到 2.6.1；需要内测请手动下载。

升级后若遇到边角问题，请带版本号与复现步骤 [开 Issue](https://github.com/DNTOF/SLDataAPI/issues)。

## 导航

| 页面 | 内容 |
|------|------|
| [[Architecture]] | 模块、线程模型、数据流 |
| [[HTTP-API]] | **现行** HTTP / 控制 API（2.6.x） |
| [[Beta-Features]] | **2.6.1 RIDGE 内测**：适配插件写操作、FileRoot 分块读写（默认关闭） |
| [[Old-HTTP-API]] | **历史** 2.5.x（`control_token` + 旧路径，仅对照） |
| [[WS-Control-Protocol]] | 控制 WebSocket（call / 事件） |
| [[Voice-Forwarding]] | 语音 WS（SPY） |
| [[Voice-Recording]] | 分轨 WAV + 时间轴 |
| [[Security-Model]] | 鉴权、fail-closed、远程硬拒绝、文件沙箱、DoS |
| [[Configuration]] | `config.yml` / `apikey.config` |
| [[Building]] | 编译、路径、签名、发布 |
| [[Development-Guide]] | 约定、加端点、适配插件集成、SSS、测试 |

## 版本

| 版本 | 控制鉴权 | 控制路径 | 文档 |
|------|----------|----------|------|
| **2.6.1 RIDGE（预发布）** | 同 2.6.0 | 同 2.6.0 + 内测端点（默认关） | [[HTTP-API]] · [[Beta-Features]] |
| **2.6.0 PEAK（稳定）** | API Key（`apikey.config`） | RemoteAdmin 对齐分组 | [[HTTP-API]] |
| 2.5.x 及更早 | `control_token` | 扁平路径 | [[Old-HTTP-API]] |

只读 `GET /get_sl_data` 使用强 `verify_token`（弱/出厂值 fail-closed）。控制面、语音、控制 WS 使用 API Key。

2.6.1 相对 2.6.0 默认就生效的安全变化：文件沙箱拒绝经过符号链接 / junction 的路径（见 [[Security-Model]]）。

## 链接

- 仓库：https://github.com/DNTOF/SLDataAPI
- Issues：https://github.com/DNTOF/SLDataAPI/issues
- 稳定版：https://github.com/DNTOF/SLDataAPI/releases/tag/v2.6.0_PEAK
- 预发布：https://github.com/DNTOF/SLDataAPI/releases/tag/v2.6.1_RIDGE
- 更新日志：https://github.com/DNTOF/SLDataAPI/blob/main/CHANGELOG.md
- Wiki：本站
