# Screenshot Index — IR-2026-001

All times are UTC. Screenshots are in the order of the investigation.

| #   | File                                        | Phase     | What it shows                                                     | Referenced in       |
| --- | ------------------------------------------- | --------- | ----------------------------------------------------------------- | ------------------- |
| 01  | 01-detection/01-wazuh-alert-overview.png    | Detection | Wazuh rule 5712 (SSH brute force) fired on ubuntu-target at 14:32 | Report §2, README   |
| 02  | 01-detection/02-wazuh-alert-detail.png      | Detection | Alert detail: source IP 192.168.64.10, level 10, MITRE T1110      | Report §2           |
| 03  | 02-analysis/03-authlog-failed-ssh.png       | Analysis  | 47 failed logins for user "admin" in 90 seconds                   | Report §3           |
| 04  | 02-analysis/04-auditd-command-execution.png | Analysis  | After login, attacker ran `whoami` and `cat /etc/passwd`          | Report §3, iocs.csv |
| ... |                                             |           |                                                                   |                     |
