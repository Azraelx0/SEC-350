# SEC-350: Enterprise and Network Security Controls

Lab writeups and configs from a network security course built around a segmented, multi-tier enterprise network. Everything runs as VMs in Proxmox. Over the semester the environment grows from a single VyOS firewall with a DMZ into a zoned network with WAN, DMZ, LAN, and MGMT segments, a second internal firewall, centralized logging (rsyslog, then Wazuh), a web application firewall, port forwarding, a hardened jump box, SSH tunneling for remote access, Active Directory, and network monitoring with Zeek.

Each week's folder has a writeup covering what was built, the commands used, and how it was tested. Full VyOS config exports are included where they were captured.

Note, this repo has very poor writeups compared to SEC335 and NET330 as I only really got into documenting my courses in those two.

**Status:** Course complete.

## Contents

| Week | Lab | Topics |
|---|---|---|
| [Week 1](./Week%201/Lab%2001%20Routing%20%26%20DMZ.md) | Routing & DMZ | VyOS interfaces, default route, source NAT, DNS forwarding, Rocky web server (httpd), rsyslog client/server, chained SSH |
| [Week 2](./Week%202%20/Lab%2002%20Timezones%20%26%20Logging.md) | Timezones & Logging | Consistent rsyslog timestamps, LAN NAT, dynamic per-host/per-program log files, forwarding `authpriv` events, VyOS key-based SSH |
| [Week 3](./Week%203/Lab%2003%20Segmentation.md) | Segmentation | Second firewall (fw-mgmt) for a MGMT network, RIP between firewalls, Wazuh server on netplan static IP |
| [Week 4](./Week%204) | Wazuh & Network Firewalls | [Wazuh install + agents](./Week%204/Lab%204.1%20Wazuh.md), [zone-based firewalls](./Week%204/Lab%204.2%20Network%20Firewalls.md) (default drop + log, stateful return traffic, least-privilege rules), [full VyOS configs](./Week%204/vyosConfig.md) |
| [Week 5](./Week%205/Wazuh%20%2B%20WAF) | Wazuh + WAF | ModSecurity with the OWASP Core Rule Set on web01, testing with a PHP webshell, temporary egress rules |
| [Week 6](./Week%206/Port%20Forwarding%20and%20Jump%20Boxes) | Port Forwarding & Jump Boxes | Destination NAT, Ubuntu jump box, passwordless key-only SSH user, restricting VyOS SSH to the LAN, Wazuh agent via `.deb` |
| [Midterm](./Midterm%20) | Midterm | [Prep](./Midterm%20/Midterm%20Prep) (firewall config, nginx on jump, Windows → Linux key auth) and [assessment](./Midterm%20/Assessment) edge01 config |
| [Week 9](./Week%209%20/Ad%20hoc%20VPN) | Ad Hoc VPN | SSH local port forwarding through the jump box to RDP into the MGMT network |
| [Week 10](./Week%2010%20/Wazuh%20Windows%20Logging) | Wazuh Windows Logging | AD DS forest on mgmt02, VyOS port groups for AD traffic, domain join, Wazuh agents on Windows (offline install through the tunnel) |
| [Week 11](./Week%2011%20/Lab%2011%20Zeek) | Zeek | Zeek sensor in the DMZ, NTP egress, final edge01 firewall/NAT config |

## Skills Practiced

- Multi-tier network design with WAN, DMZ, LAN, and MGMT segments
- VyOS routing, static routes, RIP, and DNS forwarding
- Source NAT (masquerade) and destination NAT / port forwarding
- Zone-based stateful firewalls with default deny and logging
- Firewall port groups and least-privilege rule design
- Centralized logging with rsyslog and timestamp normalization
- SIEM deployment and agent rollout with Wazuh (Linux and Windows)
- Web application firewalling with ModSecurity + OWASP CRS
- Jump box hardening and key-only SSH access
- SSH tunneling as an ad hoc VPN for RDP
- Active Directory deployment and domain joins
- Network security monitoring with Zeek
- Linux host config on Rocky (nmcli, firewalld) and Ubuntu/Debian (netplan)

## Tools Used

`VyOS` · `Proxmox` · `Rocky Linux` · `Ubuntu / Xubuntu` · `Debian` · `Windows Server` · `rsyslog` · `Wazuh` · `ModSecurity` · `OWASP CRS` · `Apache httpd` · `nginx` · `Zeek` · `OpenSSH` · `RDP` · `Active Directory` · `nmcli` · `firewalld` · `netplan` · PowerShell · Bash

## Extras

- [Network Diagram](./SEC%20350%20Network%20Diagram%20.drawio.png): the full lab topology
- [deb_vm_setup_auto](./deb_vm_setup_auto): interactive script that handles first-boot setup on a Debian/Ubuntu VM (user, sudo, hostname, timezone, static IP, DNS, routes, SSH key)
- [VyOS Documentation](./vyos%20documentation.md): reference sheet of common VyOS commands
- [Week 4 VyOS Configs](./Week%204/vyosConfig.md): full config exports for fw01 and fw-mgmt

> All work was done in an isolated lab environment provided for coursework.
