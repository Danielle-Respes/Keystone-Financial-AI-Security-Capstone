# Windows 11 hardening | Microsoft Windows 11 STIG V2R11

**0 of 10 remediations verified** · Azure lab · Tenable Policy Compliance Auditing · PowerShell

## 1. Candidate controls

I configured the V2R11 audit in Tenable. These ten candidates are a starting point. I’ll select the final controls from applicable failures in the authenticated baseline scan.

[View the full V2R11 benchmark](https://stigaview.com/products/win11/v2r11/onepage/) · [Tenable audit](https://www.tenable.com/audits/DISA_STIG_Microsoft_Windows_11_v2r11)

| STIG ID | Control summary | Severity | Baseline | Fix | Retest |
| --- | --- | --- | --- | --- | --- |
| [WN11-CC-000066](https://stigaview.com/products/win11/v2r11/WN11-CC-000066/) | Include command lines in process creation events | CAT II | Pending | — | — |
| [WN11-CC-000180](https://stigaview.com/products/win11/v2r11/WN11-CC-000180/) | Turn off AutoPlay for non-volume devices | CAT I | Pending | — | — |
| [WN11-CC-000185](https://stigaview.com/products/win11/v2r11/WN11-CC-000185/) | Block automatic execution of AutoRun commands | CAT I | Pending | — | — |
| [WN11-CC-000190](https://stigaview.com/products/win11/v2r11/WN11-CC-000190/) | Turn off AutoPlay on all drives | CAT I | Pending | — | — |
| [WN11-AU-000050](https://stigaview.com/products/win11/v2r11/WN11-AU-000050/) | Audit successful process creation | CAT II | Pending | — | — |
| [WN11-AU-000035](https://stigaview.com/products/win11/v2r11/WN11-AU-000035/) | Audit failed user account management operations | CAT II | Pending | — | — |
| [WN11-AC-000020](https://stigaview.com/products/win11/v2r11/WN11-AC-000020/) | Remember the last 24 passwords | CAT II | Pending | — | — |
| [WN11-AC-000030](https://stigaview.com/products/win11/v2r11/WN11-AC-000030/) | Set a minimum password age of at least one day | CAT II | Pending | — | — |
| [WN11-CC-000326](https://stigaview.com/products/win11/v2r11/WN11-CC-000326/) | Enable PowerShell script block logging | CAT II | Pending | — | — |
| [WN11-CC-000335](https://stigaview.com/products/win11/v2r11/WN11-CC-000335/) | Block unencrypted traffic from the WinRM client | CAT II | Pending | — | — |

Each ID links to the full requirement and check procedure. A dash means no action has been documented.

## 2. VM creation and lab setup

I’m using a separate Windows 11 Pro VM for this assessment. I’ll check each requirement against the VM’s edition, domain status and role before changing any settings.

**January 1, 2027 · Scan troubleshooting** — After creating the VM, I signed in, disabled Windows Firewall and restarted the Tenable compliance scan. At the time of this entry, the scan was still running. I haven’t confirmed whether the firewall affected the first attempt.

**Baseline follow-up** — Re-enable Windows Firewall, verify scanner access and repeat the scan with the firewall enabled. Keep the troubleshooting results separate from the baseline used to measure remediation.

## 3. Tenable baseline

<details>
<summary><strong>How I configured the audit and investigated the invalid target error</strong></summary>

I selected **Policy Compliance Auditing** and added **DISA Microsoft Windows 11 STIG v2r11**. When I tried to save, Tenable reported `Invalid 'targets' field`. The audit was listed, but I still needed to check the scan target.

| Scan setting | What to check |
| --- | --- |
| Settings → Basic → General → Scanner | Select an internal scanner with access to the lab network. |
| Settings → Basic → General → Targets | Enter only the assessment VM’s private IPv4 address from Azure Overview. |
| User Permissions | Leave Default at No Access for this individual scan. This controls scan sharing. |
| Credentials → Windows | Use the VM’s local administrator credentials for the authenticated checks. |
| Compliance | Confirm that the Windows 11 V2R11 audit appears once. |

**Pending validation** · Save and launch the scan, confirm successful Windows authentication and review the audit results. Preserve a dated baseline before making changes. An empty result does not establish compliance.

</details>

## 4. Our remediation methodology

### How we’ll select our 10 STIGs

| Difficulty | Quantity | Focus |
| --- | ---: | --- |
| Easy | 4 | Registry-based security settings |
| Easy–Medium | 2 | Audit policies |
| Medium | 2 | Authentication and account security |
| Medium | 1 | PowerShell security |
| Medium | 1 | Endpoint or network security |
| **Total** | **10** | |

Difficulty estimates the work involved. The CAT rating in the first table describes the severity assigned by DISA.

1. **Select** applicable failures and confirm the internship’s required benchmark and PowerShell template. Replace any candidate that already passes or does not apply.
2. **Record** the original setting, timestamp, expected result and rollback steps.
3. **Remediate** one control at a time with PowerShell and check for unintended effects.
4. **Verify** using the same audit version or the published check procedure. Count a fix only when the evidence shows a change from failed to passed.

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
