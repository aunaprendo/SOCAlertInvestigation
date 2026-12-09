# Lab Environment

> This file records the exact setup used for this project, so anyone reading it
> can see what was tested, on what, and how it was isolated.
> Replace everything in `<angle brackets>` with your real values.

**Last verified:** <YYYY-MM-DD>

---

## 1. Virtual Machines

| Name            | Role                               | OS & exact version          | Arch  | vCPU / RAM / Disk      | IP address     | Network mode |
| --------------- | ---------------------------------- | --------------------------- | ----- | ---------------------- | -------------- | ------------ |
| `kali-attacker` | Attacker                           | Kali Linux <2026.x>         | ARM64 | <2> / <4 GB> / <40 GB> | <192.168.x.10> | Host-only    |
| `ubuntu-target` | Target / victim (Wazuh agent)      | Ubuntu Server <24.04.x LTS> | ARM64 | <2> / <2 GB> / <25 GB> | <192.168.x.20> | Host-only    |
| `wazuh-siem`    | SIEM (manager, indexer, dashboard) | Ubuntu Server <24.04.x LTS> | ARM64 | <4> / <8 GB> / <50 GB> | <192.168.x.30> | Host-only    |

**How to get these values (run inside each VM):**

```bash
cat /etc/os-release     # OS name and exact version
uname -m                # architecture (aarch64 = ARM64)
nproc                   # vCPU count
free -h                 # RAM
df -h /                 # disk size
ip -brief addr          # IP address
```

---

## 2. Host

| Item           | Value                                      |
| -------------- | ------------------------------------------ |
| Machine        | <MacBook Pro, Apple M5 Pro>                |
| macOS version  | <macOS 26.x> (Apple menu → About This Mac) |
| Host RAM       | <xx GB>                                    |
| Virtualization | UTM <x.x.x> (UTM → About UTM)              |
| Backend        | <Apple Virtualization / QEMU>              |

---

## 3. Software Versions

| Software            | Where it runs   | Version       | How I checked                       |
| ------------------- | --------------- | ------------- | ----------------------------------- |
| Wazuh manager       | `wazuh-siem`    | 4.14.<x>      | `/var/ossec/bin/wazuh-control info` |
| Wazuh agent         | `ubuntu-target` | 4.14.<x>      | `/var/ossec/bin/wazuh-control info` |
| OpenSSH server      | `ubuntu-target` | <OpenSSH_9.x> | `ssh -V`                            |
| auditd              | `ubuntu-target` | <3.x>         | `sudo auditctl -v`                  |
| Nmap                | `kali-attacker` | <7.9x>        | `nmap --version`                    |
| <add tools you use> |                 |               |                                     |

> Tip: agent and manager versions should match. Note it here if they don't.

---

## 4. Network Diagram

```
                 [ macOS host ]
                       |
          UTM host-only network <192.168.x.0/24>
          (no route to internet or home LAN)
        ______________|______________
       |              |              |
 kali-attacker   ubuntu-target    wazuh-siem
  <.10>            <.20>  --logs-->  <.30>
                 (Wazuh agent)    (dashboard on :443)
```

---

## 5. Isolation & Safety

- **Network:** All VMs are on a UTM **host-only** network. They can reach each
  other and the host, but not the internet or my home network.
- **SIEM internet access:** `wazuh-siem` had temporary internet access only
  to install packages. Removed on <YYYY-MM-DD> by switching its adapter to host-only.
- **Scope:** All attacks and scans targeted only VMs I own in this lab.
  Nothing outside `<192.168.x.0/24>` was scanned or attacked.
- **Credentials:** Lab-only passwords, not reused anywhere else. None are
  stored in this repo.
- **Snapshots:** Clean snapshot of each VM taken before testing so it can be
  reset: <snapshot names / dates>.

### How I verified isolation

```bash
# From each VM; these should FAIL:
ping -c 2 8.8.8.8
curl -m 5 https://example.com

# These should SUCCEED (VM-to-VM):
ping -c 2 <192.168.x.20>
```

Result: <e.g. "All VMs: no internet, VM-to-VM traffic OK (tested YYYY-MM-DD)">

---

## 6. Data Sanitization

Before publishing screenshots, logs or alert exports, I:

- [ ] Replaced real hostnames / usernames with lab names
- [ ] Confirmed no home-network IPs, MAC addresses, or public IPs appear
- [ ] Removed or blurred passwords, API keys, tokens and Wazuh agent keys
- [ ] Checked screenshots for browser tabs, notifications or personal info
- [ ] Stripped file metadata from images (`exiftool -all= file.png`)

---

## 7. Known Limitations

- <e.g. ARM64 VMs: some x86-only tools/malware samples can't run>
- <e.g. Single target host; not representative of an enterprise network>
- <e.g. Default Wazuh rules plus N custom rules (see /rules)>

---

## 8. Change Log

| Date         | Change                                |
| ------------ | ------------------------------------- |
| <YYYY-MM-DD> | Initial lab build                     |
| <YYYY-MM-DD> | <e.g. Upgraded Wazuh 4.14.0 → 4.14.1> |
