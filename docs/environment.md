# Lab Environment

**Last verified:** 2026-12-13T04:54:36Z

All dates and times are UTC, ISO 8601 (YYYY-MM-DD, or YYYY-MM-DDTHH:MM:SSZ).

---

## 1. Virtual Machines

| UTM Name               | Server Name     | Wazuh Agent Name | Role                               | OS & exact version        | Arch  | vCPU / RAM / Disk | IP address    | Network mode |
| ---------------------- | --------------- | ---------------- | ---------------------------------- | ------------------------- | ----- | ----------------- | ------------- | ------------ |
| `KaliLinuxLab`         | `KaliLinuxLab`  | —                | Attacker                           | Kali GNU/Linux 2026.4     | ARM64 | 4 / 8 GB / 64 GB  | 192.168.128.2 | Host-only    |
| `UbuntuLinuxTarget`    | `triceratarget` | `ubuntu-target`  | Target / victim                    | Ubuntu Server 26.04.1 LTS | ARM64 | 2 / 2 GB / 25 GB  | 192.168.128.4 | Host-only    |
| `UbuntuLinuxWazuhSiem` | `wazuh-siem`    | — (manager)      | SIEM (manager, indexer, dashboard) | Ubuntu Server 24.04.5 LTS | ARM64 | 4 / 8 GB / 50 GB  | 192.168.128.6 | Host-only    |

![UTM VM inventory](../screenshots/lab-setup/utm-vm-list.png)

_Figure 1: The three lab VMs running in UTM on Apple Silicon (ARM64)._

---

## 2. Host

| Item           | Value                                             |
| -------------- | ------------------------------------------------- |
| Machine        | MacBook Pro, Apple M5 Pro                         |
| macOS version  | macOS 27.2.1                                      |
| Host RAM       | 24 GB                                             |
| Virtualization | UTM 5.0.9 (132)                                   |
| Backend        | QEMU (bundled with UTM), machine type `virt-10.0` |

---

## 3. Software Versions

| Software       | Where it runs   | Version                          | How I checked                            |
| -------------- | --------------- | -------------------------------- | ---------------------------------------- |
| Wazuh manager  | `wazuh-siem`    | 4.14.11                          | `sudo /var/ossec/bin/wazuh-control info` |
| Wazuh agent    | `triceratarget` | 4.14.11                          | `sudo /var/ossec/bin/wazuh-control info` |
| OpenSSH server | `KaliLinuxLab`  | 1:10.6p2-1                       | `dpkg-query -W openssh-server`           |
| OpenSSH server | `triceratarget` | 1:10.2p1-2ubuntu3.8              | `dpkg-query -W openssh-server`           |
| OpenSSH server | `wazuh-siem`    | 1:9.6p1-3ubuntu13.20             | `dpkg-query -W openssh-server`           |
| auditd         | `triceratarget` | 1:4.1.2-1ubuntu0.1               | `dpkg-query -W auditd`                   |
| Nmap           | `KaliLinuxLab`  | 7.991+dfsg-1kali1                | `dpkg-query -W nmap`                     |
| John           | `KaliLinuxLab`  | 1.9.0-Jumbo-1+git20261116-0kali1 | `dpkg-query -W john`                     |
| Wireshark      | `KaliLinuxLab`  | 4.6.10-1                         | `dpkg-query -W wireshark`                |
| Hydra          | `KaliLinuxLab`  | 9.7-2                            | `dpkg-query -W hydra`                    |
| Netcat         | `KaliLinuxLab`  | traditional 1.10-50.1+b1         | `dpkg-query -W 'netcat*'`                |

> **Note on Wireshark:** used only as a manual evidence-collection tool for the exercise, run on `KaliLinuxLab` (not installed on the target, to keep the target baseline clean). The capture is started by hand before the attack and stopped after. In a real SOC the equivalent is an always-on network sensor (e.g. a SPAN/TAP feeding an IDS); Wireshark is the lab stand-in here, mirroring how Wazuh is my always-on host monitoring.

![Wazuh agent active](../screenshots/lab-setup/wazuh-agents-active.png)
_Figure 2: Ubuntu target enrolled and reporting to the Wazuh manager._

---

## 4. Network Diagram

![Network diagram: three VMs on UTM host-only network 192.168.128.0/24 with no route to internet or home LAN. KaliLinuxLab (.2, attacker) sends attack traffic to triceratarget (.4, target, Wazuh agent), which sends logs over TCP 1514 to wazuh-siem (.6, Wazuh manager, indexer and dashboard on HTTPS 443).](../screenshots/lab-setup/network-diagram.svg)

_Figure 3: Lab network and traffic flows._

---

## 5. Isolation & Safety

- **Network:** All VMs are on a UTM **host-only** network. They can reach each
  other and the host, but not the internet or my home network.
- **Internet access:** All VMs had temporary internet access to install packages and enroll the agent, then were switched to host-only with static IPs before the baseline snapshot. Kali static IP set with NetworkManager (nmcli).
- **Scope:** All attacks and scans targeted only VMs I own in this lab.
  Nothing outside `192.168.128.0/24` was scanned or attacked.
- **Credentials:** Lab-only passwords, not reused anywhere else. None are
  stored in this repo.
- **Snapshots:** Clean snapshot of each VM taken before testing so it can be
  reset. All three VMs use the same snapshot: `2026-12-09-baseline` (taken 2026-12-09).

### How I verified isolation

```bash
# From each VM; these should FAIL:
ping -c 2 8.8.8.8
ping -c 2 <home-router-ip>
curl -m 5 https://example.com

# These should SUCCEED (VM-to-VM; from each VM, ping the other two):
ping -c 2 192.168.128.2
ping -c 2 192.168.128.4
ping -c 2 192.168.128.6
```

**Result:** All VMs: no internet, no home LAN access, VM-to-VM traffic OK (tested 2026-12-09).

**Note:** Home network addresses are redacted per the sanitization checklist in section 6.

---

## 6. Data Sanitization

Before publishing screenshots, logs or alert exports, I:
(Last checked: 2026-12-12)

- [x] Confirmed only lab hostnames / usernames appear (no personal Mac username, computer name or email)
- [x] Confirmed no home-network IPs, MAC addresses, or public IPs appear
- [x] Removed or blurred passwords, API keys, tokens and Wazuh agent keys
- [x] Checked screenshots for browser tabs, notifications or personal info
- [x] Stripped file metadata from images (`exiftool -all= file.png`)

---

## 7. Known Limitations

- **ARM64 VMs:** some x86-only tools and malware samples can't run.
- **Single target host:** not representative of an enterprise network's scale or variety.
- **Lab Wazuh install:** default admin credentials and the installer's `wazuh-install-files.tar` (which holds generated passwords) were kept for convenience. In production I would rotate all credentials and remove or secure that archive.
- **Self-signed certificate:** the dashboard uses Wazuh's self-signed TLS certificate, so browsers show a warning. In production I would use a certificate from a trusted certificate authority.
- **No Windows endpoint:** the target is Linux only. A Windows target VM is a planned next step, since most enterprise endpoints run Windows.
- **No segmentation:** all three VMs share one flat network, so the attacker can reach everything directly. In production, firewalls would separate network zones.
- **No time sync:** with internet removed, the VMs can't reach NTP servers (verified with `timedatectl`), so timestamps can drift. In production all hosts would sync to a trusted time source so events correlate correctly.
- **Single-node Wazuh with limited resources:** manager, indexer and dashboard all run on one 8 GB VM. In production I would split them and run redundant copies.
- **Detection bias:** I built both the attacks and the detections, so detections were tested against attacks I designed. Real attackers behave differently.
- **SCA (CIS benchmark):** checks don't run on the target, Wazuh 4.14.11 has no policy for Ubuntu 26.04.

---

## 8. Change Log

| Date       | Change                                                                                            |
| ---------- | ------------------------------------------------------------------------------------------------- |
| 2026-12-08 | Initial lab build: three VMs created in UTM (see section 1)                                       |
| 2026-12-08 | Installed Wazuh and enrolled the target agent (see section 3)                                     |
| 2026-12-09 | Removed internet access from the SIEM (see section 5)                                             |
| 2026-12-09 | Verified isolation (see section 5)                                                                |
| 2026-12-09 | Baseline snapshots taken (see section 5)                                                          |
| 2026-12-10 | Removed duplicate audit.log entry from agent ossec.conf                                           |
| 2026-12-11 | Snapshot taken right after exercise 001, before investigation, each titled 2026-12-11-post-attack |
| 2026-12-13 | Restored all VMs to 2026-12-09-baseline                                                           |
