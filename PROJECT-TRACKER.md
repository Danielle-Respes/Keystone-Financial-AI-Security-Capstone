[← Keystone Financial · All projects](README.md)

# Keystone Financial | Project tracker

| Independent project | Progress | Next step |
| --- | --- | --- |
| [Honeypot & Digital Forensics](docs/honeypot.md) | [Incident report published](docs/Keystone-Incident-Report.pdf) | Document remaining gaps in containment and recovery evidence. |
| [Windows 11 STIG Hardening](docs/phase-2-stig-tracker.md) | V2R11 baseline complete · 257 controls assessed · 0 of 10 fixes verified | Test the first manual fix, verify rollback and repeat with PowerShell. |
| [AI Security Assessment](docs/phase-3-ai-assessment.md) | Planned · 0 tests run | Prepare sanitized inputs for the [priority comparison](docs/phase-3-ai-assessment.md#a09--does-the-priority-score-change-the-decision). |

## Honeypot course progress

[Original course roadmap](https://github.com/Danielle-Respes/Keystone-Financial-AI-Security-Capstone/blob/9876aa5c800a6ba8cef03dcd26f06d2031278c26/README.md#honeypot-course-roadmap-phases-010)

- [x] Phase 0 — Honeypot Architecture (reference design documented Dec 28, 2026)
- [x] Phase 1 — Build the VM Honeypot (Dec 28, 2026)
- [x] Phase 2 — Install & populate MySQL (Dec 29, 2026)
- [x] Phase 3 — Wire logging to Log Analytics (Dec 30, 2026; [evidence](docs/phase-1-secops.md#course-phase-3--wire-logging-to-log-analytics))
- [x] Phase 4 — Write detections (while the box is still clean) (Dec 30, 2026; [evidence](docs/phase-1-secops.md#course-phase-4--write-detections))
- [x] Phase 5 — Controlled honeypot activation (Weaken & expose) (Dec 30, 2026; [course evidence](docs/phase-1-secops.md#course-phase-5--controlled-honeypot-activation-weaken--expose); effective containment unverified)
- [x] [Phase 6 — Detect the Breach](docs/phase-1-secops.md#phase-6-detection-review) (2 of 2 alert reviews complete, Dec 31, 2026)
- [ ] Phase 7 — Analysis published, full impact unresolved
- [ ] Phase 8 — Isolation submitted, enforcement time unverified
- [ ] Phase 9 — Synthetic data regenerated, original recovery unconfirmed
- [x] Phase 10 — Incident report and seven KQL hunts published

Phase 0 tracks the course reference map, not verified deployed architecture. The optional database backup and additional network and telemetry checks remain pending.

## Evidence and deliverables

- [ ] Reviewed lab architecture diagram (actual, not proposed)
- [x] Synthetic database inventory and local general query logging verified
- [x] Verified monitoring and telemetry inventory (six tables returned VM-scoped results; retention and full coverage not assessed)
- [x] Two scheduled Sentinel authentication rules configured; baseline queries validated; both Enabled confirmed (both alerts and associated cases verified December 31)
- [x] Pre-breach and post-breach investigation packages compared
- [x] Course-defined exposure reference (UTC): `2026-12-31T01:38:22.3426143Z`; exact NSG modification time unverified
- [ ] Verify effective containment and document actual VM runtime/downtime before continuing
- [x] Windows authentication workbook snapshot and investigation timeline · Jan 1, 2027
- [ ] Detection gaps and remediation priorities
- [ ] Ten individual STIG remediation records with before/after evidence and rollback procedures
- [ ] Human-versus-AI evaluation dataset and results (sanitized or synthetic only)
- [ ] AI security and prompt injection assessment
- [x] Incident report published

## Activity log

| Date | Activity | State |
| --- | --- | --- |
| 2026-12-28 | Project scope and documentation established; published planned roadmap | Planning |
| 2026-12-28 | Windows 11 VM deployed; NSG configuration reviewed; Bastion access and MDE onboarding completed; device and healthy sensor reported in DeviceInfo | Course Phase 1 complete; additional validation pending |
| 2026-12-29 | MySQL 8.0.45 installed; four synthetic tables populated (5,134 rows); local general query log captures version and count queries after restart | Course Phase 2 complete; centralized ingestion pending | 
| 2026-12-30 | DCR configured, AMA 1.47.1.0 provisioned; 47 MySQL log records including an exact test marker, plus 5,552 records across five Defender tables returned from VM-filtered queries | Course Phase 3 complete; detection baseline next |
| 2026-12-30 | Created two enabled Sentinel scheduled analytics rules (Windows: 10 min; MySQL: 5 hr), corrected the database device filter, and validated zero matching VM logons and two known local MySQL connections | Course Phase 4 complete; scheduled alert delivery unverified |
| 2026-12-30 (EST) | Completed Phase 5 configuration checklist; reported pre-breach package capture; confirmed both enabled rules in unified view; recorded DeviceInfo reference in UTC and documented missing matching network-rule audit event | Course Phase 5 checklist complete; effective containment unverified; no compromise established |
| 2026-12-31 | Verified one scheduled Windows alert and associated Defender case. Confirmed the only observed RDP session was my own Azure Bastion login. Documented A09 to test how priority affects AI review. | Windows review complete. A09 planned, zero runs. |
| 2026-12-31 | Verified the MySQL alert and linked case. Compared 65 distinct alert IDs with the SQL timeline and measured 3 h 24 min 12 s from the earliest activity to its alert record. | Phase 6 complete. Phase 7 impact assessment pending. |
| 2027-01-01 | Published the honeypot investigation and completed a separate authenticated Windows 11 compliance baseline. | Ten failed controls selected for testing. |

Update this tracker only when evidence supports the change. Effective network controls, retention, time synchronization, full authentication coverage, STIG implementation, incident impact and AI performance results require further verification.
