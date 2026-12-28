# GRISM Manager release notes

GRISM Manager is the management platform on a Linux host: one web page for many GRISM and GRISM-A nodes. The nodes' firmware: [GRISM ARM64 line](/en/release-dpdk.md), [GRISM MIPS64 line](/en/release-mips.md), [GRISM-A line](/en/release-grism-a.md). The NetFlow, Syslog and other plugins can be updated on their own: [plugin release notes](/en/release-manager-plugins.md).

## GRISM-Manager-0.39.2
\- new feature \-
- a full package that brings ClickHouse, the database of the NetFlow and Syslog plugins; it goes onto the host only with one of the two, and needs no network then

\- item changed \-
- the Plugins page says why and what to do when the host cannot fetch ClickHouse

\- installing and updating \-

| for | file | how |
|---|---|---|
| a new installation | `grism-manager-0.39.2-full.tgz` | copy it to the host, unpack it and run grism-manager/deploy/install.sh as root |
| an update | `grism-manager-0.39.2.tgz` | on the page: Settings › Firmware › this host; or run install.sh on the host again |

\- please note \-
- the host: Ubuntu 24.04 or 26.04 LTS on x86_64. INSTALL.en.md beside the file has every step.
- the NetFlow and Syslog plugins need a CPU with AVX2; on a virtual machine set the CPU type to host or x86-64-v3.
- a host without internet that was installed from the ordinary file can be given the full one on the Firmware page, and then the two plugins. A host that has ClickHouse needs no full package.
- the nodes' firmware: 6.6.261029.1 (MIPS64), 7.6.261028.1 (ARM64) or 6.1 (GRISM-A), or later.
- neither an installation nor an update touches the nodes' traffic.
- the country and ASN data in the plugin is DB-IP Lite's (https://db-ip.com); other editions can be uploaded on the settings page.

## GRISM-Manager-0.39.1
\- new feature \-
- first release of GRISM Manager: one web page for many GRISM (ARM64, MIPS64) and GRISM-A nodes
- the nodes' state, traffic, alerts and events in one place, and each node's GRISM Studio opened from there
- firmware updates, backup and restore of the nodes; their API tokens are taken care of
- NetFlow plugin: traffic analysis and record search, behaviour, threat lists, asset inventory
- Syslog plugin: analysis of the TLS, DNS and matched-packet logs, an encryption inventory (CycloneDX export), use of AI services
- filter-list plugin: delivers blacklists and other lists to the nodes
- PacketX Feed: names of applications and threat lists (needs an API key)
- active queries: certificates, TLS, SSH, SNMP and more, to tell what an asset is (off by default)
- access for AI tools (MCP): they read, and may propose a change that a person approves (off by default)
- account levels, sign-in with TACACS+ / RADIUS, a management access list, an audit trail, notifications
- the host's own state and network settings, file management, storage for the nodes, GRISM cards in the host

\- installing and updating \-

| for | file | how |
|---|---|---|
| a new installation | `grism-manager-0.39.1.tgz` | copy it to the host, unpack it and run grism-manager/deploy/install.sh as root |
| an update | `grism-manager-0.39.1.tgz` | on the page: Settings › Firmware › this host; or run install.sh on the host again |

\- please note \-
- the host: Ubuntu 24.04 or 26.04 LTS on x86_64. INSTALL.en.md beside the file has every step.
- the NetFlow and Syslog plugins need the host to reach packages.clickhouse.com and a CPU with AVX2; on a virtual machine set the CPU type to host or x86-64-v3.
- the nodes' firmware: 6.6.261029.1 (MIPS64), 7.6.261028.1 (ARM64) or 6.1 (GRISM-A), or later.
- neither an installation nor an update touches the nodes' traffic.
- the country and ASN data in the plugin is DB-IP Lite's (https://db-ip.com); other editions can be uploaded on the settings page.
