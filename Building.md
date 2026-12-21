# 构建与发布

对齐 `main` 上的维护者流程。预发布与正式版都在 `main` 上推进。

## 环境

- .NET SDK（能构建 `net48`）
- 已安装 **SCP:SL Dedicated Server**（提供游戏 Managed 程序集）
- 本机 LabAPI 运行时目录（含 `LabApi.dll`）
- 构建安装器或 Setting 时还需要 Rust 工具链

仓库**不**分发游戏 DLL；缺失引用会编译失败。CI 会下载 SCP:SL 专用服务器 `public-beta` 的 Managed 程序集，**仅作编译引用**，不入库、不打进安装包。

## 编译核心与模块

```bash
dotnet build SLDataAPI.sln -c Release
# 核心：bin/Release/net48/SLDataAPI.dll
# 模块：各 modules/SLDataAPI.Module.*/ 输出 SLDataAPI.Module.*.dll
```

### MSBuild 路径覆盖

游戏 Managed 与 LabAPI 默认按本机路径引用；其他机器：

```bash
dotnet build -c Release \
  -p:SCPSL_DIR="/path/to/SCPSL_Data/Managed" \
  -p:LABAPI_DIR="/path/to/AppData/.../LabAPI"
```

当前 `main` 上的 2.6.5-preview 面向 SCP:SL 15.0（`RequiredApiVersion` 为 `2.0.0`）。14.x 生产服请继续使用正式版 2.6.4。

## 构建离线安装器与 Setting

见仓库 [`installer/README.md`](https://github.com/DNTOF/SLDataAPI/blob/main/installer/README.md) 与 [`config-studio/README.md`](https://github.com/DNTOF/SLDataAPI/blob/main/config-studio/README.md)。

CI 的 `installer` 作业会编译真实插件 DLL 并打包正式离线载荷；`config-studio` 作业交叉编译 `Setting` / `Setting.exe`。这些文件先作为工作流制品保留，再整理为未来 preview 资产。打 tag 发布 GitHub Release 是单独步骤。

## 强名称签名

仓库根目录存在 `key.snk` 时 Release 自动强名称签名，公钥令牌 `3ec73bb20070fa9c`。  
`key.snk` 不入库。未强签名的当前构建会拒绝自动安装更新。

Windows 安装器与 `Setting.exe` 的 Authenticode 签名只接受带 Code Signing 用途的证书。没有合适证书时文件保持未签名。服务器 TLS 证书不能用于文件签名。

## 部署

推荐用 [[Offline-Installer]]。手动部署：

1. `SLDataAPI.dll` → `%AppData%/SCP Secret Laboratory/LabAPI/plugins/global/`
2. 需要的 `SLDataAPI.Module.*.dll` → 同一插件目录，或 `plugins/global/modules/`
3. 可选伴随插件 `EchoExpress.dll`、`HitINF.dll` → 同一插件目录
4. 依赖 → `LabAPI/dependencies/global/`：`0Harmony.dll` 与 `Newtonsoft.Json.dll`，游戏本身不自带  
   - `0Harmony.dll`：2.3.x，建议与 LabAPI 自带的一致。[Harmony Releases](https://github.com/pardeike/Harmony/releases) 选 **net472**。缺了会加载失败，或事件补丁不生效。  
   - `Newtonsoft.Json.dll`：13.0.x，程序集版本 13.0.0.0。[NuGet](https://www.nuget.org/packages/Newtonsoft.Json)。缺了会加载失败，或启动即崩。  
   - 或从完整安装 LabAPI 的服务器 `dependencies/global/` 复制
5. 重启游戏服务器；配置见 [[Configuration]]。也可用 [[Setting-Config-Assistant]] 改配置

自动更新只替换独立的 `SLDataAPI.dll`，不会自动安装模块 DLL。升级后请同时更新模块，见 [[Module-Split-and-Upgrade]]。

## 自动更新（运行时）

`auto_update_install` 从 GitHub Releases 拉取同名程序集，校验程序集名与签名。  
只安装**正式稳定包**：跳过 prerelease/draft，以及 tag 名含 `beta` / `alpha` / `rc` / `preview` / `dev` 等标识的版本。预发布一律在 GitHub 上勾选 **Pre-release**，tag 名也带 `preview`（`v<版本>-preview_<代号>`），双重保险。

因此 14.x 生产服会继续停在 Latest 正式版；15.0 预发布需要手动安装。

## 发布检查清单（维护者）

1. 更新 `Plugin.Version`、`SLDataAPI.csproj` 与各模块 csproj 的 `Version` / `AssemblyVersion` / `FileVersion` / `InformationalVersion`
2. 构建核心与 7 个模块，逻辑测试通过
3. 确认 CI 能打出真实离线安装器与 Setting（不是占位载荷）
4. 打 Git tag（正式版 `v<版本>_<代号>`；预发布 `v<版本>-preview_<代号>` 或 `v<版本>-preview2_<代号>`），上传 Release 资产：独立 `SLDataAPI.dll`、离线安装器、Setting、`SHA256SUMS.txt`；预发布勾选 **Pre-release**
5. 同步本 Wiki：现行接口改 [[HTTP-API]]；历史对照改 [[Old-HTTP-API]]
6. 功能开发合入 `main` 后再改文档。预发布不再放到 `preview/*` 分支

## 预发布

- 源码在 `main`，以 GitHub Pre-release 发布。
- 需要针对 Steam 测试分支编译时，用 `-p:SCPSL_DIR=...` 指向该分支的 `Managed` 目录。
- 节日相关的游戏类型一律按名称反射查找，游戏版本缺少时运行时 fail-closed，见 [[Holiday-Features]]。

## 目录结构

见 [[Architecture]]。
