# sshd_config Changes — Ubuntu Target VM

> **Purpose:** Record every SSH setting I deliberately weakened on the target, why I did it,
> what attack it allows me to practice, and what that attack looks like in Wazuh.
> **Scope:** Lab only. The target is on an isolated UTM host-only network with no route to the internet.
> **Do not reuse any of these settings on a real system.**

---

## 1. Environment

| Item                    | Value                                                       |
| ----------------------- | ----------------------------------------------------------- |
| Target VM               | `ubuntu-target` — Ubuntu Server `<version>`                 |
| Target IP               | `<192.168.x.x>` (static, see `configs/target-netplan.yaml`) |
| Attacker VM             | `kali` — `<192.168.x.x>`                                    |
| SIEM                    | `wazuh` — `<192.168.x.x>`, agent on target reports here     |
| OpenSSH version         | `<output of: ssh -V>`                                       |
| Config files touched    | `/etc/ssh/sshd_config`, `/etc/ssh/sshd_config.d/*.conf`     |
| Baseline backup         | `/etc/ssh/sshd_config.bak-<YYYY-MM-DD>`                     |
| Snapshot before changes | `target-02-clean-ssh` (see `snapshots.md`)                  |

---

## 2. Summary of changes

| Setting                  | Default                   | Lab value         | Why it's weakened                                                          | Attack it enables                                      | MITRE ATT&CK                                             |
| ------------------------ | ------------------------- | ----------------- | -------------------------------------------------------------------------- | ------------------------------------------------------ | -------------------------------------------------------- |
| `PasswordAuthentication` | `no` on many cloud images | `yes`             | Lets attackers guess passwords instead of needing a key                    | Password brute force / spraying with Hydra             | T1110.001 Password Guessing, T1110.003 Password Spraying |
| `PermitRootLogin`        | `prohibit-password`       | `yes`             | Root can log in directly with a password                                   | Direct root compromise, no privilege escalation needed | T1078.003 Valid Accounts: Local Accounts                 |
| `MaxAuthTries`           | `6`                       | `10`              | More guesses per connection before disconnect                              | Faster brute force runs                                | T1110 Brute Force                                        |
| `LoginGraceTime`         | `120`                     | `120` (unchanged) | —                                                                          | —                                                      | —                                                        |
| `LogLevel`               | `INFO`                    | `VERBOSE`         | **Strengthened, not weakened.** Logs key fingerprints and more auth detail | Better telemetry for detection                         | —                                                        |

Test account created for the exercise:

| Account   | Purpose                              | Password stored in                                |
| --------- | ------------------------------------ | ------------------------------------------------- |
| `labuser` | Weak-password target for brute force | **Not in this repo.** Local password manager only |

---

## 3. Exact changes

```diff
# /etc/ssh/sshd_config
-#PermitRootLogin prohibit-password
+PermitRootLogin yes

-#MaxAuthTries 6
+MaxAuthTries 10

-#LogLevel INFO
+LogLevel VERBOSE
```

```diff
# /etc/ssh/sshd_config.d/50-cloud-init.conf
# Gotcha: on Ubuntu, this drop-in file overrides the main config.
# Changing PasswordAuthentication in sshd_config alone did nothing until I edited this.
-PasswordAuthentication no
+PasswordAuthentication yes
```

Apply and verify:

```bash
sudo sshd -t                                   # syntax check, no output = OK
sudo systemctl restart ssh
sudo sshd -T | grep -Ei 'passwordauth|permitroot|maxauthtries|loglevel'
```

Expected output of the verify command:

```
loglevel VERBOSE
permitrootlogin yes
maxauthtries 10
passwordauthentication yes
```

---

## 4. Attack → telemetry → detection

This is the part that matters most. For each weakness, what I did from Kali and what the defender side saw.

### 4.1 SSH password brute force

**Attack (from Kali):**

```bash
hydra -l labuser -P /usr/share/wordlists/rockyou.txt ssh://<target-ip> -t 4
```

**Raw evidence on the target:**

```bash
sudo journalctl -u ssh --since "10 min ago" | grep -E "Failed password|Accepted password"
```

Sample lines (sanitized):

```
Failed password for labuser from <kali-ip> port 51234 ssh2
Accepted password for labuser from <kali-ip> port 51290 ssh2
```

**Wazuh alerts observed** (confirm the rule IDs in your own dashboard):

| Rule ID | Description                                          | Level | Fired? |
| ------- | ---------------------------------------------------- | ----- | ------ |
| 5716    | sshd: authentication failed                          | 5     | ☐      |
| 5763    | sshd: brute force trying to get access to the system | 10    | ☐      |
| 5715    | sshd: authentication success                         | 3     | ☐      |

**Analyst notes:**

- Time from first failed attempt to brute-force alert: `<x seconds>`
- The key detection is _many failures followed by a success from the same source IP_. That pattern means a likely compromise, not just noise.
- What I'd do in a real SOC / MDR: isolate the host, kill the session, reset the credential, check for persistence (new users, `authorized_keys`, cron).

### 4.2 Direct root login

**Attack:** `ssh root@<target-ip>`
**Evidence:** `Accepted password for root from <kali-ip>`
**Wazuh:** `<rule ID / description that fired, or "no specific alert — gap">`
**Analyst notes:** A successful root login over SSH from a non-admin host should be high severity on its own. `<Did Wazuh flag it? If not, write it down as a detection gap and an idea for a custom rule.>`

---

## 5. Detection gaps and ideas

- `<e.g., No alert for a single successful root login. Idea: custom Wazuh rule on "Accepted password for root".>`
- `<e.g., Slow brute force (1 attempt/min) didn't trigger 5763. Frequency thresholds can be evaded.>`

---

## 6. Hardening: how I'd fix it

How I'd remediate each weakness on a real system:

| Weakness              | Fix                                                                       |
| --------------------- | ------------------------------------------------------------------------- |
| Password auth enabled | `PasswordAuthentication no`, key-based auth only                          |
| Root login            | `PermitRootLogin no`, use `sudo` from a named account                     |
| Unlimited guessing    | `MaxAuthTries 3`, plus fail2ban or a firewall rate limit                  |
| Exposed SSH           | Restrict with `AllowUsers` / `AllowGroups` and firewall to admin IPs only |

---

## 7. Revert

```bash
sudo cp /etc/ssh/sshd_config.bak-<YYYY-MM-DD> /etc/ssh/sshd_config
sudo sed -i 's/^PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config.d/50-cloud-init.conf
sudo sshd -t && sudo systemctl restart ssh
```

Or roll back to snapshot `target-02-clean-ssh`.

---

## 8. Change log

| Date           | Change                           | Reason                     |
| -------------- | -------------------------------- | -------------------------- |
| `<YYYY-MM-DD>` | Initial weakening (sections 2–3) | Hydra brute-force exercise |
| `<YYYY-MM-DD>` | `<...>`                          | `<...>`                    |
