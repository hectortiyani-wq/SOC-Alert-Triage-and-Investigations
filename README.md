# SOC Alert Triage & Investigations

**Defensive security | Security event analysis | Incident response**

A portfolio of three simulated SOC investigations completed during cybersecurity training in July 2026. The case studies demonstrate how alert evidence is evaluated, malicious activity is classified, uncertainty is documented and response recommendations are developed.

## Case studies

| Investigation | Severity | Verdict | Scope |
| --- | --- | --- | --- |
| [SQL injection](investigations/SOC127-SQL-Injection.md) | High | True positive | Malicious web traffic; compromise not established |
| [PAN-OS command injection](investigations/SOC274-PAN-OS.md) | Critical | True positive | Exploitation with corroborating callback telemetry |
| [Check Point arbitrary file read](investigations/SOC287-Check-Point.md) | High | True positive | Repeated exploitation attempts; file disclosure not established |

## Investigative approach

- Review the detection rule and alert context.
- Correlate HTTP, network, proxy and endpoint telemetry where available.
- Examine suspicious indicators and relevant vulnerability information.
- Distinguish observed events from inferred impact.
- Document severity, verdict, escalation and recommended response.

## Skills demonstrated

Alert triage · Log analysis · Threat intelligence enrichment · Evidence correlation · Incident reporting · Containment and escalation · Remediation planning

## Scope and limitations

All cases are simulated training exercises, not production incidents or professional SOC employment. These summaries are adapted from my original July 2026 SOC Analysis & Triage reports. Raw indicators, exploit strings, assessment answers and original PDFs are excluded. Seven selected redacted screenshots are included and embedded in the case studies. See the [supporting evidence index](evidence/README.md) for source references and limitations. The underlying logs have not been independently revalidated for this portfolio edition.
