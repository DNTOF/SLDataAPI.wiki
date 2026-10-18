# 安全模型

对齐 **2.6.1 Mores**（稳定版，`main`）。相对 2.6.0 PEAK 的差异：本页「传输（TLS）」、「文件端点」中的链接防护，以及 [[Beta-Features]] 的内测端点（默认关闭）。责任边界见仓库 `SECURITY.md`。

## 传输（TLS）

2.6.1 起，插件在**同一端口**上提供自签 TLS（contract v1），由 `tls_mode` 控制，`http_port`（8081）与 `voice_port`（8082）都适用：

| `tls_mode` | 行为 |
|------|------|
| `off`（也接受 `false` / `disabled`） | 只走明文 HTTP / `ws://`，不加载证书 |
| `optional`（**默认**） | 按连接首字节嗅探：`0x16` 走 TLS（`https://` / `wss://`），其他走明文；明文客户端无需改动 |
| `required` | 只接受 TLS；明文 HTTP 与明文 WS 升级一律 **426**，`data.code = "tls_required"` |

非法值按 `optional` 处理并打警告。改完须重启服务器。

- **证书**：首次启动在插件配置目录（`LabAPI/configs/<端口>/SLDataAPI/`）生成 RSA-2048 自签证书（`CN=SLDataAPI`，有效期 10 年），存为 `sld_tls.pfx`，随机密码存 `sld_tls.pwd`。这两个文件等同私钥，**不要外传、不要提交到仓库**。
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
- Key CLI（`create` / `revoke` / `list`）与证书命令（`cert show` / `cert regen`）在远程执行上下文一律拒绝；仅本地控制台。

### 审计 ACL（duty）

- duty 模板默认不授予 `/control/audit/list`。
- 即便 override 打开，非 admin 也只能看到自己这条的请求体；其他 Key 的写操作 payload 显示 `[redacted]`。
- 落盘会打码常见密钥字段 / Bearer 前缀。

### 自动更新

- 当前程序集**未强签名**时：**拒绝自动安装**（即使 `auto_update_install: true`），只打日志。
- 已签名构建要求下载文件公钥令牌与当前一致。
- 目前 GitHub Release 上的官方 DLL **未强签名**，所以实际效果是：发现新版只在日志提示，需手动替换 DLL。
- 启动 + 默认 72h 静默复查；**跳过** GitHub 上标记为 prerelease/draft，以及 tag 名含 `beta` / `alpha` / `rc` / `preview` / `dev` 等标识的版本（避免装到非正式包）。
- 检查走 GitHub `releases/latest`（本身就不返回 prerelease/draft），所以 `v2.6.2-preview_Holiday26` 这类预发布不会推给稳定版用户。
- 仅 2.6.2-preview 构建：程序集版本带 `preview` 标记时，同版本号的正式版发布后也会提示更新（如 2.6.2-preview → 2.6.2）。见 [[Holiday-Preview]]。

### WebDAV

- 可选；默认关。启用后定稿 zip 以 **HTTPS PUT** + Basic Auth 上传。
- **只接受 `https://`**；`http://` 校验失败并跳过。
- 密码与 Authorization 头不写日志。

详见 [[HTTP-API]]、[[Configuration]]。

---

## 与 2.5 的差异（摘要）

| 2.5 | 2.6.x |
|-----|------------|
| 插件端口仅明文 | 2.6.1 起同端口自签 TLS（`tls_mode`） |
| `control_token` 控服 | API Key + ACL |
| 扁平控制路径 | RA 对齐路径（无别名） |
| 无远程硬拒绝 Key CLI | 远程一律拒绝 `sldataapi` / Key CRUD |

完整旧接口见 [[Old-HTTP-API]]。

---

## DoS 与资源上限

| 层 | 措施 |
|----|------|
| HTTP | Slowloris 总时限 15s；并发 64；头 16KB；体 64KB |
| 控制 WS | 分片组装 30s；空闲 90s；单消息 256KB；连接 8；单连接并发 call 4 |
| 语音 WS | 连接 8；握手 10s；发送 Poll + 超时，避免主线程卡死 |

---

## 文件端点（若启用 `file_root`）

1. 路径限定在 `file_root` 内（防 `..`）；拒绝含 `:` 的路径（NTFS 备用数据流）
2. **拒绝经过符号链接 / 目录联接（junction）的路径**（2.6.1 起，不受任何开关影响）：从 `file_root` 下一级起逐级检查已存在的路径分量，任何一级是重解析点（reparse point，含悬空链接）即拒绝，错误信息 `路径经过符号链接或目录联接（junction），已拒绝（防止越出 FileRoot）`。防止在 `file_root` 里放一个指向外部的链接来绕过第 1 条。对**全部**文件端点生效：`files/list|read|write` 以及 2.6.1 内测的 `files/stat|read_chunk|write_chunk`。`file_root` 本身是链接不受影响（只检查其下的分量）
3. Windows 系统目录禁读写
4. 扩展名白名单（yml/yaml/txt/json/cfg/ini/conf/config/xml/properties）
5. 禁止游戏数据目录与插件自身配置目录
6. ACL：`/control/files/` 默认拒绝，admin / `all_control_true` 也不自动授予

> 升级注意：如果你有意在 `file_root` 里放了链接 / junction，升级到 2.6.1 后经过它的路径会被拒绝；请把 `file_root` 直接指向真实目录。

## 适配插件动作（2.6.1 内测）

- `beta_adapted_plugin_actions` 默认关；打开后 `/control/adapted/` 仍**默认拒绝**（含 admin / `all_control_true`），须按 Key 显式授权。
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
