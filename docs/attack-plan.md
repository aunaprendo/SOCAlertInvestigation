# Attack Plan — IR-2026-001: SSH Dictionary Attack to Persistence

> **What this document is:** the ground truth for my SOC Alert & Endpoint Security
> Investigation project. It records what I actually did as the attacker, step by step,
> with UTC timestamps.
>
> **Why it's separate from the report:** the incident report is written from the
> defender's point of view, using only what the SIEM and logs show. Comparing the two
> shows what my detections caught, what they missed, and where visibility was thin.
> That comparison lives in the report.

**Author:** Georgia Metz
**Exercise date:** TODO (YYYY-MM-DD)
**Starting snapshot:** `2026-12-09-baseline` on all three VMs (see [environment.md](environment.md#5-isolation--safety))

---

## 1. Scope & Rules of Engagement

| Field         | Value                                                               |
| ------------- | ------------------------------------------------------------------- |
| Environment   | Isolated UTM lab, host-only network `192.168.128.0/24`, no internet |
| Attacker host | `KaliLinuxLab` — 192.168.128.2                                      |
| Target host   | `triceratarget` — 192.168.128.4 — Wazuh agent `ubuntu-target`       |
| SIEM          | `wazuh-siem` — 192.168.128.6                                        |
| In scope      | Target VM only                                                      |
| Out of scope  | Host Mac, the SIEM itself, anything outside `192.168.128.0/24`      |
| Authorization | Self-owned lab; all systems are mine                                |

### Clock check (before starting)

The VMs have no NTP (see [environment.md](environment.md#7-known-limitations)), so I check the clocks
before starting and record any drift.

| VM              | `date -u` output | Drift vs SIEM |
| --------------- | ---------------- | ------------- |
| `KaliLinuxLab`  | TODO             | —             |
| `triceratarget` | TODO             | TODO          |
| `wazuh-siem`    | TODO             | TODO          |

All times in this document are **UTC**

---

## 2. Objective

Gain access to the target over SSH with a dictionary attack, explore the system,
and set up persistence that survives a reboot.

---

## 3. Target Preparation (deliberate weaknesses)

> Lab only. These settings make the target vulnerable on purpose.
> How I'd fix each one is in the incident report's recommendations.

**Done after the baseline snapshot:**

1. resetting user password to week password.

### 3.1 SSH settings changed

Record the "Before" values from `sudo sshd -T` before editing anything.

| Setting                  | Before | After (lab) | Why                                                       | ATT&CK it enables |
| ------------------------ | ------ | ----------- | --------------------------------------------------------- | ----------------- |
| `PasswordAuthentication` | TODO   | `yes`       | Lets an attacker guess passwords instead of needing a key | T1110.001         |
| `MaxAuthTries`           | TODO   | `10`        | More guesses per connection, so brute force runs faster   | T1110             |
| `LogLevel`               | TODO   | `VERBOSE`   | **Strengthened, not weakened:** more detail in auth logs  | —                 |

TODO: delete any row I didn't actually change.

### 3.2 Exact changes

```diff
# /etc/ssh/sshd_config
-#MaxAuthTries 6
+MaxAuthTries 10

-#LogLevel INFO
+LogLevel VERBOSE
```

```diff
# /etc/ssh/sshd_config.d/50-cloud-init.conf
# On Ubuntu this drop-in file overrides the main config. TODO: confirm it exists on my target.
-PasswordAuthentication no
+PasswordAuthentication yes
```

TODO: replace these with what I actually changed.

Apply and verify:

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak   # backup first
sudo sshd -t                                            # syntax check; no output = OK
sudo systemctl restart ssh
sudo sshd -T | grep -Ei 'passwordauth|permitroot|maxauthtries|loglevel'
```

### 3.3 Test account

| Account   | Purpose                                        | Password                                                                                                                                   |
| --------- | ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `labuser` | Weak-password target for the dictionary attack | Password is deliberately weak and **not committed to this repo**; it lives only in `~/lab-wordlist.txt` on the Kali host (`KaliLinuxLab`). |

### 3.4 Sudo misconfiguration (privilege-escalation path)

Labuser has no sudo rights, so this is added on purpose to give a realistic privesc path. It grants labuser passwordless sudo on a single binary (find) that can spawn a shell.

```bash
echo 'labuser ALL=(ALL) NOPASSWD: /usr/bin/find' | sudo tee /etc/sudoers.d/labuser
sudo chmod 440 /etc/sudoers.d/labuser
sudo visudo -c
```

---

## 4. Attack Timeline

One row per action. The **UTC time** is what I'll line up against Wazuh later.
Describe the action and intent in plain English, not the full command.

| #   | Time (UTC) | Phase                | ATT&CK        | What I did                                                                                                                                                                               | Ran from    | Evidence I expect on the target                                                                                                                                                                                                                                                                                     |
| --- | ---------- | -------------------- | ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0   | 16:31:49   | Pre-check            | —             | Pipeline test: one wrong-password SSH login to confirm Wazuh receives SSH logs. Not part of the attack.                                                                                  | Kali→target | "Failed password" line, Wazuh alert                                                                                                                                                                                                                                                                                 |
| 1   | TODO       | Discovery            | T1046         | `nmap -sV -p 22` against target to confirm SSH open + version                                                                                                                            | Kali        | -sS and -sT: nothing in auth.log, then -sV: "Connection closed by <kali-IP> port <n>" (connection event, not an auth attempt) — see Detection gaps                                                                                                                                                                  |
| 2   | TODO       | Credential Access    | T1110.001     | `hydra -l labuser -P ~/lab-wordlist.txt -t 4 -f -V ssh://192.168.128.4` against target to determine correct password                                                                     | Kali        | Many "Failed password for labuser" lines, then one success                                                                                                                                                                                                                                                          |
| 3   | TODO       | Initial Access       | T1078.003     | Logged in over SSH as `labuser` with `ssh labuser@192.168.128.4` using password found during reconnaissance                                                                              | Kali→target | one "Accepted password for labuser" line                                                                                                                                                                                                                                                                            |
| 4   | TODO       | Discovery            | T1082 / T1033 | Ran `whoami`, `id`, `uname -a`                                                                                                                                                           | target      | auditd execve records (if auditd installed + ingested by Wazuh — verify)                                                                                                                                                                                                                                            |
| 5   | TODO       | Privilege Escalation | T1548.003     | Ran `sudo -l` to find available commands, then ran `sudo find . -maxdepth 0 -exec /bin/sh \;` to break out to root shell and `id` to confirm UID                                         | target      | sudo entries + COMMAND=/usr/bin/find in auth.log; auditd execve for the spawned shell                                                                                                                                                                                                                               |
| 6   | TODO       | Credential Access    | T1003.008     | On the target as root — copy two files out: `cp /etc/passwd /tmp/passwd.txt` and `cp /etc/shadow /tmp/shadow.txt`, then transfer both back to Kali                                       | target      | auditd `SYSCALL/PATH` record for the read of `/etc/shadow` — only if an audit watch rule (`-w /etc/shadow -p r`) is loaded; plus an auditd `execve` record for `cp` if execve logging is on. No `auth.log` entry. FIM won't catch it (a read isn't a change). Expect a visibility gap unless the audit rule exists. |
| 7   | TODO       | Credential Access    | T1110.002     | `unshadow passwd.txt shadow.txt > hashes.txt` to merge files, then `john --wordlist=/usr/share/wordlists/rockyou.txt hashes.txt` then `john --show hashes.txt` to show cracked passwords | Kali        | None — runs entirely on Kali, offline. No target telemetry, no Wazuh visibility. This is the defining property of offline cracking: once the hashes are exfiltrated, cracking is invisible to the victim.                                                                                                           |
| 8   | TODO       | Persistence          | T1053.003     | TODO (e.g. added a cron job)                                                                                                                                                             | target      | Wazuh FIM alert on cron path                                                                                                                                                                                                                                                                                        |

TODO: add, remove or reorder rows to match what I actually do.

**Screenshots:** name them by row number, e.g. `screenshots/attack/02-hydra-success.png`.

### 4.1 Detection gaps / visibility notes

Observations where the attack produced little or no evidence — the analyst-side takeaways.

- **Recon is near-invisible to host logs.** Tested all three scan types against the target while tailing auth.log: SYN scan (-sS) and connect scan (-sT) produced nothing — neither completes an SSH session, so there's no auth event to log. Only the version scan (-sV) left a trace ("Connection closed by <kali> port <n>"), because it reads the SSH banner and so engages the service. None of the three produced a failed-auth line. TODO Network capture (Wireshark, tcp.port == 22) sees all three regardless — host-only detection is partly blind to recon. [tested 2026-12-10]
- \_(cron FIM path — fill in after persistence step)\_TODO
- \_(auditd execve on privesc shell — fill in after step 5)\_TODO

---

## 5. Cleanup / Restore

- [ ] Take post-attack snapshot `TODO-name` on the target and SIEM **before** investigating
- [ ] Finish the investigation and report
- [ ] Restore all VMs to `2026-12-09-baseline`
- [ ] Confirm the Wazuh agent checks back in as Active
- [ ] Add both snapshots to the change log in environment.md
