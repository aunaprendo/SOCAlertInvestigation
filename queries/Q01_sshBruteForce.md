# Q01 – SSH brute-force detection against ubuntu-target

| Field | Value |
|---|---|
| **Query ID** | Q01 |
| **Case** | IR-2026-001 |
| **Date run** | 2026-12-__ __:__ (local time) |
| **Analyst** | <your name> |
| **Tool / data source** | Wazuh dashboard → Threat Hunting / Discover (DQL); `/var/log/auth.log` on target |
| **Host(s) queried** | ubuntu-target (Wazuh agent), wazuh-siem |
| **Time range searched** | <start> → <end> (the window of the attack) |
| **MITRE ATT&CK** | T1110.001 – Brute Force: Password Guessing |

## 1. Why I ran this (hypothesis)
Wazuh raised an alert for repeated SSH authentication failures on ubuntu-target. If this is a brute-force attack, I expect a large number of failed logins from **one source IP** in a short window, possibly followed by a successful login.

## 2. The queries

**2a. Wazuh (DQL): find the failed SSH logins**
```text
agent.name : "ubuntu-target" and rule.groups : "authentication_failed" and data.srcip : *
```
- `agent.name` – limit results to the target VM
- `rule.groups : "authentication_failed"` – Wazuh's group tag for failed logins (covers several sshd rules)
- `data.srcip : *` – only events that recorded a source IP, which is the field to pivot on

**2b. Wazuh (DQL): did any login succeed from the same IP?**
```text
agent.name : "ubuntu-target" and rule.groups : "authentication_success" and data.srcip : "<KALI_IP>"
```

**2c. Confirm on the host (raw log, outside the SIEM)**
```bash
# Count failed attempts per source IP
sudo grep "Failed password" /var/log/auth.log | grep -oE "from [0-9.]+" | sort | uniq -c | sort -nr

# Any successful logins?
sudo grep "Accepted" /var/log/auth.log
```
Why both? Checking the raw log confirms the SIEM didn't miss or drop events. Interviewers like to hear that you validate your tools.

## 3. Results
- **Hits:** <number of failed attempts> failed logins from `<KALI_IP>` between <time> and <time>
- **Usernames tried:** <e.g. root, admin, testuser>
- **Successful login?** <Yes at HH:MM as user X / No>
- **Wazuh rule IDs that fired:** <copy from the alert, e.g. 5710, 5760, 5763>
- **Screenshot:** `../screenshots/Q01-wazuh-ssh-failures.png`
- **IOCs added to `../iocs/iocs.csv`:** `<KALI_IP>` (source IP), targeted usernames

## 4. What it means
<Example: "Confirmed brute force. <N> attempts in <N> minutes from a single IP, consistent with an automated tool such as Hydra. A successful login at HH:MM means the account was compromised, so the investigation moves to post-login activity.">

## 5. False positives and tuning
- A legitimate user mistyping a password produces a few failures, not hundreds in minutes.
- Monitoring/vulnerability scanners on the network can look similar, so check the IP against known internal tools.
- Tuning idea: alert on ≥10 failures from one IP within 2 minutes, and escalate if a success follows.

## 6. Next step (pivot)
Because a login succeeded, I searched for what the attacker did after logging in → `Q02-post-login-process-activity.md`

## 7. CrowdStrike Falcon equivalent (practice translation, unverified)
In Falcon, the same hunt would use Advanced Event Search (CQL). Approximate version:
```text
#event_simpleName=UserLogonFailed2
| ComputerName="ubuntu-target"
| groupBy([RemoteAddressIP4, UserName], function=count())
| sort(_count, order=desc)
```
And for the pivot to post-login activity:
```text
#event_simpleName=ProcessRollup2 event_platform=Lin ComputerName="ubuntu-target"
| CommandLine=/wget|curl|chmod|nc |base64/i
| table([@timestamp, UserName, FileName, CommandLine, ParentBaseFileName])
```
Note: Falcon event names and fields differ by OS. Verify against CrowdStrike documentation before calling this tested.
