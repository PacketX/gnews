# GRISM release notes

GRISM firmware comes in three lines, each released and numbered on its own. Pick the one for your model:

| Line | Version | Models | Latest | Release notes |
|---|---|---|---|---|
| ARM64 | 7.x | Q16, F3T1G4, T4G12, H1, HL1, H2 | 7.6.261217.1 | [ARM64 line release notes](/en/release-dpdk.md) |
| MIPS64 | 6.x | G8S, G8, T12S, T20, F2T12, F4T4 and their MEC variants | 6.6.261217.1 | [MIPS64 line release notes](/en/release-mips.md) |
| GRISM-A | 6.1 | white-box switches (PicOS): the x86 models such as AF6T48, AH6T48, AT4G24, AT4G48 | 6.1.261217.2 | [GRISM-A line release notes](/en/release-grism-a.md) |

The ARM64 and MIPS64 lines carry the same features, and releases cut on the same day hold the same changes apart from what is specific to each hardware. The version is `<line>.<YYMMDD>.<build of that day>`; `etc/version` and the web page's get_version show what a box runs.
