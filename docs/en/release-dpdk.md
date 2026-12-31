# GRISM ARM64 line (7.x) release notes

The ARM64 models: Q16, F3T1G4, T4G12, H2. The MIPS64 models' notes are [here](/en/release-mips.md).

## GRISM-7.6.261231.4
\- function added \-
- the settings page has a search (Ctrl+K)
- SNMP: CPU, memory and disk use, and the state of fans and power supplies
- the TLS log can name the key exchange, and records IPsec's IKE negotiation
- the traffic page marks a port's WAN / LAN side and the LOOP ports
- Q16: the switch has a mode "with a GRISM-A": one 40G / 100G link to a GRISM-A makes its ports virtual ports of the Q16; the traffic page draws the link and the state of each port

\- bug fixed \-
- firewall syslog block (grism_syslogd): a burst of block records no longer piles up, and a full block table no longer slows forwarding
- fix memory use growing over time with the firewall block in use or with frequent queries
- fix the country statistics and NetFlow possibly standing still after a capture file was replayed
- fix downloads of larger files breaking off after an update
- fix the state shown for heartbeat targets when another one is switched off
- fix the SNMP objects for fan and temperature alerts not following the actual state on some models
- fix the settings of added virtual ports (description, side and others) being lost, and removed ones coming back, at a firmware update (check them once more after updating from an earlier version to this one)
- fix added virtual ports standing at the end of the list
- fix the packet engine not starting after a LOOP port's description was changed

\- item changed \-
- the default configuration leaves the LOOP ports' description empty; one that is set is kept at an update
- the country traffic page's Chinese name is 國別流量
- the operating system's own older SSH service, not in use, is switched off; signing in and the host keys stay the same


## GRISM-7.6.261223.1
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
- fix the port numbers of the reply direction in NetFlow for IPv6

\- item changed \-
- the country filter now matches IPv6 packets too: where country rules are in use, check first that they are meant for IPv6 traffic as well
- the top menu is two rows that stay in place; the overview's rules tables are one per chain


## GRISM-7.6.261220.1
\- function added \-
- the traffic page marks a V port that traffic is sent to while its switch port has no link

\- bug fixed \-
- fix the direction of some connections possibly being the wrong way round in NetFlow and the connection statistics
- fix some ports sending nothing after a V port's speed was changed, until a reboot
- fix the firewall syslog block (grism_syslogd) not starting by itself after a reboot
- fix NetFlow of a LOOP port counting packets twice and leaving one direction out
- fix the packet engine possibly restarting with several traffic generators or replays at once

\- item changed \-
- a LOOP port's connections are kept apart from the other ports': a chain on a LOOP port no longer reuses their connection results, as on the MIPS models


## GRISM-7.6.261217.1
\- function added \-
- the device keeps the firmware it was updated with, and goes back to the earlier one from Settings → System → Firmware (from the next update after this one on)
- the traffic by country can be limited to chosen ports, so that traffic seen on several ports is counted once
- the MIB file can be downloaded from the SNMP settings
- a port's own IP address can answer the UDP command port's (3090) alive check

\- bug fixed \-
- fix the GRISM part of SNMP possibly not answering any more after a slow answer
- fix a port's traffic now and then showing an impossibly large figure
- fix ARP and ICMP answers possibly going out wrong where a port has several pre-processing actions

\- item changed \-
- a new certificate and root certificate for the device's web pages; where a browser imported the old root, remove it and import the new one


## GRISM-7.6.261210.1
\- function added \-
- the chains tab gains a rules-table view in which the chains are edited as rule tables (in place of the ACL module's tab)
- packet handling opens run1..run15.xml as well as run.xml, and the menu beside Load from device adds, uploads, downloads and deletes them; the filters of the other files can be viewed in place
- a search of the packet-handling configuration (Ctrl+K): where a port, a filter, an output or an IP address appears
- Settings → System sets the storages, a disk or an NFS share, with a trial before it is applied
- alerts by e-mail, under Settings → Alerts
- the system log gains Events and Audit views: events filtered by level, source and time with repeats merged; the audit trail keeps every sign-in and change on the device's disk
- the system log is also kept on the device's disk every 30 seconds, and outlives a reboot or a power cut
- the capture page remembers the interfaces, filter, storage and folder chosen last
- H1 and HL1 firmware
- the H1's QSFP56 port mode is set as the HL1's

\- bug fixed \-
- fix an output's bandwidth limits (minbps / maxbps) not taking proper effect
- fix a configuration sent while another was loading possibly not taking effect for a while
- fix accounts coming out of a firmware update or a restore as administrators
- fix the storage list not showing while a network storage does not answer
- fix captures and log files not downloading through GRISM Manager; the Overview's rules table reads better
- fix some conditions that need both directions of a connection not matching while a replay or a storage output ran
- fix the HL1's QSFP56 ports going back to their defaults after a firmware update

\- item changed \-
- the CPU alert is the packet engine's CPU usage
- the web service runs as an unprivileged account and the account files are root's alone; settings and logs survive a power cut better
- fewer, shorter system log lines, and a faster system log page with a large log
- fewer needless reads and writes of the device's built-in storage


## GRISM-7.6.261205.1
\- function added \-
- ACL rule tables module: applied under Settings → Modules, the packet-handling page gains an ACL tab that reads the existing chains as one rule table per ingress (top to bottom, first match wins); conditions, actions and filters are edited in place, rows dragged into order, with undo and an apply that rolls back unless confirmed in time
- the Overview shows the filters and chains as rule tables and marks the rules nothing can reach; with no session the sign-in dialog opens by itself
- firewall syslog blocking: Settings → Services sets it on, its UDP port, its filter and the hold time; Traffic gains a Blocked page with search and paging
- SNMPv3 users and passwords are set on the SNMP page and kept across a firmware update
- Export → other config files takes an upload, a large list sent streamed
- a filter step in the chain editor takes a note
- the HL1's QSFP56 port mode (1x100G / 2x50G / 4x25G ...) and FEC are switched under Settings → Interfaces

\- bug fixed \-
- fix a whole configuration failing to load when an entry of a large list held a line break; the configuration check points such entries out beforehand
- fix comments inside filters and chains being lost when the configuration was submitted from the web page
- fix the firmware update page: it could report the update complete while the device was only about to reboot, and the sign-out when the device came back hid the result
- fix a switch-port change taking no effect when the switch page's mode and the file the switch reads disagreed

\- item changed \-
- SNMP write access is off by default (no writable community, no packetxsnmp-w user)
- the matched-packet syslog sends one line per connection per interval (60 s by default) with a repeat count; blocked= is an option, off by default, set with the matched collectors under Settings → Logging
- firewall syslog blocking (grism_syslogd) reads the FortiGate format; a full block table replaces the entry expiring soonest and says to enlarge it

\- MEC \-
- MEC breakout module: the rules table takes 36 rows, up from 12


## GRISM-7.6.261125.1
\- bug fixed \-
- fix the online update: the install could be started before the download was complete (and then did nothing), and a first download could be reported as making no progress

\- MEC \-
- MEC breakout module: with several edge ports, each edge port accepts the downlink of its own UE ranges only


## GRISM-7.6.261124.6
\- function added \-
- a firmware update accepts an upload named with the model and version (grism-bin-T12S-MEC-6.6.261124.1.tgz), no renaming needed

\- bug fixed \-
- fix the packet engine possibly stopping when a filter query (a management interface's bypass filter, the Studio's filter counters page) coincided with a configuration submit (reload)
- fix a capture to one storage landing on the other when two storages are enabled
- fix NetFlow and flow syslog export stopping after a pcap replay
- a network storage (NFS) that does not answer no longer holds the boot: two minutes of waiting, then a read-only stand-in
- the service versions page shows the sshd and nginx actually running
- the Q16 switch ports offer only the FEC a speed can run and show the FEC in effect and the port state; transceiver details are read from each cage's own module
- session.packet.nth counts as it does on the MIPS models

\- item changed \-
- nginx 1.30.7, for a known weakness that could loop a worker reading a request body over TLS 1.3
- eight-core models (HL1): Linux processes and interrupts live on CPU 0, so a packet core is no longer preempted into dropping frames; a per-port receive-queue-full counter and a "Receive queue full" alert; replay / traffic-generator inputs are capped by the core count
- the factory-shared SSH host keys in /etc/ssh are replaced by each box's own as well

\- MEC \-
- MEC breakout module: applied under Settings → Modules, the packet-handling page gains a MEC tab where one table of rules generates the whole MEC configuration -- each row its conditions (UE address ranges, destinations, cells, SPIDs, several values each) and its action (break out to an edge / drop / to the core / UE to UE), top to bottom, first match wins, everything else to the core
- rules may use several edge ports, a gateway by IP or MAC, an open edge without a UE range (told by SPID or cell), edge-side hosts never answered for by ARP, and UE-to-UE traffic turned straight around without the edge
- the edge's ARP is answered only while the RAN-side port has link; the hand-written configuration an apply replaces is kept as a snapshot; the generated XML and the settings it would change can be previewed first
- the cell and SPID fields offer the values the device has actually seen
- a 5G UE's cell is learned from every NGAP message that carries the location (InitialUEMessage, UplinkNASTransport, UEContextModificationResponse, LocationReport, RRCInactiveTransitionReport, the location in PDUSessionResourceModify); 4G learns it from UplinkNASTransport too, so a UE attached before the device was switched on gets its cell
- fix the cell reading 0 when the AMF has two N2 addresses and uplink and downlink take different ones: the base station is keyed by its own address (verified on live-network captures)


## GRISM-7.6.261111.1
\- function added \-
- traffic by country can count the remote end alone: give the ports a WAN/LAN side (Settings → Interfaces) or list the local networks (Settings → Packet handling → Flow tracking) and each flow counts once, under the country of its remote end, with inbound / outbound and flow counts; with nothing set it counts both ends as before
- the country statistics can be cleared on their own, leaving the other counters alone
- a factory reset can keep the management interfaces' addresses (Settings → Backup & restore, on by default)
- the settings page explains what each of the four account levels may do

\- bug fixed \-
- fix a configuration parse failure being logged at every boot after a factory reset
- fix one failed query of the packet engine being logged at boot
- improve the memory check for very large IPv6 / CIDR lists: one that would not fit is refused and the list in use kept, instead of affecting the system

\- item changed \-
- the raw configuration XML lists each port's WAN/LAN side and the local networks
- system account and SSH component permissions tightened, against a known Linux kernel weakness


## GRISM-7.6.261104.2
\- function added \-
- live loading of big filter lists is on by default (Settings → Packet handling → Live filter updates), and IPv4 CIDR and IPv6 lists load live too instead of through a full reload; a filter taken out of a list file is removed with the file's next load
- a new alert, Filter list not applied: raised when a list fails to load, cleared by its next successful load (Settings → Alerts)
- the filters and chains pages list the filters the device runs that this configuration does not define (live-loaded lists and the like), and a chain can reference them

\- bug fixed \-
- improve the stability and memory use of loading and updating big filter lists; one that does not fit keeps the list in use, and the system log says so
- fix the GRISM ports' SNMP ifIndex shifting after a management interface re-registers
- fix the SNMP sub-agent exiting on a query that takes too long

\- item changed \-
- system components updated: OpenSSL 3.5.9, nginx 1.30.6, Python 3.11.13, OpenSSH 10.6p1, installed by every firmware update (before, only by a first install); the update file is bigger and the update takes longer
- each box uses SSH host keys of its own (the factory image shared one set): the first SSH connection after the upgrade warns that the host key changed
- the management interfaces no longer accept TCP packets carrying IP options, against a known Linux kernel weakness
- the GRISM ports' SNMP ifIndex numbers change once at the upgrade; set grismPortIfIndexBase in snmpd.conf where they must stay fixed


## GRISM-7.6.261028.1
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


## GRISM-7.6.261016.1
\- function added \-
- Allow Local Login Hosts: while TACACS+ / RADIUS is on, sign-ins from the listed addresses use the local accounts (Settings → Login authentication)
- System log shows the older log files, and all of them can be downloaded as one zip
- an alert on the MEC table's fill, raised at 95% (Settings → Alerts)

\- bug fixed \-
- fix a regex filter with syntax the engine does not take affecting other filters, or stopping the packet engine
- fix clearing a management interface's gateway not taking effect
- fix the watcher exiting when a bypass filter is set
- fix traffic counters occasionally under-counting on several cores
- fix the packet engine stopping when the packet buffer pool ran dry
- fix a port's outDrops count and its source IP setting

\- item changed \-
- the traffic statistics API needs a sign-in
- the system log records the address a request really came from
- in verbose mode the system log follows packet capture and ARP sending (for debugging)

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


## GRISM-7.6.261008.1
\- function added \-
- alerts on CPU, memory, disks, temperatures, fans, services and the packet engine (Settings → Alerts)
- alerts can be sent as SNMP traps and to syslog
- four account levels: view, operator, config and admin (Settings → Login authentication)

\- bug fixed \-
- fix SNMP traps not being sent

\- item changed \-
- OpenSSH updated to 10.6p1
- Settings shows the login authentication in use and when settings are being applied
- the SNMP system notification service can be switched in Settings → Services, off by default
- System status is lighter to read


## GRISM-7.6.261007.5
\- function added \-
- the MEC table shows each UE's uplink and downlink traffic, and sorts by clicking a column
- the management services can be limited to allowed IPs (Settings → Services)
- System status shows the main current settings
- the system log can be cleared
- replayPcap plays nanosecond-resolution pcaps

\- bug fixed \-
- fix occasional JA4 calculation errors
- fix a packet replay issue
- fix services not restarting after an update on some models
- improve the stability of uploading large pcap files

\- item changed \-
- a pcap upload checks the free space first and shows its progress
- replayPcap logs which file it is playing
- display improvements on the export page and the MEC table


## GRISM-7.6.261005.4
\- function added \-
- TLS filters and JA4 for QUIC connections (Settings → packet processing, off by default)
- traffic-gen can run for a set duration
- replayPcap can pick several files at once

\- bug fixed \-
- fix JA4 calculation issues
- improve the stability of loading and updating big filter lists
- fix some settings not taking effect after being changed
- fix a counter-clearing issue

\- item changed \-
- improve how ports are shown and picked
- the flow table size settings show how many sessions they hold
- usability improvements on the export and packet-processing pages


## GRISM-7.6.261001.2
\- bug fixed \-
- fix the firmware update overlay reporting "complete" about a second after it was submitted, skipping the rebooting and back-online phases; most visible on the MIPS64 line
- fix grism_watcher sometimes not restarting after an online update. That service is what applies firmware updates, so losing it meant every later update silently did nothing, with no error shown; only a reboot recovered it. The restart is now verified and retried, and a failure is written to the log
- fix core dumps being pruned only when the web UI listed them; they are pruned at startup as well now
- fix the overview's chain diagram stacking its output ports on top of each other
- fix a long ingress port list overflowing its node on the chain canvas
- fix several port pickers not showing the port descriptions (deduplication, SD-WAN, heartbeat, log exporters, filter conditions, simulator)
- tidy the filters page layout when no filter is defined

\- item changed \-
- the session TCP/UDP port tables now say they count ports below 1024 only
- the export page keeps 10 pre-submit snapshots instead of 5


## GRISM-7.6.260930.4
\- function added \-
- new web interface, GRISM Studio: edit the packet pipeline visually, simulate a packet's path before submitting, live traffic and system status, configuration diff and rollback; English/Chinese, light/dark
- packet capture now shows decoded packets as they are recorded
- crash debugging: core dumps can be collected and downloaded from the web UI, and the packet engine can be restarted from there too
- a firmware update now restarts the affected services instead of rebooting
- new TLS JA4/JA4S filter fields
- service management: report each service's version, start and stop services
- front switch (Q16) status and restart
- system status now lists hugepages and the flow tables separately as reserved memory, and computes usage with them subtracted
- sshd and the country database can be updated on their own, without a full firmware update
- statistics counters and sessions are kept across a configuration reload
- web idle logout raised from 10 to 30 minutes

\- bug fixed \-
- fix inner packets of VXLAN/GRE tunnels not being parsed on non-correlation ports, which silently disabled filters written against inner fields
- fix inner packets not being parsed on a LOOP ingress
- fix the packet engine possibly dying after a configuration submit
- fix the timezone used for times shown in the web UI
- fix syslog filters not accepting the new expression form
- fix the TLS version read for JA4S
- fix login account privilege handling
- fix an update check failing without saying why
- remove the sample mapping rows from the shipped configuration
