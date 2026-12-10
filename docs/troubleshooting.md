# Troubleshooting Log

Problems I ran into while building and running this lab, and how I solved them.
Lab details are in [environment.md](environment.md).

---

## TS-001: Wazuh dashboard unreachable and agent disconnected

**Date:** 2026-12-9 · **VM:** `wazuh-siem`

**Problem:** The wazuh dashboard was unreachable due to the ip address changing, caused by switching network modes between host-only and shared network.

**How I found the cause:** After switching `wazuh-siem` to host-only, I checked the wazuh dashboard and was unable to reach it. I then:

1. Ran `ip a` and noted the ip address changed form when it was initially set up.
2. Connected to the wazuh dashboard with hew ip address and noted the agent was disconnected.

**Fix:** Stopped Ubuntu's cloud-init from rewriting network config on reboot:

1. Ran `echo "network: {config: disabled}" | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg`.
2. Edited network file `sudo nano /etc/netplan/50-cloud-init.yaml`. Changed dhcp4 to false.
3. Saved and applied changed with `sudo chmod 600 /etc/netplan/50-cloud-init.yaml` and `sudo netplan apply`.
4. Verified the new ip address with `ip a` and pointed the agent on `triceratarget` to the new IP by running `sudo nano /var/ossec/etc/ossec.conf` on `triceratarget` and editing the associated address block.
5. Restarted the agent on `triceratarget` with `sudo systemctl restart wazuh-agent` and verified connection with `ping`.
6. Checked the wazuh dashboard and verified agent was now showing as active.

**Lesson:** Switching network modes repeatedly caused confusion. Changing IP's can impact labs. Next time: install everything first, then isolate once and apply static IPs, then snapshot.

---

## TS-002: Timestamps out of sync due to clock drift on endpoint

**Date:** 2026-12-9 · **VMs:** `triceratarget`

**Problem:** After fixing problem TS-001 I went to check that the wazuh agent was reporting back to the dashboard. When I ran `whoami` and checked the dashboard threats for audits, the timestamps did not align with when I ran the test.

**How I found the cause:** By running `date -u` on all three VMs I determined `triceratarget` was 4 hours behind due to being previously paused. Since the dashboard stamps each event with the time the SIEM received it, but the raw audit log inside the event carried the target's (wrong) clock. The two didn't line up.

**Fix:** Ran a full cold boot on `triceratarget` using `sudo shutdown now`. Then i turned it back on and reran `date -u` on all three VMs, verifying they matched.

**Lesson:** Before every attack run `date -u` to verify alignment on all VMs.

---

## Lessons Learned

- **Complete shared network tasks first,** so I can avoid switching between host-only and shared network.
- **Change one thing at a time,** so I know which change fixed it.
- TODO: add my own

---
