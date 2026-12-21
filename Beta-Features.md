# 已转正功能

适配插件写操作、FileRoot 分块读写、回合回放已在 2.6.4 转正。配置键是 `adapted_plugin_actions`、`file_root_ws`、`round_replay`、`replay_max_rounds`、`replay_max_frame_bytes`，**不再兼容**旧的 `beta_*` 键。

`Config` 默认值：

| 键 | 默认 | 热重载 |
|----|------|--------|
| `adapted_plugin_actions` | `true` | 立即生效 |
| `file_root_ws` | `true` | 立即生效 |
| `round_replay` | `true` | 需重启 |
| `replay_max_rounds` | `5` | 需重启 |
| `replay_max_frame_bytes` | `33554432` | 需重启 |

离线安装器写出的初始配置把 `round_replay` 设为 `false`。

2.6.5-preview2 起，文件分块依赖 **DangerZone** 模块，回放录制依赖 **Replay** 模块，回放读取还依赖 DangerZone。模块未加载时返回 `503 module_not_loaded`。

关闭开关时，对应端点返回 404，文案为「功能未开启（config: …）」。

---

## 权限（ACL）

这些端点默认拒绝，内置 `admin`、`duty` 模板以及 `all_control_true` **都不会自动授予**：

| ACL 键 | 覆盖 | 默认 |
|--------|------|------|
| `/control/adapted/` | 全部适配插件动作 | 拒绝 |
| `/control/adapted/<plugin_id>/` | 单个插件的全部动作 | 未定义（按上一条） |
| `/control/adapted/<plugin_id>/<action>` | 单个动作（精确） | 未定义 |
| `/control/files/` | `files/list\|read\|write` 与 `stat\|read_chunk\|write_chunk` | 拒绝 |

按 Key 显式放开（`apikey.config` → `keys[].endpoints_override`）：

```yaml
keys:
  - id: platform
    template: admin
    fingerprint: "sha256:..."
    endpoints_override:
      "/control/adapted/dntof.sample_adapted/": true
      "/control/files/": { read: true, write: false }
```

- 读写判定：`files/stat`、`files/read_chunk`（及 `list`、`read`）算**读**；`files/write_chunk` 与全部 `/control/adapted/*` 一律算**写**。
- 修改 `apikey.config` 后建议重启服务器。

---

## 一、适配插件写操作（`adapted_plugin_actions`）

在只读发现（`GET /plugins/adapted`、`GET /plugins/<id>/<route>`，见 [[HTTP-API]]）之外，适配插件可以注册**写 / 动作路由**。插件侧用法见 [Development-Guide · 适配插件集成](Development-Guide#适配插件集成)。

```bash
curl -s -X POST "http://<host>:8081/control/adapted/dntof.sample_adapted/bump" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"by":3}'
```

WS（`control_transport: ws`）：

```json
{"type":"call","reqId":"a1","path":"/control/adapted/dntof.sample_adapted/bump","body":{"by":3}}
```

| 项 | 值 |
|----|----|
| 路径 | `/control/adapted/<plugin_id>/<action>` |
| 请求体 | 任意 JSON（空体视为 `{}`），≤64KB |
| 执行 | Unity **主线程**，超时 **3s** |
| 审计 | 一律按写操作写入 `control_log` |

开关打开时，`GET /plugins/adapted` 与 `get_sl_data.adapted_plugins[*]` 每项多一个 `actions` 字段。关闭时该字段整体省略。

---

## 二、FileRoot 的分块读写（`file_root_ws`）

`files/list|read|write` 本来就能走 WS `call`，但单条消息有上限。`stat` / `read_chunk` / `write_chunk` 用分块解决。这些路径由 DangerZone 模块处理。

共同约束：

- 必须配置 `file_root`（为空 → 404）
- 路径相对 `file_root`；拒绝 `..` 越界、`:`、符号链接 / junction
- 只允许配置类扩展名：`yml yaml txt json cfg ini conf config xml properties`
- 未加载 DangerZone → `503 module_not_loaded`

细节与示例仍与既有文件端点一致，见 [[HTTP-API]]、[[Security-Model]]。

---

## 三、回合回放（`round_replay`）

录制只看 `round_replay` 与 Replay 模块。读取走危险区，见 [[Danger-Zone]]。

---

## 四、WS `hello` 的 `features` 数组

控制 WS 握手后的 `hello` 使用 `features`（不再使用 `beta`）：

```json
{"type":"hello","server":"SLDataAPI","version":"<插件版本>","endpoints":"/control/*","features":["adapted_actions","file_chunks","round_replay"]}
```

| 值 | 条件 |
|----|------|
| `adapted_actions` | `adapted_plugin_actions: true` |
| `file_chunks` | `file_root_ws: true` 且 DangerZone 已加载 |
| `round_replay` | `round_replay: true` 且 Replay 与 DangerZone 都已加载 |

协议其余部分见 [[WS-Control-Protocol]]。

---

相关：[[HTTP-API]] · [[Configuration]] · [[Security-Model]] · [[Development-Guide]] · [[Module-Split-and-Upgrade]]
