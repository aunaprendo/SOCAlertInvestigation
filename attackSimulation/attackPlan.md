# Attack Plan — [Scenario Name]

> **What this document is:** the "answer key" for my SOC Alert & Endpoint Security
> Investigation project. It records what I actually did as the attacker, so that
> afterward I can compare it against what Wazuh and the logs detected. The
> investigation report is written separately, from the defender's point of view,
> using only the evidence the SIEM surfaces.
>
> **Why keep them separate:** the gap between this file (ground truth) and the
> report (what I could reconstruct from alerts) is the whole point — it shows what
> my detections caught, what they missed, and where visibility was thin.

**Author:** [name]
**Exercise date:** YYYY-MM-DD
**Pre-attack snapshots taken:** Kali ☐ Ubuntu target ☐ Wazuh ☐ (snapshot label: `pre-attack-YYYYMMDD`)

---

## 1. Scope & Rules of Engagement

A short table pinning down the environment so anyone reading later knows the boundaries.

| Field          | Fill in                                                                    |
| -------------- | -------------------------------------------------------------------------- |
| Environment    | Isolated UTM lab, host-only networking                                     |
| Attacker host  | `KaliLinuxLab` — IP                                                        |
| Target host    | Ubuntu target — IP — Wazuh agent ID                                        |
| SIEM           | `UbuntuLinuxWazuhSiem` — IP                                                |
| In scope       | Target VM only                                                             |
| Out of scope   | Host Mac, the SIEM itself, anything off the host-only network              |
| Authorization  | Self-owned lab, all systems mine                                           |
| Time sync note | Confirm all VMs agree on time before starting, and record times in **UTC** |

## 2. Objective

One or two sentences describing the attacker's goal, written like a threat-intel summary
(e.g. "gain access to the target, reach elevated privileges, and survive a reboot"). Keep
it high-level — the step detail goes in the timeline.

## 3. Attack Timeline (the core of the file)

A row per action. The point is the **UTC timestamp** — that's what you'll line each action
up against in Wazuh afterward. Suggested columns:

| #   | Time (UTC) | Phase                | MITRE ATT&CK ID | What I did (plain English) | Where I ran it | What I expected to show up on the target  |
| --- | ---------- | -------------------- | --------------- | -------------------------- | -------------- | ----------------------------------------- |
| 1   | HH:MM:SS   | Reconnaissance       | T1046           | [one line]                 | Kali           | [which log / what entry]                  |
| 2   | HH:MM:SS   | Credential Access    | T1110           | [one line]                 | Kali           | [auth log, failed logins]                 |
| 3   | HH:MM:SS   | Initial Access       | T1078           | [one line]                 | Kali→target    | [accepted login entry]                    |
| 4   | HH:MM:SS   | Discovery            | T1082 / T1033   | [one line]                 | target         | [shell history, command logs]             |
| 5   | HH:MM:SS   | Privilege Escalation | T1548           | [one line]                 | target         | [privilege change entry]                  |
| 6   | HH:MM:SS   | Persistence          | T1053 / T1136   | [one line]                 | target         | [file-integrity alert, new account, etc.] |

Notes on the columns:

- **What I did** — describe the _action and intent_, not a copy-paste command string. "Guessed
  the SSH password for user X" is more useful to future-you than the exact flags.
- **Where I ran it** — Kali, the target, or Kali→target for a remote action.
- **Expected evidence** — your prediction. Later you'll mark whether Wazuh actually caught it.

## 4. Detection Review (fill in _after_ the attack)

This is where the file earns its keep and where a Falcon Complete analyst lives — mapping
activity to alerts.

| Timeline # | Did Wazuh alert?   | Rule ID / alert name | Severity | Lag (alert time − action time) | Notes |
| ---------- | ------------------ | -------------------- | -------- | ------------------------------ | ----- |
| 1          | Yes / No / Partial |                      |          |                                |       |
| 2          |                    |                      |          |                                |       |

## 5. Gaps & Lessons

Short prose. For every "No" or "Partial" above: why was it missed (no rule, agent not watching
that path, log not forwarded)? What rule or FIM setting would close the gap? These become
concrete tuning actions — exactly the kind of recommendation that belongs at the end of your
incident report.

## 6. Cleanup / Restore

- Revert the target VM to `pre-attack-YYYYMMDD`
- Confirm the Wazuh agent re-checks in clean
- Note anything left behind if you _don't_ revert (so the lab state is documented)
