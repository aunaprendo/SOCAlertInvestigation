# Lab Snapshots

Known-good restore points for my home detection lab (UTM on Apple Silicon).
Every attack exercise starts from a documented baseline and ends with a
documented reset, so each result can be reproduced and compared.

## Snapshot index

| Snapshot name         | VM            | Date       | State                                   | Purpose                        |
| --------------------- | ------------- | ---------- | --------------------------------------- | ------------------------------ |
| `clean-ubuntu-2404`   | Ubuntu target | 2026-12-08 | Fresh install, updated, no extras       | Pristine OS baseline           |
| `pre-attack-baseline` | Ubuntu target | 2026-12-09 | Wazuh agent installed, logging verified | Start point for every exercise |
| `post-attack-nmap-01` | Ubuntu target | YYYY-MM-DD | After scan exercise #1                  | Evidence kept for review       |
| `clean-kali`          | Kali attacker | YYYY-MM-DD | Fresh install, tools updated            | Attacker baseline              |
| `wazuh-configured`    | Wazuh SIEM    | YYYY-MM-DD | Manager up, Ubuntu agent reporting      | SIEM baseline                  |

Naming rule: `<state>-<os/role>[-<exercise>-<number>]`, lowercase, hyphens only.

---

## Snapshot details

### `pre-attack-baseline` (Ubuntu target)

- **Taken:** 2026-12-09
- **Built from:** `clean-ubuntu-2404`
- **Changes since parent:**
  - Installed Wazuh agent, enrolled with Wazuh manager
  - Enabled auditd
  - Confirmed agent shows "Active" in the Wazuh dashboard
- **Network:** host-only / isolated lab network, target IP `10.0.0.x`
- **Verified before snapshot:**
  - [ ] Test event (e.g. failed SSH login) appears in Wazuh
  - [ ] No leftover files from earlier exercises
- **Notes:** Restore to this before every new exercise.

### `post-attack-nmap-01` (Ubuntu target)

- **Taken:** YYYY-MM-DD
- **Built from:** `pre-attack-baseline`
- **Exercise:** Nmap SYN + service scan from Kali
- **What the SIEM caught:** (alerts, rule IDs, what was missed)
- **Artifacts kept:** pcap from Wireshark, Wazuh alert export
- **Lessons / detection gaps:**
- **Keep or delete:** Keep until write-up is done, then delete

---

## Reset log

| Date       | VM            | Restored to           | Reason                    |
| ---------- | ------------- | --------------------- | ------------------------- |
| YYYY-MM-DD | Ubuntu target | `pre-attack-baseline` | Finished exercise nmap-01 |

---

## Rules I follow

1. Shut the VM down before taking or restoring a snapshot.
2. Never attack a VM that isn't on the isolated lab network.
3. Every `post-attack-*` snapshot gets a write-up before it's deleted.
4. No passwords, keys or real personal data in this file (it's public).
