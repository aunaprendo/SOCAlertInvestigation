# SOCAlertInvestigation-

SOC Alert &amp; Endpoint Security Investigation
Keep it to about one screen:

Project title and a one-line description, such as "Investigation of a simulated SOC alert for suspicious PowerShell execution on a Windows endpoint"

A short scenario summary: what fired, what you found, your verdict

Tools and skills used, like...
Sysmon, Splunk or ELK, PowerShell, and MITRE ATT&CK, TryHackMe or CyberDefenders, Windows Event Viewer

One or two key screenshots
A link to the full report PDF
A short guide to the repo's folders (UPDATE BELOW)

<!-- prettier-ignore-start -->

socAlertInvestigation/
├── README.md ← summary + links
├── report/
│ └── incidentReport-IR-2026-001.pdf
├── tracker/
│ └── IRTracker-IR-2026-001.xlsx
├── screenshots/
    ├── README.md                          ← index: one line per image explaining what it proves
    ├── 01-detection/
    │   ├── 01-wazuh-alert-overview.png
    │   └── 02-wazuh-alert-detail.png
    ├── 02-analysis/
    │   ├── 03-authlog-failed-ssh.png
    │   ├── 04-auditd-command-execution.png
    │   ├── 05-wireshark-attacker-traffic.png
    │   └── 06-mitre-attack-mapping.png
    ├── 03-containment/
    │   ├── 07-ufw-block-attacker-ip.png
    │   └── 08-verify-connection-refused.png
    ├── 04-attacker-view/
    │   ├── 09-kali-nmap-scan.png
    │   └── 10-kali-ssh-bruteforce.png
    └── lab-setup/
        ├── utm-vm-list.png
        └── wazuh-agents-active.png
├── queries/ ← the searches or commands you ran
├── iocs/
│ └── iocs.csv ← hashes, IPs, domains, file paths
└── lab-setup/
    ├── environment.md          ← overview: VM table, network diagram, software versions
    ├── network-diagram.png
    ├── build-notes.md          ← how each VM was built, step by step
    ├── troubleshooting.md      ← problems you hit and how you fixed them
    ├── snapshots.md            ← snapshot names and what state each one captures
    └── configs/
        ├── siem-netplan.yaml
        ├── target-netplan.yaml
        ├── kali-static-ip.md       ← the nmcli commands
        ├── wazuh-agent-ossec.conf  ← the <client> section only
        ├── audit.rules             ← auditd rules
        └── sshd_config-changes.md  ← what you deliberately weakened

<!-- prettier-ignore-end -->

A note that the lab environment is simulated and the data is sanitized
See [lab-setup/environment.md](lab-setup/environment.md) for the full lab setup.
