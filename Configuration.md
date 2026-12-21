# 配置参考

对齐 `main` 上的当前源码。键名均为 **snake_case**（LabAPI `UnderscoredNamingConvention`）。也可用 [[Setting-Config-Assistant]] 改这些键。

> 不是每一项都要重启。本地执行 `labapi reload configs` 之后，未列入「仅重启」集合的键**马上生效**（HTTP、`/ws/control`、终端和危险区门控都按当时的配置判断）。日志会列出「立即生效 N 项」和「需要重启 N 项」，只写键名，不写值。
>
> **仍然要重启**（`ConfigReloadDiff.RestartOnly`）：`http_port`、`tls_mode`、`control_transport`、`push_interval_seconds`、`voice_enabled`、`voice_port`、`voice_record_enabled`、`voice_record_max_rounds`、`voice_record_dir`、`round_replay`、`replay_max_rounds`、`replay_max_frame_bytes`、全部 `webdav_*`、全部 `report_*`、`control_log_enabled`、`control_log_max_records`、`danger_audit_log`、`danger_audit_max_records`、`log_directory`、`auto_update_check`、`auto_update_install`、`auto_update_check_interval_hours`。`/control/plugins` 的 `reload` 会跳过 SLDataAPI 自身，也不会把已经监听的端口按新配置重建。
>
> 旧键 `beta_adapted_plugin_actions`、`beta_file_root_ws`、`beta_round_replay`、`beta_replay_max_rounds`、`beta_replay_max_frame_bytes` **已被替换且不再兼容**，写了会被忽略。
>
> *English*: `labapi reload configs` applies every key that is not in the restart-only set. Restart-only keys stay at their startup values and are named in a WARN (key names only). Stale `beta_*` keys are ignored.

语音与命中统计已分别交给伴随插件 EchoExpress、HitINF。`Config` 里仍保留 `voice_*`、`hitbox_stats_enabled`、`hitbox_fine_use_hitreg_event` 作为兼容字段；实际语音口与命中统计以伴随插件配置和加载状态为准。启动横幅读取 EchoExpress 实况。

模块未加载时，对应功能即使配置为开启也不会生效，端点返回 `503 module_not_loaded`。见 [[Module-Split-and-Upgrade]]。

## 路径

| 文件 | 位置 |
|------|------|
| `config.yml` | `LabAPI/configs/<端口或 global>/SLDataAPI/config.yml` |
| `apikey.config` | 同上目录（启用控制相关功能时生成/使用） |
| `control_log.json` / `reports.json` | 同上目录 |
| `update_check_state.json` | 同上目录（更新检查节流） |
| `sld_tls.pfx` / `sld_tls.pwd` | 同上目录（自签 TLS 证书与随机密码；等同私钥，勿外传；见 [[Security-Model]]） |
| `apikey_once_<id>.txt` | 同上目录（`apikey create` 一次性明文；约 5 分钟后自动删）。`create-root` 写 `apikey_once_root.txt` |
| `verify_token.once` | 离线安装器写入的一次性口令文件，阅读后删除 |
| `Setting` / `Setting.exe` | 插件可能按平台拉取到配置目录，见 [[Setting-Config-Assistant]] |
| `terminal-audit.log` | 默认在配置目录；可用 `terminal_audit_log` 改。受保护，见 [[Danger-Zone]] |
| `danger-audit.log` | 默认在配置目录；可用 `danger_audit_log` 改。受保护 |
| `danger-upload-index.json` | 配置目录。登记可续传上传的 part，非 root 不可读 |
| `danger-plugin-staging/` | 配置目录下的插件暂存。出厂重置会清这个目录，不会动已经装进 LabAPI / EXILED 的插件 |
| 语音录音 / 回合回放 | 录音由 EchoExpress 管理；回放在 `Replays/`。见 [[Voice-Recording]]、[[Danger-Zone]] |
| 插件启停 | `LabAPI/configs/<端口>/<插件名>/properties.yml`（每个插件一份；可用 `/control/plugins` 的 `stage` + `apply` 代写，重启生效） |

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

默认值来自 `Config.cs`。安装器写出的初始配置会覆盖其中一部分：危险区、控制面、语音关闭，并且 `round_replay: false`。

| 键 | 类型 | 默认 | 说明 |
|----|------|------|------|
| debug | bool | false | 调试日志 |
| developer_mode | bool | false | 启动横幅改为完整细节，并恢复逐连接 INFO。热重载生效 |
| log_summary_interval_minutes | int | 5 | 控制通道汇总行间隔（分钟）。热重载生效 |
| log_throttle_seconds | int | 60 | 同一 IP、同一错误码的重复 WARN 节流窗口（秒）。热重载生效 |
| language | string | zh-CN | `zh-CN` 或 `en`。非法值回退 `zh-CN`。热重载生效 |
| verify_token | string | your_secret_token | 数据口；**必须改成强随机**，否则 fail-closed |
| http_port | int | 8081 | HTTP 端口：数据口常驻；控制 WS 也在此端口。重启后生效 |
| push_interval_seconds | int | 8 | 快照刷新间隔（秒）。重启后生效 |
| tls_mode | string | optional | `off` \| `optional` \| `required`。重启后生效。见 [[Security-Model]] |
| control_enabled | bool | false | 关则 `/control/*` 全 404 |
| control_token | string | "" | **已废弃**，忽略并警告 |
| control_transport | string | http | `http` \| `ws`，硬互斥。重启后生效 |
| ws_control_max_sessions_per_key | int | 8 | 单 Key 在 `/ws/control` 上的最大并发会话。≤0 取 8，钳制 1..32。热重载生效 |
| auth_ban_threshold | int | 40 | 5 分钟窗口内鉴权失败自动封禁阈值。0 或负数关闭。热重载生效 |
| trusted_proxies | list | [] | 可信反向代理 IP 或 CIDR。热重载生效 |
| auto_update_check | bool | true | 检查 GitHub Release。重启后生效 |
| auto_update_install | bool | true | 自动替换 `SLDataAPI.dll`；未强签名构建拒绝安装。重启后生效 |
| auto_update_check_interval_hours | int | 72 | 距上次检查不足则跳过；0=仅启动查一次。重启后生效 |
| file_root | string | "" | 空=禁用 `/control/files/*`。这些端点由 DangerZone 模块处理 |
| log_directory | string | "" | 空=自动探测。重启后生效 |
| voice_enabled | bool | false | 兼容字段。实际语音由 EchoExpress 提供 |
| voice_port | int | 8082 | 兼容字段。EchoExpress 默认语音端口也是 8082 |
| voice_record_enabled | bool | false | 兼容字段。实际录音由 EchoExpress 提供 |
| voice_record_max_rounds | int | 10 | 兼容字段 |
| voice_record_dir | string | "" | 兼容字段 |
| voice_record_warn_total_bytes | long | 2147483648 | 录音目录总大小告警（2 GiB）。热重载生效 |
| webdav_upload_enabled | bool | false | 定稿 zip 自动上传。需要 WebDav 模块。重启后生效 |
| webdav_url | string | "" | **仅 https://** 目录 URL 或含 `{filename}`/`{file}` 的模板 |
| webdav_username | string | "" | Basic Auth（可空） |
| webdav_password | string | "" | Basic Auth（可空；永不入日志） |
| webdav_remote_path_prefix | string | "" | 目录前缀（模板 URL 下忽略） |
| webdav_timeout_seconds | int | 30 | 单次 PUT 超时 |
| webdav_max_retries | int | 5 | 首次失败后最多重试次数 |
| webdav_retry_interval_seconds | int | 15 | 重试基础间隔（指数退避） |
| report_enabled | bool | false | 游戏内举报。需要 Reports 模块。重启后生效 |
| report_max_records | int | 50 | 重启后生效 |
| report_rate_limit | int | 5 | 窗口内每人次数。重启后生效 |
| report_rate_window_minutes | int | 30 | 重启后生效 |
| control_log_enabled | bool | true | 侵入性操作审计。重启后生效 |
| control_log_max_records | int | 500 | 重启后生效 |
| apikey_copy_to_clipboard | bool | false | Windows 创建 Key 后是否复制剪贴板 |
| adapted_plugin_actions | bool | true | 适配插件写操作 `POST /control/adapted/<id>/<action>`。热重载生效。见 [[Beta-Features]] |
| file_root_ws | bool | true | `/control/files/stat`、`read_chunk`、`write_chunk`（仍需 `file_root` 与 DangerZone 模块）。热重载生效 |
| round_replay | bool | true | 是否录制回合移动回放。需要 Replay 模块。重启后生效。安装器初始配置写 `false` |
| replay_max_rounds | int | 5 | 回放保留局数。≤0 取 5，钳制 1..50。重启后生效 |
| replay_max_frame_bytes | long | 33554432 | 单局未压缩 `frames.jsonl` 上限（32 MiB）。重启后生效 |
| danger_zone_enabled | bool | false | 危险区总开关。需要 DangerZone 模块。热重载生效 |
| danger_files_enabled | bool | false | 危险区文件。热重载生效 |
| danger_terminal_enabled | bool | false | 危险区终端。热重载生效 |
| danger_recordings_enabled | bool | false | 危险区录音读取。热重载生效 |
| danger_plugins_enabled | bool | false | 危险区插件安装。热重载生效 |
| danger_replays_enabled | bool | false | 危险区回放读取。还需要 Replay 模块。热重载生效 |
| terminal_shell | string | "" | 空 = 操作系统默认。热重载生效 |
| terminal_encoding | string | auto | `auto` / `oem` / `ansi` / `utf-8` / 代码页。热重载对新会话生效 |
| terminal_working_directory | string | "" | 空 = 服务器当前工作目录。热重载生效 |
| terminal_exec_timeout_seconds | int | 30 | 单次 `exec` 超时上限。热重载生效 |
| terminal_idle_timeout_seconds | int | 300 | 交互终端空闲断开。热重载生效 |
| terminal_max_session_seconds | int | 1800 | 交互终端单会话最长存活。热重载生效 |
| terminal_max_sessions | int | 2 | 并发终端进程数。热重载生效 |
| terminal_max_output_bytes | int | 1048576 | 单次输出上限（1 MiB）。热重载生效 |
| terminal_audit_log | string | "" | 空 = `terminal-audit.log`。热重载生效 |
| danger_audit_log | string | "" | 空 = `danger-audit.log`。重启后生效 |
| danger_audit_max_records | int | 100000 | 危险区审计最多留多少条。重启后生效 |
| danger_max_whole_file_bytes | long | 8388608 | 危险区整文件读 / 写上限。热重载生效 |
| danger_max_chunk_bytes | long | 4194304 | 危险区分块单块上限。热重载生效 |
| danger_max_body_bytes | long | 16777216 | 危险区写入 HTTP 体上限。热重载生效 |
| danger_recording_chunk_bytes | long | 4194304 | 录音 `read_chunk` 单块上限。热重载生效 |
| danger_plugin_max_bytes | long | 16777216 | 单个插件 DLL 上限。热重载生效 |
| danger_upload_part_max_age_hours | long | 24 | 遗弃 `.sldpart` 保留小时数。热重载生效 |
| log_warn_total_bytes | long | 1073741824 | 单类日志总字节告警。见 [[Log-Usage]] |
| log_warn_file_bytes | long | 104857600 | 单类里单个文件的字节告警 |
| log_warn_file_count | int | 1000 | 单类文件数告警 |
| hitbox_stats_enabled | bool | true | 兼容字段。实际统计由 HitINF 提供 |
| hitbox_fine_use_hitreg_event | bool | false | 兼容字段。15.0 细分区采集路径；实际以 HitINF 配置为准 |

### 更新检查

- `auto_update_check: true`：启动 + 默认每 72h 静默复查 GitHub Releases。
- `auto_update_install`：仅稳定正式包；当前 DLL 未强签名时**拒绝自动安装**。只替换 `SLDataAPI.dll`，不更新模块。
- 节流状态写在 `update_check_state.json`。

### WebDAV

- 默认关。需要加载 `SLDataAPI.Module.WebDav.dll`。
- **`webdav_url` 必须以 `https://` 开头**。
- 不影响插件自身 HTTP/控制端口。

### 控制审计（control_log）

记录写操作；不记录只读查询。路径见 [[HTTP-API]]；duty 对 `/control/audit/list` 有 ACL 限制，见 [[Security-Model]]。

---

## apikey.config

与 `config.yml` 同目录；**勿手写明文 Key**（用 `sldataapi apikey create`）。也可用 Setting 编辑端点目录。

```yaml
keys:
  - id: bot-read
    template: duty          # create 时写入（duty|admin）
    fingerprint: "sha256:..."
    created_at: "2026-..."
    note: ""
```

Key 列表由 `sldataapi apikey` 命令维护；勿手改 fingerprint。`apikey.config` 只在插件启用时读取。要换角色请新建一把 Key（见 [[Q&A]]）。

按 Key 细调权限用 `endpoints_override`：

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

稳定 code 不随语言变：`role_code`、`team_code`、`phase_code`、`warhead_code`、`error.code`。插件生成的 JSON 根对象带 `lang`。

### 日志降噪

控制通道每来一条连接，不再各打一行 INFO。改为每 `log_summary_interval_minutes` 分钟一条汇总。`developer_mode: true` 恢复逐连接 INFO。

### 启动横幅

启动结束时打一个 70 列的 `=` 方框。默认紧凑显示端口 / TLS、EchoExpress 语音与录音实况、回放、危险区与扩展功能。`developer_mode: true` 打完整细节。

语音在 EchoExpress 的端口上。证书指纹以 `developer_mode` 的完整横幅，或本地 `sldataapi cert show` 为准，见 [[Security-Model]]。
