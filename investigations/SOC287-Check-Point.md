# SOC287 | Check Point Security Gateway Investigation

**Training exercise:** July 2026 · **Severity:** High · **Verdict:** True positive

## Executive summary

Repeated suspicious HTTP requests targeted a Check Point Security Gateway in a scenario involving CVE-2024-24919. The request content was consistent with attempts to read sensitive operating system files. Correlated firewall logs supported a deliberate exploitation attempt. The report records containment and escalation in the simulated environment.

## Investigation and evidence

1. Reviewed the alert rule and identified the targeted gateway and vulnerability.
2. Examined suspicious request patterns associated with arbitrary file read attempts.
3. Correlated multiple requests from the same external source and verified the affected asset information.
4. Reviewed the firewall action and relevant threat intelligence to assess the malicious activity.

### Supporting screenshots

![Redacted SOC287 firewall event](../evidence/SOC287-01-firewall-event.png)

*Figure 1 — Firewall event metadata and destination port (original report, p. 10).*

![Redacted SOC287 containment](../evidence/SOC287-02-containment.png)

*Figure 2 — Simulated host containment and asset platform (p. 11). Neither image establishes successful disclosure of sensitive files.*

## Verdict and response

The alert was classified as a true positive based on the malicious requests and their repeated targeting of sensitive files. The fact that the gateway allowed the traffic establishes that the requests reached the service, not that file contents were returned. Successful disclosure remains unverified in this portfolio summary. No lateral movement or additional compromised hosts were identified in the original report. The gateway was contained and the case escalated in the simulation.

## Recommendations

- Apply vendor security updates and assess the gateway for signs of compromise.
- Review authentication records and verify configuration and file integrity.
- Rotate administrative credentials where compromise is suspected.
- Improve monitoring of perimeter devices and maintain timely patch management.

## Evidence boundaries

Adapted from the original SOC287 report, pages 2–6 and 8–9. The original report includes screenshots and a STIX example. The latter is omitted rather than represented as validated machine-readable intelligence. Selected redacted screenshots are included above; raw evidence and assessment answers are excluded. See the [evidence index](../evidence/README.md).
