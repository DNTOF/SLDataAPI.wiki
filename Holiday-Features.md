# 节日相关功能

SCP:SL 节日版本带来的接口，以及插件对节日专属功能的运行时门控（当前节日由游戏构建的 `ActiveHoliday` 决定，例如万圣节结束后公开分支会回到 `None`）。内容均在当前稳定版中，[[HTTP-API]] 有完整端点说明。

---

## 数据口：`GET /get_sl_data`

| 字段 | 说明 |
|------|------|
| `game_version` | 游戏版本串 |
| `active_holiday` | 当前节日：`None` / `Christmas` / `Halloween` / `AprilFools` |

## `/control/player/data` 效果相关字段

| 字段 | 说明 |
|------|------|
| `effects` | 当前生效的效果数组：`name` / `intensity` / `duration`（0 = 无限期）/ `time_left` / `classification` / `door_permissions` |
| `temporary_bypass` | `active` / `intensity` / `level`（`none` / `scp_override`（强度 1）/ `all`（强度 ≥2））/ `time_left` / `grants_door_access`（本服游戏版本中该效果是否参与开门判定） |
| `effect_door_permissions` | 所有生效效果提供的开门权限合集（`DoorPermissionFlags`，如 `None` / `ScpOverride` / `All`） |

> 开门判定顺序为「效果 → 角色 → 手持物品」（效果可提供开门权限时），任一效果给出足够权限即放行。

## `/control/player/effects`：`effect_intensity`

可选，0-255，默认 1；0 = 关闭该效果；超出范围 → 400。

```bash
curl -s -X POST "http://<host>:8081/control/player/effects" \
  -H "Authorization: Bearer YOUR_ADMIN_KEY" \
  -H "Content-Type: application/json" \
  -d '{"target":"2","effect":"TemporaryBypass","effect_intensity":2,"effect_duration":30}'
```

上例给 2 号玩家 30 秒全部门权限。

## 节日专属功能与自动回退

| 功能 | 端点 | 需要的节日 |
|------|------|------|
| 棉花糖人（`MarshmallowEffect`，开启时丢出全部物品并获得 `MarshmallowItem`） | `/control/player/effects` | 万圣节 / 圣诞节 |
| 节日物品（`MarshmallowItem`；圣诞的 `Coal` / `Snowball` 等） | `/control/player/inventory` | 物品自身声明的节日 |
| 闹鬼糖果（`Orange` / `White` / `Gray` / `Brown` / `Evil`） | `/control/player/candy` | 万圣节 |
| 普通糖果、`Lantern` | 同上 | 不限 |

可用性在**运行时**判定，以游戏自身的 `IsAvailable` 与当前节日为准：游戏下次开启同一节日时**无需更新插件**即自动可用；节日外调用返回结构化错误，不会报 500：

```json
HTTP 409
{"success":false,"message":"节日功能未开启：candy:Evil 需要 Halloween，当前节日 None",
 "data":{"code":"holiday_inactive","feature":"candy:Evil","active_holiday":"None","required":["Halloween"]}}
```

未来游戏版本删除或改名相关类型时返回 `501 feature_unavailable`（fail-closed）。字段说明见 [[HTTP-API]]「节日门控」。

## 测试辅助：`SLDATAAPI_HOLIDAY_OVERRIDE`

在服务器进程的环境变量中设置 `SLDATAAPI_HOLIDAY_OVERRIDE=None`（或 `Christmas` / `Halloween` / `AprilFools`），插件的节日门控就按该节日模拟判定，可以在节日版本上演练「节日未开启」路径。

- 只影响插件门控，不改游戏；**只收紧不放宽**：游戏本身不可用的功能不会因此变为可用
- 模拟判定的错误体带 `"simulated": true`，`/control/map/status` 的 `holiday.test_override` 显示当前值
- 设置后启动日志会告警；生产服请不要设置

## 已知限制

- 带 TemporaryBypass 的真人开门未实测（假人无法开门）
- 节日事件相关的部分 WS 事件只在测试服用假人验证过，见 [更新日志](https://github.com/DNTOF/SLDataAPI/blob/main/CHANGELOG.md)
