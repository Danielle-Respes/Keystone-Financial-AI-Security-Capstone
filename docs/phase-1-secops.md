# Phase 1 — Honeypot & Security Operations

**Status:** In progress — Course Phase 1 (VM and MDE) completed December 28; Course Phase 2 (MySQL and local logging) completed December 29, 2026; Course Phases 3–5 (centralized log ingestion, detection queries and pre-breach preparation) course checklist completed December 30, 2026. Phase 6 detection review completed December 31, 2026.  
**Environment:** Fictional financial services company; authorized lab designed for isolation, effective containment not independently verified.

## Milestones

- [ ] Define business scenario, assets, scope, cost ceiling and network separation.
- [ ] Confirm internship requirements and approved Azure subscription, permissions and available licenses.
- [ ] Design and review the isolated lab architecture, management access, outbound restrictions, and emergency shutdown procedure.
- [x] Configure authorized infrastructure and capture a reproducible configuration record.
- [ ] Configure monitoring and verify log delivery, time synchronization, retention and visibility.
- [x] Establish a limited normal-activity baseline with controlled SQL activity and authentication query tests.
- [ ] Investigate authentication, process and network events; correlate available sources.
- [x] Windows authentication workbook snapshot and investigation timeline · Jan 1, 2027
- [ ] Identify detection gaps, distinguish attempted activity from confirmed compromise and prioritize remediation.
- [ ] Review and sanitize the report before publishing.

## Course Phase 1 — Build the VM Honeypot

**December 28, 2026 · Guided Azure lab**

| Item | Evidence / outcome |
| --- | --- |
| Azure VM | Windows 11 Pro 25H2, x64, Standard_D2als_v6, Standard SSD LRS; deployment observed running |
| Network configuration | Assigned Cyber Range VNet and subnet; dedicated NIC NSG confirmed, default inbound rules reviewed, no custom public inbound allow rule observed |
| Management access | Connected through Azure Bastion |
| Endpoint monitoring | Course-provided Windows onboarding script reported successful MDE onboarding |
| Device verification | I located my device in `DeviceInfo` and reported a healthy sensor |
| Remaining validation | At Phase 1, effective security rules, connectivity restrictions, process telemetry and database log ingestion remained unverified. Process and database log telemetry were verified in Phase 3. |

This completes the course VM-build milestone, not the whole security operations phase. I performed the configuration and checked the device using instructor materials and AI-assisted troubleshooting. Screenshots and raw records remain private; this is a sanitized progress record. No compromise or complete isolation is claimed.

## Course Phase 2 — Install & populate MySQL

**December 29, 2026 · Guided lab with AI-assisted troubleshooting**

![Synthetic database inventory chart](../assets/synthetic-database-baseline.svg)

| Table | Verified rows | Simulated asset |
| --- | ---: | --- |
| Customers | 1,000 | Fictional identity records |
| Orders | 1,900 | Synthetic purchases |
| Payments | 1,900 | Masked, fictional payment records |
| Credentials | 334 | Dummy application login records |
| **Total** | **5,134** | **Four tables; no real customer data** |

- Installed MySQL Server and Workbench; confirmed server version 8.0.45 via `SELECT VERSION()`.
- Imported the instructor's synthetic dataset. The import encountered repeated 30-second connection timeouts; after reconnecting, a 1,000-customer import completed and the four table counts were verified.
- Reviewed schema structure, primary / foreign keys and basic SQL read-only queries; this is my first hands-on SQL experience.
- Enabled general query logging, replaced the instructor-provided configuration file, and restarted the MySQL service.
- **Evidence:** On December 29, 2026 at 17:50:25 UTC, the local log recorded version and customer/order count queries. The Workbench result independently showed 1,900 orders. A logged statement establishes receipt, not successful execution by itself.
- The synthetic inventory is a pre-activation reference for later integrity comparisons. Unchanged record counts alone cannot rule out access or disclosure.

Local log filename: `mysql_general.log`. Actual record data, raw logs and live infrastructure identifiers are not published. At Phase 2, centralized ingestion and process telemetry were pending; both were verified in Phase 3. Coverage of failed authentications and effective network controls remain unverified. The optional database backup is not recorded as completed.

## Course Phase 3 — Wire logging to Log Analytics

**Completed December 30, 2026 · Instructor-guided configuration and AI-assisted KQL validation**

### Configuration and verification

| Step | Verified evidence |
| --- | --- |
| VM and MDE | VM observed running; DeviceInfo export showed Onboarded and Active sensor status |
| Data collection | Created an agent-based DCR with Custom Text Logs and the course-specified MySQL general log path, destination workspace and custom table |
| AMA extension | AzureMonitorWindowsAgent v1.47.1.0; Provisioning succeeded; handler Ready |
| MySQL test | Workbench returned the unique read-only test marker; the same statement subsequently appeared in the VM-filtered `MySQLAudit_CL` export |
| Endpoint coverage snapshot | Five core Defender tables returned VM-scoped records |

### Evidence table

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

### Corroborating test

```sql
SELECT 'KFIN_PHASE3_INGESTION_TEST';
```

The MySQL Workbench result confirmed the read-only statement executed. The sanitized source log timestamp and statement were **2026-12-30T12:50:45.994827Z — SELECT 'KFIN_PHASE3_INGESTION_TEST'**; the corresponding log-table TimeGenerated was 2026-12-30 12:50:47.012 UTC. TimeGenerated is not necessarily the ingestion completion timestamp.

The following KQL illustrates how I verified the test in the shared workspace (replace the placeholder with the assigned VM name):

```kusto
MySQLAudit_CL
| where _ResourceId endswith "/virtualmachines/<lab-vm-name>"
| where RawData contains "KFIN_PHASE3_INGESTION_TEST"
| project TimeGenerated, RawData
```

```kusto
union withsource=TableName DeviceInfo, DeviceLogonEvents,
    DeviceProcessEvents, DeviceNetworkEvents, DeviceFileEvents
| where DeviceName startswith "<lab-vm-name>"
| summarize Records=count(), Latest=max(TimeGenerated) by TableName
```

The instructor's VM-filtered export returned **47** database log records (43 Query, 2 Connect, and 2 other/continuation). The device-table export returned **5,552** endpoint records. This establishes end-to-end collection for the test and visibility into five endpoint event sources, not comprehensive coverage or evidence of an attack. Failed login coverage, effective network controls, retention, clock synchronization and detection effectiveness are not yet established.

**Next milestone at the time:** Phase 4 — Write detections while the VM is still in its baseline state.

## Course Phase 4 — Write detections

**Completed December 30, 2026 · Instructor-guided configuration and AI-assisted troubleshooting**

### Scheduled analytics rule configuration

| Setting | VM logon rule | MySQL login rule |
| --- | --- | --- |
| Source | `DeviceLogonEvents` | `MySQLAudit_CL` |
| Detection | Administrator or Guest + LogonSuccess, scoped to my lab VM | Parse Connect records; exclude access-denied events and connection IDs associated with failures |
| Severity / tactic | Medium / Initial Access | Medium / Initial Access |
| Frequency / lookback | 10 minutes / 10 minutes | 5 hours / 5 hours |
| Alert threshold / grouping | More than 0 / per event | More than 0 / per event |
| Entity mappings | Account: Name → AccountName; Host: HostName → DeviceName; IP: Address → RemoteIP | IP: Address → IpAddress; Host: HostName → DeviceName |
| Incident creation | Enabled | Enabled |
| Alert grouping / suppression | Disabled / not configured | Disabled / not configured |
| Status | Saved and enabled (student confirmed) | Saved and enabled (student confirmed) |

Existing shared-workspace automation rules were left unchanged. No new automated response is claimed.

### Baseline query evidence

| Detection | Data source | Baseline result | Interpretation |
| --- | --- | ---: | --- |
| VM Administrator / Guest successful logon | `DeviceLogonEvents` | 0 | No matching logons in the tested 24-hour window |
| MySQL successful login | `MySQLAudit_CL` | 2 distinct connections | Expected local Workbench activity from Phase 3 |

| Source event time (UTC, Dec 30, 2026) | Connection ID | Account / origin | Classification |
| --- | ---: | --- | --- |
| 12:50:27.145686 | 9 | root / localhost | Expected local connection |
| 12:50:29.541755 | 10 | root / localhost | Expected local connection |

The two MySQL connection IDs are distinct; repeated display of connection ID 9 in the pasted results was not counted as an additional event. The source timestamps correspond to the earlier Workbench session and the Phase 3 export's two Connect records. The database query's TimeGenerated values were approximately 12:50:28 and 12:50:30 UTC.

### Sanitized detection logic

Instructor-provided KQL, adapted to the assigned lab device; the live device name has been replaced with a placeholder in this public record.

**VM rule**

```kusto
let MyDevice = "<lab-vm-name>";
DeviceLogonEvents
| where DeviceName == MyDevice
| where AccountName in~ ("administrator", "guest")
| where ActionType == "LogonSuccess"
| project TimeGenerated, RemoteIP, AccountName, DeviceName, ActionType, LogonType
```

**MySQL rule**

```kusto
let MyDevice = "<lab-vm-name>";
let MyTimeframe = ago(7d);
let FailedConnections =
    MySQLAudit_CL
    | where TimeGenerated > MyTimeframe
    | extend RawData = replace_string(RawData, "\t", " ")
    | extend DeviceName = tostring(split(_ResourceId, "/")[-1])
    | where DeviceName == MyDevice
    | where RawData has "Access denied"
    | extend ConnectionId = extract(@"^\S+\s+(\d+)\s+Connect", 1, RawData)
    | distinct ConnectionId;
MySQLAudit_CL
| where TimeGenerated > MyTimeframe
| extend RawData = replace_string(RawData, "\t", " ")
| extend DeviceName = tostring(split(_ResourceId, "/")[-1])
| where DeviceName == MyDevice
| where RawData has "Connect"
| extend ConnectionId = extract(@"^\S+\s+(\d+)\s+Connect", 1, RawData)
| extend ActionType = case(
    RawData has "Access denied", "LogonFailure",
    ConnectionId in (FailedConnections), "Ignore",
    "LogonSuccess")
| where ActionType != "Ignore"
| extend Username = replace_string(tostring(split(tostring(split(RawData,"@")[0]), " ")[-1]), "'", "")
| extend IpAddress = replace_string(tostring(split(split(RawData,"@")[1], " ")[0]), "'", "")
| where ActionType == "LogonSuccess"
| project TimeGenerated, DeviceName, Username, IpAddress, ActionType, RawData
| order by TimeGenerated desc
```

### Troubleshooting and detection limitations

- The MySQL table was initially unresolved in the rule preview; the query was retested with the correct workspace context.
- The copied device placeholder and remaining angle brackets prevented a match. I corrected the exact device name, reran the query and confirmed the known local connections. An empty result alone would not have established a clean baseline until the filter had been checked.
- The VM rule projects RemoteIP but does not restrict results to public IP addresses.
- The MySQL rule classifies candidate successful connections by excluding failure records; it does not establish that a failed login preceded a successful one. It can return expected local activity and the parsed IpAddress field may contain a hostname such as localhost. The configured five-hour scheduled window bounds evaluation even though the query contains a seven-day time expression.
- The query tests demonstrate expected results from available telemetry, not validation of a scheduled alert, incident, failed-authentication coverage or an external compromise.

**Next at the time:** Phase 5 — pre-breach preparation and configuration checklist. The Phase 6 review follows below.

## Course Phase 5 — Controlled honeypot activation (Weaken & expose)

**December 30, 2026 (EST) · Instructor-guided lab configuration, evidence collection and AI-assisted troubleshooting**

The course checklist was completed. I prepared a pre-breach forensic baseline, recorded the instructor-defined exposure reference, and independently checked the displayed status of both of my Sentinel rules. The configuration exercise was performed in the assigned Cyber Range environment using synthetic data. Effective network isolation and outbound controls have not been independently verified; no claim of safe public exposure or successful compromise is made.

### Evidence and readiness

| Step | Observation / verification |
| --- | --- |
| Windows and database configuration | Student reported course account and policy changes, database configuration and Windows firewall changes completed; detailed execution and effective settings were not independently verified |
| Network configuration | Azure screenshot showed the course-specific change on the VM's dedicated NSG; actual network reachability and isolation were not verified |
| Pre-breach package | Defender investigation package capture reported complete; contents not independently reviewed; evidence retained privately |
| Endpoint telemetry | VM-scoped `DeviceInfo` returned recent records; prior export showed Onboarded and Active sensor status |
| Sentinel detection status | Unified detection rules screenshot showed both custom scheduled authentication rules **Enabled**, Medium severity, Initial Access tactic |
| Scheduled alert delivery | Pending at Phase 5. I verified both alerts and linked cases in Phase 6. |
| Incident findings | Pending; no confirmed compromise, access to data or exfiltration established |

### Time reference and audit limitations

| Time / evidence | Record |
| --- | --- |
| Course-defined exposure reference (UTC) | `2026-12-31T01:38:22.3426143Z` |
| Local equivalent | December 30, 2026, 8:38:22 PM EST |
| Reference source | Most recent `TimeGenerated` value returned by VM-scoped `DeviceInfo`, formatted explicitly in UTC |
| Student-estimated configuration window | December 31, 2026, 00:00–00:30 UTC (December 30, 7:00–7:30 PM EST) |
| Exact NSG change | Not independently verified; 78 exported Azure Activity Log entries reviewed, including 22 associated with my VM. No matching network-rule modification was found in that export. |

The instructor uses device telemetry as the lab's exposure-reference timestamp. The telemetry reference is not an administrative change event, and the student-estimated configuration window is not an independently verified timestamp. For Phase 6, I will preserve both, examine relevant activity around the estimated configuration window, and clearly distinguish reference-based elapsed time from actual time to compromise. No results returned by an audit query establish only the absence of matching records in that query or export, not that a change did not occur.

### Troubleshooting and skills practiced

- Used Defender Advanced Hunting and KQL to select the latest VM-specific DeviceInfo event and render its timestamp in UTC; corrected a case-sensitive device filter.
- Reviewed Azure Activity Log exports and distinguished management-plane audit events from endpoint telemetry.
- Located the two existing detections in Defender's unified detection rules view rather than recreating rules when the original Analytics view returned no matches.
- Established a pre-breach package for planned before/after evidence comparison. Raw packages, screenshots, live identifiers and access configuration are kept private.

## Phase 6 detection review

**Completed December 31, 2026 · Both authentication alerts reviewed**

| Scheduled Sentinel rule | Alert review |
| --- | --- |
| Windows Administrator or Guest logon | Verified the alert, matching network logon and Defender case. |
| MySQL login | Verified a scheduled Sentinel alert and linked Defender case. The alert showed a root login at 6:52:57 AM EST. The same connection submitted a request to create the ransom database 443 milliseconds later. |

The MySQL rule looks for logins. The ransom demand appears in the SQL log. A matching login alert alone would not show that the rule detected extortion.

![Separate timelines for the MySQL ransom demand and Windows authentication alerts](../assets/phase-6-detection-timeline.svg)

I reviewed five hunting exports, a Sentinel alert export and the alert and case details with AI assistance. My goal was to separate successful authentication from attempts and identify what the scheduled rules actually detected.

| Evidence | Finding | Limit |
| --- | --- | --- |
| MySQL authentication and statements | I matched 155 of 165 SQL entries in the 53-second burst to one source by host, time and connection ID. The ransom message preceded requests for financial rows. | Ten entries remain unattributed. The statements alone cannot establish data transfer or deletion. |
| Windows authentication | Three public IPs appeared in successful Administrator network logons. None matched the MySQL sources. | I found no evidence tying these logons to the ransom demand. |
| Remote desktop check | I confirmed that I used Azure Bastion with my lab admin account after the restart. The two 4:01:29 AM EST records shared one logon ID and represent my single authorized session. | No other remote interactive session appeared in the available export. Coverage ends at collection time. |
| Sentinel and Defender | The 11:13:21 AM EST network logon triggered a Windows alert at 11:27:22 AM and a case one second later. | The 14-minute, 1-second interval measures one alert. |

### How I measured the alert delay

I subtracted the activity time from the alert timestamp in each source. All times below are EST. The first row crosses midnight.

| Source | Activity | Alert recorded | Elapsed |
| --- | --- | --- | --- |
| MySQL · earliest activity in the Sentinel export | Dec 30, 11:29:54 PM | Dec 31, 2:54:06 AM | **3 h 24 min 12 s** |
| MySQL · Defender alert details | Dec 31, 6:52:57 AM | Dec 31, 7:54:20 AM | 1 h 1 min 23 s |
| Windows · Defender alert details | Dec 31, 11:13:21 AM | Dec 31, 11:27:22 AM | 14 min 1 s |

The MySQL export contained **65 distinct medium-severity alert IDs**. Sentinel recorded 61 around 2:54 AM and four around 7:54 AM, five hours apart. The 53-second burst overlapped 54 alert start times and 52 connection records. I couldn’t pair every alert with a connection. The 6:52:57 AM entry in the export also had a different ID and a timestamp nine seconds earlier than the portal alert. I kept those records separate.

The login rule alerted on authentication. I found the ransom demand in the SQL statements. These intervals measure individual examples, not average response time or proof that the schedule caused the entire delay.

**Remaining checks** · I’ll check database state, endpoint activity and available network flows for evidence of impact. I also need to verify outbound controls and actual VM uptime. The midnight shutdown was scheduled, but the logs include activity before my reported 4 AM restart. I haven’t established the downtime interval.

## Planned telemetry and evidence

| Source (subject to availability) | Questions |
| --- | --- |
| Windows Security event logs | Was authentication attempted, successful, expected or suspicious? |
| Microsoft Defender for Endpoint | What executed, on which host, under which account? |
| MySQL general query log | Which connections and SQL statements were recorded? Are they consistent with the expected baseline? |
| Azure Activity and network telemetry | Were infrastructure changes or network flows observed? |
| Microsoft Sentinel / Log Analytics | Can timestamps, identities, hosts and event IDs corroborate activity? |

Verify the actual collected tables and coverage before use; do not assume any source is enabled. Missing data is a detection gap, not proof that activity did not occur.

All network and identity activity must stay within authorized scope. Begin with controlled synthetic activity; any proposed external exposure requires a separate safety and authorization review. Never publish real credentials, public-facing management details, raw telemetry, or non-lab information.
