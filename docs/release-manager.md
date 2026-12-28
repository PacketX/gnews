# GRISM Manager 版本資訊

GRISM Manager 是安裝在 Linux 主機上的管理平台,在一個網頁上管理多台 GRISM 與 GRISM-A 設備。設備韌體的版本資訊:[GRISM ARM64 系列](release-dpdk.md)、[GRISM MIPS64 系列](release-mips.md)、[GRISM-A 系列](release-grism-a.md)。NetFlow、Syslog 等套件也可以單獨更新,見[GRISM Manager 套件版本資訊](release-manager-plugins.md)。

## GRISM-Manager-0.39.2
\- 新增功能 \-
- 新增完整版安裝檔,內含 NetFlow 與 Syslog 套件使用的 ClickHouse 資料庫;安裝這兩個套件時才會裝到主機上,不需要網路

\- 項目變更 \-
- 主機無法下載 ClickHouse 時,「套件」頁會說明原因與處理方式

\- 安裝與更新 \-

| 用途 | 檔案 | 方式 |
|---|---|---|
| 全新安裝 | `grism-manager-0.39.2-full.tgz` | 複製到主機,解開後以 root 執行 grism-manager/deploy/install.sh |
| 更新 | `grism-manager-0.39.2.tgz` | 網頁:設定 › 韌體 › 本機;或在主機上重新執行 install.sh |

\- 注意事項 \-
- 主機需求:Ubuntu 24.04 或 26.04 LTS,x86_64。完整步驟見安裝檔旁的 INSTALL.md。
- NetFlow 與 Syslog 套件需要支援 AVX2 的 CPU;虛擬機請把 CPU 類型設為 host 或 x86-64-v3。
- 原本用一般版安裝、主機又無法上網時,可在韌體頁上傳完整版,之後就能安裝這兩個套件。主機已有 ClickHouse 時不需要完整版。
- 節點韌體需為 6.6.261029.1(MIPS64)、7.6.261028.1(ARM64)、6.1(GRISM-A)以上。
- 安裝與更新不影響節點的流量。
- 套件內的 IP 國別與 ASN 資料來自 DB-IP Lite(https://db-ip.com),可在設定頁上傳其他版本。

## GRISM-Manager-0.39.1
\- 新增功能 \-
- GRISM Manager 首次釋出:在一個網頁上管理多台 GRISM(ARM64、MIPS64)與 GRISM-A 設備
- 節點狀態、流量、告警與事件集中檢視,並可直接開啟各節點的 GRISM Studio 操作
- 節點韌體更新、設定備份與還原、API 權杖自動管理
- NetFlow 套件:流量分析與紀錄搜尋、行為偵測、情資比對、資產盤點
- Syslog 套件:TLS、DNS 與封包命中紀錄分析、加密盤點(可匯出 CycloneDX)、AI 服務使用統計
- 過濾清單配送套件:把黑名單等清單配送到各節點
- PacketX Feed 整合:應用程式名稱與威脅名單(需要 API 金鑰)
- 主動查詢:讀取憑證、TLS、SSH、SNMP 等資訊協助判斷資產類型(預設關閉)
- AI 工具存取(MCP):查詢資料,並可提出變更由人核准(預設關閉)
- 帳號分級、TACACS+ / RADIUS 登入、管理存取清單、稽核紀錄、通知管理
- 主機狀態與網路設定、檔案管理、節點儲存空間、主機內 GRISM 卡的管理

\- 安裝與更新 \-

| 用途 | 檔案 | 方式 |
|---|---|---|
| 全新安裝 | `grism-manager-0.39.1.tgz` | 複製到主機,解開後以 root 執行 grism-manager/deploy/install.sh |
| 更新 | `grism-manager-0.39.1.tgz` | 網頁:設定 › 韌體 › 本機;或在主機上重新執行 install.sh |

\- 注意事項 \-
- 主機需求:Ubuntu 24.04 或 26.04 LTS,x86_64。完整步驟見安裝檔旁的 INSTALL.md。
- NetFlow 與 Syslog 套件需要主機能連到 packages.clickhouse.com,且 CPU 支援 AVX2;虛擬機請把 CPU 類型設為 host 或 x86-64-v3。
- 節點韌體需為 6.6.261029.1(MIPS64)、7.6.261028.1(ARM64)、6.1(GRISM-A)以上。
- 安裝與更新不影響節點的流量。
- 套件內的 IP 國別與 ASN 資料來自 DB-IP Lite(https://db-ip.com),可在設定頁上傳其他版本。
