# GRISM-A line (6.1) release notes

GRISM-A is the packet broker on white-box switches (PicOS): the x86 models (such as AF6T48, AH6T48) and the ARM ones (AS4610: AT4G24, AT4G48). The releases before 6.1 are 5.x. The other lines: [GRISM ARM64](/en/release-dpdk.md), [GRISM MIPS64](/en/release-mips.md).

## GRISM-A-6.1.261231.4
\- function added \-
- the extend_grism macro carries frames with any number of VLAN tags

\- bug fixed \-
- fix a port switched on or off by a linked GRISM making a revision of the configuration

\- item changed \-
- Ports in the top menu is Traffic now, after Pipeline, as in GRISM Studio
- the pages of Pipeline and Traffic are switched in the menu's second row
- undo, check and commit are shown only on the pages that edit the configuration
- the port settings say when a port is off outside the configuration; the page asks before it is left with changes not committed

\- how to update \-

| running | switch | file | how |
|---|---|---|---|
| 5.x | x86 (PicOS 2.11, 4.x) | `amd64/grism-a-from-go-6.1.261231.4-amd64.tar.gz` | the firmware upgrade of its own web page; it restarts twice by itself |
| 5.x | AS4610 (AT4G24, AT4G48) | `arm/grism-a-from-go-6.1.261231.4-armel.tar.gz` | the firmware upgrade of its own web page; it restarts twice by itself |
| 6.1 | x86 (PicOS 2.11, 4.x) | `amd64/grism-a-agent-6.1.261231.4-amd64.tgz` | System → Settings → Firmware, or GRISM Manager |
| 6.1 | AS4610 (AT4G24, AT4G48) | `arm/grism-a-agent-6.1.261231.4-armel.tgz` | System → Settings → Firmware, or GRISM Manager |

\- please note \-
- the x86 files are the same for an older and a newer PicOS (2.11 and 4.x).
- the update keeps the rules, the accounts and the SNMP, NTP and TACACS+ settings; on a switch the package cannot run on, nothing is changed.
- on a new switch install 5.x first, then update to 6.1.
- a 5.x upgrade file uploaded to the firmware page goes back to 5.x.
- an update from 5.x changes the web page's certificate; the browser asks once more.

## GRISM-A-6.1.261223.3
\- bug fixed \-
- fix pages moving sideways when switching between them
- fix some messages of the English interface being in Chinese

\- item changed \-
- the top menu is two rows that stay in place: the pages of System are always in view and no longer fold away

\- how to update \-

| running | switch | file | how |
|---|---|---|---|
| 5.x | x86 (PicOS 2.11, 4.x) | `amd64/grism-a-from-go-6.1.261223.3-amd64.tar.gz` | the firmware upgrade of its own web page; it restarts twice by itself |
| 5.x | AS4610 (AT4G24, AT4G48) | `arm/grism-a-from-go-6.1.261223.3-armel.tar.gz` | the firmware upgrade of its own web page; it restarts twice by itself |
| 6.1 | x86 (PicOS 2.11, 4.x) | `amd64/grism-a-agent-6.1.261223.3-amd64.tgz` | System → Settings → Firmware, or GRISM Manager |
| 6.1 | AS4610 (AT4G24, AT4G48) | `arm/grism-a-agent-6.1.261223.3-armel.tgz` | System → Settings → Firmware, or GRISM Manager |

\- please note \-
- the x86 files are the same for an older and a newer PicOS (2.11 and 4.x).
- the update keeps the rules, the accounts and the SNMP, NTP and TACACS+ settings; on a switch the package cannot run on, nothing is changed.
- on a new switch install 5.x first, then update to 6.1.
- a 5.x upgrade file uploaded to the firmware page goes back to 5.x.
- an update from 5.x changes the web page's certificate; the browser asks once more.

## GRISM-A-6.1.261217.2
\- function added \-
- a new web interface, GRISM-A Studio, that works the way GRISM Studio does
- packet handling: rules, filters, outputs and macros edited as tables, checked and compared before they are committed
- a change touches only the rules that differ, traffic of the others goes on; with a time limit it goes back by itself unless confirmed
- every change is kept, to compare and go back to; configurations can be saved, edited, exported and imported
- alerts: rules, acknowledgement, and SNMP traps, e-mail and webhooks
- automatic actions: a link down, traffic or a power supply puts a configuration in place or sends syslog
- the ICMP check takes several targets, each behind a port of its own
- optics, CPU, memory, fans, power supplies and the chip's flow table use are shown
- four account levels (view, operator, config, admin) and API tokens
- managed from GRISM Manager, with firmware updates and backups
- firmware update, going back to the earlier version, restart and shut-down from the page, and the SNMP MIB files as a download

\- item changed \-
- the existing web API (RestAPI) and XML configurations go on working
- SSH is OpenSSH 10.6, the encryption library OpenSSL 3.5
- every switch has a web certificate of its own

\- how to update \-

| running | switch | file | how |
|---|---|---|---|
| 5.x | x86 (PicOS 2.11, 4.x) | `amd64/grism-a-from-go-6.1.261217.2-amd64.tar.gz` | the firmware upgrade of its own web page; it restarts twice by itself |
| 5.x | AS4610 (AT4G24, AT4G48) | `arm/grism-a-from-go-6.1.261217.2-armel.tar.gz` | the firmware upgrade of its own web page; it restarts twice by itself |
| 6.1 | x86 (PicOS 2.11, 4.x) | `amd64/grism-a-agent-6.1.261217.2-amd64.tgz` | System → Settings → Firmware, or GRISM Manager |
| 6.1 | AS4610 (AT4G24, AT4G48) | `arm/grism-a-agent-6.1.261217.2-armel.tgz` | System → Settings → Firmware, or GRISM Manager |

\- please note \-
- the x86 files are the same for an older and a newer PicOS (2.11 and 4.x).
- the update keeps the rules, the accounts and the SNMP, NTP and TACACS+ settings; on a switch the package cannot run on, nothing is changed.
- on a new switch install 5.x first, then update to 6.1.
- a 5.x upgrade file uploaded to the firmware page goes back to 5.x.
- the web page's certificate changes with the update; the browser asks once more.

