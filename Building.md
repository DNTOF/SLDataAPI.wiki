# 构建与发布

对齐 **2.6.1 RIDGE** 维护者流程。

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
`key.snk` 不入库；发布流水线使用保管的密钥，保证自动更新校验通过。

## 部署

1. `SLDataAPI.dll` → `%AppData%/SCP Secret Laboratory/LabAPI/plugins/global/`
2. 依赖 → `LabAPI/dependencies/global/`：`0Harmony.dll`（2.3.x）与 `Newtonsoft.Json.dll`（13.0.x），游戏本身不自带  
   - Harmony：https://github.com/pardeike/Harmony/releases（选 **net472**）  
   - Newtonsoft.Json：https://www.nuget.org/packages/Newtonsoft.Json（13.0.x）  
   - 或从完整安装 LabAPI 的服务器 `dependencies/global/` 复制
3. 重启游戏服务器；配置见 [[Configuration]]

## 自动更新（运行时）

`auto_update_install` 从 GitHub Releases 拉取同名程序集，校验程序集名与签名。  
只安装**正式稳定包**：跳过 prerelease/draft，以及 tag 名含 `beta` / `alpha` / `rc` / `preview` / `dev` 等标识的版本。tag 名本身不含这些标识的预发布（如 `v2.6.1_RIDGE`）必须在 GitHub 上勾选 **Pre-release**，否则会被当作稳定版推送。

## 发布检查清单（维护者）

1. 更新 `Plugin.Version`、`SLDataAPI.csproj`（`Version` / `AssemblyVersion` / `FileVersion` / `InformationalVersion`）与用户可见版本字符串（当前 **2.6.1** / **RIDGE**）
2. `dotnet build -c Release` 干净通过
3. 运行相关单测（如 `tests/SLDataAPI.Auth.Tests`、Update、WebDav）
4. 打 Git tag（如 `v2.6.1_RIDGE`），上传 Release 资产（`SLDataAPI.dll`、DevKit zip、`AdaptedPluginSample.dll`）；含内测功能的版本勾选 **Pre-release**
5. 同步本 Wiki：现行接口改 [[HTTP-API]]；历史对照改 [[Old-HTTP-API]]
6. 功能开发可走长期分支，**合入 `main` 并发正式包后再改稳定文档**

## 目录结构

见 [[Architecture]]。
