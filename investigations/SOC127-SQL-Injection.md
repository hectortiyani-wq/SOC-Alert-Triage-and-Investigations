# SOC127 | SQL Injection Investigation

**Training exercise:** July 2026 · **Severity:** High · **Verdict:** True positive

## Executive summary

A suspicious HTTP request targeted an internal web application. Request content consistent with SQL injection, an automated exploitation tool's user-agent and the external-to-internal traffic direction supported the malicious classification. The request was allowed and returned HTTP 200. The evidence did not establish successful database extraction or command execution.

## Investigation and evidence

1. Reviewed the alert rule to understand the detected web attack pattern.
2. Examined request content and the user-agent for evidence of automated exploitation.
3. Correlated proxy and HTTP transaction records to establish that the request reached the application.
4. Reviewed endpoint inventory and found that the affected web server was not available for direct containment through the console.

## Verdict and response

The alert was classified as a true positive and escalated to Tier 2 in the simulation. A successful HTTP response was not treated as proof of database compromise. Direct endpoint containment was not performed because the server was unavailable in the inventory.

## Recommendations

- Review related web server, proxy and database logs to determine scope and impact.
- Assess the affected application for SQL injection vulnerabilities; implement parameterised queries.
- Monitor or block malicious sources as appropriate and tune web application firewall detections.
- Apply least privilege to database accounts.

## Evidence boundaries

Adapted from the original SOC127 report, pages 2–5 and 8–9. The report's appendix describes supporting screenshots of the alert, proxy records, HTTP data, endpoint inventory and simulated closure. Raw evidence and assessment answers are not included here.
