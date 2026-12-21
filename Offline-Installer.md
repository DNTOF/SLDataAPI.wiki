# 离线安装器

独立于配置助手 [[Setting-Config-Assistant]] 的初始安装程序。核心插件 `SLDataAPI.dll` 不包含本安装器，也不携带安装载荷。

源码在仓库 [`installer/`](https://github.com/DNTOF/SLDataAPI/tree/main/installer)。当前只提供离线安装器：插件、模块、伴随插件和依赖都打在安装包内。

预发布附件：

- Linux：`SLDataAPI-Setup-Offline`
- Windows：`SLDataAPI-Setup-Offline.exe`

Windows 可执行文件已嵌入黑白图标。目前没有 Authenticode 代码签名证书时，文件保持未签名。

## 它会做什么

1. 先在默认位置查找 LabAPI（Windows：`%APPDATA%\SCP Secret Laboratory\LabAPI`；Linux：`~/.config/SCP Secret Laboratory/LabAPI`）。找到后跳过填写目录；找不到时必须填写绝对路径
2. 选择作用域 `global` 或端口目录（例如 `7777`）
3. 把核心 `SLDataAPI.dll` 写入 `LabAPI/plugins/<scope>/`
4. 安装仓内模块。加载器同时扫描 `plugins/<scope>/` 与 `plugins/<scope>/modules/`。若该端口目录里已经有模块 DLL，安装器继续写到插件目录；否则写入 `modules/`
5. 把选中的伴随插件 `EchoExpress.dll` / `HitINF.dll` 写入同一插件目录
6. 若尚无配置，则在 `LabAPI/configs/<scope>/SLDataAPI/config.yml` 写入初始配置，并生成强随机 `verify_token`
7. 把 `0Harmony.dll` 与 `Newtonsoft.Json.dll` 写入 `LabAPI/dependencies/global/`。已有同名依赖默认保留，只有选择覆盖时才替换
8. 提示重启后需要核对的事项

口令不会打印到屏幕。安装器把它写入配置，并另存为本机文件 `verify_token.once`，阅读后应删除。

初始配置里危险区、控制面、语音默认关闭，`round_replay` 也写成 `false`。已有 `config.yml` 默认保留。

组件页用日常说法说明每个模块和伴随插件做什么。核心始终安装。

## 安全约束

- 只写入插件目录、模块目录、配置目录和依赖目录
- `--labapi` 以及填写页只接受绝对路径
- 拒绝路径穿越、非法作用域名、符号链接和重解析点
- 缺少或不匹配 SHA-256 时拒绝安装，不留下目标 DLL
- 不把安装逻辑或载荷打进 `SLDataAPI.dll`

CI 打包的是当前源码编译出的真实插件 DLL，不是占位包。SCP:SL Managed 程序集只用于编译引用，不入库、不打进安装包。

## 使用

直接运行安装器进入图形或终端向导。中英文可切换。

非交互示例：

```bash
./SLDataAPI-Setup-Offline --yes --labapi "/absolute/path/to/LabAPI" --scope 7777 --modules danger,map --companions echo
```

模块 id：`danger`、`replay`、`map`、`displaykit`、`reports`、`slplayer`、`webdav`。  
伴随插件 id：`echo`、`hitinf`。

装好后请重启服务器，再按 [[Quick-Start-Guide]] 核对启动横幅、放行端口并发出第一个请求。改配置可用 [[Setting-Config-Assistant]]。

## 版本

- SCP:SL **14.x**：继续用正式版 2.6.4，不必使用本预发布安装器
- SCP:SL **15.0**：使用 2.6.5-preview2 的离线安装器

相关：[[Module-Split-and-Upgrade]] · [[Building]] · [[Q&A]]
