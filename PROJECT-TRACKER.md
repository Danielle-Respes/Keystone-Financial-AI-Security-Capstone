# Keystone Financial — Project Tracker

**Planning initiated:** December 28, 2026.  
**Current status:** In development — Course Phases 1–2 completed; local database logging verified December 29, 2026.

| Phase | Completion | Next action |
| --- | --- | --- |
| [1 — Honeypot & SecOps](docs/phase-1-secops.md) | 1/10 project milestones | Configure Azure Monitor Agent / DCR and validate ingestion; confirm effective network rules and process telemetry. |
| [2 — Windows 11 STIGs](docs/phase-2-stig-tracker.md) | 0/10 verified controls | Obtain official V2R7 internship guide and template; assess baseline. |
| [3 — AI Security Assessment](docs/phase-3-ai-assessment.md) | 0 tests executed | Define labeled evidence packets and scoring protocol before testing. |

## Evidence and deliverables

- [ ] Reviewed lab architecture diagram (actual, not proposed)
- [x] Synthetic database inventory and local general query logging verified
- [ ] Verified monitoring and telemetry inventory
- [ ] Sentinel workbook and investigation timeline
- [ ] Detection gaps and remediation priorities
- [ ] Ten individual STIG remediation records with before/after evidence and rollback procedures
- [ ] Human-versus-AI evaluation dataset and results (sanitized or synthetic only)
- [ ] AI security and prompt injection assessment
- [ ] Executive summary and technical report

## Activity log

| Date | Activity | State |
| --- | --- | --- |
| 2026-12-28 | Project scope and documentation established; published planned roadmap | Planning |
| 2026-12-28 | Windows 11 VM deployed; NSG configuration reviewed; Bastion access and MDE onboarding completed; device and healthy sensor reported in DeviceInfo | Course Phase 1 complete; additional validation pending |

| 2026-12-29 | MySQL 8.0.45 installed; four synthetic tables populated (5,134 rows); local general query log captures version and count queries after restart | Course Phase 2 complete; centralized ingestion pending |

Update this tracker only when evidence supports the change. Effective network controls, process telemetry, centralized database log ingestion, STIG implementation, incident findings and AI performance results require further verification.
