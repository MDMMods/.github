<div align="center">

# 🎵 MDMMC — Muse Dash Mobile Modding Community

**Android ARM64 (`net8.0` / LemonLoader) Modding Ecosystem for Muse Dash**

[![Organization](https://img.shields.io/badge/GitHub-MDMMods-7e00ff?style=for-the-badge&logo=github)](https://github.com/MDMMods)
[![Target](https://img.shields.io/badge/Target-Android%20ARM64%20(arm64--v8a)-3ddc84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/MDMMods/MDMMC-Core)
[![Runtime](https://img.shields.io/badge/Runtime-LemonLoader%200.6.5%20%7C%20.NET%208-512bd4?style=for-the-badge&logo=dotnet)](https://github.com/MDMMods/MelonLoader)
[![License](https://img.shields.io/badge/Core%20License-MIT-e101fb?style=for-the-badge)](https://github.com/MDMMods/MDMMC-Core/blob/main/LICENSE)

[English](#english) · [简体中文](#简体中文)

</div>

---

<a id="english"></a>

## 🌍 English

**MDMMC (Muse Dash Mobile Modding Community)** brings an open-source, touch-friendly, and crash-resilient modding ecosystem to **Muse Dash on Android (ARM64 / `arm64-v8a`)**, built on top of **LemonLoader 0.6.5 (`.NET 8`)** and **Zygisk**.

### ✨ Highlights
- **Touch-First Shared UI (`MobileUiKit`)**: Resolution-independent virtual viewport scaling (zero stripped Unity ARM64 ICalls), dynamic top-bar button queue with automatic Back-button avoidance, inertial touch-drag scrolling, and UGUI raycast blocking with `0.15s` release debounce.
- **Pre-Load Compatibility Guard (`00_MDMMCGuard`)**: Strictly offline PE / ECMA-335 bytecode auditor (`System.Reflection.Metadata`, zero `Assembly.Load`). Hard-blocks x86/x64/Win32/WinForms desktop mods (`ERROR`) before they can crash the process, and displays a proceedable risk warning (`WARNING`) for undeclared mods.
- **Android 15/16 Ready**: Rust Bootstrap cross-compiled for `aarch64-linux-android` with 16KB ELF page-size alignment (`-Wl,-z,max-page-size=16384`).
- **Clean-Room & License-Respecting**: Zero copyrighted game assemblies or closed-source binaries are distributed here; all upstream forks strictly preserve their original licenses.

### 📦 Repositories

| Repository | Description | License |
| :--- | :--- | :--- |
| [**MDMMC-Core**](https://github.com/MDMMods/MDMMC-Core) | Core Android modding runtime: `MobileUiKit`, `00_MDMMCGuard`, `MuseDashArm64Fix`, `TapTapIapRaceFix`, `AndroidImguiAdapter`, `MDMMC.Mod.props`, and pure Zygisk injector source. | MIT |
| [**MelonLoader**](https://github.com/MDMMods/MelonLoader/tree/android-mdmmc) | Fork of `LemonLoader/MelonLoader` with Android ARM64 & 16KB ELF page-size Bootstrap adaptations (`android-mdmmc` branch). | Apache-2.0 |
| [**CustomAlbums**](https://github.com/MDMMods/CustomAlbums/tree/android-mdmmc) | Android ARM64 port of `MDMods/CustomAlbums` (`android-mdmmc` branch). | MIT |
| [**Amalgamuse**](https://github.com/MDMMods/Amalgamuse/tree/android-mdmmc) | Android ARM64 & `MobileUiKit` touch port of `ALLMarvelous/Amalgamuse` (`android-mdmmc` branch). | MIT |
| [**Cinema**](https://github.com/MDMMods/Cinema/tree/android-mdmmc) | Android ARM64 port of `MDMods/Cinema` (`android-mdmmc` branch). | MIT |
| [**md-mods**](https://github.com/MDMMods/md-mods/tree/android-mdmmc) | Android ARM64 & ultrawide UI port of 9 `bnfour/md-mods` QoL mods (`AlbumScroll`, `ColorScoreStatus`, `FeverSwitch`, `RankPreview`, `ScoreboardCharacters`, `SofterBackgroundDim`, `SongInfo`, `TrueAbove1kRank`, `UITweaks`). | MIT |

### 🛠️ For Mod Developers: Declare MDMMC Compatibility

To let `00_MDMMCGuard` recognize your mod as Android/MDMMC-ready without showing a warning dialog, import [`MDMMC.Mod.props`](https://github.com/MDMMods/MDMMC-Core/blob/main/MDMMC.Mod.props) from `MDMMC-Core` or add the assembly metadata attribute in your `.csproj`:

```xml
<ItemGroup>
  <AssemblyMetadata Include="MDMMC.Compatible" Value="true" />
</ItemGroup>
```

> Mods that directly reference `MobileUiKit.dll` are also automatically recognized as MDMMC-compatible.

### 📝 Future Project
- [ ] Google Play Version Support
- [ ] Rootless solution with Revanced

---

<a id="简体中文"></a>

## 🇨🇳 简体中文

**MDMMC（Muse Dash Mobile Modding Community）** 致力于为 **Muse Dash（喵斯快跑）Android ARM64（`arm64-v8a`）** 构建开源、原生触控友好、防崩溃的 Mod 生态框架，基于 **LemonLoader 0.6.5（`.NET 8`）** 与 **Zygisk** 驱动。

### ✨ 核心特性
- **共享安卓触控 UI 库（`MobileUiKit`）**：零禁用 ICall 的自适应虚拟视口缩放、顶栏按钮自动排队（动态避让左上角返回键）、惯性触屏拖拽滚动、UGUI 透明防穿透拦截层（含 `0.15s` 抬手防抖）以及系统级分级模态弹窗。
- **前置离线字节码守护（`00_MDMMCGuard`）**：在 `Plugins` 最早期使用 `System.Reflection.Metadata` 纯离线扫描 `Mods/*.dll`（严禁 `Assembly.Load`）。命中 x86/x64、Win32 P/Invoke 或桌面专属库时触发红色 **`ERROR`** 强阻断；未声明适配的托管 Mod 触发黄色 **`WARNING`** 风险确认并支持安全延迟放行。
- **适配现代安卓设备**：Rust Bootstrap 支持 `aarch64-linux-android` 与 Android 15/16 16KB ELF 页对齐（`-Wl,-z,max-page-size=16384`）。
- **合规与开源边界**：本组织仓库**不包含**任何游戏本体版权文件、闭源反编译产物或预编译二进制；所有上游开源 Fork 均完整保留原作者许可证。

### 📦 核心与移植仓库

| 仓库 | 说明 | 许可证 |
| :--- | :--- | :--- |
| [**MDMMC-Core**](https://github.com/MDMMods/MDMMC-Core) | 核心框架仓库：包含 `MobileUiKit`、`00_MDMMCGuard`、`MuseDashArm64Fix`、`TapTapIapRaceFix`、`AndroidImguiAdapter`、`MDMMC.Mod.props` 与纯源码 `zygisk-injector/`。 | MIT |
| [**MelonLoader**](https://github.com/MDMMods/MelonLoader/tree/android-mdmmc) | 基于 `LemonLoader/MelonLoader` 的安卓 ARM64 / 16KB 页对齐 Bootstrap 移植分支（`android-mdmmc`）。 | Apache-2.0 |
| [**CustomAlbums**](https://github.com/MDMMods/CustomAlbums/tree/android-mdmmc) | 自制谱加载器 `MDMods/CustomAlbums` 安卓 ARM64 移植（`android-mdmmc` 分支）。 | MIT |
| [**Amalgamuse**](https://github.com/MDMMods/Amalgamuse/tree/android-mdmmc) | 角色与技能分离 Mod 安卓触控 UI 移植（`android-mdmmc` 分支）。 | MIT |
| [**Cinema**](https://github.com/MDMMods/Cinema/tree/android-mdmmc) | 背景视频播放 Mod 安卓 ARM64 移植（`android-mdmmc` 分支）。 | MIT |
| [**md-mods**](https://github.com/MDMMods/md-mods/tree/android-mdmmc) | `bnfour` 系列 9 款体验增强 Mod 的安卓 ARM64 与超宽屏适配（`AlbumScroll`、`ColorScoreStatus`、`FeverSwitch`、`RankPreview`、`ScoreboardCharacters`、`SofterBackgroundDim`、`SongInfo`、`TrueAbove1kRank`、`UITweaks`）。 | MIT |

### 🛠️ 开发者接入指南

若你的 Mod 已适配 Android ARM64 与 MDMMC，请在 `.csproj` 中引入 `MDMMC-Core` 的 [`MDMMC.Mod.props`](https://github.com/MDMMods/MDMMC-Core/blob/main/MDMMC.Mod.props)，或直接添加编译期程序集元数据声明：

```xml
<ItemGroup>
  <AssemblyMetadata Include="MDMMC.Compatible" Value="true" />
</ItemGroup>
```

> 凡直接引用 `MobileUiKit.dll` 的 Mod 也会被 `00_MDMMCGuard` 自动识别为已适配 MDMMC。

### 📝 未来画饼
- [ ] Google Play国际版支持
- [ ] 基于Revanced的免Root安装方案


<div align="center">
<sub>Disclaimer: MDMMC is an independent community project and is not affiliated with PeroPeroGames or hasuhasu. Please support the official game!</sub>
</div>
