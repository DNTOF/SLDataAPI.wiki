# 安全模型

对齐 `main` 上的当前源码（含 2.6.5-preview2）。责任边界见仓库 `SECURITY.md`。危险区、受限文件端点由 DangerZone 模块处理；模块未加载时返回 `503 module_not_loaded`。

## 传输（TLS）

插件在**同一端口**上提供自签 TLS（contract v1），由 `tls_mode` 控制，`http_port`（8081）与 `voice_port`（8082）都适用：

| `tls_mode` | 行为 |
|------|------|
| `off`（也接受 `false` / `disabled`） | 只走明文 HTTP / `ws://`，不加载证书 |
| `optional`（**默认**） | 按连接首字节嗅探：`0x16` 走 TLS（`https://` / `wss://`），其他走明文；明文客户端无需改动 |
| `required` | 只接受 TLS；明文 HTTP 与明文 WS 升级一律 **426**，`data.code = "tls_required"` |

非法值按 `optional` 处理并打警告。改完须重启服务器。

- **证书**：首次启动在插件配置目录（`LabAPI/configs/<端口>/SLDataAPI/`）生成 RSA-2048 自签证书（`CN=SLDataAPI`，SHA-256，有效期约 10 年），存为 `sld_tls.pfx`，随机密码存 `sld_tls.pwd`。这两个文件等同私钥，**不要外传、不要提交到仓库**。Windows 上文件权限暂未收紧，请自己限制配置目录的访问。
- **协议**：服务端接受 TLS 1.2 / 1.3；游戏进程内的 Unity TLS 实际协商到 1.2。
- **指纹固定**：自签证书没有 CA 可校验，客户端应固定证书指纹（DER 的 SHA-256，大写十六进制、冒号分隔）。指纹在启动横幅 `TLS: <mode>, SHA-256 <指纹>`、本地命令 `sldataapi cert show`、以及控制 WS / 语音 WS 的 `hello`（`tls`、`cert_fingerprint`）里都能看到。第一次连接请对照横幅或 `cert show` 人工确认，不要盲信 `hello` 里自报的指纹。
- **轮换**：`sldataapi cert regen`（别名 `regenerate` / `rotate`）重新生成证书，新连接立即使用新证书；已固定旧指纹的客户端必须重新确认。操作写入 `control_log`（`console:sldataapi cert regen`）。
- **仅本地控制台**：`sldataapi cert show|regen` 与 `apikey` 一样，经 `/control/console/command` 或控制 WS 执行一律拒绝。
- **证书失败**：`optional` 下证书加载 / 生成失败时本次按 `off`（仅明文）运行并打 Error；`required` 下 fail-closed（明文 426，TLS 握手断开）。
- **426 响应**：

```json
{"success":false,"message":"该端口要求 TLS（tls_mode: required）：请改用 https:// / wss:// 并校验证书指纹","data":{"code":"tls_required"}}
```

> 公网暴露时建议 `tls_mode: required` + 客户端指纹固定，或继续使用反向代理（HTTPS 终止）+ 来源限制。明文端口不要直接对公网开放。

---

## 凭据

| 凭据 | 用途 |
|------|------|
| `verify_token` | 数据口：`/get_sl_data`、`/plugins/adapted` 等 |
| API Key | 控制 HTTP/WS、语音、事件订阅 |

### verify_token fail-closed

- 出厂默认 `your_secret_token`、空、或未通过强度校验（长度 ≥8 且同时含大写/小写/数字/特殊符号）时：Enable 打 Error 并**关闭数据口**；若控制面也未启用则**不绑定 HTTP**。
- 数据口优先：`Authorization: Bearer` / `X-SLDataAPI-Token` / `X-SLDataAPI-Verify-Token`。
- `?token=` 仍兼容但已弃用。

### API Key

- 磁盘仅存指纹；明文只在 `apikey create` 时写入一次性文件（命令 response 不含明文）。
- **`control_token` 已废弃**：若仍配置，启动警告后忽略，不作为鉴权。
- 锁定表与只读数据分表。
- **401** = 未认证 / Key 错；**403** = Key 对但被拒绝。

### 远程硬拒绝

- `sldataapi` / `slda` 全子命令不能经 `/control/console/command` 或控制 WS 执行。
- Key CLI（`create` / `create-root` / `revoke` / `list`）、`factory-reset` 与证书命令（`cert show` / `cert regen`）在远程一律拒绝，只允许服务器本地控制台（`ServerConsoleSender`）。RemoteAdmin 同样拒绝。
- 若另有权限插件收窄了 RemoteAdmin，仍建议同时拒绝 `sldataapi` / `slda` 的其它子命令。

### root Key（每台服务器唯一）

- 前缀 `sld_root_`，固定 id `root`，固定模板 `root`。只能在本地控制台执行 `sldataapi apikey create-root [note]`。再创建一次返回 `root_key_exists`。
- **永久锁定**：不能 `revoke`、轮换、重建或修改，返回 `root_key_locked`。普通 `create` 也不能占用 `id=root`。
- `apikey.config` 的 `templates` 不能重定义 `root`，这把 Key 上的 `endpoints_override` 会被忽略。`root` 固定放行全部常规控制面 ACL。危险区不走这套 ACL，见 [[Danger-Zone]]。
- 加载 `apikey.config` 时如果有多于一条 `root` 记录，则 **fail-closed**：这些 `root` 记录全部不能鉴权，错误日志会提示执行 `sldataapi factory-reset`。
- `apikey list` 列出全部 Key（含 `root`）的 id、template、created 和指纹前缀，不含明文。
- `create` 与 `create-root` 的明文写进 `apikey_once_<id>.txt`（root 为 `apikey_once_root.txt`）。命令只回路径，不回显密钥，也不写日志。大约 5 分钟后删除。

*English*: At most one `root` key per server (`id: root`, `template: root`, prefix `sld_root_`), created only with `sldataapi apikey create-root` on the local console. A second create fails with `root_key_exists`. The key is permanently locked (`root_key_locked` for revoke, rotate, edit, or a normal `create`). Permissions are fixed: every normal control ACL passes, and `templates` / `endpoints_override` are ignored. More than one `root` record on load fails closed and the log tells the operator to run `sldataapi factory-reset`.

### 出厂重置（仅本地控制台）

这是清掉或重建已经锁定的 `root` Key 的唯一办法，分两步：

1. `sldataapi factory-reset` 列出将删除的文件和将保留的审计文件，并签发一个 120 秒有效的 6 位随机确认码。
2. `sldataapi factory-reset confirm <code> ERASE` 才真正执行。确认码错误或过期则拒绝，不删任何文件。

**会清掉**：配置与数据目录里的状态和配置，包括 `apikey.config`（含 `root`）、自签证书和口令 `sld_tls.pfx` / `sld_tls.pwd`、`reports.json`、`update_check_state.json`、`danger-upload-index.json`、插件暂存目录 `danger-plugin-staging/`、缓存，以及插件的 `config.yml`（重启后按默认值再生）。`danger-upload-index.json` 不在保留清单里，重置之后还没传完的 `.sldpart` 会变成孤儿，之后要用 `upload_abort` 或 `files/delete` 自己删。已经装在 LabAPI / EXILED 插件目录里的插件不会被碰到。

**会留下**：控制审计、终端审计、危险区审计（含 `danger-audit*`，以及自定义的 `terminal_audit_log` / `danger_audit_log`）。语音录音和回放（`VoiceRecords`、`Replays`、`voice_round_*`、`replay_round_*`）是用户数据，原样保留。

清完会调用 LabAPI `Server.Restart()`。没有对应的 HTTP / WS 端点。

*English*: Factory reset is local-console only and two-step. The first command lists the exact delete and keep paths and issues a 6-character code valid for 120 seconds. The confirm command is `sldataapi factory-reset confirm <code> ERASE`; a wrong or expired code deletes nothing. It wipes SLDataAPI state and config (including the root key, generated TLS material, reports, the upload index, plugin staging and `config.yml`), keeps control, terminal and danger audit logs, keeps recordings and replays, then restarts the server. Installed plugins outside the staging directory are not touched. Unfinished `.sldpart` files become orphans because the upload index is deleted.

### 审计可见范围

- `control_log.json` 记录请求的远端 `ip`（HTTP 和 WS 都记）。
- `POST /control/audit/list` 只返回常规控制审计，绝不包含危险区或终端审计。`data.scope` 为 `"self"` 或 `"all"`。
- `duty` 默认没有 `/control/audit/list`。`duty` 和 `admin` 即使能调这个端点，也只能看到自己的条目（`actor` 等于自己的 key id，`scope: "self"`），响应里没有 `ip`。
- 只有 `root` 能看全量（`scope: "all"`），并且带 `ip`。
- 即便用 override 打开了更宽的读取，非 admin 也只能看到自己这条的请求体；其他 Key 的写操作 payload 显示 `[redacted]`。
- 落盘会打码常见密钥字段和 Bearer 前缀。
- `duty` 默认可以读 `/control/logs` 和 `/control/logs/status`，默认没有广播和管理聊天。`admin` 按端点目录授权；控制台、插件、文件、适配插件写操作默认关闭，要用 `endpoints_override` 单独放开。

*English*: Control audit entries record the remote `ip`. `POST /control/audit/list` returns only control-audit entries and sets `data.scope`. `duty` and `admin` see only their own entries (`scope: "self"`) and the response omits `ip`. Only `root` sees every entry (`scope: "all"`) with `ip`. Danger and terminal audit entries are never included.

### 自动更新

- 当前程序集**未强签名**时：**拒绝自动安装**（即使 `auto_update_install: true`），只打日志。
- 已签名构建要求下载文件公钥令牌与当前一致。
- 目前 GitHub Release 上的官方 DLL **未强签名**，所以实际效果是：发现新版只在日志提示，需手动替换 DLL。
- 启动 + 默认 72h 静默复查；**跳过** GitHub 上标记为 prerelease/draft，以及 tag 名含 `beta` / `alpha` / `rc` / `preview` / `dev` 等标识的版本（避免装到非正式包）。
- 检查走 GitHub `releases/latest`（本身就不返回 prerelease/draft），所以预发布（`v<版本>-preview_<代号>`）不会推给稳定版用户。
- 仅预发布构建：程序集版本带 `preview` 标记时，同版本号的正式版发布后也会提示更新（如 `x.y.z-preview` → `x.y.z`）。

### WebDAV

- 可选；默认关。启用后定稿 zip 以 **HTTPS PUT** + Basic Auth 上传。
- **只接受 `https://`**；`http://` 校验失败并跳过。
- 密码与 Authorization 头不写日志。

详见 [[HTTP-API]]、[[Configuration]]。

---

## 与旧版（`control_token`）的差异（摘要）

| 旧版 | 现行 |
|-----|------------|
| 插件端口仅明文 | 同端口自签 TLS（`tls_mode`） |
| `control_token` 控服 | API Key + ACL |
| 扁平控制路径 | RA 对齐路径（无别名） |
| 无远程硬拒绝 Key CLI | 远程一律拒绝 `sldataapi` / Key CRUD |

完整旧接口见 [[Old-HTTP-API]]。

---

## DoS 与资源上限

| 层 | 措施 |
|----|------|
| HTTP | Slowloris 总时限 15s；并发 64；头 16KB；体 64KB（危险区的整文件写入和插件分块上传另见 `danger_max_body_bytes`，[[Danger-Zone]]） |
| 控制 WS | 分片组装 30s；空闲 90s；单消息 256KB；连接 8；单连接并发 call 4 |
| 语音 WS | 连接 8；握手 10s；发送 Poll + 超时，避免主线程卡死 |

---

## 文件端点（若启用 `file_root`）

1. 路径限定在 `file_root` 内（防 `..`）；拒绝含 `:` 的路径（NTFS 备用数据流）
2. **拒绝经过符号链接 / 目录联接（junction）的路径**（不受任何开关影响）：从 `file_root` 下一级起逐级检查已存在的路径分量，任何一级是重解析点（reparse point，含悬空链接）即拒绝，错误信息 `路径经过符号链接或目录联接（junction），已拒绝（防止越出 FileRoot）`。防止在 `file_root` 里放一个指向外部的链接来绕过第 1 条。对**全部**文件端点生效：`files/list|read|write` 以及 `files/stat|read_chunk|write_chunk`。这些端点由 DangerZone 模块处理。`file_root` 本身是链接不受影响（只检查其下的分量）
3. Windows 系统目录禁读写
4. 扩展名白名单（yml/yaml/txt/json/cfg/ini/conf/config/xml/properties）
5. 禁止游戏数据目录与插件自身配置目录
6. ACL：`/control/files/` 默认拒绝，admin / `all_control_true` 也不自动授予

> 升级注意：如果你有意在 `file_root` 里放了链接 / junction，升级后经过它的路径会被拒绝；请把 `file_root` 直接指向真实目录。

## 适配插件动作

- `adapted_plugin_actions` 默认 **开**；打开后 `/control/adapted/` 仍**默认拒绝**（含 admin / `all_control_true`），须按 Key 显式授权。
- 每次调用都按写操作写入审计；插件拿到调用方 Key 的 `id`（`Actor`）与传输方式，可做二次授权。
- 插件处理器运行在主线程、超时 3s；请求 / 返回体各 ≤64KB。插件代码与 SLDataAPI 同进程同权限——**只装可信插件**。

详见 [[Beta-Features]]。

---

## 使用建议

- `control_enabled` 默认 **关**；非必要不启。
- 必须设置强随机 `verify_token`（勿用出厂默认）。
- 按需要分多把 API Key；控制面凭据泄露即等同本机控制台权限。
- `/control/console/command` 等同本机控制台——凭据泄露即沦陷。
- 对外请用 `tls_mode: required` + 指纹固定，或反代 HTTPS；同时限制来源。
