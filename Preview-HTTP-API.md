# HTTP / 控制 API（v2.6.0 PEAK）

> **页名 `Preview-HTTP-API` 为历史遗留。** 本文描述的是已合入 `main`、正式标签 **`v2.6.0_PEAK`** 的 HTTP/控制 API。  
> 历史 2.5.x（`control_token` + 旧扁平路径）见 [[HTTP-API]]。  
> Release：https://github.com/DNTOF/SLDataAPI/releases/tag/v2.6.0_PEAK

---

## 鉴权（双轨）

| 通道 | 凭据 | 配置 |
|------|------|------|
| `GET /get_sl_data`、`GET /plugins/adapted` 等数据口 | `verify_token` | `config.yml` |
| `/control/*`、控制 WS、语音 `:8082` | API Key | `apikey.config`（与 `config.yml` 同目录） |

### 数据口（verify_token）

优先请求头（推荐）：

```http
Authorization: Bearer <verify_token>
X-SLDataAPI-Token: <verify_token>
X-SLDataAPI-Verify-Token: <verify_token>
```

`?token=` **仍兼容但已弃用**（会入访问日志），后续版本将移除。

出厂 / 弱 `verify_token`（空、默认 `your_secret_token`、或未通过强度校验）→ **fail-closed**：数据口拒绝服务；若控制面也未启用则不绑定 HTTP 端口。详见 [[Security-Model]]。

### 控制 / 语音（API Key）

请求头（二选一）：

```http
Authorization: Bearer <api_key>
X-SLDataAPI-Key: <api_key>
```

**已废弃（控制/语音）：** `control_token`、`X-Control-Token`、控制面 `?key=` / `?token=` → **401**。`control_token` 若仍写在 `config.yml` 会被启动警告后忽略，**不作为 live 鉴权**。

| HTTP | 含义 |
|------|------|
| `401` | Key 缺失/错误/锁定 |
| `403` | Key 有效但被拒绝（含旧路径、远程执行 `sldataapi`、ACL） |
| `404` | `control_enabled: false`、传输模式互斥、未知路径 |
| `405` | 非 POST |
| `413` | body > 64KB |
| `501` | 已知占位（如 inventory / dummies） |

响应体仍为 `{success, message, data}`。

### Key 生命周期

```text
sldataapi apikey create <id> <duty|admin> [note]   # 明文写入一次性文件；命令只回路径
sldataapi apikey list
sldataapi apikey revoke <id>
```

- `create` / `revoke` / `list`：**仅服务器本地**可执行；经 `/control/console/command` 或控制 WS **拒绝**（`RemoteCommandGuard` + 远程执行上下文）。  
- 落盘：仅 SHA-256 指纹（`sha256:…`），丢失明文只能 revoke 后重建。  
- 审计 `control_log` 的 `actor` 为 Key 的 **id**。  
- 模板 `duty` / `admin` 影响默认 ACL（duty 默认不可全量读审计 body）。`apikey.config` 见 [[Configuration]]。

---

## 只读数据

```bash
# 推荐：请求头
curl -s "http://<host>:8081/get_sl_data" \
  -H "Authorization: Bearer YOUR_VERIFY_TOKEN"

# 兼容（已弃用）
curl -s "http://<host>:8081/get_sl_data?token=YOUR_VERIFY_TOKEN"
```

适配插件发现：`GET /plugins/adapted`（同数据口鉴权）。字段与刷新机制同历史 [[HTTP-API]]#只读数据接口。

---

## 控制端点（POST + JSON）

`control_transport: ws` 时 HTTP `/control/*` → **404** + `transport_mismatch`。

```bash
curl -s -X POST "http://<host>:8081/control/map/layout" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

### 路径一览

| 分组 | 路径 | 备注 |
|------|------|------|
| Player | `/control/player/data` · `role` · `effects` · `inventory` | `inventory` → **501** |
| Moderation | `/control/moderation/kick` · `ban` · `mute` · `msg` · `ban_list` · `ban/add` · `ban/revoke` | |
| Admin | `/control/admin/teleport` · `state` | |
| Broadcast | `/control/broadcast` · `/control/staffchat` | **已实现（live）**；admin 默认开，duty 默认关 |
| Round | `/control/round` · `round/warhead` · `round/wave` | |
| Map | `/control/map/facility` · `layout` · `export` · `seed` | |
| Other | `/control/cassie` · `/control/dummies` | `dummies` → **501** |
| 扩展 | `/control/console/command` · `plugins` · `plugins/slplayer` · `files/*` · `logs` · `reports` · `audit/list` | |

示例（全服广播）：

```bash
curl -s -X POST "http://<host>:8081/control/broadcast" \
  -H "Authorization: Bearer YOUR_ADMIN_KEY" \
  -H "Content-Type: application/json" \
  -d '{"message":"服务器维护通知","duration":10}'
```

示例（管理聊天）：

```bash
curl -s -X POST "http://<host>:8081/control/staffchat" \
  -H "Authorization: Bearer YOUR_ADMIN_KEY" \
  -H "Content-Type: application/json" \
  -d '{"message":"值班备注"}'
```

示例（控制台 / 踢人）同前，将鉴权头换成 API Key、路径用上表。

---

## 2.5 → 2.6 路径对照

| 2.5 | 2.6 |
|-----|-----|
| `/control/command` | `/control/console/command` |
| `/control/player/kick` 等 | `/control/moderation/...` |
| `/control/player/teleport` | `/control/admin/teleport` |
| `/control/player/effect` | `/control/player/effects` |
| `/control/player/state` | `/control/admin/state` |
| `/control/map`（混用） | `map/facility`（写）+ `layout`/`export`/`seed`（读） |
| `/control/warhead` / `wave` | `/control/round/warhead` / `wave` |
| `/control/ban_*` | `/control/moderation/ban_*` |
| `/control/slplayer` | `/control/plugins/slplayer` |

无兼容别名；旧 path 会 **404** 或 **403**。

---

## 语音口（8082）

鉴权同控制面（Bearer / `X-SLDataAPI-Key`），**不要**在 URL 带 key。

| 路径 | 说明 |
|------|------|
| `GET /ws`（升级 WS） | 语音流 |
| `GET /status` | 说话状态 |

帧格式见 [[Voice-Forwarding]]。可选 WebDAV 定稿 zip 上传（仅 **https://**）见 [[Configuration]]。

---

## 迁移清单

1. 只读：设置**强** `verify_token`；改用请求头，少用 `?token=`  
2. 控制客户端：改用 API Key 请求头；删除 `X-Control-Token` / `control_token`  
3. 按上表改 path；`broadcast` / `staffchat` 已可用（非 501）  
4. 按需要创建多把 Key（`duty` / `admin`）  
5. 丢失 Key：本地 `revoke` + `create`  
