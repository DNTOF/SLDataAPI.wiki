# 日志空间与告警

按五个分类各自判断体积。阈值是**严格大于**才算超限，刚刚好等于不算。机器码是稳定契约，`message` 只是本地化的兜底文案。

| 配置 | 默认 | `reason` | `code` |
|------|------|----------|--------|
| `log_warn_total_bytes` | `1073741824`（1 GiB） | `too_large` | `logs_too_large` |
| `log_warn_file_bytes` | `104857600`（100 MiB） | `file_too_large` | `logs_file_too_large` |
| `log_warn_file_count` | `1000` | `too_many_files` | `logs_too_many_files` |

危险区审计写失败只出现在 `danger_audit` 这一类：`reason: "write_failed"`，`code: "danger_audit_write_failed"`。它接在体积原因后面；条目自己的 `code` 仍是第一个 code。

`reasons` 的全集：`too_large`、`too_many_files`、`file_too_large`、`write_failed`。`codes` 的全集：`logs_too_large`、`logs_too_many_files`、`logs_file_too_large`、`danger_audit_write_failed`。

五个分类，顺序固定：

1. `control_audit`
2. `terminal_audit`
3. `danger_audit`（只统计文件数和字节数，绝不带内容）
4. `sldataapi`（插件自己的 `.log`，已经排除上面三类审计，避免重复计算；没有则为 0）
5. `server`（既有服务器日志目录，同样排除受保护的审计文件）

键的说明见 [[Configuration]]。危险区审计文件本身见 [[Danger-Zone]]。

## `POST /control/logs/status`

只读。`duty`、`admin`、`root` 默认都可以调。

顶层为 `"success": true`、`"code": "logs_size_warning"`、`"lang"`，以及 `"data"`：`code`（同样是 `logs_size_warning`）、`warning`、`level: "warning"`、`items`。

每一项有 `category`、`file_count`、`total_bytes`、`largest_file_bytes`、`reasons`、`codes`、`code`（第一个 code，没有则为 `""`）、`limit_bytes`、`limit_file_bytes`、`limit_count`、`message`（没有告警原因时为 `""`）。

`danger_audit` 这一项**始终**多一个 `write_failure`：`active`、`failure_count`、`total_failures`、`last_failure_utc`（字符串或 `null`）。另外四类没有这个字段。这里不存错误原文，避免把磁盘路径漏出去。

写失败是 **fail-open**。`root` 本来就能完全控制这台服务器，把请求挡下来既拦不住真正的 `root`，也会在磁盘满或权限异常时让人没法排障。危险区操作继续做，同时马上把告警打出来。下一次危险区审计写成功，告警会自己清掉。如果后面没有新的危险区调用，后台每 60 秒会在故障还开着的时候做一次 0 字节的可写探测（`TryProbeWritable`，不追加记录）。探测能写之后清掉故障，但留下 `total_failures` 和 `last_failure_utc`。

## WebSocket：`logs.size_warning`

走 `/ws/control` 现有的事件帧，不会自动从连接上抹掉。后台每 60 秒扫一次。危险区审计的写健康状态第一次失败，或从失败恢复时，会立刻在线程池里异步扫并推送，不堵住审计写入。

鉴权连上之后，如果 `warning` 为真，并且这把 Key 能读 `/control/logs/status`，会马上推一次。之后只要告警状态变了（`warning` 变了，或任一分类的 `reasons` 变了，包括恢复成 `warning: false`，此时 `code` 仍是 `logs_size_warning`），就推给所有已经连上、并且有权读 `/control/logs/status` 的会话。状态签名只看 `reasons`，所以连续重复的写失败不会刷屏。

有权限的会话也会收到 `logs.size_warning` 作为控制通道上的普通事件；订阅方式见 [[WS-Control-Protocol]]。

*English*: `POST /control/logs/status` is read-only for `duty`, `admin` and `root`. It reports counts and sizes only, never file contents, for the five categories in the order above. Thresholds are strict `>`. The `danger_audit` item always includes `write_failure` and stores no error text. Write failures stay fail-open. `logs.size_warning` is pushed once after auth when `warning` is true, immediately on the first failure or on recovery, and whenever a 60-second scan sees a change, including a return to `warning: false`. While a write failure is active, that scan also does a 0-byte writable probe so the warning can clear without another danger call.
