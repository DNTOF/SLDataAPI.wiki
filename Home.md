# SLDataAPI Wiki

LabAPI 插件：**HTTP 数据查询** · **远程控制** · **实时事件** · 模块化功能 DLL

| 通道 | 说明 | 下载 |
|------|------|------|
| **稳定版** | 生产服使用。SCP:SL **14.x** 请继续用 **2.6.4 Profundis** | [最新正式 Release](https://github.com/DNTOF/SLDataAPI/releases/latest) |
| **预发布** | GitHub Pre-release，只建议测试服使用。当前 `main` 上的 **2.6.5-preview2 MEGAPATCH** 面向 SCP:SL **15.0**。自动更新不会推送预发布 | [全部 Release](https://github.com/DNTOF/SLDataAPI/releases) |

源码、预发布与正式版都在 `main` 上推进，不再使用 `preview/*` 分支。具体版本号与每版改动见 [更新日志](https://github.com/DNTOF/SLDataAPI/blob/main/CHANGELOG.md)。

**第一次用？请先看 [[Quick-Start-Guide]]（新手入门指南）**：从安装到用上全部功能，一步一步带你做。

常见问题先看 [[Q&A]]。15.0 预发布建议用 [[Offline-Installer]] 安装，再用 [[Setting-Config-Assistant]] 改配置。从 2.6.4 单 DLL 升级见 [[Module-Split-and-Upgrade]]。

升级后若遇到边角问题，请带版本号与复现步骤 [开 Issue](https://github.com/DNTOF/SLDataAPI/issues)。

## 导航

| 页面 | 内容 |
|------|------|
| [[Quick-Start-Guide]] | **新手入门指南**：从零安装、5 分钟配置、开启全部功能、安全与急救命令、FAQ |
| [[Offline-Installer]] | 离线安装器 `SLDataAPI-Setup-Offline` / `.exe` |
| [[Setting-Config-Assistant]] | 配置助手 `Setting` / `Setting.exe` |
| [[Module-Split-and-Upgrade]] | 核心 + 7 个仓内模块 + 伴随插件，以及升级步骤 |
| [[Architecture]] | 模块宿主、线程模型、数据流 |
| [[HTTP-API]] | **现行** HTTP / 控制 API |
| [[Q&A]] | **常见问题**：安装、模块、API Key、TLS、传输模式、更新检查、反馈渠道 |
| [[Beta-Features]] | 已转正功能：适配插件写操作、FileRoot 分块读写、回合回放（配置键已去掉 `beta_` 前缀） |
| [[Danger-Zone]] | **危险区**（默认关闭）：全盘文件、远程终端、录音与回放读取、插件安装 |
| [[Log-Usage]] | 日志体积与危险区审计写失败告警 |
| [[Holiday-Features]] | 节日相关字段、节日专属功能与自动回退 |
| [[Ecosystem]] | 官方客户端与第三方集成 |
| [[Old-HTTP-API]] | **历史** 旧版接口（`control_token` + 旧路径，仅对照） |
| [[WS-Control-Protocol]] | 控制 WebSocket（call / 事件） |
| [[Voice-Forwarding]] | 语音 WS（伴随插件 EchoExpress） |
| [[Voice-Recording]] | 按玩家分轨、说话人索引与按需混音（EchoExpress） |
| [[Security-Model]] | TLS、鉴权、fail-closed、远程硬拒绝、文件沙箱、DoS |
| [[Configuration]] | `config.yml` / `apikey.config` |
| [[Building]] | 编译、路径、签名、发布 |
| [[Development-Guide]] | 约定、加端点、适配插件集成、SSS、测试 |

## 鉴权一览

| 通道 | 凭据 |
|------|------|
| 只读数据口 `GET /get_sl_data` 等 | 强 `verify_token`（弱 / 出厂值 fail-closed） |
| 控制面、控制 WS | API Key（`apikey.config`），按 Key 的 ACL 授权 |
| 语音（EchoExpress） | 见 EchoExpress 自身配置与 [[Voice-Forwarding]] |
| 旧版（已废弃） | `control_token` + 扁平路径，见 [[Old-HTTP-API]] |

传输：`tls_mode` 默认 `optional`，同一端口同时接受自签 TLS 与明文（明文客户端无需改动）。见 [[Security-Model]]。

未安装对应仓内模块或伴随插件时，相关端点返回 `503`，`code` 为 `module_not_loaded`。

## 链接

- 仓库：https://github.com/DNTOF/SLDataAPI
- Issues：https://github.com/DNTOF/SLDataAPI/issues
- 最新稳定版：https://github.com/DNTOF/SLDataAPI/releases/latest
- 全部 Release（含预发布）：https://github.com/DNTOF/SLDataAPI/releases
- 更新日志：https://github.com/DNTOF/SLDataAPI/blob/main/CHANGELOG.md
- 安装器源码：[installer/](https://github.com/DNTOF/SLDataAPI/tree/main/installer)
- 配置助手源码：[config-studio/](https://github.com/DNTOF/SLDataAPI/tree/main/config-studio)
- Wiki：本站
