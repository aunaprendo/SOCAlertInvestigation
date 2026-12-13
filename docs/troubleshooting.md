# Troubleshooting Log

Problems I ran into while building and running this lab, and how I solved them.
Lab details are in [environment.md](environment.md).

---

## TS-001: Wazuh dashboard unreachable and agent disconnected

**Date:** 2026-12-09 **VM:** `wazuh-siem`

**Problem:** The wazuh dashboard was unreachable due to the ip address changing, caused by switching network modes between host-only and shared network.

**How I found the cause:** After switching `wazuh-siem` to host-only, I checked the wazuh dashboard and was unable to reach it. I then:

1. Ran `ip a` and noted the ip address changed from when it was initially set up.
2. Connected to the wazuh dashboard with the new ip address and noted the agent was disconnected.

**Fix:** Stopped Ubuntu's cloud-init from rewriting network config on reboot:

1. Ran `echo "network: {config: disabled}" | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg`.
2. Edited network file `sudo nano /etc/netplan/50-cloud-init.yaml`. Changed dhcp4 to false.
3. Saved and applied changes with `sudo chmod 600 /etc/netplan/50-cloud-init.yaml` and `sudo netplan apply`.
4. Verified the new ip address with `ip a` and pointed the agent on `triceratarget` to the new IP by running `sudo nano /var/ossec/etc/ossec.conf` on `triceratarget` and editing the associated address block.
5. Restarted the agent on `triceratarget` with `sudo systemctl restart wazuh-agent` and verified connection with `ping`.
6. Checked the wazuh dashboard and verified agent was now showing as active.

**Lesson:** Switching network modes repeatedly caused confusion. Changing IPs can impact labs. Next time: install everything first, then isolate once and apply static IPs, then snapshot.

---

## TS-002: Timestamps out of sync due to clock drift on endpoint

**Date:** 2026-12-09 **VMs:** `triceratarget`

**Problem:** After fixing problem TS-001 I went to check that the wazuh agent was reporting back to the dashboard. When I ran `whoami` and checked the dashboard threats for audits, the timestamps did not align with when I ran the test.

**How I found the cause:** By running `date -u` on all three VMs I determined `triceratarget` was 4 hours behind due to being previously paused. The dashboard stamps each event with the time the SIEM received it, but the raw audit log inside the event carried the target's (wrong) clock, so the two didn't line up. The two didn't line up.

**Fix:** Ran a full cold boot on `triceratarget` using `sudo shutdown now`. Then I turned it back on and reran `date -u` on all three VMs, verifying they matched.

**Lesson:** Before every attack run `date -u` to verify alignment on all VMs.

---

## TS-003: Couldn't determine when I ran attack commands

**Date:** 2026-12-11 **VMs:** `KaliLinuxLab`, `triceratarget`, `wazuh-siem`

**Problem:** After SSHing from Kali into `triceratarget` and starting attack, I tried to log when I ran each command. I hadn't run `date -u` after each command and my prompts didn't show timestamps, so I had to work the times out afterwards from several sources with different settings.

**How I found the cause:** I gathered every timestamp I could find and saw they used different references:

1. The SSH login banner on `triceratarget` showed UTC (`Fri Dec 11 11:36:55 AM UTC 2026`).
2. The `Last login:` line showed no time zone at all.
3. Some timestamps were in `-0500` instead of UTC (`Z`).
4. Running `date -u` showed Kali's clock was off by 8h 40min ahead, so any times taken from Kali were wrong.

Converting meant fixing Kali's drift _and_ changing time zones (adjusting by 5 and 8 hours), which was slow and easy to get wrong.

**Fix:**

1. Used `sudo journalctl --utc -u ssh.service | grep '192.168.128.2'` to find a connected then closed attempt for the first step in my attack.
2. Used `sudo journalctl --utc -u ssh.service | grep -E 'Failed password|Accepted password'` to find Hydra failures and logins for my second and third attack steps.
3. Used `sudo ausearch -c whoami ; sudo ausearch -c id ; sudo ausearch -c uname` to determine when I ran specific commands for the fourth step in my attack.
4. Used `sudo journalctl --utc _COMM=sudo` to determine when I escalated privileges to root for the fifth step in my attack.
5. Used `sudo ausearch -c cp -ts today` to determine when I copied over files for the sixth step in my attack.
6. Used `date -u -d @$(stat -c %Y /etc/cron.d/persist)` to determine when I created the cron task for the seventh step in my attack.

**Lesson:** Make timestamps visible _before_ the attack starts, keep every VM on UTC, and log everything in one format. Fixing times afterwards costs more time than the attack itself.

---

## Lessons Learned

- **Change one thing at a time,** so I know which change fixed it.
- **Complete shared network tasks first,** so I can avoid switching between host-only and shared network.
- **Record every time in ISO 8601 UTC** Set every VM to UTC with `sudo timedatectl set-timezone UTC` and put a UTC timestamp in my prompts so every command shows its time on screen by adding `RPROMPT='%D{%Y-%m-%dT%H:%M:%SZ}'` and `setopt EXTENDED_HISTORY` on Kali to `~/.zshrc`. Then adding `export HISTTIMEFORMAT='%Y-%m-%dT%H:%M:%SZ  '` and `PROMPT_COMMAND='history -a'` and `PS1='[\D{%Y-%m-%dT%H:%M:%SZ}] '"$PS1"` on Ubuntu to `~/.bashrc`. Also, record session on Kali with `script -a ~/attack-$(date -u +%Y%m%dT%H%M%SZ).log`.

---
