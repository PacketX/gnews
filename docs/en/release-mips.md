# GRISM MIPS64 line (6.x) release notes

The MIPS64 models: G8S, G8, T12S, T20, F2T12, F4T4 and their MEC variants. The ARM64 models' notes are [here](/en/release-dpdk.md).

## GRISM-6.6.261231.1
\- function added \-
- the settings page has a search (Ctrl+K)
- SNMP: CPU, memory and disk use, and the state of fans and power supplies
- the TLS log can name the key exchange, and records IPsec's IKE negotiation
- the traffic page marks a port's WAN / LAN side and the LOOP ports

\- bug fixed \-
- firewall syslog block (grism_syslogd): a burst of block records no longer piles up, and a full block table no longer slows forwarding
- fix memory use growing over time with the firewall block in use or with frequent queries
- fix the country statistics and NetFlow possibly standing still after a capture file was replayed
- fix downloads of larger files breaking off after an update
- fix the state shown for heartbeat targets when another one is switched off
- fix the SNMP objects for fan and temperature alerts not following the actual state on some models
- fix the country statistics and NetFlow counting fewer packets than the ports
- fix the ports' counters not going back to zero when the counters are cleared

\- item changed \-
- the default configuration leaves the LOOP ports' description empty; one that is set is kept at an update
- the country traffic page's Chinese name is 國別流量


## GRISM-6.6.261223.1
\- function added \-
- the country statistics and the country filter (country.iso_code) cover IPv6 connections
- country lists are updated live, without a reload of the configuration
- a new country database is taken without restarting the packet engine
- the overview says what the configuration does from its rules, each sentence with the rows it comes from
- the rules table points out rules that are never reached
- a configuration whose chains use a filter that does not exist is refused with the reason, the running one stays as it is
- a filter condition can have an id (optional)

\- bug fixed \-
- fix the results of a country filter on NetFlow and flow syslog
- fix the ids of filter conditions being lost when a configuration was edited on the web page
- fix pages moving sideways when switching between them; error messages are in the page's language

\- item changed \-
- the country filter now matches IPv6 packets too: where country rules are in use, check first that they are meant for IPv6 traffic as well
- the top menu is two rows that stay in place; the overview's rules tables are one per chain


## GRISM-6.6.261220.1
\- bug fixed \-
- fix the direction of some connections possibly being the wrong way round in NetFlow and the connection statistics


## GRISM-6.6.261217.1
\- function added \-
- the device keeps the firmware it was updated with, and goes back to the earlier one from Settings → System → Firmware (from the next update after this one on)
- the traffic by country can be limited to chosen ports, so that traffic seen on several ports is counted once
- the MIB file can be downloaded from the SNMP settings

\- bug fixed \-
- fix the GRISM part of SNMP possibly not answering any more after a slow answer

\- item changed \-
- a new certificate and root certificate for the device's web pages; where a browser imported the old root, remove it and import the new one


## GRISM-6.6.261210.1
\- function added \-
- the chains tab gains a rules-table view in which the chains are edited as rule tables (in place of the ACL module's tab)
- packet handling opens run1..run15.xml as well as run.xml, and the menu beside Load from device adds, uploads, downloads and deletes them; the filters of the other files can be viewed in place
- a search of the packet-handling configuration (Ctrl+K): where a port, a filter, an output or an IP address appears
- Settings → System sets the storages, a disk or an NFS share, with a trial before it is applied
- alerts by e-mail, under Settings → Alerts
- the system log gains Events and Audit views: events filtered by level, source and time with repeats merged; the audit trail keeps every sign-in and change on the device's disk
- the system log is also kept on the device's disk every 30 seconds, and outlives a reboot or a power cut
- the capture page remembers the interfaces, filter, storage and folder chosen last
- storages take NFS v4.0

\- bug fixed \-
- fix an output's bandwidth limits (minbps / maxbps) not taking proper effect
- fix a configuration sent while another was loading possibly not taking effect for a while
- fix accounts coming out of a firmware update or a restore as administrators
- fix the storage list not showing while a network storage does not answer
- fix captures and log files not downloading through GRISM Manager; the Overview's rules table reads better

\- item changed \-
- the CPU alert is the packet engine's CPU usage
- the web service runs as an unprivileged account and the account files are root's alone; settings and logs survive a power cut better
- fewer, shorter system log lines, and a faster system log page with a large log
- fewer needless reads and writes of the device's built-in storage
- one complete image per model: an online update also refreshes the system components, and the SSH configuration files go back to their defaults


## GRISM-6.6.261205.1
\- function added \-
- ACL rule tables module: applied under Settings → Modules, the packet-handling page gains an ACL tab that reads the existing chains as one rule table per ingress (top to bottom, first match wins); conditions, actions and filters are edited in place, rows dragged into order, with undo and an apply that rolls back unless confirmed in time
- the Overview shows the filters and chains as rule tables and marks the rules nothing can reach; with no session the sign-in dialog opens by itself
- firewall syslog blocking: Settings → Services sets it on, its UDP port, its filter and the hold time; Traffic gains a Blocked page with search and paging
- SNMPv3 users and passwords are set on the SNMP page and kept across a firmware update
- Export → other config files takes an upload, a large list sent streamed
- a filter step in the chain editor takes a note
- Xtunnel interfaces are set under Settings → System

\- bug fixed \-
- fix a whole configuration failing to load when an entry of a large list held a line break; the configuration check points such entries out beforehand
- fix comments inside filters and chains being lost when the configuration was submitted from the web page

\- item changed \-
- SNMP write access is off by default (no writable community, no packetxsnmp-w user)
- the matched-packet syslog sends one line per connection per interval (60 s by default) with a repeat count; blocked= is an option, off by default, set with the matched collectors under Settings → Logging
- firewall syslog blocking (grism_syslogd) reads the FortiGate format; a full block table replaces the entry expiring soonest and says to enlarge it


## GRISM-6.6.261125.2
\- bug fixed \-
- fix the firmware update page: it could report the update complete while the device was only about to reboot, and the sign-out when the device came back hid the result

\- MEC \-
- MEC breakout module: the rules table takes 36 rows, up from 12


## GRISM-6.6.261125.1
\- bug fixed \-
- fix the online update: the install could be started before the download was complete (and then did nothing), and a first download could be reported as making no progress

\- MEC \-
- MEC breakout module: with several edge ports, each edge port accepts the downlink of its own UE ranges only


## GRISM-6.6.261124.8
\- function added \-
- a firmware update accepts an upload named with the model and version (grism-bin-T12S-MEC-6.6.261124.1.tgz), no renaming needed

\- bug fixed \-
- fix the packet engine possibly stopping when a filter query (a management interface's bypass filter, the Studio's filter counters page) coincided with a configuration submit (reload)
- fix a capture to one storage landing on the other when two storages are enabled

\- item changed \-
- nginx 1.30.7, for a known weakness that could loop a worker reading a request body over TLS 1.3

\- MEC \-
- MEC breakout module: applied under Settings → Modules, the packet-handling page gains a MEC tab where one table of rules generates the whole MEC configuration -- each row its conditions (UE address ranges, destinations, cells, SPIDs, several values each) and its action (break out to an edge / drop / to the core / UE to UE), top to bottom, first match wins, everything else to the core
- rules may use several edge ports, a gateway by IP or MAC, an open edge without a UE range (told by SPID or cell), edge-side hosts never answered for by ARP, and UE-to-UE traffic turned straight around without the edge
- the edge's ARP is answered only while the RAN-side port has link; the hand-written configuration an apply replaces is kept as a snapshot; the generated XML and the settings it would change can be previewed first
- the cell and SPID fields offer the values the device has actually seen
- a 5G UE's cell is learned from every NGAP message that carries the location (InitialUEMessage, UplinkNASTransport, UEContextModificationResponse, LocationReport, RRCInactiveTransitionReport, the location in PDUSessionResourceModify); 4G learns it from UplinkNASTransport too, so a UE attached before the device was switched on gets its cell
- fix the cell reading 0 when the AMF has two N2 addresses and uplink and downlink take different ones: the base station is keyed by its own address (verified on live-network captures)


## GRISM-6.6.261111.1
\- function added \-
- traffic by country can count the remote end alone: give the ports a WAN/LAN side (Settings → Interfaces) or list the local networks (Settings → Packet handling → Flow tracking) and each flow counts once, under the country of its remote end, with inbound / outbound and flow counts; with nothing set it counts both ends as before
- the country statistics can be cleared on their own, leaving the other counters alone
- a factory reset can keep the management interfaces' addresses (Settings → Backup & restore, on by default)
- the settings page explains what each of the four account levels may do

\- bug fixed \-
- fix ports going missing or swapped after a factory reset of a T12S with a 1G port group
- fix a configuration parse failure being logged at every boot after a factory reset
- fix one failed query of the packet engine being logged at boot

\- item changed \-
- the raw configuration XML lists each port's WAN/LAN side and the local networks


## GRISM-6.6.261104.3
\- function added \-
- live loading of big filter lists is on by default (Settings → Packet handling → Live filter updates), and IPv4 CIDR and IPv6 lists load live too instead of through a full reload; a filter taken out of a list file is removed with the file's next load
- a new alert, Filter list not applied: raised when a list fails to load, cleared by its next successful load (Settings → Alerts)
- the filters and chains pages list the filters the device runs that this configuration does not define (live-loaded lists and the like), and a chain can reference them

\- bug fixed \-
- improve the stability and memory use of loading and updating big filter lists; one that does not fit keeps the list in use, and the system log says so
- fix the GRISM ports' SNMP ifIndex shifting after a management interface re-registers
- fix the SNMP sub-agent exiting on a query that takes too long
- fix packet processing stopping when a setting is changed while a replay or the traffic generator is running

\- item changed \-
- system components updated: OpenSSL 3.5.9, nginx 1.30.6, Python 3.11.13, OpenSSH 10.6p1, installed by every firmware update (before, only by a first install); the update file is bigger and the update takes longer


## GRISM-6.6.261029.1
\- function added \-
- an automation interface: API tokens, configuration validation and path tracing, a submit that rolls back unless confirmed in time, a device capability query, an event feed and webhooks (Settings → API tokens / Webhooks)
- a replay input takes a speed ratio, playing a capture at a multiple of its own pace

\- MEC \-
- the table follows the UE's internet bearer / PDU session: on 4G it is learned when the internet bearer is not E-RAB 5, and IMS and voice bearers are no longer taken for it; on 5G an IMS session (by 5QI) is passed over
- 5G PDU session modify (PDUSessionResourceModify and ModifyIndication) is parsed: when a session's tunnel moves, breakout follows the new one
- a UE with several PDU sessions keeps its internet session's tunnels and cell across a handover (Xn / N2)
- E-RAB release and PDU session release are parsed: when the internet bearer / session is released its entry goes with it, and one set up again uses its new tunnel
- SCTP fragments are reassembled per association, stream and sequence number: base stations sending fragmented messages with the same sequence number at once no longer disturb each other
- handover is more reliable under load: a request and its acknowledge arriving together are no longer lost
- fix s1apItemsAllowIp stopping the packet engine when set to one address, and /0 matching only the network address
- verified by replaying live signalling of two operator networks (about 3 hours each); 4G S1 handover verified; a T12S-MEC takes about 1 million S1AP packets a second without loss; 100,000 sessions set up and released over and over under uplink traffic, the table and its indexes reclaimed exactly


## GRISM-6.6.261016.1
\- function added \-
- Allow Local Login Hosts: while TACACS+ / RADIUS is on, sign-ins from the listed addresses use the local accounts (Settings → Login authentication)
- System log shows the older log files, and all of them can be downloaded as one zip
- an alert on the MEC table's fill, raised at 95% (Settings → Alerts)

\- bug fixed \-
- fix a regex filter with syntax the engine does not take affecting other filters, or stopping the packet engine
- fix clearing a management interface's gateway not taking effect
- fix the watcher exiting when a bypass filter is set
- fix traffic counters occasionally under-counting on several cores

\- item changed \-
- the traffic statistics API needs a sign-in
- the system log records the address a request really came from

\- MEC \-
- the table's three indexes (uplink TEID, UE address, AMF/MME UE id) are buckets that delete: a session that is released, evicted or idle-cleared takes its index entries with it, a lookup costs the same at any fill, and a nearly full table no longer stalls packet processing (it used to cost 2.8 µs a packet above 90% and fall to a few hundred packets a second near full)
- the UE-address and TEID indexes are at least twice the table; a smaller setting is raised automatically
- a better bucket hash for the table's nodes: UEs numbered in step by the AMF and a base station no longer land in one bucket (1000 of them used to keep 100)
- the cell and UE-id mapping carries the base station's address: several base stations each numbering from 1 no longer overwrite each other
- handover (Xn path switch and N2) keeps the base station's address and the cell; 5G now parses HandoverNotify and the location in PathSwitchRequest; a 5G path switch no longer leaves cell 0
- a UE's second bearer / PDU session keeps its tunnel and address alongside the first
- new setting nrCellIdentityBits: how many high bits of the NR Cell Identity make the 5G cell id, 26 by default (Settings → MEC)
- when a downlink GTP wrap finds no session for its destination, the system log says how many and which addresses, once a minute
- with s1apItemsUpdateLog on and a syslog target of type mec, every change of the table is sent (for debugging)
- verified with 900 UEs, ~400 Mbps and the table at 90%: handover, SCTP-fragmented signalling and heavy session churn


## GRISM-6.6.261008.4
\- function added \-
- alerts on CPU, memory, disks, temperatures, fans, services and the packet engine (Settings → Alerts)
- alerts can be sent as SNMP traps and to syslog
- four account levels: view, operator, config and admin (Settings → Login authentication)

\- bug fixed \-
- fix SNMP traps not being sent
- fix the manual SSH component update failing

\- item changed \-
- OpenSSH updated to 10.6p1
- Settings shows the login authentication in use and when settings are being applied
- the SNMP system notification service can be switched in Settings → Services, off by default
- System status is lighter to read, and lists each disk once


## GRISM-6.6.261007.5
\- function added \-
- the MEC table shows each UE's uplink and downlink traffic, and sorts by clicking a column
- the management services can be limited to allowed IPs (Settings → Services)
- System status shows the main current settings
- the system log can be cleared
- replayPcap plays nanosecond-resolution pcaps

\- bug fixed \-
- fix occasional JA4 calculation errors
- fix a packet replay issue
- improve the stability of uploading large pcap files

\- item changed \-
- a pcap upload checks the free space first and shows its progress
- replayPcap logs which file it is playing
- display improvements on the export page and the MEC table


## GRISM-6.6.261005.6
\- function added \-
- TLS filters and JA4 for QUIC connections (Settings → packet processing, off by default)
- traffic-gen can run for a set duration
- replayPcap can pick several files at once

\- bug fixed \-
- fix JA4 calculation issues
- improve the stability of loading and updating big filter lists
- fix some settings not taking effect after being changed
- fix a packet replay issue

\- item changed \-
- improve how ports are shown and picked
- the flow table size settings show how many sessions they hold
- usability improvements on the export and packet-processing pages


## GRISM-6.6.261001.2
\- bug fixed \-
- fix the firmware update overlay reporting "complete" about a second after it was submitted, skipping the rebooting and back-online phases; most visible on the MIPS64 line
- fix core dumps being pruned only when the web UI listed them; they are pruned at startup as well now
- fix the overview's chain diagram stacking its output ports on top of each other
- fix a long ingress port list overflowing its node on the chain canvas
- fix several port pickers not showing the port descriptions (deduplication, SD-WAN, heartbeat, log exporters, filter conditions, simulator)
- tidy the filters page layout when no filter is defined

\- item changed \-
- the session TCP/UDP port tables now say they count ports below 1024 only
- the export page keeps 10 pre-submit snapshots instead of 5


## GRISM-6.6.260930.4
\- function added \-
- new web interface, GRISM Studio: edit the packet pipeline visually, simulate a packet's path before submitting, live traffic and system status, configuration diff and rollback; English/Chinese, light/dark
- packet capture now shows decoded packets as they are recorded
- crash debugging: core dumps can be collected and downloaded from the web UI for analysis
- filters accept nested expressions (and/or/not, several levels deep)
- new TLS JA4/JA4S filter fields
- new S1AP/NGAP cellid support
- service management: report each service's version, start and stop services
- sshd and the country database can be updated on their own, without a full firmware update
- statistics counters and sessions are kept across a configuration reload
- web idle logout raised from 10 to 30 minutes

\- bug fixed \-
- fix inner packets of VXLAN/GRE tunnels not being parsed on non-correlation ports, which silently disabled filters written against inner fields
- fix inner packets not being parsed on a LOOP ingress
- fix the packet engine possibly dying after a configuration submit
- fix the wrong VLAN counter being used for a QinQ output
- fix filter "and" condition evaluation
- fix syslog filters not accepting the new expression form
- fix login account privilege handling
- fix an update check failing without saying why


## GRISM-6.5.260715
\- function added \-
- more management interface settings
- add get dns qry name resp table dev api support

\- bug fixed \-
- fix config set issue
- fix country iso counter issue
- fix filter matchResult issue


## GRISM-6.5.260612
\- bug fixed \-
- fix dns name parsing issue


## GRISM-6.5.260601
\- function added \-
- add dns dynamic update parsing and syslog support
- add dns opcode, rcode, remove dtype_num fields syslog support
- add management link status filter for HA support
- add grism xml chain in/out vlan tagging/stripping attribute support
- add web service 10 minutes session timeout support
- add vxlan strip data to packet tail and tag back to packet head support
- add web GRISM XML delete run1-9 xml support

\- bug fixed \-
- remove ssh dsa type key generate for G8s seldomly boot very slow


## GRISM-6.5.260320
\- function added \-
- add management1 support

\- bug fixed \-
- fix packet duplication issue for modify tcp mss field
- fix G8s(KOB3410) hardware phy port init issue


## GRISM-6.5.260123
\- function added \-
- add hostname and lldpd support

\- bug fixed \-
- fix pcap replay MAX files
- fix get l2gre/vxlan correlation table failure
- fix l2gre and vxlan l2broadcast
- fix broadcast tunnel packet with vlan
- fix console login message repeating
- fix dns query type log


## GRISM-6.5.251230
\- function added \-
- add management mac address get
- add num of runX.gdp to 16

\- bug fixed \-
- fix decrypt function
- fix traffic-gen function
- fix sshd session link path error on first install


## GRISM-6.5.251107
\- bug fixed \-
- fix L3/L4 IP/TCP/UDP packet error check handle


## GRISM-6.5.251029
\- function added \-
- upgrade sshd to 10.2p1 for security issue
- update dbip country mmdb to 2025-10


## GRISM-6.4.250911
\- bug fixed \-
- fix www service instability


## GRISM-6.4.250731
\- function added \-
- add netflow counter and eps support
- add interface ifidx support for netflow and statistics


## GRISM-6.3.250714
\- function added \-
- simplify XML save load function
- enhance GRISM-A heartbeat detect and switch XML config
- add netflow packet length statistics choice to use ip header length

\- bug fixed \-
- fix google chrome (version 138) view issue


## GRISM-6.2.250502
\- function added \-
- GRISM-A heartbeat submit function support
- add gtpc log ipv6 prefix support 

\- bug fixed \-
- fix vxlan change client port issue
- fix web service security issue
- fix G8s bypass init issue


## GRISM-6.1.250327
\- function added \-
- add ja4 ja4s support
- add matched syslog blocked=yes/no string
- fix security issues


## GRISM-5.5.250317
\- function added \-
- upgrade sshd to 9.9p2


## GRISM-6.0.250310
\- function added \-
- upgrade sshd to 9.9p2
- add DNS over TCP support
- add dns client query per second (QPS) syslog support


## GRISM-5.10.250224
\- function added \-
- add syslog, dpilog, netflow and interface description setting without interrupt system
- add tacacs+ admin(15)/guest(1) priv support
- add more GTP-C syslog support
- add GRISM monitor other GRISM port support
- add hide runX.xml from UI support
- add encapsulation Encrypt Key timeout support
- add flowv6 filter support

\- bug fixed \-
- fix gtp-c v1,v2 parsing issue
- fix grism xml memory usage for hash table issue
- fix find type issue if unsupport type parsed


## GRISM-5.5.250206
\- function added \-
- upgrade sshd to 9.8p1
- fix security issues


## GRISM-5.9.250114
\- function added \-
- add G8 hardware iptables support
- update dbip country mmdb to 2024-12
- add netflow v9 gtp/gre/vxlan tunnel outer ip

\- bug fixed \-
- fix RAN-UE-NGAP-ID integer range issue
- fix NGAP transportLayerAddress ipv6 parsing issue


## GRISM-5.5.250114
\- bug fixed \-
- fix RAN-UE-NGAP-ID integer range issue
- fix NGAP transportLayerAddress ipv6 parsing issue


## GRISM-5.9.241104
\- function added \-
- add more DPI function support
- add syslogd more rotated logs to keep
- add global time zone setting support

\- bug fixed \-
- icmp heartbeat vlan support
- fix arp table recording
- fix www service issue


## GRISM-5.8.241004
\- function added \-
- nginx configuration enhancement
- set xmlrpc service default localhost for security issue

\- bug fixed \-
- fix 25G/10G link status issue for Q4T4


## GRISM-5.8.240730
\- function added \-
- add Country Statistics support
- upgrade openssh to 9.8p1
- add ssl dpi ja3s syslog support
- add dns query name filter default case insensitive support
- add tcp segments reassembled support for only ssl protocol and two segments maximum
- add G8S/T12S/T12/T20(F2T12,F4T4,Q4T4) iptables support for icmp type timestamp request/reply block (linux kernel reinstall needed)
- add web console DEV API page support
- add web console Flow page hardware bypass/heartbeat port status support


## GRISM-5.7.240603
\- function added \-
- add model Q4T4 build support

\- bug fixed \-
- fix modify_tcp_syn_mss issue
- fix gre correlation tunnel issue


## GRISM-5.7.240529
\- function added \-
- vxlan breakout enhancement for working with MEC [MEC+VXLAN Breakout](https://packetx.gitbook.io/grism-xml/docs/mec+vxlan-breakout)
- add more heartbeat bypass detail logs

\- bug fixed \-
- fix netflow v10 uptime issue
- fix vxlan/gre correlation tunnel issue


## GRISM-5.6.240423
\- function added \-
- deduplication specific ports (include LOOP ports)
- adjust KOB3410 (G8S) fan default speed to 50%


## GRISM-5.6.240418
\- function added \-
- upgrade sshd to 9.7p1
- remove ChaCha20-Poly1305 algorithm from ssh


## GRISM-5.5.240418
\- function added \-
- upgrade sshd to 9.7p1
- remove ChaCha20-Poly1305 algorithm from ssh


## GRISM-5.6.240412
\- function added \-
- add modify source/destination port
- add output type TCP Reset support
- add T12S hardware(KOB3400) smart fan control support
- more general using for icmp heartbeat function


## GRISM-5.6.240320
\- function added \-
- add Statistics -> Service support
- add T12S/G8S Configuration -> Interface port mapping device picture support
- add [detect if destination IP is NOT in the DNS Response IP Table](https://packetx.gitbook.io/grism-xml/docs/detect-if-dstination-ip-not-in-dns-response-ip-table)


## GRISM-5.6.240201
\- function added \-
- add online update version check, download and upgrade


## GRISM-5.5.240122
\- function added \-
- nginx configuration enhancement


## GRISM-5.5.240108
\- function added \-
- add [NAT](https://packetx.gitbook.io/grism-xml/docs/l3nat_breakout) support
- add [mec.js](https://packetx.gitbook.io/grism-xml/reference/mec.js) support to simplify GRISM XML for MEC
- add ICMP reply support
- add ICMP type, code filter
- add [action arp reply / icmp reply / icmp reply fragment need](https://packetx.gitbook.io/grism-xml/readme/action#less-than-arp_reply_default_mac-greater-than) tag support
- add arp_srcip output support for arp dest mac
- modify Country Codes filter add block if empty parameter
- add Status -> Process core process status display
- add syslog alert if core process crash


## GRISM-5.4.231214
\- function added \-
- add dns.a filter matched log dns_query_name field
- add nvme driver for IM8724 model to add NVME ssd support
- change product logo
- add Hard disk write throughput display at Flow page
- enhance snort rule to filter gadget

\- bug fixed \-
- more stable for extreme s1ap streamming test
- more stable for write pcap files
- fix T12s bypass interface crc error happen occasionally
- fix delete VPorts issue


## GRISM-5.4.231020
\- function added \-
- l2gre, vxlan mapping table filter support
- enhance replay pcap speed and more stable
- ICMP heartbeat support

\- bug fixed \-
- SCTP reconstruct function crash at CN73xx in one day and CN78xx in two weeks
- fix System->Status Time Zone issue
- fixed www add user allow duplicate


## GRISM-5.3.230918
\- bug fixed \-
- fix System->Status Time Zone issue


## GRISM-5.4.230908
\- bug fixed \-
- CPU issue when non-MEC device try cron to clear s1ap table items (defult every monday 02:00 am)


## GRISM-5.4.230825
\- function added \-
- add pcap file upload for pcap replay function support
- add pcapng format and Linux cooked captured v1 layer for pcap replay function support
- add syslog daemon default enable support
- add G8S Bypass WDT function support
- add clear filter counter for clear lite counter api support


## GRISM-5.3.230824
\- function added \-
- restore password after upgrade firmware

\- bug fixed \-
- fix SCTP Reconstruct memory issue


## GRISM-5.3.230814
\- function added \-
- ssh upgrade from 8.6p1 to 9.4p1
- nginx configuration enhancement


## GRISM-5.3.230804
\- function added \-
- add snmp get Fan Fault and Temperature overheat
- disable system status syslog alert function which default enable since 5.2 but now is useless


## GRISM-5.3.230719
\- function added \-
- add [filter](https://packetx.gitbook.io/grism-xml/readme/filter) start, position, within and mpslog parameters support
- add http.host and http.request.uri filter support
- add ssl.ja3s_digest filter support
- add MEC cron to clear s1ap table items which idle time over max
- add matched per second support for counter and syslog alert
- add MEC Mapping <=, > filter and clear idle data support


## GRISM-5.2.230615
\- function added \-
- MEC mec.mapping.ue.ipv4.connected filter support for trigger core paging issue
- System Status Temperature/Fan support
- Syslog alert boot/Link status/Temperature/Fan/CPU usage/ support

\- bug fixed \-
- MEC CELL-ID field parsing issue


## GRISM-5.1.230517
\- function added \-
- add PLMN ID, CELL ID, SPID columns to MEC Mapping
- add MEC gtp.data.by.s1ap.CellIdentity, gtp.data.by.s1ap.SubscriberProfileIDforRFP filters
- add In-Tunnel L2MPLS/MPLS in UDP/GRE
- add output/action striping mpls-in-gre xml support
- add output tagging vxlan xml support [VXLAN breakout](https://packetx.gitbook.io/grism-xml/docs/vxlan-breakout)


## GRISM-5.0.230330
\- function added \-
- 5.0 and later drop CN68XX CPU support (models T2G8, T16, T32)
- add Storage page: mounted filesystems and mount settings
- mount usb file systems automatically
- add G8S model support, 8x1G with two bypass pairs
- add source mac, dest mac support to traffic-gen
- add output dns_response_ipv6 xml support
- Memory Usage now reports available instead of free
- add SOA and TXT formats to the dns log
- https service now goes through the nginx proxy
- replace python2 with python3 for performance and stability
- add SCTP DATA chunk packet reassembly
- dnslog/httplog/ssllog client/server ipv6 support

\- bug fixed \-
- fix input bytes accounting error on CN71XX


## GRISM-4.8.230103
\- function added \-
- add T12S Hardware model support
  - 12 10G ports, includes two pairs of 10G Hardware Bypass modules
- add \<output\>\<tagging\> l2gre support, see [L2 GRE Breakout](https://packetx.gitbook.io/grism-xml/docs/l2-gre-breakout)
- add Help -> User Manual [GRISM XML](https://packetx.gitbook.io/grism-xml)
- Pcap Replay/Traffic Generate/Packet Snapshot pages offer a stop function and the GRISM XML they generate
- add filter -> find arp.request.sender.ip


## GRISM-4.7.221122
\- enhancement \-
* more suitable hash table collision method for MEC s1ap/ngap record mapping


## GRISM-4.7.221116
\- bug fixed \-
* fix MEC Handover issue 


## GRISM-4.6.221101
\- function added \-
* add output xml nvgre_sip, nvgre_dmac, nvgre_type, so a GRE Tunnel can be sent without an interface source IP; type may be eth or ip

\- bug fixed \-
* Web Console no longer preloads run1-run9 xml and js, which failed to load when large


## GRISM-4.5.221022
\- function added \-
* Web Console supports editing multiple GRISM XML files: run.xml, run1.xml ~ run9.xml and js files
* add Web Console System->Log page
* add category parameter to output dir xml, filing pcap files by time; Packet Snapshot and Pcap Replay support one more directory level

\- bug fixed \-
* fix heartbeat id failing when set without a description
* fix IP Fragmentation Correlation and Reconstruct when packets arrive out of order


## GRISM-4.3.221004
\- function added \-
* add GRISM XML ```<script></script>``` support
```xml
<script src="common.js"></script>
<script>
<![CDATA[
    port_mirror('P0', 'P1,P2');
]]>
</script>
```
* add Packet Data builder tool
* add Packet Data setting to traffic-gen

\- bug fixed \-
* rework MEC S1AP/NGAP items table resource release for frequent UE attach/detach on a shared large network
* snmpd temporary files moved to ramdisk, in case the filesystem is read-only after an abnormal reboot


## GRISM-4.2.220826
\- function added \-
* MEC Mapping change to packet base
* MEC NGAP Handover support
* MEC S1AP/NGAP parsing items syslog support
* MEC Server to UE more smooth
* traffic-gen xml \<msinterval\> tag and ICMP protocol support

\- bug fixed \-
* fix MEC S1AP/NGAP items table timeout release without lock


## GRISM-3.13.220718
\- function added \-
* add Pcap Replay page
* add Traffic Generate page


## GRISM-3.12.220711
\- bug fixed \-
* fix SCTP DATA chunk padding size miscalculation


## GRISM-3.11.220628
\- bug fixed \-
* fix some flows never timing out since GRISM-3.7.220527


## GRISM-3.10.220623
\- function added \-
* add output icmp_reply_fragment_need support [<icmp_reply_fragment_need/>](https://packetx.gitbook.io/grism-xml/readme/output#less-than-icmp_reply_fragment_need-greater-than)

\- bug fixed \-
* www supports sending syslog to more than one server


## GRISM-3.9.220621
\- function added \-
* Syslog type:system send more details about setting ifcfgs, interface enable/disable, tacacs+, netflow, etc.
* TACACS+ falls back to local login when it cannot be reached
* add resolve name server setting
* add filter find ip.flags.df and ip.flags.mf
```xml
<filter id="1000" alt="test" sessionBase="no">
    <or>
        <find name="ip.flags.df" relation="==" content="1"/>
        <find name="ip.flags.mf" relation="==" content="0"/>
    </or>
</filter>
```
* add filter find packet.len, and the >= , <= relations (supported on some filters only, such as tcp.port, udp.port, packet.len)
```xml
<filter id="1" sessionBase="no">
    <and>
        <find name="packet.len" relation="&gt;=" content="128"/>
        <find name="packet.len" relation="&lt;=" content="512"/>
    </and>
</filter>
```


## GRISM-3.8.220602
\- function added \-
* rework account management
  *  the current account list can be enumerated
  *  deleting needs no password (they are all admin)
  *  the default [packetx] account is protected and cannot be deleted
* add output packet modification with the default mac, for [L3 breakout](https://packetx.gitbook.io/grism-xml/docs/l3nat_breakout)
```xml
<output id="3">
    <port>P5</port>
    <arp_reply_default_mac/>
</output>
<output id="5">
    <port>P5</port>
    <modify_src_default_mac/>
</output>
```


## GRISM-3.7.220527
\- function added \-
* add output minbps, maxbps bandwidth limiting
```xml
<output id="8" minbps="200000000" maxbps="500000000">
    <port>P8</port>
</output>
```


## GRISM-3.6.220525
\- function added \-
* add / delete user
* add Port Enable/Disable (takes effect after a reboot)
* add Snapshot Refresh, and expose the Storage and Dir fields of the save path
* management interface IP and time server take effect without a reboot

\- bug fixed \-
* firmware update locks the screen while the file uploads
* fix clear counter on the Counter page not clearing the Filter Matched Counter


## GRISM-3.4.220513
\- function added \-
* add get statistics json uptime second (uptime_s)
* flow/flowv6 enable/disable and size changes no longer need a reboot
* GRISM XML `<chain/><in/>` may be followed directly by `<next/>`, with no `<fid/>` first

old
```xml
<chain>
    <in>P0</in>
    <fid>F1</fid>
    <next>
        <out>P1</out>
    </next>   
</chain>
```
new
```xml
<chain>
    <in>P0</in>
    <next>
        <out>P1</out>
    </next>   
</chain>
```


## GRISM-3.4.220428
\- bug fixed \-
* fix MEC handover issue


## GRISM-3.3.220422
\- bug fixed \-
* fix snmp not returning VPORT traffic
* fix snmp not returning Flow Counter


## GRISM-3.3.220420
\- function added \-
* add Backup, Restore from file and Factory reset
* add filter tuple5_live_hashtable_size, so 5-tuple conditions can be added live over syslog or xmlrpc
* add L2 Switch like function: store source mac in the mac table, look up dest mac to find the output interface

\- bug fixed \-
* too many VPORTs caused problems; all interfaces together are now limited to 63
* fix lite clear counter briefly clearing the link status


## GRISM-3.2.220309
\- function added \-
* add Statistic Counter Protocol/TCP/UDP concurrent bytes
* add Service enable/disable page

\- bug fixed \-
* add heartbeat id setting and filtering, so deleting one no longer confuses the filters

## 2022-01-13 (3.1)
\- function added \-
* add web console v3 
* add TACACS+ 
* GRISM-A models: read/set the virtual-to-physical interface mapping and update filters dynamically
* add Heartbeat status display and description setting
* a not filter may now be used directly in a Chain (ex. \<fid\>!F1\</fid\>) 
* add DNS syslog type AAAA and reply error code (1-9) 
* add GTP-U parsing extension header 
* add GRISM Port Linkdown filter

\- bug fixed \-
* fix www service sometimes failing to start at boot

## 2021-09-16 (3.0)
\- function added \-
* version number 3.0 released
* upgrade sshd to OpenSSH_8.6p1, fixing older vulnerabilities
* use a more stable httpd(www) build, ending the web console instability that needed a periodic restart
* raise GRISM xml Save/Load to 20 slots
* add GRISM Xml 2chart text-graphic view and 2gml low-level view to check a configuration

\- bug fixed \-
* netflow v9 and later bytes widened from 4 to 8 Bytes, fixing connections larger than 4G

## 2021-06-28
\- function added \-
* add ftp filtering
  * covers tcp 20/21 and the ftp-data dynamic ip/port parsed out of ftp passive mode
```xml
<filter id="1" sessionBase="no">
<or>
  <find name="ftp" relation="==" content=""/>
</or>
</filter>
```
* add filter blockifempty parameter
  * a filter with no conditions passes everything; this parameter blocks instead
```xml
<filter id="1" blockifempty="yes">
<or>
</or>
</filter>
```
* add standard GRISM BYPASS models, for example G8-BPS
* adjust the MEC Template to match real deployments

## 2021-03-22
\- function added \-
* add dns.qry.name_public_suffix filter
```xml
<filter id="10004" sessionBase="no">
      <or>
        <find name="dns.qry.name_public_suffix" relation="==" content="*.facebook.com" />
        <find name="dns.qry.name_public_suffix" relation="==" content="*.google.com" />
      </or>
</filter>
```
* add SNMP Read Community setting
* add input packet drop syslog
  * Configuration -> Syslog -> Add New Target -> type:system -> subtype:alert_dropped_packets
  * type=3(system) subtype=0(input packet drop)
```
Mar 23 14:55:16 192.168.1.124 datetime=1970-01-01 03:40:43,type=3,subtype=0,interface=P1,packets=28,Mbps=150.63,Pps=22295,flows=49493/2097152,v6flows=261003/262144,cpu_load_average=13.28;4.47;3.84,mem_usage=519892/2060344
```
* (MEC) add MEC Template
* (MEC) add S1AP Table

## 2021-02-09
\- function added \-
* add inpps, outpps (in/out packets per second) to the Flow page
* add dns.qry.type, dns.count.add_rr filter find support
* add the 1 == 1 filter find form, a condition that always or never matches, to guard against a generated blacklist coming out empty

## 2020-11-03
\- function added \-
* add VPort settings, pairing with a switch over vlan tagging + trunk port to extend the usable interfaces
* add ssl.server_name, ssl.server_name_public_suffix filters, matching the server name in the ssl certificate
* add system common syslog: web login/logout, password changes, settings and xml task submissions
* add filter counts, for both xml task filters and hidden blacklist filters
* add time zone switching, currently Taipei and None
* IP filtering also matches the outer IP when a tunnel sits above the IP layer
* models with a usb management interface (T20, F4T4, F2T12) configure it on usb hotplug

## 2020-09-17
\- performance tuning \-
* faster VPort (T16 V0-V15) duplication to several outputs and custom outputs (\<output\>)

\- function added \-
* add dns response IPv4 output, pairing with the dns.qry.name filter to answer with a chosen IPv4
* add snapshot, capturing traffic briefly into a pcap file

## 2020-07-12
\- bug fixed \-
* Record ID on the Heartbeat page starts from 0, matching the xml

\- function added \-
* add arp filters 
  * arp
  * arp.request
  * arp.reply
  * arp.request.target.ip
* add arp reply target mac output, pairing with the arp.request.target.ip filter to answer with a chosen mac

## 2020-04-20
\- function added \-
* add ssl.ja3_digest filter, matching the ssl ja3 hash
* add repeated pcap replay, \<input type="replayPcap"\> tag
* add Traffic Generator, building IP/Port and producing line-rate traffic beyond 10 Gbps, \<input type="traffic-gen"\> tag
* add guest account: no settings after login, view only
* the three features above are configured in xml, see https://packetx.github.io/gml

## 2020-04-10
\- function added \-
* restore factory defaults, Help -> Restore

## 2020-03-10
\- function added \-
* T20, F2T12 10G<->1G switching
* G8 LAN bypass
  * bypass from boot until the main program runs
  * simplified status display and settings
* simplified xml
  * chain id is now optional
  * ```<find name="" relation="" content="" />``` may be shortened to ```<f n="" r="" c=""/>```
* add flow table size setting on the Configuration XML page: flowCacheBaseSize, flowv6TableSize under args

## 2020-02-25
\- bug fixed \-
* GRISM Task->Map xml comments disappeared after Save and Load

\- function added \-
* add dns query name response ip addr filter
