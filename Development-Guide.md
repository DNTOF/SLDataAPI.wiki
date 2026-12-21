# 开发者指南

面向在 SLDataAPI 仓库贡献功能的开发者。

源码在 **`main`**。正式稳定版见 [最新 Release](https://github.com/DNTOF/SLDataAPI/releases/latest)。预发布以 GitHub Pre-release 发布，tag 形如 `v<版本>-preview_<代号>` 或 `v<版本>-preview2_<代号>`，不再使用 `preview/*` 分支。节日功能见 [[Holiday-Features]]。

当前 `main` 上的 2.6.5-preview 面向 SCP:SL 15.0。14.x 生产服继续使用 2.6.4。

---

## 项目结构

| 目录 | 命名空间 | 职责 |
|------|----------|------|
| `Plugin.cs` | `SLDataAPI` | Enable/Disable、事件订阅、服务启动顺序 |
| `Config.cs` | `SLDataAPI` | `config.yml` 属性（snake_case） |
| `Hosting/` | `SLDataAPI.Modules` | `SLDataApiModuleHost`、模块契约、`503 module_not_loaded` |
| `Data/` | `SLDataAPI.Data` | HTTP/WS JSON DTO |
| `Control/` | `SLDataAPI.Control` | 路由 `ControlController`、WS `WsControlService`、`ControlAuth` |
| `Auth/` | `SLDataAPI.Auth` | `ApiKeyService`、`EndpointAcl`、`RemoteCommandGuard` |
| `Commands/` | `SLDataAPI.Commands` | `sldataapi` / `apikey` / `cert`（本地 only） |
| `Services/` | `SLDataAPI.Services` | `HttpServer`、`DataCollector`、`MainThreadExecutor`、`ControlLogService`、`UpdateChecker`、`SettingToolFetcher`… |
| `Integrations/` | `SLDataAPI.Integrations` | EXILED 反射、EchoExpress / HitINF 桥接、`PluginEndpointRegistry` |
| `Capture/` | `SLDataAPI.Capture` | 控制台输出 Harmony 补丁 |
| `modules/SLDataAPI.Module.*` | `SLDataAPI.Module.*` | 7 个仓内模块，不编进 `SLDataAPI.dll` |
| `isolated/` | — | EchoExpress / HitINF 的测试用纯逻辑源，核心不编译 |
| `installer/` | — | 离线安装器（Rust） |
| `config-studio/` | — | Setting 配置助手（Rust） |
| `examples/AdaptedPluginSample/` | — | 适配插件注册示例 |

架构：[[Architecture]]。编译发布：[[Building]]。模块边界：[[Module-Split-and-Upgrade]]。

---

## 强制约定

### 1. 事件链保护

LabAPI 事件 handler **必须**整体 try/catch，异常 `Log.Error` 后吞掉，不得抛回游戏。参考 `Plugin.OnRoundStarted`。

### 2. 主线程派发

```csharp
var result = MainThreadExecutor.RunOnMainThread(() =>
{
    // Unity / Mirror API
    return (200, Json(true, "ok", data));
}, out Exception err);
if (err != null)
    return (400, Json(false, err.Message));
```

纯文件、鉴权校验、序列化可不派发。超时后设置取消标志，迟到的 action 不得再执行。

### 3. 错误对外表述

`ControlController.Handle` 顶层 catch → 500 `"内部错误"`。不向客户端返回堆栈、绝对路径。

### 4. 配置 snake_case

C# `ReportMaxRecords` → YAML `report_max_records`。单字段错误可能导致整文件回退默认。

### 5. 版本注释

功能块用注释标版本，例如：

```csharp
// ===== 举报（v<版本> 推出）=====
```

`Plugin.Version` 为单一真相（版本号；代号写在 `InformationalVersion`）；`SLDataAPI.csproj` 与各模块 csproj 的 `Version` / `InformationalVersion`、README / Wiki / Release tag 对齐。新功能注释写成「v<版本> 推出，代号 <代号>」。新文件顶部加 SPDX 头：

```csharp
// Copyright (C) 2026 DNT_OF
// SPDX-License-Identifier: Apache-2.0
// Original project: https://github.com/DNTOF/SLDataAPI
```

### 6. 模块端点

属于某个仓内模块的路径，必须经 `SLDataApiModuleHost` 分发。模块未加载时返回 `503 module_not_loaded`，不要改成 404。新增模块要加入宿主白名单，并同步安装器目录、Setting 元数据与本文档。

---

## 添加控制端点

1. **`Data/ControlModels.cs`**：新增请求类（JSON 属性 snake_case）。
2. **`ControlController.Handle`**：`switch` 注册 path（RA 对齐路径）。若属于模块，走 `DispatchModuleControl`。
3. **实现** `XxxAction(string body)`：`Parse<T>` → 校验 → `MainThreadExecutor` → `(status, Json(...))`。
4. **鉴权**：`ApiKeyService.TryAuthenticate`（Bearer / `X-SLDataAPI-Key`）+ `EndpointAcl`。危险区走 `DangerZoneGate`。
5. **审计**：侵入性写操作经 `ControlLogService`（若启用）。危险区写入 `danger-audit.log`。
6. **文档**：更新 [[HTTP-API]]；历史对照仍见 [[Old-HTTP-API]]。
7. **WS**：无需 duplicate——`call.path` 与 HTTP 相同即自动兼容。

参考：`ReportsAction`、`MapFacilityAction`、broadcast / staffchat。

### 501 占位

还没实现的端点走 `Stub501`。`/control/broadcast`、`/control/staffchat`、`/control/player/inventory`、`/control/dummies` 已经实现。假人见 [[HTTP-API]]。当前游戏版本缺少对应类型时，相关调用返回 `501 feature_unavailable`。

### 远程命令护栏

`RemoteCommandGuard` 拦截经控制通道执行的 `sldataapi`/`slda`。新增本地管理命令应注册在 `Commands/` 并默认拒绝远程。

---

## 适配插件集成

第三方 LabAPI 插件引用 `SLDataAPI.dll`（编译期引用即可，部署时与 SLDataAPI 同放插件目录），在 `Enable` 里注册、`Disable` 里注销。完整示例见仓库 `examples/AdaptedPluginSample`。

### 只读注册

```csharp
bool ok = PluginEndpointRegistry.TryRegister(
    id: "dntof.sample_adapted",                 // ^[a-zA-Z0-9][a-zA-Z0-9._-]{0,63}$，建议反向域名
    name: "Adapted Plugin Sample",
    version: Version.ToString(),
    capabilities: new[] { "sample.hello" },     // ≤32
    statusCallback: () => JsonConvert.SerializeObject(new { ok = true }),  // ≤4KB
    routes: new List<AdaptedRoute>               // ≤16；GET /plugins/<id>/<route>
    {
        new AdaptedRoute { Path = "hello", Handler = _ => "{\"ok\":true}" },
    },
    out string error);
```

### 写 / 动作路由

先 `TryRegister`，再调用 `TryRegisterActions` 追加动作（每次调用**替换**该插件此前的全部动作；每插件 ≤16）。动作经控制面 `POST /control/adapted/<id>/<action>` 调用，只有服务器打开 `adapted_plugin_actions`（默认 `true`）且调用方 Key 显式获得 `/control/adapted/` 授权时才可达（见 [[Beta-Features]]）。

为兼容**旧版 SLDataAPI**（没有 `TryRegisterActions`），把调用隔离在单独的方法里并标 `NoInlining`，捕获 `MissingMethodException` / `TypeLoadException` 后退回只读：

```csharp
using System.Runtime.CompilerServices;
using System.Threading;
using Newtonsoft.Json;
using Newtonsoft.Json.Linq;
using SLDataAPI.Integrations;

private static int _bumps;

public override void Enable()
{
    // ……先 TryRegister（见上）……
    try { RegisterActions(); }
    catch (MissingMethodException) { Logger.Info("SLDataAPI 版本过旧，仅只读"); }
    catch (TypeLoadException)      { Logger.Info("SLDataAPI 版本过旧，仅只读"); }
}

[MethodImpl(MethodImplOptions.NoInlining)]
private static void RegisterActions()
{
    bool ok = PluginEndpointRegistry.TryRegisterActions("dntof.sample_adapted", new List<AdaptedAction>
    {
        new AdaptedAction
        {
            Path = "echo",                       // ^[a-zA-Z0-9][a-zA-Z0-9_-]{0,63}$
            Description = "原样返回请求体与调用方信息",
            Handler = req => JsonConvert.SerializeObject(new
            {
                echo = JToken.Parse(req.BodyJson),   // 空请求体时为 "{}"
                actor = req.Actor,                   // 调用方 API Key 的 id
                transport = req.Transport,           // "http" 或 "ws"
            }),
        },
        new AdaptedAction
        {
            Path = "bump",
            Description = "计数器 +by（1..100）",
            Handler = req =>
            {
                int by = 1;
                try
                {
                    var body = JObject.Parse(req.BodyJson);
                    if (body["by"] != null) by = (int)body["by"]!;
                }
                catch (Exception) { throw new AdaptedActionException("body must be {\"by\": <int>}"); }
                if (by < 1 || by > 100)
                    throw new AdaptedActionException("by must be 1..100");   // → 400；可传第二个参数指定 4xx
                return JsonConvert.SerializeObject(new { bumps = Interlocked.Add(ref _bumps, by) });
            },
        },
    }, out string error);

    if (!ok) Logger.Warn($"action register failed: {error}");
}

public override void Disable() => PluginEndpointRegistry.Unregister("dntof.sample_adapted");
```

要点：

- 处理器在 **Unity 主线程**执行，超时 3s；不要做阻塞 IO 或长计算。
- 请求体（`BodyJson`）与返回值各 ≤64KB；返回 JSON 字符串，返回 `null` 表示无返回体；非 JSON 文本会被当作字符串。
- 要以特定状态码拒绝时抛 `AdaptedActionException(message, statusCode)`（400–499，默认 400）；其他异常一律 500 `action handler error`，堆栈不会回给客户端。
- 每次调用都会写入 `control_log`；插件可以用 `req.Actor` 做自己的二次授权或记录。
- 内置包装 id（`dntof.sl_player`、`dntof.omega_warhead`）不能追加动作。
- 适配插件可能先于 SLDataAPI 启用；动作是否对外由 SLDataAPI 运行时判断开关，注册时机不受影响。

## SSS 游戏内 UI

模式见 Reports 模块中的举报面板（`UserSettings.ServerSpecific`）：

| 控件 | 用途 |
|------|------|
| `SSGroupHeader` | 分组标题 |
| `SSDropdownSetting` | 下拉 |
| `SSPlaintextSetting` | 文本 |
| `SSButton` + `holdTimeSeconds` | 长按提交 |

流程：`DefinedSettings` → `SendToAll()`；`ServerOnSettingValueReceived` 在主线程按 `SettingId` 处理。  
注意：`DefinedSettings` 全局单例，与其他插件可能冲突。未加载 Reports 模块时，游戏内举报面板不会出现。

---

## 本地测试

先本地执行 `sldataapi apikey create <id> admin`，再：

```bash
curl -s -X POST "http://127.0.0.1:8081/control/broadcast" \
  -H "Authorization: Bearer <api_key>" \
  -H "Content-Type: application/json" \
  -d '{"message":"ping","duration_seconds":5}'

curl -s "http://127.0.0.1:8081/get_sl_data" \
  -H "Authorization: Bearer <verify_token>"
```

仅对**自有服务器**；勿把真实密钥写进脚本。

`tests/` 下有多套独立的 net8.0 xUnit 项目，直接编译对应的纯逻辑源文件，**不引用**主工程 `SLDataAPI.csproj`。因此不需要游戏程序集、LabAPI 或 Unity。

| 套件 | 覆盖范围 |
|------|----------|
| `SLDataAPI.Auth.Tests` | 鉴权、API Key 交付、端点 ACL、终端角色硬隔离与脱敏、路径沙箱、TLS 策略、WS 调用闸门 |
| `SLDataAPI.Features.Tests` | 节日闸门、端点入参规则、模块宿主、远程终端、回放、危险区插件、Setting 拉取、15.0 探测等 |
| `SLDataAPI.Integrations.Tests` | 适配插件注册、EchoExpress 横幅探测、录音占用桥接 |
| `SLDataAPI.Tls.Tests` | TLS 证书服务 |
| `SLDataAPI.Update.Tests` | 更新检查与强名称判定 |
| `SLDataAPI.WebDav.Tests` | WebDAV 上传规则 |

```bash
dotnet test tests/SLDataAPI.Auth.Tests/SLDataAPI.Auth.Tests.csproj -c Release
dotnet test tests/SLDataAPI.Features.Tests/SLDataAPI.Features.Tests.csproj -c Release
dotnet test tests/SLDataAPI.Integrations.Tests/SLDataAPI.Integrations.Tests.csproj -c Release
dotnet test tests/SLDataAPI.Tls.Tests/SLDataAPI.Tls.Tests.csproj -c Release
dotnet test tests/SLDataAPI.Update.Tests/SLDataAPI.Update.Tests.csproj -c Release
dotnet test tests/SLDataAPI.WebDav.Tests/SLDataAPI.WebDav.Tests.csproj -c Release
```

这些测试只做逻辑回归，不能代替进服集成。

### CI

推送（含版本 tag）、Pull Request 和手动 `workflow_dispatch` 会触发 `.github/workflows/functional-tests.yml`：

- 按改动范围运行逻辑测试
- 核对本仓库必需文档与 csproj 版本标记（含各模块工程）
- **编译真实插件 DLL**，打包离线安装器（拒绝占位载荷）
- 编译并测试 Setting
- 整理未来 preview 资产：安装器、Setting、校验和

CI **会**编译插件 DLL 与安装器载荷。游戏 Managed 程序集只作编译引用，不入库。工作流制品不是 GitHub Release 附件；正式发布仍要打 tag 并上传资产，其中包括独立的 `SLDataAPI.dll`。

仓库的 Actions 策略只允许 DNTOF 拥有的 action，所以工作流用 git 检出、官方 `dotnet-install.sh` 安装 .NET 8。

WS：握手带 Bearer。见 [[WS-Control-Protocol]]。

---

## 文档分工

| 内容 | 页面 |
|------|------|
| 现行 HTTP / 控制 | [[HTTP-API]] |
| 已转正功能 | [[Beta-Features]] |
| 节日功能 | [[Holiday-Features]] |
| 常见问题 | [[Q&A]] |
| 安全 / 配置 / 构建 | [[Security-Model]] · [[Configuration]] · [[Building]] |
| 安装器 / Setting / 模块升级 | [[Offline-Installer]] · [[Setting-Config-Assistant]] · [[Module-Split-and-Upgrade]] |
| 危险区 / 日志空间 / 生态 | [[Danger-Zone]] · [[Log-Usage]] · [[Ecosystem]] |
| 旧版接口对照 | [[Old-HTTP-API]] |

---

## 发布

见 [[Building]]。带 `key.snk` 的构建才能通过自动更新的签名校验。Release 应同时提供独立 `SLDataAPI.dll`，以便自动更新替换核心。
