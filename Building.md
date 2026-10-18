# 构建与发布

对齐 **2.6.1 Mores** 维护者流程（`main`）；2.6.2-preview 的差异见文末。

## 环境

- .NET SDK（能构建 `net48`）
- 已安装 **SCP:SL Dedicated Server**（提供 `Assembly-CSharp` 等）
- 本机 LabAPI 运行时目录（含 `LabApi.dll`）

## 编译

```bash
dotnet build -c Release
# 产物：bin/Release/net48/SLDataAPI.dll
```

### MSBuild 路径覆盖

游戏 Managed 与 LabAPI 默认按本机路径引用；其他机器：

```bash
dotnet build -c Release \
  -p:SCPSL_DIR="/path/to/SCPSL_Data/Managed" \
  -p:LABAPI_DIR="/path/to/AppData/.../LabAPI"
```

仓库**不**分发游戏 DLL；缺失引用会编译失败。

## 强名称签名

仓库根目录存在 `key.snk` 时 Release 自动强名称签名，公钥令牌 `3ec73bb20070fa9c`。  
`key.snk` 不入库。

> 现状：目前 GitHub 上的官方 Release DLL（含 2.6.1 Mores）**未强签名**，因此自动更新只提示、不安装（见 [[Security-Model]]「自动更新」）。

## 部署

1. `SLDataAPI.dll` → `%AppData%/SCP Secret Laboratory/LabAPI/plugins/global/`
2. 依赖 → `LabAPI/dependencies/global/`：`0Harmony.dll`（2.3.x）与 `Newtonsoft.Json.dll`（13.0.x），游戏本身不自带  
   - Harmony：https://github.com/pardeike/Harmony/releases（选 **net472**）  
   - Newtonsoft.Json：https://www.nuget.org/packages/Newtonsoft.Json（13.0.x）  
   - 或从完整安装 LabAPI 的服务器 `dependencies/global/` 复制
3. 重启游戏服务器；配置见 [[Configuration]]

## 自动更新（运行时）

`auto_update_install` 从 GitHub Releases 拉取同名程序集，校验程序集名与签名。  
只安装**正式稳定包**：跳过 prerelease/draft，以及 tag 名含 `beta` / `alpha` / `rc` / `preview` / `dev` 等标识的版本。预发布一律在 GitHub 上勾选 **Pre-release**，tag 名也带 `preview`（如 `v2.6.2-preview_Holiday26`、`v2.6.1-preview_RIDGE`），双重保险。

## 发布检查清单（维护者）

1. 更新 `Plugin.Version`、`SLDataAPI.csproj`（`Version` / `AssemblyVersion` / `FileVersion` / `InformationalVersion`）与用户可见版本字符串（当前 **2.6.1** / **Mores**）
2. `dotnet build -c Release` 干净通过
3. 运行相关单测（如 `tests/SLDataAPI.Auth.Tests`、Update、WebDav）
4. 打 Git tag（正式版 `v<版本>_<代号>`，如 `v2.6.1_Mores`；预发布 `v<版本>-preview_<代号>`，如 `v2.6.2-preview_Holiday26`），上传 Release 资产（`SLDataAPI.dll`、DevKit zip、`AdaptedPluginSample.dll`）；预发布勾选 **Pre-release**
5. 同步本 Wiki：现行接口改 [[HTTP-API]]；历史对照改 [[Old-HTTP-API]]
6. 功能开发可走长期分支，**合入 `main` 并发正式包后再改稳定文档**

## 2.6.2-preview（节日分支）

- 分支 `preview/v2.6.2-holiday`，未合入 `main`。
- 编译引用 SCP:SL **14.2.8**（Steam `holiday` 分支）的 `Assembly-CSharp.dll`：用 `-p:SCPSL_DIR=...` 指向 14.2.8 的 `Managed` 目录。用 14.2.7 的 DLL 编不过（缺新成员）。
- 设计上在 14.2.7 运行时缺少新成员会自动回落，但**未在 14.2.7 服务器上实测**。详见 [[Holiday-Preview]]。

## 目录结构

见 [[Architecture]]。
