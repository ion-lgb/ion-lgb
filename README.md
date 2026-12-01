# ion

草根站长 / IDC 商家 / FEA @ **TASERVER** · Guangzhou, China

长期从事服务器基础设施与带外运维工作，业余基于实际使用需求开发本地优先的客户端与自动化工具。相比大而全的云端方案，更倾向于协议可靠、开箱即用、不依赖复杂外部条件的轻量工程实现。

[Blog: jxe.cc](https://www.jxe.cc) · [X: @lgb_ion](https://x.com/lgb_ion) · [GitHub: @ion-lgb](https://github.com/ion-lgb)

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

| 领域 | 技术与工具 |
| :--- | :--- |
| 带外管理与监控 | `IPMI / RMCP` · `Redfish` · `Prometheus` · `Grafana` · `ipmi_exporter` · `Linux` |
| 桌面与移动客户端 | `Kotlin` · `Jetpack Compose` · `Room` · `C# (.NET 8 / WPF)` · `macOS` |
| 脚本与服务 | `Python` · `REST API` · `Docker` · `WebDAV` |
