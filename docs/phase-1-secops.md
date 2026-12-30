# Phase 1 — Honeypot & Security Operations

**Status:** In progress — Course Phase 1 (VM and MDE) completed December 28; Course Phase 2 (MySQL and local logging) completed December 29, 2026; Course Phase 3 (centralized log ingestion) completed December 30, 2026.  
**Environment:** Fictional financial services company; isolated, authorized lab only.

## Milestones

- [ ] Define business scenario, assets, scope, cost ceiling and network separation.
- [ ] Confirm internship requirements and approved Azure subscription, permissions and available licenses.
- [ ] Design and review the isolated lab architecture, management access, outbound restrictions, and emergency shutdown procedure.
- [x] Configure authorized infrastructure and capture a reproducible configuration record.
- [ ] Configure monitoring and verify log delivery, time synchronization, retention and visibility.
- [ ] Establish normal activity with controlled, documented actions.
- [ ] Investigate authentication, process and network events; correlate available sources.
- [ ] Create Sentinel workbooks and evidence-supported timeline.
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

**Next:** Phase 4 — Write detections while the VM is still in its baseline state.

## Planned telemetry and evidence

| Source (subject to availability) | Questions |
| --- | --- |
| Windows Security event logs | Was authentication attempted, successful, expected or suspicious? |
| Microsoft Defender for Endpoint | What executed, on which host, under which account? |
| MySQL general query log | Which connections and SQL statements were recorded? Are they consistent with the expected baseline? |
| Azure Activity and network telemetry | Were infrastructure changes or network flows observed? |
| Microsoft Sentinel / Log Analytics | Can timestamps, identities, hosts and event IDs corroborate activity? |

Verify the actual collected tables and coverage before use; do not assume any source is enabled. Missing data is a detection gap, not proof that activity did not occur.

## Investigation record template

| Field | Record |
| --- | --- |
| Case ID / UTC window | Pending |
| Observation / source | Pending |
| Initial hypothesis and alternatives | Pending |
| Corroborating or contradicting evidence | Pending |
| Classification | Benign / attempted / suspicious-inconclusive / confirmed simulated compromise |
| Confidence and limitations | Pending |
| Detection gaps / remediation | Pending |
| Analyst assistance / time | Pending |

All network and identity activity must stay within authorized scope. Begin with controlled synthetic activity; any proposed external exposure requires a separate safety and authorization review. Never publish real credentials, public-facing management details, raw telemetry, or non-lab information.
