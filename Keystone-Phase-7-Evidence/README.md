# Keystone Financial · Phase 7 evidence

**Evidence review · December 31, 2026** · [Portfolio](../README.md) · [Detection review](../docs/phase-1-secops.md#phase-6-detection-review) · [KQL files](queries/)

**Conclusion** · A MySQL ransom attempt and external Administrator RDP sign-in were observed. Data theft, successful deletion and malicious persistence remain unverified. [Read the concise conclusion](../README.md#phase-7--investigation-conclusion).

![My question — The Administrator logon succeeded, but the IP field was blank. Where else could I look?](../assets/reflections/missing-ip.svg)

## 1 · A second record filled in the blank

I narrowed my search to three minutes around the alert. Two rows on the same VM shared a timestamp, account and **logon ID**. That last field gave me a stronger link than the timestamp alone.

| Dec 31, EST | Account | Logon type | Logon ID | Remote IP | Protocol |
| --- | --- | --- | --- | --- | --- |
| 11:13:21 AM | administrator | Network | 22906895 | Blank | Blank |
| 11:13:21 AM | administrator | Network | 22906895 | 220.124.99.98 | NTLM |

[Session check](queries/04-session-check.kql) · [Remote desktop check](queries/05-remote-interactive.kql)

I counted one network session. The two remote interactive records at 4:01 AM belonged to my own Azure Bastion login. I found no evidence of an outside RDP desktop session in that export.

<details>
<summary><strong>Defender case screenshot · Why I checked more than the severity</strong></summary>

![Windows Sentinel rule and linked Defender case showing medium severity, high device risk and medium exposure](screenshots/windows-case.webp)

The alert was medium severity. The device risk was high. The screenshot establishes the rule and case context. The source address came from the separate logon export above.

</details>

### Same IP, two sessions

![What changed my thinking — I almost counted these as duplicates. Same IP, same account, just three seconds apart. Then I checked the logon IDs.](../assets/reflections/duplicates.svg)

| Dec 31, EST | Source IP | Administrator logon ID | What I counted |
| --- | --- | --- | --- |
| 7:30:46 AM | 194.180.49.141 | 11169995 | Two rows, one network session. One row had a blank IP. |
| 7:30:49 AM | 194.180.49.141 | 11174122 | A second network session |

In my refreshed Windows export, nine successful records mapped to five distinct logon IDs. I learned to compare the device, time and [logon ID](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-devicelogonevents-table) before counting sessions. A new ID alone tells me nothing about a reboot or how many people were involved.

For a different IP, `80.94.95.83`, Defender showed London, England, while [IPWHOIS](https://ipwhois.net/ipv4/80.94.95.83) showed Zürich, Switzerland. I kept both estimates on the map and counted the address once.

## 2 · The ransom demand came first

![Defender timeline showing a peak of 52 events in the 11 PM bucket on December 30](screenshots/mysql-timeline.webp)

The chart showed me where to look. I used the source timestamps to measure the **53-second burst** and matched MySQL connections to statements on the same host in that window.

| Dec 31, UTC | Connection | Selected evidence from the log |
| --- | --- | --- |
| 04:30:05.099 | 40 | A message demanded 0.0166 BTC and claimed the data was already backed up. |
| 04:30:07.772 | 45 | The first visible request for financial table contents targeted the synthetic credentials table. |
| 04:30:41.206 | 82 | A command requested deletion of the financial database. |

The log shows what the server received. It cannot prove what the sender downloaded or deleted.

[Authentication query](queries/01-mysql-auth.kql) · [SQL activity query](queries/02-mysql-statements.kql)

## 3 · Both rules fired. How soon did I know?

[![Sentinel examples comparing a 14-minute Windows alert interval with a MySQL interval over three hours](../assets/sentinel-alert-comparison.svg)](../docs/phase-1-secops.md#how-i-measured-the-alert-delay)

The first MySQL alert record measured **3 h 24 min 12 s** from activity to alert. The login rule detected authentication. Reading the SQL statements uncovered the demand. [Check the interval in KQL](queries/06-alert-delay.kql).

## Two logon IDs and two token types

![My working hypothesis — OneDrive caught my eye first. Then I noticed that just six processes used the second logon ID. Could Windows have created two security contexts for one desktop sign-in?](../assets/reflections/tokens.svg)

**December 31, 2026 · 1:38:03 PM EST** · Two Administrator remote interactive logon IDs appeared in the same second from the same public IP. The earlier Bastion session was mine. Authorization for this later sign-in remains unresolved.

| Logon ID | Full token | Limited token | What stood out |
| --- | ---: | ---: | --- |
| 30680455 | 6 | 0 | Four taskhostw.exe and two dllhost.exe events, all high integrity |
| 30680540 | 0 | 83 | 19 low, 63 medium and one high integrity event |

All 89 events in the two-ID process export are accounted for. **Only 63 carried the RDP flag.** The high-integrity `ctfmon.exe` event still had a limited token. Checking both fields kept me from treating integrity level as a shortcut for token type.

**Phase 10 follow-up · Pair confirmed.** In the post-breach Security log, Event 4624 records 73320 and 73322 each identify the other logon ID in `TargetLinkedLogonId`. Both occurred at 18:38:03 UTC on December 31. This supports one RDP sign-in with paired logon contexts. The operator remains unknown. [See pages 6–7](../docs/Keystone-Incident-Report.pdf#page=6).

## Scheduled task review

![My question about persistence. Could someone have planted a scheduled task? I compared the changes with my own sign-in.](../assets/reflections/tasks.svg)

**Dec 31, 2026 · 1:38:03 PM EST** — Administrator signed in through Remote Desktop. The timelines show selected events in order. Totals cover unequal observation windows.

![Before RDP, 13 task events. My authorized Bastion login was followed by OneDrive task updates.](../assets/tasks-before.svg)

![After RDP, 24 task events. SoftLanding appeared after 20 seconds, followed by OneDrive setup and 16 SoftLanding events at 2:08 PM.](../assets/tasks-after.svg)

**What changed?** The export contains 37 task events across 25 distinct task names. After the sign-in, all 24 events list Administrator as the initiating account. That identifies the account context. It does not establish who requested the changes.

| Evidence | What I checked |
| --- | --- |
| My Bastion session | At 4:04:40 AM, OneDrive updated the startup task for my account. Its launcher path included version `26.228.1122.0005`. |
| Administrator session | At 1:40:16 PM, OneDrive created three tasks. At 1:41:09 PM the startup path changed from `25.087.0506.0001` to the version seen earlier under my account. |
| SoftLanding | The first creation followed the sign-in by 20 seconds. At 2:08:01 PM the same folder recorded 11 creations and five deletions. The creation records reference COM handlers. Their targets still need verification. |
| File activity | 106 file events carried a OneDrive setup argument for startup registration. Those rows describe file operations. The scheduled task export shows seven OneDrive task events under Administrator. |

**Assessment** · The OneDrive pattern is consistent with per-user setup and an update. Task registration alone does not demonstrate task execution or malicious persistence. The two periods differ in length and actual VM uptime remains unverified.

## Microsoft Learn references

Microsoft Learn was consulted frequently during this AI-assisted investigation to check how Defender records authentication, remote processes and token elevation.

- [DeviceLogonEvents](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-devicelogonevents-table) — distinguish network and remote interactive logons and interpret logon IDs within a boot period.
- [DeviceProcessEvents](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/deviceprocessevents) — check the RDP flag, process integrity and elevation fields separately.
- [Token elevation types](https://learn.microsoft.com/en-us/windows/win32/api/winnt/ne-winnt-token_elevation_type) and [Security event 4624](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624) — distinguish full and limited tokens and identify the evidence needed to establish pairing.

## Query and evidence register

**Course exposure reference** · `2026-12-31T01:38:22.3426143Z` (December 30, 8:38:22 PM EST). This is the instructor’s device telemetry reference. The exact time the network rule changed remains unverified.

This register combines Phase 6 observations with Phase 7 follow-up evidence. The links open **adapted, read-only queries**. I haven’t rerun the revised versions. Counts refer to the original exports. A later collection can return more rows.

| Query | Source | What I checked |
| --- | --- | --- |
| [01 · MySQL logins](queries/01-mysql-auth.kql) | Export 11 · 81 rows | 15 denials, 62 named candidates and four blank connections needing review |
| [02 · SQL statements](queries/02-mysql-statements.kql) | Export 12 · 183 rows | Statement order and connection IDs |
| [03 · Windows logons](queries/03-windows-logons.kql) | Export 13 · 26 rows | 19 failures and seven success records, including three blank IP fields |
| [03A · Successful logons](queries/03-windows-logons.kql) | Refreshed export · 9 rows | Success filter enabled. Five logon IDs across three public IPs. |
| [04 · Session check](queries/04-session-check.kql) | Export 14 · 7 rows | Two Administrator records matched one session |
| [05 · Remote interactive](queries/05-remote-interactive.kql) | Export 15 · 2 rows | One authorized session |
| [06 · Alert timing](queries/06-alert-delay.kql) | Export 16 · 65 rows | 65 distinct MySQL alert IDs across two batches |
| [04E · Token comparison](queries/04E-token-elevation.kql) | 04B–04E · December 31 | 96 Administrator process records, 89 with the two selected IDs, 12 authentication rows and four token groups |
| [05B · Scheduled tasks](queries/05B-scheduled-tasks.kql) | 05A · 855 file events and 05B · 37 task events | Compared account, task action and executable path before and after RDP |
| [07 · Targeted process check](queries/07-process-check.kql) | Reported empty result | No matches in the filtered 17-minute window. Wider process review pending. |

<details>
<summary><strong>Investigation methodology · What changed in the helper queries?</strong></summary>

- I used the hostname shown in both sets of exports. The Windows filter compares the hostname before any domain suffix. Queries 01–03 adapt the instructor’s helpers. Queries 04–07 document AI-assisted follow-ups.
- The original login helper labeled four empty connections as successes. The revision explicitly flags them for review. It also avoids excluding records solely because an earlier denial used the same connection number. MySQL connection numbers can recur after a restart.
- The SQL revision keeps the connection ID and preserves the statement text after the first query marker. The alert query uses the lab rule name and the exposure reference instead of a rolling three-day window.
- I used AI for KQL, comparing exports and drafting summaries. I confirmed which session was mine. For the next pass I’ll record my hypothesis before comparing it with AI findings, then check timestamps, process ancestry and alternate explanations such as my own setup, the range simulator or Defender collection.
- I keep the raw CSVs and full incident screens private. The tables are selected values or summaries. The two Defender screenshots are original captures. The alert comparison is my portfolio graphic.

</details>

**Next evidence to collect** · Database state against the 5,134-record baseline, wider process and file activity, registry changes, and network flows. I’ll add a query, a supporting observation and the limits of each conclusion as I review them.
