# GRISM Manager plugin release notes

The NetFlow, Syslog and Filter lists plugins of GRISM Manager are numbered on their own and can be updated on their own. GRISM Manager's own file carries the versions of its day; download one here only to update that plugin alone. The platform itself: [GRISM Manager release notes](/en/release-manager.md).

## NetFlow 1.18.3
\- item changed \-
- installs with the ClickHouse of GRISM Manager's full package, without a network
- says why and what to do when the host cannot fetch ClickHouse

\- installing and updating \-
- file: `grism-manager-plugin-netflow-1.18.3.gmp`
- on the page: Settings › Plugins › Upload a package (.gmp), then Install or Update; its data and settings stay.

\- please note \-
- needs GRISM Manager 0.39.1 or later; the 0.39.2 file carries this version already.
- installs ClickHouse where the host has none: the one of GRISM Manager's full package, else from packages.clickhouse.com. The CPU needs AVX2; on a virtual machine set its type to host or x86-64-v3.
- the country and ASN data is DB-IP Lite's (https://db-ip.com).

## Syslog 1.14.4
\- item changed \-
- installs with the ClickHouse of GRISM Manager's full package, without a network
- says why and what to do when the host cannot fetch ClickHouse

\- installing and updating \-
- file: `grism-manager-plugin-syslog-1.14.4.gmp`
- on the page: Settings › Plugins › Upload a package (.gmp), then Install or Update; its data and settings stay.

\- please note \-
- needs GRISM Manager 0.39.1 or later; the 0.39.2 file carries this version already.
- installs ClickHouse where the host has none: the one of GRISM Manager's full package, else from packages.clickhouse.com. The CPU needs AVX2; on a virtual machine set its type to host or x86-64-v3.

## NetFlow 1.18.2
\- new feature \-
- first release on its own: takes the nodes' NetFlow v5 / v9 / IPFIX and shows traffic by node, host, conversation, service, country and outside network (ISP)
- record search by address, port, application and more, combined
- behaviour: scans, unusual connections and other events, each detection with its own switch
- threat lists: marks connections to what the PacketX Feed lists (needs an API key)
- asset inventory: tells what a host is and why, with corrections by hand and an export
- the evidence behind the judgements as a file, for analysis elsewhere

\- installing and updating \-
- file: `grism-manager-plugin-netflow-1.18.2.gmp`
- on the page: Settings › Plugins › Upload a package (.gmp), then Install or Update; its data and settings stay.

\- please note \-
- needs GRISM Manager 0.39.1 or later; the 0.39.1 file carries this version already.
- installs ClickHouse on the host: it has to reach packages.clickhouse.com and have a CPU with AVX2; on a virtual machine set the CPU type to host or x86-64-v3.
- the country and ASN data is DB-IP Lite's (https://db-ip.com).

## Syslog 1.14.3
\- new feature \-
- first release on its own: takes the nodes' syslog, analyses the TLS, DNS and matched-packet logs, and searches them
- browsers and programs by their JA4 fingerprints
- encryption inventory: TLS versions, cipher suites, certificates, SSH and IPsec, by business system, exported as CycloneDX or CSV
- AI services: which hosts use which

\- installing and updating \-
- file: `grism-manager-plugin-syslog-1.14.3.gmp`
- on the page: Settings › Plugins › Upload a package (.gmp), then Install or Update; its data and settings stay.

\- please note \-
- needs GRISM Manager 0.39.1 or later; the 0.39.1 file carries this version already.
- installs ClickHouse on the host: it has to reach packages.clickhouse.com and have a CPU with AVX2; on a virtual machine set the CPU type to host or x86-64-v3.

## Filter lists 1.3.2
\- new feature \-
- first release on its own: upload a blacklist, a whitelist or another filter list, and see what it holds and whether a node takes it live
- delivers it to the nodes picked and follows each until its engine has loaded it

\- installing and updating \-
- file: `grism-manager-plugin-filterlist-1.3.2.gmp`
- on the page: Settings › Plugins › Upload a package (.gmp), then Install or Update; its data and settings stay.

\- please note \-
- needs GRISM Manager 0.39.1 or later; the 0.39.1 file carries this version already.
