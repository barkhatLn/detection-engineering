# Detection validation

| Test | Result |
|---|---|
| Kernel SYN logging | Passed |
| Kernel decoder extracts IP addresses and ports | Passed |
| Base rule 100100 in logtest | Passed |
| Base rule 100100 in Discover | Passed |
| Correlation rule 100101 in logtest with differing ports | Passed |
| Repeated same-port sample in logtest | No correlation alert observed in supplied sample |
| Live correlation rule 100101 | Passed; four alerts in selected scan window |
| MITRE T1046 mapping | Confirmed in expanded alert |
| Reboot persistence of new logging rule | Not tested in available evidence |
| Normal traffic false-positive rate | Not measured |
| Full Docker-forwarded traffic visibility | Not established |

## Limitations and next tests
SYN traffic is not inherently malicious. Rate limiting can suppress telemetry during bursts. INPUT logging does not guarantee visibility of Docker-forwarded traffic. The same-port sample is a limited negative test, not proof of all correlation semantics. Test normal traffic, repeated same-port connections, threshold boundaries and reboot persistence before considering wider deployment.
