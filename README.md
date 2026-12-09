# Martuor Dysiphon Technologies
### Secure Three-Site Enterprise Network | Cisco Packet Tracer

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer%208.x-1BA0D7)
![Routing](https://img.shields.io/badge/Routing-OSPF%20%2B%20MD5-0b2545)
![Security](https://img.shields.io/badge/Security-VLAN%20%7C%20ACL%20%7C%20SSH%20%7C%20WPA2--AES-13a89e)
![Voice](https://img.shields.io/badge/Voice-Cisco%20CME-5c6f82)

A secured enterprise network designed, built, configured and tested by hand in
Cisco Packet Tracer for a fictional South African technology company with a
headquarters in **Bloemfontein** and branches in **Pretoria** and **Cape Town**.
Every site has staff, an IT administrator, IP telephones, a printer and a
public lobby with two visitor laptops on isolated wireless.

## Contents
1. [Project summary](#project-summary)
2. [Topology](#topology)
3. [Devices and names](#devices-and-names)
4. [Addressing and VLANs](#addressing-and-vlans)
5. [Cabling](#cabling)
6. [Access credentials (lab)](#access-credentials-lab)
7. [Security design](#security-design)
8. [Services](#services)
9. [Test evidence](#test-evidence)
10. [How to open and explore it](#how-to-open-and-explore-it)
11. [Limitations and future work](#limitations-and-future-work)
12. [Skills demonstrated](#skills-demonstrated)
13. [Author](#author)

## Project summary

| Item | Detail |
|---|---|
| Company | Martuor Dysiphon Technologies (Ideal Design) |
| Sites | Bloemfontein (HQ), Pretoria, Cape Town |
| Design | Identical layout at each site: 1 router, 1 switch, 1 access point |
| Inter-site routing | OSPF area 0 with MD5 authentication over a simulated carrier WAN |
| Internet | NAT overload at every site to a simulated internet server |
| Wireless | One WPA2-AES lobby network per site, isolated in its own VLAN |
| Telephony | Cisco CME on each router, calls inside and between sites |
| Device count | 33 |

## Topology

![Topology](01-topology.png)

The three site routers (`R-BFN`, `R-PTA`, `R-CPT`) connect to a carrier switch
(`SW-WAN`) that also hosts the simulated internet server (`SRV-INTERNET`).
Each router trunks to one access switch, which serves staff, IT, phones, the
printer and the lobby access point. Headquarters also hosts an intranet
server in its own Servers VLAN.

## Devices and names

| Type | Model | Qty | Names |
|---|---|---|---|
| Router | Cisco 2811 | 3 | `R-BFN`, `R-PTA`, `R-CPT` |
| Switch | Cisco 2960-24TT | 4 | `SW-BFN`, `SW-PTA`, `SW-CPT`, `SW-WAN` |
| Access point | AccessPoint-PT | 3 | `AP-BFN-LOBBY`, `AP-PTA-LOBBY`, `AP-CPT-LOBBY` |
| Lobby laptops | Laptop-PT (wireless) | 6 | `LAP-BFN-LOBBY1`, `LAP-BFN-LOBBY2`, `LAP-PTA-LOBBY1`, `LAP-PTA-LOBBY2`, `LAP-CPT-LOBBY1`, `LAP-CPT-LOBBY2` |
| PCs | PC-PT | 6 | see staff table |
| Printers | Printer-PT | 3 | `PRN-BFN-01`, `PRN-PTA-01`, `PRN-CPT-01` |
| IP phones | IP Phone 7960 | 6 | see staff table |
| Servers | Server-PT | 2 | `SRV-BFN-INTRANET`, `SRV-INTERNET` |

### Staff (fictional)

| Site | Person | Role | PC | Phone | Extension |
|---|---|---|---|---|---|
| Bloemfontein HQ | Thabo Molefe | Operations Manager | `PC-BFN-THABO` | `IP-BFN-1001` | 1001 |
| Bloemfontein HQ | Sipho Khumalo | IT Administrator | `PC-BFN-SIPHO` | `IP-BFN-1002` | 1002 |
| Pretoria | Naledi Mokoena | Branch Manager | `PC-PTA-NALEDI` | `IP-PTA-2001` | 2001 |
| Pretoria | Pieter van Wyk | IT Support | `PC-PTA-PIETER` | `IP-PTA-2002` | 2002 |
| Cape Town | Ayanda Ndlovu | Branch Manager | `PC-CPT-AYANDA` | `IP-CPT-3001` | 3001 |
| Cape Town | Fatima Jacobs | IT Support | `PC-CPT-FATIMA` | `IP-CPT-3002` | 3002 |

## Addressing and VLANs

Bloemfontein uses `10.1.x.0/24`, Pretoria uses `10.2.x.0/24` and Cape Town
uses `10.3.x.0/24`, where `x` is the VLAN number. The router is always `.1`
and DHCP leases start at `.11`.

| VLAN | Name | Purpose | Bloemfontein | Pretoria | Cape Town |
|---|---|---|---|---|---|
| 10 | STAFF | Staff PCs, printer | 10.1.10.0/24 | 10.2.10.0/24 | 10.3.10.0/24 |
| 20 | IT-MGMT | IT PC, switch management | 10.1.20.0/24 | 10.2.20.0/24 | 10.3.20.0/24 |
| 30 | LOBBY-WIFI | Visitor wireless | 10.1.30.0/24 | 10.2.30.0/24 | 10.3.30.0/24 |
| 40 | VOICE | IP phones | 10.1.40.0/24 | 10.2.40.0/24 | 10.3.40.0/24 |
| 50 | SERVERS | Intranet server (HQ only) | 10.1.50.0/24 | - | - |
| 99 | NATIVE | Unused native VLAN | - | - | - |
| 999 | PARKING | Shut-down unused ports | - | - | - |

| Device | Interface | Address |
|---|---|---|
| `R-BFN` | Fa0/1 (WAN) | 203.0.113.1/24 |
| `R-PTA` | Fa0/1 (WAN) | 203.0.113.2/24 |
| `R-CPT` | Fa0/1 (WAN) | 203.0.113.3/24 |
| `SRV-INTERNET` | Fa0 | 203.0.113.100/24 (DNS name `www.testsite.com`) |
| `SRV-BFN-INTRANET` | Fa0 | 10.1.50.10/24, gateway 10.1.50.1 |
| `SW-BFN` | VLAN 20 | 10.1.20.2/24, gateway 10.1.20.1 |
| `SW-PTA` | VLAN 20 | 10.2.20.2/24, gateway 10.2.20.1 |
| `SW-CPT` | VLAN 20 | 10.3.20.2/24, gateway 10.3.20.1 |

## Cabling

All wired links use **copper straight-through** cable. Each link joins two
different kinds of device, which is when straight-through is correct.

| Link | Port A | Port B |
|---|---|---|
| Router to site switch (802.1Q trunk) | Router `Fa0/0` | Switch `Gi0/1` |
| Staff PC | Switch `Fa0/1` | PC `FastEthernet0` |
| IT PC | Switch `Fa0/2` | PC `FastEthernet0` |
| Printer | Switch `Fa0/3` | Printer `FastEthernet0` |
| IP phones | Switch `Fa0/4` and `Fa0/5` | Phone `Switch` port |
| Lobby access point | Switch `Fa0/6` | AP `Port 0` |
| HQ intranet server | `SW-BFN Fa0/7` | `SRV-BFN-INTRANET FastEthernet0` |
| Router WAN | `R-BFN`, `R-PTA`, `R-CPT` `Fa0/1` | `SW-WAN Fa0/1`, `Fa0/2`, `Fa0/3` |
| Internet server | `SW-WAN Fa0/4` | `SRV-INTERNET FastEthernet0` |

Lobby laptops use no cable. They connect wirelessly to their site's access point.

## Access credentials (lab)

> **Lab only.** One shared password is used on every device to keep the
> project simple. Passwords are **case sensitive**. Never reuse this password
> on anything real.

| Item | Value |
|---|---|
| Username (routers and switches) | `admin` |
| Password (every device, every service) | `Martuor@2026` |
| Privileged mode (`enable`) | `Martuor@2026` |

| What | Address | Credentials |
|---|---|---|
| SSH to `R-PTA` (Pretoria router) | `ssh -l admin 10.2.20.1` | `admin` / `Martuor@2026` |
| SSH to `R-CPT` (Cape Town router) | `ssh -l admin 10.3.20.1` | `admin` / `Martuor@2026` |
| SSH to `SW-BFN` (Bloemfontein switch) | `ssh -l admin 10.1.20.2` | `admin` / `Martuor@2026` |
| SSH to `SW-PTA` (Pretoria switch) | `ssh -l admin 10.2.20.2` | `admin` / `Martuor@2026` |
| SSH to `SW-CPT` (Cape Town switch) | `ssh -l admin 10.3.20.2` | `admin` / `Martuor@2026` |
| `R-BFN` (Bloemfontein router) | Console only (Packet Tracer CLI tab) | `admin` / `Martuor@2026` |
| Privileged mode after login | type `enable` | `Martuor@2026` |
| OSPF MD5 key (key ID 1) | `Fa0/1` of each router | `Martuor@2026` |

| Wireless network | SSID | Security |
|---|---|---|
| Bloemfontein lobby | `MD-BFN-LOBBY` | WPA2-PSK, AES, `Martuor@2026` |
| Pretoria lobby | `MD-PTA-LOBBY` | WPA2-PSK, AES, `Martuor@2026` |
| Cape Town lobby | `MD-CPT-LOBBY` | WPA2-PSK, AES, `Martuor@2026` |

SSH only works from the IT VLANs of the three sites (`10.1.20.0/24`,
`10.2.20.0/24`, `10.3.20.0/24`). Log in from an IT PC, for example from
`PC-BFN-SIPHO`.

## Security design

Security is layered, so that no single control is the only barrier.

| Layer | Control |
|---|---|
| Segmentation | Separate VLANs for staff, IT, guests, voice and servers |
| Guest isolation | Lobby traffic may reach the internet and its own gateway only. ACL 130 denies every internal `10.0.0.0/8` network |
| Management plane | SSH version 2 only (Telnet disabled), VTY access list 10 limits management to the IT VLANs |
| Authentication | Local AAA login with a named admin account |
| Password storage | `enable secret`, `username ... secret`, `service password-encryption` |
| Routing security | OSPF MD5 authentication on the WAN links |
| Layer 2 | Port security with sticky MAC addresses, BPDU guard and PortFast on access ports, rapid spanning tree |
| VLAN hardening | Unused native VLAN 99, only needed VLANs allowed on trunks |
| Attack surface | Unused switch ports shut down in a parking VLAN |
| Wireless | WPA2-PSK with AES, separate SSID and VLAN per site |
| Legal | Warning banner on all devices |

## Services

| Service | Detail |
|---|---|
| DHCP | Router-based pools per VLAN |
| NAT | Overload on each router to its WAN address. Inter-site traffic is excluded from NAT |
| Inter-VLAN routing | Router-on-a-stick with 802.1Q subinterfaces on `Fa0/0` |
| Site-to-site routing | OSPF process 1, area 0, router IDs 1.1.1.1, 2.2.2.2 and 3.3.3.3 |
| DNS | `www.testsite.com` resolves to `203.0.113.100` |
| Telephony | Cisco CME on each router. Dial plan: `1xxx` Bloemfontein, `2xxx` Pretoria, `3xxx` Cape Town |
| Web | Internet test page on `SRV-INTERNET`, intranet page on `SRV-BFN-INTRANET` |

## Test evidence

**Inter-site routing: the routers form OSPF neighbours**

![OSPF neighbours](02-ospf-neighbors.png)

**Lobby Wi-Fi reaches the internet (DNS, DHCP and NAT working)**

![Lobby web page](03-lobby-web-page.png)

**Lobby is blocked from the staff network but can reach its gateway**

![Lobby blocked](04-lobby-blocked-from-staff.png)

**Remote administration over SSH from the IT VLAN**

![SSH login](05-ssh-login.png)

**IP phone call between two sites**

![Phone call](07-inter-site-phone-call.png)

## How to open and explore it

1. Install **Cisco Packet Tracer 8.x**.
2. Open the `.pkt` file from this repository.
3. Click any router or switch, open the **CLI** tab and log in with the
   credentials above.
4. Useful commands:

```
show ip interface brief
show ip ospf neighbor
show ip route ospf
show ip nat translations
show access-lists
show vlan brief
show interfaces trunk
show port-security
show ephone
```

## Limitations and future work

- One shared password is used for the lab. A real deployment would use
  unique credentials per role, and RADIUS or TACACS+.
- There is no redundancy: each site has a single router and switch.
- The WAN is simulated by one switch. A real network would use leased lines
  or MPLS with a VPN between sites.
- A dedicated firewall appliance, centralised logging and monitoring would be
  added in production.
- DHCP snooping was not used because it stopped DHCP replies reaching the
  lobby laptops in Packet Tracer.
- SSH to `R-BFN` was not working in the final build, so it is managed from
  the console. This is a known open item.

## Skills demonstrated

VLANs and trunking, inter-VLAN routing, OSPF with authentication, NAT, DHCP,
ACLs, SSH and AAA, port security, spanning tree protection, WPA2 wireless,
Cisco CME telephony, network documentation, testing and troubleshooting.

## Author

**Katlego Morwamohube**
Diploma in Computer Networking, Central University of Technology
Cisco certificates: Network Security, Ethical Hacker, Introduction to
Cybersecurity, IT Essentials: PC Hardware and Software
