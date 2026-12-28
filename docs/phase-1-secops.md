# Phase 1 — Honeypot & Security Operations

**Status:** Pending technical implementation.  
**Environment:** Fictional financial services company; isolated, authorized lab only.

## Milestones

- [ ] Define business scenario, assets, scope, cost ceiling and network separation.
- [ ] Confirm internship requirements and approved Azure subscription, permissions and available licenses.
- [ ] Design and review the isolated lab architecture, management access, outbound restrictions, and emergency shutdown procedure.
- [ ] Configure authorized infrastructure and capture a reproducible configuration record.
- [ ] Configure monitoring and verify log delivery, time synchronization, retention and visibility.
- [ ] Establish normal activity with controlled, documented actions.
- [ ] Investigate authentication, process and network events; correlate available sources.
- [ ] Create Sentinel workbooks and evidence-supported timeline.
- [ ] Identify detection gaps, distinguish attempted activity from confirmed compromise and prioritize remediation.
- [ ] Review and sanitize the report before publishing.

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
