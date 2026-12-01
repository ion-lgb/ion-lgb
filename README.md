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

| 项目 | 方向 | 核心能力与特点 | 技术栈 |
| :--- | :--- | :--- | :--- |
| [**bmc-monitor**](https://github.com/ion-lgb/bmc-monitor) | 运维监控 | 服务器 BMC/IPMI 带外监控开箱方案：Web 页面零手改 YAML、零重启增删主机；区分在线、部分异常、失联与未知状态，内置机房总览（功耗、电费、PSU 效率、进风温度、GPU）与单机下钻看板 | `Python` `Prometheus` `Grafana` |
| [**scanbmc**](https://github.com/ion-lgb/scanbmc) | 运维审计 | Windows 原生局域网 BMC 只读发现工具：通过 UDP/623 IPMI、ASF Presence Ping 与 `/redfish/v1/` 真实协议校验而非猜端口，精准识别 Dell iDRAC、HPE iLO、Supermicro、华为 iBMC、浪潮、新华三 HDM 等十余家厂商，兼容截断 chunked/gzip 响应 | `C#` `.NET 8` `WPF` |
| [**TerminalPro**](https://github.com/ion-lgb/TerminalPro) | 运维客户端 | macOS 原生专业 SSH 客户端与运维工作台（筹备中） | `macOS` `SSH` |
| [**lusound**（琉声）](https://github.com/ion-lgb/lusound) | 移动应用 | Android 本地与私有云音乐播放器：聚合本地音频与自建 Navidrome/Subsonic、Jellyfin（及实验性 Plex）资料库，支持混合播放队列、歌词与液态玻璃界面 | `Kotlin` `Android` |
| [**baoxiaoguanli**](https://github.com/ion-lgb/baoxiaoguanli) | 移动应用 | 本地优先的 Android 出差费用与报销管理：支持端侧离线 ML Kit 中文及数电发票 OCR、分类统计、PDF 报销单、Excel+凭证打包导出、生物识别应用锁与每日 WebDAV 自动备份 | `Kotlin` `Compose` `Room` |
| [**WordPress-Article-Generator**](https://github.com/ion-lgb/WordPress-Article-Generator) | 自动化 | 面向千篇级内容生产的文章生成与发布管线：对接 OpenAI API 与 WordPress REST API，内置并发处理、速率限制与断点续传持久化 | `Python` `REST API` |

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
