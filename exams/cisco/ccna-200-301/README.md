# Cisco Certified Network Associate (CCNA) - 200-301

## Overview

The CCNA (200-301) is Cisco's associate-level networking certification. It covers the day-to-day work of a network engineer: cabling and addressing, switching, routing, network services, security on the access layer, and how networks are now managed with automation and AI.

**This guide follows CCNA v2.0**, the version you take from **February 3, 2027**. The exam code stays 200-301. If you have a seat on or before **February 2, 2027**, you are taking v1.1: read [Sitting v1.1 by February 2, 2027?](#sitting-v11-by-february-2-2027) first.

v2.0 moves the exam from describing things to fixing them. Many topic lines now start with "troubleshoot", "diagnose" or "interpret", and Cisco's exam description says you may be asked to evaluate output and recommendations from agentic AI and digital network assistants.

---

## Quick Reference

| Detail | Info |
|---|---|
| **Exam Code** | 200-301 (CCNA) |
| **Full Name** | Implementing and Administering Cisco Solutions (200-301 CCNA) v2.0 |
| **Provider** | Cisco |
| **Format** | Performance-based questions, multiple choice, drag-and-drop |
| **Duration** | 120 minutes |
| **Questions** | Not published by Cisco |
| **Passing Score** | Not published by Cisco |
| **Cost** | $300 USD, or Cisco Learning Credits |
| **Languages** | English, Japanese |
| **Validity** | 3 years |
| **First v2.0 test day** | February 3, 2027 |
| **Last v1.1 test day** | February 2, 2027 |
| **Prerequisites** | None formally |

Any question count or passing score you see elsewhere is an estimate. Plan around the 120 minutes, which Cisco does publish.

- **[📖 CCNA v2.0 exam topics (PDF)](https://learningcontent.cisco.com/documents/marketing/exam-topics/200-301_CCNA_v2.0_Exam_Topics_PDF.pdf)** - the official list this guide is built on
- **[📖 CCNA v2.0 exam topics (Learning Network)](https://learningnetwork.cisco.com/s/ccna-v2-exam-topics)** - first test day, price, languages and question types
- **[📖 Get certified before the CCNA refresh](https://blogs.cisco.com/learning/stay-on-track-get-certified-before-the-ccna-refresh)** - Cisco's dates for both versions

---

## Exam Domains (v2.0)

| # | Domain | Weight | Notes |
|---|---|---|---|
| 1 | Network Infrastructure and Connectivity | 25% | [notes/01](notes/01-network-fundamentals.md) |
| 2 | Switching and Network Access | 25% | [notes/02](notes/02-network-access-vlans.md) |
| 3 | IP Routing | 20% | [notes/03](notes/03-ip-connectivity-routing.md) |
| 4 | Network Services and Security | 20% | [notes/04](notes/04-services-security.md) |
| 5 | AI, and Network Operations and Management | 10% | [notes/05](notes/05-automation-programmability.md) |

Half the exam is domains 1 and 2. Get fast at reading `show interfaces`, `show interfaces trunk`, `show etherchannel summary` and `show spanning-tree`, and at subnetting, before you polish anything else.

---

## What changed from v1.1

| v1.1 domain | Weight | v2.0 domain | Weight |
|---|---|---|---|
| 1. Network Fundamentals | 20% | 1. Network Infrastructure and Connectivity | 25% |
| 2. Network Access | 20% | 2. Switching and Network Access | 25% |
| 3. IP Connectivity | 25% | 3. IP Routing | 20% |
| 4. IP Services | 10% | 4. Network Services and Security (one domain) | 20% |
| 5. Security Fundamentals | 15% | (merged into 4) | |
| 6. Automation and Programmability | 10% | 5. AI, and Network Operations and Management | 10% |

### New or deeper in v2.0

- Fiber signal levels, distance and pinouts as faults to diagnose
- Troubleshooting Windows, macOS and Linux clients, wired and wireless
- A router as DHCP **server**, not only client and relay
- Switch ports for specific devices: APs, phones, virtualized hosts, network appliances
- Checking network documentation against CDP and LLDP output
- Reading packet capture output and logs
- **OSPFv3** configuration next to OSPFv2
- Reading HSRP **and** VRRP status
- Moving config and software files with **SFTP and SCP**
- Diagnosing DNS records: A, AAAA, CNAME, MX, NS, PTR
- **Storm control** and **RA guard**
- Agentic AI in network operations, and choosing a good prompt for generative AI
- Comparing device-, cloud-, controller- and automation-based management, and infrastructure as code
- **Using** Ansible to run commands, where v1.1 only asked you to recognize it

### No longer listed in v2.0

- Network component roles, topology architectures (two-tier, three-tier, spine-leaf), TCP compared to UDP, VRFs, and MAC learning as its own topic
- NTP configuration, QoS per-hop behavior, TFTP and FTP
- Cisco wireless architectures, AP modes, and WLAN setup in the controller GUI
- Security program elements and password policy as their own topics
- Overlay, underlay and fabric; northbound and southbound APIs; REST API details; JSON; Terraform
- BPDU filter; anycast and multicast IPv6 address types by name

Cisco states that related topics may still appear on any exam, so "not listed" means lower priority, not impossible. You still need TCP and UDP to read a packet capture or write an ACL.

---

## Sitting v1.1 by February 2, 2027?

Cisco's last test day for v1.1 is **February 2, 2027**. A v1.1 pass is a full CCNA; the version is not a lesser one.

**Use this guide like this:**

1. Study notes 01 to 05. Nearly all of it is on v1.1 too, apart from the items marked "v2.0 only" below.
2. Then study [notes/06-v11-only-topics.md](notes/06-v11-only-topics.md). It collects what v1.1 lists and v2.0 dropped.
3. Use the v1.1 weights: Network Fundamentals 20%, Network Access 20%, IP Connectivity 25%, IP Services 10%, Security Fundamentals 15%, Automation and Programmability 10%.

**Safe to skip for v1.1 (v2.0 only):** OSPFv3 configuration, RA guard, storm control, the SFTP and SCP setup, agentic AI and prompt choice, VRRP output, and the packet capture drills.

**Not sure you will be ready?** Work back from the date. If your practice results are not where you want them about two weeks before your seat, move to v2.0 and carry on. Most of what you learned carries over.

**[📖 CCNA v1.1 exam topics (PDF)](https://learningcontent.cisco.com/documents/marketing/exam-topics/200-301-CCNA-v1.1.pdf)** - the official v1.1 list

---

## Who Should Take This

- People starting in networking, help desk, or a network operations center
- System administrators and cloud engineers who want to understand the network under their workloads
- Anyone aiming at CCNP, or at the networking specialty exams from the cloud providers

---

## Study Path

Plan on roughly 12 weeks at two to three hours a day if networking is new to you, and less if you already work with switches and routers.

- [ ] [Fact sheet](fact-sheet.md): the tables to memorize
- [ ] [Notes](notes/): one file per domain
- [ ] [Practice plan](practice-plan.md): week by week, with labs
- [ ] [Scenarios](scenarios.md): hands-on configuration and troubleshooting tasks
- [ ] [Practice questions](../../../resources/practice-questions/cisco-ccna.md): 25 scenario questions

### Lab options

| Tool | Cost | Good for |
|---|---|---|
| **Cisco Packet Tracer** | Free with a Cisco Networking Academy account | Most of domains 2, 3 and 4. It simulates IOS, so some commands are missing |
| **Cisco Modeling Labs (CML)** | Paid, with a free tier that has limits | Real IOS images, packet capture, Ansible against a real CLI |
| **GNS3 or EVE-NG** | Free software; you supply the images | Same as CML if you have licensed images |
| **Used Catalyst switch** | Varies | PoE, real cabling faults, fiber optics |

Wireshark and Ansible are both free. Use them: v2.0 names packet captures and Ansible directly.

---

## Exam Tips

1. **Subnet fast.** Addressing sits under troubleshooting, routing, ACL, NAT and OSPF questions alike.
2. **Read output from the top.** Most troubleshooting questions are answered by one line of a `show` command. Find the line that is wrong before reading the choices.
3. **Name the layer.** Interface down is layer 1 or 2. Interface up with no reachability is addressing, VLAN, routing or an ACL.
4. **Know the defaults.** HSRP does not preempt by default and VRRP does. Port security shuts the port by default. Storm control only drops traffic by default. LLDP is off by default.
5. **Check AI advice like a colleague's.** If a question shows a recommendation from an assistant, compare it with the output given. The evidence wins.
6. **Practice the commands by hand.** Performance-based questions need you to type configuration, not recognize it.

---

## Related Certifications

- **[CCNP Enterprise ENCOR (350-401)](../ccnp-enterprise-encor-350-401/)** - the next step in the Cisco track
- **[CompTIA Network+](../../comptia/network-plus/)** - vendor-neutral, broader and lighter on configuration
- **[AWS Advanced Networking](../../aws/)** and **[Azure AZ-700](../../azure/az-700/)** - the same protocols applied in the cloud

---

## Companion Materials in This Repo

- **[Networking deep dives](../../../resources/networking-deep-dives/)** - hybrid connectivity, multi-cloud networking, DNS, load balancing
- **[GCP Cloud Network Engineer](../../gcp/cloud-network-engineer/)** - the Google Cloud counterpart
