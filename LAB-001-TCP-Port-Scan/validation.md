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

---

## Post-Reboot Validation

**Date:** December 12, 2026  
**Status:** PASS

### Test Objective

Verify that the detection pipeline remains operational
after a system reboot.

### Validation Results

| Component | Result |
|---|---|
| Firewall rule persistence | PASS |
| Wazuh Manager recovery | PASS |
| Wazuh Indexer recovery | PASS |
| Wazuh Dashboard recovery | PASS |
| Filebeat recovery | PASS |
| Log collection | PASS |
| Event correlation | PASS |
| Alert generation | PASS |

### Detection Results

- **Source IP:** `10.10.10.20`
- **Destination IP:** `10.10.10.10`
- **Rule ID:** `100101`
- **Alert level:** `8`
- **Correlation frequency:** `5`
- **New correlation alerts:** `4`
- **MITRE ATT&CK:** T1046 — Network Service Discovery
- **Log source:** `journald`
- **Decoder:** `kernel`

### Evidence

[Post-reboot validation](evidence/lab-001-post-reboot-validation-reviewed.png)

### Conclusion

The detection pipeline remained operational after
a system reboot, confirming firewall rule persistence,
log collection, event correlation, and alert generation.

The repeated TCP SYN scan successfully triggered
four new correlation alerts without requiring
manual restoration of the detection rule.

### Remaining Limitations

- Logging is limited to IPv4 TCP SYN packets
  processed by the INPUT chain.
- Rate limiting may reduce visibility during
  high-volume scans.
- False-positive rates have not been evaluated
  under normal production traffic.
- IPv6 and Docker-forwarded traffic detection
  require additional validation.
  
