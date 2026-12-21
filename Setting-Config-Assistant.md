# Setting 配置助手

纯原生工具，用来读取和修改 SLDataAPI 以及伴随插件的配置，并查看已安装模块。独立于 [[Offline-Installer]]。

源码在仓库 [`config-studio/`](https://github.com/DNTOF/SLDataAPI/tree/main/config-studio)。

预发布附件：

- Linux：`Setting`（终端界面）
- Windows：`Setting.exe`（桌面图形界面）

Windows 可执行文件已嵌入黑白图标。目前没有 Authenticode 代码签名证书时，文件保持未签名。

## 能做什么

- 覆盖 SLDataAPI、EchoExpress、HitINF 的配置键，并给出说明
- 自动扫描本机 LabAPI 目录，只读展示探测到的游戏版本；找不到本地服务器目录时进入演示模式，不写磁盘
- 保存前生成 `.bak` 快照并原子写入；可查看 Diff 与回滚
- 未安装模块对应的配置键会跳过写入
- 编辑 `apikey.config` 的端点目录与 duty 模板读写权限，保留已有 API Key 指纹
- 探测已安装的模块 DLL；也可从 GitHub Releases 拉取预编译资产并校验 SHA-256

界面语言默认跟随 `SLDataAPI/config.yml` 的 `language`，其次系统语言。可用 `--lang zh|en` 指定。运行中：图形界面点「中 / EN」，终端界面按 `L`。

## 怎么拿到

1. 从对应 GitHub Release 下载 `Setting` 或 `Setting.exe`
2. 或者启动已安装的 SLDataAPI：插件会按当前平台从 GitHub `releases/latest` 尝试拉取对应文件，校验 SHA-256 后写入插件配置目录（`LabAPI/configs/<端口或 global>/SLDataAPI/`）。拉取失败不影响插件启动

Latest 指向正式版。15.0 预发布的 Setting 请从该 Pre-release 页面下载。

无头自检（不启动界面）：

```bash
./Setting --check --demo
```

## 和安装器的分工

| 工具 | 用途 |
|------|------|
| 离线安装器 | 第一次把 DLL、依赖和初始配置放到 LabAPI 目录 |
| Setting | 之后改配置、看模块、调端点权限 |

改完端口、`tls_mode`、`control_transport` 等重启项后，仍需重启服务器。热重载清单见 [[Configuration]]。

相关：[[Quick-Start-Guide]] · [[Configuration]] · [[Q&A]]
