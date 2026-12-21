# 架构概览

.NET Framework 4.8 · LabAPI 原生插件 · 模块化宿主。

核心程序集是 `SLDataAPI.dll`。功能按 DLL 拆开：`SLDataApiModuleHost` 发现并加载 7 个仓内模块，语音与命中统计由伴随插件提供。对齐 `main` 上的当前源码（含 2.6.5-preview2）。

未加载对应模块或伴随插件时，相关端点返回 **`503 module_not_loaded`**，核心仍可启动。

## 组件

| 组件 | 程序集 | 职责 |
|------|--------|------|
| 核心 | `SLDataAPI.dll` | 生命周期、HTTP/WS、鉴权、数据快照、常规控制、事件、适配插件注册、模块宿主 |
| DangerZone | `SLDataAPI.Module.DangerZone.dll` | 危险区文件 / 终端 / 审计 / 插件安装，以及受限 `/control/files/*` |
| Replay | `SLDataAPI.Module.Replay.dll` | 回合移动回放录制与 `/control/danger/replays/*` |
| Map | `SLDataAPI.Module.Map.dll` | `/control/map/*`、布局与导出 |
| DisplayKit | `SLDataAPI.Module.DisplayKit.dll` | `/control/admin/display`（SCP:SL 15.0 屏幕 UI） |
| Reports | `SLDataAPI.Module.Reports.dll` | 游戏内举报与 `/control/reports` |
| SlPlayer | `SLDataAPI.Module.SlPlayer.dll` | `/control/plugins/slplayer` |
| WebDav | `SLDataAPI.Module.WebDav.dll` | 定稿文件 WebDAV 上传队列 |
| EchoExpress | `EchoExpress.dll` | 伴随插件：语音转发与按玩家分轨录音 |
| HitINF | `HitINF.dll` | 伴随插件：11 区命中统计；`GET /get_hitbox_stats` 经核心桥接 |

模块 ID：

- `sldataapi.module.dangerzone`
- `sldataapi.module.replay`
- `sldataapi.module.map`
- `sldataapi.module.displaykit`
- `sldataapi.module.reports`
- `sldataapi.module.slplayer`
- `sldataapi.module.webdav`

加载器扫描插件目录以及同级非符号链接的 `modules/` 子目录中的 `SLDataAPI.Module.*.dll`。只接受官方白名单程序集。

## 目录与命名空间

```
SLDataAPI/
├── Plugin.cs              # 生命周期、LabAPI 事件、服务编排
├── Config.cs              # config.yml 映射
├── Log.cs
├── Hosting/               # SLDataApiModuleHost · 模块契约
├── Data/                  # Models.cs · ControlModels.cs（DTO）
├── Control/               # ControlController · WsControlService · ControlAuth
├── Auth/                  # ApiKeyService · EndpointAcl · RemoteCommandGuard
├── Commands/              # sldataapi apikey * / cert *（仅本地控制台）
├── Services/              # HttpServer · DataCollector · MainThreadExecutor · TlsCertificateService · SettingToolFetcher · …
├── Integrations/          # EXILED 反射桥 · EchoExpress / HitINF 桥接 · PluginEndpointRegistry
├── Capture/               # Harmony：控制台输出捕获
├── modules/               # 7 个仓内模块工程（不编进 SLDataAPI.dll）
├── isolated/              # EchoExpress / HitINF 的测试用纯逻辑源（不编进核心）
├── installer/             # 离线安装器
└── config-studio/         # Setting 配置助手
```

语音实现已不在核心的 `Voice/` 目录中编译。见仓库 `isolated/README.md`。

## 请求路径（简化）

```
:8081 新连接
  → 首字节嗅探（tls_mode: optional）：0x16 → TLS（自签证书）；其他 → 明文
  → required 下明文直接 426

GET /get_sl_data  ·  GET /plugins/adapted
  → HttpServer → verify_token（头优先）→ DataCollector 快照 / 适配插件发现

GET /get_hitbox_stats
  → 桥接 HitINF；未加载 → 503 module_not_loaded

POST /control/*
  → HttpServer → ApiKeyService + EndpointAcl
  → ControlController.Handle
  → 模块端点：DispatchModuleControl；模块缺失 → 503 module_not_loaded
  → MainThreadExecutor（游戏 API）→ {success,message,data}

WS /control
  → WsControlService 握手（API Key）→ Session
  → call → 线程池 → 同上 Handle
  → subscribe_events → 事件广播
  → hello.features：adapted_actions / file_chunks / round_replay（后两项还要求对应模块已加载）

语音
  → EchoExpress 独立端口（默认 8082）；核心不再自己监听语音口
```

旧版曾用 `control_token` + 扁平 `/control/*` 路径，见 [[Old-HTTP-API]]。

## 线程模型

| 线程 | 职责 |
|------|------|
| Unity 主线程 | 游戏状态、MEC、模块生命周期钩子 |
| HTTP 线程池 | 连接、控制逻辑、JSON 序列化 |
| WS 读线程 | 每连接阻塞读帧 |
| WS 工作池 | 执行 `ControlController.Handle` |
| 模块后台线程 | 回放写盘、危险区审计、WebDAV 上传等 |

**约束：** 除纯 IO/序列化外，触碰 Unity/Mirror 必须 `MainThreadExecutor.RunOnMainThread`（默认 5s 超时；超时后取消标志，防「报超时仍执行」的双重执行）。

## 关键设计

### 快照

`DataCollector` 在主线程构建完整 `ServerData`，原子替换缓存；HTTP 只读 volatile 引用。

### 模块隔离

模块初始化失败会被隔离，不拖垮核心。路由层在模块槽为空时返回 503，而不是 404。

### 鉴权分表

`verify_token` 失败计数与 API Key 失败计数分离，避免低权限接口刷锁高权限通道。

### 控制传输互斥

`control_transport` 为 `http` 或 `ws` 硬互斥；错模式返回 `transport_mismatch`。

## 扩展阅读

加端点、SSS、测试：[[Development-Guide]]。安全边界：[[Security-Model]]。安装与升级：[[Offline-Installer]] · [[Module-Split-and-Upgrade]]。
