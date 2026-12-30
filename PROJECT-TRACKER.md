# Keystone Financial — Project Tracker

**Planning initiated:** December 28, 2026.  
**Current status:** In development — Course Phases 1–4 completed; centralized database and endpoint telemetry and two detection queries verified December 30, 2026.

## Capstone workstreams

| Workstream | Completion | Next action |
| --- | --- | --- |
| [1 — Honeypot & SecOps](docs/phase-1-secops.md) | 2/10 project milestones complete; monitoring partially verified | Confirm effective network controls, retention, time synchronization, authorized isolation and scheduled alert delivery before controlled activation. |
| [2 — Windows 11 STIGs](docs/phase-2-stig-tracker.md) | 0/10 verified controls | Obtain official V2R7 internship guide and template; assess baseline. |
| [3 — AI Security Assessment](docs/phase-3-ai-assessment.md) | 0 tests executed | Define labeled evidence packets and scoring protocol before testing. |

## Honeypot course progress

[Full numbered course roadmap (Phases 0–10)](README.md#honeypot-course-roadmap-phases-010)

- [x] Phase 0 — Honeypot Architecture (reference design documented Dec 28, 2026)
- [x] Phase 1 — Build the VM Honeypot (Dec 28, 2026)
- [x] Phase 2 — Install & populate MySQL (Dec 29, 2026)
- [x] Phase 3 — Wire logging to Log Analytics (Dec 30, 2026; [evidence](docs/phase-1-secops.md#course-phase-3--wire-logging-to-log-analytics))
- [x] Phase 4 — Write detections (while the box is still clean) (Dec 30, 2026; [evidence](docs/phase-1-secops.md#course-phase-4--write-detections))
- [ ] Phase 5 — Controlled honeypot activation (next; safety and authorization review required)
- [ ] Phase 6 — Detect the Breach
- [ ] Phase 7 — Analyze the Breach
- [ ] Phase 8 — Contain the Breach (Isolation)
- [ ] Phase 9 — Eradication and Recovery
- [ ] Phase 10 — Reporting

Phase 0 tracks the course reference map, not verified deployed architecture. The optional database backup and additional network and telemetry checks remain pending.

## Evidence and deliverables

- [ ] Reviewed lab architecture diagram (actual, not proposed)
- [x] Synthetic database inventory and local general query logging verified
- [x] Verified monitoring and telemetry inventory (six tables returned VM-scoped results; retention and full coverage not assessed)
- [x] Two scheduled Sentinel authentication rules configured; baseline queries validated (scheduled alert delivery not tested)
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
| 2026-12-30 | DCR configured, AMA 1.47.1.0 provisioned; 47 MySQL log records including an exact test marker, plus 5,552 records across five Defender tables returned from VM-filtered queries | Course Phase 3 complete; detection baseline next |
| 2026-12-30 | Created two enabled Sentinel scheduled analytics rules (Windows: 10 min; MySQL: 5 hr), corrected the database device filter, and validated zero matching VM logons and two known local MySQL connections | Course Phase 4 complete; scheduled alert delivery and controlled activation pending |

Update this tracker only when evidence supports the change. Effective network controls, retention, time synchronization, full authentication coverage, scheduled alert delivery, STIG implementation, incident findings and AI performance results require further verification.
