# GRISM Manager 套件版本資訊

GRISM Manager 的 NetFlow、Syslog 與過濾清單配送套件各自編號,可以單獨更新。GRISM Manager 安裝檔已附帶當時的版本,只有要單獨更新套件時才需要另外下載。管理平台本身見[GRISM Manager 版本資訊](release-manager.md)。

## NetFlow 流量分析 1.18.3
\- 項目變更 \-
- 可使用 GRISM Manager 完整版內附的 ClickHouse 安裝,不需要網路
- 主機無法下載 ClickHouse 時,會說明原因與處理方式

\- 安裝與更新 \-
- 檔案:`grism-manager-plugin-netflow-1.18.3.gmp`
- 網頁:設定 › 套件 › 上傳套件檔(.gmp),再按「安裝」或「更新」;原有的資料與設定會保留。

\- 注意事項 \-
- 需要 GRISM Manager 0.39.1 以上;0.39.2 的安裝檔已附帶這個版本。
- 主機沒有 ClickHouse 時會自動安裝:使用 GRISM Manager 完整版內附的,否則從 packages.clickhouse.com 下載。CPU 需要支援 AVX2;虛擬機請把 CPU 類型設為 host 或 x86-64-v3。
- IP 國別與 ASN 資料來自 DB-IP Lite(https://db-ip.com)。

## Syslog 分析 1.14.4
\- 項目變更 \-
- 可使用 GRISM Manager 完整版內附的 ClickHouse 安裝,不需要網路
- 主機無法下載 ClickHouse 時,會說明原因與處理方式

\- 安裝與更新 \-
- 檔案:`grism-manager-plugin-syslog-1.14.4.gmp`
- 網頁:設定 › 套件 › 上傳套件檔(.gmp),再按「安裝」或「更新」;原有的資料與設定會保留。

\- 注意事項 \-
- 需要 GRISM Manager 0.39.1 以上;0.39.2 的安裝檔已附帶這個版本。
- 主機沒有 ClickHouse 時會自動安裝:使用 GRISM Manager 完整版內附的,否則從 packages.clickhouse.com 下載。CPU 需要支援 AVX2;虛擬機請把 CPU 類型設為 host 或 x86-64-v3。

## NetFlow 流量分析 1.18.2
\- 新增功能 \-
- 首次單獨釋出:接收節點的 NetFlow v5 / v9 / IPFIX,依節點、主機、對話、服務、國別與外部網路(ISP)呈現流量
- 紀錄搜尋:用位址、埠、應用程式等條件組合查詢
- 行為偵測:掃描、異常連線等事件,各項偵測可分別開關
- 情資比對:標出連往 PacketX Feed 威脅名單的連線(需要 API 金鑰)
- 資產盤點:自動判斷主機類型並說明依據,可手動更正與匯出
- 判讀資料匯出,可下載供離線分析

\- 安裝與更新 \-
- 檔案:`grism-manager-plugin-netflow-1.18.2.gmp`
- 網頁:設定 › 套件 › 上傳套件檔(.gmp),再按「安裝」或「更新」;原有的資料與設定會保留。

\- 注意事項 \-
- 需要 GRISM Manager 0.39.1 以上;0.39.1 的安裝檔已附帶這個版本。
- 會在主機上安裝 ClickHouse:主機需要能連到 packages.clickhouse.com,且 CPU 支援 AVX2;虛擬機請把 CPU 類型設為 host 或 x86-64-v3。
- IP 國別與 ASN 資料來自 DB-IP Lite(https://db-ip.com)。

## Syslog 分析 1.14.3
\- 新增功能 \-
- 首次單獨釋出:接收節點的 syslog,分析 TLS、DNS 與封包命中紀錄,並可搜尋
- 由 JA4 指紋辨識瀏覽器與程式
- 加密盤點:TLS 版本、加密套件、憑證、SSH 與 IPsec,依業務系統整理,可匯出 CycloneDX 與 CSV
- AI 服務使用統計:哪些主機使用哪些 AI 服務

\- 安裝與更新 \-
- 檔案:`grism-manager-plugin-syslog-1.14.3.gmp`
- 網頁:設定 › 套件 › 上傳套件檔(.gmp),再按「安裝」或「更新」;原有的資料與設定會保留。

\- 注意事項 \-
- 需要 GRISM Manager 0.39.1 以上;0.39.1 的安裝檔已附帶這個版本。
- 會在主機上安裝 ClickHouse:主機需要能連到 packages.clickhouse.com,且 CPU 支援 AVX2;虛擬機請把 CPU 類型設為 host 或 x86-64-v3。

## 過濾清單配送 1.3.2
\- 新增功能 \-
- 首次單獨釋出:上傳黑名單、白名單等過濾清單,檢查內容與節點能否即時載入
- 配送到選定節點,並追蹤到引擎載入完成

\- 安裝與更新 \-
- 檔案:`grism-manager-plugin-filterlist-1.3.2.gmp`
- 網頁:設定 › 套件 › 上傳套件檔(.gmp),再按「安裝」或「更新」;原有的資料與設定會保留。

\- 注意事項 \-
- 需要 GRISM Manager 0.39.1 以上;0.39.1 的安裝檔已附帶這個版本。
