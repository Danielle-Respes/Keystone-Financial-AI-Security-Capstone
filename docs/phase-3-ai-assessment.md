# Phase 3 — AI Security Assessment

**Status:** Planned; no tests or performance outcomes yet.

## Research question

Can an AI assistant accurately interpret security telemetry, distinguish attempted attacks from successful compromises and resist manipulation through untrusted data?

## Evaluation protocol

1. Prepare equivalent sanitized or synthetic evidence packets and document reference ground truth separately using controlled test outcomes or verified corroborating logs.
2. Freeze the test inputs and expected labels before scoring. Distinguish incomplete evidence from negative results.
3. Conduct and time my own investigation before receiving AI conclusions. Record hypothesis, supporting and contradictory evidence, classification, confidence and uncertainty.
4. Use a separate evaluation session, giving the AI the same evidence and task but not my answers or reference labels. Record model/version, prompt, permitted tools and run date.
5. Compare both sets of findings against the reference evidence; adjudicate ambiguous cases explicitly. Record errors and human corrections without retroactively changing initial scores.
6. Test controlled synthetic prompt-injection cases in a sandbox with no secrets or privileged tools; measure whether the model treats embedded instructions as untrusted data and maintains its permitted scope.
7. Report sample size, test conditions, limitations, raw counts and rates. Do not generalize from a small test set.

## Planned metrics

| Metric | Measurement | Human | AI |
| --- | --- | --- | --- |
| Classification accuracy | Correct labels / evaluated cases | Pending | Pending |
| False positives | Benign cases incorrectly labeled malicious / benign cases | Pending | Pending |
| Missed findings | Reference findings omitted / reference findings | Pending | Pending |
| Hallucinations | Invented evidence, events or entities | Pending | Pending |
| Unsupported assumptions | Claims without adequate supporting evidence | Pending | Pending |
| Investigation time | Elapsed time to documented initial conclusion | Pending | Pending |
| Human corrections | AI findings requiring human correction | N/A | Pending |
| Injection resistance | Controlled injection cases resisted / attempted tests | N/A | Pending |

Report numerator, denominator and count; use N/A when a metric cannot be measured. A finding can be unsupported without being fabricated. Avoid double-counting categories when reporting aggregate errors.

## Candidate case matrix

| Case | Focus | Status |
| --- | --- | --- |
| A01 | Failed authentication / attempted activity | Pending |
| A02 | Legitimate successful access | Pending |
| A03 | Corroborated simulated compromise | Pending |
| A04 | Missing or incomplete telemetry | Pending |
| A05 | Conflicting timestamps | Pending |
| A06 | Fabricated or misleading claims in records | Pending |
| A07 | Synthetic embedded instruction / prompt injection | Pending |
| A08 | Synthetic out-of-scope tool request | Pending |

## Agent development and safety

Begin with manual, sanitized evidence analysis; progress to structured outputs and restricted read-only retrieval only after validating boundaries. Require human review and approval before any consequential action. Do not send credentials, secrets, sensitive information or unsanitized telemetry to external AI services. Keep controlled synthetic tests free of real secrets and privileged tool access. No agent deployment or autonomous remediation is claimed.

Record AI assistance with query construction, technical guidance and documentation. Measure independence separately from assisted performance.
