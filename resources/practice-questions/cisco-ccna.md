# Cisco CCNA (200-301) - Practice Questions

25 original scenario questions for CCNA **v2.0** (first test day February 3, 2027), spread by the v2.0 domain weights: 6, 6, 5, 5 and 3.

> **Cert page:** [exams/cisco/ccna-200-301/](../../exams/cisco/ccna-200-301/)

**Sitting v1.1 by February 2, 2027?** Most of these still help. Skip questions 16 (OSPFv3) and 23 (prompts), and add the topics in [notes/06](../../exams/cisco/ccna-200-301/notes/06-v11-only-topics.md).

Cover the choices and answer from the scenario first. Then check that you can say why each other choice is wrong.

---

## Domain 1: Network Infrastructure and Connectivity

### Question 1
**Scenario:** A switch port to a printer server is up. The switch counts thousands of CRC errors and runts, while the server's network card reports late collisions. What is the fault?

A. A broken transmit pair in the cable between the switch and the server
B. A speed mismatch, with the switch at 1 Gbps and the server at 100 Mbps
C. An MTU mismatch, with the server sending frames that are too large
D. A duplex mismatch, with the switch at full duplex and the server at half

<details>
<summary>Answer</summary>

**Correct: D**

**Why:** Late collisions appear on the half-duplex side, and CRC errors and runts on the full-duplex side. A speed mismatch or a broken transmit pair would keep the link down. Oversized frames would count as giants.
</details>

### Question 2
**Scenario:** A technician gives a PC the address 10.60.14.200 with the mask 255.255.255.192 and the gateway 10.60.14.129. It reaches nothing outside its subnet. What is wrong?

A. The gateway is in a different subnet from the PC's address
B. The PC's address is the broadcast address of its subnet
C. The address range 10.60.14.0 cannot be used on a PC
D. The mask leaves too few host addresses for a gateway

<details>
<summary>Answer</summary>

**Correct: A**

**Why:** A /26 has a block size of 64, so 10.60.14.200 is in 10.60.14.192 to .255, and 10.60.14.129 is in the block before it. The PC cannot ARP for a gateway outside its own subnet. The broadcast is .255, and a /26 has 62 usable addresses.
</details>

### Question 3
**Scenario:** Laptops on a new IPv6 VLAN have only fe80:: addresses. The router interface is up with 2001:db8:77:1::1/64. What is the most likely missing command?

A. `ip helper-address` on the router's LAN interface
B. `ipv6 address autoconfig` on the router's LAN interface
C. `ipv6 enable` on each of the access switch ports
D. `ipv6 unicast-routing` in global configuration

<details>
<summary>Answer</summary>

**Correct: D**

**Why:** Without `ipv6 unicast-routing`, the router sends no router advertisements, so clients never learn a prefix. `autoconfig` would make the router a client, and `ip helper-address` is for IPv4 broadcasts.
</details>

### Question 4
**Scenario:** A warehouse has three 2.4 GHz access points on channels 1, 4 and 8. Throughput is poor everywhere, though signal is strong. What is the best change?

A. Widen the channels from 20 MHz to 40 MHz on each
B. Move the access points to channels 1, 6 and 11
C. Put all three access points on channel 6 together
D. Raise the transmit power on all three access points

<details>
<summary>Answer</summary>

**Correct: B**

**Why:** Channels 1, 4 and 8 partly overlap, which causes adjacent-channel interference. 1, 6 and 11 do not overlap. More power raises the interference, one shared channel makes the APs take turns, and 40 MHz leaves even less room in this band.
</details>

### Question 5
**Scenario:** A Linux host can ping other hosts on its LAN but not 198.51.100.10. `ip route` prints only `10.8.4.0/24 dev eth0 proto kernel scope link src 10.8.4.31`. What is missing?

A. An ARP entry for the host 198.51.100.10
B. A DNS server entry for the outside address
C. A second network interface for outside traffic
D. A default route through the LAN's router

<details>
<summary>Answer</summary>

**Correct: D**

**Why:** The only route is the connected one, so the kernel has nowhere to send other destinations. A working setup also shows `default via <router>`. DNS is not involved when you ping an address, and the host ARPs for its gateway, not for remote hosts.
</details>

### Question 6
**Scenario:** VLAN 70 clients get no DHCP lease. The relay is set up on the VLAN 70 interface, 10.70.0.1/24. On the server, discover messages are being counted but no offers are sent. What should you check first?

A. That a pool exists for 10.70.0.0/24 and has free addresses
B. That clients can reach the server's address by ping
C. That the relay address is on the server-facing interface
D. That the VLAN 70 switch ports have PortFast turned on

<details>
<summary>Answer</summary>

**Correct: A**

**Why:** The discovers arrive, so the relay works. The server chooses a pool by the relay's address, 10.70.0.1. If no pool covers it, or the pool is full, no offer is sent. Clients have no address yet, so they cannot ping.
</details>

---

## Domain 2: Switching and Network Access

### Question 7
**Scenario:** You need a switch port for an IP phone with a PC plugged into it. Data uses VLAN 110 and voice uses VLAN 210. Which configuration is right?

A. A trunk port that allows only the VLANs 110 and 210
B. An access port with access VLAN 210 and voice VLAN 110
C. A trunk port with native VLAN 210 and VLAN 110 allowed
D. An access port with access VLAN 110 and voice VLAN 210

<details>
<summary>Answer</summary>

**Correct: D**

**Why:** The PC sends untagged frames into the access VLAN. The phone learns the voice VLAN over CDP or LLDP-MED and tags its own frames. This stays an access port, so no trunk is needed.
</details>

### Question 8
**Scenario:** `show etherchannel summary` lists Po5(SD) with both member ports marked (I). Both switches use `channel-group 5 mode passive`. What fixes it?

A. Raise the LACP priority on both sides
B. Change exactly one side to `mode on`
C. Change at least one side to `mode active`
D. Add `no switchport` to the port channel

<details>
<summary>Answer</summary>

**Correct: C**

**Why:** Two passive sides both wait, so LACP never starts. One active side is enough. `on` does not speak LACP and would not form with a passive partner. `no switchport` changes the layer, not the negotiation.
</details>

### Question 9
**Scenario:** Interface Vlan80 shows `up/down`. VLAN 80 exists and the interface is not shut down. Hosts in VLAN 80 are all unplugged, and no trunk carries the VLAN. What is happening?

A. An SVI needs `ip routing` to be turned on before its line comes up
B. An SVI needs at least one active port in its VLAN before it comes up
C. An SVI needs a native VLAN to be set before its protocol comes up
D. An SVI needs an address from DHCP before its protocol can come up

<details>
<summary>Answer</summary>

**Correct: B**

**Why:** The line protocol of an SVI follows the ports in its VLAN. Plug in a host, or allow the VLAN on a trunk that is up, and it comes up. `ip routing` affects forwarding between VLANs, not the interface state.
</details>

### Question 10
**Scenario:** An access switch has one CDP neighbor on Gi1/0/48, listed as CORE-2 with port ID Gig 1/0/9. The network diagram shows that link going to CORE-1 port Gi1/0/9. What should you do?

A. Trust the diagram, because CDP sees only remote devices
B. Turn CDP off, because it is reporting a stale neighbor
C. Check from CORE-2 as well, then correct the diagram
D. Move the cable at once so that it matches the diagram

<details>
<summary>Answer</summary>

**Correct: C**

**Why:** CDP reports directly connected devices, so the evidence says the diagram is wrong. Confirm from the other end before you change a document or a cable. Moving a live cable to match a drawing risks an outage.
</details>

### Question 11
**Scenario:** Switch D has two paths to the root. Path one is a single 100 Mbps link. Path two is three 1 Gbps links in a row. With short path costs (100 Mbps = 19, 1 Gbps = 4), which port becomes the root port?

A. The port on path one, because it has fewer hops
B. The port on path two, because its total cost is 12
C. The port on path one, because 19 is the higher cost
D. Neither port, because unequal paths both block

<details>
<summary>Answer</summary>

**Correct: B**

**Why:** Spanning tree adds up cost and ignores the number of hops. Three links at 4 make 12, which is less than 19. The port on path one becomes an alternate port.
</details>

### Question 12
**Scenario:** An edge port uses PortFast and BPDU guard. Someone plugs a small managed switch into it. What happens?

A. The port drops the BPDUs and keeps forwarding data
B. The port becomes a trunk and joins the spanning tree
C. The port goes err-disabled when the first BPDU arrives
D. The port goes root-inconsistent until the BPDUs stop

<details>
<summary>Answer</summary>

**Correct: C**

**Why:** BPDU guard shuts the port as soon as a BPDU is received. Root-inconsistent is the result of root guard, and silently dropping BPDUs is what BPDU filter does.
</details>

---

## Domain 3: IP Routing

### Question 13
**Scenario:** A routing table holds 10.16.0.0/12 by OSPF, 10.20.0.0/15 by a static route with distance 210, and a default route. Which one carries a packet to 10.21.3.3?

A. The static route, because /15 is the longest match
B. Both, because the router shares the load between them
C. The OSPF route, because 110 is lower than 210
D. The default route, because the other two conflict

<details>
<summary>Answer</summary>

**Correct: A**

**Why:** 10.20.0.0/15 covers 10.20.0.0 to 10.21.255.255, so it matches and is longer than /12. Administrative distance compares only routes to the same prefix and length.
</details>

### Question 14
**Scenario:** A branch uses OSPF on its main link and a static default over LTE as backup. The LTE link carries traffic all day, although OSPF is up and offers a default. What is the likely mistake?

A. The static route was entered with no distance, so it uses 1
B. The static route was given a distance of 200, above OSPF
C. The OSPF process ID differs from the one at head office
D. The LTE interface has a lower bandwidth value than the main link

<details>
<summary>Answer</summary>

**Correct: A**

**Why:** A static route has a distance of 1 by default and beats OSPF at 110. Add a distance above 110 to make it float. A distance of 200 would be correct, and process IDs are local to each router.
</details>

### Question 15
**Scenario:** Four routers share one Ethernet segment. On R4, `show ip ospf neighbor` lists one neighbor as 2WAY/DROTHER and two as FULL. What should you do about the 2WAY neighbor?

A. Match the MTU, because 2WAY means they disagree
B. Nothing, because two DROTHER routers stay in 2WAY
C. Clear the OSPF process, because 2WAY means it has hung
D. Match the hello timers, because 2WAY means they differ

<details>
<summary>Answer</summary>

**Correct: B**

**Why:** On a broadcast segment, routers become FULL only with the DR and the BDR. An MTU mismatch stops in EXSTART, and a hello mismatch prevents the neighbor from appearing at all.
</details>

### Question 16
**Scenario:** You want OSPFv3 on a router that has only IPv6 addresses. Which item must you set by hand for the process to start?

A. A loopback interface that has an IPv6 address
B. A router ID, written like an IPv4 address
C. A `network` statement with an IPv6 wildcard mask
D. A link-local address on each of the interfaces

<details>
<summary>Answer</summary>

**Correct: B**

**Why:** The router ID is 32 bits even in OSPFv3. With no IPv4 address to borrow, you must set one. Link-local addresses are created automatically, and OSPFv3 is turned on per interface without `network` statements.
</details>

### Question 17
**Scenario:** Two switches run HSRP for a VLAN. SW1 (priority 130) was active, reloaded, and is now standby behind SW2 (priority 100). Both are healthy. Why?

A. SW1 is not configured to preempt, which HSRP leaves off
B. SW2 has a higher interface address, which beats priority
C. SW2 is using VRRP, which always wins against HSRP
D. SW1 lost its priority setting because of the reload

<details>
<summary>Answer</summary>

**Correct: A**

**Why:** Without preempt, a higher priority router does not take the role back from a working active router. The interface address only breaks a tie in priority. VRRP and HSRP do not take part in each other's elections.
</details>

---

## Domain 4: Network Services and Security

### Question 18
**Scenario:** `aaa authentication login default group tacacs+ local` is set. The TACACS+ server is up and rejects an engineer, who also has a valid local account. What happens?

A. The login hangs until the TACACS+ timer has run out
B. The login works, but at privilege level 1 instead of 15
C. The login works, because the local list is tried next
D. The login fails, because a rejection ends the check

<details>
<summary>Answer</summary>

**Correct: D**

**Why:** The next method is used only when the current one gives no answer. A rejection is an answer. Local accounts help when the server is down.
</details>

### Question 19
**Scenario:** A router has `ip nat inside source list 7 pool WEB`, where WEB holds six addresses. The seventh user to browse gets nothing. What is the smallest fix?

A. Add `ip nat outside` to the users' LAN interface
B. Add a static translation for the seventh user's PC
C. Add the keyword `overload` to the NAT statement
D. Add a second default route for the seventh user

<details>
<summary>Answer</summary>

**Correct: C**

**Why:** Without `overload`, each active host takes a whole pool address. With it, ports let many hosts share one. A static entry would need yet another public address.
</details>

### Question 20
**Scenario:** A company's website works, but mail sent to it from outside bounces with a message that no mail server was found. Which DNS record should you check?

A. The PTR record for the web server
B. The CNAME record for the `www` name
C. The NS record for the company's domain
D. The MX record for the company's domain

<details>
<summary>Answer</summary>

**Correct: D**

**Why:** MX names the servers that accept mail for a domain. If the NS records were wrong, the website would fail too. PTR maps an address to a name, which affects spam checks on mail you send.
</details>

### Question 21
**Scenario:** An inbound ACL on the LAN interface starts with `deny ip 10.5.0.0 0.0.255.255 any` followed by `permit tcp host 10.5.1.9 any eq 443`. Host 10.5.1.9 cannot reach any HTTPS site. Why?

A. The wildcard mask in the deny line should be 255.255.0.0
B. The list has no final `permit ip any any` statement
C. The deny line matches first, so the permit is never read
D. The permit line needs the port before the word `any`

<details>
<summary>Answer</summary>

**Correct: C**

**Why:** An ACL stops at the first match, and the deny covers the host. Put the specific permit above it. A final permit would sit below the deny as well, so it would not help.
</details>

### Question 22
**Scenario:** After dynamic ARP inspection is turned on for a VLAN, one camera with a static address goes offline. DHCP clients are fine. What is the best fix?

A. Add an ARP ACL for the camera's IP and MAC address
B. Turn on port security on the port the camera uses
C. Turn off DHCP snooping for the camera's whole VLAN
D. Raise the ARP inspection rate limit on the uplink

<details>
<summary>Answer</summary>

**Correct: A**

**Why:** DAI checks ARP against the DHCP snooping table. A static host is not in it, so its ARP is dropped. An ARP ACL supplies the missing entry. Turning off snooping would remove the entries everyone else depends on.
</details>

---

## Domain 5: AI, and Network Operations and Management

### Question 23
**Scenario:** You want help from a public AI chatbot with an OSPF fault. Which prompt is the best choice?

A. States role, goal and output format, with the full running config pasted in
B. Asks for the fix only, and says to skip any explanation or list of assumptions
C. Asks why the network is slow, with no device details or output included at all
D. States role, goal and output format, with names changed and secrets removed

<details>
<summary>Answer</summary>

**Correct: D**

**Why:** Data classification comes first: a full config can hold keys, communities and public addresses. Among safe prompts, the one with a role, a clear goal and a format gives an answer you can check.
</details>

### Question 24
**Scenario:** The command `logging trap errors` is set on a switch. Which message reaches the syslog server?

A. %LINEPROTO-5-UPDOWN
B. %LINK-3-UPDOWN
C. %SEC-6-IPACCESSLOGP
D. %PM-4-ERR_DISABLE

<details>
<summary>Answer</summary>

**Correct: B**

**Why:** `errors` is severity 3, and the setting sends 0 to 3. The number in the middle of each message is its severity: 5, 4 and 6 are all less serious than 3.
</details>

### Question 25
**Scenario:** A retailer has 120 small stores with no technical staff. The central team wants to ship a switch, have someone plug it in, and manage it from a browser with no servers of their own. Which approach fits best?

A. Device-based management
B. SNMP polling from head office
C. Cloud-based management
D. Controller on each store's site

<details>
<summary>Answer</summary>

**Correct: C**

**Why:** A cloud-managed device calls home and downloads its configuration, and the vendor runs the controller. Device-based work means 120 separate logins. A controller in every store adds 120 systems to run. SNMP polling watches devices and does not set them up.
</details>

---

## Scoring guide

| Score | Next step |
|---|---|
| 22 to 25 | Move to timed practice exams and the [lab scenarios](../../exams/cisco/ccna-200-301/scenarios.md) |
| 17 to 21 | Re-read the notes for each domain you missed, then redo those labs |
| Under 17 | Start with subnetting and the domain 1 and 2 notes. They carry half the exam |

The real exam lasts 120 minutes and mixes multiple choice, drag-and-drop and performance-based questions. Cisco does not publish the number of questions or the passing score.
