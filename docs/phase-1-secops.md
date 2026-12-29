# Phase 1 — Honeypot & Security Operations

**Status:** In progress — course Phase 1 (VM build and MDE onboarding) completed December 28, 2026.  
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

## Course Phase 1 — Deployment record

| Item | Evidence / outcome |
| --- | --- |
| Azure VM | Windows 11 Pro 25H2, x64, Standard_D2als_v6, Standard SSD LRS; deployment observed running |
| Network configuration | Assigned Cyber Range VNet and subnet; dedicated NIC NSG confirmed, default inbound rules reviewed, no custom public inbound allow rule observed |
| Management access | Connected through Azure Bastion |
| Endpoint monitoring | Course-provided Windows onboarding script reported successful MDE onboarding |
| Device verification | I located my device in `DeviceInfo` and reported a healthy sensor |
| Remaining validation | Effective security rules, connectivity restrictions, process telemetry and database log ingestion are not yet verified |

This completes the course VM-build milestone, not the whole security operations phase. I performed the configuration and checked the device using instructor materials and AI-assisted troubleshooting. Screenshots and raw records remain private; this is a sanitized progress record. No compromise or complete isolation is claimed.

## Planned telemetry and evidence

| Source (subject to availability) | Questions |
| --- | --- |
| Windows Security event logs | Was authentication attempted, successful, expected or suspicious? |
| Microsoft Defender for Endpoint | What executed, on which host, under which account? |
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
