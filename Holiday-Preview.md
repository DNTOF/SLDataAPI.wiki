# 预发布通道：节日分支功能

> **仅预发布通道有本页内容。** `main` 上的稳定版**没有**下列字段和参数（合入稳定版后本页会并入 [[HTTP-API]]）；对接方请按「字段缺失 = 不支持」处理。

| 项 | 值 |
|----|----|
| 发布形式 | GitHub Pre-release，tag `v<版本>-preview_<代号>`，见 [全部 Release](https://github.com/DNTOF/SLDataAPI/releases) |
| 源码分支 | `preview/*`（未合入 `main`） |
| 适配游戏 | SCP:SL Steam `holiday` 测试分支（**14.2.8** 起） |
| 基线 | 包含当前稳定版的全部内容 |

自动更新**不会**推送本版本，需要请手动下载，且只建议在测试服使用。

---

## 数据口：`GET /get_sl_data` 新增字段

| 字段 | 说明 |
|------|------|
| `game_version` | 游戏版本串 |
| `active_holiday` | 当前节日：`None` / `Christmas` / `Halloween` / `AprilFools` |

## 控制面：`/control/player/data` 新增字段

| 字段 | 说明 |
|------|------|
| `effects` | 当前生效的效果数组：`name` / `intensity` / `duration`（0 = 无限期）/ `time_left` / `classification` / `door_permissions` |
| `temporary_bypass` | `active` / `intensity` / `level`（`none` / `scp_override`（强度 1）/ `all`（强度 ≥2））/ `time_left` / `grants_door_access`（本服游戏版本中该效果是否参与开门判定，节日分支为 `true`） |
| `effect_door_permissions` | 所有生效效果提供的开门权限合集（`DoorPermissionFlags`，如 `None` / `ScpOverride` / `All`） |

> 节日分支的开门判定顺序为「效果 → 角色 → 手持物品」，任一效果给出足够权限即放行。

## 控制面：`/control/player/effects` 新增参数

| 字段 | 说明 |
|------|------|
| `effect_intensity` | 可选，0-255，默认 1（与旧行为一致）；0 = 关闭该效果；超出范围 → 400 |

```bash
curl -s -X POST "http://<host>:8081/control/player/effects" \
  -H "Authorization: Bearer YOUR_ADMIN_KEY" \
  -H "Content-Type: application/json" \
  -d '{"target":"2","effect":"TemporaryBypass","effect_intensity":2,"effect_duration":30}'
```

上例给 2 号玩家 30 秒全部门权限。ACL 与审计沿用原端点（admin 默认开放、duty 默认拒绝，写入 `control_log`）。

## 节日门控（开发中）

开发分支为节日专属功能（棉花糖人效果、`MarshmallowItem` / 圣诞物品、万圣节糖果）加了运行时门控：节日开启时直接可用，节日结束或换到正式版游戏时返回 `409 holiday_inactive`（结构化，不报 500），下次游戏重新开启该节日时**无需更新插件**即恢复可用。完整说明、错误体与测试钩子 `SLDATAAPI_HOLIDAY_OVERRIDE` 见 [[HTTP-API]]「开发中」一节。

## 更新检查

预发布构建（`InformationalVersion` 含 `preview` 等标记）在**同版本号的正式版**发布后也会提示更新（例如 `x.y.z-preview` → `x.y.z`）；正式版构建行为不变。

## 已知限制

- 编译引用节日分支的 `Assembly-CSharp.dll`，无法用正式版游戏的程序集编译。设计上在正式版游戏上运行时缺少新成员会自动回落（`effects` 改读 `AllEffects` 中已启用的项），但**未实测**。
- 带 TemporaryBypass 的真人开门未实测（假人无法开门）。

问题请 [开 Issue](https://github.com/DNTOF/SLDataAPI/issues) 并注明插件版本（含 `preview`）和游戏版本。
