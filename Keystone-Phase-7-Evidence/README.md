# Keystone Financial · Phase 7 evidence

**Investigation in progress · December 31, 2026** · [Portfolio](../README.md) · [Detection review](../docs/phase-1-secops.md#phase-6-detection-review) · [KQL files](queries/)

The alert showed a successful Administrator logon. The IP field was blank. Did I really have no way to tell where it came from?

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

> I almost counted these as duplicates. Same IP, same account, just three seconds apart. Then I checked the logon IDs.

| Dec 31, EST | Source IP | Administrator logon ID | What I counted |
| --- | --- | --- | --- |
| 7:30:46 AM | 194.180.49.141 | 11169995 | Two rows, one network session. One row had a blank IP. |
| 7:30:49 AM | 194.180.49.141 | 11174122 | A second network session |

In my refreshed Windows export, nine successful records mapped to five distinct logon IDs. I learned to compare the device, time and [logon ID](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-devicelogonevents-table) before counting sessions. A new ID alone tells me nothing about a reboot or how many people were involved.

I also learned to check the source of a location estimate. For a different IP, `80.94.95.83`, Defender showed London, England, while [IPWHOIS](https://ipwhois.net/ipv4/80.94.95.83) showed Zürich, Switzerland. I kept both estimates on the map and counted the address once.

## 2 · The ransom demand came first

![Defender timeline showing a peak of 52 events in the 11 PM bucket on December 30](screenshots/mysql-timeline.webp)

The chart showed me where to look. I used the source timestamps to measure the **53-second burst** and matched MySQL connections to statements on the same host in that window.

| Dec 31, UTC | Connection | Selected evidence from the log |
| --- | --- | --- |
| 04:30:05.099 | 40 | A message demanded 0.0166 BTC and claimed the data was already backed up. |
| 04:30:07.772 | 45 | The first visible request for financial table contents targeted the synthetic credentials table. |
| 04:30:41.206 | 82 | A command requested deletion of the financial database. |

The order made me question the backup claim. The log shows what the server received. It cannot prove what the sender downloaded or deleted.

[Authentication query](queries/01-mysql-auth.kql) · [SQL activity query](queries/02-mysql-statements.kql)

## 3 · Both rules fired. How soon did I know?

[![Sentinel examples comparing a 14-minute Windows alert interval with a MySQL interval over three hours](../assets/sentinel-alert-comparison.svg)](../docs/phase-1-secops.md#how-i-measured-the-alert-delay)

The first MySQL alert record measured **3 h 24 min 12 s** from activity to alert. The login rule detected authentication. Reading the SQL statements uncovered the demand. [Check the interval in KQL](queries/06-alert-delay.kql).

## Query and evidence register

**Course exposure reference** · `2026-12-31T01:38:22.3426143Z` (December 30, 8:38:22 PM EST). This is the instructor’s device telemetry reference. The exact time the network rule changed remains unverified.

These are Phase 6 observations I’m using to start Phase 7. The links open **adapted, read-only queries**. I haven’t rerun the revised versions. Counts refer to the original exports. A later collection can return more rows.

| Query | Source | What I checked |
| --- | --- | --- |
| [01 · MySQL logins](queries/01-mysql-auth.kql) | Export 11 · 81 rows | 15 denials, 62 named candidates and four blank connections needing review |
| [02 · SQL statements](queries/02-mysql-statements.kql) | Export 12 · 183 rows | Statement order and connection IDs |
| [03 · Windows logons](queries/03-windows-logons.kql) | Export 13 · 26 rows | 19 failures and seven success records, including three blank IP fields |
| [03A · Successful logons](queries/03-windows-logons.kql) | Refreshed export · 9 rows | Success filter enabled. Five logon IDs across three public IPs. |
| [04 · Session check](queries/04-session-check.kql) | Export 14 · 7 rows | Two Administrator records matched one session |
| [05 · Remote interactive](queries/05-remote-interactive.kql) | Export 15 · 2 rows | One authorized session |
| [06 · Alert timing](queries/06-alert-delay.kql) | Export 16 · 65 rows | 65 distinct MySQL alert IDs across two batches |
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
