The one thing it adds is order. A reviewer should be able to open the folder, scroll through the files in sequence, and follow the whole investigation from the first alert to the final check without opening the report. For a Falcon Complete role that matters, because the work there is triaging a detection, following the evidence, containing the threat and writing it up so a customer can follow it. A well-ordered screenshots folder shows you already work that way.

How to organize it

Number the files and group them by incident-response phase, so they sort in the order things happened:

screenshots/
├── README.md ← index: one line per image explaining what it proves
├── 01-detection/
│ ├── 01-wazuh-alert-overview.png
│ └── 02-wazuh-alert-detail.png
├── 02-analysis/
│ ├── 03-authlog-failed-ssh.png
│ ├── 04-auditd-command-execution.png
│ ├── 05-wireshark-attacker-traffic.png
│ └── 06-mitre-attack-mapping.png
├── 03-containment/
│ ├── 07-ufw-block-attacker-ip.png
│ └── 08-verify-connection-refused.png
├── 04-attacker-view/
│ ├── 09-kali-nmap-scan.png
│ └── 10-kali-ssh-bruteforce.png
└── lab-setup/
├── utm-vm-list.png
└── wazuh-agents-active.png

Name each file NN-source-what-it-shows.png. Keep the numbers running across the subfolders, so the report can say "see Figure 4" and the reader can find it.

What to capture (one shot per step of the investigation)
Phase Screenshot What it proves
Detection Wazuh alert list showing the alert firing You saw it, with a timestamp
Detection Alert detail with rule ID, level, agent, source IP and MITRE tag You know what triggered it and how serious it is
Analysis auth.log or Wazuh search showing repeated failed SSH logins You checked the raw logs, not just the alert
Analysis auditd entry showing the command or process after login You followed what the attacker did
Analysis Wireshark filtered on the attacker IP Network evidence supports what the host logs show
Analysis Wazuh MITRE ATT&CK view You can map the activity to ATT&CK, which CrowdStrike uses throughout
Containment The block action (ufw rule or Wazuh active response) You took action
Containment Proof it worked (connection refused, or no new alerts) You checked the fix instead of assuming
Attacker view The nmap or brute-force run from Kali Shows both sides: you ran the attack and you detected it

The attacker-view shots are optional, but they help a lot in a portfolio, because they show your detection matches what actually happened.

Template for screenshots/README.md
markdown

# Screenshot Index — IR-2026-001

All times are UTC. Screenshots are in the order of the investigation.

| #   | File                                        | Phase     | What it shows                                                     | Referenced in       |
| --- | ------------------------------------------- | --------- | ----------------------------------------------------------------- | ------------------- |
| 01  | 01-detection/01-wazuh-alert-overview.png    | Detection | Wazuh rule 5712 (SSH brute force) fired on ubuntu-target at 14:32 | Report §2, README   |
| 02  | 01-detection/02-wazuh-alert-detail.png      | Detection | Alert detail: source IP 192.168.64.10, level 10, MITRE T1110      | Report §2           |
| 03  | 02-analysis/03-authlog-failed-ssh.png       | Analysis  | 47 failed logins for user "admin" in 90 seconds                   | Report §3           |
| 04  | 02-analysis/04-auditd-command-execution.png | Analysis  | After login, attacker ran `whoami` and `cat /etc/passwd`          | Report §3, iocs.csv |
| ... |                                             |           |                                                                   |                     |

The "Referenced in" column keeps you organized. If a screenshot isn't linked from anything, either use it somewhere or delete it.

Capture habits worth building now
Keep timestamps visible. A screenshot with no time on it is weak evidence.
Crop to the relevant part and mark it. One red box around the key field is enough. On your Mac, Cmd+Shift+4 grabs a region, and Preview can add the box.
Show results, not commands. Save the search or command itself as text in queries/, and screenshot only what it returned. Text can be copied and searched; a picture of text can't.
Check what's in the frame. Look for your Mac username, real email or other browser tabs before you publish anything.

The lab-setup/ subfolder is only for setup images such as your VM list or Wazuh agents showing as active. Link to them from environment.md, so the setup evidence stays apart from the incident evidence.
