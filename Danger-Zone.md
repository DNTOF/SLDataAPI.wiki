# 危险区

高危能力，**默认全部关闭**。危险区门控由仓内模块 **DangerZone**（`SLDataAPI.Module.DangerZone.dll`）评估；`/control/danger/replays/*` 由 **Replay** 模块处理，其余危险区端点由 DangerZone 处理。对应模块未加载时返回 `503 module_not_loaded`。打开之后，持有这台服务器唯一的 `root` API Key、并且经 **SLDataAPI 原生 TLS** 直连的调用方，可以做无沙箱的全盘文件操作、合并审计的检索与导出，以及以游戏服务器进程当前操作系统权限运行的远程终端。反向代理终止 TLS 的头部（`X-Forwarded-Proto`、`Forwarded` 等）一律不认。

终端不在 `/control/terminal/*`，也没有 `terminal_enabled`。终端只在 `/control/danger/terminal/*`，还要再开 `danger_terminal_enabled`。文件同理，要开 `danger_files_enabled`。

非必要保持 `danger_zone_enabled: false`。配置键见 [[Configuration]]。root Key 与出厂重置见 [[Security-Model]]。

*English*: With `danger_zone_enabled: true`, a caller holding the single `root` API key over SLDataAPI native TLS gets full unjailed filesystem access, merged root audit query/export, and an unrestricted remote terminal running with the server process OS privileges. There is no `/control/terminal/*` and no `terminal_enabled`. Reverse-proxy TLS headers are ignored.

录音、插件与回放的字段级说明见仓库 [`docs/danger-recordings-replay-plugins.md`](https://github.com/DNTOF/SLDataAPI/blob/main/docs/danger-recordings-replay-plugins.md)。终端帧格式见 [`docs/terminal-websocket.md`](https://github.com/DNTOF/SLDataAPI/blob/main/docs/terminal-websocket.md)。

入口（默认端口；`tls_mode` 非 `off` 时危险区必须走原生 TLS）：

| 类型 | 地址 |
|------|------|
| 危险区 HTTP | `POST https://<host>:8081/control/danger/...` |
| 终端 WS | `wss://<host>:8081/control/danger/terminal/ws`（`danger_zone_enabled: true` 且 `danger_terminal_enabled: true`） |

---

## 门控顺序

所有 `/control/danger/*`（HTTP，以及 `/ws/control` 的 `call`）都绕过常规 `EndpointAcl`。`admin` / `duty` 就算写了 `endpoints_override` 也到不了这些端点，危险端点不进默认目录。在既有的 `tls_mode: required`（426）、`control_enabled`（404）、`control_transport`（404 `transport_mismatch`）之后，按下面的顺序判定：

1. 未鉴权 → `401` `unauthorized`（或 `auth_locked`）
2. `danger_zone_enabled: false` → `404` `danger_zone_disabled`
3. 不是 SLDataAPI 原生 TLS（忽略一切代理转发头，没有放行开关）→ `403` `danger_zone_tls_required`
4. 不是 `root` API Key → `403` `danger_zone_root_required`
5. 子开关只在 1–4 都通过之后才看。`audit/*` 只看总开关。子开关返回的 404 **不写**危险区审计：

| 路径前缀 | 子开关（默认 `false`） | 关闭时（404） |
|----------|------------------------|----------------|
| `/control/danger/files/*` | `danger_files_enabled` | `danger_files_disabled` |
| `/control/danger/terminal/*` | `danger_terminal_enabled` | `danger_terminal_disabled` |
| `/control/danger/recordings/*` | `danger_recordings_enabled` | `danger_recordings_disabled` |
| `/control/danger/plugins/*` | `danger_plugins_enabled` | `danger_plugins_disabled` |
| `/control/danger/replays/*` | `danger_replays_enabled` | `danger_replays_disabled` |
| `/control/danger/audit/*` | 仅总开关 | — |

五个子开关默认都是 `false`，并且只有 `danger_zone_enabled: true` 时才有意义。

*English*: Every `/control/danger/*` endpoint replaces normal `EndpointAcl` with this gate, checked after `tls_mode: required` / `control_enabled` / transport mismatch: (1) unauthenticated → `401 unauthorized`, (2) master switch off → `404 danger_zone_disabled`, (3) not native TLS → `403 danger_zone_tls_required`, (4) key is not `root` → `403 danger_zone_root_required`. Sub-switches are evaluated only after 1–4 pass. `audit/*` depends on the master switch only. Sub-switch 404s are not written to the danger audit.

### 只需要鉴权的探测

下面两个端点任意有效 API Key 都能调。它们绕过 ACL 和危险区门控，只保留 401，不写审计。HTTP 和 `/ws/control` 的 `call` 都可以。

- `POST /control/danger/status` → `data`：`enabled`、`files_enabled`、`terminal_enabled`、`recordings_enabled`、`plugins_enabled`、`replays_enabled`、`replay_recording_enabled`、`native_tls`、`root_key_exists`、`caller_is_root`，以及 `limits`：`whole_file_bytes`、`chunk_bytes`、`body_bytes`、`recording_chunk_bytes`、`plugin_max_bytes`、`replay_chunk_bytes`、`replay_max_frame_bytes`、`replay_max_frames`。总开关关闭时仍然返回 200。各子开关字段已经和总开关合并。`replay_recording_enabled` 反映 `round_replay`。`native_tls` 表示**这一条连接**是不是原生 TLS。
- `POST /control/whoami` → `data`：`key_id`、`role`（`root` / `admin` / `duty`）。

---

## 独立审计与文件保护

- **独立 JSONL**：所有 `/control/danger/*` 调用（含只读的 `files/list|stat|read|read_chunk`、`audit/query`、`audit/export`、`terminal/exec`、`terminal/ws`），以及已经鉴权的 403 门控拒绝（HTTP、`/ws/control` 的 `call`、`/control/danger/terminal/ws` 握手上的 `danger_zone_tls_required` / `danger_zone_root_required`，记 `success: false`），都追加进 `danger-audit.log`，**不**写入 `control_log.json`。未鉴权的 401 和 404 `danger_zone_disabled` 不记。每行有 `utc`（ISO-8601 `"o"`）、`key_id`、`ip`、`endpoint`、`body`（终端命令脱敏；`data_base64` 和其它大字段收成 `<base64 N chars>` / `<text N chars>`）、`success`、`status`、`message`。
- **路径与保留**：`danger_audit_log` 空则用 `<配置目录>/danger-audit.log`，相对路径按配置目录解析。`danger_audit_max_records` 默认 `100000`，`≤0` 取默认，上限 `10000000`。追加在锁里进行，行数在启动时扫描进内存。行数严格超过上限的 10% 时，用临时文件加替换，只留最新的 `danger_audit_max_records` 条。写盘失败是 **fail-open**（打 Error，不挡 `root` 的请求），并立刻经 `/control/logs/status` 和 WS 事件 `logs.size_warning` 发出 `write_failed` / `danger_audit_write_failed`。见 [[Log-Usage]]。
- **谁能读**：只有 `root` 且走原生 TLS 的调用方，能经 `/control/danger/audit/*` 或 `/control/danger/files/*` 读审计、录音和回放。`AuditFileGuard` 拦住这些路径：已登记的审计文件（`control_log.json`、自定义或默认的 `terminal_audit_log` / `danger_audit_log`，含 `.tmp` / `.bak` / 轮转）、已登记的目录（`VoiceRecords`、`Replays`、`danger-plugin-staging` 及其下任意子路径），以及文件名模式 `control_log*`、`terminal-audit*`、`danger-audit*`、`danger-upload-index*`、`voice_round_*`、`replay_round_*`（Windows 上不区分大小写）。非 root 的文件和日志路径一律拦截：
  - 受限的 `/control/files/*`（`list` / `read` / `write` / `stat` / `read_chunk` / `write_chunk`，以及覆盖、写入）返回 `403` `forbidden`，文案不泄露内容和路径；`files/list` 不列出受保护的文件和目录。
  - `/control/logs` 永远不列出、不读取这些文件，哪怕 `log_directory` 指到配置目录、录音目录或回放目录。
  - `/control/audit/list` 只返回常规控制审计，不含危险区或终端审计。见 [[Security-Model]]。

*English*: Danger calls and authenticated 403 gate denials append to `danger-audit.log`, not `control_log.json`. Unauthenticated 401s and 404 `danger_zone_disabled` are not logged. Retention uses `danger_audit_max_records` (default `100000`, clamp max `10000000`); past 10% over the cap the file is atomically rewritten to the newest records. Write errors are fail-open and raise `write_failed` / `danger_audit_write_failed` on `/control/logs/status` and `logs.size_warning`. `AuditFileGuard` blocks the registered audit paths, `VoiceRecords`, `Replays`, `danger-plugin-staging`, and the filename patterns above on every non-root path.

---

## 无沙箱文件

`/control/danger/files/*` 接受任意绝对路径，没有目录沙箱，也没有扩展名白名单。相对路径 → `400` `bad_request`。路径不存在 → `404` `not_found`。没设 `overwrite: true` 而目标已存在 → `409` `conflict`。IO 错误 → `500` `internal_error`。原来的受限 `/control/files/*` 不变，并且对受保护审计文件返回 `403` `forbidden`。

### 体积上限

- `danger_max_whole_file_bytes`（默认 `8388608`，8 MiB，钳制 `1024..268435456`）限制整文件 `files/read` 与 `files/write`。
  - `files/read` 读之前先看文件大小。超出 → `413` `danger_file_too_large`，`data` 含 `limit_bytes`、`size`、`use: "read_chunk"`。
  - `files/write` 在 base64 解码前按长度和填充估算字节数。超出 → `413` `danger_file_too_large`，`data` 含 `limit_bytes`、`use: "write_chunk"`。
- `danger_max_chunk_bytes`（默认 `4194304`，4 MiB，钳制 `1024..67108864`）限制单次 `read_chunk` 的 `length`（省略时默认 `min(danger_max_chunk_bytes, 1048576)`）和单次 `write_chunk` 的估算解码长度。超出在读或解码之前返回 `413` `danger_chunk_too_large`，`data` 含 `limit_bytes`。
- `danger_max_body_bytes`（默认 `16777216`，16 MiB，钳制 `65536..536870912`）限制 HTTP `POST /control/danger/files/write` 与 `write_chunk` 的请求体。其它危险区端点仍是 64 KiB。`HttpServer` 在做完 `control_enabled` / 传输模式 / 鉴权 / `POST` / 门控预检之后、**分配或读取请求体之前**检查 `Content-Length`。超出 → `413` `payload_too_large`，`data` 含 `limit_bytes`。缺失、非法或重复的 `Content-Length`，以及 `Transfer-Encoding`，都会被拒绝，不能绕过上限。

整文件 `read` / `write` 和分块 `write_chunk` 在分配、读取、解码之前就拒绝超限请求。`write_chunk` 用 `FileStream` 按 `offset` 直接落盘，不做整文件缓冲，保留 `truncate` 语义。大于整文件上限的文件可以靠分块、在有界内存里传完。

`/control`（`/ws/control`）单条 WebSocket 消息仍是 256 KiB。经 WS 分块时，单块请控制在大约 **180 KiB** 以内（给 base64 膨胀和 JSON 信封留地方）。HTTP 可以用到 `danger_max_chunk_bytes`。

*English*: `danger_max_whole_file_bytes` (default 8 MiB, clamp 1 KiB..256 MiB) guards whole-file read/write (`413 danger_file_too_large`, `use` is `read_chunk` or `write_chunk`). `danger_max_chunk_bytes` (default 4 MiB, clamp 1 KiB..64 MiB) guards chunk length (`413 danger_chunk_too_large`). `danger_max_body_bytes` (default 16 MiB, clamp 64 KiB..512 MiB) caps HTTP bodies on danger write/write_chunk, checked before the body is allocated (`413 payload_too_large`). The WS message cap stays 256 KiB; keep WS chunks at or under about 180 KiB.

| 端点 | 请求体 | 返回 `data` |
|------|--------|-------------|
| `POST /control/danger/files/list` | `{"path"}` | `path`，`entries`：`name`、`path`、`is_dir`、`size`、`modified_utc` |
| `POST /control/danger/files/stat` | `{"path"}` | `exists`、`is_dir`、`size`、`modified_utc`、`created_utc` |
| `POST /control/danger/files/read` | `{"path"}` | `data_base64`、`size`（超整文件上限 → `413 danger_file_too_large`） |
| `POST /control/danger/files/read_chunk` | `{"path","offset","length"?}` | `data_base64`、`offset`、`length`、`next_offset`、`total_bytes`、`size`、`eof`（`size` 是 `total_bytes` 的别名；`length` 默认 `min(chunk_cap, 1048576)`） |
| `POST /control/danger/files/write` | `{"path","data_base64","overwrite":false}` | `path`、`size`（会建父目录；超整文件上限 → `413 danger_file_too_large`） |
| `POST /control/danger/files/write_chunk` | `{"path","offset","data_base64","truncate":false}` | `path`、`offset`、`written`、`next_offset`、`total_bytes`、`size`（超块上限 → `413 danger_chunk_too_large`） |
| `POST /control/danger/files/write_chunk`（上传） | `{"path","upload_id","offset","data_base64","final":false,"sha256"?,"overwrite":false}` | 非最终：`path`、`upload_id`、`offset`、`written`、`next_offset`、`received_bytes`、`completed: false`。`final: true`：`path`、`upload_id`、`size`、`total_bytes`、`sha256`、`completed: true` |
| `POST /control/danger/files/upload_status` | `{"path","upload_id"}` | `path`、`upload_id`、`exists`、`received_bytes` |
| `POST /control/danger/files/upload_abort` | `{"path","upload_id"}` | `path`、`upload_id`、`deleted` |
| `POST /control/danger/files/delete` | `{"path","recursive":false}` | `path`、`deleted: true`、`is_dir` |
| `POST /control/danger/files/mkdir` | `{"path"}` | `path`、`created: true` |
| `POST /control/danger/files/move` | `{"from","to","overwrite":false}` | `from`、`to`、`moved: true` |

### 可续传上传

`write_chunk` 带上 `upload_id` 就是可续传上传。`upload_id` 要匹配 `[A-Za-z0-9_-]{8,64}`。数据先流进目标同目录的 `<文件名>.<upload_id>.sldpart`。已接收字节数就是这个 part 文件的当前长度，服务端不把进度放在内存里，重启后还能接着传。用 `upload_status` 看 `received_bytes` 再继续。

- `offset` 必须等于 `received_bytes`，否则 `409` `danger_upload_offset_mismatch`（`data` 含 `expected_offset`、`received_bytes`）。把已经收过的块再发一遍，同样是这个错误。
- `final: true` 必须带 `sha256`（64 位十六进制，大小写不敏感），可以同时带最后一块，也可以是空数据。服务端流式计算整个 part 的 SHA-256。不一致 → `422` `danger_upload_checksum_mismatch`（`data` 含 `expected`、`actual`，part 被删掉）。缺失或格式不对 → `400` `bad_request`。校验通过后，目标已存在且 `overwrite` 不是 `true` → `409` `conflict`（part 留着，可以带 `overwrite: true` 再交最终块）；否则原子替换。`final` / `sha256` 不能脱离 `upload_id` 单独用。
- 单块仍受 `danger_max_chunk_bytes` 限制。不带 `upload_id` 的 `write_chunk` 保持原来的任意偏移写入。
- `files/write`：`overwrite: false`（默认）且目标已存在 → `409` `conflict`；`overwrite: true` 则覆盖。

`danger_zone_enabled` 为真，并且 `danger_files_enabled` 或 `danger_plugins_enabled` 至少开了一个时，插件把自己创建的 part 路径记到 `<配置目录>/danger-upload-index.json`（`{"parts":[...]}`）。这个文件受 `danger-upload-index*` 前缀保护，非 root 读不了。提交成功、校验失败丢弃、或 `upload_abort` 时取消登记。启动时异步清扫一次，之后每小时一次：索引里「绝对路径且以 `.sldpart` 结尾」的过期文件，以及 `<配置目录>/danger-plugin-staging/` **直接子文件**里过期的 `*.dll` 和 `*.sldpart`（不递归）。超过 `danger_upload_part_max_age_hours`（默认 24，`≤0` 取 24，钳制 `1..8760`，按最后写入时间）就删。每删一个文件，往 `danger-audit.log` 写一条 `key_id: "system"`、`endpoint: "system:upload_part_cleanup"`、`body` 含 `path`、`age_hours`、`bytes`。

不会扫整块磁盘。索引出现之前就留下的、索引文件丢了之后留下的，或者 `factory-reset` 删掉 `danger-upload-index.json` 之后留在暂存目录以外的孤儿 `.sldpart`，不会被自动发现，要用 `upload_abort` 或 `files/delete` 自己删。

*English*: Resumable `write_chunk` is stateless: data streams into `<name>.<upload_id>.sldpart`, `offset` must equal the part length (`409 danger_upload_offset_mismatch`), and `final: true` requires `sha256` (`422 danger_upload_checksum_mismatch` deletes the part; success commits atomically). Tracked parts and expired files directly inside `danger-plugin-staging/` are swept on startup and hourly. Orphans outside that index are not discovered.

---

## 远程终端

- **单次执行**：`POST /control/danger/terminal/exec`。`control_transport: ws` 时也可以走原生 TLS 的 `/ws/control` `call`。请求体 `{"command":"...","timeout_seconds":10}`。返回 `stdout`、`stderr`、`exit_code`、`timed_out`、`truncated`、`duration_ms`。
- **交互会话**：`WSS GET /control/danger/terminal/ws`（复用 `http_port` 的原生 TLS）。握手顺序：`control_enabled`（404）→ `401` → `404 danger_zone_disabled` → `403 danger_zone_tls_required` → `403 danger_zone_root_required` → `404 danger_terminal_disabled` → 升级头（400）→ 并发上限（429 `too_many_requests`）→ 派生子进程 → `101`。
- **帧**：`hello` / `output`（`stream` 区分 `stdout` / `stderr`）/ `exit` / `error` / `pong`；客户端 `input` / `eof` / `close` / `ping`。关闭码：`1000` 正常结束、`1001` 服务停用、`4001` 空闲超时、`4002` 达到最长会话、`4003` 输出触顶。字段见 [`docs/terminal-websocket.md`](https://github.com/DNTOF/SLDataAPI/blob/main/docs/terminal-websocket.md)。
- **权限**：终端以服务器进程当前的操作系统权限直接跑，不再做宿主机提权检测，也不做命令黑名单。边界就是总开关 + 原生 TLS + 唯一锁定的 `root` Key。
- **仍然保留的防护**：追加审计 `terminal-audit.log`；敏感参数脱敏（含 `sld_live_*` / `sld_duty_*` / `sld_root_*`）；执行、空闲、最长寿命超时；`exec` 与 WS 共用 `terminal_max_sessions`（超出 429）；输出上限 `terminal_max_output_bytes`（WS 触顶以 `output_limit` 关掉）。
- **没有 PTY**：用的是标准流重定向的持久 Shell，不支持 `vim` / `top` / `htop` 这类全屏程序，也不支持终端尺寸信号。

键的默认值和热重载见 [[Configuration]]。`terminal_shell` 空则用操作系统默认（Windows 为 `cmd.exe`，Linux 为 `/bin/bash` 或 `/bin/sh`）。`terminal_encoding` 默认 `auto`：Windows 取 OEM 代码页（简体中文环境为 `936` / GBK，避免 `cmd` / `powershell` 中文乱码），其它系统为 UTF-8；也可填 `oem` / `ansi` / `utf-8` / 代码页数字或名称。非法值回退 UTF-8 并告警。这项热重载对新会话生效。`terminal_working_directory` 空则用服务器当前目录。`terminal_exec_timeout_seconds` 默认 30，`terminal_idle_timeout_seconds` 默认 300，`terminal_max_session_seconds` 默认 1800，`terminal_max_sessions` 默认 2，`terminal_max_output_bytes` 默认 `1048576`（1 MiB）。`terminal_audit_log` 空则写配置目录下的 `terminal-audit.log`。

---

## 合并审计

- `POST /control/danger/audit/query`。可选 `from`、`to`（ISO-8601 UTC 或 unix 毫秒）、`key_id`、`endpoint`（精确，或末尾 `*` 的前缀）、`ip`、`source`（`all` / `control` / `terminal` / `danger`，默认 `all`）、`cursor`、`limit`（默认 100，最大 1000）。合并 `control_log.json`、`terminal-audit.log`、`danger-audit.log`，时间倒序（新的在前）。`data` 为 `items` 和 `next_cursor`（字符串或 `null`）。游标不透明，三份来源之间分页稳定，翻页期间新写入的记录不会重复。
- `POST /control/danger/audit/export`，请求体 `{}`。`data` 含 `items`、`count`、`exported_utc`。三份来源全部合并，时间正序（旧的在前）。
- 统一字段：`source`（`control` / `terminal` / `danger`）、`time_utc`、`key_id`、`ip`、`endpoint`（如 `/control/...` 或 `terminal:exec`）、`success`、`message`，再加上该来源自己的字段。`source: "danger"` 的条目还有 `body`、`status`。

*English*: `query` filters with `source: all|control|terminal|danger` and stable cursors across the three logs. `export` returns every merged entry, oldest first.

---

## 录音读取与实时混音

要同时开 `danger_zone_enabled` 和 `danger_recordings_enabled`（仍然是 `root` + 原生 TLS）。音轨怎么落盘见 [[Voice-Recording]]。

录音 ID 必须匹配 `^voice_round_[0-9]{1,9}_[0-9]{8}_[0-9]{6}$`，否则 `400 invalid_recording_id`。`track_id` 必须匹配 `^(p[0-9]{1,9}|n[0-9]{1,10})$`。不接受客户端传入的路径。只有 `<id>.zip` 存在才算 `finalized: true`。进行中的局 `layout` 为 `null`、`finalized: false`，`timeline` / `read_chunk` / `stream` 返回 `409 recording_not_finalized`。旧的按频道分轨 zip 仍可列出和下载（`layout: "legacy_channels"`，`mix_available: false`）。

| 端点 | 请求 | 行为 |
|------|------|------|
| `POST /control/danger/recordings/list` | `limit` 可选，1..200，默认 50 | `dir_configured`、`recording_enabled`、`count`、`recordings`（新的在前）。每项含 `id`、`round_number`、`started_at`、`finalized`、`layout`、`duration_ms`、`size_bytes`、`sha256`、`mix_available`、`speakers_available`、`participants`、`tracks`、`files`（`zip` 与 `speakers`）。`size_bytes` 是 zip、散件音轨和 speakers.json 之和。zip 的 `sha256` 和 `speakers.json` 按 `(length, mtime)` 缓存 |
| `POST /control/danger/recordings/timeline` | `id`，可选 `include` / `exclude` | 返回 `<id>.speakers.json`。带了 `include` / `exclude` 就过滤 `segments`，并附 `unknown_ids`。未定稿 → `409 recording_not_finalized`。没有 sidecar，或是旧版 zip → `404 recording_speakers_missing` |
| `POST /control/danger/recordings/read_chunk` | `id`，`file` 为 `mix` / `track` / `zip` / `speakers`，可选 `track_id`、`include`、`exclude`、`offset`、`length` | `data_base64` 以及 `offset`、`length`、`next_offset`、`total_bytes`、`eof`、`content_type`。`mix` 返回确定性的 48 kHz WAV，并带 `unknown_ids`。`track` 要 `track_id`。超限 → `413 danger_chunk_too_large`。`offset` 大于总长 → `416 range_not_satisfiable`。没有这条轨 → `404 recording_track_not_found`。不能混音 → `409 recording_mix_unavailable` |
| `GET` / `HEAD /control/danger/recordings/stream` | 查询串 `id`、`file=mix\|track\|zip`，可选 `track_id`、`include`、`exclude`、`t_ms`。API Key **只**从头里读，不读查询串 | 忽略 `control_transport`。按 64 KiB 一块直接往外流（`mix` 按窗口混，不把整段放进内存或磁盘）。支持单范围 `206`（含奇数偏移）。没有 `Range` 时，`t_ms` 可以让响应从 `44 + round(t_ms * 48) * 2` 这个字节开始，状态 `206`。多范围忽略，回 `200` 全量。范围无法满足 → `416 range_not_satisfiable`。`Content-Disposition` 为 `attachment`。`HEAD` 只有头。只有没有 `Range`、或范围从 0 开始时，才记一条 `danger-audit.log` |

稳定 code 还包括 `recording_not_found`、`recording_file_missing`。混音规则（独奏 / 静音、软削波）见 [[Voice-Recording]]。

*English*: List, timeline and read_chunk are HTTP POST and WS `call`. `GET`/`HEAD .../stream` ignores `control_transport` and takes the API key from headers only. `file=mix` is a deterministic 48 kHz / 16-bit / mono WAV. `t_ms` without a `Range` header starts a `206` at byte `44 + round(t_ms * 48) * 2`. Legacy channel zips stay listable with `layout: "legacy_channels"` and `mix_available: false`.

---

## 插件上传、检查与安装

要同时开 `danger_zone_enabled` 和 `danger_plugins_enabled`（`root` + 原生 TLS）。允许安装合法的 .NET DLL，不强制签名，由 `root` 自己负责；`strong_name` 只是信息。暂存文件固定在 `<配置目录>/danger-plugin-staging/<upload_id>.dll`（需要时创建）。客户端不能传路径。该目录受 `AuditFileGuard` 保护。禁止覆盖 SLDataAPI 自己（`403 plugin_self_overwrite_forbidden`）。新 DLL **重启后才生效，而且绝不会自动重启**。只有精确带上 `confirm: "RESTART"` 才会广播 `server.restart_scheduled`，大约 5 秒后在主线程执行 `Server.Restart()`。每次安装和重启都会另写一条带完整 `sha256` 的 `plugin_install` / `plugin_restart` 审计。

| 端点 | 请求 | 行为 |
|------|------|------|
| `POST /control/danger/plugins/upload_chunk` | `upload_id`、`offset`、`data_base64`，可选 `final`、`sha256` | 复用上面的分块上传（`overwrite: true`）。另受 `danger_plugin_max_bytes` 限制（默认 16 MiB，钳制 64 KiB..64 MiB）。超出 → `413 plugin_too_large`，part 留着，可以 `upload_abort` |
| `POST /control/danger/plugins/upload_status` | `upload_id` | `path`、`upload_id`、`exists`、`received_bytes`、`staged` |
| `POST /control/danger/plugins/upload_abort` | `upload_id` | `path`、`upload_id`、`deleted`。`.sldpart` 和已经暂存的 `.dll` 一起清 |
| `POST /control/danger/plugins/inspect` | `upload_id`，可选 `target` | 只做元数据和字节启发式，**不加载、不执行** DLL。返回 `assembly_name`、`version`、`public_key_token`、`strong_name`、`framework`（`exiled` / `labapi` / `unknown`）、`target`、`target_dir`、`target_path`、`exists`、`existing_sha256`、`exiled_installed`、`self_overwrite`、`installable`、`blockers`、`restart_needed` |
| `POST /control/danger/plugins/install` | `upload_id`，可选 `target`、`overwrite`（默认 false）、`expected_sha256`、`restart`、`confirm` | 检查阻断项、`expected_sha256`、覆盖冲突，以及精确的 `confirm: "RESTART"`。经 `.sldtmp` 原子替换，然后删掉暂存 `.dll`。写 `plugin_install`（以及需要时的 `plugin_restart`）。按需广播 `server.restart_scheduled`，约 5 秒后在主线程重启 |
| `POST /control/danger/plugins/restart` | `{"confirm":"RESTART"}` | 不是精确的 `"RESTART"` → `400 restart_confirmation_required`。广播 `server.restart_scheduled`（`reason: "manual"`），写 `plugin_restart`，返回 `restart_scheduled: true`、`restart_in_seconds: 5` |

*English*: Any valid .NET DLL may be installed; signature is informational only. `inspect` never loads the DLL (`Exiled.API` → `exiled`, `LabApi` → `labapi`, otherwise `unknown`, overridable with `target`). `install` blocks self-overwrite (`403 plugin_self_overwrite_forbidden`), checks `expected_sha256` (`409 plugin_sha256_mismatch`) and overwrite (`409 conflict`), then replaces atomically. Restart requires exact `confirm: "RESTART"` (`400 restart_confirmation_required`), broadcasts `server.restart_scheduled` with `{reason, in_seconds: 5, by_key_id}`, and calls `Server.Restart()` on the main thread about five seconds later. Installed LabAPI / EXILED plugins are not touched by factory reset; the staging directory is.

字段和示例见 [`docs/danger-recordings-replay-plugins.md`](https://github.com/DNTOF/SLDataAPI/blob/main/docs/danger-recordings-replay-plugins.md)。

---

## 回合移动回放

录制和读取是分开的。录制需要 **Replay** 模块；读取还要 **DangerZone** 已加载，否则门控返回 `503 module_not_loaded`。

- **录制**只看 `round_replay`，和语音录音无关。`Config` 默认 `true`；离线安装器写出的初始配置为 `false`。保留局数 `replay_max_rounds` 默认 5，钳制 `1..50`（`≤0` 取 5）。单局未压缩 `frames.jsonl` 上限 `replay_max_frame_bytes` 默认 32 MiB，钳制 1 MiB..512 MiB（`≤0` 取 32 MiB）。这三项改完要重启，见 [[Configuration]]。
- **读取**只给唯一 `root` Key，并且要原生 TLS、`danger_zone_enabled: true`、`danger_replays_enabled: true`。访问都写入 `danger-audit.log`。

每局在主线程上按 200 ms 做轻量采样，后台线程写 `<base>.frames.jsonl.sldtmp`。每 5000 ms 打一帧全员关键帧；位移达到 0.05 m、朝向达到 5°、或房间变化时打增量帧。角色、阵营、存活、加入会立刻打一帧单人关键帧。离场写 `event: "leave"`。回合结束、服务器重启或功能停用时，后台把 `map.json` 和 `frames.jsonl` 打成 `<base>.sldreplay.zip`（先写 `.sldreplay.zip.sldtmp`，再原子改名），放在和 `VoiceRecords` 同级的 `Replays/`。

回放 ID 必须匹配 `^replay_round_[0-9]{1,9}_[0-9]{8}_[0-9]{6}$`，否则 `400 invalid_replay_id`。没有 WebSocket 定稿事件。

坐标是 `unity_world_xz`、单位米（0.01 m），朝向是整数 yaw（`0..359`），房间格子是 `gx` / `gz`（房间外，或 `Surface` 没有格子时为 `null`）。`from_ms > 0` 时，窗口会带上每位仍在场玩家截至 `from_ms` 的最新关键帧，并标 `"seed": true`。`AuditFileGuard` 保护这些文件。`factory-reset` 不删回放，见 [[Security-Model]]。

| 端点 | 请求 | 行为 |
|------|------|------|
| `POST /control/danger/replays/list` | `limit` 可选，1..200，默认 50 | `dir_configured`、`recording_enabled`、`count`、`items`（新的在前）。已定稿含 `duration_ms`、`size_bytes`、`sha256`、`frame_count`、`player_count`、`truncated`。进行中只有 `id`、`round_number`、`started_at`、`finalized: false`、`size_bytes` |
| `POST /control/danger/replays/frames` | `id`，可选 `from_ms`（默认 0）、`to_ms`、`max_frames`（默认 5000，上限 20000） | 流式读 zip 里的 `frames.jsonl`，返回 `id`、`header`、`from_ms`、`to_ms`、`frames`、`next_from_ms`、`truncated_window`。`from_ms > 0` 时先线性扫出种子关键帧 |
| `POST /control/danger/replays/map` | `id` | 返回包内 `map.json`：`coord_space: "unity_world_xz"`、`units: "meters"`、`seed`、`players`、`layout`、`rooms` |
| `POST /control/danger/replays/read_chunk` | `id`，`file` 为 `zip` / `map` / `frames`，可选 `offset`、`length` | 信封和录音分块相同，上限用 `danger_recording_chunk_bytes`。`map` / `frames` 流式解压并跳过前 `offset` 个字节 |
| `GET` / `HEAD /control/danger/replays/stream` | 查询串 `id`、`file=zip\|map\|frames`。API Key 只从头里读 | 忽略 `control_transport`（`POST` 或 WS `call` 打到这个流地址返回 `405`）。支持单范围 `206`（`zip` 可以 seek，`map` / `frames` 流式跳过）。带 `Cache-Control: no-store` 和 `X-Content-Type-Options: nosniff`。审计上，和录音流一样，只有没有 `Range` 或从 0 开始才记一条 |

*English*: Recording follows `round_replay` and does not require voice recording. The Replay module records; reading also requires DangerZone to be loaded. Reading requires `root`, native TLS, the master switch and `danger_replays_enabled`. Archives are `<id>.sldreplay.zip` (`map.json` + `frames.jsonl`) under `Replays/`, next to `VoiceRecords`. There is no WS finalize event. Factory reset leaves replays in place.

协议和示例见 [`docs/danger-recordings-replay-plugins.md`](https://github.com/DNTOF/SLDataAPI/blob/main/docs/danger-recordings-replay-plugins.md)。
