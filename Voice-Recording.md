# 语音录音取证

`voice_record_enabled: true` 且 `voice_enabled: true` 时，按说话人保存原始音轨，并在读取时按需混音。文件在插件的录音目录（默认 `%AppData%/SCP Secret Laboratory/SLDataAPI/VoiceRecords`）。

危险区里的列表、时间轴、分块和流式下载见 [[Danger-Zone]]。配置见 [[Configuration]]。

## 当前产物

一轮的基础名记为 `<base>`。

- **`<base>.player_<track_id>.wav`**：48 kHz / 16-bit / 单声道 PCM。`track_id` 为 `p<PlayerId>`（`PlayerId > 0`）或 `n<netId>`。里面只是这个说话人按到达顺序接起来的原始解码采样：不填静音、不降采样、不加增益。跨频道仍是同一条轨。磁盘写入在后台写盘线程；主线程只在帧真正入队时推进样本游标。定稿打进 `.zip` 之后，**散件音轨留在 zip 旁边**，给流式读取和实时混音用。
- **`<base>.speakers.json`**：UTF-8，无 BOM。和 `.zip` 放在一起，zip 里也有一份。`version` 为 `2`，`layout` 为 `player_tracks`，`started_at` 为 ISO-8601 UTC，`timebase` 为 `round_wall_ms`。内容包括 `audio` 参数、每条音轨的元数据（`samples` / `size_bytes` / `sha256`）、去重后的快照表 `snapshots`（`s1`、`s2`……；开段时，以及最多每 1000 ms 惰性重评一次，变了就切段）、`segments` 和 `participants`。段在静默超过 800 ms、频道切换或快照变化时新开一段，不同说话人可以重叠。段上有 `track_id`、`sample_offset`、`byte_offset`，以及墙钟对齐用的 `parts`。游标落后超过 100 ms 或超前超过 1000 ms 时，`parts` 会重新锚定。
- **`<base>.zip`**：经 `.zip.sldtmp` 原子改名。里面是全部玩家音轨、`timeline.log` 和 `speakers.json`。散件 `timeline.log` 在打包后删除。WebDAV 仍然只上传这个 zip。

`timeline.log` 为制表符分隔，含回合内秒、绝对时间、事件类型、昵称、SteamID、角色、频道和采样号。采样号 = 该轨 WAV 字节偏移 ÷ 2，用来和音频对齐。

## 按需混音

`read_chunk` / `stream` 的 `file=mix` 实时生成一条确定性的 48 kHz / 16-bit / 单声道 WAV，长度为 `44 + round(duration_ms * 48) * 2`。`include` / `exclude` 可以用 `track_id` 或 `player_id` 做独奏或静音。窗口里重叠的采样先在 `int32` 里相加，再做无状态软削波：绝对值不超过 `24576` 时严格线性，再往上是平滑的膝盖，不会回绕。按 64 KiB 的子窗口直接往外写，不会把整轨放进内存或落盘。

## 保留、守卫、出厂重置

`voice_record_max_rounds`：保留最近 N 局（`≤0` 不删）。清理按局的基础名成组删掉 `.zip`、`.zip.sldtmp`、`.player_<track_id>.wav`、`.speakers.json`、`.timeline.log`，以及遗留的频道 WAV。

`AuditFileGuard` 保护 `voice_round_*` / `replay_round_*` 文件名，以及登记过的录音目录、回放目录（`VoiceRecords` / `Replays`）。非 root 的 `/control/files/*` 和 `/control/logs` 返回 `403 forbidden`，列表里也不出现。`root` 走原生 TLS 的 `/control/danger/files/*` 不受这层限制。

录音和回放算用户数据。`sldataapi factory-reset` 不会删它们。见 [[Security-Model]]。

## 旧的按频道分轨

更早的 zip 按频道分轨（近距离、无线电、对讲、SCP 等），时间轴是 TSV。这类包现在仍能在列表里以 `layout: "legacy_channels"` 看到并下载，`mix_available` 为 `false`。当时无流量的频道不单独成文件；体积大约每分钟每频道 5.5 MB。

## WebDAV

定稿 zip 可以自动上传（`webdav_upload_enabled`），**只接受 https://**。见 [[Configuration]]。
