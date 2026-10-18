# SLDataAPI Wiki

LabAPI 插件：**HTTP 数据查询** · **远程控制** · **语音转发/录音** · **事件 WS**

| | 版本 | tag |
|---|------|-----|
| **稳定版** | **2.6.1 Mores**（同端口自签 TLS + 默认关闭的内测功能） | [`v2.6.1_Mores`](https://github.com/DNTOF/SLDataAPI/releases/tag/v2.6.1_Mores) |
| **预发布** | **2.6.2-preview Holiday26**（仅适配 SCP:SL 14.2.8 万圣节测试版） | [`v2.6.2-preview_Holiday26`](https://github.com/DNTOF/SLDataAPI/releases/tag/v2.6.2-preview_Holiday26) |
| 上一稳定版 | 2.6.0 PEAK | [`v2.6.0_PEAK`](https://github.com/DNTOF/SLDataAPI/releases/tag/v2.6.0_PEAK) |

源码：`main` 为 **2.6.1 Mores**；预发布在分支 `preview/v2.6.2-holiday`，未合入 `main`。2.6.1 曾以 **2.6.1-preview RIDGE**（[`v2.6.1-preview_RIDGE`](https://github.com/DNTOF/SLDataAPI/releases/tag/v2.6.1-preview_RIDGE)）预发布。

常见问题先看 [[Q&A]]。

升级后若遇到边角问题，请带版本号与复现步骤 [开 Issue](https://github.com/DNTOF/SLDataAPI/issues)。

## 导航

| 页面 | 内容 |
|------|------|
| [[Architecture]] | 模块、线程模型、数据流 |
| [[HTTP-API]] | **现行** HTTP / 控制 API（2.6.x） |
| [[Q&A]] | **常见问题**：安装、API Key、TLS、传输模式、更新检查、反馈渠道 |
| [[Beta-Features]] | **内测开关**（2.6.1 起，默认关闭）：适配插件写操作、FileRoot 分块读写 |
| [[Holiday-Preview]] | **仅 2.6.2-preview**：14.2.8 节日分支新增字段与参数 |
| [[Old-HTTP-API]] | **历史** 2.5.x（`control_token` + 旧路径，仅对照） |
| [[WS-Control-Protocol]] | 控制 WebSocket（call / 事件） |
| [[Voice-Forwarding]] | 语音 WS（SPY） |
| [[Voice-Recording]] | 分轨 WAV + 时间轴 |
| [[Security-Model]] | TLS、鉴权、fail-closed、远程硬拒绝、文件沙箱、DoS |
| [[Configuration]] | `config.yml` / `apikey.config` |
| [[Building]] | 编译、路径、签名、发布 |
| [[Development-Guide]] | 约定、加端点、适配插件集成、SSS、测试 |

## 版本

| 版本 | 控制鉴权 | 控制路径 | 文档 |
|------|----------|----------|------|
| **2.6.2-preview Holiday26（预发布）** | 同 2.6.1 | 同 2.6.1 + 节日字段 / `effect_intensity` | [[Holiday-Preview]] |
| **2.6.1 Mores（稳定）** | 同 2.6.0；可选同端口 TLS | 同 2.6.0 + 内测端点（默认关） | [[HTTP-API]] · [[Beta-Features]] |
| 2.6.0 PEAK | API Key（`apikey.config`） | RemoteAdmin 对齐分组 | [[HTTP-API]] |
| 2.5.x 及更早 | `control_token` | 扁平路径 | [[Old-HTTP-API]] |

只读 `GET /get_sl_data` 使用强 `verify_token`（弱/出厂值 fail-closed）。控制面、语音、控制 WS 使用 API Key。

2.6.1 相对 2.6.0 默认就生效的变化：`tls_mode` 默认 `optional`，首次启动生成自签证书，同端口同时接受 TLS 与明文（明文客户端无需改动）；文件沙箱拒绝经过符号链接 / junction 的路径。见 [[Security-Model]]。

## 链接

- 仓库：https://github.com/DNTOF/SLDataAPI
- Issues：https://github.com/DNTOF/SLDataAPI/issues
- 稳定版：https://github.com/DNTOF/SLDataAPI/releases/tag/v2.6.1_Mores
- 预发布：https://github.com/DNTOF/SLDataAPI/releases/tag/v2.6.2-preview_Holiday26
- 更新日志：https://github.com/DNTOF/SLDataAPI/blob/main/CHANGELOG.md
- Wiki：本站
