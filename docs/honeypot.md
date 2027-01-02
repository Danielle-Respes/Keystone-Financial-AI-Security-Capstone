[← Keystone Financial · All projects](../README.md)

# Honeypot & Digital Forensics

**Incident report published** · Azure · Microsoft Sentinel · Defender XDR · MySQL · KQL

I built a Windows 11 honeypot for a fictional financial company in an instructor-guided Cyber Range lab. Two seconds after a ransom demand appeared in the MySQL logs, I saw the first query for financial records. What could I prove about the attack?

**[Read the incident report](Keystone-Incident-Report.pdf)** · [Explore seven KQL hunts](Keystone-Hunts.kql) · [Review the lab setup](phase-1-secops.md)

![Investigation timeline showing the MySQL ransom attempt and a separate Windows sign-in](../assets/phase-7-conclusion.svg)

## Findings

| Evidence | What I could establish |
| --- | --- |
| MySQL activity | The log recorded a ransom demand, requests for synthetic records and attempted database deletion. Query text alone cannot establish data theft or successful deletion. |
| Windows authentication | I found a separate Administrator RDP sign-in. The evidence did not establish that the same person initiated both events. |
| Detection | Both scheduled Sentinel rules generated alerts. I used AI assistance to correlate the database and endpoint evidence. |
| Recovery | I generated 5,248 new rows across four tables. The original dataset contained 5,134 rows. I could verify the new counts, but recovery of the original records remains unconfirmed. |

<details>
<summary><strong>What happened in 53 seconds? · MySQL timeline</strong></summary>

I used AI assistance to compare the Defender exports by host, timestamp and MySQL connection ID. Of 165 SQL entries in this burst, 155 matched 50 connections from one IP. I left 10 entries unattributed because their connection records were missing.

| Dec 30, 2026 (EST) | What MySQL received |
| --- | --- |
| 11:29:54 PM | A denied root login followed by a connection that submitted SQL. |
| 11:30:03–04 PM | A database listing request and commands to create the `RECOVER_YOUR_DATA` database and table. |
| **11:30:05 PM** | **Connection 40** submitted a demand for **0.0166 BTC** within 48 hours, threatening disclosure and deletion. |
| 11:30:06 PM | A request to grant database creation and deletion privileges. |
| 11:30:07–10 PM | Connections 45–48 requested all rows from the synthetic credentials, customers, orders and payments tables. |
| 11:30:12–40 PM | Further requests targeted the ransom table and two sample databases. |
| 11:30:41–42 PM | **Connection 82** submitted four `DROP DATABASE` statements, including one for the financial database. |
| 11:30:43–44 PM | **Connection 83** submitted the ransom setup and message again. |
| 11:30:44–47 PM | Requests to reset and purge binary logs, change privileges and shut down MySQL, followed by another database listing request. |

**Evidence limits** · The [MySQL general query log](https://dev.mysql.com/doc/refman/8.0/en/query-log.html) records statements received. I still need corroborating evidence to establish whether data left the VM, databases were deleted or the service stopped.

</details>

## Authentication maps

The maps show estimated locations for source IPs. They cannot establish who operated those systems.

### Windows

![Windows authentication activity mapped to the honeypot](../assets/windows-authentication-map.png)

### MySQL

![MySQL authentication sources with alternate geolocation estimates](../assets/mysql-authentication-map.png)

<details>
<summary><strong>How I built the lab and measured the alerts</strong></summary>

![Windows 11, MySQL, Defender and Sentinel architecture](../assets/keystone-lab-architecture.svg)

[Build notes and monitoring evidence](phase-1-secops.md) · [Detection timing](phase-1-secops.md#phase-6-detection-review)

</details>

## Investigation notebook

[Full original investigation with reflections and screenshots](https://github.com/Danielle-Respes/Keystone-Financial-AI-Security-Capstone/blob/9876aa5c800a6ba8cef03dcd26f06d2031278c26/README.md) · [Course roadmap](https://github.com/Danielle-Respes/Keystone-Financial-AI-Security-Capstone/blob/9876aa5c800a6ba8cef03dcd26f06d2031278c26/README.md#honeypot-course-roadmap-phases-010) · [Evidence and limitations](https://github.com/Danielle-Respes/Keystone-Financial-AI-Security-Capstone/blob/9876aa5c800a6ba8cef03dcd26f06d2031278c26/README.md#evidence-and-safety)

[← Keystone Financial · All projects](../README.md)
