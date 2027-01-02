---
last-updated: 2027-01-02
---

# CCNA (200-301) - Fact Sheet

## Quick Reference

**Exam Code:** 200-301
**Version:** v2.0, from February 3, 2027 (last v1.1 test day: February 2, 2027)
**Duration:** 120 minutes
**Format:** Performance-based questions, multiple choice, drag-and-drop
**Question count and passing score:** not published by Cisco
**Cost:** $300 USD
**Validity:** 3 years

**[📖 CCNA v2.0 exam topics (PDF)](https://learningcontent.cisco.com/documents/marketing/exam-topics/200-301_CCNA_v2.0_Exam_Topics_PDF.pdf)** - official topic list
**[📖 CCNA v2.0 exam page](https://learningnetwork.cisco.com/s/ccna-v2-exam-topics)** - price, languages, question types

---

## Domain Weights (v2.0)

| Domain | Weight |
|---|---|
| 1.0 Network Infrastructure and Connectivity | 25% |
| 2.0 Switching and Network Access | 25% |
| 3.0 IP Routing | 20% |
| 4.0 Network Services and Security | 20% |
| 5.0 AI, and Network Operations and Management | 10% |

**Sitting v1.1 by February 2, 2027?** Its weights are Network Fundamentals 20%, Network Access 20%, IP Connectivity 25%, IP Services 10%, Security Fundamentals 15%, Automation and Programmability 10%. Everything on this sheet helps, and [notes/06-v11-only-topics.md](notes/06-v11-only-topics.md) adds what v1.1 lists and v2.0 does not.

---

## Interface faults at a glance

| What you see | Most likely cause |
|---|---|
| `down/down`, notconnect | No cable, wrong cable, far end off, fiber strands swapped, speed mismatch |
| `administratively down` | `shutdown` is configured |
| `down/down (err-disabled)` | BPDU guard, port security, storm control shutdown, and others: `show interfaces status err-disabled` |
| Late collisions on this side | This side is half duplex and the other is full, or the copper run is too long |
| CRC or FCS errors, runts on this side | This side is full duplex and the other is half; or a bad cable, interference, a dirty fiber |
| Input errors climb, duplex matches | Cable, connector, transceiver or electrical noise |
| Rx power below the low threshold | Dirty or bent fiber, too long a run, wrong transceiver |
| Giants | MTU larger than this interface expects |

Copper Ethernet (Cat 5e and up) runs to 100 m. Multimode fiber covers a building or a campus; single-mode covers kilometers. The transceiver type sets the real limit, and both ends must match in wavelength and fiber type.

---

## Common Port Numbers

| Port | Protocol |
|---|---|
| TCP 20/21 | FTP (data/control) |
| TCP 22 | SSH, SCP, SFTP |
| TCP 23 | Telnet |
| TCP 25 | SMTP |
| TCP 49 | TACACS+ |
| UDP/TCP 53 | DNS |
| UDP 67/68 | DHCP (server/client) |
| UDP 69 | TFTP |
| TCP 80 / 443 | HTTP / HTTPS |
| UDP 123 | NTP |
| UDP 161/162 | SNMP polls / traps and informs |
| UDP 500 / 4500 | IKE / IPsec NAT traversal |
| UDP 514 | Syslog |
| UDP 1812/1813 | RADIUS authentication / accounting |
| UDP 5246/5247 | CAPWAP control / data |

IP protocol numbers, which are not ports: ICMP 1, TCP 6, UDP 17, ESP 50, AH 51, OSPF 89, VRRP 112.

---

## IPv4 Subnetting

| CIDR | Mask | Usable hosts | Wildcard |
|---|---|---:|---|
| /16 | 255.255.0.0 | 65534 | 0.0.255.255 |
| /20 | 255.255.240.0 | 4094 | 0.0.15.255 |
| /21 | 255.255.248.0 | 2046 | 0.0.7.255 |
| /22 | 255.255.252.0 | 1022 | 0.0.3.255 |
| /23 | 255.255.254.0 | 510 | 0.0.1.255 |
| /24 | 255.255.255.0 | 254 | 0.0.0.255 |
| /25 | 255.255.255.128 | 126 | 0.0.0.127 |
| /26 | 255.255.255.192 | 62 | 0.0.0.63 |
| /27 | 255.255.255.224 | 30 | 0.0.0.31 |
| /28 | 255.255.255.240 | 14 | 0.0.0.15 |
| /29 | 255.255.255.248 | 6 | 0.0.0.7 |
| /30 | 255.255.255.252 | 2 | 0.0.0.3 |
| /31 | 255.255.255.254 | 2 (point-to-point only) | 0.0.0.1 |
| /32 | 255.255.255.255 | one address (host route) | 0.0.0.0 |

**Block size** = 256 minus the interesting octet of the mask. Count up in blocks from 0 to find the subnet; the broadcast is one less than the next block.

| Range | Use |
|---|---|
| 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 | Private (RFC 1918). 172.16.0.0/12 ends at 172.31.255.255 |
| 127.0.0.0/8 | Loopback |
| 169.254.0.0/16 | Link-local. A client showing this did not get a DHCP lease |
| 224.0.0.0/4 | Multicast |

---

## IPv6

| Type | Prefix |
|---|---|
| Global unicast | `2000::/3` |
| Unique local | `fc00::/7` (in practice `fd00::/8`) |
| Link-local | `fe80::/10` |
| Multicast | `ff00::/8` |
| Loopback / unspecified | `::1/128` / `::/128` |

- LANs use **/64**. SLAAC does not work on any other length.
- **Modified EUI-64**: split the MAC in half, insert `fffe`, flip the seventh bit. `0050.56aa.bb01` becomes `0250:56ff:feaa:bb01`.
- `ipv6 unicast-routing` is off by default. Without it a router forwards no IPv6 and sends no router advertisements.

---

## Switching

| Fact | Value |
|---|---|
| Normal VLANs | 1 to 1005 (1002 to 1005 reserved); extended 1006 to 4094 |
| Default native VLAN | 1, and it must match on both ends |
| LACP modes | active/active or active/passive form a channel; passive/passive does not |
| `show etherchannel summary` flags | `SU` Layer 2 in use, `RU` Layer 3 in use, `SD` or `RD` down, `P` bundled, `I` stand-alone (no LACP partner), `s` suspended |
| CDP | On by default on most Cisco devices; hello 60 s, hold 180 s |
| LLDP | Off by default on IOS (`lldp run`); hello 30 s, hold 120 s |

### Rapid PVST+

| Item | Value |
|---|---|
| States | Discarding, learning, forwarding |
| Roles | Root, designated, alternate, backup |
| Default priority | 32768 plus the VLAN number; changes in steps of 4096 |
| `root primary` / `root secondary` | 24576 (or lower if needed to win) / 28672 |
| Root port choice | Lowest root path cost, then lowest sender bridge ID, then lowest sender port ID |

| Link | Short cost | Long cost |
|---|---:|---:|
| 100 Mbps | 19 | 200000 |
| 1 Gbps | 4 | 20000 |
| 10 Gbps | 2 | 2000 |

Older switches default to short costs, many newer Catalysts to long. `show spanning-tree summary` tells you which.

| Guard | Put it on | When it trips |
|---|---|---|
| BPDU guard | Edge ports | Any BPDU arrives: port goes err-disabled |
| Root guard | Designated ports facing switches that must never be root | A better BPDU arrives: root-inconsistent, recovers by itself |
| Loop guard | Root and alternate ports | BPDUs stop arriving: loop-inconsistent, recovers by itself |

---

## Routing

**Order of decision:** longest prefix match, then lowest administrative distance, then lowest metric. Distance and metric only compare routes to the **same** prefix and length.

| Source | AD | Code |
|---|---:|---|
| Connected / local | 0 | C / L |
| Static | 1 | S |
| eBGP | 20 | B |
| EIGRP internal | 90 | D |
| OSPF | 110 | O |
| IS-IS | 115 | i |
| RIP | 120 | R |
| EIGRP external | 170 | D EX |
| iBGP | 200 | B |
| Never used | 255 | |

In `O 10.1.1.0/24 [110/3] via 10.0.0.2`, 110 is the distance and 3 is the metric.

### OSPF

| Item | Value |
|---|---|
| Cost | Reference bandwidth (100 Mbps by default) divided by interface bandwidth, minimum 1 |
| Hello / dead | 10 / 40 s on broadcast and point-to-point |
| Router ID | Configured, else highest loopback IPv4, else highest active interface IPv4 |
| DR election | Highest priority (default 1, 0 never), then highest router ID. No preemption |
| Must match | Area, hello and dead timers, subnet and mask (OSPFv2 broadcast), stub flag, authentication, MTU |
| Groups | 224.0.0.5 and 224.0.0.6; `ff02::5` and `ff02::6` |

| Stuck state | Look at |
|---|---|
| No neighbor | Passive interface, area, timers, subnet, ACL, wrong `network` line |
| Init | Hellos are one-way |
| 2-Way | Normal between two DROTHERs |
| Exstart or Exchange | MTU mismatch |
| Full, no routes | Network type mismatch, or nothing advertised |

### First hop redundancy

| | HSRP | VRRP |
|---|---|---|
| Standard | Cisco | Open |
| Roles | Active, standby | Master, backup |
| Default priority | 100 | 100 (255 if it owns the virtual IP) |
| Preempt by default | **No** | **Yes** |
| Group address | 224.0.0.2 (v1), 224.0.0.102 (v2) | 224.0.0.18 |
| Virtual MAC (IPv4) | `0000.0c07.acXX` (v1), `0000.0c9f.fXXX` (v2) | `0000.5e00.01XX` |

---

## Services and Security

| Topic | Remember |
|---|---|
| AAA method lists | The next method is tried only when a server does not answer. A reject is final |
| TACACS+ / RADIUS | TCP 49, full body encrypted, separate authorization / UDP 1812 and 1813, only the password hidden |
| NAT terms | Inside local = the host's own address. Inside global = what the internet sees |
| Standard ACL | 1 to 99 and 1300 to 1999, source only, place near the destination |
| Extended ACL | 100 to 199 and 2000 to 2699, place near the source |
| Every ACL | First match wins, and an unmatched packet is denied |
| IPsec | ESP encrypts (protocol 50). AH only authenticates (51). Tunnel mode wraps the whole packet |
| Port security default | Maximum 1 MAC address, violation mode `shutdown` |
| DHCP snooping | Every port is untrusted until you trust the uplink |
| DAI | Checks ARP against the snooping table. Static hosts need an ARP ACL or a trusted port |
| Storm control default | Drops the excess and keeps the port up |
| RA guard | Blocks router advertisements from ports that should only have hosts |

### DNS records

| Record | Holds | Record | Holds |
|---|---|---|---|
| A | Name to IPv4 | MX | Mail servers, lowest preference first |
| AAAA | Name to IPv6 | NS | Name servers for a zone |
| CNAME | Alias to another name | PTR | Address to name |

---

## Operations

### Syslog severities

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| Emergency | Alert | Critical | Error | Warning | Notification | Informational | Debug |

Lower is worse. `logging trap warnings` sends 0 to 4. In `%LINEPROTO-5-UPDOWN`, LINEPROTO is the facility, 5 the severity and UPDOWN the mnemonic.

### SNMP

The manager sends Get, GetNext, GetBulk and Set to UDP 161. The agent sends Trap (no reply) and Inform (acknowledged) to UDP 162. Only v3 adds authentication and encryption.

### Management approaches

| Approach | Where you make the change |
|---|---|
| Device-based | On each box, over the CLI or its web page |
| Controller-based | Once on a controller that pushes to the devices |
| Cloud-based | In a vendor's cloud dashboard |
| Automation-based | In scripts and playbooks, such as Ansible |
| Infrastructure as code | In version-controlled files that describe the wanted state |

---

## Commands worth knowing cold

```
show ip interface brief              show ipv6 interface brief
show interfaces gi1/0/1              show interfaces status
show interfaces trunk                show interfaces gi1/0/1 switchport
show vlan brief                      show mac address-table
show etherchannel summary            show spanning-tree vlan 10
show cdp neighbors detail            show lldp neighbors detail
show power inline                    show interfaces transceiver detail
show ip route                        show ipv6 route
show ip ospf neighbor                show ipv6 ospf neighbor
show ip ospf interface brief         show standby brief
show vrrp brief                      show ip dhcp binding
show ip nat translations             show access-lists
show ip dhcp snooping binding        show ip arp inspection
show port-security interface gi1/0/1 show storm-control
show logging                         show running-config | section ospf
```
