# GRISM Manager 版本資訊

GRISM Manager 是安裝在 Linux 主機上的管理平台,在一個網頁上管理多台 GRISM 與 GRISM-A 設備。設備韌體的版本資訊:[GRISM ARM64 系列](release-dpdk.md)、[GRISM MIPS64 系列](release-mips.md)、[GRISM-A 系列](release-grism-a.md)。

## GRISM-Manager-0.46.1
\- 新增功能 \-
- 節點頁可同時開啟最多四台設備的 Studio,以分頁切換或並排顯示
- Bypass 切換:定時偵測 GRISM 是否有回應,中斷時將指定的 GRISM-A 切換到選定的設定檔(「設定 › 功能與授權」啟用)
- NetFlow 新增「外對內」:列出外部位址連進來的服務,並推測來源是瀏覽器、程式或掃描工具
- NetFlow 新增偵測項目:外部反覆短連線
- Syslog 分析可查看連進來的 TLS 指紋,並辨識更多掃描工具與程式

\- 項目變更 \-
- 過濾清單配送啟用後,頁面移到「設定」裡
- 節點自帶的 Studio 需要新版韌體,才能使用交換器搭配 GRISM-A 等新功能

\- 安裝與更新 \-

| 用途 | 檔案 | 方式 |
|---|---|---|
| 全新安裝 | `grism-manager-0.46.1-full.tgz` | 複製到主機,解開後以 root 執行 grism-manager/deploy/install.sh |
| 更新 | `grism-manager-0.46.1.tgz` | 網頁:設定 › 韌體 › 本機;或在主機上重新執行 install.sh |

\- 注意事項 \-
- 主機需求:Ubuntu 24.04 或 26.04 LTS,x86_64。完整步驟見安裝檔旁的 INSTALL.md。
- NetFlow 與 Syslog 需要支援 AVX2 的 CPU;虛擬機請把 CPU 類型設為 host 或 x86-64-v3。
- 原本用一般版安裝、主機又無法上網時,可在韌體頁上傳完整版,之後就能啟用這兩項功能。主機已有 ClickHouse 時不需要完整版。
- 節點韌體需為 6.6.261029.1(MIPS64)、7.6.261028.1(ARM64)、6.1(GRISM-A)以上。Bypass 切換所偵測的 ARM64 設備需為 7.6.261217.1 以上。
- 從舊版更新後,原本的授權、試用天數與啟用狀態都不變。
- NetFlow 與 Syslog 的授權:第一次啟用後各可試用 30 天。把「設定 › 功能與授權」上的主機碼提供給 PacketX,收到授權檔後在同一頁輸入,不需要網路。沒有授權時只停止收集新資料,已存的仍可查詢。
- 安裝與更新不影響節點的流量。
- 內附的 IP 國別與 ASN 資料來自 DB-IP Lite(https://db-ip.com),可在設定頁上傳其他版本。

## GRISM-Manager-0.41.0
\- 新增功能 \-
- NetFlow、Syslog 與過濾清單改為內建:在「設定 › 功能與授權」按「啟用」即可使用,不必再安裝套件
- 更新 GRISM Manager 時,使用中的功能會一起更新,資料與設定都保留
- 威脅名單可設定不計算的對象:應用程式、位址、網段或網域(「設定 › 一般 › PacketX Feed」),預設排除 Squarespace

\- 項目變更 \-
- 加密盤點的 IPsec 通道:只列出傳過資料的通道;只來詢問、沒有建立通道的來源,每台伺服器合併成一列
- 不再單獨釋出套件檔

\- 安裝與更新 \-

| 用途 | 檔案 | 方式 |
|---|---|---|
| 全新安裝 | `grism-manager-0.41.0-full.tgz` | 複製到主機,解開後以 root 執行 grism-manager/deploy/install.sh |
| 更新 | `grism-manager-0.41.0.tgz` | 網頁:設定 › 韌體 › 本機;或在主機上重新執行 install.sh |

\- 注意事項 \-
- 主機需求:Ubuntu 24.04 或 26.04 LTS,x86_64。完整步驟見安裝檔旁的 INSTALL.md。
- NetFlow 與 Syslog 需要支援 AVX2 的 CPU;虛擬機請把 CPU 類型設為 host 或 x86-64-v3。
- 原本用一般版安裝、主機又無法上網時,可在韌體頁上傳完整版,之後就能啟用這兩項功能。主機已有 ClickHouse 時不需要完整版。
- 節點韌體需為 6.6.261029.1(MIPS64)、7.6.261028.1(ARM64)、6.1(GRISM-A)以上。
- 從 0.40.0 更新後,原本的授權、試用天數與啟用狀態都不變。
- NetFlow 與 Syslog 的授權:第一次啟用後各可試用 30 天。把「設定 › 功能與授權」上的主機碼提供給 PacketX,收到授權檔後在同一頁輸入,不需要網路。沒有授權時只停止收集新資料,已存的仍可查詢。
- 安裝與更新不影響節點的流量。
- 內附的 IP 國別與 ASN 資料來自 DB-IP Lite(https://db-ip.com),可在設定頁上傳其他版本。

## GRISM-Manager-0.40.0
\- 新增功能 \-
- GRISM Manager 首次釋出:在一個網頁上管理多台 GRISM(ARM64、MIPS64)與 GRISM-A 設備
- 節點狀態、流量、告警與事件集中檢視,並可直接開啟各節點的 GRISM Studio 操作
- 節點韌體更新、設定備份與還原、API 權杖自動管理
- NetFlow 套件(需要授權,可試用 30 天):流量分析與紀錄搜尋、行為偵測、情資比對、資產盤點
- Syslog 套件(需要授權,可試用 30 天):TLS、DNS 與封包命中紀錄分析、加密盤點(可匯出 CycloneDX)、AI 服務使用統計
- 過濾清單配送套件(免費):把黑名單等清單配送到各節點
- PacketX Feed 整合:應用程式名稱與威脅名單(需要 API 金鑰)
- 主動查詢:讀取憑證、TLS、SSH、SNMP 等資訊協助判斷資產類型(預設關閉)
- AI 工具存取(MCP):查詢資料,並可提出變更由人核准(預設關閉)
- 帳號分級、TACACS+ / RADIUS 登入、管理存取清單、稽核紀錄、通知管理
- 主機狀態與網路設定、檔案管理、節點儲存空間、主機內 GRISM 卡的管理

\- 注意事項 \-
- 主機需求:Ubuntu 24.04 或 26.04 LTS,x86_64。完整步驟見安裝檔旁的 INSTALL.md。
- NetFlow 與 Syslog 套件需要支援 AVX2 的 CPU;虛擬機請把 CPU 類型設為 host 或 x86-64-v3。
- 原本用一般版安裝、主機又無法上網時,可在韌體頁上傳完整版,之後就能安裝這兩個套件。主機已有 ClickHouse 時不需要完整版。
- 節點韌體需為 6.6.261029.1(MIPS64)、7.6.261028.1(ARM64)、6.1(GRISM-A)以上。
- NetFlow 與 Syslog 套件的授權:把「設定 › 套件」上的主機碼提供給 PacketX,收到授權檔後在同一頁輸入,不需要網路。沒有授權時只停止收集新資料,已存的仍可查詢。
- 安裝與更新不影響節點的流量。
- 套件內的 IP 國別與 ASN 資料來自 DB-IP Lite(https://db-ip.com),可在設定頁上傳其他版本。
