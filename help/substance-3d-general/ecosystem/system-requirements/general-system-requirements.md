---
helpx_url: 'https://helpx.adobe.com/tw/substance-3d-general/ecosystem/general-system-requirements.html'
breadcrumb-title: ''
description: 請檢查 Substance 3D 應用程式的系統需求，確保您的硬體符合最低、建議或最佳規格。
helpx_creative_field: ''
helpx_description: General Knowledge > Ecosystem > General system requirements
helpx_experience_level: ''
helpx_learn_topic: ''
helpx_tags: ''
title: 一般系統需求
user-guide-description: ''
user-guide-title: ''
source-git-commit: 68553c827f1a1186ef0dd9343a754405892ece22
workflow-type: tm+mt
source-wordcount: '590'
ht-degree: 2%
---

# 一般系統需求

## 硬體需求

+++Windows

|  | 最低 | 推薦 | 最佳 |
| --- | --- | --- | --- |
| **作業系統** | Windows 11 64 位元版本 23H2 | Windows 11 64 位元版本 24H1 | Windows 11 64 位元版本 24H2 |
| **CPU** | Intel Core i5 AMD Ryzen 5 | Intel Core i7 AMD Ryzen 7 | Intel Core i9 AMD Ryzen 9 |
| **GPU** | NVIDIA GeForce RTX 2060 Super<br>NVIDIA Quadro RTX 4000<br>AMD Radeon RX 5700 XT<br>AMD Radeon Pro W5700 | NVIDIA GeForce RTX 3080<br>、NVIDIA Quadro RTX A4000<br>、AMD Radeon RX 6800 XT<br>、AMD Radeon Pro W7700 | NVIDIA GeForce RTX 4090<br>、NVIDIA Quadro RTX 5000、Ada 世代、<br>AMD Radeon RX 7900、XTX<br>AMD Radeon Pro W7800 |
| **VRAM** | 8 GB | 16 GB | 24 GB |
| **RAM** | 16 GB | 32 GB | 64 GB |
| **儲存** | SSD 擁有 30 GB 可用空間 | SSD 配備 50 GB 可用空間 | SSD 配備 70 GB 可用空間 |

+++

+++macOS

|  | 最低 | 推薦 | 最佳 |
| --- | --- | --- | --- |
| **作業系統** | macOS 15 Sequoia | macOS 27 Golden Gate | macOS 27 Golden Gate |
| **CPU** | Apple M1 | Apple M2 Pro | Apple M4 Pro |
| **GPU** | Apple M1 | Apple M2 Pro | Apple M4 Pro |
| **RAM** | 16 GB | 32 GB | 64 GB |
| **儲存** | SSD 擁有 30 GB 可用空間 | SSD 配備 50 GB 可用空間 | SSD 配備 70 GB 可用空間 |

>[!WARNING]
>
> 針對以 [VFX 參考平台](https://vfxplatform.com/) 為目標打造的管線，Substance 3D 應用程式仍可安裝於 macOS 14 Sonoma 上。 然而，Substance 應用程式不再在低於最低系統需求的作業系統版本上進行測試，因此穩定性無法保證。 建議更新至較新的作業系統版本。

+++

+++Linux

|  | 最低 | 推薦 | 最佳 |
| --- | --- | --- | --- |
| **作業系統** | **Enterprise ETLA**<br> RHEL 8.6 或更新<br>版本 RHEL 9.2 或更新&#x200B;<br><br>**版本 Steam**<br> Ubuntu 22.04.1 LTS | **Enterprise ETLA**<br>、RHEL 8.6 或更新<br>版本、RHEL 9.4 或更新&#x200B;<br><br>**版本、Steam**<br> Ubuntu 22.04.1 LTS 或更新版本 | **Enterprise ETLA**<br>、RHEL 8.6 或更新<br>版本、RHEL 9.4 或更新&#x200B;<br><br>**版本、Steam**<br> Ubuntu 22.04.1 LTS 或更新版本 |

**Red Hat Enterprise Linux （RHEL） 9.x**：我們應用程式所需的 xcb-util-cursor 套件已於 2024 年 5 月 10 日從 EPEL 9 儲存庫中移除。 自此日起，該套件由預設的 RHEL 9 儲存庫支援，與 RHEL 9.4 版本同步發布。 使用 9.4 之前版本 RHEL 的客戶，在 2024 年 5 月 10 日後將無法再從 EPEL 9 儲存庫中取得 xcb-util-cursor 套件。

如需更多關於此套件在預設 RHEL 9 儲存庫中的可用性資訊，請參閱： [Red Hat Enterprise Linux 9 - 套件清單 - AppStream 儲存庫](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html-single/package_manifest/index#AppStream-repository)

關於此變更的更多資訊，請參閱： [Red Hat Bugzilla – Bug 2238273](https://bugzilla.redhat.com/show_bug.cgi?id=2238273) 、 [Red Hat Bugzilla – Bug 2212302](https://bugzilla.redhat.com/show_bug.cgi?id=2212302)

+++

+++VR

| 品牌 | 模型 |
| --- | --- |
| 中繼 | Rift、Rift S、Quest、Quest 2（含連結）、Quest Pro |

+++

欲了解更多細節，請參閱各應用程式的要求：

<table style="table-layout: fixed">
  <tr style="border: 0;">
    <td style="border: 0;" valign="top"><img src="../../assets/appicons/sa_appicon_256.svg" alt="Substance 3D 取樣器圖示" width="64px"/><br><a href="https://experienceleague.adobe.com/zh-hant/docs/substance-3d-sampler/using/getting-started/system-requirements">Substance 3D Sampler</a></td>
    <td style="border: 0;" valign="top"><img src="../../assets/appicons/ds_appicon_256.svg" alt="Substance 3D Designer 圖示" width="64px"/><br><a href="https://experienceleague.adobe.com/zh-hant/docs/substance-3d-designer/using/before-you-start/system-requirements">Substance 3D Designer</a></td>
    <td style="border: 0;" valign="top"><img src="../../assets/appicons/pt_appicon_256.svg" alt="Substance 3D Painter 圖示" width="64px"/><br><a href="https://experienceleague.adobe.com/zh-hant/docs/substance-3d-painter/using/getting-started/system-requirements">Substance 3D Painter</a></td>
    <td style="border: 0;" valign="top"><img src="../../assets/appicons/md_appicon_256.svg" alt="Substance 3D 建模器圖示" width="64px"/><br><a href="https://helpx.adobe.com/substance-3d-modeler/getting-started/system-requirements.html">Substance 3D 建模器</a></td>
    <td style="border: 0;" valign="top"><img src="../../assets/appicons/sg_appicon_256.svg" alt="Substance 3D Stager 圖示" width="64px"/><br><a href="https://helpx.adobe.com/substance-3d-stager/getting-started/system-requirements.html">Substance 3D Stager</a></td>
    <td style="border: 0;" valign="top"></td>
  </tr>
</table>

## 補充說明

### 不支援的設定

* 不支援搭載 eGPU 及使用者自裝 GPU 的 Apple 電腦配置。
* 不支援 Windows 虛擬機器。
* 不支援 Windows Server 作業系統。
