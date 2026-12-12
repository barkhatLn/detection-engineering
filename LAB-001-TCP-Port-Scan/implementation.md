# Implementation and troubleshooting

## Telemetry
The first scan found TCP 8081 and 8443 open and ten filtered ports. The firewall DROP counters increased, but no matching kernel logs were initially found. DROP does not itself produce a log entry.

An INPUT logging rule was inserted for incoming TCP SYN packets on `enp0s8`, with prefix `LAB-SYN:` and a rate limit of 10/second, burst 20. This rule logs rather than accepts or drops traffic. Kernel journal entries subsequently showed source IP, destination IP, protocol and destination port.

Wazuh was already configured to collect journald. The built-in kernel decoder extracted the network fields; the initial event matched grouping rule 4100 at level 0, so no alert was generated.

## Custom rules
| ID | Purpose | Level |
|---|---|---|
| 100100 | Match rule 4100 and LAB-SYN prefix | 3 |
| 100101 | Correlate repeated base events from the same source and destination with differing destination ports | 8 |

The correlation rule used frequency 5 and timeframe 10 seconds, with MITRE T1046. A startup warning indicated that rule 100100 was not found by `if_matched_sid`. Moving the correlation rule after its referenced base rule resolved the warning.

## Verification workflow
- Inspect the kernel journal for LAB-SYN entries.
- Use `/var/ossec/bin/wazuh-logtest` to check decoding and rule matches.
- Validate configuration and restart Wazuh Manager before live testing.
- Search indexed alerts in Discover; manager-local events use agent ID 000, not endpoint agent 001.

## Exact configuration
The final XML and firewall rule export should be copied directly from Ubuntu into this repository. The final complete configuration was not captured in the available evidence; this document records observed behavior rather than presenting a reconstructed file as the deployed configuration.
