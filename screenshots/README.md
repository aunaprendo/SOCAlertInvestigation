# Screenshots — IR-2026-001

Supporting screenshots for the incident report. The report uses 11 of them as figures (marked in the **Report** column). The rest are extra evidence.

- All Wazuh and target-log times are UTC, on 2026-12-11.
- The tshark screenshots show the Kali VM's raw clock, which was about 8h40m off. The report gives corrected times.
- Cracked passwords are redacted.

## 01-detection: what Wazuh saw

| File                                       | What it shows                                                                                                           | Report    |
| ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------- | --------- |
| `01-01-wazuh-alert-overview.png`           | Dashboard for the attack window: 137 events and **0 alerts at level 12 or above**                                       | Figure 9  |
| `01-02-wazuh-alert-events.png`             | All 137 events in order: 3 failed logins, then a successful one at 11:35:03                                             | Figure 1  |
| `01-03-wazuh-Q1.png`                       | Q1: 15 authentication failures, all level 5                                                                             |           |
| `01-04-wazuh-Q2.png`                       | Q2: 16 authentication successes, all level 3                                                                            | Figure 2  |
| `01-05-wazuh-Q3.png`                       | Q3: sudo use. Root shell at 11:39:42 logged as rule 5403, level 4                                                       | Figure 4  |
| `01-06-wazuh-Q4.png`                       | Q4: 14 events from 192.168.128.2. Nothing beyond Q1 and Q2                                                              |           |
| `01-07-wazuh-Q5.png`                       | Q5: 69 events, all level 3. No alerts for commands run after login                                                      |           |
| `01-08-wazuh-Q6.png`                       | Q6: no file-integrity (syscheck) events during the attack window                                                        | Figure 10 |
| `01-09-wazuh-5503-brute-force-failure.png` | Detail of a failed login: rule 5503, level 5, MITRE T1110.001                                                           |           |
| `01-10-wazuh-5715-brute-force-worked.png`  | Detail of the successful login: rule 5715, level 3, in the same second as the failures                                  |           |
| `01-11-wazuh-Q17.png`                      | Q17: 20 rootcheck alerts (rule 510, level 7) at 12:48:36–38, the agent's startup scan after the reboot. False positives |           |

## 02-analysis: target logs and packet capture

| File                                  | What it shows                                                                                          | Report   |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------ | -------- |
| `02-01-tshark-packet-list.png`        | First 30 packets: port scan, SSH banner read, then the brute-force connection                          |          |
| `02-02-tshark-tcp-conversations.png`  | All TCP conversations, including the long SSH session and the port 4444 connections                    | Figure 8 |
| `02-03-user-info.png`                 | labuser is a normal account (uid 1001); root is uid 0                                                  |          |
| `02-04-logs-Q7.png`                   | Q7: auditd login and sudo sessions for labuser (session 34)                                            | Figure 5 |
| `02-05-logs-Q8.png`                   | Q8: journald shows labuser rebooted the host with sudo at 12:44:55                                     |          |
| `02-06-logs-Q9.png`                   | Q9: auditd list of every program labuser ran, 11:36–12:29                                              |          |
| `02-07-logs-Q9.png`                   | Q9 continued: cron file `/etc/cron.d/persist` created, and reverse shells to 192.168.128.2:4444        | Figure 6 |
| `02-08-tshark.png`                    | Scan packets with timestamps, and outbound connections to port 4444                                    | Figure 7 |
| `02-09-logs-brute-force-attempts.png` | journald: 3 failed passwords and 1 accepted for labuser from 192.168.128.2                             |          |
| `02-10-logs-labuser-commands.png`     | auditd commands in session 34: recon, `find` to a root shell, copies of passwd and shadow, `scp` out   | Figure 3 |
| `02-11-Q18.png`                       | Q18: `dpkg -V coreutils rust-coreutils` returns nothing, so the files rootcheck flagged are unmodified |          |

## 03-attacker-view: lab ground truth

| File                             | What it shows                                                        | Location                                       |
| -------------------------------- | -------------------------------------------------------------------- | ---------------------------------------------- |
| `03-01-hydra-cracked.png`        | Hydra finds labuser's password                                       | attack-plan.md - Figure 1                      |
| `03-02-privilege-escalation.png` | `sudo -l` allows `find`, and `find -exec /bin/sh` gives a root shell | attack-plan.md - Figure 2                      |
| `03-03-john-hash-cracked.png`    | John the Ripper cracks labuser's hash from the stolen shadow file    | Report - Figure 11 & attack-plan.md - Figure 3 |

## lab-setup

| File                      | What it shows                                                              | Location                  |
| ------------------------- | -------------------------------------------------------------------------- | ------------------------- |
| `network-diagram.svg`     | Lab network: Kali .2, target .4, Wazuh .6 on an isolated host-only network | environment.md - Figure 3 |
| `utm-vm-list.png`         | The three UTM virtual machines                                             | environment.md - Figure 1 |
| `wazuh-agents-active.png` | Wazuh agent on ubuntu-target is active                                     | environment.md - Figure 2 |
