# SOC Alert & Endpoint Security Investigation — IR-2026-001

**SSH brute force → root shell → cron backdoor, investigated end to end in a home SOC lab.**

I attacked a Linux server in an isolated lab, then switched roles and investigated it as a SOC analyst: triaged the first Wazuh alert, scoped the intrusion using endpoint telemetry (auditd, journald) and a packet capture, mapped it to MITRE ATT&CK, and wrote a formal incident report with IOCs, response actions and detection improvements.

|                   |                                                                                                                                                                                    |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Incident**      | Password guessing over SSH led to root access, stolen password hashes and a reverse shell that survived reboot                                                                     |
| **Time to root**  | 4 min 39 s after the first failed login                                                                                                                                            |
| **Highest alert** | Attack-related alerts never rose above level 5, and zero alerts reached level 12+. The only level 7 alerts were rootcheck false positives.                                         |
| **Outcome**       | Full attack chain rebuilt from host and network evidence; 6 detection gaps identified with fixes                                                                                   |
| **Deliverables**  | [Incident report (PDF)](investigation/report-IR-2026-001.pdf) · [Investigation tracker](investigation/tracker-IR-2026-001.xlsx) · [Packet capture](investigation/IR-2026-001.pcap) |

---

## Key Finding

The SIEM saw the break-in but not what came after it. Wazuh flagged the failed logins at low severity, then went almost quiet while the attacker escalated to root, stole `/etc/shadow` and planted a backdoor.

![Wazuh dashboard for the attack window: 137 alerts, 0 at level 12 or above](screenshots/01-detection/01-01-wazuh-alert-overview.png)

_Wazuh dashboard for the attack window: 137 alerts, none at level 12 or above._

Endpoint telemetry filled the gap. auditd recorded every command in the attacker's session, from discovery to privilege escalation to credential theft:

![auditd session 34: discovery, sudo find shell escape to root, /etc/shadow copied and sent off-host by scp](screenshots/02-analysis/02-10-logs-labuser-commands.png)

_auditd, session 34: `whoami` → `sudo find … -exec /bin/sh` (root) → `cp /etc/shadow` → `scp` to the attacker host._

---

## Skills Demonstrated

- **Alert triage:** started from a single level 5 alert, identified why it was worth escalating, and ruled out 20 level 7 false positives
- **Endpoint investigation:** process execution and session tracking with `ausearch` / `aureport`, plus `journalctl`
- **Network analysis:** scan, exfiltration and reverse shell traffic with `tshark`; corrected clock drift across sources
- **Threat hunting:** 19 documented queries across Wazuh, auditd, journald and tshark ([report Appendix A](investigation/report-IR-2026-001.pdf))
- **MITRE ATT&CK mapping:** 14 techniques across 10 tactics, each tied to evidence
- **IOC extraction:** network and host indicators with SHA256 hashes
- **Incident response:** containment, eradication and recovery plan, with the reasoning for the order
- **Detection engineering:** compared what happened (attacker ground truth) against what was detected, and proposed rule and monitoring fixes
- **Reporting:** executive summary for leadership, technical detail for analysts

---

## Lab Environment

Three ARM64 VMs in UTM on an isolated host-only network (`192.168.128.0/24`, no internet).

| Host            | Role     | IP            | Key software                                        |
| --------------- | -------- | ------------- | --------------------------------------------------- |
| `KaliLinuxLab`  | Attacker | 192.168.128.2 | Nmap, Hydra, John the Ripper, Netcat, Wireshark     |
| `triceratarget` | Target   | 192.168.128.4 | Ubuntu Server 26.04.1, OpenSSH, auditd, Wazuh agent |
| `wazuh-siem`    | SIEM     | 192.168.128.6 | Wazuh 4.14.11 (manager, indexer, dashboard)         |

![Lab network diagram](screenshots/lab-setup/network-diagram.svg)

Full build details, versions, isolation checks and known limitations: [docs/environment.md](docs/environment.md)

---

## Attack Chain

| Stage                | What happened                                                      | ATT&CK                  | Seen by Wazuh?                                    |
| -------------------- | ------------------------------------------------------------------ | ----------------------- | ------------------------------------------------- |
| Recon                | Nmap scan and SSH banner grab                                      | T1046                   | No (pcap only)                                    |
| Credential access    | Hydra password guessing against `labuser`                          | T1110.001               | Yes, level 5                                      |
| Initial access       | SSH login with the guessed password                                | T1078.003               | Yes, level 3                                      |
| Discovery            | `whoami`, `id`, `uname -a`, `sudo -l`                              | T1033, T1082, T1069.001 | No (auditd only)                                  |
| Privilege escalation | `sudo find … -exec /bin/sh` shell escape                           | T1548.003               | Yes, level 4                                      |
| Credential theft     | Copied `/etc/passwd` + `/etc/shadow`, sent out by `scp`            | T1003.008, T1048        | No (auditd + pcap)                                |
| Persistence          | `/etc/cron.d/persist` root reverse shell to port 4444 every minute | T1053.003, T1571        | Partly: sudo edit at level 3; file missed by FIM. |
| Reboot test          | Backdoor reconnected after reboot                                  | T1529                   | No (journald only)                                |

Full mapping, timeline and IOCs are in the [incident report](investigation/report-IR-2026-001.pdf).

---

## Detection Gaps & Fixes

| #   | Gap                                                            | Proposed fix                                                           |
| --- | -------------------------------------------------------------- | ---------------------------------------------------------------------- |
| G1  | Brute force too small to trigger correlation rules             | Alert on any successful login after failures from the same IP          |
| G2  | Root shell via sudo rated level 4                              | Custom rule: sudo with `-exec` / `/bin/sh` → level 12+                 |
| G3  | auditd recorded every command, but Wazuh did not alert on them | Wazuh rules on high-risk commands (`/dev/tcp/`, `cp /etc/shadow`)      |
| G4  | Cron backdoor missed by file integrity monitoring              | Real-time FIM on `/etc/cron.d`; auditd write watch                     |
| G5  | Reading `/etc/shadow` raised nothing                           | auditd read watch: `-w /etc/shadow -p r`                               |
| G6  | No real-time network detection                                 | IDS sensor (Suricata/Zeek); alert on outbound traffic to unusual ports |

---

## Repository Structure

```
├── configs/          Target and SIEM configs (auditd rules, Wazuh agent, netplan)
├── docs/
│   ├── attack-plan.md      Attacker ground truth, step by step
│   ├── environment.md      Lab build, versions, isolation, limitations
│   └── troubleshooting.md  Issues hit during the build and how I fixed them
├── investigation/
│   ├── report-IR-2026-001.pdf / .docx   Incident report
│   ├── tracker-IR-2026-001.xlsx         Evidence, timeline and query tracker
│   └── IR-2026-001.pcap                 Packet capture
└── screenshots/      Detection, analysis, attacker view and lab setup (see screenshots/README.md)
```

**Suggested reading order:** this README → [incident report](investigation/report-IR-2026-001.pdf) → [attack plan](docs/attack-plan.md) to compare what happened against what was detected.

---

## Lessons Learned

- **A SIEM alone is not enough.** Most of the attack was visible only in endpoint telemetry and network traffic. Collecting auditd data is not the same as alerting on it.
- **Severity should reflect impact.** A user getting a root shell should never be a level 4 event.
- **Time sync matters.** Without NTP, I had to measure and correct clock drift by hand before events lined up.

**Next steps:** write and test the custom Wazuh rules above, re-run the same attack to measure the improvement, and add a Windows endpoint to the lab.

---

## Disclaimer

All activity took place in an isolated lab on systems I own. The target was deliberately misconfigured for this exercise. No credentials in this repo are real or reused elsewhere.

**Author:** Georgia Metz · [LICENSE](LICENSE)
