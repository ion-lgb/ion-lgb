<div align="center">

# ion

**草根站长 · IDC 商家 · FEA · @ TASERVER**

长期从事服务器基础设施与带外运维工作，业余基于实际使用需求开发本地优先的客户端与自动化工具。相比大而全的云端方案，更倾向于协议可靠、开箱即用、不依赖复杂外部条件的轻量工程实现。

[![Blog](https://img.shields.io/badge/Blog-jxe.cc-111827?style=flat-square&logo=rss&logoColor=white)](https://www.jxe.cc)
[![X](https://img.shields.io/badge/X-@lgb__ion-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/lgb_ion)
[![Location](https://img.shields.io/badge/Location-Guangzhou%2C%20China-0ea5e9?style=flat-square)](https://github.com/ion-lgb)

</div>

---

### 工作与折腾方向

- **机房基础设施与带外运维**：围绕多厂商服务器硬件管理协议（IPMI 2.0、RMCP、Redfish、DCMI）搭建自用工具链，覆盖局域网资产发现、厂商识别以及机房带外监控巡检。
- **本地优先客户端**：写自己日常用得上的原生桌面与移动应用，涵盖私有云音乐播放、离线发票 OCR 与出差报销管理、以及运维终端工作台。
- **站点与内容自动化**：结合站点运营需求编写 Python 自动化发布流水线，处理高并发调用、速率控制与断点恢复。

---

### 公开项目

#### 基础设施与运维工具

- **[bmc-monitor](https://github.com/ion-lgb/bmc-monitor)** — 服务器 BMC / IPMI 带外监控开箱方案  
  基于 `Prometheus`、`Grafana` 与 `ipmi_exporter` 构建，配套 Web 管理页面实现零手改 YAML、零重启增删主机；状态严格区分「在线 / 部分异常 / 失联 / 未知」，提供机房总览（功耗、电费估算、PSU 效率、进风温度、GPU）与单机传感器下钻看板。

- **[scanbmc](https://github.com/ion-lgb/scanbmc)** — Windows 原生局域网 BMC 发现与审计工具  
  使用 `C# (.NET 8 + WPF)` 编写的纯只读扫描器。通过 UDP/623 IPMI、ASF Presence Ping 与 `/redfish/v1/` 真实协议校验区分设备而非猜端口；支持识别 Dell iDRAC、HPE iLO、Supermicro、华为 iBMC、浪潮、新华三 HDM 等十余种厂商设备，并兼容嵌入式 BMC 常见的截断 `chunked/gzip` HTTP 响应。

- **[TerminalPro](https://github.com/ion-lgb/TerminalPro)** — macOS 原生专业 SSH 客户端 / 运维工作台 *(筹备中)*

#### 原生客户端与自动化

- **[lusound](https://github.com/ion-lgb/lusound)（琉声 LuSound）** — Android 本地与私有云音乐播放器  
  基于 `Kotlin` 构建，将设备本地音频与自建 `Navidrome / Subsonic`、`Jellyfin`（及实验性 `Plex`）音乐库汇集到同一资料库，支持混合队列、歌词与液态玻璃视觉界面。

- **[baoxiaoguanli](https://github.com/ion-lgb/baoxiaoguanli)（报销管理）** — 本地优先的 Android 出差费用与报销应用  
  基于 `Kotlin`、`Jetpack Compose` 与 `Room` 构建：集成端侧离线 ML Kit 中文 OCR 自动识别常规票据与数电电子发票，支持生成 PDF 报销单、导出 Excel + 凭证压缩包、生物识别应用锁，以及手动与每日自动 `WebDAV` 备份恢复。

- **[WordPress-Article-Generator](https://github.com/ion-lgb/WordPress-Article-Generator)** — 自动化文章生成与发布系统  
  面向千篇级内容生产的 `Python` 管线，接入 OpenAI API 与 WordPress REST API，内置并发调度、速率限制（Rate Limiting）与断点续传（Checkpoint / Resume）状态持久化。

---

### 常用技术栈

**语言与框架**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)

**运维与基础设施**

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
