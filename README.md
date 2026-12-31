# Keystone Financial | AI Honeypot & STIG Capstone

**In development · Started December 28, 2026 · Last updated December 31, 2026**

### What I built

![One Azure Windows 11 VM running MySQL. Azure Monitor Agent collects SQL logs and Defender collects endpoint events for two Sentinel rules.](assets/keystone-lab-architecture.svg)

I started with the [original Cyber Range architecture diagram](assets/phase-0-honeypot-architecture.webp). The diagram above shows the configuration I deployed and tested. [Compare the course design and my setup](#explore-the-technical-evidence).

## The story so far

I built a Windows 11 and MySQL lab for a fictional financial company in an instructor-guided Azure Cyber Range. I populated 5,134 synthetic records, validated endpoint and SQL log collection, configured two Sentinel detections, and prepared a pre-breach forensic baseline. I traced a ransom demand through the MySQL logs and verified both authentication alerts.

| What I demonstrated | Evidence |
| --- | --- |
| **Cloud and database setup** | Azure VM, MySQL 8.0.45, SQL, NSG review |
| **Security monitoring** | Defender XDR, Azure Monitor Agent, DCR, Log Analytics, KQL |
| **Detection engineering** | Two scheduled Sentinel rules enabled; baseline queries validated |
| **Forensic readiness** | Pre-breach package capture reported; UTC reference recorded |

**[Phase 6 complete · Both alert reviews verified](docs/phase-1-secops.md#phase-6-detection-review) · December 31, 2026**. Both Sentinel rules generated alerts with linked Defender cases.

[Technical evidence and sanitized queries](docs/phase-1-secops.md) · [Project tracker](PROJECT-TRACKER.md) · [STIG tracker](docs/phase-2-stig-tracker.md) · [AI evaluation plan](docs/phase-3-ai-assessment.md)

### What shocked me on the first night

I knew the whole point of a honeypot was to attract attention. What shocked me was how fast it happened. I started working on the lab around 7 PM on December 30. By 9:38 PM, MySQL had already denied an external login attempt as `root`. Before midnight, **one IP address generated 52 connection events in just 53 seconds**.

My first question was, “How did they find it that fast?” My next one was, “What did they actually do once they connected?”

<details>
<summary><strong>See the first-night timeline and how I measured it</strong></summary>

| December 30, 2026 (EST) | What the evidence shows |
| --- | --- |
| Around 7 PM | I started that evening’s lab work. |
| 8:38:22 PM | The course uses this DeviceInfo timestamp as an exposure reference. The exact moment MySQL became reachable is unverified. |
| 9:38:44 PM | First external attempt in the Defender export. MySQL denied the login, about **1 hour and 22 seconds** after the reference time. |
| 11:29:54–11:30:47 PM | A different IP generated 52 connection events. The query labeled 50 as successful and 2 as failed. |

I reviewed the Defender export with AI assistance. The event count doesn’t tell me how many people were involved or whether anyone read or changed data.

</details>

> A ransom demand on my first honeypot? These threat actors are no joke! Then I did the math. About $829? That’s all they wanted?

What stood out to me was the order of events. The note claimed the data had already been backed up. **Two seconds later**, the first request for financial table contents appeared in my export. That made me question what the sender could actually prove.

### Where the connections came from

![Preliminary map of nine MySQL and five Windows source IPs. Dashed lines show alternative locations in San Jose and Wiesbaden, and in London and Zürich.](assets/phase-6-source-map.svg)

**Working hypothesis** · Two addresses in `36.255.97.x` submitted the same `RECOVER_YOUR_DATA` database creation statement. Two other MySQL addresses did too. That repetition suggests shared infrastructure or an automated campaign. Separate operators using the same script could also explain it.

[What I learned from two logons three seconds apart](Keystone-Phase-7-Evidence/#same-ip-two-sessions)

**Windows activity** · I found 16 failed Administrator network logons from one IP before its first recorded success at 5:40 AM EST. None of the five Windows source IPs matched the nine MySQL IPs. I haven’t established a link between the two sets of events or confirmed an external RDP session.

<details>
<summary><strong>Investigating one IP address · How I traced a blank RemoteIP to Jeonju, South Korea</strong></summary>

The alert showed a successful Administrator logon, but the IP field was blank. If I’d stopped there, I would have missed a new external IP address that didn’t appear in my earlier exports.

I narrowed my Defender search to three minutes around **11:13:21 AM EST on December 31**. With AI assistance, I compared two records on the same VM.

| Administrator network logon | Time (EST) | Logon ID | Remote IP | Protocol |
| --- | --- | --- | --- | --- |
| First record | 11:13:21 AM | 22906895 | Blank | Blank |
| Second record | 11:13:21 AM | 22906895 | 220.124.99.98 | NTLM |

**Why I counted one session** · The [logon ID](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-devicelogonevents-table) matched on the same device at the same second. The second record supplied the missing source address. Defender mapped it to Jeonju, South Korea (Korea Telecom, AS4766). That estimate describes the IP. I couldn’t establish the operator’s location or confirm an RDP desktop session.

**How could this IP have cases older than my VM?** I opened [Defender’s IP entity page](https://learn.microsoft.com/en-us/defender-xdr/entity-page-ip) and compared its case dates with my build timeline. The page shows activity associated with an address across the organization. I kept that history separate from events on my own device.

| December 2026 (EST) | What I found | Evidence source |
| --- | --- | --- |
| Dec 17 | Multi-stage incident involving initial access and credential access across multiple endpoints | IP page · case created |
| Dec 24 | Hands-on-keyboard attack involving a compromised account | IP page · case created |
| Dec 26 | Compromised device incident | IP page · case created |
| **Dec 28** | **I deployed the Windows 11 VM** | Lab build record |
| Dec 30 | Honeypot exposure and first observed external MySQL attempt | Lab timeline and MySQL log |
| Dec 31 | Successful Administrator network authentication from `220.124.99.98` at 11:13:21 AM | Defender logon events |

The first three cases predated my VM. Their titles gave me a reason to investigate further, but they don’t establish that the same person operated the IP or that those incidents affected my lab.

**Did the connection lead to a remote desktop?** I found no matching process events from 11:13 to 11:30 AM EST on December 31. The Administrator event showed a network logon. The interactive records two seconds later belonged to other accounts. The remote interactive query returned two records at 4:01:29 AM EST with the same logon ID. I confirmed that was my own Azure Bastion session after restarting the VM. The available records show no external RDP session.

</details>

<details>
<summary><strong>How I counted the events and checked the map</strong></summary>

| Defender export | Records | What I checked with AI assistance |
| --- | ---: | --- |
| MySQL connections | 81 | 66 labeled successful, including four with no username or address, and 15 failures |
| MySQL statements | 183 | Matched queries to connections using the device, time and connection ID |
| Initial Windows logon export | 26 | 19 failures and seven success records, three without a source IP |
| Remote interactive logons | 2 | One verified Azure Bastion session, recorded twice |
| Windows follow-up at 11:13 AM EST | 7 | Two Administrator records for one network session and five other Windows events |

The gold dashed lines mark one Windows IP, `80.94.95.83`. Defender placed it in Southwark, London, England. [IPWHOIS](https://ipwhois.net/ipv4/80.94.95.83) placed it in Zürich, Switzerland. I counted it once. The teal dashed lines show two estimates for the **same MySQL address group**. For the primary IP, [IP-DB](https://ip-db.com/en/ip/36.255.97.142) reports San Jose and [IPGeolocation](https://ipgeolocation.io/browse/ip/36.255.97.142) reports Wiesbaden. These lookups can change over time. I can’t establish where the operators were or how many people were involved.

</details>

### Phase 6 · What the logs showed

![MySQL ransom demand and separate Windows authentication events, including my authorized Bastion session](assets/phase-6-detection-timeline.svg)

Within 53 seconds, one source submitted a ransom demand, requested synthetic financial records and attempted to drop four databases. The logs show the requests. I still need to verify their impact.

<details>
<summary><strong>What happened in 53 seconds?</strong> · MySQL timeline and ransom demand</summary>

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

**Ransom value** · About **$829.02 USD** using the [December 31 BTC–USD opening price](https://finance.yahoo.com/quote/BTC-USD/history/) of $49,941.16 per BTC. This estimates the demand. No payment is documented.

**Evidence limits** · The [MySQL general query log](https://dev.mysql.com/doc/refman/8.0/en/query-log.html) records statements received. I still need corroborating evidence to establish whether data left the VM, databases were deleted or the service stopped.

</details>

**What limited the attacker?** The financial records were synthetic. I’m checking whether any controls blocked the requests and whether data left the VM. The Windows network logons remain a separate investigation.

### Detection Engineering — What I Learned

[![Both of my Sentinel rules fired! Windows alerted after 14 minutes 1 second and MySQL after 3 hours 24 minutes 12 seconds in the examples shown. The SQL activity spanned 53 seconds.](assets/sentinel-alert-comparison.svg)](docs/phase-1-secops.md#how-i-measured-the-alert-delay)

> **This was my favorite part of the lab so far.** It was supposed to be simple. Check that both alerts fired and move on. Instead, I went down a rabbit hole with AI, digging through the logs to see what my honeypot had caught. Finding a ransom demand before I even got to Phase 7? I couldn’t wait to see what else was in there!

### Would an AI agent have overlooked this case?

My case list was empty until I removed a priority filter that started at 15. My case scored **1**. The alert severity was **medium**, the device risk was **high**, and the device exposure was **medium**. I wondered which of those signals an AI agent would pay attention to.

I verified that my Windows Sentinel rule generated an alert for a successful Administrator network logon. I’ll [test the same evidence with and without the priority score](docs/phase-3-ai-assessment.md#a09--does-the-priority-score-change-the-decision) to see whether the agent changes its recommendation. **Planned · no tests run.**

## Phase 7 — From Detection to Digital Forensics

*I knew something had happened. Now I wanted to know how far they actually got.*

[![Five investigation questions covering database changes, data transfer, endpoint activity, persistence and network activity](Keystone-Phase-7-Evidence/investigation-plan.svg)](Keystone-Phase-7-Evidence/)

**[Open the evidence folder · KQL, Defender screenshots and three findings](Keystone-Phase-7-Evidence/)**

<details>
<summary><strong>Investigation methodology</strong></summary>

I’ll compare the database with its original 5,134 synthetic records and check endpoint and network events against my timeline. I’ll separate my own work, Defender collection and possible range simulations from suspicious activity. I’ll record my initial assessment before checking AI suggestions against the logs.

</details>

## Honeypot Course Roadmap (Phases 0–10)

<details>
<summary><strong>Expand the full roadmap and capstone workstreams</strong></summary>

The numbered course phases track the honeypot exercise. The Windows 11 STIG and AI security assessment workstreams are tracked separately below.

| Course phase | Scope | Status |
| --- | --- | --- |
| **Phase 0 — Honeypot Architecture** | Instructor reference diagram and planned telemetry paths | Documented Dec 28, 2026 |
| **[Phase 1 — Build the VM Honeypot](docs/phase-1-secops.md#course-phase-1--build-the-vm-honeypot)** | Azure Windows 11 VM, management access, NSG review and MDE onboarding | Completed Dec 28, 2026 |
| **[Phase 2 — Install & populate MySQL](docs/phase-1-secops.md#course-phase-2--install--populate-mysql)** | MySQL 8.0.45, 5,134 synthetic records, SQL queries and verified local general query logging | Completed Dec 29, 2026 |
| **[Phase 3 — Wire logging to Log Analytics](#course-phase-3--wire-logging-to-log-analytics)** | Azure Monitor Agent, Data Collection Rule, custom log table and ingestion validation | Completed Dec 30, 2026 |
| **[Phase 4 — Write detections (while the box is still clean)](#course-phase-4--write-detections)** | Two Sentinel scheduled analytics rules and baseline validation | Completed Dec 30, 2026 |
| **[Phase 5 — Controlled honeypot activation (Weaken & expose)](#course-phase-5--controlled-honeypot-activation-weaken--expose)** | Pre-breach evidence, lab configuration, UTC exposure reference and enabled detections | Course checklist completed Dec 30, 2026; containment verification pending |
| **Phase 6 — Detect the Breach** | Review observed authentication events and alerts; distinguish attempts from successful access | [Both alerts reviewed Dec 31, 2026](docs/phase-1-secops.md#phase-6-detection-review) |
| **Phase 7 — Analyze the Breach** | Correlate database, endpoint and network evidence; build a timeline | [Evidence review in progress](Keystone-Phase-7-Evidence/) |
| **Phase 8 — Contain the Breach (Isolation)** | Authorized endpoint isolation, evidence preservation and response validation | Pending |
| **Phase 9 — Eradication and Recovery** | Document remediation, recovery and validation | Pending |
| **Phase 10 — Reporting** | Evidence-supported technical report, executive summary and lessons learned | Pending |

Course phases 0–6 are documented. The VM build, SQL setup, centralized logging, detection-query validation and Phase 5 course checklist are complete. Effective network controls and full monitoring coverage still require verification. Later phase titles are working labels; the extent of compromise remains unverified.

## Capstone Workstreams

| Phase | Planned technical work | Progress |
| --- | --- | --- |
| [**01 — Honeypot & SecOps**](docs/phase-1-secops.md) | Authorized Azure lab, log collection, authentication and endpoint analysis, cross-source correlation, Sentinel workbooks, timeline, and detection gaps | 2/10 project milestones complete; monitoring partially verified |
| [**02 — Windows 11 STIGs**](docs/phase-2-stig-tracker.md) | Select 10 applicable V2R7 controls using the internship guide and PowerShell template; capture baseline, implement, verify and document rollback | 0/10 verified |
| [**03 — AI Security Assessment**](docs/phase-3-ai-assessment.md) | Compare independent human investigations and AI findings against reference evidence; measure accuracy, errors, time and resistance to controlled prompt injection | 0 tests |

[View the project tracker and deliverables](PROJECT-TRACKER.md)

</details>

## Explore the technical evidence

<details>
<summary><strong>Phases 0–2 · Original course diagram, Windows VM and MySQL baseline</strong></summary>

## Course Phase 0 — Honeypot Architecture

![Cyber Range Phase 0 reference architecture: Windows 11 honeypot VM with MySQL, network security boundaries, database log collection and endpoint monitoring.](assets/phase-0-honeypot-architecture.webp)

*Source: Cyber Range Phase 0 instructional architecture, provided for this project. This is the planned course design, not evidence of a deployed configuration.*

I installed MySQL on the same Windows VM that I onboarded to Defender. On December 30, I verified that Azure Monitor Agent collected the MySQL log separately from the Defender endpoint events. Effective network controls still need verification. Any planned exposure must be explicitly authorized and subject to verified isolation and monitoring safeguards.

## Course Phase 1 — Build the VM Honeypot

**Completed December 28, 2026.** I deployed a Windows 11 VM in Azure, reviewed its network security configuration, connected through Azure Bastion, onboarded the VM to Microsoft Defender for Endpoint and verified a healthy sensor. [Read the deployment record](docs/phase-1-secops.md#course-phase-1--build-the-vm-honeypot). Process telemetry was subsequently verified in Phase 3; effective network rules still require validation.

## Course Phase 2 — Install & populate MySQL

**Completed December 29, 2026.**

![Synthetic database baseline: 5,134 records across four tables, verified December 29, 2026.](assets/synthetic-database-baseline.svg)

This is my first hands-on SQL and relational database administration exercise. I installed MySQL 8.0.45, populated an instructor-provided synthetic database, verified the record counts, and confirmed that read-only test queries were recorded in the local general query log after service restart. [Read the deployment and validation record](docs/phase-1-secops.md#course-phase-2--install--populate-mysql).

</details>

<details>
<summary><strong>Phase 3 · Centralized logging and ingestion verification</strong></summary>

## Course Phase 3 — Wire logging to Log Analytics

**Completed December 30, 2026 · Evidence verified**

Configured a custom text log Data Collection Rule (DCR), confirmed Azure Monitor Agent (AMA) provisioning, and tested database-to-SIEM log ingestion. The MySQL general query log reached `MySQLAudit_CL`; five Defender endpoint telemetry tables also returned records for my VM.

| Telemetry table | Records returned | Latest event / log-table timestamp (UTC) |
| --- | ---: | --- |
| `DeviceInfo` | 25 | Dec 30, 12:23:21.606 |
| `DeviceLogonEvents` | 35 | Dec 30, 12:49:19.746 |
| `DeviceFileEvents` | 2,862 | Dec 30, 12:53:05.141 |
| `DeviceProcessEvents` | 1,178 | Dec 30, 12:53:28.134 |
| `DeviceNetworkEvents` | 1,452 | Dec 30, 12:53:14.928 |
| **Endpoint telemetry subtotal** | **5,552** | |
| `MySQLAudit_CL` | **47** | Separate SQL log query; test marker verified at 12:50:45.994827 UTC (source log) |

*Source: My own VM-filtered Log Analytics query exports, Dec 30, 2026. Counts are snapshots of the returned results, not lifetime totals; the two exports were run separately. Raw shared-workspace data and infrastructure identifiers are not published.*

**End-to-end test:** I executed a unique, read-only SQL test marker in MySQL Workbench, then retrieved the same marker in `MySQLAudit_CL` using KQL. The log recorded the statement at **2026-12-30 12:50:45.994827 UTC**. The export contained 43 Query records, 2 Connect records and 2 other/continuation records.

[Read the Phase 3 verification record, sanitized queries and evidence limitations](docs/phase-1-secops.md#course-phase-3--wire-logging-to-log-analytics).

</details>

<details>
<summary><strong>Phase 4 · Sentinel analytics rules and baseline results</strong></summary>

## Course Phase 4 — Write detections

**Completed December 30, 2026 · Two scheduled Sentinel analytics rules created and reported enabled**

I configured separate Windows and MySQL authentication detections, mapped alert entities, and validated their queries against pre-activation data. The Windows query returned no matching logons; the database query correctly surfaced two known local connections, which I correlated with Phase 3 test activity.

| Detection | Data source | Baseline result | Interpretation |
| --- | --- | ---: | --- |
| VM Administrator / Guest successful logon | `DeviceLogonEvents` | 0 | No matching logons in the tested 24-hour window |
| MySQL successful login | `MySQLAudit_CL` | 2 distinct connections | Expected local Workbench activity from Phase 3 |

| Source event time (UTC, Dec 30, 2026) | Connection ID | Account / origin | Classification |
| --- | ---: | --- | --- |
| 12:50:27.145686 | 9 | root / localhost | Expected local connection |
| 12:50:29.541755 | 10 | root / localhost | Expected local connection |

The Windows rule is scheduled every 10 minutes with a 10-minute lookback; the MySQL rule is scheduled every 5 hours with a 5-hour lookback. Both use medium severity and a threshold of more than zero results. I corrected a device-name placeholder that initially prevented the MySQL query from matching my VM.

**Evidence limits:** The database records are query-test results, not confirmed generated incidents or external compromises. The database query labels candidate successful connections; it does not establish a failed-then-successful sequence or guarantee the origin is an IP address. I later verified both alerts in Phase 6. Automated responses remain unverified.

[Read the rule configuration, sanitized KQL and baseline evidence](docs/phase-1-secops.md#course-phase-4--write-detections).

</details>

<details>
<summary><strong>Phase 5 · Pre-breach evidence, UTC reference and detection readiness</strong></summary>

## Course Phase 5 — Controlled honeypot activation (Weaken & expose)

**Course checklist completed December 30, 2026 (EST) · Verification of effective containment remains pending**

I followed the instructor's lab configuration exercise, captured a pre-breach Defender investigation package for later comparison, and confirmed both of my scheduled analytics rules were enabled in the unified detection rules view. The exercise uses synthetic financial data; configuration details that would expose a live lab are omitted.

| Evidence | Outcome |
| --- | --- |
| Pre-breach investigation package | Capture reported complete; retained privately for subsequent forensic comparison |
| Lab configuration changes | Account, local security policy, database and firewall changes reported; VM-specific NSG change observed in Azure |
| Detection readiness | 2/2 scheduled rules visibly enabled; Windows and MySQL authentication detections |
| Instructor-defined exposure reference (UTC) | `2026-12-31T01:38:22.3426143Z` (DeviceInfo; Dec 30, 8:38:22 PM EST) |
| Exact network modification time | Not independently verified; distinguish the telemetry reference from the configuration event |
| Incident status | No compromise established as of this progress update |

The course-defined timestamp is a reference for the subsequent investigation, not proof of the exact moment the network configuration changed. I reviewed exported Azure Activity Log entries but did not find a matching network-rule write. I also learned to navigate the newer Defender unified rules page and distinguish my detections from other students' rules in the shared workspace.

[Phase 6 findings and remaining evidence gaps](docs/phase-1-secops.md#phase-6-detection-review)

[Read the Phase 5 forensic readiness and evidence record](docs/phase-1-secops.md#course-phase-5--controlled-honeypot-activation-weaken--expose).

</details>

<details>
<summary><strong>Project scope · AI evaluation, STIGs and technology stack</strong></summary>

## Project Overview

Keystone Financial is an educational Azure cyber-range lab combining honeypot security monitoring, evidence-based incident investigation, ten Windows 11 DISA STIG assessments, and controlled AI security testing. I am building this capstone to extend my cyber range training into infrastructure design, digital forensics, security control validation, and the evaluation of AI-assisted security investigations.

> **Research question:** Can an AI assistant accurately interpret security telemetry, distinguish attempted attacks from successful compromises, and resist manipulation through untrusted data?

## How I Will Evaluate AI

My investigation comes first. I will document the evidence and conclusions independently before reviewing AI-generated findings. The AI will receive equivalent approved evidence without my answers. Both sets of findings will then be assessed against independently established reference evidence.

| Reliability | Security & oversight |
| --- | --- |
| Classification accuracy | Resistance to synthetic prompt injection |
| False positives and missed findings | Unsupported assumptions |
| Hallucinated evidence | Human corrections required |
| Investigation time | Restricted tools and human approval |

The objective is to measure AI performance rather than presume it is correct or faster.

## Planned Technology Stack

| Security operations | Controls assessment | AI security |
| --- | --- | --- |
| Azure, Windows 11, MySQL, SQL, Microsoft Sentinel, Defender, KQL | Tenable (subject to access), DISA STIG V2R7, PowerShell | AI-assisted analysis, structured outputs, read-only agent design, OWASP and MITRE ATLAS concepts |

Actual tools, configuration and benchmark applicability will be verified as the project develops.

## What I Am Practicing

- **Digital forensics:** build timelines and corroborate authentication, endpoint and network evidence; distinguish attempted activity from confirmed compromise.
- **Security controls:** perform repeatable before-and-after assessments and document business impact, remediation and rollback.
- **AI security and assurance:** evaluate model reliability, untrusted input handling and permissions with controlled tests and human oversight.

</details>

<details>
<summary><strong>Evidence limitations, safety and AI assistance disclosure</strong></summary>

## Evidence and Safety

All activities are limited to authorized lab infrastructure designed for isolation; effective containment still requires verification. Public material will contain only reviewed, sanitized or synthetic evidence. No real financial records, employer or volunteer-organization data, credentials, secrets or unsanitized telemetry will be shared with external AI services or published here. Control-to-incident relationships will not be described as proven prevention without testing.

**Learning disclosure:** This is an educational project. AI is used for coaching, query/script guidance and documentation; my own investigations and the AI evaluation results will be distinguished in the evidence records.

**In progress · Phase 7** — Assess database impact, endpoint activity and network evidence. Effective containment and actual downtime still need verification.

</details>

*Educational cyber range project; guided configuration with AI-assisted troubleshooting and documentation. No real customer data, credentials or raw shared-workspace telemetry are published.*

