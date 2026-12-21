# 模块拆分与升级

2.6.5-preview2 起，SLDataAPI 不再是「只放一个 `SLDataAPI.dll`」。核心负责宿主，功能按 DLL 安装。

## 现在要放哪些文件

| 文件 | 是否必需 | 放到哪里 |
|------|----------|----------|
| `SLDataAPI.dll` | 必需 | `LabAPI/plugins/<scope>/` |
| `SLDataAPI.Module.DangerZone.dll` | 要用危险区或 `/control/files/*` 时 | 插件目录或 `modules/` |
| `SLDataAPI.Module.Replay.dll` | 要录回合回放时 | 同上 |
| `SLDataAPI.Module.Map.dll` | 要用地图 / 设施端点时 | 同上 |
| `SLDataAPI.Module.DisplayKit.dll` | 要用 15.0 屏幕 UI 时 | 同上 |
| `SLDataAPI.Module.Reports.dll` | 要游戏内举报时 | 同上 |
| `SLDataAPI.Module.SlPlayer.dll` | 要远程控制 SLPlayer 时 | 同上 |
| `SLDataAPI.Module.WebDav.dll` | 要自动上传时 | 同上 |
| `EchoExpress.dll` | 要语音转发或录音时 | 插件目录 |
| `HitINF.dll` | 要命中统计时 | 插件目录 |
| `0Harmony.dll`、`Newtonsoft.Json.dll` | 必需 | `LabAPI/dependencies/global/` |

加载器扫描插件目录和同级 `modules/` 中的 `SLDataAPI.Module.*.dll`。缺模块时核心仍启动；打到对应端点会得到：

```json
{"success":false,"message":"…","code":"module_not_loaded","data":{"code":"module_not_loaded","module":"SLDataAPI.Module.Map","endpoint":"/control/map/layout"}}
```

HTTP 状态码是 **503**。`GET /get_hitbox_stats` 在未安装 HitINF 时同样返回 `503 module_not_loaded`。

## 从 2.6.4 单 DLL 升级

1. **先看游戏版本。** 14.x 生产服继续留在 2.6.4 Profundis。15.0 才使用 2.6.5-preview2。
2. 备份 `config.yml`、`apikey.config`、录音和回放目录。
3. 用 [[Offline-Installer]]，或手动替换核心并补上需要的模块 / 伴随插件。
4. 旧配置里若还留着 `beta_adapted_plugin_actions`、`beta_file_root_ws`、`beta_round_replay`、`beta_replay_*`，这些键会被忽略。现行键名是 `adapted_plugin_actions`、`file_root_ws`、`round_replay`、`replay_max_rounds`、`replay_max_frame_bytes`。
5. 语音与命中统计改到 EchoExpress / HitINF 自己的配置。SLDataAPI 的 `voice_*`、`hitbox_stats_enabled` 仍留在 `Config` 里作兼容字段；启动横幅以 EchoExpress 实况为准。
6. 自动更新只替换 `SLDataAPI.dll`。模块和伴随插件要一起更新，否则会出现 `503 module_not_loaded` 或版本不一致。
7. 重启服务器，看启动日志里的 `[SLDataAPI][ModuleHost] 已加载仓内模块` 行。

安装器写出的初始配置会把 `round_replay` 设为 `false`。若你手动部署且沿用 LabAPI 生成的默认 `config.yml`，`Config` 代码默认值是 `round_replay: true`。

## 哪些端点依赖模块

| 路径 | 需要 |
|------|------|
| `/control/map/*` | Map |
| `/control/admin/display` | DisplayKit |
| `/control/reports` | Reports |
| `/control/plugins/slplayer` | SlPlayer |
| `/control/files/*` | DangerZone |
| `/control/danger/*`（回放除外的危险区） | DangerZone |
| `/control/danger/replays/*` | Replay；读取还要求 DangerZone 已加载 |
| `GET /get_hitbox_stats` | HitINF |
| 语音口 / 录音 | EchoExpress |

WebDav 没有独立 HTTP 端点；未加载时不会自动上传。

相关：[[Architecture]] · [[HTTP-API]] · [[Offline-Installer]] · [[Q&A]]
