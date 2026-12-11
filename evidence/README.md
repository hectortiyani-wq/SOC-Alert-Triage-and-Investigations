# Supporting evidence

Selected screenshots from the original July 2026 simulated SOC investigations. This index documents all seven redacted screenshots included in this folder.

The images have been extracted from the original report PDFs, with source/destination addresses, hostnames and account labels masked where applicable. No assessment answer screens, raw exploit payload screenshots or scores are included. These are training artefacts, not production telemetry.

| Evidence file | Source report page | What it supports |
| --- | --- | --- |
| [SOC127-01-alert-overview.png](SOC127-01-alert-overview.png) | SOC127, p. 9 | Incident details and alert identification |
| [SOC127-02-proxy-event.png](SOC127-02-proxy-event.png) | SOC127, p. 10 | Proxy event metadata and destination port |
| [SOC127-03-http-response.png](SOC127-03-http-response.png) | SOC127, p. 11 | HTTP 200, response size and automated tool user-agent; not proof of compromise |
| [SOC274-01-firewall-event.png](SOC274-01-firewall-event.png) | SOC274, p. 9 | Firewall event metadata and HTTP method |
| [SOC274-02-containment.png](SOC274-02-containment.png) | SOC274, p. 12 | Simulated host containment and asset platform |
| [SOC287-01-firewall-event.png](SOC287-01-firewall-event.png) | SOC287, p. 10 | Firewall event metadata and destination port |
| [SOC287-02-containment.png](SOC287-02-containment.png) | SOC287, p. 11 | Simulated host containment and asset platform |

## Evidence limitations

- SOC127: HTTP 200 alone does not establish successful SQL injection.
- SOC274: The selected firewall screenshot displays 03:09 PM, whereas the original report states 03:09 AM UTC for the initial alert. The displayed timezone is not established by the screenshot; do not treat these times as reconciled. The selected screenshots do not independently verify callback contents or successful command execution.
- SOC287: Containment status and firewall event metadata do not establish successful disclosure of sensitive files.

Keep the repository private until permission to share training material and screenshots publicly has been confirmed.