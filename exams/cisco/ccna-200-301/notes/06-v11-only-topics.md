# 06 - v1.1-only topics (until February 2, 2027)

**Read this only if you sit the CCNA on or before February 2, 2027.** It covers what the v1.1 exam topics list and the v2.0 exam topics do not. If you take v2.0, skip it for now: useful networking knowledge, lower exam priority.

Topic numbers below are **v1.1** numbers.

**[📖 CCNA v1.1 exam topics (PDF)](https://learningcontent.cisco.com/documents/marketing/exam-topics/200-301-CCNA-v1.1.pdf)** - the official v1.1 list

---

## Network Fundamentals (v1.1 Domain 1, 20%)

### 1.1 Components

| Component | Role |
|---|---|
| Router | Connects networks, forwards by IP address |
| Layer 2 switch | Forwards by MAC address inside a VLAN |
| Layer 3 switch | Does both, in hardware |
| Next-generation firewall | Stateful filtering plus application awareness, user identity and intrusion prevention |
| IPS | Sits in the path and **blocks** attacks. An IDS only watches and alerts |
| Access point | Bridges Wi-Fi to the wire |
| Controller | Configures and watches many devices from one place |
| Endpoint | The user's device: PC, phone, printer, camera |
| Server | Provides a service to endpoints, such as DNS, DHCP or files |
| PoE | Power and data on one cable |

### 1.2 Topology architectures

| Design | Shape | Use |
|---|---|---|
| Three-tier | Access, distribution, core | Large campus |
| Two-tier (collapsed core) | Access, and one combined core and distribution layer | Small and medium campus |
| Spine-leaf | Every leaf connects to every spine. Leaves do not connect to leaves, nor spines to spines | Data center. Every server is the same number of hops from every other |
| SOHO | One box is router, switch, firewall and AP | Home, small office |
| WAN | Leased line, MPLS, internet VPN | Joining sites |
| Cloud | Someone else's data center, reached over the internet, a VPN or a private link | On demand |

### 1.3 Shared media and point-to-point

On **shared media** (an old hub, or Wi-Fi) everyone uses the same medium and only one device sends at a time, so Ethernet hubs run half duplex with CSMA/CD and collisions are normal. A **point-to-point** link, such as a PC to a switch port, has one device at each end and runs full duplex with no collisions. Cable types are in [notes 01](01-network-fundamentals.md).

### 1.5 TCP compared to UDP

| | TCP | UDP |
|---|---|---|
| Connection | SYN, SYN-ACK, ACK first | None |
| Lost data | Sent again | The application's problem |
| Order | Kept | Not kept |
| Flow control | Yes, with the window | No |
| Header | 20 bytes or more | 8 bytes |
| Used by | HTTP, SSH, SMTP, BGP | DNS queries, DHCP, SNMP, syslog, voice, TFTP |

### 1.9 IPv6 address types

| Type | Delivered to | Range |
|---|---|---|
| Global unicast | One host, on the internet | `2000::/3` |
| Unique local | One host, inside the company | `fc00::/7` |
| Link-local | One host, this link only | `fe80::/10` |
| Multicast | Every member of a group | `ff00::/8`. `ff02::1` all nodes, `ff02::2` all routers |
| Anycast | The **nearest** of several hosts sharing one address | Looks like unicast. Marked with the `anycast` keyword on IOS |

IPv6 has **no broadcast**.

### 1.11 SSID

The **SSID** is the network's name. Each AP radio sends it with its own MAC-style **BSSID**, and many APs can offer the same SSID so clients can roam. Hiding the SSID is not security: clients still reveal the name when they connect.

### 1.12 VRFs

A VRF is a separate routing table inside one router. Two customers can both use 10.0.0.0/8 on the same device and never meet. It does for routing what VLANs do for switching. Look inside one with `show ip route vrf NAME`.

### 1.13 Switching concepts

- **Learn:** read the **source** MAC of each frame and note the port.
- **Forward:** look up the **destination** MAC and send the frame to that port only.
- **Flood:** unknown unicast, broadcast and multicast go to every port in the VLAN except the one it came in on.
- **Age:** an entry not heard from for 300 seconds is removed.

---

## Network Access (v1.1 Domain 2, 20%)

### 2.5 BPDU filter

BPDU filter stops a port sending and receiving BPDUs. Configured **on an interface**, it turns spanning tree off there, and a loop goes unnoticed. Configured **globally** with PortFast, a port that receives a BPDU drops both settings and takes part in spanning tree normally. BPDU guard is the safer choice on edge ports.

### 2.6 Wireless architectures and AP modes

| Architecture | Control |
|---|---|
| Autonomous | Each AP is configured alone |
| Split-MAC with a controller (WLC) | The AP handles real-time radio work. The WLC handles authentication, roaming and policy. CAPWAP joins them: UDP 5246 control, 5247 data |
| Cloud-managed | The AP talks to a cloud dashboard |

| AP mode | Purpose |
|---|---|
| Local | Default. Serves clients, tunnels their traffic to the WLC |
| FlexConnect | Switches traffic at the branch, and keeps working if the WLC is lost |
| Monitor | Scans only |
| Sniffer | Captures frames for analysis |
| Rogue detector | Watches the wire for rogue devices |
| Bridge / mesh | Links APs by radio |
| SE-Connect | Spectrum analysis |

### 2.7 WLAN connections

Local-mode AP: access port. FlexConnect AP: trunk. WLC: trunk, usually a **LAG** (an EtherChannel). On older AireOS controllers the LAG uses mode `on`, because they do not speak LACP.

### 2.8 Management access

| Method | Encrypted | Port |
|---|---|---|
| Console | Local cable | n/a |
| Telnet | No | TCP 23 |
| SSH | Yes | TCP 22 |
| HTTP / HTTPS | No / yes | TCP 80 / 443 |
| TACACS+ / RADIUS | Login checks, not a way in | TCP 49 / UDP 1812 |

### 2.9 and 5.10 WLAN in the controller GUI

The order is always: create the **interface** (VLAN), create the **WLAN** (profile name and SSID), map the WLAN to the interface, set **security**, set **QoS**, and **enable** it.

- **Security, Layer 2 tab:** WPA2 policy, AES, then PSK and the key. A PSK is 8 to 63 ASCII characters, or 64 hex.
- **QoS profiles:** Platinum for voice, Gold for video, Silver for best effort (the default), Bronze for background.
- **Advanced tab:** client exclusion, peer-to-peer blocking, session timeout, FlexConnect local switching.
- The usual fault is a WLAN that was never enabled, or is mapped to the wrong interface.

---

## IP Services (v1.1 Domain 4, 10%)

### 4.2 NTP

```
ntp server 10.10.50.5 prefer
ntp server 10.10.50.6
! Act as a source for others, if no better clock exists
ntp master 5
```

- **Stratum** is the distance from a reference clock. Lower is better, and 16 means not synchronized.
- `show ntp associations`: a `*` marks the chosen server. `show ntp status` says "Clock is synchronized".
- Synchronizing can take minutes. NTP uses UDP 123 and UTC, so set `clock timezone` for local display.
- NTP matters because logs from different devices are useless together if their clocks disagree, and certificates fail on a wrong date.

### 4.7 QoS per-hop behavior

| Step | Job |
|---|---|
| Classification | Recognize the traffic: ACL, NBAR, or an existing mark |
| Marking | Write a value: **DSCP** in the IP header, **CoS** in the 802.1Q tag. Do it close to the source |
| Queuing | Decide who goes next. **LLQ** gives voice a strict priority queue with a limit. CBWFQ gives classes a guaranteed share |
| Congestion avoidance | WRED drops some TCP packets early, so senders slow down before the queue fills |
| **Policing** | Above the rate: **drop** or re-mark. Can be used in or out |
| **Shaping** | Above the rate: **hold and send later**. Outbound only. Adds delay |

Values to know: voice is **EF** (46). Assured forwarding is written AFxy, where a higher x is a better class and a higher y is dropped sooner. Best effort is 0. The **trust boundary** is where you begin to believe the marks: usually the IP phone, not the PC behind it.

Voice targets: one-way delay under 150 ms, jitter under 30 ms, loss under 1 percent.

### 4.9 TFTP and FTP

| | TFTP | FTP |
|---|---|---|
| Transport | UDP 69 | TCP 21 control, 20 data |
| Login | None | Username and password, in clear text |
| Can list files | No | Yes |
| Use | Simple local copies, phones, network boot | Larger images |

```
copy tftp://10.10.50.30/image.bin flash:
ip ftp username files
ip ftp password Passw0rd
copy ftp://10.10.50.30/image.bin flash:
```

---

## Security Fundamentals (v1.1 Domain 5, 15%)

### 5.1 Key terms

| Term | Meaning | Example |
|---|---|---|
| Vulnerability | A weakness | Unpatched web server |
| Exploit | A way to use it | Code that attacks that bug |
| Threat | The chance or actor that could | An attacker scanning for it |
| Mitigation | What lowers the risk | Patch, filter, segment |

Know these attacks by description: phishing, spear phishing (one target), whaling (executives), pretexting, tailgating, denial of service, reflection and amplification, man in the middle, ARP poisoning, VLAN hopping, MAC flooding, DHCP starvation, brute force, dictionary attack.

### 5.2 and 5.4 Programs, passwords and alternatives

- **User awareness:** short regular messages to everyone. **Training:** formal lessons for a role. **Physical access control:** badges, locks, cameras.
- **Password policy:** length, complexity (mixed character types), no reuse, no sharing, a password manager, lockout after failures.
- **Factors:** something you know, something you have, something you are. Two passwords are **one** factor. A password and a phone prompt are two.
- **Certificates** prove a device's or person's identity without sending a secret. **Biometrics** cannot be changed if stolen.

### 5.8 AAA

Authentication: who are you? Authorization: what may you do? Accounting: what did you do?

### 5.9 Wireless security

| | WPA | WPA2 | WPA3 |
|---|---|---|---|
| Encryption | TKIP | AES-CCMP | AES-CCMP, or GCMP-256 in the 192-bit mode |
| Personal | PSK | PSK | **SAE** |
| Enterprise | 802.1X | 802.1X | 802.1X |
| Management frames protected | No | Optional | Required |

---

## Automation and Programmability (v1.1 Domain 6, 10%)

### 6.2 and 6.3 Controllers, planes and APIs

| Plane | Job | Examples |
|---|---|---|
| Data | Forward packets | Forwarding table lookup, NAT, ACL filtering |
| Control | Build the tables | OSPF, STP, ARP |
| Management | Administer the device | SSH, SNMP, syslog |

In software-defined networking, the control plane (or the policy that drives it) moves to a controller.

- **Northbound API:** between the controller and **applications**. Usually REST.
- **Southbound API:** between the controller and **devices**. NETCONF, RESTCONF, OpenFlow, SSH, SNMP.
- **Underlay:** the physical network, whose job is to give every device a route to every other.
- **Overlay:** virtual tunnels on top, such as VXLAN.
- **Fabric:** the underlay and overlay together, run as one system.

Cisco examples: Catalyst Center (formerly DNA Center) for campus, APIC for the ACI data center, Catalyst SD-WAN for branches, Meraki for cloud management.

### 6.4 Predictive AI and machine learning

| | Generative AI | Predictive AI |
|---|---|---|
| Output | New text, config or code | A forecast or a score |
| Network use | Draft a config, summarize an incident | "This uplink will be full in six weeks", unusual traffic detection |

Machine learning is the method under both: the system learns patterns from data and is not given rules one by one.

### 6.5 REST APIs

| Verb | CRUD | Repeating it |
|---|---|---|
| POST | Create | Creates another |
| GET | Read | Safe |
| PUT | Update, replaces the whole item | Same result |
| PATCH | Update, changes part of it | Depends |
| DELETE | Delete | Same result |

| Code | Meaning |
|---|---|
| 200, 201, 204 | OK, created, OK with no body |
| 400 | Your request is malformed |
| 401 | You are not logged in |
| 403 | You are logged in and not allowed |
| 404 | No such resource |
| 500, 503 | The server failed, or is unavailable |

Authentication types: **Basic** (username and password in Base64, which is not encryption), **bearer token**, **API key**, **OAuth**. Data is usually encoded as **JSON**, sometimes **XML** or YAML. REST is stateless: every request carries everything the server needs.

### 6.6 Ansible and Terraform

| | Ansible | Terraform |
|---|---|---|
| Main job | Configure things that exist | Create and change infrastructure |
| Language | YAML | HCL |
| Style | Tasks in order | Describe the end state |
| Agent on the device | No | No |
| Remembers what it built | No | Yes, in a state file |

### 6.7 JSON

```json
{
  "hostname": "SW1",
  "managed": true,
  "uptime_days": 41,
  "vlans": [10, 20],
  "interfaces": [
    { "name": "GigabitEthernet1/0/1", "vlan": 10 },
    { "name": "GigabitEthernet1/0/2", "vlan": null }
  ]
}
```

- `{ }` is an object, made of key and value pairs. `[ ]` is an array, an ordered list.
- Keys are strings in **double quotes**. Numbers, `true`, `false` and `null` have no quotes.
- A comma goes **between** items, never after the last one. There are no comments.
- The value at `interfaces[1].name` is `GigabitEthernet1/0/2`, because counting starts at 0.

---

## Last-week checklist for v1.1

- [ ] Write the v1.1 weights from memory, and spend your time in that order
- [ ] NTP client and server from memory
- [ ] The QoS table: policing drops, shaping delays
- [ ] One WLAN built in a controller GUI with WPA2 PSK (Packet Tracer can do this)
- [ ] REST verbs, status codes, and finding a value in JSON
- [ ] Northbound or southbound, underlay or overlay
- [ ] The v1.1 exam topics PDF, read line by line, with no line you cannot explain
