# SOC274 | PAN-OS Command Injection Investigation

**Training exercise:** July 2026 · **Severity:** Critical · **Verdict:** True positive

## Executive summary

An external HTTP request targeted a Palo Alto Networks firewall in a scenario involving CVE-2024-3400. The malicious request and subsequent communication between the firewall and the same external source supported the assessment of successful command execution. The affected device was contained and the incident escalated within the simulation.

## Investigation and evidence

1. Reviewed the critical alert and the affected GlobalProtect interface.
2. Examined the suspicious request and identified indicators consistent with command injection.
3. Correlated network and endpoint telemetry to identify subsequent communication with the same external source.
4. Assessed the potential impact of compromise of an internet-facing security device.

## Verdict and response

The alert was classified as a true positive. The observed callback was consistent with the behaviour expected from the malicious request and strengthened the compromise assessment. The available evidence did not establish wider network compromise or the precise contents of the callback. The report records device containment and Tier 2 escalation in the simulated environment.

## Recommendations

- Review the firewall for additional commands, persistence and unauthorised configuration changes.
- Search historical telemetry for related activity and restrict malicious communications where appropriate.
- Rotate administrative credentials if exposure is suspected.
- Prioritise vendor security updates and monitoring of internet-facing devices.

## Evidence boundaries

Adapted from the original SOC274 report, pages 2–5 and 7–8. The appendix describes network and endpoint telemetry, simulated containment and final alert disposition. Raw evidence and assessment answers are not included here.
