# Build Notes — SOC Home Lab

> **Purpose:** A step-by-step record of how I built this lab, what broke, and how I fixed it.
> Anyone (including future me) should be able to rebuild the lab from this file alone.

---

## Lab Overview

| Item       | Detail                                                                                                            |
| ---------- | ----------------------------------------------------------------------------------------------------------------- |
| Host       | MacBook (Apple M5 Pro), macOS \_\_\_                                                                              |
| Hypervisor | UTM v\_\_\_                                                                                                       |
| Goal       | Simulate attacks from Kali against an Ubuntu endpoint and detect them in Wazuh, the way a SOC / MDR analyst would |
| Started    | 2026-12-\_\_                                                                                                      |
| Status     | 🟡 In progress                                                                                                    |

### VMs

| VM name              | OS                    | Role                          | Network                 | IP              |
| -------------------- | --------------------- | ----------------------------- | ----------------------- | --------------- |
| KaliLinuxLab         | Kali (ARM64)          | Attacker                      | Host-only               | 192.168.**_._** |
| Ubuntu target        | Ubuntu Desktop \_\_\_ | Victim endpoint (Wazuh agent) | Host-only               | 192.168.**_._** |
| UbuntuLinuxWazuhSiem | Ubuntu Server \_\_\_  | SIEM / Wazuh manager          | Host-only + temp shared | 192.168.**_._** |

### Network diagram (simple text version)

```
        [ Mac host ]  -- SSH -->  Wazuh SIEM
             |
     ---- host-only network (isolated) ----
       |               |               |
     Kali  --attack-->  Ubuntu  --logs-->  Wazuh
```

---

## Build Log

<!--
How to write each entry:
- One entry per meaningful step (a VM built, a service installed, a config changed).
- Record the EXACT commands you ran, and anything you had to change.
- Always include "Verify" — how you proved it worked.
- Problems are the most valuable part. Never delete them.
- Link to a snapshot name in snapshots.md when you take one.
-->

### Step 01 — Install Wazuh manager on Ubuntu Server

**Date:** 2026-12-\_\_
**Why:** The SIEM is the center of the lab — every endpoint sends logs here, and this is where I'll investigate alerts.

**Commands:**

```bash
sudo apt update && sudo apt upgrade -y
curl -sO https://packages.wazuh.com/4.x/wazuh-install.sh
sudo bash ./wazuh-install.sh -a
```

**Config changes:**

- Temporarily enabled shared network so the VM could download packages
- Saved admin credentials to my password manager (NOT in this file)

**Verify:**

- `sudo systemctl status wazuh-manager` → active (running)
- Dashboard loads at `https://<SIEM-IP>` from the Mac

**Problems & fixes:**

- ❌ Install failed: not enough RAM → ✅ raised VM memory to \_\_ GB in UTM, reran installer

**Snapshot:** `wazuh-fresh-install` (see snapshots.md)

---

### Step 02 — Install Wazuh agent on Ubuntu target

**Date:**
**Why:**

**Commands:**

```bash

```

## **Config changes:**

**Verify:**

- Agent shows as **Active** in Wazuh dashboard → Agents

## **Problems & fixes:**

**Snapshot:**

---

### Step 03 — Isolate the lab network

**Date:**
**Why:** Remove the temporary shared network so attack traffic can't leave the lab.

## **Commands / settings:**

**Verify:**

- From Kali: `ping <target-IP>` ✅ works
- From target: `ping 8.8.8.8` ❌ should fail

## **Problems & fixes:**

**Snapshot:**

---

## Detection Tests

<!--
This section is the CrowdStrike-relevant part: proof that you can
generate activity AND see / explain it as a defender.
-->

| #   | Attack (from Kali)         | Command                                    | Expected alert         | Did Wazuh catch it? | Rule ID / level | Notes |
| --- | -------------------------- | ------------------------------------------ | ---------------------- | ------------------- | --------------- | ----- |
| 1   | Port scan                  | `nmap -sS <target>`                        | Network scan detected  | ☐ Yes ☐ No          |                 |       |
| 2   | SSH brute force            | `hydra -l user -P list.txt ssh://<target>` | Multiple failed logins | ☐ Yes ☐ No          |                 |       |
| 3   | New user created on target | `sudo useradd testuser`                    | User account added     | ☐ Yes ☐ No          |                 |       |

**If something was NOT detected:** what I changed (rule, log source, agent config) and the re-test result.

---

## Lessons Learned

-
-

## Next Steps

- [ ]
- [ ]

## MITRE ATT&CK Mapping (optional, but great for interviews)

| Test            | Tactic            | Technique                         |
| --------------- | ----------------- | --------------------------------- |
| Port scan       | Discovery         | T1046 – Network Service Discovery |
| SSH brute force | Credential Access | T1110 – Brute Force               |
| New local user  | Persistence       | T1136.001 – Create Local Account  |
