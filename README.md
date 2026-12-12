# LAB-001 — TCP port scan detection

## Objective
Develop and validate a Wazuh correlation rule for possible vertical TCP port scanning using Linux firewall logs.

## Pipeline
Kali SYN traffic → Ubuntu iptables INPUT logging → journald → Wazuh kernel decoder → rule 100100 → correlation rule 100101 → indexed alert.

## Artifacts
- [Implementation and troubleshooting](implementation.md)
- [Validation and limitations](validation.md)
- [Evidence](evidence/)

## Outcome
Live detection confirmed on 12 December 2026. Rule 100101 generated level-8 alerts mapped to MITRE ATT&CK T1046. Persistence and broader false-positive testing remain pending.
