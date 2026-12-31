# GRISM-A Studio Operations Manual

GRISM-A Studio is the web interface of GRISM-A. GRISM-A is a packet broker on a whitebox switch (PicOS): the GRISM-A agent on the switch compiles the packet-processing configuration into the flow tables of the switch chip, and the chip forwards all the traffic. Open it in a browser; nothing has to be installed.

Enter `https://<the switch's management IP>/` in the browser; HTTP is redirected to HTTPS. The switch uses a certificate of its own, so the browser shows a security warning the first time.

This manual covers GRISM-A Studio 2.453.1 and GRISM-A 6.1.261223.2 (agent 0.29.3). The screenshots are from a GRISM-AH6T48 (Edgecore AS5835-54X, PicOS 4.3.1.4, 48 SFP+ ports + 6 QSFP28 ports); other models have other port counts and other ports that can break out.

> 💡 GRISM-A is configured differently from GRISM: there are no chains, but one rules table per ingress; a rule has no "not" (`!F`); and what matches no rule of a table is not forwarded. The GRISM Studio Operations Manual does not apply to GRISM-A.

---

## 1. Getting started

### 1.1 Signing in and account levels

The page opens at the sign-in screen: enter an account and password of this switch.

![Sign-in](../img/grisma/en/login.png)

After too many failed sign-ins in a short time, an address cannot sign in for a while ("Too many failed sign-ins from this address: try again in a few minutes"); wait a few minutes and try again.

**Accounts have four levels**, set under System › Settings › Accounts:

| Level | What it can do |
|---|---|
| **View** | Read every page, open the terminal; change nothing |
| **Operator** | Plus the pipeline: edit and commit the packet-processing configuration, roll back to an earlier revision, save/import/restore saved configurations, clear the port counters, acknowledge alerts |
| **Config** | Plus the switch's settings: port speed/state/FEC, SNMP, the ICMP check, NTP and name servers, alert rules and notifications, automatic actions |
| **Admin** | Plus accounts, sign-in (TACACS+), API tokens, the management address, breakout, backup/restore/factory reset, firmware, restart/shut down, log download |

Controls an account's level does not allow are not shown, or the page says which level they need. Any account can **change its own password** from the account menu. At least one administrator stays on the switch.

> ⚠️ An account tagged "factory password" in the accounts list still has the password it shipped with, which is not safe. Change it under System › Settings › Accounts.

### 1.2 Layout

![The top bar: the four workspaces, the alerts bell, the account menu; the row below holds the pages of the workspace that is open](../img/grisma/en/topbar.png)

The top bar, left to right:

- **GRISM-A** and the model's short name (H6T48, for example).
- **Overview**: a summary of the switch (chapter 2).
- **Pipeline**: filters, outputs, rules and macros, with the history and the saved configurations (chapter 4).
- **Traffic**: each port's link and traffic, and the transceivers (chapter 3).
- **System**: the status, alerts & events, settings and the terminal (chapters 5–8).
- On the right: the **alerts bell** (the number of active alerts) and the **account menu**.

In **Pipeline**, **Traffic** and **System** a second row below holds the workspace's pages and stays in view. Each workspace remembers the page it was left on: go elsewhere and back, and you are on the same page.

The page footer gives the GRISM-A Studio and GRISM-A versions; quote them when reporting a problem. Each page has its own address (`https://<IP>/#ports`, for example), which can be bookmarked.

### 1.3 The top bar's menus

**Account menu**: the account signed in and its level, **Change my password**, **Language** (中文 / English), **Appearance** (Light / Dark) and **Sign out**. Language and appearance are kept in this browser.

![Account menu](../img/grisma/en/user-menu.png)

**Alerts bell**: the number is the count of active alerts. Opened, it lists each alert and when it began; an operator or above can **Acknowledge** one (marked as seen; the alert stays until its condition clears). "Recent changes" below lists the alerts raised and cleared lately, and **Open alerts & events** goes to the full list.

![Alerts bell](../img/grisma/en/alert-bell.png)

**A commit waiting for its confirmation**: when a commit of the configuration was made with "Roll back by itself unless confirmed within" ticked, the Overview and the Pipeline show "Revision N waits for its confirmation", who committed it and the seconds left, with **Keep it** and **Roll back now** (operator and above). If nobody confirms it in time, the switch puts the previous revision back by itself. While it waits, no other configuration can be committed, no port state or FEC changed, and the switch cannot be restarted.

---

## 2. Overview

The first page after signing in; it refreshes every 5 seconds.

![Overview](../img/grisma/en/overview.png)

The figures along the top:

| Card | What it shows | A click opens |
|---|---|---|
| Links up | ports with link / ports enabled | Traffic |
| Traffic in · out | the in and out traffic of every port together | Traffic |
| Active alerts | the alerts in force; red while one is not acknowledged | Alerts & events |
| Pipeline | the running revision and who committed it | History |
| CPU, Memory, Temperature | the switch's own load and its highest temperature | — |
| Flow tables | the fuller of the switch chip's flow tables (VCAP or ICAP) | Status |

The four cards below:

- **Device**: model, firmware, agent version and revision, PicOS version, uptime, serial number.
- **Pipeline**: the running revision, when and by whom it was committed, how many rules, filters and outputs it holds, the macros it uses; **Edit** opens the Pipeline.
- **Active alerts**: each alert with its severity.
- **Recent events**: the latest events; **All** opens Alerts & events.

---

## 3. Traffic

### 3.1 The port list

![Traffic: the front panel and the list of ports](../img/grisma/en/ports.png)

At the top, a picture of the front panel: odd ports in the upper row, even ports in the lower one, the QSFP28 ports as a group on the right, and the ports of a breakout in a row of their own. The colours are **up**, **down** and **disabled**, and a port with a transceiver is marked; hovering over a port shows its interface name, speed and transceiver.

The table below refreshes every 5 seconds, its rates averaged over the last 5 seconds:

| Column | What it shows |
|---|---|
| Port / Interface | GRISM-A's port name (P1, P49_1 …) and the switch's interface name (te-1/1/1, xe-1/1/1 …) |
| Link | the link speed, or down, or disabled |
| In / Out | bit rates |
| In pps / Out pps | packets a second |
| Drops / Errors | both directions together; in red when not 0 |

**Port or interface…** searches; **links up only** hides the ports without link. **Clear counters** (operator and above) zeroes the counters of every port at once, without asking first; the configuration is not touched.

### 3.2 A port's details

A click on a port of the panel, or on a row of the table, opens its details: the link speed, the speeds it can run, the in/out rates, the packets and bytes since the last clear, and counts by kind of packet (unicast, multicast, broadcast), by size, by kind of error (FCS, alignment, collisions, oversize, undersize, over the MTU …) and pause frames.

![A port's details](../img/grisma/en/port-detail.png)

With a transceiver plugged in, the **Module** part below gives its type, vendor/part/serial, wavelength, temperature, voltage, bias current and transmit/receive power, and its state (normal, warning, alarm); **in the list →** opens the transceivers page.

### 3.3 Transceivers

The **Transceivers** page of Traffic lists the modules in every cage. The values are read from the modules (digital diagnostics) every 30 seconds and judged against each module's own alarm and warning thresholds; hovering over a value shows them. A QSFP's values are per lane.

![Transceivers](../img/grisma/en/optics.png)

**no light** in the state column means the port is down and its receiver sees nothing: no fibre, or nothing lit at the other end. When a module is in a bad state, ⚠ and a count stand beside **Transceivers** in the second row.

---

## 4. Pipeline

GRISM-A's packet-processing configuration is one text, made of four kinds of element:

- **Filters** (F1, F2 …): a set of conditions on a packet's fields.
- **Outputs** (O1, O2 …): a set of physical ports, plus what is done to a packet before it goes out (a VLAN taken off or put on).
- **Rules**: one table per ingress, saying where the packets that come in on those ports and match which filters go.
- **Macros**: common functions (Extend GRISM, Disabled ports, for example) that expand into flows of their own.

The Rules, Filters, Outputs and Macros pages are tables; the Text page is the same configuration as text. An edit on either side shows on the other.

### 4.0 Editing, checking and committing

Rules, Filters, Outputs, Macros, Text and Compare have a bar at the top that shows the state of the edit, with the buttons on the right (operator and above). OpenFlow, History and Export / Import have none; while something is not committed, a dot stands beside **Pipeline** in the top bar.

- The state: **Same as running (#N)**, **Not committed: +a −r lines**, or **Running changed** (someone or something changed the running configuration after this editing began).
- **↶ ↷**: undo and redo (Ctrl+Z / Ctrl+Shift+Z work too).
- **Discard changes**: drops every change not committed and goes back to the running configuration.
- **Check**: has the compiler on the switch (x2s) check the configuration as it stands; the switch is not changed.
- **Commit…**: opens the commit dialog (section 4.7).

The numbers beside the pages in the second row count the rules, filters, outputs and macros; the one beside Compare is the number of lines that differ from the running configuration.

> ⚠️ Changes not committed exist only in this browser page; they are not stored on the switch, and a reload of the page loses them.

### 4.1 Rules

![Rules: one table per ingress](../img/grisma/en/rules.png)

One table per ingress (one or more ports, or `local`, the switch itself). Rules are **matched top to bottom, and the first rule that matches decides**; they are numbered 10, 20, 30 …. Each table ends with the fixed row **Anything else (matched no rule above) → not forwarded**: a packet that no rule matched is not forwarded. To forward it, add a rule without a condition as the last one.

- A table folds to one line; **open all** / **fold all** above the tables do them all at once.
- A table's header shows its ingress, its rule count, and how many rules are never reached ("N never reached"). A rule without a condition takes every packet, so the rules below it are never reached and are shown dimmed.
- A rule's **When** is one or more filters; none means "any packet (no condition)".
- A rule's **Then** is **drop**, or **send to** one or more destinations (ports or outputs). With several destinations, choose **copy to**, **load-balance over** (ports only, not outputs, at most 8 ports) or **fail over between**.
- What comes in on a port is not sent back out of the same port; the editor says so.

**Editing a rule**: a click on a row edits it (one row at a time).

![A rule being edited](../img/grisma/en/rule-editor.png)

- **+ filter…** adds a filter; with two or more, choose **any of them** or **all of them**.
- Tick **drop**, or add destinations with **+ send to…** (in two groups, Outputs and Ports).
- The **Note** is a comment written above the rule.
- **✓**, or a click outside the row, finishes the edit (a rule not yet complete stays open); **Cancel** or Esc leaves the rule as it was.
- Drag the ⠿ at the start of a row to move it; hovering over a row shows the buttons to insert a rule below it or remove it.
- **+ Add a rule** under a table adds one at its end; **+ Add an ingress** at the bottom of the page adds a table (pick its ingress port). The ✕ in a table's header deletes the whole table (asked first: that ingress's packets are no longer forwarded).

**A rule has no "not"**: `!F2` cannot be written. To leave packets out, use `!=` in the conditions of the filter.

**One rule per ingress only**: with a `match-mode` line in the configuration, or a filter that tests an IPv6 address, each ingress may have one rule only; with more, the page says so and a commit is refused.

**With macros**: the Extend GRISM (`extend_grism`) macro takes every packet that comes in on its input ports. A table whose ingress is on such ports says "ingress taken over by extend_grism" in its header and explains which rules do not work; **Remove the rules that do not work** or **Take … out of the ingress** fixes it in one click.

### 4.2 Filters

![Filters](../img/grisma/en/filters.png)

One card per filter, headed by its number (F101 …) and **any condition** / **all conditions**, with the rules that use it ("used by P13, P15 #10", for example), or "unused".

Each condition is a row of:

- **Field**: picked from a list that comes from the compiler on the switch, each with a description.
- **Relation**: `==`, `!=` and others, depending on the field.
- **Content**: under it, what the field takes, for example "an IPv4 address or CIDR", "an integer 0-4095 (0x, 0o, 0b prefixes accepted)", "flags: + must be set, - must not". A field that only tests whether a packet has a protocol takes no content.

A row that is not right says why in red (a field the compiler does not know, out of range, a relation the field does not take …). **Add a condition** adds a row, × removes one; the × at the card's top right deletes the filter (asked first when rules name it, since the check would then fail). **Add a filter** is at the bottom of the page.

### 4.3 Outputs

![Outputs](../img/grisma/en/outputs.png)

One card per output (O1 …), made of one or more actions:

| Action | What it does |
|---|---|
| port | The physical ports to send out of: P1, P10-15, P49_1, P49_all. Every output has one, and only one |
| pop | Pops one header (vlan) |
| strip all | Strips every header of the kind (vlan) |
| push VLAN (Q) | Adds or modifies a VLAN header (0-4095; priority 0-7) |
| push VLAN (QinQ) | Pushes another VLAN header (0-4095; priority 0-7) |

One output cannot use Q and QinQ together. A rule sends to an output by its name, O1.

### 4.4 Macros

![Macros](../img/grisma/en/macros.png)

Macros expand into flows of their own beside the rules; they are checked and committed with the rest of the pipeline. Each macro is a card with its fields, which can be **Edit**ed or **Delete**d.

**+ Add a macro** lists the macros the switch's compiler knows; click one to fill it in:

![Add a macro](../img/grisma/en/macro-picker.png)

| Macro | What it does |
|---|---|
| Disabled ports `link_state` | The ports listed are down |
| FEC `fec` | FEC is on for the ports listed (25G, 40G, 100G) |
| PTP transparent clock `ptp_e2etc_transparent` | The ports listed run PTP as an end-to-end transparent clock |
| Normal switching `normal_switch` | What no other flow takes is switched as an ordinary switch would; once at most |
| Extend GRISM `extend_grism` | Each input port's traffic goes out of the output ports with a VLAN tag of its own (from the start value up, load-balanced over several outputs); what comes back with that tag goes, untagged, to that input port |
| MEC breakout `mec` | GTP traffic between the cell side and the core: the users the cell filter matches break out to the LBO ports; S1AP or NGAP signalling can be mirrored or carried inline to the ports given |
| EN-DC `en_dc` | 4G eNB and 5G gNB dual connectivity: each side's cell and core ports joined by the eNB's and the gNB's addresses |
| SSL inspection service chain `ssli_service_chain_with_array` | Traffic between LAN and WAN led through the service chain and the offload / onload ports by the encrypted and decrypted traffic filters, with a DMZ if given |

![Editing a macro](../img/grisma/en/macro-dialog.png)

Fill it in and press **Put in the pipeline**. This changes the configuration being edited, not the switch: check and commit it as usual; the check says what x2s thinks of the macro.

> ⚠️ When Extend GRISM is added or changed while its input ports already have rules tables, the dialog lists the rules that applying it deletes (whole tables, or those ports taken out of an ingress). What is deleted can be found again in the history.

> 💡 Disabled ports and FEC can also be changed under System › Settings › Ports, where each change is committed at once (section 8.2).

### 4.5 Text

![Text](../img/grisma/en/text.png)

**CLI text** is the whole configuration as the switch's CLI writes it (as `show configuration` in the terminal), and can be edited here: Tab inserts two spaces, and the edit is taken into the configuration being edited when the cursor leaves the text. When a check fails, the line in error is marked.

**XML** is the run.xml of the configuration being edited, read only; edit with the CLI text or the tables.

### 4.6 Compare

![Compare](../img/grisma/en/compare.png)

The running configuration (red, −) against the one being edited (green, +), line by line; runs of identical lines fold into "N lines the same".

### 4.7 Checking and committing

**Check** puts its result under the bar:

![The check's result](../img/grisma/en/check.png)

- **x2s takes it · applied flow by flow: …**: it can be committed; what follows is how many flows and groups a commit keeps, modifies, adds and removes.
- **applied whole (reason)**: this commit needs the whole script applied again.
- **Same as the running configuration: nothing to commit.**
- **Refused: …**: x2s does not take it; **go to line N** opens the Text tab at the line in error.
- **Rules that do not take effect**: of two flows with the same match and priority only one is kept (a rule without a condition on a port a macro takes, for example); the one that does not take effect is named.

**Commit…** opens the commit dialog, which checks once more:

![Commit the configuration](../img/grisma/en/commit-dialog.png)

1. **Comment**: what the change is for; it shows in the history.
2. **Roll back by itself unless confirmed within N seconds** (10–3600 s, 120 by default): for a change that could cut you off. Press **Keep it** in time after the commit, or the previous revision is put back.
3. **Apply the whole script**: every flow is deleted and added again, the counters are cleared, and traffic stops for a moment. Without it only what changed is touched; the flows that did not change are left alone.
4. Press **Commit**. It ends with "Revision N committed", how it was applied and how long it took.

A commit refused because the running configuration changed means somebody committed a new revision after this editing began: look at Compare, or discard and start again from the new running configuration.

### 4.8 OpenFlow

![OpenFlow](../img/grisma/en/openflow.png)

What the switch holds now, as `ovs-ofctl` dumps it on the bridge, read only: **Flows**, **Groups** and **Ports**. **Filter lines…** shows only the lines holding some text; **Refresh** reads them again.

### 4.9 History

Every commit is a new revision; the last 100 are kept.

![History](../img/grisma/en/history.png)

| Column | What it shows |
|---|---|
| # / Time | the revision number and when it was committed |
| By | the account and the way: web, web terminal, API, restapi, automation (automatic actions), breakout (applied again after a breakout) and so on |
| Comment | the comment given with the commit |
| Applied | how many flows were kept/modified/added/removed and how long it took, or "whole script" |
| State | running, waits for confirmation, confirmed, rolled back |

A click on a row opens that revision on the right:

- **Edit from this one** (operator and above): puts this revision in the editor to change, check and commit as usual.
- **Roll back to it** (operator and above): this revision is committed again as a new revision, flow by flow where it can be; the dialog offers the timed confirmation too.
- **Save under a name**: keeps this revision as a saved configuration (section 4.10).
- **Download**: downloads it.
- Below: **Changes** (against the revision before), **Against running** and the whole **Text**.

### 4.10 Export / Import (saved configurations)

Configurations kept on the switch under a name, at most 500; those the event triggers and the ICMP check put in place are among them. Each is checked by x2s before it is kept, so any of them can be restored; a restore is a commit like any other.

![Export / Import](../img/grisma/en/saved.png)

Along the top:

- **Save the configuration** (operator and above): keeps the running configuration, or the one being edited and not committed, under a name; it may replace the one of that name. An empty name means the date and time.
- **Import a file** (operator and above): a zip (holding run.xml), a run.xml, or the command line's text, up to 4 MB.
- **Export the running one**: download it as **Text**, **XML** or **ZIP**.

The table lists the name, when it was saved, when it was last restored, who saved it, where from, and its rules. A configuration an event trigger uses is marked "trigger N" and cannot be renamed or deleted. A click on a row opens it on the right:

- **Restore** (operator and above): commits it as a new revision; the dialog offers the timed confirmation. The configuration that is running has no such button.
- **Edit**: opens the file in the editor; **Save** writes it back under its name, **Save as…** under another; the switch is not touched. While a file is edited the bar says "Editing the file"; **Leave** ends it.
- **Take into the configuration to commit**: puts its content in the editor to change and commit to the switch; the file stays as it is.
- **Rename**, **Delete**.
- **Download:** ZIP, XML, Text.
- Below: against the running configuration, its text, its XML.

---

## 5. System › Status

![Status](../img/grisma/en/status.png)

Refreshed every 10 seconds:

- **Device**: model, hardware, platform, serial number, MAC, front ports, the address of the management interface eth0.
- **Versions**: GRISM-A, revision, agent, Studio, PicOS, Python.
- **System**: uptime, load, CPU (per core), memory.
- **Services**: GRISM-A agent (web and API), packet path (Open vSwitch), SSH, NTP, SNMP, system log (rsyslog), hardware monitor (PicOS), each with its state, version, listening ports and time running. A port that listens on the switch alone is tagged "this switch only"; the NTP row says whether the clock is synchronised with the server.
- **Flow tables**: the switch chip's two flow tables — **VCAP** (VLAN work before the rules) and **ICAP** (every rule's match and action) — used and total. Their size is fixed and one rule can take several entries; an alert comes at 90%.
- **Disks**: the use of each file system.
- **Temperature, fans, power**: each sensor's temperature, each fan's speed, and whether each power supply is powered.

---

## 6. System › Alerts & events

### 6.1 Alerts & events

![Alerts & events](../img/grisma/en/events.png)

**Active alerts**: severity, what, since when. An operator or above can **Acknowledge** one or **Acknowledge all**; acknowledging only marks an alert as seen, and it stays until its condition clears.

**Events**: sign-ins, commits, setting changes, alerts raised and cleared, firmware and so on, newest first, refreshed every 10 seconds.

- **Every kind** picks a kind (alert, sign-in, system, configuration, engine, firmware); **Search…** searches the text.
- A click on a row shows the whole event (id, level, who, ip and the full text).
- **Load earlier** at the bottom reads older events.
- **Download logs** (admin): the switch's log files (the agent's log, the events kept, the boot and update logs) in one .tar.gz, for troubleshooting.

### 6.2 Alert settings

The switch checks itself every 5 seconds. A condition that lasts the given number of seconds raises an alert, which clears once the value is below "threshold − clear margin". Every raise and clear becomes an event and goes to the SNMP trap targets, the e-mail recipients and the webhooks below. Everyone can read this page; changing it takes the config level. Each card is applied on its own with **Apply**; **Undo changes** drops what was not applied.

![Alert rules](../img/grisma/en/alert-rules.png)

| Rule | What it watches |
|---|---|
| CPU | the whole switch's CPU (the ASIC forwards the traffic; this is the load of the switch's own software) |
| Memory | memory use |
| Disk | the use of any file system |
| Temperature | the chassis temperature sensors (the power supplies' own sensors are left out) |
| Fan fault | a fan that reports a fault or turns at 0 |
| Power supply not powered | a power supply fitted but not powered (the other one carries the switch, without redundancy) |
| Port without link | a port the pipeline uses, enabled, without link; off by default |
| Input drops / Output drops | the share of packets dropped over the threshold, with at least "Min. drops/s" drops a second |
| Port errors | errored packets a second (CRC, frame) |
| Transceiver alarm | a transceiver reading beyond the module's own alarm values |
| Flow table full | the switch chip's flow tables (ICAP, VCAP) nearly full |
| ICMP check failed | the ICMP check's target does not answer (section 8.5) |

Each rule has, as it applies, **On**, **Threshold**, **Clear margin**, **Sustain (s)** and **Severity**. Drops and errors are taken over the last 30 seconds. Hovering over a rule's name explains it.

**SNMP trap targets** (8 at most): every raise and clear is sent as an SNMPv2c trap (PACKETX-MIB, enterprises.49584.3, as GRISM sends them). Each target has an address, a port and a community; **Send a test trap** sends a test (UDP has no answer: look at the receiver).

![SNMP trap targets](../img/grisma/en/alert-traps.png)

**E-mail**: the alerts mailed through an SMTP server. What one check raises is one mail, mails are at least a minute apart, and a mail that fails is tried three times. Set the SMTP server, the encryption (STARTTLS, SSL/TLS, none), port, account, password, sender, recipients (8 at most), whether a cleared alert is mailed too, whether the server's certificate is checked, and the mail language. **Send a test mail** uses the settings shown, applied or not.

![E-mail](../img/grisma/en/alert-mail.png)

**Webhooks** (8 at most): every event of the kinds chosen (alert, configuration, sign-in, system, firmware; none ticked means all) is POSTed as JSON with `X-Grism-Event`, and with a secret also `X-Grism-Signature: sha256=<HMAC of the body>`, as GRISM sends them. **Test** goes to the saved webhook, so apply first.

![Webhooks](../img/grisma/en/webhooks.png)

> 💡 Syslog servers are not set here: sending syslog is one of the automatic actions (section 6.3).

### 6.3 Automatic actions

What the switch does by itself when something happens: a syslog line, a saved configuration put in place, ports taken down or up. Everyone can read this page; changing it takes the config level.

![Automatic actions](../img/grisma/en/automation.png)

Each **trigger** is "When (these events) → Then (these actions)", 64 triggers at most and 16 actions each. Folded, a trigger is one line, such as "When The ICMP target answers again → put … in place"; one not filled in is tagged "to fill in". A click on a trigger edits it:

![A trigger being edited](../img/grisma/en/automation-edit.png)

- **On**, the name (for example "P1 down → backup configuration"), **Remove**, **Done**.
- **When**: **Choose events** picks them from a grouped list: Logs (alerts and events, alerts), ICMP check (the target stops answering, answers again), Ports (a port's link changes, goes down, comes up, is switched on or off), Traffic (drops or errors received or sent over a rate), Resources, Power supplies, System (with "Every second"), Sign-in and access, Configuration, Files. An event in grey is one this trigger's actions never run for.
- **Then**: **Add an action**, pick its kind and fill it in.

| Action | What it does |
|---|---|
| Send a syslog line | Sends the event's record to a server by syslog (UDP); runs for the two log events only. **Try** sends a test |
| Put a saved configuration in place | Commits a saved configuration as the running one (in the history by "event trigger"); nothing happens when it is running already |
| Put a saved configuration in place on another GRISM-A | Signs in to another GRISM-A with the account given, has it put one of its own saved configurations in place, and signs out. **Try** checks the sign-in first |
| Toggle ports | Each port under "Ports" is turned the other way: a port with link goes down, one without comes up |
| Take ports up / Take ports down | Takes the ports under "Ports" up or down (down, the device at the other end sees the link go) |
| Ports follow the triggering port | When the triggering port goes down the ports go down, and come up when it comes back; the usual inline use, so the device on the other side also sees the link go and takes its backup path |
| Keep ports up / Keep ports down | Checked every second, keeps the ports up or down; use the "Every second" event |
| Ports follow a chosen port | Checked every second, keeps the ports the same as "Follows"; use the "Every second" event |

Each kind of action runs for some events only: a syslog line for the two log events; putting a configuration in place (here or on another GRISM-A), taking ports up and taking ports down for the port, traffic, power and ICMP check events; toggling ports for a port's link events; following the triggering port for a port's link events and a port switched on or off; the keep and follow-a-chosen-port actions for "Every second". A port's event (link, traffic) runs an action only when its port is one of the action's **Triggering ports**. A trigger on an ICMP check event can be for one target or for any. **What each action does** at the top right has every action's full description.

> ⚠️ The port actions set the switch port's state directly; that is not a commit and is not in the history. The next commit of the configuration, or a restart, puts every port back as the configuration says (a "keep" action sets it again within a second). To keep a port down for good, use System › Settings › Ports.

**＋ Add…** offers templates, to be completed afterwards:

- A syslog server (the alerts and events)
- A syslog server (the alerts, raised and cleared)
- The ICMP check's target stops or starts answering → a saved configuration (two triggers)
- A port goes down or up → other ports follow it
- A port goes down → put a saved configuration in place
- An empty trigger

Nothing takes effect until **Apply**; **Undo changes** drops what was not applied. A field that is missing or out of range is highlighted, and Apply stays off meanwhile.

**Recent runs** at the bottom lists the time, trigger, event, action and result.

---

## 7. System › Terminal

The switch's `grisma` command line in the browser, run as the account signed in, which can do exactly what that account may; a revision committed here is recorded as "web terminal".

![Terminal](../img/grisma/en/terminal.png)

- `help` lists the commands, `configure` edits the configuration, `show configuration` shows the running one.
- Tab completes, ↑ ↓ recall earlier commands, Ctrl+L clears the screen, Ctrl+C drops the line being typed.
- After a commit, confirmation or rollback in the terminal, the page's running configuration follows.
- The commands that read a file on the switch (`load FILE`, `commit FILE`) and `edit` are not available in the web terminal; the Pipeline's Text tab is the editor.
- A session ends with `exit`, or after 30 minutes without a command; **Open a new session** starts another. It keeps running behind the other System pages.

---

## 8. System › Settings

The settings are these pages. Management, Ports, Breakout, SNMP and ICMP check are read by everyone (what changing them takes is given in each section); Accounts, Sign-in, API tokens, Backup / restore, Firmware and Restart / shut down are shown to administrators only.

### 8.1 Management

![Management](../img/grisma/en/network.png)

**Management address** (admin): the address this page, SSH and GRISM Manager reach the switch at (eth0): address, netmask, gateway, and **Confirm within** (seconds, 0 for no hold, 120 by default). **Apply** asks first:

- With a hold, the switch moves to the new address; sign in at the new address within the time and press **Keep it**, or the old address comes back by itself. Meanwhile the page links to the new address and offers **Keep it** / **Go back now**.
- With 0, there is no way back from the page: a wrong address needs the console.
- GRISM Manager and anything else that reaches the switch by its address will need the new one.

**NTP** (config): the switch's time comes from this server (ntpd). **Ask it** queries the server and shows the offset; the server is asked before **Save** keeps it too. The top right shows the switch's time and whether it is synchronised.

**Name servers** (config): up to three DNS servers and the search domains. **Test** looks the name beside it up at each server (pool.ntp.org unless changed), saved or not.

### 8.2 Ports

![Ports](../img/grisma/en/portcfg.png)

Each port's link and three settings (config and above):

- **Speed**: auto or a given speed; the switch's own setting.
- **State** (enabled): the `link_state` macro.
- **FEC**: the `fec` macro, only on ports that take it (25G, 40G, 100G).

State and FEC are part of the pipeline: each change is a commit in the history and stays through later commits. The management port cannot be disabled here, so the switch is not lost. While a commit waits for its confirmation, state and FEC wait until it is kept or rolled back.

### 8.3 Breakout

![Breakout](../img/grisma/en/breakout.png)

A port that can break out runs as one port or as four (P49 becomes P49_1 to P49_4). The table lists each such port, what it is now and its speeds; an administrator can **Break out into four** or go **Back to one port**.

> ⚠️ A breakout or join **restarts the switch at once**: no traffic passes for a few minutes, and the page loses the switch until it is back. The running configuration is applied again after the start (by "breakout" in the history). A change is refused when the configuration names a port that would go: take it out of the rules first.

### 8.4 SNMP

![SNMP](../img/grisma/en/snmp.png)

- **SNMP** (config): whether the switch's SNMP agent (PicOS) answers on the network, and its read-only community; **Save**.
- **MIB files**: the MIBs for a management station: PACKETX-MIB.txt (the alert traps this switch sends), pica_private_mib.txt (what the SNMP agent answers: CPU, memory, temperature, fans, power supplies, transceivers) and pica_private_trap_mib.txt (PicOS's own traps).
- **SNMP trap**: the trap targets are set under Alerts & events › Alert settings › SNMP trap targets; **Open the SNMP trap targets**.
- **Syslog**: syslog servers are set in the automatic actions; **Open the automatic actions**.

### 8.5 ICMP check

The switch pings one or more addresses every half second. When a target stops or starts answering, the automatic actions' events "The ICMP target stops answering" / "The ICMP target answers again" fire; which configuration to switch to (or whom to tell, which ports to take down or up) is set in the automatic actions.

![ICMP check](../img/grisma/en/icmp.png)

How it works (the page says so too):

1. The pings come from br0, the switch's own port (`local` in the rules), at the bridge's own address.
2. Each target's pings go out of the port it is behind (a rule `local` → that port), and the answers come back by a rule on that port matching br0's MAC → `local`.
3. 2 pings in a row without an answer fire "The ICMP target stops answering"; the first answer after them fires "answers again". What is missed while a configuration is being committed, and for 5 seconds after, does not count.
4. Every saved configuration the switch is switched to must carry those two rules: without them it cannot reach the target after a switch, and cannot switch back (or keeps switching).

The settings (config and above): **Check** (on/off), **The bridge's own address** and its netmask, and the **Targets** (8 at most): name (optional), address checked, check port, and its own address in that network (only for a target outside the bridge's network). **Save**.

Further down:

- **The check**: each target answering, not answering or checking, and its last answer.
- **The rules the check needs, in the configurations switched to**: whether each configuration the triggers put in place carries the rules; **Put the rules in them** adds the missing ones in one go (the files are saved again, checked by x2s). It also says when the running configuration lacks them.
- **Rules left of targets taken out**: check rules still in the configurations after a target was taken out or its port changed; **Take them out of the configurations…**.
- **What follows (automatic actions)**: the triggers on the check's events; **Make the two switching triggers** puts the "ICMP check's target stops or starts answering → a saved configuration" template on the automatic actions page (nothing happens until it is applied there), and **Open the automatic actions** goes there.

### 8.6 Accounts

![Accounts](../img/grisma/en/accounts.png)

(admin) A row per account: its name, its level (a list; a change takes effect at once), tags and the sessions it has open. The tags:

- **factory password**: the account still has the password it shipped with; change it.
- **kept**: packetx cannot be deleted; GRISM Manager signs in with it.
- **service**: an account a function such as the automatic actions uses; deleting it stops that function.

**Set password** sets an account's password (no current password needed; its other sessions end); **Delete** deletes the account and ends its sessions (not your own).

**New account**: name, level and the password twice. A password has at least 8 characters and is not the account's name.

![New account](../img/grisma/en/account-new.png)

### 8.7 Sign-in

![Sign-in](../img/grisma/en/signin.png)

(admin) **TACACS+**: with **Sign in through TACACS+** ticked, a sign-in asks the TACACS+ server, and the level is the server's priv-lvl for service=shell: 15 admin, 10–14 config, 5–9 operator, 1–4 view, 0 refused. A server that cannot be reached leaves the sign-in to the local accounts, so the switch is not locked out; a server that answers no is final.

- Fill in **Server address**, **Port** (49), **Shared secret** and **Timeout (s)**. A secret already set is not shown and stays when the field is left empty; it can be cleared with a tick.
- **When the server gives no priv-lvl**: view-only, or refuse the sign-in.
- **Try a sign-in**: an account and password and **Try** show the level it would get, or why not.

**Local-login hosts**: from these addresses or networks a sign-in uses the local accounts even with TACACS+ on; one a line, such as 192.168.1.56 or 10.0.0.0/24. **Add my address** adds the address you are at. When GRISM Manager's address is not in the list the page warns: with TACACS+ on, the manager could not sign in with this switch's local administrator.

Nothing takes effect until **Save**.

### 8.8 API tokens

![API tokens](../img/grisma/en/tokens.png)

(admin) A token signs a program in (GRISM Manager, a script) at its own level. **New token** takes a name, a level (view, operator, config), the days until it expires (0 for never) and the addresses it may come from; the token is shown once when made, so copy it then. The list gives each token's level, addresses, expiry and last use; **Delete** deletes one at once.

> 💡 Tokens named `gm-…` are made and used by GRISM Manager to manage this switch; check before deleting one.

### 8.9 Backup / restore

![Backup / restore](../img/grisma/en/backup.png)

(admin)

- **Backup**: **Make a backup**, then **Download** it. A backup holds the configuration, the accounts and settings, the saved configurations and the agent's own settings (account levels, sign-in); not the TLS key, the root CA, the API tokens or the history.
- **Restore**: pick a backup of this page, or the old web console's grismA-backup, and press **Upload and check**. What it would change is listed first (the kind of file, where it was made, accounts added and removed, saved configurations, the configuration; a backup of another model is pointed out); then **Restore**. The configuration goes in as one commit (in the history), with no restart, and the management address stays.
- **Factory reset**: the shipped accounts and settings come back; the configuration, the saved configurations, the agent's settings and the API tokens are emptied, and GRISM Manager has to add this switch again. The history stays. **Keep the management address** is ticked by default; unticked, the management address goes back to 192.168.1.140/24 too, and from another network the page loses the switch. Sign in again with a shipped account afterwards.

> ⚠️ A factory reset cannot be undone: make and download a backup first.

### 8.10 Firmware

![Firmware](../img/grisma/en/firmware.png)

(admin) **Running**: version and revision, agent version, architecture, the **Previous** version, and the last change (update or rollback, its result, when and by whom); **The installer's log** opens the last one.

- **Update the firmware**: pick a GRISM-A package `grism-a-agent-<version>-<arch>.tgz` (or the same in the Go console's format, `grism-a-from-go-<version>-<arch>.tar.gz`), press **Upload and check**, and **Install** once the package and version are right. The page loses the switch for about half a minute while the service restarts; traffic is not interrupted. Sign in again afterwards. The configuration, the accounts and the settings stay.
- **Going back**: the previous version is kept; **Back to <version>** returns to it, again in about half a minute with traffic uninterrupted.
- Uploading the Go console's own firmware (5.x) goes back to the Go console instead: the page first says what is kept and what is not, and asks for a tick before it goes; the switch removes the GRISM-A agent and restarts twice (about 5–10 minutes).

### 8.11 Restart / shut down

![Restart / shut down](../img/grisma/en/power.png)

(admin) The top right shows how long the switch has been up.

- **Restart**: the configuration and every setting stay; no traffic passes until the switch has started again, a few minutes, and the page waits for it.
- **Shut down**: the switch stops and no traffic passes. It cannot be started over the network: someone has to take its power off and put it on again.

Both ask first. They are refused while a commit or a management address waits for its confirmation.

---

## 9. Common tasks

### Adding a forwarding rule

1. Pipeline › Filters: **Add a filter** and give it conditions (`ip.addr == 10.168.1.1`, for example).
2. When the packets need changing (a VLAN put on, say), Outputs: **Add an output**, pick its ports and add the actions.
3. Rules: open the ingress's table (or **+ Add an ingress**), **+ Add a rule**, add the filters and the destination; drag it into place (the first rule that matches decides).
4. **Check** until it says "x2s takes it".
5. **Commit…** with a comment; tick the timed confirmation when the change could cut you off. Check the traffic after the commit, then press **Keep it**.

### Going back to an earlier revision

1. Pipeline › History, click the revision to go back to.
2. Look at **Against running**.
3. **Roll back to it** and commit. It becomes a new revision; the history keeps the others.

### Keeping a configuration to switch to later

1. Pipeline › Export / Import: **Save the configuration**, the running one or the one being edited, under a name.
2. When needed, click it and press **Restore**.
3. To switch by itself when something happens, see the next task.

### Switching to a backup configuration when a port goes down

1. Save the backup configuration first.
2. System › Alerts & events › Automatic actions: **＋ Add…**, "A port goes down → put a saved configuration in place".
3. Pick the triggering port and the saved configuration in the action, press **Done**, then **Apply**.
4. Look at **Recent runs** and the history (by "event trigger") afterwards.

### Switching between two configurations by the ICMP check

1. Prepare two saved configurations: the usual one, and the one for when the target stops answering.
2. System › Settings › ICMP check: tick **Check**, fill in the bridge's address and the targets (address and check port), **Save**.
3. **Make the two switching triggers**; on the automatic actions page pick a configuration for "stops answering" and one for "answers again", and **Apply**.
4. Back on the ICMP check page, **Put the rules in them** under "The rules the check needs".
5. Check that the target is "answering".

### Sending the events to a syslog server

1. System › Alerts & events › Automatic actions: **＋ Add…**, "A syslog server (the alerts and events)" or "A syslog server (the alerts, raised and cleared)".
2. Fill in the syslog server and port, and **Try** it.
3. **Done**, then **Apply**.

### Changing the management address

1. System › Settings › Management: the new address, netmask and gateway, keeping the confirmation at 120 seconds.
2. **Apply** and confirm.
3. Within the time, open the page at the new address, sign in, and press **Keep it**.
4. Change the address in GRISM Manager and anything else that reaches the switch by it.

### Updating the firmware

1. System › Settings › Backup / restore: **Make a backup** and download it.
2. Firmware: pick the package, **Upload and check**, and **Install** when the version is right.
3. Sign in again after about half a minute and check the version in the footer and on the Firmware page.
4. If something is wrong, **Back to <previous version>**.

---

## 10. Troubleshooting

| What you see | Why, and what to do |
|---|---|
| "Too many failed sign-ins from this address" | Too many failed sign-ins in a short time; try again in a few minutes |
| A control is missing, or the page asks for a level | The account's level is too low; an administrator can change it under System › Settings › Accounts |
| A change does not take effect | Does the bar say "Not committed"? What is being edited reaches the switch only through **Commit…** |
| A commit is refused because the running configuration changed | Someone committed a new revision after this editing began; look at Compare, or discard and edit again |
| The check says "Refused" | **go to line N** and fix that line as the message says |
| A row is dimmed and "never reached" | A rule above it without a condition takes every packet; reorder, or give it a condition |
| You want "does not match F2" | A rule has no "not"; use `!=` in the filter's conditions |
| An ingress may have one rule only | The configuration has a `match-mode` line, or a filter that tests an IPv6 address |
| A table says "ingress taken over by extend_grism" | The Extend GRISM macro takes those ports' traffic; the table's rules do not work |
| **Commit…** cannot be pressed | Nothing changed, or a commit waits for its confirmation: keep it or roll it back first |
| The previous revision came back by itself after a commit | The commit had a timed confirmation and **Keep it** was not pressed; the history says "rolled back" |
| A port taken down came up again | Port actions of the automatic actions are not commits; the next commit or restart puts the configuration's state back. Keep a port down under Settings › Ports |
| After an ICMP switch the switch does not switch back | The configuration switched to lacks the check's rules; **Put the rules in them** on the ICMP check page |
| A transceiver says "no light" | No fibre, or nothing lit at the other end |
| A flow-table alert at 90% | The chip's flow tables have a fixed size and one rule can take several entries; use fewer rules or conditions |
| A breakout is refused | The configuration names a port that would go; take it out of the rules first |
| GRISM Manager cannot sign in after TACACS+ was turned on | Add the manager's address to the local-login hosts under Sign-in |
| The terminal says its session has ended | 30 minutes without a command, or `exit`; **Open a new session** |

---

## Appendix: keyboard

| Keys | What they do |
|---|---|
| `Ctrl` + `Z` / `Ctrl` + `Shift` + `Z` (or `Ctrl` + `Y`) | Pipeline: undo / redo (with the cursor outside a field) |
| `Esc` | Leave a rule being edited as it was; close the ingress editor |
| `Enter` | In a rule's note field: finish the rule |
| `Tab` | Text tab: insert two spaces; terminal: complete a command |
| `↑` `↓` | Terminal: earlier commands |
| `Ctrl` + `L` | Terminal: clear the screen |
| `Ctrl` + `C` | Terminal: drop the line being typed |
