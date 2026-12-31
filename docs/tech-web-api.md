# GRISM Web API:可用的呼叫與使用方式

Grism Studio 做得到的事,都是透過設備上的 Web API 做的;同一組 API 也可以直接拿來寫腳本或接到自己的系統。本文列出目前(韌體 6.6.x / 7.6.x)設備實際提供的全部呼叫,以及怎麼用。

## 基本規則

- **位址**:`https://<設備 IP>`,443 埠,憑證是自簽的(curl 加 `-k`,程式裡關掉憑證驗證或匯入憑證)。
- **只有清單內的路徑存在**。設備前端的 nginx 只放行本文列出的路徑,其餘一律回 404。
- **回應格式**:大多數回應的內容是 JSON,但 `Content-Type` 多半標成 `text/html`,請直接把內容當 JSON 解析,不要依賴標頭。少數回純文字、XML 或檔案,表格中會註明。
- **請求本文**有三種,依呼叫而定:
  - **JSON**:帳號相關與告警相關的呼叫。
  - **表單**(`application/x-www-form-urlencoded`):大多數的設定與送出類呼叫,例如 `data=<XML>`。
  - **multipart**:上傳檔案(韌體、備份、pcap、元件),檔案欄位名稱一律是 `file`。
- **成功與失敗**:成功回 200(內容可能是空字串或 `{}`);參數錯誤回 400 並附一句英文原因;權限不足回 401 `Unauthorized`;**尚未登入**時,需要登入的路徑回 404。

## 登入與工作階段

```bash
# 換成自己的設備位址、帳號與密碼
GRISM=https://DEVICE_IP; ACCOUNT=USERNAME; PASSWORD='PASSWORD'

# 登入:PasswordHash 是密碼的 SHA-256(十六進位小寫)
HASH=$(printf '%s' "$PASSWORD" | sha256sum | cut -d' ' -f1)
curl -k -c cookie.txt -H 'Content-Type: application/json' \
     -d "{\"Username\":\"$ACCOUNT\",\"Password\":\"$PASSWORD\",\"PasswordHash\":\"$HASH\"}" \
     $GRISM/direct_login

# 之後每個請求帶同一個 cookie
curl -k -b cookie.txt $GRISM/grism/task/get_current_user
# {"username":"USERNAME","priv":15}
```

- 登入成功回 `{}`,並設定 `sessionid` 等 cookie;失敗回 400 與原因(例如 `Username or password is invalid`)。
- 本機帳號只比對 `PasswordHash`;啟用 TACACS+ 或 RADIUS 時,設備會拿 `Password` 去問伺服器,所以兩個欄位都要送。
- 工作階段 **30 分鐘沒有請求就過期**,每次請求都會續期。長時間執行的腳本遇到 404 時重新登入即可。
- `POST /logout` 結束工作階段。

**自動化程式不必登入**:在設定 → 登入驗證 → API 權杖建立一個權杖(只顯示一次),之後每個請求帶 `Authorization: Bearer <權杖>` 標頭即可,不需要 cookie、不會過期(除非設了有效天數)。權杖有自己的權限等級(檢視 / 操作 / 設定,**不能是管理**),可限制只接受某些來源位址或網段;系統紀錄與告警事件裡會以 `token:<名稱>` 記下它做的事。權杖無效、過期或來源不在清單內時,請求照樣回 404。

```bash
curl -k -H "Authorization: Bearer gpx_…" $GRISM/grism/task/get_current_user
# {"username": "token:noc-agent", "priv": 5, "auth": "token"}
```

Python 範例(只用標準函式庫):

```python
import json, ssl, hashlib, urllib.request, urllib.parse, http.cookiejar

class Grism:
    def __init__(self, host, user, password):
        ctx = ssl.create_default_context(); ctx.check_hostname = False; ctx.verify_mode = ssl.CERT_NONE
        self.base = f"https://{host}"
        self.http = urllib.request.build_opener(urllib.request.HTTPSHandler(context=ctx),
                                                urllib.request.HTTPCookieProcessor(http.cookiejar.CookieJar()))
        self.post_json("/direct_login", {"Username": user, "Password": password,
                                         "PasswordHash": hashlib.sha256(password.encode()).hexdigest()})

    def _send(self, path, data=None, headers={}):
        return self.http.open(urllib.request.Request(self.base + path, data=data, headers=headers), timeout=60).read()
    def get(self, path, **query):                     # 回傳原始內容
        return self._send(path + ("?" + urllib.parse.urlencode(query) if query else ""))
    def get_json(self, path, **query):                # strict=False:有些字串裡帶控制字元
        return json.loads(self.get(path, **query).decode("utf-8", "replace"), strict=False)
    def post_form(self, path, **fields):
        return self._send(path, urllib.parse.urlencode(fields).encode())
    def post_json(self, path, obj):
        return self._send(path, json.dumps(obj).encode(), {"Content-Type": "application/json"})

g = Grism("DEVICE_IP", "USERNAME", "PASSWORD")
print(g.get_json("/grism/task/get_config")["args"]["model"])
for port in g.get_json("/grism/task/get_statistics_json")["statistics"]:
    print(port["name"], port["linkStatus"], port["inPps"], port["inMbps"], port["inDrops"])
```

## 帳號等級

每個帳號有一個等級,表格中的「等級」欄是呼叫該端點所需的最低等級。

| 等級 | 數值 | 可以做的事 |
|---|---|---|
| 檢視 view | 1 | 讀取所有資訊,不能更改 |
| 操作 operator | 5 | 加上封包路徑的操作:篩選器與鏈結、重播與封包檔、清除計數器與 MEC 表、旁路、確認告警 |
| 設定 config | 10 | 加上設備設定:`submit_config`、時區、SNMP、服務、告警規則、交換器、重開機 |
| 管理 admin | 15 | 加上帳號、登入伺服器與管理 IP、管理存取清單、韌體、備份還原、關機 |

「公開」表示不需要登入。

## 端點一覽

以下未特別註明的 GET 都沒有參數。「僅 MIPS」指 6.6.x 機種,「僅 arm64」指 7.6.x 機種。

### 帳號與工作階段

| 端點 | 方法 | 等級 | 參數 | 說明 |
|---|---|---|---|---|
| `/direct_login` | POST | 公開 | JSON `Username` `Password` `PasswordHash` | 登入 |
| `/logout` | POST | 公開 | — | 登出 |
| `/grism/task/get_current_user` | GET | 檢視 | — | `{"username","priv"}`;未登入時回 404 |
| `/list_user` | GET | 管理 | — | `{"user_list":[[名稱, 角色, 等級], …]}` |
| `/create_user` | POST | 管理 | JSON `Username` `PasswordHash` `Priv`(1/5/10/15) | 新增本機帳號 |
| `/delete_user2` | POST | 管理 | JSON `Username` | 刪除帳號;最後一個管理員不能刪 |
| `/set_user_priv` | POST | 管理 | JSON `Username` `Priv` | 變更等級;最後一個管理員不能降級 |
| `/change_password` | POST | 檢視 | JSON `Username` `OldPasswordHash` `NewPasswordHash` | 變更密碼,需提供舊密碼 |

### 裝置資訊與狀態

| 端點 | 方法 | 等級 | 參數 | 說明 |
|---|---|---|---|---|
| `/grism/task/get_version` | GET | 公開 | — | 純文字:韌體版本與來源 commit,兩行 |
| `/grism/get_machine_id` | GET | 公開 | — | 純文字:機器 ID |
| `/grism/get_sn` | GET | 公開 | — | 純文字:序號 |
| `/grism/task/get_system_status` | GET | 檢視 | — | 時間、`uptime_s`、`loadavg`、`cpu_usage`(第一個是總體,其後各核心)、`mem_usage`、`disk_usage`、溫度、風扇、行程清單 |
| `/grism/task/get_service_versions` | GET | 檢視 | — | 各元件版本:`grism`、`pywww`、nginx、snmpd、sshd… |
| `/grism/task/get_service_status` | GET | 檢視 | — | `service_status`:每個服務的 `state`、`pids`、`ports` |
| `/grism/task/get_status` | GET | 檢視 | — | `{"loading","message","gdp_loading"}`:設定是否正在載入 |
| `/grism/get_log` | GET | 檢視 | — | 純文字:系統記錄 `log.txt`。由 nginx 直接送出檔案,支援 HTTP `Range`(`bytes=-N` 取最後 N 位元組、`bytes=A-` 取 A 之後新增的部分;超出檔案長度回 416 與 `Content-Range: bytes */總長`),經 GRISM Manager 代理亦同 |
| `/grism/task/get_log_files` | GET | 檢視 | — | 列出系統記錄檔(`log.txt` 及輪替出的 `log.txt.1`–`.4`)的名稱、大小、時間;之後是設備每 30 秒寫到自己硬碟上的副本 `kept-log.txt`、`kept-log.txt.1`–`.4`(帶 `"kept": true`,重開機或斷電後仍在) |
| `/grism/task/get_log_file` | GET | 檢視 | `name`(`log.txt`、`log.txt.1`–`.4`、`kept-log.txt`、`kept-log.txt.1`–`.4`) | 純文字:指定的系統記錄檔 |
| `/grism/task/download_logs` | GET | 檢視 | — | 下載全部系統記錄檔(含硬碟上的副本),打包成 `<型號>-log-<日期時間>.zip` |
| `/grism/task/get_debug_status` | GET | 檢視 | — | 封包引擎是否存活、core dump 開關、既有的 core 檔 |

### 設備設定

| 端點 | 方法 | 等級 | 參數 | 說明 |
|---|---|---|---|---|
| `/grism/task/get_config` | GET | 檢視 | — | 整份設定(JSON):`args`、`interfaces`、`storages`、`ifcfgs`、記錄與 heartbeat 等 |
| `/grism/task/get_config_xml` | GET | 檢視 | — | 同一份設定的 `<configSet>` XML 形式 |
| `/grism/task/submit_config` | POST | 設定 | 表單 `data`=`<configSet>` XML | 套用設定變更,只需送要改的部分。`<views>`(登入伺服器)與 `<ifcfgs>`(管理 IP)區段需要管理等級 |
| `/grism/get_time_zone` | GET | 檢視 | — | `{"timezone":[{"Asia/Taipei":1}, …]}`,值為 1 的是目前時區 |
| `/grism/set_time_zone` | POST | 設定 | 表單 `timezone` | 例如 `Asia/Taipei` |
| `/grism/get_snmp_read_community` | GET | 檢視 | — | 純文字 |
| `/grism/set_snmp_read_community` | POST | 設定 | 表單 `read_community`(英數字) | 也記在設備上,韌體更新後自動放回 |
| `/grism/task/get_mib` | GET | 檢視 | — | 下載 MIB 檔 `PACKETX-MIB.txt`(SNMP 可查詢的項目與告警 trap 的定義),供網管系統匯入;GRISM 設備 pywww 1.50.60 / 1.48.67 起提供,GRISM-A agent 0.28.0 起提供(另可用 `name` 指定 PicOS 的 `pica_private_mib.txt`、`pica_private_trap_mib.txt`) |
| `/grism/get_snmp_v3_users` | GET | 設定 | — | JSON:`users[]`(`name`、`access` ro/rw、`level` auth/priv、`auth` SHA/MD5、`priv` AES/DES/空字串、`auth_set`/`priv_set` 是否有密碼,不回傳密碼本身)、`auth_protocols`、`priv_protocols`、`max`、`min_password`、`kept` |
| `/grism/set_snmp_v3_users` | POST | 設定 | JSON `{"users": [{name, access, level, auth, auth_pass, priv, priv_pass}]}`,整份清單取代設備上所有 v3 帳號,`access` 只接受 `ro`(SNMP 寫入功能已關閉,`rw` 回 400);密碼留空表示沿用該帳號目前的密碼(新帳號或改名必填),8–64 字元、不可含空白、引號、反斜線或 `#` | 400 附原因;成功時 SNMP 代理程式重新啟動,設定也記在設備上,韌體更新後自動放回 |
| `/grism/task/set_service_state` | POST | 設定 | 表單 `name` `enable`(1/0)、選填 `restart`(1) | 立即啟動或停止服務:`sshd` `snmpd` `sub-snmpd` `lldpd` `grism_syslogd` `packetx_trap_dispatcher` `telnetd` `pyftpd` `pyhttpd`;`enable=1&restart=1` 時正在執行的服務會先停再啟動(讓它讀到新設定,例如 grism_syslogd 的埠與篩選器 ID),沒在執行就直接啟動 |
| `/grism/task/get_mgmt_access` | GET | 管理 | — | 管理存取清單、受保護的埠、呼叫端位址 `client_ip` |
| `/grism/task/set_mgmt_access` | POST | 管理 | 表單 `allow` | IPv4 位址或網段清單;空字串代表不限制。清單不含自己的位址時回 409,避免把自己鎖在外面 |
| `/grism/task/get_local_login_hosts` | GET | 管理 | — | 啟用登入伺服器時仍可用本機帳號登入的來源位址 |
| `/grism/task/set_local_login_hosts` | POST | 管理 | 表單 `hosts` | 同上清單 |

### 封包處理設定(篩選器與鏈結)

| 端點 | 方法 | 等級 | 參數 | 說明 |
|---|---|---|---|---|
| `/grism/task/get_running` | GET | 檢視 | — | XML:目前的 `run.xml` |
| `/grism/task/get_running_filelist` | GET | 檢視 | — | 執行中的設定檔清單(`run.xml` 與額外的 `run<N>.xml`);`files` 列出每個檔案的 `size`,run 檔另附它定義的篩選器編號(`filters`,pywww 1.50.43 / 1.48.49) |
| `/grism/task/get_running_file` | GET | 檢視 | `filename` | 取回其中一個檔案 |
| `/grism/task/del_running` | GET | 操作 | `name` | 刪除一個額外的執行設定檔 |
| `/grism/task/submitxml` | POST | 操作 | 表單 `data`=`<run>` XML、`filename`(`run.xml` 或 `run<N>.xml`) | **取代**該檔並重新載入,重開機後仍在 |
| `/grism/task/submitxml?filename=run<N>.xml` | POST | 操作 | multipart 欄位 `file`=XML 檔 | 串流寫入,大小只受 `/data` 空間限制(大型名單檔用這個);回 `{ok, filename, size}`,空間不足 413。`get_capabilities` 的 `agent.submit_file` 存在才支援,較舊的韌體會回 200 卻什麼都沒寫 |
| `/grism/task/submit_instant` | POST | 操作 | 表單 `data`=`<run>` XML | 在現有設定之外**額外**載入,不存檔;送空的 `<run></run>` 即清除 |
| `/grism/task/get_save_xml_list` | GET | 檢視 | — | 已儲存的設定(Studio 的「儲存」) |
| `/grism/task/get_save_xml` | POST | 檢視 | 表單 `name` | 取回一份已儲存的設定 |
| `/grism/task/save_xml` | POST | 操作 | 表單 `name` `data` `description` | 儲存一份設定 |
| `/grism/task/set_xml_description` | POST | 操作 | 表單 `name` `description` | 修改說明 |
| `/grism/task/del_xml` | POST | 操作 | 表單 `name` | 刪除 |

**送出前會先檢查鏈結引用的篩選器**(pywww 1.50.63 / 1.48.71 起)。引擎每次載入依序讀 run1.xml … run15.xml、run.xml,最後才是 `submit_instant` 額外載入的設定,每個檔案由上往下讀,鏈結只找得到已經讀過的篩選器;找不到時,引擎會在那條鏈結停止讀取,之後的鏈結和檔案都不會載入,原本的設定也已經釋放掉。所以一條鏈結只能引用:

- 同一個檔案裡寫在它上方的篩選器;
- 載入順序在它之前的檔案裡的篩選器;
- 順序在後、但以 GDP 清單載入的清單檔裡的篩選器(`tryRunXmltoGdp` 開啟,檔案只含 GDP 種類的篩選器;`country.iso_code` 清單要引擎 2.11.60 / 2.9.75 以上才算,pywww 1.50.66 / 1.48.74 會問引擎版本)。超過 8 MB 的清單不逐一檢查,視為 GDP 清單。

`submitxml`(表單與串流)和 `submit_instant` 遇到其他引用一律回 **400**,每個問題一段、以 `; ` 分隔,例如 `chain 1 (P6): refers to a filter that is not defined: F9`;檔案不會寫入,設定也不會重新載入。`validate` 回報同樣的問題。較舊的 pywww 不做這項檢查。

### 流量統計與計數器

| 端點 | 方法 | 等級 | 參數 | 說明 |
|---|---|---|---|---|
| `/grism/task/get_statistics_json` | GET | 檢視 ※ | — | `statistics`(每埠:連線狀態、速率、封包與位元組數、各種丟棄與錯誤,arm64 機型另有 `inQueueFull`:封包核心發現接收佇列超過四分之三滿的次數)、`sessions`、`sessionsv6`、`filter`、`packet_type_counter` |
| `/grism/task/get_lite_statistics_json` | GET | 檢視 ※ | — | 只有每埠統計,較輕量,適合高頻輪詢 |
| `/grism/task/get_filter_counter` | GET | 檢視 | — | 每個篩選器的 `try_count`、`matched_count`、`matched_per_second` |
| `/grism/task/get_tuple5live` | GET | 檢視 | — | 每個帶 `tuple5_live_hashtable_size` 屬性的篩選器目前 live 5-tuple 表裡的連線:`tuple5live[].filter_id`、表的 `size`(格數)、`used`(未到期的筆數)、`replaced`(表滿時以推送取代最快到期那筆的累計次數;引擎 2.11.52 / 2.9.62 起,之前的引擎表滿時拒絕推送)、`replaced_ago`(距上次取代的秒數,-1 表示沒發生過)與 `tuple5[]`,每筆 `[來源 IP, 來源埠, 目的 IP, 目的埠, 協定號, 剩餘秒數]`;grism_syslogd 把防火牆封鎖的連線推進這裡,Studio 流量統計 › 封鎖連線 分頁在服務啟用時顯示它(每頁 20 筆、可搜尋) |
| `/grism/task/get_country_counter` | GET | 檢視 | — | 依國家的流量計數。`country_counter[]` 每筆一直都有 `iso_code`、`packets`、`bytes`(該國出現過的每條連線雙向合計);引擎 2.11.44 / 2.9.47 起另有 `flows`、`in_packets`/`in_bytes`/`out_packets`/`out_bytes`(in = 遠端送往本地)、`in_flows`/`out_flows`(遠端 / 本地發起),頂層多了 `mode`(`both`:兩端各計一次,預設;`remote`:只計遠端那一端,任一埠設了 `side` 或 `args.countryLocalNetworks` 有值時)與 `local`、`unknown`、`undirected` 三個 `{packets, bytes, flows}`;引擎 2.11.58 / 2.9.72 起再加 `ports`,列出 `args.countryPorts` 指定要統計的埠,空陣列是全部;引擎 2.11.63 / 2.9.78 起 IPv6 連線也統計,頂層多一個 `ipv6: true`。舊欄位意義不變,舊程式照讀 |
| `/grism/task/get_flow_service` | GET | 檢視 | — | 依服務分組的流量 |
| `/grism/task/get_flow_table` | GET | 檢視 | — | 流量表內容 |
| `/grism/task/clear_counters` | GET | 操作 | — | 清除所有計數器 |
| `/grism/task/clear_lite_counters` | GET | 操作 | — | 只清除每埠計數器 |
| `/grism/task/clear_country_counter` | GET | 操作 | — | 只清除國家統計(引擎 2.11.45 / 2.9.48 起);埠、篩選器與連線的計數都不動,下一秒生效 |

※ 6.6.261008.4 / 7.6.261008.1 以及更早的版本,這兩個統計端點不需要登入就能讀取;之後的版本需要登入(檢視等級即可)。既有的監控腳本若沒有登入,升級後會收到 404,請加上登入步驟。

### 對應表與學習表

| 端點 | 方法 | 等級 | 參數 | 說明 |
|---|---|---|---|---|
| `/grism/task/get_s1ap_items` | GET | 檢視 | `offset` `limit` `ue-ipv4` `max-idle` `great-than` `sort` `order` | MEC 對應表,見下方說明 |
| `/grism/task/clear_s1ap_items` | GET | 操作 | `max-idle`(秒) | 清除閒置超過指定秒數的項目 |
| `/grism/task/clear_s1ap_tables` | GET | 操作 | — | 清空整個 MEC 對應表與索引 |
| `/grism/task/get_arp_table` | GET | 檢視 | — | ARP 表 |
| `/grism/task/get_mac_table` | GET | 檢視 | — | MAC 學習表 |
| `/grism/task/get_port_mac` | GET | 檢視 | — | 各埠與管理埠的 MAC |
| `/grism/task/get_l2gre_correlation_table` | GET | 檢視 | — | L2 GRE 對應表 |
| `/grism/task/get_vxlan_correlation_table` | GET | 檢視 | — | VXLAN 對應表 |
| `/grism/task/get_dns_response_ip_table` | GET | 檢視 | — | DNS 回應 IP 表 |
| `/grism/task/get_dns_qry_name_resp_table` | GET | 檢視 | — | DNS 查詢名稱與回應表 |
| `/grism/task/get_heartbeat_status` | GET | 檢視 | — | `heartbeat_status`:`[[序號, 是否正常], …]`,每個已啟用的目標一筆;序號是該目標在整份清單中的位置(從 0 起算,停用的也算在內),不是它的 ID |
| `/grism/task/get_encapsulationEncryptKey` | GET | 檢視 | — | 純文字:封裝加密金鑰 |
| `/grism/task/renew_encapsulationEncryptKey` | GET | 操作 | — | 更換金鑰 |

### 儲存空間與封包檔

| 端點 | 方法 | 等級 | 參數 | 說明 |
|---|---|---|---|---|
| `/grism/task/get_storages` | GET | 檢視 | — | 儲存空間清單與使用量;每個也帶 `dir`、目前掛在上面的 `mounted` `source` `fstype`,以及 `used_by`(正在寫入它的 run*.xml 輸出);網路儲存空間已掛載但伺服器沒有回應時帶 `silent: true`(此時不帶使用量,其他儲存空間照常列出) |
| `/grism/task/test_storage` | POST | 設定 | JSON `type` `dev` `options` | 掛到暫存目錄、寫一個測試檔再卸下,不改任何設定;回 `ok` `stage` `error` `total_kb` `free_kb` `notes`,15 秒沒回應即放棄 |
| `/grism/task/mount_storage` | POST | 設定 | JSON `name` `enable` `type` `dev` `options` `remount` | 立刻掛上(或卸下)並記錄設定,掛不上時放回原本的掛載;使用中回 409。設定沒變時回 `stage`:`unchanged`,除非帶 `remount`:`true`(重新掛載,例如伺服器改過匯出後)。換裝置或選項:重新載入設定。arm64 啟用或停用:pywww 接著重新啟動引擎(`engine`:`restarted`)。MIPS 啟用或停用要重開機,這裡回 400。還有輸出寫在上面時不能停用(409) |
| `/grism/task/get_storage_file_list` | POST | 檢視 | 表單 `name`(儲存空間,如 `H1`)、`dir` | `file_list`:`[類型, 名稱, 位元組, 修改時間]`,類型 0 是目錄、1 是檔案;路徑所在的網路儲存空間伺服器沒有回應時,回空清單並帶 `silent`(儲存空間名稱) |
| `/grism/task/download_storage_file` | GET | 操作 | `name` `dir` `filename`,可選 `offset` `limit` | 下載檔案;`offset`/`limit` 可只取一段,用來跟讀仍在寫入的擷取檔 |
| `/grism/task/del_storage_file` | POST | 操作 | 表單 `name` `dir` `filename` | 刪除檔案 |
| `/grism/task/upload_pcap_file` | POST | 操作 | 查詢字串 `storage` `dir` `name`;multipart `file` | 上傳 `.pcap` / `.pcapng`;空間不足回 413 |

### 告警

| 端點 | 方法 | 等級 | 參數 | 說明 |
|---|---|---|---|---|
| `/grism/task/get_alerts` | GET | 檢視 | — | `active`(進行中)與 `events`(最近的觸發與解除) |
| `/grism/task/get_alert_rules` | GET | 檢視 | — | `rules`、`defaults`、`trap_targets` |
| `/grism/task/set_alert_rules` | POST | 設定 | JSON `rules`,可選 `trap_targets` | 規則欄位:`id` `enable` `threshold` `sustain` `clear`;trap 目標:`enable` `host` `port` `community` |
| `/grism/task/ack_alert` | POST | 操作 | JSON `key`(`*` 代表全部) | 確認告警 |
| `/grism/task/test_alert_trap` | POST | 設定 | JSON `trap_targets` | 送一個測試 trap |
| `/grism/task/get_alert_email` | GET | 設定 | — | 告警郵件設定:`enable` `server` `port` `security`(`starttls` / `ssl` / `none`)`verify` `username` `from` `to`(最多 8 位)`cleared`(解除也寄)`lang`(`zh` / `en`);不回傳密碼,只有 `password_set` |
| `/grism/task/set_alert_email` | POST | 設定 | JSON,欄位同上加 `password` | 整組設定一次送出;`password` 沒給或給 `********` 保留原密碼,空字串清除。啟用時需要伺服器、寄件人與至少一位收件人,否則 400 |
| `/grism/task/test_alert_email` | POST | 設定 | JSON,欄位同上 | 用請求裡的設定(不必先儲存,沒給密碼用已存的)寄一封測試信;回 `ok`、`error`(伺服器拒絕帳密、憑證不受信任、連不上等)、`refused`(被拒收的收件人) |

### 自動化(agent)

給程式而不是給人的呼叫:權杖、提交前的驗證、封包路徑的推演、確認式提交、裝置能力與事件。設計說明見〈[讓自動化與 AI 管理 GRISM](tech-agent.md)〉。

| 端點 | 方法 | 等級 | 參數 | 說明 |
|---|---|---|---|---|
| `/grism/task/get_api_tokens` | GET | 管理 | — | 權杖清單(名稱、等級、來源、到期、最近使用;不含權杖本身) |
| `/grism/task/create_api_token` | POST JSON | 管理 | `name`、`priv`(1/5/10)、`expires_days`(0 = 永不)、`hosts`(IPv4 或網段清單) | 建立權杖;回應的 `token` 只出現這一次 |
| `/grism/task/delete_api_token` | POST JSON | 管理 | `name` | 刪除權杖,立即失效 |
| `/grism/task/validate` | POST | 操作 | `data`(`<run>` XML)、`filename`(這份 XML 是哪個檔,預設 `run.xml`,pywww 1.50.41 / 1.48.46 起) | 只檢查不套用:XML、id 重複、篩選器/輸出/埠的參照(鏈結引用的篩選器也可以是裝置上其他設定檔定義的:檢查 run.xml 時是 run1.xml ~ run15.xml 清單檔,pywww 1.50.40 / 1.48.45 起;檢查 runN.xml 時是 run.xml 與其他清單檔,不含它自己目前在裝置上的版本)、`<find>` 名稱是否在此韌體的欄位目錄裡、佔用核心的輸入數(每個 `replayPcap` / `traffic-gen` 輸入各用一個核心,寫入儲存的輸出再一個;核心數減二是上限,超過的輸入引擎不會啟動);回 `valid`、`problems`、`warnings`、`summary` |
| `/grism/task/trace` | GET / POST | 檢視 | `in`(入口埠,必填)、`src`、`dst`、`proto`(tcp/udp/sctp/icmp/arp 或數字)、`sport`、`dport`、`vlan`、`smac`、`dmac`、`tunnel`(none/gre/vxlan/gtp)、`icmptype`、`live=1`;POST 另可給 `data` 推演一份候選設定 | 從執行中的設定推演封包會走哪條路:能由參數判定的篩選器直接判定,判定不了的分成兩條路徑各自記下假設;`live=1` 附上各篩選器目前的命中數 |
| `/grism/task/submitxml` | POST | 操作 | 原有參數加 `confirm`(10–3600 秒) | 確認式提交:裝置保留目前執行中的檔案,時限內沒有 `confirm_submit` 就自動換回去;回 `{pending, deadline, remaining}` |
| `/grism/task/get_pending_submit` | GET | 檢視 | — | 是否有提交在等確認、剩餘秒數、誰提交的 |
| `/grism/task/confirm_submit` | POST | 操作 | — | 確認保留這次提交 |
| `/grism/task/rollback_submit` | POST | 操作 | — | 立即換回前一版 |
| `/grism/task/get_capabilities` | GET | 檢視 | — | 這台裝置是什麼、能做什麼:機型、韌體與引擎版本、產品線、各埠(含 LOOP)、管理位址、儲存空間、可用的篩選欄位、各表大小與功能開關、記憶體、bypass 配對、核心數與可佔用核心的輸入上限(`cores`)、NFS 儲存空間能用的版本與掛載方式(`nfs`:`versions`、`mount`;MIPS 只有 4.0 且要韌體帶 `grism_mount`,否則為空)、以及自動化呼叫的對照表 |
| `/grism/task/get_port_mode` | GET | 檢視 | — | 可拆分 cage 的機種(HL1、H1):QSFP56 cage 目前的埠模式(`mode` 1x100G / 2x50G / 4x25G / 4x10G …、每條 lane 的協定、速度、lane 數與 FEC、對應的 GRISM 埠與 PCI function),讀自開機韌體存下的設定;`modes` 列出可切換的模式(`tried` 標出實機驗證過的),`writable` 表示這台能由 UI 改寫,`pending` 是已寫入、待重開機套用的變更;其他機種回 `supported: false` |
| `/grism/task/set_port_mode` | POST | 設定 | JSON `{"mode": "4x25G", "fec": "2"}` | 改寫開機韌體存下的埠模式(與 lane 的 FEC;`fec` 用韌體的代碼 `0` 不使用、`1` BASE-R、`2` RS-FEC,省略時用該模式的預設,`get_port_mode` 的 `modes[].fecs` 列出每個模式能跑的,不能跑的回 400;只改 FEC、模式不變也要重開機,但埠編號不變)並立刻重新開機:先備份原設定、寫入後讀回比對(不符就還原),並留下待套用標記;下次開機時啟動腳本依驅動程式實際列出的 lane 重寫 `config.json`(cage 的埠 P0..P(n-1),其他埠 — H1 連往主機的埠、LOOP 埠 — 順延重新編號;管理介面所在的 PCI function 若因此移動,設定裡的介面名稱跟著改;原檔保留為 `.portmode-<時間>`)。期間流量中斷;裝在主機裡的卡,主機端的驅動要等 card-link 重新接上。只有 `writable` 的機種接受,不認得的模式回 400 |
| `/grism/task/get_events` | GET | 檢視 | `since`(事件 id)、`kinds`(alert,config,engine,auth)、`limit` | 最近 500 筆事件;`since` 之後的,搭配回應的 `last_id` 輪詢 |
| `/grism/task/get_webhooks` | GET | 設定 | — | Webhook 目標清單(密鑰以 `********` 代替) |
| `/grism/task/set_webhooks` | POST JSON | 設定 | `webhooks`:`[{name, url, secret, events, enable}]`,最多 8 個 | 整份清單一次寫入;`secret` 送 `********` 表示保留原值;`events` 留空 = 全部種類 |
| `/grism/task/test_webhook` | POST JSON | 設定 | `name` | 立即送一筆 `test` 事件到該目標,回 `{ok, error}` |
| `/grism/task/get_modules` | GET | 檢視 | — | 模組目錄:每個模組的名稱、說明與表單定義(`schema`,欄位型別 port / ip / cidr_list / text / int / bool / enum / list / table;ACL 模組的 `tables` 是型別 `acl`,由 Studio 自己的編輯器呈現;Studio 2.375.0 起不再使用 ACL 模組——規則表是鏈結分頁的「規則表」檢視,直接編輯開啟中的設定檔,開啟含 ACL 模組標記的檔案時把標記換成鏈結上方的 `grism-acl` 註解,下次送出即從裝置移除;這組 API 仍保留給自動化呼叫),以及模組佔用的 id 範圍(`ids`:8000 起,每個實例 250 個) |
| `/grism/task/get_module_instances` | GET | 檢視 | `filename`(`run.xml` 預設,或 `run1.xml` ~ `run15.xml`) | 該設定檔裡的模組實例(回應帶 `filename`;較舊的 pywww 不認得這個參數、一律回 run.xml 的,所以呼叫端看回應的 `filename` 判斷):`type`、`id`、參數、摘要、它寫進去的 filter / output id 與鏈結數、問題;`derived` 表示參數是從實例的鏈結重新讀回來的(鏈結在編輯器被改過)。頂層另有 `handwritten`(run.xml 是否還有模組以外的設定)與 `handwritten_chains`(模組以外的鏈結數,ACL 模組套用時會讀入的數量) |
| `/grism/task/preview_module` | POST JSON | 操作 | `type`、`id`(更新既有實例時)、`params`、`filename`(實例所在的設定檔,預設 `run.xml`;清單檔超過 4 MB 回 413),另可帶 `base`(一份 run.xml 文字:以它取代目前執行中的設定當基底,Studio 在文件有尚未送出的篩選器/輸出修改時會帶) | 不寫入:回產生的片段 `xml`、完整候選 `run_xml` 與其 `validate` 結果、會改的系統設定 `args`、同埠衝突等 `warnings`,以及模組自己的 `detail`(ACL 模組:每張表的列數、鏈結步驟數與到不了的列) |
| `/grism/task/apply_module` | POST JSON | 操作;要改系統設定時為設定 | 同上,另可帶 `mode`(`replace` 預設:run.xml 只剩模組實例,手寫的設定存成提交前快照;`merge`:加進既有設定旁)與 `confirm`(秒) | 把實例寫進 run.xml(新增或取代同 id 的),再送它需要的設定(configSet);回 `{applied, id, mode, replaced_config, snapshot, args, warnings, pending}`。`params` 全空(`{}`)是「放上但尚未設定」的實例:只在 run.xml 留一個沒有鏈結用到的佔位篩選器、一律 `merge`、不改系統設定,`get_module_instances` 回它 `configured: false`(另有頂層 `handwritten`:run.xml 是否還有模組以外的設定);之後以同 id 帶完整參數套用才取代設定 |
| `/grism/task/remove_module` | POST JSON | 操作 | `type`、`id`、`filename` | 把實例的元素從該設定檔拿掉;它開啟過的系統設定不動。ACL 模組只拿掉標記,鏈結留著繼續運作 |

事件的格式:`{id, ts, kind, text, data}`,以 JSON POST 到 webhook,標頭 `X-Grism-Event: <kind>`;設有密鑰時 `X-Grism-Signature: sha256=<HMAC-SHA256(密鑰, 內容)>`。種類:`alert`(告警觸發與解除)、`config`(submit、submit_instant、configSet、確認、還原)、`engine`(封包引擎的行程改變 = 重啟或當機)、`auth`(權杖建立與刪除、登入失敗)。

**模組**是「用幾個欄位描述一個功能」:裝置依模組的樣板(pywww `modules.py`)產生篩選器、輸出與鏈結,每個元素前面放一行 `<!-- grism-module mec#1 ... -->` 標記註解、第一個元素的註解帶著參數 JSON,所以同一份 run.xml 既能被 Studio 的鏈結編輯器正常編輯、備份還原與 GRISM Manager 同步,又能整個實例被找回、取代或移除。第一個模組是 MEC breakout:基地台側埠、核心網側埠,以及一張分流規則表 -- 每列自帶條件(UE 位址範圍、cell 值、SPID、目的地,填幾個就要同時符合幾個)、動作(分流到邊緣、丟棄、送核心網)與分流時的邊緣埠和閘道,由上往下第一個命中生效,都沒命中的送核心網;分流的列沒填 UE 範圍時(大網上只能用 SPID 或 cell 認人)該邊緣改為開放式:邊緣來的 ARP 除閘道與邊緣側主機外一律代答、其餘封包一律封回隧道;閘道不回 ARP 時可填 MAC;UE 範圍與目的地接受引擎的 octet 範圍寫法(如 `172.23.63.132-136`);動作「轉給目的 UE」把 UE 對 UE 的流量解 GTP 後封回目的 UE 的隧道、不經邊緣(池內的閘道位址自動排除)。舊版(分開的 UE 表、分流範圍、進階規則)的參數讀取時自動換算。套用時一併開啟 `s1cCorrelation`、GTP in-tunnel、`flowExtensionGtpTunnelhdr`,用到 SPID 時再開 `sctpDataChunkReconstruct`。

模組也可以放在 run.xml 以外的設定檔(run1.xml ~ run15.xml,pywww 1.50.41 / 1.48.46、Studio 2.368.0 起):四個模組呼叫都帶 `filename`,實例就讀自、寫進那個檔;引擎會把所有設定檔一起載入,所以新實例的 id 區段會避開其他檔已用的篩選器與輸出 id,算出來的 id 若在其他檔也有定義會列在 `warnings`。套用時取代的設定存成提交前快照,說明以檔名開頭(`run1.xml: before module ...`),Studio 的「先前的版本」依此分檔列出。

第二個模組是 **ACL 規則表**(`type: acl`,pywww 1.50.36 / 1.48.41、Studio 2.337.0):把裝置的鏈結改以有序的規則表呈現與編輯,每條鏈結一張表,一列是條件群組(每個群組一個 `<fid>`:任一或全部命中、可用 `!` 反向)、動作(`out`:埠或輸出、`0` 計數丟棄、空字串不轉送)與說明(寫成該列最後一個 `<fid>` 的 `alt`),由上往下第一列命中生效,每張表最後一列沒有條件、是它的預設動作。沒列任何篩選器的條件群組等於沒有這個條件(pywww 1.50.42 / 1.48.47 起,之前會拒絕):一列的群組全是空的就是每個封包都命中,它下面的列到不了。參數:`{name, tables: [{in: "P1", name, in_attrs, attrs, rules: [{conds: [{fids: "F1,!F2", op: or|and, alt}], out, attrs, note}]}]}`。跟 MEC 模組不同的是它不擁有篩選器與輸出(列裡直接引用文件自己的),而且從裝置現況開始:`apply_module` 不帶 `tables` 時會把模組以外的鏈結原樣讀成規則表(匹配側在前、每條根到葉的路徑一列,就是 Studio 首頁規則表的讀法),再由規則表產生鏈結寫回(標記下),手寫的鏈結被取代(存成提交前快照),篩選器、輸出、輸入與其他模組都留著;一張沒改過的表會編回原本那棵樹,插在中間、跟前後列沒有共同前綴的列會在它跨到的每個分支各放一個節點;到不了的列(上面的列已決定了它能命中的所有封包)不寫入並列在 `warnings`。`mode` 一律視為 replace;沒有任何鏈結時實例只剩標記註解一行,不放佔位篩選器。鏈結若之後在鏈結編輯器被改過,`get_module_instances` 會從鏈結把參數讀回來並標 `derived: true`,下一次套用又以規則表為準。`remove_module` 只拿掉標記,鏈結留著照常運作。一個節點的匹配側同時有 `<out>` 與 `<next>`(或多個 `<next>`)的鏈結,first-match 表格表達不了,讀入時會拒絕並指名那條鏈結。Studio 的 ACL 分頁在條件旁直接編輯與新增篩選器;那些修改在文件裡,套用時以 `base` 連同規則表一次寫進裝置。

### 韌體、元件、備份還原

| 端點 | 方法 | 等級 | 參數 | 說明 |
|---|---|---|---|---|
| `/grism/task/update` | POST | 管理 | multipart `file`=`grism-bin.tgz`(或 `grism-bin-<型號>[-<版本>].tgz`) | 上傳韌體並開始更新;設定會沿用 |
| `/grism/task/update_check` | GET | 設定 | — | 向更新伺服器查詢有無新版 |
| `/grism/task/update_download` | GET | 管理 | `version`, `tok`(選填) | 讓設備自行下載指定版本;回應在下載完成後才回來。`tok` 是呼叫端為這次下載取的名字(任意字串),之後的進度查詢帶同一個值。開始時會先清掉上一次下載留下的映像檔。沒有這個型號的版本回 404,下載失敗回 500 並附原因(pywww 1.50.25 / 1.48.25 起) |
| `/grism/task/update_download_check` | GET | 檢視 | `tok`(選填) | 純文字 `已下載,總大小`(位元組)。帶了 `tok` 而設備沒看過這個值(下載尚未開始)回 `0,0`,所以在 `update_download` 之前送出的查詢不會把上一次下載完成的檔案當成這一次的;傳輸中回報正在寫入的檔案大小,兩數相等才算完成 |
| `/grism/task/update_download_update` | GET | 管理 | — | 套用已下載的韌體。下載還在進行、沒有映像檔、或映像檔大小與總大小不符時回 409 並附原因,不會寫入觸發檔 |
| `/grism/task/get_firmware_kept` | GET | 管理 | — | 設備保留在自己磁碟上的韌體映像(pywww 1.50.57 / 1.48.64 起):`current`(目前執行的)、`previous`(可以回去的那一版)、`pending`(正在安裝、還沒確認執行的),各有 `version`、`revision`、`model`、`size`、`kept`(時間)、`via`(`upload` / `online`)、`who`;另有 `running`、`free`、`can_rollback` 與不能回去時的原因 `why`。經由 pywww 安裝的映像(手動上傳、線上更新、GRISM Manager 的韌體工作)才會保留,而且要等設備確實執行了才算數;用 scp 加 `.okc` 直接放進去的不會保留 |
| `/grism/task/rollback_firmware` | POST | 管理 | — | 回到 `previous` 那一版:和更新韌體一樣交給設備安裝(MIPS 會重開機,ARM64 重啟服務),設定與帳號照樣沿用;回來後兩個版本對調,再呼叫一次就回到原本那一版。有更新或下載正在進行、有映像等待安裝、保留的映像是別的型號、設備已經在執行這一版、或映像檔損毀時回 409 並附原因;`/data` 空間不足回 507。成功回 `{ok, version, from}` |
| `/grism/task/upload_component` | POST | 管理 | 表單 `target`(`grism-studio`、`pywww`、`sshd` 或 `mmdb`);multipart `file` | 只更換單一元件。`mmdb`(國家資料庫,檔名 `dbip-country*.mmdb`)回 `{"file", "reload"}`:`asked` 已要求引擎重新載入設定來開啟它(不重新啟動引擎)、`unused` 沒有國家統計或國家篩選器在用、`stopped` 引擎沒有執行 |
| `/grism/task/backup` | POST | 管理 | — | 產生備份 |
| `/grism/task/download_backup` | GET | 管理 | — | 下載剛產生的備份檔 |
| `/grism/task/restore_from_file` | POST | 管理 | multipart `file`=`grism-backup*.tgz` | 從備份還原 |
| `/grism/task/restore` | POST | 管理 | `keep_mgmt=1`(表單或 query,可省略) | **回復原廠設定**。帶 `keep_mgmt=1` 時保留管理介面(位址、遮罩、閘道、啟用與否),設備重開後仍在原位址;不帶時回到原廠位址。T12S 等可切換 1G/10G 的機型,還原後的埠速會跟著機板開機時的設定(與從備份還原相同),不會因此錯位 |

### 維運

| 端點 | 方法 | 等級 | 參數 | 說明 |
|---|---|---|---|---|
| `/grism/task/reboot` | POST | 設定 | — | 重開機 |
| `/grism/task/halt` | POST | 管理 | — | 關機 |
| `/grism/task/clear_log` | POST | 設定 | — | 清空系統記錄 |
| `/grism/task/get_audit` | GET | 設定 | `limit`(預設 200)、`before=<id>`(更早一頁)、`since=<id>`(之後新增的)、`q`(帳號、位址或內容的子字串)、`action`(類別)、`who`(帳號)、`from` / `to`(epoch 秒)、`failed=1`(只看被拒與失敗)、`format=csv`(下載) | **稽核紀錄**:誰在何時從哪裡做了什麼。`{"audit": [{id, ts, who, ip, action, detail, level, ok}], "more", "info"}`,新的在前;`action` 為 signin、account、alert、packet、firmware、system、file、config、other 之一。存在設備自己的磁碟上,重開機與更新韌體都不會清掉(系統記錄 `log.txt` 在 tmpfs,重開機就沒了);不隨備份帶走,超過 1 MB 輪替一次。第一次啟動時會把 `log.txt` 現有的操作紀錄匯入 |
| `/grism/task/set_debug_core` | GET | 設定 | `enable`(1/0) | 開關 core dump |
| `/grism/task/get_core_file` | GET | 設定 | `name` | 下載 core 檔 |
| `/grism/task/del_core_file` | GET | 設定 | `name` | 刪除 core 檔 |
| `/grism/task/restart_grism` | GET | 設定 | — | 只重啟封包引擎。僅 arm64;MIPS 回 501,請改用重開機 |

### 旁路與埠速(僅 MIPS)

`data` 的值:G8S 與 T12S 是 `1`(旁路)/ `0`(正常);G8 是 `7`(旁路)/ `9`(正常)。狀態查詢回同樣的值。

| 端點 | 方法 | 等級 | 參數 | 說明 |
|---|---|---|---|---|
| `/grism/task/get_g8s_hwbypass1_status`<br>`/grism/task/get_g8s_hwbypass2_status` | GET | 檢視 | — | G8S:第 1 對(P0/P1)、第 2 對(P4/P5) |
| `/grism/task/set_g8s_hwbypass1_mode`<br>`/grism/task/set_g8s_hwbypass2_mode` | POST | 操作 | 表單 `data` | |
| `/grism/task/get_t12s_hwbypass1_status`<br>`/grism/task/get_t12s_hwbypass2_status` | GET | 檢視 | — | T12S:第 1 對(P8/P9)、第 2 對(P10/P11) |
| `/grism/task/set_t12s_hwbypass1_mode`<br>`/grism/task/set_t12s_hwbypass2_mode` | POST | 操作 | 表單 `data` | |
| `/grism/task/get_hwbypass_status` | GET | 檢視 | — | G8:P6/P7 |
| `/grism/task/set_hwbypass_mode` | POST | 操作 | 表單 `data` | |
| `/grism/task/set_t12s_speed` | POST | 設定 | 表單 `qlm5_6`(P0–P3)、`qlm3`(P4–P7)、`qlm2`(P8–P11),值 `1000` 或 `10000` | T12S 埠速,四埠一組;**會重開機** |
| `/grism/task/set_im_speed` | POST | 設定 | 表單:各組名稱 = `1000` 或 `10000` | T20 系列的埠速;**會重開機** |

### 前置交換器(僅 arm64,且僅 Q16)

**每次寫入都會重啟交換器服務,所有埠約中斷二十秒。**

| 端點 | 方法 | 等級 | 參數 | 說明 |
|---|---|---|---|---|
| `/grism/task/get_switch_interface` | GET | 檢視 | — | 各埠:啟用、連線、速率、FEC(`fec` 設定值、`fec_oper` 實際值)、`state`(交換器的埠狀態,`Reset` 表示沒有建立)、`fec_support`(這個速率可用的 FEC)與 `fec_support_by_speed`、光模組資訊;頂層 `active` 是交換器實際讀的設定檔(`normal.config`、`custom.config` 或預設檔之一) |
| `/grism/task/set_switch_interface` | POST | 設定 | JSON:各埠設定 | 逐埠修改一般設定檔;速率跑不了的 FEC(例如 100G 配 FC)回 400,不寫入、不重啟交換器;交換器讀的不是 `normal.config` 時回 409(先用 `set_cpss_config_default` 切過去),否則寫了也不會生效 |
| `/grism/task/get_switch_interface_grisma` | GET | 檢視 | — | 搭配 GRISM-A 的模式(僅 Q16):`supported`、`active`、目前的線路 `trunks`、可用的介面 `cages` 與兩個 GRISM-A 帳號欄位 `servers`(不含密碼,`password` 只說有沒有)。加 `?state=1` 另外回 `state`:`ports` 是交換器上各線路的 `link`、`speed`、`state`,`servers` 是各 GRISM-A 的 `say`(`ok`、`off` 未查詢、`silent` 沒有回應、`refused` 不接受帳號)與 `ports`(每個埠的 [啟用, 連線, 目前速率 Mbps]);結果保留 8 秒 |
| `/grism/task/set_switch_interface_grisma` | POST | 設定 | JSON:`trunks` 一或兩條 `{port, speed, fec, vlan, ports, use}`(`ports` 是 GRISM-A `extend_grism` 的 in,`vlan` 是起始 VLAN,`use` 是要用的介面,省略為全部);`servers` `{ga1: {ip, user, passhash, interval}}` 選填(`ip` 和 `user` 都留空表示不查詢連線狀態);`enable: false` 改回一般模式;`preview: true` 只回報會變更什麼 | 自動設定交換器、Vport、本機介面的 VLAN 與交換器對應,並重啟交換器(Vport 有增減時也重啟封包引擎);只改 GRISM-A 的位址、帳號或查詢間隔時,兩者都不重啟。回 `add` `drop` `move` `used` `engine` `switch`;有 run.xml 用到會拿掉的 Vport 時回 409,不寫入 |
| `/grism/task/get_switch_interface_custom` | GET | 檢視 | — | 純文字:自訂設定檔 |
| `/grism/task/submit_switch_interface_custom` | POST | 設定 | 請求本文即設定檔內容 | 寫入自訂設定檔;交換器讀的不是 `custom.config` 時回 409 |
| `/grism/task/get_cpss_config_list` | GET | 檢視 | — | 可用的設定檔(`normal.config`、`custom.config` 與各預設檔)與目前使用的是哪一個 |
| `/grism/task/get_cpss_config` | GET | 檢視 | `path` | 純文字:讀取一個設定檔 |
| `/grism/task/submit_cpss_config` | POST | 設定 | 表單 `path` `data` | 寫入一個設定檔(不重啟) |
| `/grism/task/set_cpss_config_default` | GET | 設定 | `path` | 切換使用的設定檔 |
| `/grism/task/get_cpss_service` | GET | 檢視 | — | 交換器服務是否在執行;`config` 是它實際讀的設定檔,`configured` 是裝置設定(`switch_interface`)記的模式,兩者可能不一致,頁面以前者為準 |
| `/grism/task/set_cpss_restart` | POST | 設定 | — | 手動重啟交換器服務 |
| `/grism/task/get_cpss_status` | GET | 檢視 | — | 文字:交換器各埠狀態 |
| `/grism/task/get_cpss_statistics` | GET | 檢視 | — | 文字:交換器各埠計數 |

## 常用流程

### 修改一項設定

`submit_config` 收的是 `<configSet>`,只需要寫出要改的項目。項目名稱與 `get_config` 回傳的 `args` 相同;要看完整的寫法可以先呼叫 `get_config_xml`。

```python
g.post_form("/grism/task/submit_config",
            data='<configSet reboot="no"><args><hostname>GRISM-LAB</hostname></args></configSet>')
```

多數項目立即生效;會改變記憶體配置的項目(例如各種表的大小)要重開機才會正確生效,請把 `reboot` 設成 `yes` 或隨後呼叫 `reboot`。

埠的屬性走 `<interfaces><ports><find name="P0">…</find></ports></interfaces>`,可改 `description`、`enable`,以及(引擎 2.11.44 / 2.9.47 起)`side`:`wan`、`lan` 或空白,是國別統計判斷連線內外的依據,改了會重新載入引擎設定。本地網段是 `<args><countryLocalNetworks>10.0.0.0/8, 203.0.113.0/24</countryLocalNetworks></args>`,空元素表示清除;引擎 2.11.63 / 2.9.78 起也接受 IPv6 位址與網段。

### 用權杖改設定:先驗證、推演,再確認式提交

```bash
T="Authorization: Bearer gpx_…"
# 1. 這台裝置有哪些埠、哪些欄位
curl -k -H "$T" $GRISM/grism/task/get_capabilities | jq '.ports[].name, .fields | length'
# 2. 新設定先驗證(不套用)
curl -k -H "$T" --data-urlencode "data@new-run.xml" $GRISM/grism/task/validate | jq '.valid, .problems'
# 3. 推演一個封包在新設定裡會走哪裡(data= 給候選設定;不給就是執行中的)
curl -k -H "$T" --data-urlencode "data@new-run.xml" --data-urlencode "in=P1" --data-urlencode "src=10.1.1.5" \
     --data-urlencode "dst=8.8.8.8" --data-urlencode "proto=udp" --data-urlencode "dport=53" $GRISM/grism/task/trace | jq '.paths'
# 4. 提交,60 秒內沒確認就自動還原
curl -k -H "$T" --data-urlencode "data@new-run.xml" --data-urlencode "filename=run.xml" --data-urlencode "confirm=60" $GRISM/grism/task/submitxml
# 5. 檢查命中數或連通性都正常後,確認保留
curl -k -H "$T" -X POST $GRISM/grism/task/confirm_submit
```

### 套用篩選器與鏈結,並讀取命中數

| | `submitxml` | `submit_instant` |
|---|---|---|
| 效果 | 取代 `run.xml`,成為設備的設定 | 在現有設定之外額外載入 |
| 重開機後 | 仍在 | 消失 |
| 適合 | 正式套用 | 暫時性的測試、擷取 |

```python
run = '''<run>
  <filter id="7001" name="dns" sessionBase="no">
    <or><find name="udp.dstport" relation="==" content="53" /></or>
  </filter>
  <chain><in>P0</in><fid>F7001</fid><out>0</out></chain>
</run>'''
g.post_form("/grism/task/submit_instant", data=run)        # 額外載入;<out>0</out> 只計數不轉送

for f in g.get_json("/grism/task/get_filter_counter")["filter_counter"]:
    print(f["id"], f["try_count"], f["matched_count"], f["matched_per_second"])

g.post_form("/grism/task/submit_instant", data="<run></run>")   # 清除剛才額外載入的部分
```

用 `submit_instant` 時,篩選器的 `id` 不要和設備現有的重複(先用 `get_running` 看現有設定)。送出後可輪詢 `get_status`,等 `loading` 變回 `false`。

### 查詢 MEC 對應表

表可能有數十萬列,務必分頁:

| 參數 | 意義 |
|---|---|
| `offset`、`limit` | 分頁;一頁建議 200 列以內 |
| `ue-ipv4` | 只看某個位址或網段(如 `10.45.0.0/16`);`all` 連尚未學到 UE 位址的列也列出 |
| `max-idle` | 只看閒置不超過這個秒數的列;加上 `great-than=1` 則反過來,只看閒置超過的 |
| `sort`、`order` | 排序欄位(`ue-ipv4` `idle` `ul-bytes` `dl-bytes` `ul-packets` `dl-packets`)與 `asc` / `desc` |

```python
page = g.get_json("/grism/task/get_s1ap_items", offset=0, limit=200,
                  **{"ue-ipv4": "10.45.0.0/16", "sort": "dl-bytes", "order": "desc"})
print(page["s1ap_items_count"])        # [目前列數, 容量]
print(page["s1ap_items_matched"])      # 符合條件的總列數,用來算頁數
for row in page["s1ap_items"]:
    print(row["ue-ipv4"], row["cellid"], row["ran-ipv4"], row["idle"], row["ul-bytes"], row["dl-bytes"])
```

回應另有 `s1ap_items_teid_count` 與 `s1ap_items_sip_count`,是 TEID 索引與 UE 位址索引的 `[已用, 容量]`。

### 下載擷取檔

```python
files = json.loads(g.post_form("/grism/task/get_storage_file_list", name="H1", dir="out"))["file_list"]
data = g.get("/grism/task/download_storage_file", name="H1", dir="out", filename="capture.pcap")
```

擷取進行中的檔案名稱結尾是 `.tmp`;帶上 `offset`(已讀到的位元組數)可以只取新增的部分。

### 上傳 pcap、更新韌體

```bash
# pcap:目的地寫在查詢字串
curl -k -b cookie.txt -F file=@sample.pcap \
     "$GRISM/grism/task/upload_pcap_file?storage=H1&dir=in&name=sample.pcap"

# 韌體:檔名為 grism-bin.tgz,或 grism-bin 後面接型號與版本(grism-bin-T12S.tgz、grism-bin-T12S-MEC-6.6.261120.1.tgz;
# 1.50.22 / 1.48.22 之前的 pywww 只收前兩種,版號不能帶點),映像裡的型號必須與設備相符
curl -k -b cookie.txt -F file=@grism-bin.tgz $GRISM/grism/task/update
```

韌體上傳完成後設備會自行套用:MIPS 機種會重開機,arm64 機種只重啟相關服務。

## 注意事項

- **會中斷流量的呼叫**:`reboot`、`halt`、`restore`、`update`、埠速設定,以及 Q16 上所有交換器的寫入。`submitxml` 與 `submit_instant` 會重新載入設定。
- **清除類的呼叫用的是 GET**(`clear_counters`、`clear_s1ap_tables`、`del_running`…),不要讓爬蟲或預先載入機制碰到已登入的工作階段。
- `get_statistics_json` 內容較大,高頻輪詢請用 `get_lite_statistics_json`。
- MEC 表很大時,`get_s1ap_items` 每次呼叫都要走過整張表,單次約 0.3 秒,不要用很小的頁逐頁掃完整張表。
