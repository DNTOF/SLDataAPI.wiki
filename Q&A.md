# 常见问题（Q&A）

对齐 `main` 上的当前源码（含 2.6.5-preview2）。标注「仅预发布」的条目只适用于预发布通道。没找到答案请看文末「反馈」。

---

## 安装与版本

### Q：该装哪个版本？

| 你的服务器 | 建议 |
|------|------|
| SCP:SL **14.x** 生产服 | 继续用正式版 **[2.6.4 Profundis](https://github.com/DNTOF/SLDataAPI/releases/tag/v2.6.4_Profundis)**（[Latest](https://github.com/DNTOF/SLDataAPI/releases/latest)） |
| SCP:SL **15.0** | 用预发布 **[v2.6.5-preview2_MEGAPATCH](https://github.com/DNTOF/SLDataAPI/releases/tag/v2.6.5-preview2_MEGAPATCH)**。自动更新不会把预发布推给生产服 |

旧版本不再维护。14.x 不要把 2.6.5-preview2 装到生产服。

### Q：推荐怎么安装 15.0 预发布？

优先用离线安装器 `SLDataAPI-Setup-Offline` / `.exe`，见 [[Offline-Installer]]。装完可用 `Setting` / `Setting.exe` 改配置，见 [[Setting-Config-Assistant]]。

手动安装时：

1. 核心 `SLDataAPI.dll` 放到 `LabAPI/plugins/global/`（或对应端口目录）。自动更新只替换这一份。
2. 需要的 `SLDataAPI.Module.*.dll` 放到同一插件目录，或同级 `modules/`。
3. 需要语音或命中统计时，再放入伴随插件 `EchoExpress.dll` / `HitINF.dll`。
4. 依赖 `0Harmony.dll`（2.3.x，net472）与 `Newtonsoft.Json.dll`（13.0.x）放在 `LabAPI/dependencies/global/`，游戏本身不自带。
5. LabAPI 版本过旧时插件会拒绝加载（日志里有版本不匹配提示）。当前 15.0 预发布的 `RequiredApiVersion` 为 `2.0.0`。
6. 重启服务器，启动日志里应有 `SLDataAPI v<版本> ... enabled.` 横幅，以及 `[SLDataAPI][ModuleHost] 已加载仓内模块`。

详见 [[Building]]「部署」与 [[Module-Split-and-Upgrade]]。

### Q：某个功能返回 503 `module_not_loaded`？

对应仓内模块或伴随插件没有装上。例如地图端点需要 Map，危险区 / `/control/files/*` 需要 DangerZone，`GET /get_hitbox_stats` 需要 HitINF。核心仍可启动。补上 DLL 后重启。见 [[Module-Split-and-Upgrade]]。

### Q：预发布版能装在生产服上吗？

不建议。预发布只建议在测试服使用。14.x 生产服请用 2.6.4。节日功能见 [[Holiday-Features]]。

### Q：改了 `config.yml` 没生效？

一部分键执行 `labapi reload configs` 就会生效：危险区开关和上限、`terminal_*`、`adapted_plugin_actions`、`file_root_ws`、`language`、`developer_mode`、日志降噪。端口与 TLS、传输模式、语音、回放录制、WebDAV、举报和控制日志的存放、危险区审计文件路径与条数上限、自动更新，仍然要重启。旧键 `beta_*` 会被忽略。`/control/plugins` 的 `reload` 不会重建已经监听的端口。键名写错会被静默忽略，值格式错误可能让整份配置回退默认（看启动日志里的 YamlDotNet 行号）。清单见 [[Configuration]] 开头。也可用 [[Setting-Config-Assistant]] 改配置。

### Q：`/get_sl_data` 一直 401，或者数据口根本没开？

`verify_token` 是出厂值 `your_secret_token`、空、或强度不够（长度 ≥8，且同时含大写 / 小写 / 数字 / 特殊符号）时，插件会 **fail-closed** 关闭数据口。换成强随机值（建议 ASCII 双引号包裹，别用弯引号）后重启。请求用 `Authorization: Bearer <verify_token>`。

### Q：升级前要备份什么？

备份 `config.yml` 和 `apikey.config`。从 2.6.4 升到 2.6.5-preview2 时，还要补上需要的模块 DLL 和伴随插件，见 [[Module-Split-and-Upgrade]]。从 `control_token` 改到 API Key 时，控制端换 API Key，路径改成 RA 对齐分组。对照表见 [[HTTP-API]]「自旧版升级」。

### Q：接口文字怎么换成英文？

`config.yml` 里设 `language: "en"`，然后 `labapi reload configs`（这项会马上生效）。只影响插件自己生成的文字，稳定 code 不变。见 [[Configuration]]「多语言与稳定 code」。

---

## API Key 与权限

### Q：`root` Key 怎么建？能吊销吗？

只能在服务器本地控制台执行 `sldataapi apikey create-root [note]`。每台服务器一把，永久锁定，不能 `revoke`。要清掉它只能做出厂重置。步骤见 [[Security-Model]]。

### Q：创建了 duty Key，想改成 admin，改 `apikey.config` 里的 `template` 不起作用？

Key 的角色在 `create` 时确定：duty Key 前缀是 `sld_duty_`，admin Key 是 `sld_live_`，明文前缀无法修改。`apikey.config` 只在插件启用时读取，运行中手改不会生效，而且下一次 `create` / `revoke` 会按内存里的列表重写整份文件，把手改的内容覆盖掉。手改 `template` 不是受支持的做法。

正确做法：在**服务器本地控制台**新建一把 admin Key，客户端换用新 Key，再吊销旧的：

```text
sldataapi apikey create <新id> admin [备注]
sldataapi apikey revoke <旧id>
```

明文只写进同目录的一次性文件 `apikey_once_<id>.txt`（约 5 分钟后自动删除），命令只回路径。只需放开个别端点时，可以给现有 Key 加 `endpoints_override`（改完重启），见 [[Configuration]]「apikey.config」。

### Q：为什么 `sldataapi apikey ...` 通过 `/control/console/command` 执行被拒绝？

刻意设计。`sldataapi`（别名 `slda`）全部子命令，包括 `apikey` 和 `cert`，只能在**服务器本地控制台**执行；经 HTTP 控制面或控制 WS 远程执行一律拒绝，防止拿到一把 Key 就能再造 Key。

### Q：admin Key 调 `/control/console/command`、`/control/plugins`、`/control/files/*` 返回 403？

这几类端点（还有 `/control/adapted/`）在端点目录里默认 `false`，**admin 也不自动获得**。需要时给对应 Key 写 `endpoints_override` 显式放开并重启。注意 `/control/plugins` 和 `/control/plugins/` 要**一起**设为 `true`。见 [[HTTP-API]]「默认 ACL 要点」。

### Q：Key 丢了能找回吗？

不能。磁盘只存 SHA-256 指纹。`revoke` 后重新 `create` 即可。

### Q：`/control/player/data` 找不到玩家，其他端点用同样的 `target` 却可以？

`/control/player/data` 的 `target` 先按 **UserId**（如 `7656...@steam`）精确匹配，再按 PlayerId → UserId（忽略大小写）→ 昵称解析，**不按 IP 匹配**；其他玩家类端点按 PlayerId → UserId → IP → 昵称依次解析。传 IP 查不到属预期，请改传 UserId 或 PlayerId。较旧版本只按 UserId 查找，请先升级。

### Q：admin Key 调 `/control/player/inventory` 返回 403？

旧版生成的 `apikey.config` 在 `endpoint_catalog` 里写了 `/control/player/inventory: false`（当时是 501 占位）。实现物品栏的版本加载旧文件时会自动迁移为 `true`（日志有一行提示），无需手改；duty 默认仍拒绝。若仍 403，检查该 Key 的 `endpoints_override` 或文件是否已带 `endpoint_catalog_version: 2` 且显式写了 `false`。

### Q：糖果 / 棉花糖人 / 节日物品返回 409 `holiday_inactive`？

当前游戏版本没有开启该节日（`data.active_holiday` 为当前节日，`data.required` 为需要的节日）。这是正常的结构化回应，不是故障；游戏下次开启该节日时会自动恢复，无需改插件。若 `data.simulated` 为 `true`，说明服务器设置了测试钩子环境变量 `SLDATAAPI_HOLIDAY_OVERRIDE`，去掉即可。返回 `501 feature_unavailable` 则表示当前游戏版本已没有该功能。

---

## 控制传输（HTTP / WS）

### Q：`/control/*` 全部 404，但 8081 的 `/get_sl_data` 还能用？

先看启动横幅里的 `Control API:`：

- `关闭`：`control_enabled: false`，控制面整体 404。
- `WS 模式，API Key`：`control_transport: ws`。此时控制面只接受 `ws://<host>:8081/control`（别名 `/ws/control`）的 WS 升级，HTTP `/control/*` 返回 **404** + `{"code":"transport_mismatch","use":"ws"}`。

数据口 `/get_sl_data`、`/plugins/*` 始终走 HTTP，不受 `control_transport` 影响，所以 8081 看起来「还在跑」。HTTP 与 WS 二选一（硬互斥），按客户端支持的方式改 `control_transport` 后重启。反过来，`http` 模式下连 WS 也会 404 + `"use":"http"`。

### Q：浏览器里的 WebSocket 连不上控制 WS？

握手必须带 `Authorization: Bearer <api_key>` 或 `X-SLDataAPI-Key` 请求头，浏览器原生 `WebSocket` 不能自定义握手头，Key 也**不能**放进 URL。请在后端（Node、Python、wscat 等）连接。见 [[WS-Control-Protocol]]。

---

## TLS

### Q：`tls_mode` 选 `optional` 还是 `required`？

| 场景 | 建议 |
|------|------|
| 刚升级，还有只会明文的老客户端 | `optional`（默认）：同一端口同时接受 TLS 与明文，老客户端无需改动 |
| 端口要对外网开放，客户端都支持 TLS + 指纹固定 | `required`：明文一律拒绝 |
| 前面已有反向代理做 HTTPS 终止 | `off` 或 `optional` 均可，插件端口只对代理开放 |

`tls_mode` 同时作用于 `http_port` 和 `voice_port`。改完重启。

### Q：客户端报 426 / `tls_required`？

服务器是 `tls_mode: required`，而客户端用了明文。改用 `https://` / `wss://` 并校验证书指纹；不支持 TLS 的客户端只能让服主改回 `optional`。426 响应体：

```json
{"success":false,"message":"该端口要求 TLS（tls_mode: required）：请改用 https:// / wss:// 并校验证书指纹","data":{"code":"tls_required"}}
```

### Q：证书是自签的，客户端怎么信任？要关掉证书校验吗？

不要关校验，应**固定指纹**（DER 的 SHA-256，大写十六进制、冒号分隔）。指纹从这些地方获取：

- 启动横幅末尾 `TLS: <mode>, SHA-256 <指纹>`
- 本地控制台 `sldataapi cert show`（别名 `info`；另显示有效期与证书文件路径）
- 控制 WS / 语音 WS 的 `hello` 里的 `cert_fingerprint`

`hello` 是服务端自报的，第一次请对照横幅或 `cert show` 人工确认后再固定。

### Q：明文客户端（老版本机器人、面板）升级后还能用吗？

能。默认 `optional` 下明文照常工作，行为与引入 TLS 之前相同。只有服主改成 `required` 后才需要客户端支持 TLS。

### Q：怎么换证书？换完客户端都连不上了？

本地控制台执行 `sldataapi cert regen`（别名 `regenerate` / `rotate`），新连接立即使用新证书，操作记入 `control_log`。所有固定了旧指纹的客户端都要**重新确认新指纹**，这是预期行为。证书在 `LabAPI/configs/<端口>/SLDataAPI/sld_tls.pfx`（密码在 `sld_tls.pwd`），有效期 10 年；这两个文件等同私钥，不要外传。

### Q：日志里说 TLS 证书加载失败？

`optional` 下本次按 `off`（仅明文）运行；`required` 下 fail-closed，所有连接被拒。检查插件配置目录是否可写、`sld_tls.pfx` / `sld_tls.pwd` 是否被误删或不配对；必要时 `sldataapi cert regen` 重新生成并重新分发指纹。

### Q：插件端口能直接暴露到公网吗？

HTTP 与语音端口监听在**所有网卡**上。明文端口不要直接暴露到公网：要么 `tls_mode: required` + 指纹固定 + 防火墙限制来源，要么只对内网 / 反向代理开放。见 [[Security-Model]]。

---

## 插件管理

### Q：`/control/plugins` 列表里 LabAPI 和 EXILED 插件有什么区别？

列表同时包含两类，按 `source` 区分（`labapi` / `exiled`）。`enabled` 读的是**配置文件**（LabAPI 的 `properties.yml`、EXILED 的 `is_enabled`），不是运行时状态。

- `stage` 只暂存，`apply` 才写入：LabAPI 插件写各自的 `LabAPI/configs/<端口>/<插件名>/properties.yml`，**重启服务器后生效**；EXILED 插件立即重载。
- SLDataAPI 自身不能被禁用（`self: true`）。
- 只想列表请发空对象 `{}`；带任何非空 `action`（包括 `"list"`）都按写操作计入 ACL 与审计。

见 [[HTTP-API]]「插件管理」。

---

## 语音与录音

### Q：录音 zip 怎么自动传到 WebDAV（网盘 / NAS）？

1. 安装伴随插件 EchoExpress，并按其配置打开语音与录音。
2. 安装 WebDav 模块。`webdav_upload_enabled: true`，`webdav_url` 填 **`https://`** 开头的目录 URL（或含 `{filename}` / `{file}` 的模板），按需填 `webdav_username` / `webdav_password`。
3. 重启。启动日志应出现「WebDAV 自动上传已启用」。未加载 WebDav 时不会自动上传。

填 `http://` 会被判为配置无效，本会话**跳过全部上传**（防止 Basic Auth 明文泄露）。失败按 `webdav_retry_interval_seconds` 指数退避，最多重试 `webdav_max_retries` 次。密码不会写进日志。见 [[Configuration]]、[[Voice-Recording]]。

### Q：语音服务没起来？

语音口由 EchoExpress 提供。多半是语音端口（默认 8082）被占用；没有自动换端口，换一个空闲端口后重启。另外语音默认关闭。未安装 EchoExpress 时核心不会监听 8082。

---

## 更新检查

### Q：日志提示有新版本，但没有自动安装？

目前 GitHub 上的官方 Release DLL **未强签名**，而自动安装只接受强签名构建，所以即使 `auto_update_install: true`，也只会提示不会安装。请手动下载替换核心 `SLDataAPI.dll` 后重启。自动更新不会替换模块 DLL 或伴随插件。检查在启动时进行，之后默认每 72 小时一次（`auto_update_check_interval_hours`）。

### Q：会不会被自动推到预发布版本？

不会。更新检查只看 GitHub 的 Latest 正式版，跳过 Pre-release / draft 以及 tag 名含 `preview` / `beta` / `rc` 等标识的版本。

**仅预发布**：预发布构建在同版本号的正式版发布后也会提示更新，方便从预发布回到正式版。

---

## 危险区

### Q：危险区是默认打开的吗？

不是。全盘文件、远程终端、录音与回放读取、插件安装，以及语音转发、录音上传、游戏内举报，默认都是关的。危险区还要求唯一的 `root` Key 和 SLDataAPI 原生 TLS。见 [[Danger-Zone]]。

---

## 反馈

- 普通问题 / 建议：[GitHub Issues](https://github.com/DNTOF/SLDataAPI/issues)。请写明 SLDataAPI 版本、游戏版本（正式版或 `holiday` 分支）、相关配置项（**打码** `verify_token`、API Key、WebDAV 密码）和启动日志。
- QQ 群：984840871
- **安全漏洞**：不要发公开 Issue，请通过 [GitHub Security Advisory](https://github.com/DNTOF/SLDataAPI/security/advisories/new) 私下提交，见仓库 `SECURITY.md`。
