# GRISM release notes

GRISM firmware comes in three lines, each released and numbered on its own. Pick the one for your model:

| Line | Version | Models | Latest | Release notes |
|---|---|---|---|---|
| GRISM ARM64 | 7.x | Q16, F3T1G4, T4G12, H1, HL1, H2 | 7.6.261223.1 | [GRISM ARM64 line release notes](/en/release-dpdk.md) |
| GRISM MIPS64 | 6.x | G8S, G8, T12S, T20, F2T12, F4T4 and their MEC variants | 6.6.261223.1 | [GRISM MIPS64 line release notes](/en/release-mips.md) |
| GRISM-A | 6.1 | white-box switches (PicOS): the x86 models such as AF6T48, AH6T48, AT4G24, AT4G48 | 6.1.261223.3 | [GRISM-A line release notes](/en/release-grism-a.md) |
| GRISM Manager | 0.x | the management platform, on an Ubuntu 24.04 / 26.04 host (x86_64) | 0.39.2 | [GRISM Manager release notes](/en/release-manager.md) |
| GRISM Manager plugins | each its own | installed on GRISM Manager | NetFlow 1.18.3, Syslog 1.14.4, Filter lists 1.3.2 | [GRISM Manager plugin release notes](/en/release-manager-plugins.md) |

The ARM64 and MIPS64 lines carry the same features, and releases cut on the same day hold the same changes apart from what is specific to each hardware. The version is `<line>.<YYMMDD>.<build of that day>`; `etc/version` and the web page's get_version show what a box runs.

GRISM Manager is the software that manages many GRISM and GRISM-A nodes; it runs on an ordinary host, and is numbered and released apart from the nodes' firmware.
