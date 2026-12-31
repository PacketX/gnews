# GRISM Manager release notes

GRISM Manager is the management platform on a Linux host: one web page for many GRISM and GRISM-A nodes. The nodes' firmware: [GRISM ARM64 line](/en/release-dpdk.md), [GRISM MIPS64 line](/en/release-mips.md), [GRISM-A line](/en/release-grism-a.md).

## GRISM-Manager-0.46.1
\- new feature \-
- the Nodes page opens the Studios of up to four nodes at once, as tabs or side by side
- Bypass switching: asks a GRISM at a set interval whether it answers, and puts the GRISM-A switches you name on the chosen configuration when it does not (switch it on under Settings › Features and licences)
- NetFlow, Inbound: the services outside addresses reach, and whether a source looks like a browser, a program or a scanning tool
- NetFlow detects short connections from outside, again and again
- Syslog shows the TLS fingerprints of connections coming in, and knows more scanning tools and programs

\- item changed \-
- the filter lists' page is among the settings once they are switched on
- what is new in a node's own Studio, such as the switch with a GRISM-A, needs the node's new firmware

\- installing and updating \-

| for | file | how |
|---|---|---|
| a new installation | `grism-manager-0.46.1-full.tgz` | copy it to the host, unpack it and run grism-manager/deploy/install.sh as root |
| an update | `grism-manager-0.46.1.tgz` | on the page: Settings › Firmware › this host; or run install.sh on the host again |

\- please note \-
- the host: Ubuntu 24.04 or 26.04 LTS on x86_64. INSTALL.en.md beside the file has every step.
- NetFlow and Syslog need a CPU with AVX2; on a virtual machine set the CPU type to host or x86-64-v3.
- a host without internet that was installed from the ordinary file can be given the full one on the Firmware page, and then the two can be switched on. A host that has ClickHouse needs no full package.
- the nodes' firmware: 6.6.261029.1 (MIPS64), 7.6.261028.1 (ARM64) or 6.1 (GRISM-A), or later. An ARM64 GRISM asked by Bypass switching needs 7.6.261217.1 or later.
- after an update from an earlier version the licences, the trial's days and what is switched on are as they were.
- licences for NetFlow and Syslog: each can be tried for 30 days from when it is first switched on. Give PacketX the host code on Settings › Features and licences and enter the file you get back on the same page; no network is needed. Without one only the taking in of new data stops.
- neither an installation nor an update touches the nodes' traffic.
- the country and ASN data that comes along is DB-IP Lite's (https://db-ip.com); other editions can be uploaded on the settings page.

## GRISM-Manager-0.41.0
\- new feature \-
- NetFlow, Syslog and the filter lists are built in: switch them on under Settings › Features and licences, with nothing to install
- updating GRISM Manager updates the features in use along with it, their data and settings kept
- the threat lists can leave out what you name: applications, addresses, networks or domains (Settings › General › PacketX Feed); Squarespace is left out by default

\- item changed \-
- IPsec tunnels in the encryption inventory: only the ones that carried data; sources that only asked and made no tunnel share one row a server
- the plugins are no longer given out as files of their own

\- installing and updating \-

| for | file | how |
|---|---|---|
| a new installation | `grism-manager-0.41.0-full.tgz` | copy it to the host, unpack it and run grism-manager/deploy/install.sh as root |
| an update | `grism-manager-0.41.0.tgz` | on the page: Settings › Firmware › this host; or run install.sh on the host again |

\- please note \-
- the host: Ubuntu 24.04 or 26.04 LTS on x86_64. INSTALL.en.md beside the file has every step.
- NetFlow and Syslog need a CPU with AVX2; on a virtual machine set the CPU type to host or x86-64-v3.
- a host without internet that was installed from the ordinary file can be given the full one on the Firmware page, and then the two can be switched on. A host that has ClickHouse needs no full package.
- the nodes' firmware: 6.6.261029.1 (MIPS64), 7.6.261028.1 (ARM64) or 6.1 (GRISM-A), or later.
- after an update from 0.40.0 the licences, the trial's days and what is switched on are as they were.
- licences for NetFlow and Syslog: each can be tried for 30 days from when it is first switched on. Give PacketX the host code on Settings › Features and licences and enter the file you get back on the same page; no network is needed. Without one only the taking in of new data stops.
- neither an installation nor an update touches the nodes' traffic.
- the country and ASN data that comes along is DB-IP Lite's (https://db-ip.com); other editions can be uploaded on the settings page.

## GRISM-Manager-0.40.0
\- new feature \-
- GRISM Manager's first release: one web page for many GRISM (ARM64, MIPS64) and GRISM-A nodes
- the nodes' state, traffic, alerts and events in one place, and each node's GRISM Studio opened from it
- firmware updates, configuration backup and restore, API tokens looked after by themselves
- NetFlow plugin (needs a licence, 30-day trial): traffic analysis and record search, behaviour detection, threat matching, an asset inventory
- Syslog plugin (needs a licence, 30-day trial): TLS, DNS and matched-packet logs, an encryption inventory (CycloneDX export), AI service usage
- Filter lists plugin (free): block lists and others delivered to the nodes
- PacketX Feed: application names and threat lists (needs an API key)
- questions to the network's hosts: certificates, TLS, SSH, SNMP, to tell what an asset is (off by default)
- access for AI tools (MCP): they read, and may propose changes that a person approves (off by default)
- account levels, TACACS+ / RADIUS sign-in, a management access list, an audit trail, notifications
- the host's own state and network settings, files, storage for the nodes, GRISM cards in the host

\- please note \-
- the host: Ubuntu 24.04 or 26.04 LTS on x86_64. INSTALL.en.md beside the file has every step.
- the NetFlow and Syslog plugins need a CPU with AVX2; on a virtual machine set the CPU type to host or x86-64-v3.
- a host without internet that was installed from the ordinary file can be given the full one on the Firmware page, and then the two plugins. A host that has ClickHouse needs no full package.
- the nodes' firmware: 6.6.261029.1 (MIPS64), 7.6.261028.1 (ARM64) or 6.1 (GRISM-A), or later.
- licences for the NetFlow and Syslog plugins: give PacketX the host code on Settings › Plugins and enter the file you get back on the same page; no network is needed. Without one only the taking in of new data stops.
- neither an installation nor an update touches the nodes' traffic.
- the country and ASN data in the plugin is DB-IP Lite's (https://db-ip.com); other editions can be uploaded on the settings page.
