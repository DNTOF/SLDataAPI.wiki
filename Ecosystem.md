# 客户端与集成

## 官方客户端

### [SLConsole](https://github.com/DNTOF/SLConsole)

Android 原生的管理与监控客户端（Kotlin · Jetpack Compose）。直连 SLDataAPI，不经过中间平台。凭据用 AndroidKeyStore 加密，只放在本机。

- 概览监控、玩家管理、远程控制台
- 用种子重建地图，玩家实时定位，灯光 / 门 / 电梯
- 实时事件，以及 48 kHz 语音监听
- 封禁、日志、审计、插件、文件、举报
- 多台服务器之间一键切换

### [Foundation Console](https://github.com/DNT-118/FoundationConsole)

服主团队自己部署的 Web 管理平台（React 19 · Node.js）。浏览器不拿游戏服凭据，全部由平台后端代理。

- 多台服务器放在一起管，一条 WebSocket 同时走状态和控制
- `admin` / `user` / `guest` 三种角色，后端强制鉴权
- 注册、登录、两步验证、服务端会话
- 凭据用 AES-256-GCM 加密存放，没有外部数据库，没有遥测
- 代理状态和语音的 WebSocket

## 集成

| 项目 | 说明 |
|------|------|
| [astrbot_plugin_sl_query](https://github.com/DNTOF/astrbot_plugin_sl_query) | AstrBot 插件。`/bindlab <IP> <verify_token>` 之后，`/sl` 会带上 `[LAB]` 标记 |
| [AdaptedPluginSample](https://github.com/DNTOF/SLDataAPI/tree/main/examples/AdaptedPluginSample) | 仓库里的适配插件示例：把自己的状态和操作挂到 SLDataAPI 上。插件侧写法见 [[Development-Guide]] |
