# CCNA (200-301) - 12-Week Practice Plan

This plan follows **CCNA v2.0** (first test day February 3, 2027). It assumes two to three hours a day. Go faster if you already work with switches and routers.

Two things decide the result: **subnetting speed** and **time spent typing and breaking configurations**. v2.0 puts troubleshooting first, so most weeks end with a "break it" session. Build something that works, have someone else break it, or break it yourself and come back the next day.

> **Sitting v1.1 by February 2, 2027?** Use the short plan [at the end](#short-plan-for-v11-by-february-2-2027).

---

## Lab setup (week 1, day 1)

- [ ] Install **Cisco Packet Tracer** (free with a Networking Academy account)
- [ ] Optional: **Cisco Modeling Labs**, GNS3 or EVE-NG for real IOS. You will want it in weeks 8 and 11
- [ ] Install **Wireshark**
- [ ] Build a base topology: 2 routers, 2 Layer 3 switches, 2 Layer 2 switches, 4 PCs. Save it and start each lab from a fresh copy
- [ ] Start a log: date, what broke, what you saw, what fixed it. This is your best revision material

---

## Week 1 - Interfaces, cables and subnetting

**Read:** [README](./README.md), [fact sheet](./fact-sheet.md), [notes 01](./notes/01-network-fundamentals.md) sections 1.1 to 1.3

- [ ] Two PCs and a switch: ping. Add a router: ping across it
- [ ] Force a duplex mismatch (one side `duplex full`, the other auto) and watch the counters on both sides
- [ ] Shut, unplug, and err-disable a port. Compare what `show ip interface brief` says each time
- [ ] Explain when you would pick a VM and when a container

**Every day for the whole plan:** 15 to 20 minutes of subnetting. Goal by week 4: any /20 to /30 in under 30 seconds.

---

## Week 2 - IPv6 and client troubleshooting

**Read:** notes 01, sections 1.4 and 1.6

- [ ] Configure IPv6 on two LANs with `ipv6 unicast-routing`, one address by hand and one with EUI-64
- [ ] Let a PC use SLAAC. Then remove `ipv6 unicast-routing` and note what the PC loses
- [ ] Convert five MAC addresses to EUI-64 on paper, and convert them back
- [ ] On every computer you own, find the address, gateway, DNS server and ARP table. Learn the command on all three systems

**Break it:** wrong mask, wrong gateway, wrong DNS. Name the fault from the client alone.

---

## Week 3 - DHCP and wireless

**Read:** notes 01, sections 1.5 and 1.7

- [ ] Router as DHCP server for two VLANs, with exclusions
- [ ] Move the server to another subnet and add a relay
- [ ] Use a Wi-Fi analyzer app at home: list channels, widths and signal, and find the overlap
- [ ] Write the WPA2, WPA3 and 6 GHz rules from memory

**Break it:** helper on the wrong interface, no pool for the relay's subnet, full pool, missing `default-router`.

---

## Week 4 - VLANs, trunks and edge ports

**Read:** [notes 02](./notes/02-network-access-vlans.md), sections 2.1 and 2.2

- [ ] VLANs across two switches, a trunk, an unused native VLAN
- [ ] Inter-VLAN routing twice: router-on-a-stick, then SVIs
- [ ] A phone port with a voice VLAN, an access port for a controller-based AP, a trunk for a standalone AP, a trunk for a virtualized host
- [ ] Read `show power inline` and work out what else fits in the budget

**Break it:** overwrite the allowed list, mismatch the native VLAN, delete a VLAN, take the last port in a VLAN down and look at its SVI.

---

## Week 5 - EtherChannel and Rapid PVST+

**Read:** notes 02, sections 2.1 (EtherChannel) and 2.5

- [ ] A Layer 2 LACP channel, then a Layer 3 one
- [ ] Three switches in a triangle. Predict the root, root ports and the blocked port **before** you look
- [ ] Move the root bridge with `root primary`. Then move a root **port** by changing a port cost
- [ ] PortFast, BPDU guard, root guard, loop guard: trigger each and recover

**Break it:** passive on both sides, one member in a different VLAN, a switch plugged into an edge port.

---

## Week 6 - CDP, LLDP and the troubleshooting toolkit

**Read:** notes 02, sections 2.3 and 2.4

- [ ] Draw your lab from CDP output alone, then compare it with the real topology
- [ ] Turn on LLDP and repeat
- [ ] Extended ping with a source, and with `df-bit`
- [ ] In Wireshark: capture a web page, a DNS lookup and a DHCP renewal. Then capture a connection to a closed port and to an address that does not exist, and describe the difference

**Checkpoint:** [scenarios](./scenarios.md) 1 to 8.

---

## Week 7 - Routing table and static routes

**Read:** [notes 03](./notes/03-ip-connectivity-routing.md), sections 3.1 and 3.2

- [ ] Three routers with static routes for IPv4 **and** IPv6: default, network, host
- [ ] A floating static route. Fail the primary, and watch the change
- [ ] Take ten routing tables from the internet or your lab. For each, pick five addresses and name the route used

**Break it:** missing return route, wrong mask, IPv6 link-local next hop with no interface.

---

## Week 8 - OSPFv2 and OSPFv3

**Read:** notes 03, section 3.3

- [ ] OSPFv2 on three routers, once with `network` and once per interface
- [ ] The same topology with OSPFv3. Try it on a router with no IPv4 address and no router ID
- [ ] Put four routers on one segment. Find the DR, BDR and DROTHERs, and change them
- [ ] Set a link to point-to-point on one side only. Look at the neighbor state, then at the routing table

**Break it:** area, timers, MTU, passive interface, duplicate router ID. Write down the state each one stops in.

---

## Week 9 - HSRP, VRRP, NAT and DNS

**Read:** notes 03, section 3.4, and [notes 04](./notes/04-services-security.md), sections 4.3 and 4.4

- [ ] HSRP on two switches. Fail the active one. Bring it back with and without preempt
- [ ] VRRP if your lab supports it. Compare the preempt behavior
- [ ] Static NAT, a pool, then PAT. Exhaust the pool on purpose
- [ ] Look up every record type for a domain you know with `nslookup` or `dig`

---

## Week 10 - Access, file copies, ACLs and VPN

**Read:** notes 04, sections 4.1, 4.2, 4.5 and 4.6

- [ ] SSH with local users, then AAA with TACACS+ and a local fallback. Test both a dead server and a rejected login
- [ ] Copy a config to a server with SCP and with SFTP
- [ ] Standard, extended, numbered and named ACLs. Insert a line in the middle
- [ ] Write one ACL that blocks DHCP by accident, and find out why
- [ ] Explain tunnel and transport mode aloud in under a minute

---

## Week 11 - Layer 2 security, management and AI

**Read:** notes 04, section 4.7, and [notes 05](./notes/05-automation-programmability.md)

- [ ] DHCP snooping, then DAI with one static host
- [ ] Port security in all three violation modes
- [ ] Storm control and RA guard (real IOS needed, or read the output in the notes)
- [ ] Send syslog to a server at two different levels, and see what is missing
- [ ] Install Ansible and run a `show` command against a lab device. Then push two lines and save them
- [ ] Write a prompt for a real fault, sanitized, with a persona, limits and an output format. Check the answer against your lab and find one thing wrong with it

**Checkpoint:** scenarios 9 to 16.

---

## Week 12 - Review

- [ ] Re-read the [fact sheet](./fact-sheet.md) and write the tables from memory
- [ ] [Practice questions](../../../resources/practice-questions/cisco-ccna.md), then a timed practice exam from a source that writes its own questions. **Avoid dump sites.** They break the exam agreement, and the answers are often wrong
- [ ] Read the official exam topics line by line. For each line, say what you would type or look at. Any silence is a study item
- [ ] Redo every lab in your log that took more than 15 minutes
- [ ] Book the exam at [Pearson VUE](https://www.pearsonvue.com/us/en/cisco.html)

---

## Ready when

- [ ] Any subnet from /20 to /30 in under 30 seconds
- [ ] From an empty topology to VLANs, trunks, a channel, SVIs, OSPF and PAT in about 30 minutes, without notes
- [ ] You can name the OSPF state for five different faults
- [ ] You find a fault someone else made in under 10 minutes, most of the time
- [ ] You score well on two timed practice exams in a row that you had not seen before. Cisco does not publish a pass mark, so leave yourself a margin

---

## Short plan for v1.1, by February 2, 2027

For people already part way through. Keep the seat only if you are close to ready.

| Days | Do |
|---|---|
| 1 to 3 | Read the [v1.1 exam topics](https://learningcontent.cisco.com/documents/marketing/exam-topics/200-301-CCNA-v1.1.pdf). Mark every line green, yellow or red |
| 4 to 10 | Red lines first. Start with IP Connectivity (25%): routing table, static routes, OSPFv2 |
| 11 to 16 | [notes/06](./notes/06-v11-only-topics.md): NTP, QoS, WLAN in the GUI, security concepts, REST, JSON, controllers |
| 17 to 20 | VLANs, trunks, EtherChannel, STP, ACLs, NAT by hand |
| 21 onward | Timed practice exams, then only your weak topics |

**Decision point:** two weeks before your seat, take a timed practice exam. If it goes badly, move to v2.0. Check Pearson VUE's rescheduling rules before the date, because late changes can cost the fee.

On v1.1 you can skip OSPFv3, storm control, RA guard, SFTP and SCP setup, agentic AI, and prompts.
