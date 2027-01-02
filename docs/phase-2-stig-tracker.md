# Windows 11 hardening | DISA STIG V2R11

**Keystone Financial** · Guided Cyber Range lab · Azure · Tenable · January 1, 2027

I investigated a registry access error and verified that Tenable completed an authenticated scan of my Windows 11 lab VM. **149 of 257 controls failed.** I selected ten failed controls for manual testing and PowerShell remediation.

| Controls assessed | Failed | Passed | Warnings | Errors |
| ---: | ---: | ---: | ---: | ---: |
| **257** | **149** | **97** | **10** | **1** |

**0 of 10 fixes verified.** Three high-severity findings in my shortlist involve AutoPlay and AutoRun. The remaining seven cover logging, account policies and remote management.

## 1. Ten controls to remediate

Each ID links to its check procedure. A dash means the test is pending.

| STIG ID | Control summary | Severity | Baseline | Manual | Undo | Script |
| --- | --- | --- | --- | --- | --- | --- |
| [WN11-CC-000066](https://stigaview.com/products/win11/v2r11/WN11-CC-000066/) | Include command lines in process creation events | CAT II | **Fail** | — | — | — |
| [WN11-CC-000180](https://stigaview.com/products/win11/v2r11/WN11-CC-000180/) | Turn off AutoPlay for non-volume devices | CAT I | **Fail** | — | — | — |
| [WN11-CC-000185](https://stigaview.com/products/win11/v2r11/WN11-CC-000185/) | Block automatic execution of AutoRun commands | CAT I | **Fail** | — | — | — |
| [WN11-CC-000190](https://stigaview.com/products/win11/v2r11/WN11-CC-000190/) | Turn off AutoPlay on all drives | CAT I | **Fail** | — | — | — |
| [WN11-AU-000050](https://stigaview.com/products/win11/v2r11/WN11-AU-000050/) | Audit successful process creation | CAT II | **Fail** | — | — | — |
| [WN11-AU-000035](https://stigaview.com/products/win11/v2r11/WN11-AU-000035/) | Audit failed user account management operations | CAT II | **Fail** | — | — | — |
| [WN11-AC-000020](https://stigaview.com/products/win11/v2r11/WN11-AC-000020/) | Remember the last 24 passwords | CAT II | **Fail** | — | — | — |
| [WN11-AC-000030](https://stigaview.com/products/win11/v2r11/WN11-AC-000030/) | Set a minimum password age of at least one day | CAT II | **Fail** | — | — | — |
| [WN11-CC-000326](https://stigaview.com/products/win11/v2r11/WN11-CC-000326/) | Enable PowerShell script block logging | CAT II | **Fail** | — | — | — |
| [WN11-CC-000335](https://stigaview.com/products/win11/v2r11/WN11-CC-000335/) | Block unencrypted traffic from the WinRM client | CAT II | **Fail** | — | — | — |

<details>
<summary><strong>Instructor example · Application event log size</strong></summary>

[WN11-AU-000500](https://stigaview.com/products/win11/v2r11/WN11-AU-000500/) also failed. Tenable returned `NULL` for the policy value. The requirement is at least 32,768 KB. This instructor example is separate from the ten controls above.

</details>

## 2. VM creation and lab setup

I rebuilt the Windows 11 lab VM separately from the honeypot, signed in through Azure Bastion and updated the scan target. I used the internal scanner and a private address. Windows Firewall was disabled during the lab run. Restoring it and confirming scanner access remain open tasks.

<details>
<summary><strong>Scan configuration and the initial target error</strong></summary>

My first setup used Policy Compliance Auditing. After an `Invalid 'targets' field` message, I checked the VM’s private address and entered it under Basic → General → Targets. For the baseline I followed the instructor’s Advanced Network Scan workflow.

| Setting | Baseline configuration |
| --- | --- |
| Discovery | Ping and fast network discovery enabled |
| Authentication | Windows administrator credentials over SMB |
| Compliance | [DISA Windows 11 V2R11](https://www.tenable.com/audits/DISA_STIG_Microsoft_Windows_11_v2r11) |
| Evidence | Nessus Scan Information (19506) and Windows Compliance Checks (21156) |

</details>

## 3. How I verified the baseline

<details>
<summary><strong>Why a completed scan returned no usable STIG results</strong></summary>

The first export showed that the scanner reached the VM. Plugin 19506 reported no credentialed checks. Plugin 21156 returned `REG_ERROR_HKLM_CONNECT` while reading the Windows build number. That explained why Tenable couldn’t establish whether the Windows 11 audit applied.

| Evidence | Earlier scan | Baseline |
| --- | --- | --- |
| Duration | 1 min 6 sec | 29 min 36 sec |
| Credentialed checks | No | Yes, via SMB |
| Windows 11 applicability | Registry warning | Passed |
| Individual STIG results | 0 | 257 |

I reviewed Remote Registry access with AI assistance. The successful export confirmed Windows build 26200 and showed that Tenable stopped Remote Registry after scanning. I couldn’t isolate which change restored access.

**What I learned** — I now check authentication and audit applicability before interpreting a zero on the vulnerability dashboard.

</details>

<details>
<summary><strong>How I counted the results and handled the error</strong></summary>

The CSV contained 261 rows. Three reported scanner diagnostics and one confirmed that the audit applied to Windows 11. Excluding those four left 257 unique STIG IDs.

The ten warnings need review. [WN11-00-000065](https://stigaview.com/products/win11/v2r11/WN11-00-000065/) returned an error because the scanner lacked user information to assess inactive accounts. I counted it separately from failures.

</details>

## 4. Our remediation methodology

| Baseline | Manual change and restart | Restore original setting | PowerShell implementation |
| --- | --- | --- | --- |
| **Fail** | Rescan for **Pass** | Rescan for **Fail** | Rescan for **Pass** |

I’ll record the original setting before each change, use the same audit version for each rescan and preserve all four results. After verification, I’ll publish the documented script using the [internship template](https://github.com/joshmadakor1/lognpacific-public/blob/main/cyber-range/vulnerability-remediations/__template_remediation-STIG-ID-WN11-AU-000500.ps1) and add its link to my experience tracker.

### How I grouped the ten controls

| Difficulty | Quantity | Focus |
| --- | ---: | --- |
| Easy | 4 | Registry-based security settings |
| Easy–Medium | 2 | Audit policies |
| Medium | 2 | Authentication and account security |
| Medium | 1 | PowerShell security |
| Medium | 1 | Endpoint or network security |
| **Total** | **10** | |

Difficulty estimates the work involved. The CAT rating in the first table describes the severity assigned by DISA.

<details>
<summary><strong>Evidence and rollback checklist for each control</strong></summary>

1. Official STIG ID and title (V2R11 reference)
2. Official severity category
3. Security risk and rationale
4. Original configuration and timestamp
5. PowerShell implementation using the internship template
6. Before-and-after evidence and change record
7. Compliance verification and any exceptions
8. Rollback procedure, prerequisites and validation status
9. Business impact and trade-offs
10. What I learned (own reasoning and assistance disclosed)

### Link to Phase 1

Compare each control with observed honeypot activity and label the relationship as preventive, detective or impact-limiting where supported. A plausible relationship is not proof of prevention; only make a tested claim when comparable baseline and post-change results support it.

Capture the baseline and safe recovery method before changing the assessment VM. Do not make hardening changes to production or shared machines. Review scripts, use least privilege where practical and preserve administrative recovery access.

</details>
