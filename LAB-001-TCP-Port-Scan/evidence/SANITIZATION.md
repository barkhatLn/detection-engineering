# Evidence preparation

The JSONL export contains four original Wazuh correlation alerts with virtual-machine MAC addresses replaced consistently by synthetic locally administered addresses. Private IP addresses, timestamps, ports and rule metadata are unchanged. The XML export excludes the unrelated default example rule 100001; lab rules 100100 and 100101 are unchanged. Firewall snapshots are unchanged. These snapshots do not establish persistence after reboot. The SYN logging rule covers IPv4 INPUT traffic only and is rate-limited.
