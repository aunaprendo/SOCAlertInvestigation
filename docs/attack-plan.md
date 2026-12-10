# Attack Plan — IR-2026-001: SSH Brute Force to Persistence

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

The VMs have no NTP (see environment.md, Known Limitations), so I check the clocks
before starting and record any drift. Run `date -u` on each VM at roughly the same moment.

| VM              | `date -u` output | Drift vs Kali |
| --------------- | ---------------- | ------------- |
| `KaliLinuxLab`  | TODO             | —             |
| `triceratarget` | TODO             | TODO          |
| `wazuh-siem`    | TODO             | TODO          |

All times in this document are **UTC, taken from Kali** (`date -u`).

---

## 2. Objective

TODO: one or two sentences, written like a threat-intel summary. For example:
"Gain access to the target over SSH by guessing a weak password, explore the system,
and set up persistence that survives a reboot."

---

## 3. Target Preparation (deliberate weaknesses)

> Lab only. These settings make the target vulnerable on purpose.
> **Never use them on a real system.** How I'd fix each one is in the incident report's
> recommendations.

**Done before or after the baseline snapshot:** TODO
_(If after, restoring `2026-12-09-baseline` undoes these changes.)_

### 3.1 SSH settings changed

Record the "Before" values from `sudo sshd -T` before editing anything.

| Setting                  | Before | After (lab) | Why                                                       | ATT&CK it enables |
| ------------------------ | ------ | ----------- | --------------------------------------------------------- | ----------------- |
| `PasswordAuthentication` | TODO   | `yes`       | Lets an attacker guess passwords instead of needing a key | T1110.001         |
| `PermitRootLogin`        | TODO   | TODO        | Only change if I plan to test a direct root login         | T1078.003         |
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

| Account   | Purpose                              | Password                                                            |
| --------- | ------------------------------------ | ------------------------------------------------------------------- |
| `labuser` | Weak-password target for brute force | **Not stored in this repo.** TODO: say where the wordlist came from |

---

## 4. Attack Timeline

One row per action. The **UTC time** is what I'll line up against Wazuh later.
Describe the action and intent in plain English, not the full command.

| #   | Time (UTC) | Phase                | ATT&CK        | What I did                                                                                              | Ran from    | Evidence I expect on the target         |
| --- | ---------- | -------------------- | ------------- | ------------------------------------------------------------------------------------------------------- | ----------- | --------------------------------------- |
| 0   | 16:31:49   | Pre-check            | —             | Pipeline test: one wrong-password SSH login to confirm Wazuh receives SSH logs. Not part of the attack. | Kali→target | "Failed password" line, Wazuh alert     |
| 1   | TODO       | Reconnaissance       | T1046         | Scanned the target for open ports                                                                       | Kali        | Connection attempts in auth.log / none? |
| 2   | TODO       | Credential Access    | T1110.001     | Guessed `labuser`'s SSH password                                                                        | Kali        | Many "Failed password" lines            |
| 3   | TODO       | Initial Access       | T1078.003     | Logged in over SSH as `labuser`                                                                         | Kali→target | "Accepted password" line                |
| 4   | TODO       | Discovery            | T1082 / T1033 | Ran `whoami`, `id`, `uname -a`                                                                          | target      | auditd `exec_commands` events           |
| 5   | TODO       | Privilege Escalation | T1548         | TODO                                                                                                    | target      | sudo entries in auth.log                |
| 6   | TODO       | Persistence          | T1053.003     | TODO (e.g. added a cron job)                                                                            | target      | Wazuh FIM alert on cron path            |

TODO: add, remove or reorder rows to match what I actually do.

**Screenshots:** name them by row number, e.g. `screenshots/attack/02-hydra-success.png`.

---

## 5. Cleanup / Restore

- [ ] Take post-attack snapshot `TODO-name` on the target and SIEM **before** investigating
- [ ] Finish the investigation and report
- [ ] Restore all VMs to `2026-12-09-baseline`
- [ ] Confirm the Wazuh agent checks back in as Active
- [ ] Add both snapshots to the change log in environment.md
