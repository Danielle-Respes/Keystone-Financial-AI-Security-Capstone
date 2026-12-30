# Keystone Financial | AI Honeypot & STIG Capstone

**Status: In Development — VM, MDE and local MySQL logging verified**  
**Planning initiated:** December 28, 2026 · **Type:** Personal educational capstone · **Environment:** Fictional financial services company

## Course Phase 0 — Honeypot Architecture

![Cyber Range Phase 0 reference architecture: Windows 11 honeypot VM with MySQL, network security boundaries, database log collection and endpoint monitoring.](assets/phase-0-honeypot-architecture.webp)

*Source: Cyber Range Phase 0 instructional architecture, provided for this project. This is the planned course design, not evidence of a deployed configuration.*

The project retains the same student VM throughout. The diagram is a course reference; the lab's actual configuration, effective network controls, and telemetry paths will be documented and verified during implementation. MySQL log ingestion through Azure Monitor Agent and a Data Collection Rule will be checked separately from Microsoft Defender for Endpoint onboarding. Any planned exposure must be explicitly authorized and subject to verified isolation and monitoring safeguards.

## Project Overview

Keystone Financial is an educational Azure cyber-range lab combining honeypot security monitoring, evidence-based incident investigation, ten Windows 11 DISA STIG assessments, and controlled AI security testing. I am building this capstone to extend my cyber range training into infrastructure design, digital forensics, security control validation, and the evaluation of AI-assisted security investigations.

> **Research question:** Can an AI assistant accurately interpret security telemetry, distinguish attempted attacks from successful compromises, and resist manipulation through untrusted data?

## Honeypot Course Roadmap (Phases 0–10)

The numbered course phases track the honeypot exercise. The Windows 11 STIG and AI security assessment workstreams are tracked separately below.

| Course phase | Scope | Status |
| --- | --- | --- |
| **Phase 0 — Honeypot Architecture** | Instructor reference diagram and planned telemetry paths | Documented Dec 28, 2026 |
| **[Phase 1 — Build the VM Honeypot](docs/phase-1-secops.md#course-phase-1--build-the-vm-honeypot)** | Azure Windows 11 VM, management access, NSG review and MDE onboarding | Completed Dec 28, 2026 |
| **[Phase 2 — Install & populate MySQL](docs/phase-1-secops.md#course-phase-2--install--populate-mysql)** | MySQL 8.0.45, 5,134 synthetic records, SQL queries and verified local general query logging | Completed Dec 29, 2026 |
| **Phase 3 — Wire logging to Log Analytics** | Azure Monitor Agent, Data Collection Rule, custom log table and ingestion validation | Next |
| **Phase 4 — Write detections (while the box is still clean)** | Authentication detections and baseline validation in Sentinel | Pending |
| **Phase 5 — Controlled honeypot activation** | Authorization, verified isolation, monitoring and approved activation | Pending |
| **Phase 6 — Detect the Breach** | Review observed authentication events and alerts; distinguish attempts from successful access | Pending |
| **Phase 7 — Analyze the Breach** | Correlate database, endpoint and network evidence; build a timeline | Pending |
| **Phase 8 — Contain the Breach (Isolation)** | Authorized endpoint isolation, evidence preservation and response validation | Pending |
| **Phase 9 — Eradication and Recovery** | Document remediation, recovery and validation | Pending |
| **Phase 10 — Reporting** | Evidence-supported technical report, executive summary and lessons learned | Pending |

Course phases 0–2 are documented; the VM build and local SQL logging milestones are complete. Effective network controls and centralized telemetry remain to be verified. Later phase titles are working labels for the planned activities; activation and any incident findings remain unverified.

## Capstone Workstreams

| Phase | Planned technical work | Progress |
| --- | --- | --- |
| [**01 — Honeypot & SecOps**](docs/phase-1-secops.md) | Authorized Azure lab, log collection, authentication and endpoint analysis, cross-source correlation, Sentinel workbooks, timeline, and detection gaps | 1/10 project milestones |
| [**02 — Windows 11 STIGs**](docs/phase-2-stig-tracker.md) | Select 10 applicable V2R7 controls using the internship guide and PowerShell template; capture baseline, implement, verify and document rollback | 0/10 verified |
| [**03 — AI Security Assessment**](docs/phase-3-ai-assessment.md) | Compare independent human investigations and AI findings against reference evidence; measure accuracy, errors, time and resistance to controlled prompt injection | 0 tests |

[View the project tracker and deliverables](PROJECT-TRACKER.md)

## Course Phase 1 — Build the VM Honeypot

**Completed December 28, 2026.** I deployed a Windows 11 VM in Azure, reviewed its network security configuration, connected through Azure Bastion, onboarded the VM to Microsoft Defender for Endpoint and verified a healthy sensor. [Read the deployment record](docs/phase-1-secops.md#course-phase-1--build-the-vm-honeypot). Effective network rules and process telemetry still require validation.

## Course Phase 2 — Install & populate MySQL

**Completed December 29, 2026.**

![Synthetic database baseline: 5,134 records across four tables, verified December 29, 2026.](assets/synthetic-database-baseline.svg)

This is my first hands-on SQL and relational database administration exercise. I installed MySQL 8.0.45, populated an instructor-provided synthetic database, verified the record counts, and confirmed that read-only test queries were recorded in the local general query log after service restart. [Read the deployment and validation record](docs/phase-1-secops.md#course-phase-2--install--populate-mysql).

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

## Evidence and Safety

All activities are limited to authorized, isolated lab infrastructure. Public material will contain only reviewed, sanitized or synthetic evidence. No real financial records, employer or volunteer-organization data, credentials, secrets or unsanitized telemetry will be shared with external AI services or published here. Control-to-incident relationships will not be described as proven prevention without testing.

**Learning disclosure:** This is an educational project. AI is used for coaching, query/script guidance and documentation; my own investigations and the AI evaluation results will be distinguished in the evidence records.

**Current milestone (December 29, 2026):** Course Phases 1–2 completed: VM and MDE onboarding, MySQL installation, 5,134 synthetic records and local general query log verification. Next: Azure Monitor Agent / Data Collection Rule, Log Analytics ingestion, effective connectivity verification and baseline detections. Honeypot activation, incident findings, STIG remediations and AI evaluation remain pending.
