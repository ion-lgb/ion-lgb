<div align="center">

# ion

**服务器基础设施与带外运维 · 独立软件开发者 · TASERVER**

[![Website](https://img.shields.io/badge/Website-jxe.cc-0F172A?style=flat-square&logo=safari&logoColor=white)](https://www.jxe.cc)
[![GitHub](https://img.shields.io/badge/GitHub-ion--lgb-1E293B?style=flat-square&logo=github&logoColor=white)](https://github.com/ion-lgb)
[![X](https://img.shields.io/badge/X-@lgb__ion-0F172A?style=flat-square&logo=x&logoColor=white)](https://x.com/lgb_ion)
[![Location](https://img.shields.io/badge/Location-Guangzhou%2C%20China-334155?style=flat-square)](https://github.com/ion-lgb)

</div>

---

## 个人简介

长期深耕数据中心基础设施（IDC）与服务器硬件带外运维领域，专注于协议级基础设施工具、可观测性方案以及本地优先（Local-First）原生应用的工程设计与实现。

在软件架构实践中，坚持**协议准确、轻量可控、隐私自主与开箱即用**的工程原则，致力于以清晰、可靠且低外部依赖的实现解决实际运维与个人效率场景中的核心问题。

---

## 核心方向

- **数据中心基础设施与带外运维（Out-of-Band Infrastructure）**
  围绕多厂商服务器硬件带外管理协议（IPMI 2.0、RMCP、ASF、Redfish、DCMI）构建标准化运维工具链，覆盖局域网资产协议发现、安全基线巡检与无代理硬件监控。
- **跨平台桌面与命令行工具（Cross-Platform Engineering）**
  基于 `.NET 8` 与 `Avalonia UI` 开发面向 Windows、macOS 与 Linux 的跨平台原生客户端及零依赖 CLI 工具，注重异步高并发控制、严格只读安全边界与工业级容错能力。
- **本地优先移动端应用（Local-First Android Applications）**
  基于 `Kotlin`、`Jetpack Compose`、`Room` 及端侧 AI 框架构建原生 Android 应用，强调离线可用性、端侧数据安全与私有云协议集成。

---

## 开源项目总览

| 项目 | 领域 | 最新版本 | 开源协议 | 核心技术栈 |
| :--- | :--- | :---: | :---: | :--- |
| [**ScanBMC**](https://github.com/ion-lgb/scanbmc) | 带外发现与安全巡检 | `v3.0.1` | `MIT` | `C#` · `.NET 8` · `Avalonia UI` · `CLI` |
| [**bmc-monitor**](https://github.com/ion-lgb/bmc-monitor) | 带外监控与可观测性 | — | `MIT` | `Python` · `Flask` · `Prometheus` · `Grafana` · `Docker` |
| [**LuSound（琉声）**](https://github.com/ion-lgb/lusound) | 本地与私有云音频客户端 | `v0.11.0` | `GPL-3.0` | `Kotlin` · `Jetpack Compose` · `Media3` · `Room` |
| [**报销管理（baoxiaoguanli）**](https://github.com/ion-lgb/baoxiaoguanli) | 端侧离线费用与报销管理 | `v1.2.0` | `AGPL-3.0` | `Kotlin` · `Jetpack Compose` · `Room 3` · `ML Kit` |

---

## 重点项目说明

### 一、服务器基础设施与带外运维

#### [ScanBMC](https://github.com/ion-lgb/scanbmc) · [官方下载页](https://ion-lgb.github.io/scanbmc/)

跨平台（Windows / macOS / Linux，`x64` 与 `arm64`）局域网服务器 BMC 发现与安全巡检工具，提供原生桌面界面与零依赖命令行版本（`scanbmc-cli`）。

- **真实管理协议校验**：遵循严格只读原则（不发送凭据、不尝试认证），通过 UDP/623 IPMI RMCP（`Get Channel Auth Cap` 及免认证 `Get Device ID`）、ASF Presence Ping、`/redfish/v1/` 服务根探测与 HTTP/HTTPS 正文解压指纹（兼容截断 `chunked` 与 `gzip`/`deflate` 响应）确认目标，杜绝端口启发式误报。
- **多厂商精准识别**：支持 Dell iDRAC、HPE iLO、Supermicro / ATEN、AMI MegaRAC、华为 iBMC、联想 XClarity / IBM IMM、Cisco IMC、Fujitsu iRMC、浪潮、H3C HDM、ASRock Rack、Gigabyte、Tyan 与 OpenBMC 等主流固件。
- **运维安全基线巡检**：自动检出 IPMI 匿名登录与空用户名弱配置，提取并核验 HTTPS 对端 X.509 证书有效期（支持现代与老旧 TLS 两阶段协商），支持跨平台 ARP 邻居快速扫描及防公式注入的 CSV / JSON 报告导出。

#### [bmc-monitor](https://github.com/ion-lgb/bmc-monitor)

基于 `Prometheus`、`Grafana` 与 `ipmi_exporter` 构建的服务器 BMC / IPMI 带外监控开箱部署方案，无需在被监控主机操作系统内部署代理。

- **零重启 Web 化主机管理**：内置 Flask 管理控制台（`bmc-manager`），支持每台主机独立配置凭据与 IPMI 驱动参数；通过原子文件替换、`ipmi_exporter` 热加载接口及 Prometheus `file_sd` 动态发现机制，实现零手改 YAML、零重启增删主机，并在保存时即时执行真实采集测试。
- **多维度机房可观测性**：严格区分「在线 / 部分异常 / 失联 / 未知」四类运行状态；提供机房总览看板（总功耗、逐样本积分耗电量与电费估算、碳排放、PSU 效率、进风温度与 ΔT、GPU 概览）与单机传感器下钻视图，并可与 VMware ESXi（Telegraf + SNMP）虚拟化层监控互补。

---

### 二、本地优先移动应用

#### [LuSound（琉声）](https://github.com/ion-lgb/lusound)

面向 Android（API 26+）的本地与私有云聚合音乐播放器。

- **多源媒体库融合**：统一管理设备本地音频（支持 SAF 授权目录与内存中按需解密的 NCM 流式读取，不生成明文副本）及自建 Navidrome / Subsonic、Jellyfin 与实验性 Plex 资料库，支持本地与在线曲目混合播放队列及后台周期同步。
- **歌词、安全与交互架构**：支持内嵌标签（FLAC / ID3 `USLT` / MP4 `©lyr`）、同目录 `.lrc` 与在线源（LRCLIB / MusicBrainz）多级歌词封面匹配；服务端凭据采用 Android Keystore 与 AES-GCM 加密存储；界面支持随系统版本自适应降级的实时模糊与液态玻璃材质。

#### [报销管理（baoxiaoguanli）](https://github.com/ion-lgb/baoxiaoguanli)

本地优先的 Android 个人出差费用与报销管理应用（API 26+），全程无第三方统计 SDK 与外部后端依赖。

- **端侧离线 OCR 与凭证管理**：集成离线 ML Kit 中文识别能力，支持对拍照、相册图片及 PDF 凭证（含数电电子发票）自动提取金额、开票日期与项目名称；费用按整型「分」精度存储，内置分类占比分析与行程维度汇总。
- **标准化导出与数据安全**：支持一键生成含费用明细与凭证附页的 PDF 报销单（iText 7）及 Excel + 凭证归档 ZIP（Apache POI）；内置生物识别应用锁（`BiometricPrompt`）及手动 / 每日自动 WebDAV 备份与恢复机制。

---

## 技术栈

| 类别 | 技术与工具 |
| :--- | :--- |
| **编程语言** | ![C#](https://img.shields.io/badge/C%23-1E293B?style=flat-square&logo=csharp&logoColor=white) ![Kotlin](https://img.shields.io/badge/Kotlin-1E293B?style=flat-square&logo=kotlin&logoColor=white) ![Python](https://img.shields.io/badge/Python-1E293B?style=flat-square&logo=python&logoColor=white) ![Shell](https://img.shields.io/badge/Shell-1E293B?style=flat-square&logo=gnubash&logoColor=white) |
| **框架与库** | ![.NET 8](https://img.shields.io/badge/.NET%208-334155?style=flat-square&logo=dotnet&logoColor=white) ![Avalonia UI](https://img.shields.io/badge/Avalonia%20UI-334155?style=flat-square) ![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-334155?style=flat-square&logo=jetpackcompose&logoColor=white) ![Android Media3](https://img.shields.io/badge/Android%20Media3-334155?style=flat-square&logo=android&logoColor=white) ![Room](https://img.shields.io/badge/Room-334155?style=flat-square&logo=sqlite&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-334155?style=flat-square&logo=flask&logoColor=white) |
| **基础设施与监控** | ![Linux](https://img.shields.io/badge/Linux-0F172A?style=flat-square&logo=linux&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-0F172A?style=flat-square&logo=docker&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-0F172A?style=flat-square&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-0F172A?style=flat-square&logo=grafana&logoColor=white) ![IPMI / Redfish](https://img.shields.io/badge/IPMI%202.0%20%2F%20Redfish-0F172A?style=flat-square) |

---

<div align="center">

**个人站点**：[www.jxe.cc](https://www.jxe.cc) · **GitHub**：[@ion-lgb](https://github.com/ion-lgb) · **X**：[@lgb_ion](https://x.com/lgb_ion)

</div>
