# Traffic by country: which end of a flow counts, and how

The "Traffic › Countries" page (`get_country_counter` in the API) adds traffic up by country. Since 6.6.261110 / 7.6.261110 (engines 2.11.44 / 2.9.47, Studio 2.269.0) it has two ways of doing so: **the default is exactly what it always did**; only once you give the ports a WAN/LAN side, or list the local networks, does it count the remote end alone and tell inbound from outbound. This page spells out both, and the order in which a flow is decided.

## What holds in both modes

- **The unit is a flow**, not a packet. A flow is counted when it leaves the flow table: idle timeout (30 s by default), active timeout (7200 s), 5 s after a TCP FIN/RST, or when the counters are cleared. The page therefore lags the traffic by one timeout.
- Each of a flow's two addresses is looked up once in the DB-IP country database (`dbip-country-YYYY-MM.mmdb`, replaceable under Settings › Services), giving a two-letter country or "not found". Private addresses, TEST-NET and unallocated space are not found. A new database needs no engine restart: after the upload the engine reloads its configuration once and opens it (a second or two without forwarding; an instant config is cleared). Flows already open keep the country they were given; new ones use the new database.
- A flow's packets and bytes are **both directions summed**. The flow's **first packet** sets its source → destination direction, and the port it arrived on is remembered.
- IPv4 and IPv6 flows are both counted (IPv6 from engines 2.11.63 / 2.9.78; IPv4 only before), by the same rules and into the same table. Flow tracking (`flow` for IPv4, `flowv6` for IPv6) and `mmdb_country_counter` must be on and the database loaded.

## Mode one: both (the default)

With nothing configured this is the mode, and it is unchanged from earlier releases. For each flow:

1. If the source has a country, that country gets the whole flow (packets, bytes, flows + 1).
2. If the destination has a country and it differs from the source's, that country gets the whole flow too; the same country only once.
3. An end without a country adds nothing; a flow with neither (private to private, say) is not counted at all.
4. No direction: `in_*` / `out_*` stay 0, and so do `local` / `unknown` / `undirected`.

So a flow between two countries appears under both, the countries' sum can approach twice the traffic, and this site's own public addresses show up as their country, usually as the biggest row.

## Mode two: remote

It is on as soon as **any port** has a side (`side` = `wan` or `lan`) or `countryLocalNetworks` is not empty. Each flow is decided in this order:

1. Is each end local? An address inside one of the `countryLocalNetworks` networks, or a private one (10/8, 172.16/12, 192.168/16, 100.64/10, 169.254/16, 127/8; for IPv6 fc00::/7, fe80::/10, ::1 and multicast that stays in the site, such as ff02::), is local.
2. Both ends local: the whole flow goes to **local**, no country.
3. Exactly one end local: the other end is the remote end.
4. Neither end local: the side of the port the **first packet arrived on** decides. `wan` makes the source the remote end (the remote opened the flow); `lan` makes the destination the remote end (opened locally).
5. With the remote end known, if it has a country **that country alone** gets the whole flow, split by direction: `in_*` is traffic from the remote end to the local one, `out_*` the other way; a flow the remote end opened counts in `in_flows`, one opened locally in `out_flows`. A remote end without a country sends the whole flow to **unknown**.
6. A flow nothing could place (both ends public, neither listed, the port without a side) goes to **undirected** and is **also counted the both way, under both countries**. A number in that row means a port or a network is still unconfigured.

Two things easily confused:

- `in` / `out` is the **direction of the traffic**; `in_flows` / `out_flows` is **who opened the flow**. A local user downloading a file is one `out_flows` with a large `in_bytes`.
- Inside hosts usually have public IPv6 addresses, with no private range to tell them by as in IPv4. To tell inbound from outbound, put the site's IPv6 network in the list or give the ports a side; otherwise an IPv6 flow between two public addresses ends up in undirected.
- The list wins over the port side, and a private address is local whatever port it came in on.

### A public address on the LAN side

With a side on both the WAN and the LAN port, no list is needed. A local public host connecting out has its first packet arrive on the LAN port, so the source is local; a connection from outside arrives first on the WAN port, so the source is remote. The list is for the cases where the ports cannot tell the sides apart, most often a SPAN that mirrors both directions into one port, or only one side cabled.

## Examples

The five flows used to verify it (DB-IP 2025-10 says: 8.8.8.8 and 8.8.4.4 US, 168.95.1.1 TW, 1.1.1.1 AU, 31.13.87.52 TW, 203.0.113.5 not found), under four settings:

| Flow (first packet's direction) | both | ingress port side=wan | ingress port side=lan | list 203.0.113.0/24, no side |
|---|---|---|---|---|
| 192.168.50.10 → 8.8.8.8 | US | US, opened locally | US, opened locally | US, opened locally |
| 168.95.1.1 → 1.1.1.1 | TW and AU, once each | TW, opened by the remote | AU, opened locally | undirected, plus TW and AU once each |
| 203.0.113.5 → 8.8.4.4 | US | unknown | US, opened locally | US, opened locally |
| 10.0.0.1 → 10.0.0.2 | not counted | local | local | local |
| 31.13.87.52 → 192.168.50.11 | TW | TW, opened by the remote | TW, opened by the remote | TW, opened by the remote |

Measured on a G8S-MEC and a Q16 under all four settings, the boxes matched this table exactly.

## How to set it

- **A port's side**: Settings › Interfaces has a new column per port, WAN, LAN or none. Only the ports you changed are sent; a side change reloads the engine configuration and traffic pauses for a few seconds. In the API:
  ```xml
  <configSet reboot="no">
    <interfaces><ports><find name="P0"><side>wan</side></find></ports></interfaces>
    <interfaces><ports><find name="P1"><side>lan</side></find></ports></interfaces>
  </configSet>
  ```
  `<side></side>` takes it away.
- **Local networks**: the "Local networks" field of the Flow tracking card under Settings › Packet handling: IPv4 or IPv6 addresses or networks (IPv6 needs engine 2.11.63 / 2.9.78; an older one skips such an entry), separated by spaces, commas or semicolons; an entry that does not parse is skipped. IPv4 and IPv6 share one mode: a list of IPv6 networks alone puts the IPv4 flows in the remote mode too, so name the IPv4 networks as well. In the API:
  ```xml
  <configSet reboot="no"><args><countryLocalNetworks>203.0.113.0/24, 198.51.100.7, 2001:db8::/32</countryLocalNetworks></args></configSet>
  ```
  An empty element clears it.
- **The ports counted** (engines 2.11.58 / 2.9.72, Studio 2.442.0): "Traffic by country: the ports counted" on the same card, nothing selected for every port; see the next section. API:
  ```xml
  <configSet reboot="no"><args><countryPorts>P0,P2</countryPorts></args></configSet>
  ```
  An empty element is every port; a name the device has no port for is skipped, with a warning in the system log.
- These settings all appear in the raw configuration XML (`get_config_xml`) and are carried across a firmware update.

## Counting some ports only

By default what comes in on every port is counted. The flow table keeps one entry for a connection whatever port its packets come in on, its counts being of all of them, so **the same traffic is counted once for every port it comes in on**: two mirrors of one link, or a chain that sends packets through a LOOP port for a second pass.

With ports named in `countryPorts`:

- only the packets and bytes that **came in on those ports** count; the same connection seen on another port adds nothing.
- a connection none of whose packets came in there is left out altogether, the flow count included.
- two named ports that see the same traffic still count it twice: name the one to go by.
- an inline pair carries one direction on each port, so naming one of them gives that direction alone. Name both for both.
- which end is local is decided as before, by the side of the port the first packet came in on, named or not.
- the `country.iso_code` filter, the flow table and NetFlow are not affected.

## The JSON

Each entry of `country_counter[]` keeps the three fields it always had, `iso_code`, `packets`, `bytes`, meaning in both modes "both directions of every flow the country was in", so an older reader is unaffected. The new fields sit beside them:

| Field | Meaning |
|---|---|
| `flows` | flows counted under the country |
| `in_packets` / `in_bytes` | traffic from the remote end to the local one (non-zero in the remote mode only) |
| `out_packets` / `out_bytes` | traffic from the local end to the remote one |
| `in_flows` / `out_flows` | flows opened by the remote / the local end |
| top-level `mode` | `both` or `remote` |
| top-level `local` / `unknown` / `undirected` | each `{packets, bytes, flows}`, as above |
| top-level `ports` | the ports counted, such as `["P0","P2"]`; an empty list for every port (engines 2.11.58 / 2.9.72; absent before) |
| top-level `ipv6` | `true`: IPv6 flows are counted too (a field since engines 2.11.63 / 2.9.78) |

The Studio's country page says which mode is in force; in the remote mode it adds the inbound, outbound and "flows in / out" columns, and "local to local" follows the countries when it is not zero. `unknown` and `undirected` are in the JSON only; the page does not list them, so as not to raise questions it cannot answer there.

## What the mode does not change

- The `country.iso_code` filter is as before: it matches when either end is in that country, this site's own public addresses included.
- Country lists update live (engines 2.11.60 / 2.9.75): a `runN.xml` holding only `country.iso_code ==` filters, every value exactly two letters (`US`, upper case like the database), loads live like the IP and domain lists, with no full reload; anything else reloads the whole configuration as before. A flow's countries are looked up when it starts, so a flow that started while no country filter was loaded is matched only once it ends and a new one starts.
- The `country.iso_code` filter compares IPv6 flows too from engines 2.11.63 / 2.9.78, with `flowv6` on. In earlier versions an IPv6 packet never matched `==` and always matched `!=`; after the update, existing country rules start to act on IPv6 traffic, so check rules such as "drop what is not from country X" or "block country Y" before updating.
- The `filter` of a NetFlow target or a flow syslog target takes a country filter too from engines 2.11.64 / 2.9.79, to send only the flows of one country (or all but those), IPv4 and IPv6 alike. In earlier versions `==` there sent nothing and `!=` sent everything.
- A change of side, of the list or of the ports counted reloads the engine configuration and the counters start from zero; so does "clear counters". The country page's own Clear (`clear_country_counter` in the API, operator level) zeroes the country statistics alone; port, filter and flow counters stay.
