# The GRISM web API: the calls there are, and how to use them

Everything Grism Studio can do, it does through the web API on the device; the same API can be scripted, or wired into a system of your own. This note lists every call the device offers today (firmware 6.6.x / 7.6.x) and how to use them.

## Ground rules

- **Address**: `https://<device IP>`, port 443, with a self-signed certificate (`-k` for curl; in a program, turn verification off or import the certificate).
- **Only the listed paths exist.** The nginx in front of the device lets through the paths in this note and answers 404 to everything else.
- **Responses**: most bodies are JSON, yet the `Content-Type` usually says `text/html` -- parse the body as JSON and do not go by the header. A few calls return plain text, XML or a file; the tables say which.
- **Request bodies** come in three kinds, depending on the call:
  - **JSON**: the account calls and the alert calls.
  - **form** (`application/x-www-form-urlencoded`): most of the setting and submitting calls, as in `data=<XML>`.
  - **multipart**: file uploads (firmware, backup, pcap, component); the file field is always named `file`.
- **Success and failure**: 200 on success (the body may be empty, or `{}`); 400 with a one-line reason for a bad parameter; 401 `Unauthorized` when the account's level is too low; and 404 on a path that needs a session when there is **none**.

## Signing in, and the session

```bash
# your own device address, account and password
GRISM=https://DEVICE_IP; ACCOUNT=USERNAME; PASSWORD='PASSWORD'

# sign in: PasswordHash is the SHA-256 of the password, lower-case hex
HASH=$(printf '%s' "$PASSWORD" | sha256sum | cut -d' ' -f1)
curl -k -c cookie.txt -H 'Content-Type: application/json' \
     -d "{\"Username\":\"$ACCOUNT\",\"Password\":\"$PASSWORD\",\"PasswordHash\":\"$HASH\"}" \
     $GRISM/direct_login

# every request after that carries the same cookie
curl -k -b cookie.txt $GRISM/grism/task/get_current_user
# {"username":"USERNAME","priv":15}
```

- A sign-in that works answers `{}` and sets `sessionid` and two more cookies; one that does not answers 400 with the reason (`Username or password is invalid`, for one).
- A local account is checked by `PasswordHash` alone; with TACACS+ or RADIUS on, the device takes `Password` to the server -- so send both.
- The session **expires after 30 minutes without a request**, and every request renews it. A long-running script that meets a 404 signs in again.
- `POST /logout` ends the session.

**An automation need not sign in**: make a token under Settings → Login authentication → API tokens (it is shown once), and send `Authorization: Bearer <token>` with every request -- no cookie, no expiry unless the token was given one. A token has a level of its own (view / operator / config, **never admin**) and can be limited to source addresses or networks; the system log and the auth events name what it did as `token:<name>`. A token that is unknown, expired or used from an address outside its list is answered 404 like a missing session.

```bash
curl -k -H "Authorization: Bearer gpx_…" $GRISM/grism/task/get_current_user
# {"username": "token:noc-agent", "priv": 5, "auth": "token"}
```

In Python, with the standard library only:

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
    def get(self, path, **query):                     # the raw body
        return self._send(path + ("?" + urllib.parse.urlencode(query) if query else ""))
    def get_json(self, path, **query):                # strict=False: some strings carry control characters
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

## Account levels

Every account has a level, and the "Level" column of the tables is the lowest one a call accepts.

| Level | Number | May |
|---|---|---|
| view | 1 | read everything, change nothing |
| operator | 5 | + work the packet path: filters and chains, replays and pcap files, clearing counters and the MEC table, bypass, acknowledging alerts |
| config | 10 | + change the device's settings: `submit_config`, time zone, SNMP, services, alert rules, the switch, reboot |
| admin | 15 | + accounts, sign-in servers and the management IP, the management access list, firmware, backup and restore, halt |

"open" means no session is needed.

## The calls

A GET with nothing in its "Parameters" column takes none. "MIPS only" is the 6.6.x models, "arm64 only" the 7.6.x ones.

### Accounts and the session

| Call | Method | Level | Parameters | What it does |
|---|---|---|---|---|
| `/direct_login` | POST | open | JSON `Username` `Password` `PasswordHash` | sign in |
| `/logout` | POST | open | — | sign out |
| `/grism/task/get_current_user` | GET | view | — | `{"username","priv"}`; 404 without a session |
| `/list_user` | GET | admin | — | `{"user_list":[[name, role, level], …]}` |
| `/create_user` | POST | admin | JSON `Username` `PasswordHash` `Priv` (1/5/10/15) | add a local account |
| `/delete_user2` | POST | admin | JSON `Username` | delete an account; not the last administrator |
| `/set_user_priv` | POST | admin | JSON `Username` `Priv` | change a level; the last administrator cannot be demoted |
| `/change_password` | POST | view | JSON `Username` `OldPasswordHash` `NewPasswordHash` | change a password, given the old one |

### The device and its state

| Call | Method | Level | Parameters | What it does |
|---|---|---|---|---|
| `/grism/task/get_version` | GET | open | — | text: the firmware version and its source commit, two lines |
| `/grism/get_machine_id` | GET | open | — | text: the machine id |
| `/grism/get_sn` | GET | open | — | text: the serial number |
| `/grism/task/get_system_status` | GET | view | — | time, `uptime_s`, `loadavg`, `cpu_usage` (overall first, then each core), `mem_usage`, `disk_usage`, temperatures, fans, processes |
| `/grism/task/get_service_versions` | GET | view | — | the version of each component: `grism`, `pywww`, nginx, snmpd, sshd… |
| `/grism/task/get_service_status` | GET | view | — | `service_status`: `state`, `pids` and `ports` of every service |
| `/grism/task/get_status` | GET | view | — | `{"loading","message","gdp_loading"}`: whether a configuration is being loaded |
| `/grism/get_log` | GET | view | — | text: the system log, `log.txt`. Served by nginx as a file, so HTTP `Range` works (`bytes=-N` for the last N bytes, `bytes=A-` for what was added after A; past the file's end, 416 with `Content-Range: bytes */<size>`), through GRISM Manager's proxy as well |
| `/grism/task/get_log_files` | GET | view | — | the system log files (`log.txt` and the `log.txt.1`–`.4` it rotated into): name, size, time; then the copies the box writes to its own disk every 30 s, `kept-log.txt`, `kept-log.txt.1`–`.4` (with `"kept": true`; they outlive a reboot or a power cut) |
| `/grism/task/get_log_file` | GET | view | `name` (`log.txt`, `log.txt.1`–`.4`, `kept-log.txt`, `kept-log.txt.1`–`.4`) | plain text: that system log file |
| `/grism/task/download_logs` | GET | view | — | every system log file, the copies on the disk included, in one `<model>-log-<date-time>.zip` |
| `/grism/task/get_debug_status` | GET | view | — | whether the packet engine is alive, the core-dump switch, the core files there are |

### Device settings

| Call | Method | Level | Parameters | What it does |
|---|---|---|---|---|
| `/grism/task/get_config` | GET | view | — | the whole configuration as JSON: `args`, `interfaces`, `storages`, `ifcfgs`, logging, heartbeat and the rest |
| `/grism/task/get_config_xml` | GET | view | — | the same as a `<configSet>` XML |
| `/grism/task/submit_config` | POST | config | form `data`=`<configSet>` XML | apply a change; send only what changes. The `<views>` (sign-in servers) and `<ifcfgs>` (management IP) sections need an administrator |
| `/grism/get_time_zone` | GET | view | — | `{"timezone":[{"Asia/Taipei":1}, …]}`; the one with 1 is current |
| `/grism/set_time_zone` | POST | config | form `timezone` | e.g. `Asia/Taipei` |
| `/grism/get_snmp_read_community` | GET | view | — | text |
| `/grism/set_snmp_read_community` | POST | config | form `read_community` (letters and digits) | also kept on the device and put back after a firmware update |
| `/grism/task/get_mib` | GET | view | — | the MIB file `PACKETX-MIB.txt` as a download (what SNMP answers and the alert traps), for a management station; on GRISM boxes since pywww 1.50.60 / 1.48.67, on GRISM-A since agent 0.28.0 (there `name` also takes PicOS's `pica_private_mib.txt` and `pica_private_trap_mib.txt`) |
| `/grism/get_snmp_v3_users` | GET | config | — | JSON: `users[]` (`name`, `access` ro/rw, `level` auth/priv, `auth` SHA/MD5, `priv` AES/DES/empty, `auth_set`/`priv_set` whether a password is set — never the password), `auth_protocols`, `priv_protocols`, `max`, `min_password`, `kept` |
| `/grism/set_snmp_v3_users` | POST | config | JSON `{"users": [{name, access, level, auth, auth_pass, priv, priv_pass}]}`, the whole list, replacing every v3 user on the device; `access` takes `ro` alone (SNMP write access is off, `rw` answers 400); an empty password keeps that user's current one (required for a new or renamed user), 8–64 characters without spaces, quotes, backslash or `#` | 400 with the reason; on success the SNMP agent restarts, and the settings are kept on the device and put back after a firmware update |
| `/grism/task/set_service_state` | POST | config | form `name` `enable` (1/0), optional `restart` (1) | start or stop a service now: `sshd` `snmpd` `sub-snmpd` `lldpd` `grism_syslogd` `packetx_trap_dispatcher` `telnetd` `pyftpd` `pyhttpd`; with `enable=1&restart=1` a running service is stopped and started again (so it reads new settings, grism_syslogd's port and filter id for one), one that is not running is simply started |
| `/grism/task/get_mgmt_access` | GET | admin | — | the management access list, the ports it guards, the caller's address `client_ip` |
| `/grism/task/set_mgmt_access` | POST | admin | form `allow` | a list of IPv4 addresses or networks; empty means no restriction. 409 when the list leaves the caller's own address out, which would lock the caller out |
| `/grism/task/get_local_login_hosts` | GET | admin | — | the addresses that may still sign in with local accounts while a sign-in server is on |
| `/grism/task/set_local_login_hosts` | POST | admin | form `hosts` | the same kind of list |

### The packet path (filters and chains)

| Call | Method | Level | Parameters | What it does |
|---|---|---|---|---|
| `/grism/task/get_running` | GET | view | — | XML: the `run.xml` in force |
| `/grism/task/get_running_filelist` | GET | view | — | the running configuration files (`run.xml` and any `run<N>.xml`); `files` gives each one's `size` and, for a run file, the filter ids it defines (`filters`, pywww 1.50.43 / 1.48.49) |
| `/grism/task/get_running_file` | GET | view | `filename` | one of them |
| `/grism/task/del_running` | GET | operator | `name` | delete one of the extra files |
| `/grism/task/submitxml` | POST | operator | form `data`=`<run>` XML, `filename` (`run.xml` or `run<N>.xml`) | **replaces** that file and reloads; it survives a reboot |
| `/grism/task/submitxml?filename=run<N>.xml` | POST | operator | multipart part `file` = the XML file | streamed to disk, any size `/data` has room for (use it for big list files); answers `{ok, filename, size}`, 413 when there is no room. Supported where `get_capabilities` lists `agent.submit_file`; older firmware answers 200 and writes nothing |
| `/grism/task/submit_instant` | POST | operator | form `data`=`<run>` XML | loaded **in addition to** what is there, and not saved; an empty `<run></run>` removes it |
| `/grism/task/get_save_xml_list` | GET | view | — | the saved configurations (the Studio's "Save") |
| `/grism/task/get_save_xml` | POST | view | form `name` | one saved configuration |
| `/grism/task/save_xml` | POST | operator | form `name` `data` `description` | save one |
| `/grism/task/set_xml_description` | POST | operator | form `name` `description` | change its description |
| `/grism/task/del_xml` | POST | operator | form `name` | delete it |

**A submit is checked for the filters its chains name** (since pywww 1.50.63 / 1.48.71). At every load the engine reads run1.xml … run15.xml, then run.xml, then whatever `submit_instant` added, each file top down, and a chain finds only the filters already read. When it does not find one, the engine stops reading at that chain: the chains and files after it are not loaded, and the configuration that ran before is already freed. So a chain may name only:

- a filter defined above it in the same file;
- a filter of a file read before it;
- a filter of a later list file that goes in as a GDP list (`tryRunXmltoGdp` on, a file of GDP-kind filters alone; a `country.iso_code` list counts only with engine 2.11.60 / 2.9.75 or later, which pywww 1.50.66 / 1.48.74 asks the engine). A list over 8 MB is taken for one without being checked.

`submitxml` (form and streamed) and `submit_instant` answer **400** to any other reference, one piece per problem joined by `; `, such as `chain 1 (P6): refers to a filter that is not defined: F9`; nothing is written and nothing is reloaded. `validate` reports the same problems. An older pywww does not check.

### Traffic statistics and counters

| Call | Method | Level | Parameters | What it does |
|---|---|---|---|---|
| `/grism/task/get_statistics_json` | GET | view ※ | — | `statistics` (per port: link, rates, packet and byte counts, every kind of drop and error; on arm64 models also `inQueueFull`, the times a packet core found the receive queue over three quarters full), `sessions`, `sessionsv6`, `filter`, `packet_type_counter` |
| `/grism/task/get_lite_statistics_json` | GET | view ※ | — | the per-port part alone: lighter, the one to poll often |
| `/grism/task/get_filter_counter` | GET | view | — | `try_count`, `matched_count` and `matched_per_second` of each filter |
| `/grism/task/get_tuple5live` | GET | view | — | the connections in the live 5-tuple table of each filter that has a `tuple5_live_hashtable_size` attribute: `tuple5live[].filter_id`, the table's `size` (slots), `used` (entries not yet expired), `replaced` (how many pushes into a full table replaced the entry expiring soonest; engines 2.11.52 / 2.9.62 -- older ones refused the push instead), `replaced_ago` (seconds since the last, -1 never) and `tuple5[]`, each `[src ip, src port, dst ip, dst port, protocol number, seconds left]`; grism_syslogd pushes a firewall's blocked connections here, and the Studio's Traffic › Blocked page shows it while that service is enabled (20 a page, searchable) |
| `/grism/task/get_country_counter` | GET | view | — | traffic by country. Each entry of `country_counter[]` has always had `iso_code`, `packets`, `bytes` (both directions of every flow the country was in); engines 2.11.44 / 2.9.47 add `flows`, `in_packets`/`in_bytes`/`out_packets`/`out_bytes` (in = from the remote end to the local one), `in_flows`/`out_flows` (opened by the remote / the local end), and at the top level `mode` (`both`: each end's country, the default; `remote`: the remote end's alone, once any port has a `side` or `args.countryLocalNetworks` is set) with `local`, `unknown` and `undirected`, each `{packets, bytes, flows}`; engines 2.11.58 / 2.9.72 add `ports`, the ports `args.countryPorts` names, an empty list for every port; from engines 2.11.63 / 2.9.78 IPv6 flows are counted too and the top level says `ipv6: true`. The old fields keep their meaning, so an older reader is not affected |
| `/grism/task/get_flow_service` | GET | view | — | traffic grouped by service |
| `/grism/task/get_flow_table` | GET | view | — | the flow table |
| `/grism/task/clear_counters` | GET | operator | — | clear every counter |
| `/grism/task/clear_country_counter` | GET | operator | — | clear the country statistics alone (engines 2.11.45 / 2.9.48); port, filter and flow counters stay; takes effect within a second |
| `/grism/task/clear_lite_counters` | GET | operator | — | clear the per-port counters only |

※ On 6.6.261008.4 / 7.6.261008.1 and earlier these two statistics calls answer without a session; later versions want one (a view-level account is enough). A monitoring script that does not sign in gets a 404 after the upgrade: add the sign-in.

### Mapping tables and learned tables

| Call | Method | Level | Parameters | What it does |
|---|---|---|---|---|
| `/grism/task/get_s1ap_items` | GET | view | `offset` `limit` `ue-ipv4` `max-idle` `great-than` `sort` `order` | the MEC mapping table, see below |
| `/grism/task/clear_s1ap_items` | GET | operator | `max-idle` (seconds) | clear the entries idle for longer than that |
| `/grism/task/clear_s1ap_tables` | GET | operator | — | empty the MEC mapping table and its indexes |
| `/grism/task/get_arp_table` | GET | view | — | the ARP table |
| `/grism/task/get_mac_table` | GET | view | — | the learned MAC table |
| `/grism/task/get_port_mac` | GET | view | — | the MAC of every port and of the management ports |
| `/grism/task/get_l2gre_correlation_table` | GET | view | — | the L2 GRE mapping table |
| `/grism/task/get_vxlan_correlation_table` | GET | view | — | the VXLAN mapping table |
| `/grism/task/get_dns_response_ip_table` | GET | view | — | the DNS response address table |
| `/grism/task/get_dns_qry_name_resp_table` | GET | view | — | the DNS query name and response table |
| `/grism/task/get_heartbeat_status` | GET | view | — | `heartbeat_status`: `[[n, up], …]`, one row per enabled target, n being its position in the whole list (from 0, the switched-off ones counted), not its id |
| `/grism/task/get_encapsulationEncryptKey` | GET | view | — | text: the encapsulation encryption key |
| `/grism/task/renew_encapsulationEncryptKey` | GET | operator | — | replace the key |

### Storage and capture files

| Call | Method | Level | Parameters | What it does |
|---|---|---|---|---|
| `/grism/task/get_storages` | GET | view | — | the storage volumes and their usage; each also with its `dir`, what is mounted there now (`mounted` `source` `fstype`) and `used_by`, the run*.xml outputs that write to it; `silent: true` for a network storage that is mounted but whose server does not answer (it is then listed without usage, and the others are not held up) |
| `/grism/task/test_storage` | POST | config | JSON `type` `dev` `options` | mount on a scratch directory, write a probe file and unmount, changing nothing; answers `ok` `stage` `error` `total_kb` `free_kb` `notes`, and gives up after 15 s without an answer |
| `/grism/task/mount_storage` | POST | config | JSON `name` `enable` `type` `dev` `options` `remount` | mount (or take off) now and record the settings, the previous mount put back if the new one fails; 409 while in use. Settings unchanged answer `stage`: `unchanged` unless `remount`: `true` (mounted afresh, as after the server re-arranged its exports). Another device or options: a reload. Switched on or off on arm64: pywww then restarts the engine (`engine`: `restarted`). On MIPS switching on or off takes a reboot and is refused here (400). Not switched off while an output writes to it (409) |
| `/grism/task/get_storage_file_list` | POST | view | form `name` (the volume, e.g. `H1`), `dir` | `file_list`: `[kind, name, bytes, modified]`, kind 0 a directory, 1 a file; an empty list with `silent` (the volume's name) when the path is on a network storage whose server does not answer |
| `/grism/task/download_storage_file` | GET | operator | `name` `dir` `filename`, optionally `offset` `limit` | download a file; `offset`/`limit` take a part of it, which is how a capture still being written is followed |
| `/grism/task/del_storage_file` | POST | operator | form `name` `dir` `filename` | delete a file |
| `/grism/task/upload_pcap_file` | POST | operator | query `storage` `dir` `name`; multipart `file` | upload a `.pcap` / `.pcapng`; 413 when there is no room |

### Alerts

| Call | Method | Level | Parameters | What it does |
|---|---|---|---|---|
| `/grism/task/get_alerts` | GET | view | — | `active` (standing) and `events` (lately raised and cleared) |
| `/grism/task/get_alert_rules` | GET | view | — | `rules`, `defaults`, `trap_targets` |
| `/grism/task/set_alert_rules` | POST | config | JSON `rules`, optionally `trap_targets` | a rule: `id` `enable` `threshold` `sustain` `clear`; a trap target: `enable` `host` `port` `community` |
| `/grism/task/ack_alert` | POST | operator | JSON `key` (`*` for all) | acknowledge |
| `/grism/task/test_alert_trap` | POST | config | JSON `trap_targets` | send a test trap |
| `/grism/task/get_alert_email` | GET | config | — | the alert e-mail settings: `enable` `server` `port` `security` (`starttls` / `ssl` / `none`) `verify` `username` `from` `to` (at most 8) `cleared` (mail clears too) `lang` (`zh` / `en`); never the password, only `password_set` |
| `/grism/task/set_alert_email` | POST | config | JSON, the fields above and `password` | the whole set at once; `password` left out or sent as `********` keeps the stored one, an empty one clears it. Enabled, it needs a server, a sender and a recipient, else 400 |
| `/grism/task/test_alert_email` | POST | config | JSON, the same fields | a test mail with the settings in the request (saved or not; the stored password where none is given); answers `ok`, `error` (the account refused, a certificate not trusted, no connection ...) and `refused` (recipients the server would not take) |

### Automation (agents)

Calls made for programs rather than people: tokens, validation before a submit, a packet's path worked out, commit-confirm, what the device can do, and its events. The design is in [Letting automations and AI run GRISM](/en/tech-agent.md).

| Endpoint | Method | Level | Parameters | What it does |
|---|---|---|---|---|
| `/grism/task/get_api_tokens` | GET | admin | — | the tokens (name, level, hosts, expiry, last use; never the token itself) |
| `/grism/task/create_api_token` | POST JSON | admin | `name`, `priv` (1/5/10), `expires_days` (0 = never), `hosts` (IPv4 addresses or networks) | makes a token; the answer's `token` appears this once |
| `/grism/task/delete_api_token` | POST JSON | admin | `name` | removes it, effective at once |
| `/grism/task/validate` | POST | operator | `data` (the `<run>` XML), `filename` (which file it is, `run.xml` by default; pywww 1.50.41 / 1.48.46) | checks without applying: XML, duplicate ids, filter/output/port references (a chain may name a filter another of the device's configuration files defines: for run.xml the list files run1.xml .. run15.xml, since pywww 1.50.40 / 1.48.45; for a runN.xml run.xml and the other lists, never its own copy on the device), every `<find>` name against this firmware's field catalogue, and the inputs that take a core (each `replayPcap` / `traffic-gen` input runs on a core of its own, an output that writes to a storage takes one more; the cores minus two is the limit, and the engine does not start an input past it); answers `valid`, `problems`, `warnings`, `summary` |
| `/grism/task/trace` | GET / POST | view | `in` (ingress port, required), `src`, `dst`, `proto` (tcp/udp/sctp/icmp/arp or a number), `sport`, `dport`, `vlan`, `smac`, `dmac`, `tunnel` (none/gre/vxlan/gtp), `icmptype`, `live=1`; POST may add `data` to trace a candidate configuration | where the packet goes under the running configuration: filters the parameters decide are decided, the rest fork the path with what each path assumed; `live=1` attaches each filter's current counters |
| `/grism/task/submitxml` | POST | operator | the usual, plus `confirm` (10–3600 s) | commit-confirm: the device keeps the file it runs now and puts it back unless `confirm_submit` arrives in time; answers `{pending, deadline, remaining}` |
| `/grism/task/get_pending_submit` | GET | view | — | whether a submit awaits its confirm, the seconds left, who made it |
| `/grism/task/confirm_submit` | POST | operator | — | keeps the submit |
| `/grism/task/rollback_submit` | POST | operator | — | goes back to the previous file now |
| `/grism/task/get_capabilities` | GET | view | — | what this device is and can do: model, firmware and engine versions, product line, ports (LOOP marked), management addresses, storages, the filter fields it accepts, table sizes and feature flags, memory, bypass pairs, the core count and how many inputs may take one (`cores`), the NFS versions a storage can use and what mounts it (`nfs`: `versions`, `mount`; MIPS has 4.0 alone and only with a firmware that carries `grism_mount`, else none), and a map of the automation calls |
| `/grism/task/get_port_mode` | GET | view | — | on a model whose cage can be split (the HL1, the H1): the QSFP56 cage's port mode (`mode` 1x100G / 2x50G / 4x25G / 4x10G …, each lane's protocol, speed, lane count and FEC, the GRISM port and PCI function on it), read from the boot firmware's saved settings; `modes` lists the modes it can switch to (`tried` marks those verified on a card), `writable` says this box can be changed from the UI, `pending` a change written and waiting for the reboot; other models answer `supported: false` |
| `/grism/task/set_port_mode` | POST | config | JSON `{"mode": "4x25G", "fec": "2"}` | rewrites the boot firmware's saved port mode (and the lanes' FEC: `fec` in the firmware's codes, `0` none, `1` BASE-R, `2` RS-FEC, the mode's default when left out; `get_port_mode`'s `modes[].fecs` lists what each mode can run and anything else is a 400; a FEC change alone still reboots, but the ports keep their numbers) and reboots at once: the setting is backed up first, the write is read back and compared (and put back on a mismatch), and a marker is left; at the next boot the start script rewrites `config.json` from the lanes the driver actually lists (the cage's ports P0..P(n-1), the other ports -- the H1's links to its host, the LOOP ports -- renumbered after them, a management interface whose PCI function moved given its new interface name, the previous file kept as `.portmode-<time>`). Traffic stops meanwhile; for a card inside a host, the host's driver is back once card-link re-probes it. Only a `writable` model accepts it; an unknown mode is a 400 |
| `/grism/task/get_events` | GET | view | `since` (event id), `kinds` (alert,config,engine,auth), `limit` | the last 500 events; those after `since`, polled with the answer's `last_id` |
| `/grism/task/get_webhooks` | GET | config | — | the webhook targets (secrets shown as `********`) |
| `/grism/task/set_webhooks` | POST JSON | config | `webhooks`: `[{name, url, secret, events, enable}]`, up to 8 | the whole list at once; a `secret` of `********` keeps the stored one; an empty `events` means every kind |
| `/grism/task/test_webhook` | POST JSON | config | `name` | sends one `test` event to that target now; answers `{ok, error}` |
| `/grism/task/get_modules` | GET | view | — | the module catalogue: each module's name, description and form definition (`schema`; field types port / ip / cidr_list / text / int / bool / enum / table) and the id range modules use (`ids`: from 8000, 250 per instance). Since Studio 2.375.0 the Studio does not use the ACL module: the rules table is a view of the chains tab that edits the open file, and a file holding ACL module markers has them replaced by a `grism-acl` comment above each chain, so the next submit takes them off the device; the module's API stays for automation |
| `/grism/task/get_module_instances` | GET | view | `filename` (`run.xml` by default, or `run1.xml` .. `run15.xml`) | the instances in that configuration file (the answer carries `filename`; an older pywww ignores the parameter and answers for run.xml, so a caller goes by the answer's `filename`): `type`, `id`, parameters, a summary, the filter / output ids and chains it wrote, problems |
| `/grism/task/preview_module` | POST JSON | operator | `type`, `id` (when updating an instance), `params`, `filename` (the configuration file the instance lives in, `run.xml` by default; a list file over 4 MB answers 413) | writes nothing: answers the generated block `xml`, the whole candidate `run_xml` with its `validate` result, the settings it would change (`args`) and `warnings` such as another chain on the same port |
| `/grism/task/apply_module` | POST JSON | operator; config when a setting changes | as above, plus `mode` (`replace`, the default: run.xml holds the module instances and nothing else, the hand-written configuration is kept as a pre-submit snapshot; `merge`: added beside what is there) and `confirm` (seconds) | writes the instance into run.xml (new, or in place of the one with that id), then the settings it needs (a configSet); answers `{applied, id, mode, replaced_config, snapshot, args, warnings, pending}`. Blank `params` (`{}`) make an instance that is on the device but not set up: one placeholder filter no chain names in run.xml, always `merge`, no setting changed; `get_module_instances` reports it `configured: false` (and, at the top level, `handwritten`: whether run.xml still holds configuration outside the modules); a later apply with that id and full parameters is what replaces the configuration |
| `/grism/task/remove_module` | POST JSON | operator | `type`, `id`, `filename` | takes the instance's elements out of that file; the settings it switched on stay |

An event is `{id, ts, kind, text, data}`, POSTed as JSON to each webhook with `X-Grism-Event: <kind>` and, when the hook has a secret, `X-Grism-Signature: sha256=<HMAC-SHA256(secret, body)>`. Kinds: `alert` (raised and cleared), `config` (submit, submit_instant, configSet, confirm, rollback), `engine` (the packet engine's processes changed: a restart or a crash), `auth` (a token made or removed, a failed sign-in).

A **module** is a feature described by a few fields: the device renders the filters, outputs and chains from the module's template (pywww `modules.py`), each element under a one-line `<!-- grism-module mec#1 ... -->` marker comment, the first one carrying the parameters as JSON -- so the same run.xml is still editable in the Studio's chain editor, carried by backup/restore and GRISM Manager, and the instance can be found again, replaced or removed as one. The first module is MEC breakout: the RAN-side and core-side ports and one table of rules -- each row its own conditions (UE address range, cells, SPID, destinations, all of them ANDed), its action (break out to the edge, drop, to the core) and, for a break-out, its edge port and gateway; top to bottom, first match wins, what matches no row goes to the core; a break-out row without a UE range (a live network, where the UEs are told by SPID or cell) opens its edge -- every ARP from the edge is answered but the gateway's and the edge-side hosts' own, everything else goes back into the tunnels -- a gateway that answers no ARP is given as a MAC, UE ranges and destinations take the engine's octet ranges (`172.23.63.132-136`), and the action 'UE to UE' takes UE-to-UE traffic out of GTP and back into the destination UE's tunnel without the edge (a gateway address inside the pool is excluded); parameters of the earlier shape (a separate UE table, a default action and advanced rules) are converted on reading. Applying it also switches on `s1cCorrelation`, GTP in-tunnel decapsulation and `flowExtensionGtpTunnelhdr`, and `sctpDataChunkReconstruct` when a rule uses an SPID.

A module may also live in a configuration file other than run.xml (run1.xml .. run15.xml; pywww 1.50.41 / 1.48.46, Studio 2.368.0): the four module calls take `filename`, and the instance is read from and written into that file. The engine loads every configuration file together, so a new instance's id slot keeps clear of the filter and output ids the other files use, and an id it renders that another file also defines is listed in `warnings`. The configuration an apply replaces is kept as a pre-submit snapshot whose description starts with the file name (`run1.xml: before module ...`), which is how the Studio's previous versions are listed per file.

### Firmware, components, backup and restore

| Call | Method | Level | Parameters | What it does |
|---|---|---|---|---|
| `/grism/task/update` | POST | admin | multipart `file`=`grism-bin.tgz` (or `grism-bin-<model>[-<version>].tgz`) | upload a firmware image and start the update; settings are carried over |
| `/grism/task/update_check` | GET | config | — | ask the update server whether there is a newer version |
| `/grism/task/update_download` | GET | admin | `version`, `tok` (optional) | have the device fetch that version itself; the answer comes back when the download is done. `tok` is any string the caller names this download by, and the progress checks carry the same value. What a previous download left is removed first. 404 when the release holds nothing for this model, 500 with the reason when the download fails (pywww 1.50.25 / 1.48.25) |
| `/grism/task/update_download_check` | GET | view | `tok` (optional) | text `downloaded,total` (bytes). With a `tok` the device has not seen (the download not started yet) it answers `0,0`, so a check sent before its `update_download` cannot read a previous download's finished image as this one's; during the transfer it reports the file being written, and the download is complete only when the two numbers agree |
| `/grism/task/update_download_update` | GET | admin | — | apply the downloaded image. 409 with the reason, and no trigger written, while the download still runs, when there is no image, or when its size is short of the total |
| `/grism/task/get_firmware_kept` | GET | admin | — | the firmware images the device keeps on its own disk (pywww 1.50.57 / 1.48.64): `current` (what it runs), `previous` (the one it can go back to), `pending` (on its way in, not yet seen running), each with `version`, `revision`, `model`, `size`, `kept` (time), `via` (`upload` / `online`) and `who`; besides them `running`, `free`, `can_rollback` and, when it cannot go back, `why`. Only images installed through pywww are kept -- a manual upload, an online update, a GRISM Manager firmware job -- and only once the device is seen running them; an image copied in with its `.okc` is not |
| `/grism/task/rollback_firmware` | POST | admin | — | go back to `previous`: the device installs it the way it installs an update (a MIPS box reboots, an ARM64 box restarts its services), settings and accounts carried over; afterwards the two swap, so calling it again goes forward. 409 with the reason while an update or a download is under way, when an image waits to be installed, when the kept image is for another model, when the device already runs it or when the image is damaged; 507 when `/data` has no room. `{ok, version, from}` on success |
| `/grism/task/upload_component` | POST | admin | form `target` (`grism-studio`, `pywww`, `sshd` or `mmdb`); multipart `file` | replace one component only. `mmdb` (the country database, named `dbip-country*.mmdb`) answers `{"file", "reload"}`: `asked` -- the engine is asked to reload its configuration to open it (it is not restarted), `unused` -- neither the country statistics nor a country filter uses it, `stopped` -- the engine is not running |
| `/grism/task/backup` | POST | admin | — | make a backup |
| `/grism/task/download_backup` | GET | admin | — | download the backup just made |
| `/grism/task/restore_from_file` | POST | admin | multipart `file`=`grism-backup*.tgz` | restore from a backup |
| `/grism/task/restore` | POST | admin | `keep_mgmt=1` (form or query, optional) | **back to factory settings**. With `keep_mgmt=1` the management interfaces (address, mask, gateway, enabled or not) are kept and the device comes back at its current address; without it, at the factory address. On models whose cages switch between 1G and 10G (T12S and the IM8724 models) the restored port speeds follow what the board boots with, as a restore from a backup does, so no port changes its name |

### Operations

| Call | Method | Level | Parameters | What it does |
|---|---|---|---|---|
| `/grism/task/reboot` | POST | config | — | reboot |
| `/grism/task/halt` | POST | admin | — | halt |
| `/grism/task/clear_log` | POST | config | — | empty the system log |
| `/grism/task/get_audit` | GET | config | `limit` (200 by default), `before=<id>` (the page before), `since=<id>` (what came after), `q` (a substring of the account, address or detail), `action` (a kind), `who` (an account), `from` / `to` (epoch seconds), `failed=1` (refusals and failures alone), `format=csv` (a download) | **the audit trail**: who did what, when, from where. `{"audit": [{id, ts, who, ip, action, detail, level, ok}], "more", "info"}`, newest first; `action` is one of signin, account, alert, packet, firmware, system, file, config, other. Kept on the box's own disk, so a reboot or a firmware update does not empty it (the system log `log.txt` is on a tmpfs and goes with a reboot); not carried by a backup, rotated once past 1 MB. The first start imports the operations already in `log.txt` |
| `/grism/task/set_debug_core` | GET | config | `enable` (1/0) | core dumps on or off |
| `/grism/task/get_core_file` | GET | config | `name` | download a core file |
| `/grism/task/del_core_file` | GET | config | `name` | delete a core file |
| `/grism/task/restart_grism` | GET | config | — | restart the packet engine alone. arm64 only; MIPS answers 501, reboot instead |

### Bypass and port speed (MIPS only)

`data` is `1` (bypass) / `0` (normal) on the G8S and the T12S, and `7` (bypass) / `9` (normal) on the G8. The status calls answer with the same values.

| Call | Method | Level | Parameters | What it does |
|---|---|---|---|---|
| `/grism/task/get_g8s_hwbypass1_status`<br>`/grism/task/get_g8s_hwbypass2_status` | GET | view | — | G8S: pair 1 (P0/P1), pair 2 (P4/P5) |
| `/grism/task/set_g8s_hwbypass1_mode`<br>`/grism/task/set_g8s_hwbypass2_mode` | POST | operator | form `data` | |
| `/grism/task/get_t12s_hwbypass1_status`<br>`/grism/task/get_t12s_hwbypass2_status` | GET | view | — | T12S: pair 1 (P8/P9), pair 2 (P10/P11) |
| `/grism/task/set_t12s_hwbypass1_mode`<br>`/grism/task/set_t12s_hwbypass2_mode` | POST | operator | form `data` | |
| `/grism/task/get_hwbypass_status` | GET | view | — | G8: P6/P7 |
| `/grism/task/set_hwbypass_mode` | POST | operator | form `data` | |
| `/grism/task/set_t12s_speed` | POST | config | form `qlm5_6` (P0–P3), `qlm3` (P4–P7), `qlm2` (P8–P11), each `1000` or `10000` | T12S port speed, four ports a group; **reboots the device** |
| `/grism/task/set_im_speed` | POST | config | form: each group's name = `1000` or `10000` | port speed on the T20 family; **reboots the device** |

### The front switch (arm64 only, and only the Q16)

**Every write restarts the switch service: about twenty seconds with every port down.**

| Call | Method | Level | Parameters | What it does |
|---|---|---|---|---|
| `/grism/task/get_switch_interface` | GET | view | — | each port: enabled, link, speed, FEC (`fec` as set, `fec_oper` as run), `state` (the switch's port state; `Reset` = not built), `fec_support` (the FEC this speed can run) and `fec_support_by_speed`, transceiver details; the top-level `active` is the file the switch reads (`normal.config`, `custom.config` or a preset) |
| `/grism/task/set_switch_interface` | POST | config | JSON: the ports' settings | edit the normal configuration port by port; a FEC the speed cannot run (FC at 100G, say) answers 400, nothing written, the switch not restarted; 409 while the switch reads a file other than `normal.config` (switch first with `set_cpss_config_default`), since a write would change nothing |
| `/grism/task/get_switch_interface_grisma` | GET | view | — | the mode with a GRISM-A (Q16 only): `supported`, `active`, the links in force `trunks`, the ports a link can go in `cages`, and the two GRISM-A accounts `servers` (never a password; `password` says whether there is one). With `?state=1` also `state`: `ports`, the switch's own port of each link (`link`, `speed`, `state`), and `servers`, for each GRISM-A `say` (`ok`, `off` not asked, `silent` no answer, `refused` the account) and `ports` (each port's [enabled, link, speed now in Mbps]); an answer is kept for 8 seconds |
| `/grism/task/set_switch_interface_grisma` | POST | config | JSON: `trunks`, one or two `{port, speed, fec, vlan, ports, use}` (`ports` is the in of the GRISM-A's `extend_grism`, `vlan` its first VLAN, `use` the ports wanted, all when left out); `servers` `{ga1: {ip, user, passhash, interval}}` optional (`ip` and `user` both empty: link states are not asked for); `enable: false` goes back to the normal mode; `preview: true` only says what would change | sets the switch, the V ports, the VLANs of the box's own ports and the switch mapping, and restarts the switch (the packet engine too when V ports come or go); neither restarts when only the GRISM-A's address, account or poll interval changes. Answers `add` `drop` `move` `used` `engine` `switch`; 409 with nothing written when a run.xml names a V port that would go |
| `/grism/task/get_switch_interface_custom` | GET | view | — | text: the custom configuration |
| `/grism/task/submit_switch_interface_custom` | POST | config | the body is the configuration | write the custom configuration; 409 while the switch reads a file other than `custom.config` |
| `/grism/task/get_cpss_config_list` | GET | view | — | the configurations there are (`normal.config`, `custom.config` and the presets), and which is in use |
| `/grism/task/get_cpss_config` | GET | view | `path` | text: one configuration |
| `/grism/task/submit_cpss_config` | POST | config | form `path` `data` | write one configuration (no restart) |
| `/grism/task/set_cpss_config_default` | GET | config | `path` | switch to another configuration |
| `/grism/task/get_cpss_service` | GET | view | — | whether the switch service is running; `config` is the file it reads, `configured` the mode the device's settings (`switch_interface`) record -- the two can differ, and the page goes by the first |
| `/grism/task/set_cpss_restart` | POST | config | — | restart the switch service by hand |
| `/grism/task/get_cpss_status` | GET | view | — | text: the switch's port status |
| `/grism/task/get_cpss_statistics` | GET | view | — | text: the switch's port counters |

## Things one does often

### Change one setting

`submit_config` takes a `<configSet>` holding only what is to change. The names are those of `args` in what `get_config` returns; `get_config_xml` shows how the whole of it is written.

```python
g.post_form("/grism/task/submit_config",
            data='<configSet reboot="no"><args><hostname>GRISM-LAB</hostname></args></configSet>')
```

Most settings take effect at once. One that changes how memory is laid out -- the size of a table, say -- only takes proper effect after a reboot: set `reboot` to `yes`, or call `reboot` afterwards.

A port's attributes go as `<interfaces><ports><find name="P0">…</find></ports></interfaces>`: `description`, `enable` and, since engines 2.11.44 / 2.9.47, `side` -- `wan`, `lan` or empty -- which the country statistics go by to tell a flow's local end from its remote one; a change reloads the engine configuration. The local networks are `<args><countryLocalNetworks>10.0.0.0/8, 203.0.113.0/24</countryLocalNetworks></args>`; an empty element clears them, and from engines 2.11.63 / 2.9.78 IPv6 addresses and networks are taken too.

### Change the configuration with a token: validate, trace, then commit-confirm

```bash
T="Authorization: Bearer gpx_…"
# 1. which ports and fields this device has
curl -k -H "$T" $GRISM/grism/task/get_capabilities | jq '.ports[].name, .fields | length'
# 2. check the new configuration without applying it
curl -k -H "$T" --data-urlencode "data@new-run.xml" $GRISM/grism/task/validate | jq '.valid, .problems'
# 3. where a packet would go under it (data= names the candidate; without it, the running one)
curl -k -H "$T" --data-urlencode "data@new-run.xml" --data-urlencode "in=P1" --data-urlencode "src=10.1.1.5" \
     --data-urlencode "dst=8.8.8.8" --data-urlencode "proto=udp" --data-urlencode "dport=53" $GRISM/grism/task/trace | jq '.paths'
# 4. submit; it rolls back by itself unless confirmed within 60 s
curl -k -H "$T" --data-urlencode "data@new-run.xml" --data-urlencode "filename=run.xml" --data-urlencode "confirm=60" $GRISM/grism/task/submitxml
# 5. counters and reachability look right: keep it
curl -k -H "$T" -X POST $GRISM/grism/task/confirm_submit
```

### Load filters and chains, and read what they matched

| | `submitxml` | `submit_instant` |
|---|---|---|
| Effect | replaces `run.xml`: the device's configuration | loaded beside the configuration |
| After a reboot | still there | gone |
| For | the real thing | a test, a capture, something temporary |

```python
run = '''<run>
  <filter id="7001" name="dns" sessionBase="no">
    <or><find name="udp.dstport" relation="==" content="53" /></or>
  </filter>
  <chain><in>P0</in><fid>F7001</fid><out>0</out></chain>
</run>'''
g.post_form("/grism/task/submit_instant", data=run)        # in addition; <out>0</out> counts without forwarding

for f in g.get_json("/grism/task/get_filter_counter")["filter_counter"]:
    print(f["id"], f["try_count"], f["matched_count"], f["matched_per_second"])

g.post_form("/grism/task/submit_instant", data="<run></run>")   # take the addition out again
```

With `submit_instant`, give the filters ids the device is not already using (`get_running` shows what it has). After a submit, poll `get_status` until `loading` is `false` again.

### Query the MEC mapping table

The table can run to hundreds of thousands of rows: page through it.

| Parameter | Meaning |
|---|---|
| `offset`, `limit` | the page; 200 rows or fewer is a good size |
| `ue-ipv4` | one address or network only (`10.45.0.0/16`); `all` lists the rows whose UE address is not known yet as well |
| `max-idle` | only rows idle for no longer than this many seconds; with `great-than=1` the other way round, only those idle for longer |
| `sort`, `order` | the column to order by (`ue-ipv4` `idle` `ul-bytes` `dl-bytes` `ul-packets` `dl-packets`) and `asc` / `desc` |

```python
page = g.get_json("/grism/task/get_s1ap_items", offset=0, limit=200,
                  **{"ue-ipv4": "10.45.0.0/16", "sort": "dl-bytes", "order": "desc"})
print(page["s1ap_items_count"])        # [rows now, capacity]
print(page["s1ap_items_matched"])      # rows that pass the filters, for working out the number of pages
for row in page["s1ap_items"]:
    print(row["ue-ipv4"], row["cellid"], row["ran-ipv4"], row["idle"], row["ul-bytes"], row["dl-bytes"])
```

The answer also carries `s1ap_items_teid_count` and `s1ap_items_sip_count`: `[used, capacity]` of the TEID index and of the UE-address index.

### Download a capture

```python
files = json.loads(g.post_form("/grism/task/get_storage_file_list", name="H1", dir="out"))["file_list"]
data = g.get("/grism/task/download_storage_file", name="H1", dir="out", filename="capture.pcap")
```

A capture still being written has a name ending in `.tmp`; with `offset` (the bytes already read) only what was added since comes back.

### Upload a pcap, update the firmware

```bash
# a pcap: where it goes is in the query string
curl -k -b cookie.txt -F file=@sample.pcap \
     "$GRISM/grism/task/upload_pcap_file?storage=H1&dir=in&name=sample.pcap"

# firmware: the file is grism-bin.tgz, or grism-bin followed by the model and version (grism-bin-T12S.tgz,
# grism-bin-T12S-MEC-6.6.261120.1.tgz; pywww before 1.50.22 / 1.48.22 takes only the first two forms, no dots
# in the version), and the model inside it must be this device's
curl -k -b cookie.txt -F file=@grism-bin.tgz $GRISM/grism/task/update
```

Once uploaded, the device applies the image by itself: a MIPS model reboots, an arm64 model restarts the services concerned.

## Things to mind

- **Calls that interrupt traffic**: `reboot`, `halt`, `restore`, `update`, the port-speed calls, and every write to the switch on a Q16. `submitxml` and `submit_instant` reload the configuration.
- **The clearing calls are GETs** (`clear_counters`, `clear_s1ap_tables`, `del_running`…): keep crawlers and link pre-fetchers away from a signed-in session.
- `get_statistics_json` is a large answer; poll `get_lite_statistics_json` when polling often.
- With a large MEC table, every `get_s1ap_items` call walks the whole table, about 0.3 s a call: do not sweep the table in very small pages.
