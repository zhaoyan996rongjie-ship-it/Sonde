<div align="center">

<img src="./docs/images/app-icon.png" alt="Sonde App Icon" width="96" height="96" />

# Sonde

**精密硬件洞察、实时网络遥测与智能磁盘空间管家**

*为 Windows 10 / 11 打造的 Apple Design 质感桌面级硬件检测仪器*

[![Latest Release](https://img.shields.io/github/v/release/zhaoyan996rongjie-ship-it/Sonde?label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&style=flat-square&color=007aff)](https://github.com/zhaoyan996rongjie-ship-it/Sonde/releases/latest)
[![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D6?style=flat-square&logo=windows)](https://github.com/zhaoyan996rongjie-ship-it/Sonde/releases/latest)
[![Design](https://img.shields.io/badge/Design-Apple%20HIG%20%26%20WCAG%20AA-1c1c1e?style=flat-square)](#-视觉美学与个性主题)
[![Privacy](https://img.shields.io/badge/%E9%9A%90%E7%A7%81-%E9%9B%B6%E9%81%A5%E6%B5%8B%20%E2%80%A2%20%E6%9C%AC%E5%9C%B0%E6%A3%80%E6%B5%8B-34c759?style=flat-square)](#-安全与隐私承诺)

[**直接下载 Sonde.exe (v3.1.0 单文件)**](https://github.com/zhaoyan996rongjie-ship-it/Sonde/releases/latest/download/Sonde.exe) · [**下载绿色便携压缩包 (.zip)**](https://github.com/zhaoyan996rongjie-ship-it/Sonde/releases/download/v3.1.0/Sonde-v3.1.0-win64-portable.zip) · [更新日志](./CHANGELOG.md) · [问题反馈](https://github.com/zhaoyan996rongjie-ship-it/Sonde/issues)

</div>

---

<p align="center">
  <img src="./docs/images/overview.png" alt="Sonde 概览仪表盘" width="100%" />
</p>

## 为什么选择 Sonde？

**Sonde**（法语意为「精密探针」）是一款面向进阶用户、开发者与硬件爱好者的 Windows 全维度硬件监测与系统空间管理桌面应用。它彻底告别传统硬件工具杂乱老旧的表单界面，遵循 **Apple Human Interface Guidelines** 打造克制通透的层级、严谨的 WCAG 4.5:1+ 对比度与高帧率实时曲线，并坚持 **只展示来自真实硬件接口的实测读数，绝不虚构任何传感器数值**。

---

## 核心功能一览

### 1. 全维度硬件实时遥测与体检
- **综合健康评分**：综合 CPU 负载、GPU 温度与显存、物理内存压力、NVMe/SSD SMART 健康度与寿命磨损、分区余量及电源状态实时给出 `0-100` 健康分与逐项诊断建议。
- **处理器（CPU）**：型号规格、缓存拓扑、逻辑核心/线程实时热力矩阵与频率监控。
- **图形显卡（GPU）**：深度集成独立 NVIDIA GPU 实时温度、核心负载、功耗、P-State 与显存占用遥测，同时完整列出核显与所有显示适配器驱动档案。
- **物理内存与插槽拓扑**：实时占用与可用余量、插槽排布可视化，支持 JEDEC 厂商编码自动解码（如 Samsung / SK Hynix / Micron / Kingston 等）与料号/频率展示。
- **存储与 SMART 健康**：物理磁盘总线/介质类型、NVMe 实时温度、闪存磨损度、固件版本与逻辑分区容量监控。
- **主板、BIOS、电池与外设**：主板型号、UEFI 安全启动状态、ACPI 电池健康/电压/功率、EDID 显示器面板厂商/分辨率/刷新率解析以及 USB/蓝牙/音频外设归类视图。
- **轻量性能自检与离线报告**：内置可随时中断的 CPU / 内存 / 磁盘轻量吞吐自检，支持一键导出单文件离线 **HTML 硬件体检报告** 与结构化 **JSON 硬件快照**。

---

### 2. 实时网速监控与 Wi-Fi 深度档案
<p align="center">
  <img src="./docs/images/network.png" alt="Sonde 实时网络监控" width="100%" />
</p>

- **分网卡 90 秒实时波形**：支持「全部网卡汇总」或按单一物理/虚拟网卡独立监测下行/上行实时速率曲线、本次峰值、开机累计流量以及零丢包/错包健康指标。
- **Wi-Fi 无线连接档案**：实时解析当前连接 SSID、无线协议标准（如 Wi-Fi 6 / 6E）、频段（2.4 GHz / 5 GHz / 6 GHz）、信道、信号强度百分比与 dBm 估算。
- **并行延迟诊断与联网进程**：一键并行测试路由器网关与多路公共 DNS 的平均延迟、抖动与丢包率，并实时列出活跃连接数与高活跃度联网进程。
- **网卡硬件状态与异常分析（v3.1 新增）**：深度读取设备管理器错误码（Code 0/10/22/28/31/43 等中文诊断）、PCI/USB 硬件标识、驱动版本/日期/WHQL 签名状态，自动预警千兆/2.5G 网卡降速至百兆、收发错包丢包、核心网络服务异常及近 7 天网卡驱动事件日志。

---

### 3. 声卡与音频硬件状态检测及异常分析（v3.1 新增）
<p align="center">
  <img src="./docs/images/audio-diagnostics.png" alt="Sonde 声卡与音频硬件诊断" width="100%" />
</p>

- **全链路声卡与端点监测**：清晰区分物理声卡（板载 Realtek / NVIDIA HDMI / 英特尔智音 / USB 声卡）与虚拟声卡，实时列出全部音频输出（扬声器/耳机）与输入（麦克风）端点在线状态与问题码。
- **智能异常诊断与服务守护**：自动核验驱动 WHQL 签名、设备管理器故障码、核心音频服务（`Audiosrv` / `AudioEndpointBuilder`）运行状态与近 7 天音频驱动告警日志，并同步纳入整机综合健康分与离线体检报告。
- **安全左右声道试音自检**：内置柔和的 Web Audio 本地试音工具，支持一键验证左声道、右声道与双声道立体声实际发声链路。

---

### 4. 12 大类磁盘空间分析与防误删智能清理
<p align="center">
  <img src="./docs/images/disk-analyzer.png" alt="Sonde 12 大类磁盘空间分析" width="100%" />
</p>

- **高速 12 大类文件分类统计**：覆盖视频影音、图片与设计素材、音频音乐、办公与电子文档、程序与安装包（`.exe`/`.msi`/`.dll` 等）、压缩包归档、代码与开发工程、游戏资源与镜像（`.pak`/`.iso` 等）、AI 模型与数据库、缓存与日志、字体配置及其他文件。点击任意分类可展开体积 Top 20 文件，支持一键定位或安全移入回收站。
- **白名单安全垃圾扫描**：精选 12 项高安全度可清理缓存与临时文件规则，强制硬拦截系统核心目录，绝不触碰浏览器书签、密码与个人文档。
- **谨慎大文件「归属程序与删除影响」智能识别**：扫描注册表已安装应用与常见游戏/开发目录特征，将高占用子文件单独列入谨慎区（默认不勾选），删除前通过二次确认弹窗明确告知 **该文件属于哪个程序以及删除后会带来什么具体影响**，最大限度防止误删游戏资源包或工程依赖。

---

### 5. 视觉美学与个性主题
<p align="center">
  <img src="./docs/images/themes-midnight.png" alt="Sonde 个性主题系统" width="100%" />
</p>

- **6 套 Apple Design 精选主题预设**：内置 *Apple 经典蓝*、*钛金属石墨*、*午夜深海*、*苍翠松绿*、*星光琥珀*、*紫罗兰霓光*，浅色与深色双态均经过 WCAG 4.5:1+ 对比度精调。
- **自主个性化定制**：支持跟随 Windows 系统外观或手动切换浅/深色、自定义品牌强调色拾色器（自动派生满足 WCAG 4.5:1+ 的高对比按钮色与文字色并实时显示对比度）、卡片圆角尺度、毛玻璃材质强度与界面信息密度调节，快捷键 `Ctrl + ,` 随时呼出设置。
- **一体化无边框融合窗口**：移除厚重的传统系统标题栏，结合 Windows 11 原生圆角、柔和阴影、Aero Snap 拖拽分屏与随主题实时同步变色的 1px 细腻边框，让顶栏、侧栏与窗口浑然一体。
- **配置持久化**：所有主题与偏好保存于 `%APPDATA%\Sonde\settings.json`，软件升级后自动完整保留。

---

### 6. 远程自动检测更新与安全热替换
<p align="center">
  <img src="./docs/images/remote-update.png" alt="Sonde 远程软件更新" width="100%" />
</p>

- **温和无打扰提醒**：启动后在后台静默检查最新版本，发现新版本时仅在概览顶部与侧栏「设置」入口提供温和提示，绝不弹窗打断当前操作。
- **透明更新日志与 SHA-256 强制校验**：在设置页完整展示新版本 Changelog、发布日期、包体大小与 SHA-256 摘要；下载完成后强制校验 SHA-256 哈希，若发现任何字节不匹配立即丢弃拦截。
- **原子热替换自重启**：校验通过后可一键备份旧版、原子替换并自动重启至新版本，同时支持自定义镜像清单源。

---

## 快速开始

### 系统要求
- **操作系统**：Windows 10 (1903+) 或 Windows 11（64 位 x64）
- **运行环境**：已内置完整运行环境，依赖 Windows 10/11 原生自带的 Microsoft Edge WebView2 Runtime（绿色单文件，无需安装 Python 或其他运行库）

### 下载与使用
1. 前往 [**Releases 页面**](https://github.com/zhaoyan996rongjie-ship-it/Sonde/releases/latest) 的 **Assets** 区域下载以下任一成品：
   - **`Sonde.exe`**（独立单文件，下载即用）
   - **`Sonde-v3.1.0-win64-portable.zip`**（绿色便携压缩包，解压后包含 `Sonde.exe` 与 `使用说明.txt`）
   > **提示**：请勿下载下方 GitHub 自动生成的 `Source code (zip)` / `Source code (tar.gz)`，系统源码包内仅含仓库文档与截图，不包含 `.exe` 程序。
2. 双击运行 `Sonde.exe`，并在 Windows UAC 提示中允许设备管理员权限（用于读取底层 NVMe SMART、WMI、声卡与网卡硬件状态）。
3. 按 `Ctrl + ,` 可快速打开「设置」切换你喜欢的 Apple 主题配色或检查版本更新。

---

## 版本校验（v3.1.0）

| 文件名 | 说明 | 文件大小 | SHA-256 |
| :--- | :--- | :--- | :--- |
| **`Sonde.exe`** | 独立单文件可执行程序 | `17.69 MB`（`18,549,187 bytes`） | `5a6a57b9569f55bd92a6810d9ec4068ff1f6c0d08ea22c87b780ea01a17d52eb` |
| **`Sonde-v3.1.0-win64-portable.zip`** | 绿色便携压缩包（含程序与说明） | `17.38 MB`（`18,222,847 bytes`） | `1d835e32310e97135b1b25e493a98e12c0c780eb13400a293334976b58d36236` |
| **`manifest.json`** | 远程自动更新清单 | `1.42 KB` | https://github.com/zhaoyan996rongjie-ship-it/Sonde/releases/latest/download/manifest.json |

在 PowerShell 中可使用以下命令核验下载文件的完整性：

```powershell
Get-FileHash -Algorithm SHA256 .\Sonde.exe
```

---

## 安全与隐私承诺

- **100% 本地硬件采集，零遥测上传**：你的硬件配置、磁盘文件清单、网络进程与检测报告仅在本机内存中处理与展示，绝不向任何外部服务器上传用户隐私数据。
- **联网范围透明**：程序仅在「检查/下载软件更新」及你主动点击「网络延迟测试」时访问网络；你可以在「设置 → 软件更新」中随时关闭启动自动检查更新。
- **为何需要管理员权限？**：Windows 底层存储 SMART 温度/磨损、部分 ACPI/WMI 硬件信息与系统级网络进程归属需要管理员权限读取。
- **关于杀毒软件与 Windows SmartScreen 提示**：本程序为个人独立发布的未签名二进制程序（采用 Cython + MSVC 原生编译与资源加密封装，未采用易引发误报的 UPX 加壳）。首次运行若遇 Windows Defender SmartScreen 蓝屏提示，请先比对上方 SHA-256 哈希一致后，点击「更多信息 → 仍要运行」。

---

## 版权与分发说明

本仓库公开发布 **Sonde** 的正式版可执行程序、版本更新清单与产品文档，免费向所有人开放下载与个人/办公使用。详情请见 [LICENSE](./LICENSE)。

如在使用过程中遇到硬件兼容问题或有新功能建议，欢迎在 [Issues](https://github.com/zhaoyan996rongjie-ship-it/Sonde/issues) 中提交反馈！
