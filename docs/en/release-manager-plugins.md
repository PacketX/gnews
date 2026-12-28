# GRISM Manager plugin release notes

The NetFlow, Syslog and Filter lists plugins of GRISM Manager are numbered on their own and can be updated on their own. GRISM Manager's own file carries the versions of its day; download one here only to update that plugin alone. The platform itself: [GRISM Manager release notes](/en/release-manager.md).

## NetFlow 1.19.0
\- new feature \-
- first given out on its own: takes the nodes' NetFlow v5 / v9 / IPFIX and shows traffic by node, host, conversation, service, country and outside network (ISP)
- record search: addresses, ports, applications and more in one expression
- behaviour detection: scans, odd connections and others, each with its own switch
- threat matching: connections to PacketX Feed's lists are marked (needs an API key)
- asset inventory: what each host is and why, corrected by hand and exported
- its evidence can be downloaded for analysis elsewhere

\- installing and updating \-
- file: `grism-manager-plugin-netflow-1.19.0.gmp`
- on the page: Settings › Plugins › Upload a package (.gmp), then Install or Update; its data and settings stay.

\- please note \-
- needs GRISM Manager 0.40.0 or later; the 0.40.0 file carries this version already.
- needs a licence, with a 30-day trial once installed; it is entered on Settings › Plugins, no network needed.
- installs ClickHouse where the host has none: the one of GRISM Manager's full package, else from packages.clickhouse.com. The CPU needs AVX2; on a virtual machine set its type to host or x86-64-v3.
- the country and ASN data is DB-IP Lite's (https://db-ip.com).

## Syslog 1.15.0
\- new feature \-
- first given out on its own: takes the nodes' syslog and analyses it by kind
- TLS: a ranking of browsers and programs by fingerprint, an encryption inventory (CycloneDX and CSV export), services under business systems
- DNS, matched packets and every other line, searched and counted
- AI service usage

\- installing and updating \-
- file: `grism-manager-plugin-syslog-1.15.0.gmp`
- on the page: Settings › Plugins › Upload a package (.gmp), then Install or Update; its data and settings stay.

\- please note \-
- needs GRISM Manager 0.40.0 or later; the 0.40.0 file carries this version already.
- needs a licence, with a 30-day trial once installed; it is entered on Settings › Plugins, no network needed.
- installs ClickHouse where the host has none: the one of GRISM Manager's full package, else from packages.clickhouse.com. The CPU needs AVX2; on a virtual machine set its type to host or x86-64-v3.

## Filter lists 1.3.2
\- new feature \-
- first given out on its own: block lists and others delivered to the nodes by category, with where they came from

\- installing and updating \-
- file: `grism-manager-plugin-filterlist-1.3.2.gmp`
- on the page: Settings › Plugins › Upload a package (.gmp), then Install or Update; its data and settings stay.

\- please note \-
- needs GRISM Manager 0.10.0 or later; the 0.40.0 file carries this version already.
