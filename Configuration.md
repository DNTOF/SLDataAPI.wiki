# 配置参考

对齐 `main` 上的当前稳定版；预发布通道目前没有额外的配置键。键名均为 **snake_case**（LabAPI `UnderscoredNamingConvention`）。

> 不是每一项都要重启。本地执行 `labapi reload configs` 之后，下面这些**马上生效**（HTTP、`/ws/control`、终端和危险区门控都按当时的配置判断，不再停在启动时的旧值）：`danger_*` 的总开关、子开关和各项上限，`terminal_*`（含 `terminal_encoding`），`beta_adapted_plugin_actions`，`language`，`developer_mode`，以及日志降噪参数。日志会列出「立即生效 N 项」和「需要重启 N 项」，只写键名，不写值。
>
> **仍然要重启**（热重载之后还按启动时的值跑，并打 WARN）：`http_port`、`tls_mode`、`control_transport`、`push_interval_seconds`、全部 `voice_*`、`beta_round_replay` 与 `beta_replay_*`、全部 `webdav_*`、`report_*`、`control_log_*`、`danger_audit_log`、`danger_audit_max_records`、`log_directory`、全部 `auto_update_*`。`/control/plugins` 的 `reload` 会跳过 SLDataAPI 自身，也不会把已经监听的端口按新配置重建。
>
> *English*: `labapi reload configs` applies danger gates, terminal settings, `beta_adapted_plugin_actions`, `language`, `developer_mode` and the log-noise knobs immediately. Ports and TLS, transport, the push interval, voice, replay recording, WebDAV, report and control-log storage, the danger-audit path and its retention, `log_directory` and auto-update switches stay at their startup values and are named in a WARN (key names only).

## 路径

| 文件 | 位置 |
|------|------|
| `config.yml` | `LabAPI/configs/<端口或 global>/SLDataAPI/config.yml` |
| `apikey.config` | 同上目录（启用控制相关功能时生成/使用） |
| `control_log.json` / `reports.json` | 同上目录 |
| `update_check_state.json` | 同上目录（更新检查节流） |
| `sld_tls.pfx` / `sld_tls.pwd` | 同上目录（自签 TLS 证书与随机密码；等同私钥，勿外传；见 [[Security-Model]]） |
| `apikey_once_<id>.txt` | 同上目录（`apikey create` 一次性明文；约 5 分钟后自动删）。`create-root` 写 `apikey_once_root.txt` |
| `terminal-audit.log` | 默认在配置目录；可用 `terminal_audit_log` 改。受保护，见 [[Danger-Zone]] |
| `danger-audit.log` | 默认在配置目录；可用 `danger_audit_log` 改。受保护 |
| `danger-upload-index.json` | 配置目录。登记可续传上传的 part，非 root 不可读 |
| `danger-plugin-staging/` | 配置目录下的插件暂存。出厂重置会清这个目录，不会动已经装进 LabAPI / EXILED 的插件 |
| 语音录音 / 回合回放 | 默认 `VoiceRecords`；回放在同级的 `Replays/`。见 [[Voice-Recording]]、[[Danger-Zone]] |
| 插件启停 | `LabAPI/configs/<端口>/<插件名>/properties.yml`（每个插件一份，如 `LabAPI/configs/7777/SLDataAPI/properties.yml`；可用 `/control/plugins` 的 `stage` + `apply` 代写，重启生效） |

---

## 常见坑

- 错误键名被**静默忽略**。
- **任一值格式错误**可能导致整文件回退默认（启动日志会打 YamlDotNet 行号）。
- `verify_token`：建议 ASCII 双引号包裹。裸值以 `*`/`&`/`!` 开头或含未引号 `#` 会破坏 YAML。
- 弯引号 `“”` 会进入 token 内容，导致鉴权失败。
- **弱 / 出厂 `verify_token` → fail-closed**（数据口关闭；控制面未开则不绑 HTTP），见 [[Security-Model]]。
- `control_token`：**已废弃**，写入会被忽略并警告；控制面只认 API Key。

---

## config.yml

| 键 | 类型 | 默认 | 说明 |
|----|------|------|------|
| debug | bool | false | 调试日志 |
| verify_token | string | your_secret_token | 数据口；**必须改成强随机**，否则 fail-closed |
| http_port | int | 8081 | HTTP 端口：数据口常驻；控制 WS（`/control`、`/ws/control`）也在此端口 |
| push_interval_seconds | int | 8 | 快照刷新间隔（秒） |
| tls_mode | string | optional | `off` \| `optional` \| `required`：同端口自签 TLS，作用于 `http_port` 与 `voice_port`；非法值按 `optional`。见 [[Security-Model]] |
| control_enabled | bool | false | 关则 `/control/*` 全 404 |
| control_token | string | "" | **已废弃**，忽略并警告 |
| control_transport | string | http | `http` \| `ws`，硬互斥；**重启后生效** |
| auto_update_check | bool | true | 检查 GitHub Release（启动 + 周期） |
| auto_update_install | bool | true | 自动下 DLL；**未强签名构建拒绝安装**；跳过非正式 tag |
| auto_update_check_interval_hours | int | 72 | 距上次检查不足则跳过；0=仅启动查一次 |
| file_root | string | "" | 空=禁用 `/control/files/*`；路径中的符号链接 / junction 一律拒绝 |
| log_directory | string | "" | 空=自动探测 |
| voice_enabled | bool | false | 语音 WS |
| voice_port | int | 8082 | 语音端口 |
| voice_record_enabled | bool | false | 需 `voice_enabled` |
| voice_record_max_rounds | int | 10 | 最多保留局数（≤0 不清理）。按局成组删掉 zip、玩家音轨和 `speakers.json` |
| voice_record_dir | string | "" | 空=默认目录 |
| webdav_upload_enabled | bool | false | 定稿 zip 自动上传 |
| webdav_url | string | "" | **仅 https://** 目录 URL 或含 `{filename}`/`{file}` 的模板 |
| webdav_username | string | "" | Basic Auth（可空） |
| webdav_password | string | "" | Basic Auth（可空；永不入日志） |
| webdav_remote_path_prefix | string | "" | 目录前缀（模板 URL 下忽略） |
| webdav_timeout_seconds | int | 30 | 单次 PUT 超时 |
| webdav_max_retries | int | 5 | 首次失败后最多重试次数 |
| webdav_retry_interval_seconds | int | 15 | 重试基础间隔（指数退避） |
| report_enabled | bool | false | 游戏内 Esc 服务器设置面板（SSS）和 `/control/reports`。默认关 |
| report_max_records | int | 50 | |
| report_rate_limit | int | 5 | 窗口内每人次数 |
| report_rate_window_minutes | int | 30 | |
| control_log_enabled | bool | true | 侵入性操作审计 |
| control_log_max_records | int | 500 | |
| apikey_copy_to_clipboard | bool | false | Windows 创建 Key 后是否复制剪贴板 |
| beta_adapted_plugin_actions | bool | false | **内测**：适配插件写操作 `POST /control/adapted/<id>/<action>`，见 [[Beta-Features]] |
| beta_file_root_ws | bool | false | **内测**：`/control/files/stat`、`read_chunk`、`write_chunk`（仍需 `file_root`），见 [[Beta-Features]] |
| developer_mode | bool | false | 启动横幅改为完整细节（TLS 指纹、全部路径、限额），并恢复逐连接 INFO。默认关，只打紧凑横幅。热重载后，新产生的日志马上按新值来 |
| language | string | zh-CN | `zh-CN` 或 `en`。非法值回退 `zh-CN` 并在启动日志告警。热重载生效。见下文 |
| beta_round_replay | bool | false | **内测**：是否录制回合移动回放，与语音无关。默认关。读取仍走危险区。重启后生效。见 [[Danger-Zone]] |
| beta_replay_max_rounds | int | 5 | 回放保留局数。≤0 取 5，钳制 1..50。重启后生效 |
| beta_replay_max_frame_bytes | int | 33554432 | 单局未压缩 `frames.jsonl` 上限（32 MiB）。≤0 取 32 MiB，钳制 1 MiB..512 MiB。重启后生效 |
| danger_zone_enabled | bool | false | 危险区总开关。默认关。热重载生效。见 [[Danger-Zone]] |
| danger_files_enabled | bool | false | 危险区文件。要总开关为真才有意义。关则 404 `danger_files_disabled`。热重载生效 |
| danger_terminal_enabled | bool | false | 危险区终端。关则 404 `danger_terminal_disabled`。热重载生效。没有单独的 `terminal_enabled` |
| danger_recordings_enabled | bool | false | 危险区录音读取。关则 404 `danger_recordings_disabled`。热重载生效 |
| danger_plugins_enabled | bool | false | 危险区插件安装。关则 404 `danger_plugins_disabled`。热重载生效 |
| danger_replays_enabled | bool | false | 危险区回放读取。关则 404 `danger_replays_disabled`。热重载生效 |
| terminal_shell | string | "" | 空 = 操作系统默认（Windows：`cmd.exe`；Linux：`/bin/bash` 或 `/bin/sh`）。热重载生效 |
| terminal_encoding | string | auto | `auto`（Windows 用 OEM 代码页，简体中文为 936/GBK；其它系统 UTF-8）、`oem`、`ansi`、`utf-8`，或代码页数字 / 名称。非法值回退 UTF-8 并告警。热重载对新会话生效 |
| terminal_working_directory | string | "" | 空 = 服务器当前工作目录。热重载生效 |
| terminal_exec_timeout_seconds | int | 30 | 单次 `exec` 超时上限（秒）。热重载生效 |
| terminal_idle_timeout_seconds | int | 300 | 交互终端无输入多久断开（秒）。热重载生效 |
| terminal_max_session_seconds | int | 1800 | 交互终端单会话最长存活（秒）。热重载生效 |
| terminal_max_sessions | int | 2 | `exec` 与交互会话共用的并发进程数。超出返回 429。热重载生效 |
| terminal_max_output_bytes | int | 1048576 | 单次 `exec` 或单会话累计输出上限（1 MiB）。WS 触顶以 `output_limit` 关闭。热重载生效 |
| terminal_audit_log | string | "" | 空 = 配置目录下 `terminal-audit.log`（JSON Lines，受保护）。热重载生效 |
| danger_audit_log | string | "" | 空 = 配置目录下 `danger-audit.log`。**重启后生效** |
| danger_audit_max_records | int | 100000 | 危险区审计最多留多少条。≤0 取默认，上限 10000000。超过上限 10% 时原子裁掉旧行。**重启后生效** |
| danger_max_whole_file_bytes | int | 8388608 | 危险区整文件读 / 写上限（8 MiB，钳制 1 KiB..256 MiB）。超出 413 `danger_file_too_large`。热重载生效 |
| danger_max_chunk_bytes | int | 4194304 | 危险区分块单块上限（4 MiB，钳制 1 KiB..64 MiB）。超出 413 `danger_chunk_too_large`。热重载生效 |
| danger_max_body_bytes | int | 16777216 | 危险区 `files/write*` 与 `plugins/upload_chunk` 的 HTTP 体上限（16 MiB，钳制 64 KiB..512 MiB）。超出 413 `payload_too_large`。热重载生效 |
| danger_recording_chunk_bytes | int | 4194304 | 录音 `read_chunk` 单块上限（4 MiB，钳制 64 KiB..16 MiB）。没有整文件上限。超出 413 `danger_chunk_too_large`。热重载生效 |
| danger_plugin_max_bytes | int | 16777216 | 单个插件 DLL 上限（16 MiB，钳制 64 KiB..64 MiB）。超出 413 `plugin_too_large`。热重载生效 |
| danger_upload_part_max_age_hours | int | 24 | 遗弃的 `.sldpart` 和过期插件暂存 `.dll` 保留小时数。≤0 取 24，钳制 1..8760，按最后写入时间。热重载生效 |
| log_summary_interval_minutes | int | 5 | 控制通道「已建立」汇总行的最小间隔（分钟）。≤0 取 5。热重载生效 |
| log_throttle_seconds | int | 60 | 同一 IP、同一错误码的重复 WARN 节流窗口（秒）。0 = 不节流。热重载生效 |
| log_warn_total_bytes | int | 1073741824 | 单类日志总字节告警（默认 1 GiB）。严格大于才触发 `logs_too_large`。见 [[Log-Usage]] |
| log_warn_file_bytes | int | 104857600 | 单类里单个文件的字节告警（默认 100 MiB）。严格大于才触发 `logs_file_too_large` |
| log_warn_file_count | int | 1000 | 单类文件数告警。严格大于才触发 `logs_too_many_files` |

### 更新检查

- `auto_update_check: true`：启动 + 默认每 72h 静默复查 GitHub Releases。
- `auto_update_install`：仅稳定正式包；当前 DLL 未强签名时**拒绝自动安装**。
- 节流状态写在 `update_check_state.json`。

### WebDAV

- 默认关。启用后每局录音 zip 定稿可 PUT 到 `webdav_url`。
- **`webdav_url` 必须以 `https://` 开头**；填 `http://` 时启动日志警告「WebDAV 上传已启用但配置无效」，并**跳过全部上传**（防止 Basic Auth 明文泄露）。
- 不影响插件自身 HTTP/控制端口。

### 控制审计（control_log）

记录写操作；不记录只读查询。路径见 [[HTTP-API]]；duty 对 `/control/audit/list` 有 ACL 限制，见 [[Security-Model]]。

---

## apikey.config

与 `config.yml` 同目录；**勿手写明文 Key**（用 `sldataapi apikey create`）。

```yaml
keys:
  - id: bot-read
    template: duty          # create 时写入（duty|admin）
    fingerprint: "sha256:..."
    created_at: "2026-..."
    note: ""
```

Key 列表由 `sldataapi apikey` 命令维护；勿手改 fingerprint。`apikey.config` 只在插件启用时读取；运行中手改不会生效，而且下一次 `create` / `revoke` 会按内存里的列表**整份重写**该文件，把手改内容覆盖掉。要换角色请新建一把 Key（见 [[Q&A]]）。创建时明文写入一次性文件（约 5 分钟自动删）；命令只回路径。

按 Key 细调权限用 `endpoints_override`（值可为 `true` / `false` 或 `{ read: bool, write: bool }`；最长前缀匹配）：

```yaml
keys:
  - id: platform
    template: admin
    fingerprint: "sha256:..."
    endpoints_override:
      "/control/files/": { read: true, write: false }
      "/control/adapted/dntof.sample_adapted/": true
```

文件顶部的 `endpoint_catalog` 决定 admin 模板展开哪些端点；其中 `/control/console/`、`/control/plugins`、`/control/plugins/`、`/control/files/`、`/control/adapted/` 默认 `false`。改 `apikey.config` 后建议重启服务器。

---

## 传输互斥

| control_transport | HTTP `/control/*` | WS `/control` |
|-------------------|-------------------|-----------------|
| http（默认） | 可用 | 404 + `transport_mismatch` |
| ws | 404 + `transport_mismatch` | 可用 |

`/get_sl_data`、`/plugins/*` 数据口始终走 HTTP，不受此项影响。

### 多语言与稳定 code

`language` 只影响插件自己生成的 HTTP / WebSocket 文本。玩家昵称、控制台回显、封禁 / 踢出 / 解封原因这些外部内容原样透传。

`zh-CN`（默认）下，这些中文文本保持原有措辞。设成 `en` 则改成英文。非法值回退 `zh-CN`，并在启动日志里告警。

稳定 code 不随语言变：

- `role_code`：`RoleTypeId` 的枚举名，例如 `Spectator`、`Tutorial`、`NtfCaptain`
- `team_code`：`Team` 的枚举名，例如 `ClassD`、`ChaosInsurgency`、`FoundationForces`、`SCPs`、`Dead`、`OtherAlive`
- `phase_code`：`waiting` / `in_progress` / `ended`
- `warhead_code`：`inactive` / `armed` / `detonating` / `detonated`
- `error.code`（控制面错误对象里的 `code`）：snake_case，至少包括 `timeout`、`symlink_forbidden`、`unauthorized`、`forbidden`、`not_found`、`invalid_argument`

错误文本经 `Localization.T` / `Localization.F` 生成。英文结果会在一个有界缓存里记下「英文 → 中文」。推断 `error.code` 时先还原成中文，再走和 `zh-CN` 同一套规则，所以中文路径的结果不变。

插件生成的 JSON 根对象带 `lang`（`zh-CN` 或 `en`），这个字段排在既有字段后面。

*English*: set `language: "en"` to switch plugin-generated HTTP/WebSocket text to English. Stable codes and `lang` do not change with language. Player nicknames, console output, and ban/kick/revoke reasons are passed through unchanged.

### 日志降噪

控制通道每来一条连接，不再各打一行 INFO。审计和 `control_log` 仍然逐条记全。改为每 `log_summary_interval_minutes` 分钟一条汇总，外加「同一 IP 每小时第一次出现」一行。同一 IP、同一错误码的重复鉴权或门控 WARN，在 `log_throttle_seconds` 里只打一次，下一条会带上「已抑制 N 条相同告警」。`developer_mode: true` 恢复逐连接 INFO。

### 启动横幅

启动结束时打一个 70 列的 `=` 方框。按显示宽度对齐（中日韩字符算 2 列），每一行是一次日志调用。太长的值换到缩进的续行，不截断，也不用省略号。每个事实只出现一次。

默认把相关事实压成很少几行：端口 / 传输 / TLS、语音 / 录音 / 回放、危险区和子开关、内测。内测说明和 API Key 数量写在框里面。危险区终端最多留一条短 WARN。`developer_mode: true` 则打带标签的完整框：指纹、全部路径和限额。

数据口（`/get_sl_data`、`/plugins/*`）的 HTTP 监听跟 `control_transport` 无关，都会绑定（数据口 fail-closed 且控制面没开时除外）。`control_transport: ws` 时，控制面只接受 `ws://<host>:<http_port>/control`，HTTP `/control/*` 返回 404 `transport_mismatch`；`http` 则相反。改 `control_transport` 要重启，横幅才会变。

语音在单独的 `voice_port`。这个端口被占了，语音服务起不来（没有自动换端口）。证书指纹以 `developer_mode` 的完整横幅，或本地 `sldataapi cert show` 为准，见 [[Security-Model]]。

*English*: the startup banner is a 70-column `=` frame aligned by display width (CJK counts as two columns). Long values wrap and are never truncated. The default packs ports/TLS, voice/record/replay, the danger zone and beta onto a few lines, keeps the beta note and API key count inside the frame, and at most one short WARN for the danger terminal. `developer_mode: true` prints the full labeled block (fingerprint, every path and limit) and restores per-connection INFO.

### 内测开关

`beta_adapted_plugin_actions`、`beta_file_root_ws` 默认 `false`。升级后第一次加载时，LabAPI 会把这两个键以 `false` 补进 `config.yml`。`beta_adapted_plugin_actions` 在热重载清单里，改完执行 `labapi reload configs` 即可。`beta_file_root_ws` 不在「立即生效」那一组。`beta_round_replay` 与 `beta_replay_*` 在「需要重启」那一组。

适配插件写操作和文件分块默认不授权，admin 也不会自动拿到，要用 `endpoints_override` 放开。见 [[Beta-Features]]。回合回放的录制开关见上文，读取见 [[Danger-Zone]]。
