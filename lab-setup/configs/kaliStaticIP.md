# Kali Static IP Configuration

| Field | Value |
|---|---|
| VM | KaliLinuxLab (UTM, ARM64) |
| Role | Attacker |
| Network | UTM Host-Only (isolated, no internet) |
| Interface | `enp0s1` *(confirm with `ip -br link`)* |
| Static IP | `192.168.128.10/24` *(replace with your subnet)* |
| Gateway / DNS | None (host-only network has no route out) |
| Method | NetworkManager (`nmcli`) |
| Date configured | YYYY-MM-DD |
| Snapshot before change | `kali-pre-static-ip` (see `snapshots.md`) |

---

## Why a static IP

- **Consistent attribution in the SIEM.** Every Wazuh alert triggered by an attack from Kali
  shows the same source IP, so I can tie a detection back to the exact command I ran.
- **Repeatable scans.** nmap targets, Wireshark capture filters and Wazuh rules can reference
  fixed addresses instead of whatever DHCP hands out after a reboot.
- **Clean documentation.** The IP plan in `environment.md` stays accurate.

## Lab IP plan (for reference)

| VM | IP | Role |
|---|---|---|
| KaliLinuxLab | 192.168.128.10 | Attacker |
| Ubuntu target | 192.168.128.20 | Victim / Wazuh agent |
| UbuntuLinuxWazuhSiem | 192.168.128.30 | Wazuh manager (SIEM) |

---

## 1. Check the current state

```bash
ip -br addr                 # interface names and current IPs
nmcli connection show       # list NetworkManager profiles
nmcli device status         # which profile is bound to which interface
```

**Output I saw:** *(paste here — e.g. the interface name and the DHCP address it had)*

## 2. Create the static profile

I created a dedicated profile instead of editing the default "Wired connection 1",
so it's easy to switch back.

```bash
sudo nmcli connection add type ethernet \
  ifname enp0s1 \
  con-name lab-hostonly \
  ipv4.method manual \
  ipv4.addresses 192.168.128.10/24 \
  ipv4.never-default yes \
  ipv6.method disabled \
  connection.autoconnect yes
```

| Option | What it does |
|---|---|
| `ipv4.method manual` | Static IP instead of DHCP |
| `ipv4.addresses` | The IP and subnet mask (/24 = 255.255.255.0) |
| `ipv4.never-default yes` | Never use this network as the default route (nothing to route to) |
| `ipv6.method disabled` | Keeps traffic and logs to IPv4 only, simpler for the lab |
| `connection.autoconnect yes` | Comes up automatically after a reboot |

## 3. Activate it

```bash
sudo nmcli connection down "Wired connection 1"   # stop the old DHCP profile
sudo nmcli connection modify "Wired connection 1" connection.autoconnect no
sudo nmcli connection up lab-hostonly
```

## 4. Verify

```bash
ip -br addr show enp0s1         # expect 192.168.128.10/24
ip route                        # expect only the 192.168.128.0/24 route, no default route
ping -c 3 192.168.128.20        # Ubuntu target
ping -c 3 192.168.128.30        # Wazuh SIEM
```

Then reboot and run the checks again to confirm the IP sticks.

- [ ] IP correct after activation
- [ ] Can reach target
- [ ] Can reach SIEM
- [ ] IP still correct after reboot
- [ ] Confirmed in Wazuh: test alert shows source IP 192.168.128.10

## 5. Rollback

```bash
sudo nmcli connection down lab-hostonly
sudo nmcli connection modify "Wired connection 1" connection.autoconnect yes
sudo nmcli connection up "Wired connection 1"
# optional: sudo nmcli connection delete lab-hostonly
```

Or restore UTM snapshot `kali-pre-static-ip`.

---

## Issues and notes

*(Anything that went wrong. Move bigger problems into `troubleshooting.md` and link them here.)*

- Example: Interface was `enp0s1`, not `eth0` as most tutorials show (ARM VMs on UTM name it differently).
