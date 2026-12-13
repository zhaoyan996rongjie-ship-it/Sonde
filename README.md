<div align="center">

<img src="./docs/images/app-icon.png" alt="Sonde App Icon" width="96" height="96" />

# Sonde

**精密硬件洞察、崩溃暗病溯源、实时网络遥测与智能磁盘空间管家**

*为 Windows 10 / 11 打造的 Apple Design 质感桌面级硬件检测与守护仪器*

[![Latest Release](https://img.shields.io/github/v/release/zhaoyan996rongjie-ship-it/Sonde?label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&style=flat-square&color=007aff)](https://github.com/zhaoyan996rongjie-ship-it/Sonde/releases/latest)
[![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D6?style=flat-square&logo=windows)](https://github.com/zhaoyan996rongjie-ship-it/Sonde/releases/latest)
[![Design](https://img.shields.io/badge/Design-Apple%20HIG%20%26%20WCAG%20AA-1c1c1e?style=flat-square)](#-视觉美学与个性主题)
[![Privacy](https://img.shields.io/badge/%E9%9A%90%E7%A7%81-%E9%9B%B6%E9%81%A5%E6%B5%8B%20%E2%80%A2%20%E6%9C%AC%E5%9C%B0%E6%A3%80%E6%B5%8B-34c759?style=flat-square)](#-安全与隐私承诺)

[**直接下载 Sonde.exe (v4.0.0 单文件)**](https://github.com/zhaoyan996rongjie-ship-it/Sonde/releases/latest/download/Sonde.exe) · [**下载绿色便携压缩包 (.zip)**](https://github.com/zhaoyan996rongjie-ship-it/Sonde/releases/download/v4.0.0/Sonde-v4.0.0-win64-portable.zip) · [更新日志](./CHANGELOG.md) · [问题反馈](https://github.com/zhaoyan996rongjie-ship-it/Sonde/issues)

</div>

---

<p align="center">
  <img src="./docs/images/overview.png" alt="Sonde 概览仪表盘" width="100%" />
</p>

## 为什么选择 Sonde？

**Sonde**（法语意为「精密探针」）是一款面向进阶用户、开发者与硬件爱好者的 Windows 全维度硬件监测、故障溯源与系统空间管理桌面应用。它彻底告别传统硬件工具杂乱老旧的表单界面，遵循 **Apple Human Interface Guidelines** 打造克制通透的层级、严谨的 WCAG 4.5:1+ 对比度与高帧率实时曲线，并坚持 **只展示来自真实硬件接口的实测读数，绝不虚构任何传感器数值**。

---

## 核心功能一览

### 1. 蓝屏、WHEA 硬件暗病溯源与新机一键验机（v4.0 新增）
<p align="center">
  <img src="./docs/images/crash-forensics.png" alt="Sonde 蓝屏与硬件暗病溯源" width="100%" />
</p>

- **蓝屏（BSOD）与硬件暗病溯源**：自动扫描 `C:\Windows\Minidump` 转储文件与近 30 天系统日志，精准解析 `BugCheck 1001` 停机码中文根因与排查建议、`WHEA-Logger` 底层 CPU/内存/PCIe 纠错告警、`Display TDR 4101` 显卡驱动重置与 `Kernel-Power 41` 异常断电时间线。
- **新机 / 二手电脑一键验机**：整合系统首次安装日期、SSD 通电与闪存磨损、电池健康状态、EDID 面板出厂信息与刷新率、物理内存对称性及近 30 天崩溃记录，一键输出客观验机结论。
- **一键导出 Apple 风格高清配置名片**：自动脱敏隐去硬件序列号、MAC 与 IP 隐私，同步当前主题配色，生成 `1920 × 1280` 视网膜级 PNG 配置名片随时分享。

<p align="center">
  <img src="./docs/images/inspect-spec-card.png" alt="Sonde 一键生成硬件配置名片" width="100%" />
</p>

---

### 2. 系统托盘、Mini HUD 悬浮监控胶囊与温控阈值预警（v4.0 新增）
<p align="center">
  <img src="./docs/images/guardian-hud-settings.png" alt="Sonde 系统托盘、Mini HUD 与阈值预警设置" width="100%" />
</p>

- **系统托盘低功耗驻留**：支持关闭主窗口时收起至右下角系统托盘，持续在后台执行硬件守护，右键托盘菜单随时呼出主窗或退出。
- **桌面迷你悬浮监控胶囊（Mini HUD）**：独立置顶圆角 Apple 风格极简胶囊，不占任务栏与 `Alt+Tab`，支持自由拖动、自选 1~4 项核心指标（CPU 占用 / GPU 温度 / 内存占比 / 实时网速 / SSD 温度）、**鼠标点击穿透**（适合全屏游戏/设计工作）并与当前主题自动同步配色。
- **自定义硬件异常阈值桌面预警**：自由设定 GPU 温度、NVMe/SSD 温度、物理内存占用与系统盘 C 剩余空间警戒线，内置 5 分钟防刷屏冷却温和提醒。

---

### 3. 性能管家、开机启动项体检与屏幕 / 键盘 / 蓝牙 / USB 实测（v4.0 新增）
- **高占用进程榜（Top 35）**：按 CPU、物理内存或累计磁盘 IO 实时揪出资源消耗大户；核心系统进程内置硬保护防误杀，普通卡死进程支持一键定位与安全终止。
- **开机启动项体检**：直连 Windows 注册表 `Run` / `Startup` 与官方 `StartupApproved` 状态位，与任务管理器 100% 互通，支持无损启停并保护系统核心服务。
- **屏幕坏点 / 高刷 / 键盘无冲实测套件**：提供纯黑漏光、纯白暗点、RGB 纯色与 16 阶灰度全屏屏幕检测，内置高刷流畅度对比演示与键盘实时全键无冲（NKRO）测试矩阵。
- **蓝牙外设电量与 USB 端口拓扑**：读取支持电量协议的蓝牙耳机/键鼠实时电量（`DEVPKEY_Bluetooth_Battery`），完整解析本机 USB4 / USB 3.2 / USB 3.1 主控制器代际与理论带宽。

---

### 4. 全维度硬件实时遥测与声卡 / 网卡深度体检
<p align="center">
  <img src="./docs/images/audio-diagnostics.png" alt="Sonde 声卡与音频硬件诊断" width="100%" />
</p>

- **综合健康评分**：实时汇总 CPU、NVIDIA GPU 温度与显存、物理内存与插槽 JEDEC 解码、NVMe/SSD SMART 温度与寿命磨损、ACPI 电池、EDID 面板、网卡与声卡状态给出 `0-100` 健康分。
- **声卡与音频硬件诊断**：清晰区分板载主声卡、显卡 HDMI/DP 音频、USB 外置与虚拟声卡，实时监控 MMDEVAPI 输出/输入端点、核心音频服务与近 7 天驱动日志，内置安全柔和的「左声道 / 右声道 / 双声道」试音自检。
- **轻量性能自检与离线报告**：支持 CPU / 内存 / 磁盘轻量吞吐自检，以及单文件离线 **HTML 体检报告** 与 **JSON 硬件快照** 导出。

---

### 5. 实时网速监控、Wi-Fi 深度档案与网卡异常分析
<p align="center">
  <img src="./docs/images/network.png" alt="Sonde 实时网络监控" width="100%" />
</p>

- **分网卡 90 秒实时波形**：支持全部网卡汇总或单一物理/虚拟网卡下行/上行实时曲线、峰值速率、累计流量与丢包/错包健康统计。
- **Wi-Fi 档案与延迟诊断**：展示 SSID、Wi-Fi 6/6E 协议、频段、信道与信号强度；内置并行网关/DNS 延迟抖动测试与活跃联网进程榜。
- **网卡硬件异常分析**：读取设备管理器错误码中文诊断、PCI/USB 硬件 ID、WHQL 数字签名，自动预警千兆/2.5G 网卡降速至百兆与核心网络服务异常。

---

### 6. 12 大类磁盘分析、防误删清理、重复大文件去重与快照对比
<p align="center">
  <img src="./docs/images/disk-analyzer.png" alt="Sonde 12 大类磁盘空间分析" width="100%" />
</p>

- **高速 12 大类文件分类统计**：覆盖视频、图片、音频、文档、`.exe`/`.msi` 安装包、压缩包、代码工程、游戏资源镜像（`.pak`/`.iso`）、AI 模型数据库、缓存日志等，支持 macOS 风格堆叠容量条与分类 Top 20 大文件快速定位。
- **三段式零误判「重复大文件去重」（v4.0 新增）**：体积初筛 → 首尾 64KB 指纹 → 全量 SHA-256 100% 精确核验，自动标记建议保留项与冗余副本，支持安全移入回收站。
- **磁盘空间历史快照对比（v4.0 新增）**：自动记录每次扫描的一级目录体积基线，再次扫描精准对比出空间暴涨最快的目录。
- **防误删智能清理**：精选 12 项白名单安全清理规则，系统目录硬拦截；高占用子文件提供「归属程序与删除影响」二次确认告知，防止误删游戏资源包或工程依赖。

---

### 7. 视觉美学、个性主题与远程自动更新
<p align="center">
  <img src="./docs/images/themes-midnight.png" alt="Sonde 个性主题系统" width="100%" />
</p>

- **6 套 Apple Design 主题预设 + 自由定制**：内置 *Apple 经典蓝*、*钛金属石墨*、*午夜深海*、*苍翠松绿*、*星光琥珀*、*紫罗兰霓光*，支持跟随系统深浅色、自定义强调色拾色器（自动派生 WCAG 4.5:1+ 配色）、圆角尺度、毛玻璃质感与密度调节（`Ctrl + ,` 快速呼出设置）。
- **一体化无边框融合窗口**：Windows 11 原生圆角、Aero Snap 拖拽分屏与随主题实时同步变色的 1px DWM 细边框。
- **温和远程更新与 SHA-256 强制校验**：后台静默检测新版本并展示完整更新日志，下载后强制比对 SHA-256 哈希并支持一键备份热替换重启。

<p align="center">
  <img src="./docs/images/remote-update.png" alt="Sonde 远程软件更新" width="100%" />
</p>

---

## 快速开始

### 系统要求
- **操作系统**：Windows 10 (1903+) 或 Windows 11（64 位 x64）
- **运行环境**：已内置完整运行环境，依赖 Windows 10/11 原生自带的 Microsoft Edge WebView2 Runtime（绿色单文件，无需安装 Python 或其他运行库）

### 下载与使用
1. 前往 [**Releases 页面**](https://github.com/zhaoyan996rongjie-ship-it/Sonde/releases/latest) 的 **Assets** 区域下载以下任一成品：
   - **`Sonde.exe`**（独立单文件，下载即用）
   - **`Sonde-v4.0.0-win64-portable.zip`**（绿色便携压缩包，解压后包含 `Sonde.exe` 与 `使用说明.txt`）
   > **提示**：请勿下载下方 GitHub 自动生成的 `Source code (zip)` / `Source code (tar.gz)`，系统源码包内仅含仓库文档与截图，不包含 `.exe` 程序。
2. 双击运行 `Sonde.exe`，并在 Windows UAC 提示中允许设备管理员权限（用于读取底层 NVMe SMART、WMI、Minidump 蓝屏记录、声卡与网卡硬件状态）。
3. 按 `Ctrl + ,` 可快速打开「设置」切换 Apple 主题、开启桌面 Mini HUD 悬浮监控胶囊或自定义温控预警阈值。

---

## 版本校验（v4.0.0）

| 文件名 | 说明 | 文件大小 | SHA-256 |
| :--- | :--- | :--- | :--- |
| **`Sonde.exe`** | 独立单文件可执行程序 | `18.03 MB`（`18,902,955 bytes`） | `76b2bf168a3823550a87a4083f64ce50fd524cfe107af72d8ad1039bc926b6b0` |
| **`Sonde-v4.0.0-win64-portable.zip`** | 绿色便携压缩包（含程序与说明） | `17.70 MB`（`18,563,231 bytes`） | `4aaa63927a77757796bbcf87b18121e404fc0b88a1f50c392c88828b7e7c5b58` |
| **`manifest.json`** | 远程自动更新清单 | `1.69 KB` | https://github.com/zhaoyan996rongjie-ship-it/Sonde/releases/latest/download/manifest.json |

在 PowerShell 中可使用以下命令核验下载文件的完整性：

```powershell
Get-FileHash -Algorithm SHA256 .\Sonde.exe
```

---

## 安全与隐私承诺

- **100% 本地硬件采集，零遥测上传**：你的硬件配置、磁盘文件清单、进程与崩溃日志仅在本机内存中处理与展示，绝不向任何外部服务器上传用户隐私数据；配置名片导出默认自动脱敏序列号、MAC 与 IP。
- **联网范围透明**：程序仅在「检查/下载软件更新」及你主动点击「网络延迟测试」时访问网络；你可以在「设置 → 软件更新」中随时关闭启动自动检查更新。
- **为何需要管理员权限？**：Windows 底层存储 SMART 温度/磨损、`Minidump` 蓝屏转储、部分 ACPI/WMI 硬件信息与系统级进程/启动项管理需要管理员权限。
- **关于杀毒软件与 Windows SmartScreen 提示**：本程序为个人独立发布的未签名二进制程序（采用 15 模块 Cython + MSVC 原生编译与资源加密封装，未采用易引发误报的 UPX 加壳）。首次运行若遇 Windows Defender SmartScreen 提示，请先比对上方 SHA-256 哈希一致后，点击「更多信息 → 仍要运行」。

---

## 版权与分发说明

本仓库公开发布 **Sonde** 的正式版可执行程序、版本更新清单与产品文档，免费向所有人开放下载与个人/办公使用。详情请见 [LICENSE](./LICENSE)。

如在使用过程中遇到硬件兼容问题或有新功能建议，欢迎在 [Issues](https://github.com/zhaoyan996rongjie-ship-it/Sonde/issues) 中提交反馈！
