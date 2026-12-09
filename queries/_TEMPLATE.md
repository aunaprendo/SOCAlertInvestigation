# Q00 – <Short name of what this query finds>

| Field | Value |
|---|---|
| **Query ID** | Q00 |
| **Case** | IR-2026-001 |
| **Date run** | YYYY-MM-DD HH:MM (timezone) |
| **Analyst** | <your name> |
| **Tool / data source** | e.g. Wazuh dashboard (DQL), Linux shell on target, auditd (`ausearch`), Wireshark filter |
| **Host(s) queried** | e.g. ubuntu-target, wazuh-siem |
| **Time range searched** | from → to |
| **MITRE ATT&CK** | Txxxx.xxx – Technique name |

## 1. Why I ran this (hypothesis)
One or two sentences. What question were you trying to answer?
> *Example: "If the attacker brute-forced SSH, I expect many failed logins from one source IP in a short window."*

## 2. The query
```text
<paste the exact query or command, exactly as you ran it>
```

**What each part does:**
- `part 1` – explanation
- `part 2` – explanation

## 3. Results
- **Hits:** <number>
- **Key findings:** what stood out (source IP, user names, timestamps, process names)
- **Screenshot:** `../screenshots/Q00-<name>.png`
- **IOCs found:** added to `../iocs/iocs.csv`? Yes / No (list which)

## 4. What it means
Your interpretation: confirmed / ruled out / inconclusive, and why.

## 5. False positives and tuning
What harmless activity could also trigger this, and how you would narrow it down.

## 6. Next step (pivot)
What you searched next because of this result → link to `Q0x-....md`

## 7. CrowdStrike Falcon equivalent (practice translation)
How you'd do the same hunt in Falcon Event Search (CQL). Mark it unverified unless you've tested it.
```text
<CQL version>
```
