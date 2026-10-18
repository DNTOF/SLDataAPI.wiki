# WS 控制通道协议

UTF-8 **JSON 文本帧**（非二进制）。`call` 与 HTTP POST **同 path、同 body**；另支持事件订阅。

**前提：** `control_enabled: true` 且 `control_transport: ws`。

对齐 **2.6.1 Mores**（稳定版，`main`）。消息格式同 2.6.0 PEAK；`hello` 多了 `beta`、`tls`、`cert_fingerprint` 字段。

## 握手鉴权

| 版本 | 方式 |
|------|------|
| **2.6.x（现行）** | `Authorization: Bearer <api_key>` 或 `X-SLDataAPI-Key`（**不要**把 Key 放进 URL） |
| 2.5.x（历史） | `?key=<control_token>` 或 `X-Control-Token`（见 [[Old-HTTP-API]]） |

路径：`ws://<host>:8081/control`（别名 `/ws/control`），与数据口共用 `http_port`。2.6.1 起 `tls_mode` 为 `optional` 时也可用 `wss://`，为 `required` 时只能用 `wss://`（明文升级返回 HTTP 426）；自签证书请固定指纹，见 [[Security-Model]]「传输（TLS）」。改 `control_transport` 后须重启服务器。

`control_transport: http` 时握手 **404** + `{"code":"transport_mismatch","use":"http"}`。

---

## 连接示例

```javascript
const ws = new WebSocket("ws://127.0.0.1:8081/control", {
  headers: { Authorization: "Bearer YOUR_API_KEY" }
});
// 浏览器无法自定义握手头时，请用 Node / wscat 等客户端
```

---

## 消息类型

### hello（S→C）

```json
{"type":"hello","server":"SLDataAPI","version":"2.6.1","endpoints":"/control/*","beta":[],
 "tls":true,"cert_fingerprint":"AB:CD:…:EF"}
```

`version` 为插件版本（`Plugin.Version`）。`beta`（2.6.1 起）列出已开启的内测能力：`adapted_actions`（`beta_adapted_plugin_actions`）、`file_chunks`（`beta_file_root_ws`）；都没开时为 `[]`。2.6.0 没有该字段，客户端应按「缺失 = 无内测能力」处理。详见 [[Beta-Features]]。

`tls`（2.6.1 起）表示本连接是否走 TLS；`cert_fingerprint` 为证书 SHA-256 指纹（`tls_mode: off` 或证书不可用时为 `null`）。指纹由服务端自报，首次固定时请对照启动横幅或 `sldataapi cert show`。

### ping / pong

建议每 25s 发 `{"type":"ping"}`；90s 无入站消息断连。

### call / result

```json
{"type":"call","reqId":"c1","path":"/control/console/command","body":{"command":"help"}}
```

现行 path 见 [[HTTP-API]]（勿再使用 2.5 扁平路径如 `/control/command`）。内测端点（`/control/adapted/...`、`files/stat|read_chunk|write_chunk`）同样走 `call`，见 [[Beta-Features]]；分块读写时单块请控制在 160KB 原始字节以内，保证 base64 后不超过 256KB 单消息上限。

成功：

```json
{"type":"result","reqId":"c1","ok":true,"status":200,
 "data":{"success":true,"message":"已执行","data":{...}}}
```

业务失败：`ok:false`，`status` 为 HTTP 语义（400/403/404…）。并发超限：`status:429`。

`reqId` 连接内唯一；**结果可乱序**。

协议错误：

```json
{"type":"error","message":"未知消息类型: xxx（支持 ping / subscribe_events / call）"}
```

### subscribe_events / unsubscribe_events

```json
{"type":"subscribe_events"}
```

确认：`events_subscribed` / `events_unsubscribed`。  
需 Key 含 `ws:subscribe_events` 权限。

### event（S→C）

```json
{"type":"event","event":"round_started","utc":"...","data":{...}}
```

| event | data 要点 |
|-------|-----------|
| round_started / round_ended | `started_at` / `leading_team` 等 |
| player_joined / player_left | `nickname`, `userid` |
| player_died | `old_role`, 可选攻击者 |
| elevator_used | `elevator_group` |
| door_opened | `door`, `can_open` |

断开期间事件**不补发**；重连后需重新订阅。

---

## 限制

| 项 | 值 |
|----|-----|
| 全局连接 | 8 |
| 单连接并发 call | 4 |
| 单消息 | 256KB |
| 空闲 | 90s |
| 分片组装 | 30s |

## 握手 / 关闭码

| 码 | 含义 |
|----|------|
| HTTP 401 | 鉴权失败 / 锁定 |
| HTTP 403 | Key 无 WS 权限等 |
| HTTP 404 | 未启用 / HTTP 模式互斥 |
| HTTP 426 | `tls_mode: required` 下的明文升级 |
| HTTP 503 | 连接满 |
| WS 1008 | 分片超时 |
| WS 1009 | 消息过大 |
