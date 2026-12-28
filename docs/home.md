# GRISM 版本資訊

GRISM 韌體分成三個系列,各自發行、各自編號。依機型看對應的版本資訊:

| 系列 | 版本 | 機型 | 最新版本 | 版本資訊 |
|---|---|---|---|---|
| GRISM ARM64 | 7.x | Q16、F3T1G4、T4G12、H1、HL1、H2 | 7.6.261223.1 | [GRISM ARM64 系列版本資訊](release-dpdk.md) |
| GRISM MIPS64 | 6.x | G8S、G8、T12S、T20、F2T12、F4T4 及其 MEC 機型 | 6.6.261223.1 | [GRISM MIPS64 系列版本資訊](release-mips.md) |
| GRISM-A | 6.1 | 白牌交換器(PicOS):AF6T48、AH6T48 等 x86 機型、AT4G24、AT4G48 | 6.1.261223.3 | [GRISM-A 系列版本資訊](release-grism-a.md) |
| GRISM Manager | 0.x | 管理平台,安裝在 Ubuntu 24.04 / 26.04 主機(x86_64) | 0.39.2 | [GRISM Manager 版本資訊](release-manager.md) |
| GRISM Manager 套件 | 各自編號 | 安裝在 GRISM Manager 上 | NetFlow 流量分析 1.18.3、Syslog 分析 1.14.4、過濾清單配送 1.3.2 | [GRISM Manager 套件版本資訊](release-manager-plugins.md) |

ARM64 與 MIPS64 兩個系列的功能大致相同,同一天釋出的版本內容也相同,只有各自硬體相關的項目不同。版本號是 `<系列>.<年月日>.<當天第幾次建置>`;`etc/version` 與網頁的 get_version 顯示機器目前安裝的版本。

GRISM Manager 是管理多台 GRISM 與 GRISM-A 設備的軟體,安裝在一般主機上,和設備韌體分開編號與釋出。
