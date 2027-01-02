# 02 - Switching and Network Access (Domain 2, 25%)

Domain 2 is configuration first: interfaces, trunks, channels, SVIs, edge ports and spanning tree. Then it asks you to check the result with `show` commands and to compare the real network with its documentation.

**v2.0 topics:** 2.1 infrastructure connectivity, 2.2 switch ports for edge hosts, 2.3 documentation with CDP and LLDP, 2.4 basic Layer 2 and 3 troubleshooting, 2.5 Rapid PVST+.

**Sitting v1.1?** This matches your Domain 2 apart from BPDU filter, wireless architectures, AP modes and WLAN setup in the GUI. Those are in [06-v11-only-topics.md](06-v11-only-topics.md).

---

## VLANs in one page

A VLAN is one Layer 2 broadcast domain. Hosts in different VLANs need a router or a Layer 3 switch to talk, even on the same switch.

```
vlan 10
 name USERS
vlan 20
 name VOICE
```

- VLAN 1 exists by default and cannot be deleted. Every port starts in it.
- If you assign an access port to a VLAN that does not exist, many Catalyst switches create the VLAN for you (`% Access VLAN does not exist. Creating vlan 30`). Do not rely on it: create the VLAN first.
- If you later **delete** a VLAN, its ports stay assigned to it and go inactive. `show vlan brief` no longer lists them.
- 802.1Q adds a 4-byte tag holding a 12-bit VLAN ID.

---

## 2.1 Infrastructure connectivity

### Layer 2 and Layer 3 physical interfaces

```
interface gigabitethernet1/0/10
 description User port
 switchport mode access
 switchport access vlan 10
!
interface gigabitethernet1/0/48
 description Routed link to core
 no switchport
 ip address 10.0.0.1 255.255.255.252
```

`no switchport` turns a multilayer switch port into a router interface. It then has no VLAN, runs no spanning tree and takes an IP address directly. Typing `ip address` on a port that is still a switchport is rejected.

### 802.1Q trunks

```
interface gigabitethernet1/0/24
 switchport trunk encapsulation dot1q      ! only on switches that also support ISL
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,99
 switchport nonegotiate
```

**The allowed-list trap.** `switchport trunk allowed vlan 30` **replaces** the whole list. To add one VLAN, type `switchport trunk allowed vlan add 30`. Forgetting `add` on a live uplink cuts off every other VLAN.

A VLAN crosses a trunk only if all of these are true. `show interfaces trunk` prints them as separate lists, so you can see which one fails:

1. The port is trunking.
2. The VLAN is in the **allowed** list.
3. The VLAN **exists and is active** on this switch.
4. Spanning tree is **forwarding** for it, and it is not pruned.

**Native VLAN:** untagged frames belong to it, and both ends must agree. A mismatch produces `%CDP-4-NATIVE_VLAN_MISMATCH`, and spanning tree may block the port for the affected VLANs. Use an unused VLAN as the native one.

**DTP modes**, if you leave negotiation on:

| | auto | desirable | trunk | access |
|---|---|---|---|---|
| **auto** | access | trunk | trunk | access |
| **desirable** | trunk | trunk | trunk | access |

Two ports in `dynamic auto` never form a trunk. Set the mode by hand on both ends.

### EtherChannel with LACP

Layer 2:

```
interface range gigabitethernet1/0/1 - 2
 switchport mode trunk
 switchport trunk allowed vlan 10,20,99
 channel-group 1 mode active
!
interface port-channel1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,99
```

Layer 3. Note `no switchport` on the members **before** the channel group, and the address on the port channel only:

```
interface range gigabitethernet1/0/3 - 4
 no switchport
 channel-group 2 mode active
!
interface port-channel2
 no switchport
 ip address 10.0.0.5 255.255.255.252
```

| | active | passive | on |
|---|---|---|---|
| **active** | Forms | Forms | No |
| **passive** | Forms | **No** | No |
| **on** | No | No | Forms, with no protocol checking it |

Members must match in speed, duplex, mode, allowed VLANs and native VLAN. Make later changes on the **port channel**, which passes them to the members.

```
SW1# show etherchannel summary
Group  Port-channel  Protocol    Ports
------+-------------+-----------+-----------------------------
1      Po1(SU)         LACP      Gi1/0/1(P)   Gi1/0/2(P)
2      Po2(SD)         LACP      Gi1/0/3(I)   Gi1/0/4(s)
```

- `S` or `R` is Layer 2 or Layer 3. `U` is in use and `D` is down.
- `P` is bundled. `I` is stand-alone: the port is up, but no LACP partner answered. `s` is suspended: its settings do not match, or, on platforms where `port-channel standalone-disable` is the default, no LACP partner answered.
- If you expected a routed channel and see `S`, someone forgot `no switchport`.

One flow uses one member link, chosen by a hash. Two 1 Gbps links give 2 Gbps in total but never more than 1 Gbps to a single transfer.

### SVIs

```
ip routing
!
interface vlan 10
 ip address 10.10.10.1 255.255.255.0
 no shutdown
```

An SVI comes up only when:

- the VLAN exists and is active,
- the SVI is not shut down, and
- **at least one port in that VLAN is up and forwarding**, either an access port or a trunk that carries it.

`Vlan10 up/down` on a switch with no device in VLAN 10 is normal, not broken. Without `ip routing`, the switch answers on its SVIs but does not route between them.

**Router-on-a-stick**, when no Layer 3 switch is available:

```
interface gigabitethernet0/0/0
 no shutdown
interface gigabitethernet0/0/0.10
 encapsulation dot1q 10
 ip address 10.10.10.1 255.255.255.0
interface gigabitethernet0/0/0.99
 encapsulation dot1q 99 native
```

---

## 2.2 Switch ports for edge hosts

The exam gives you a device and asks what its port needs.

| Device | Port type | Also set |
|---|---|---|
| Desktop, printer | Access, data VLAN | PortFast, BPDU guard |
| IoT sensor, camera | Access, its own IoT VLAN | PoE if powered by the switch, PortFast, BPDU guard |
| VoIP phone with a PC behind it | Access plus **voice VLAN** | PoE, PortFast |
| AP managed by a controller, central switching | **Access**, AP management VLAN | PoE, PortFast |
| AP managed by a controller, local switching (FlexConnect) | **Trunk** | PoE, native VLAN for AP management |
| Standalone AP with several SSIDs | **Trunk**, one VLAN per SSID | PoE, native VLAN for AP management |
| Virtualized host | **Trunk**, only the VM VLANs | PortFast for trunks, often LACP |
| Firewall, load balancer | Trunk or access, usually over **LACP** | The mode must match the appliance |

### Why the two AP types differ

With a controller and central switching, client traffic travels inside a **CAPWAP tunnel** to the controller. The switch sees only the AP's own address, so one access VLAN is enough. The client VLANs live at the controller. A standalone AP puts each SSID's traffic onto the wire itself, so the switch must carry those VLANs on a trunk.

### Voice VLAN

```
interface gigabitethernet1/0/11
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 20
 spanning-tree portfast
```

The switch tells the phone its voice VLAN over CDP or LLDP-MED. The phone tags its own traffic with VLAN 20. The PC behind it sends untagged frames into VLAN 10. The port is still an access port, even though two VLANs use it.

### Power over Ethernet

| Standard | Name | Power at the switch port |
|---|---|---|
| 802.3af | PoE | 15.4 W |
| 802.3at | PoE+ | 30 W |
| 802.3bt | PoE++, Type 3 and Type 4 (Cisco's UPOE and UPOE+ are the same power levels) | 60 W, 90 W |

- `power inline auto` is the default. `power inline never` turns it off. `power inline static` reserves the power even when nothing is attached.
- The switch has a **total budget**. When it runs out, a new device is denied power although the port is fine. `show power inline` lists Available, Used and Remaining at the top.
- A device can negotiate a lower allocation than its class allows by using CDP or LLDP. An AP that gets less than it needs may boot with radios switched off.

```
SW1# show power inline
Module   Available     Used     Remaining
          (Watts)     (Watts)    (Watts)
------   ---------   --------   ---------
1           370.0      355.4        14.6
```

With 14.6 W left, a device that asks for 30 W is denied.

### Virtualized hosts and appliances

```
interface gigabitethernet1/0/20
 description ESXi host 1
 switchport mode trunk
 switchport trunk allowed vlan 30,40,50
 spanning-tree portfast trunk
```

Plain `spanning-tree portfast` has **no effect on a trunk**. Newer software spells the trunk form `spanning-tree portfast edge trunk`. Use it only toward a host, never toward another switch.

For an appliance that runs LACP, set at least one side to `active`. If the appliance only supports a static bundle, use `mode on`. If the switch side is `active` and the appliance has no LACP, the ports show `I` or `s`, never `P`.

---

## 2.3 Checking documentation with CDP and LLDP

The v2.0 task is to **validate** a diagram: take what the neighbors report and find what is wrong on paper.

```
SW1# show cdp neighbors
Device ID    Local Intrfce   Holdtme    Capability  Platform   Port ID
DIST-1       Gig 1/0/23      141             R S I  C9300-48   Gig 1/0/5
DIST-2       Gig 1/0/24      166             R S I  C9300-48   Gig 1/0/5
AP-LOBBY     Gig 1/0/7       133               T    C9120AXI   Gig 0
```

Read each row as "my **Local Intrfce** connects to **Device ID** on its **Port ID**". If the diagram says Gi1/0/23 goes to DIST-2, the diagram is wrong.

- `show cdp neighbors detail` adds the neighbor's IP address, software version and native VLAN.
- `show lldp neighbors` gives the same kind of table for any vendor.

| | CDP | LLDP |
|---|---|---|
| Standard | Cisco | IEEE 802.1AB |
| Default on IOS | On for most platforms | Off |
| Enable globally | `cdp run` | `lldp run` |
| Per port | `cdp enable` | `lldp transmit`, `lldp receive` |
| Hello / hold | 60 / 180 s | 30 / 120 s |

Limits to remember:

- Both show **directly connected** devices only. An unmanaged switch in the middle does not appear. If it passes the frames on, the devices behind it look directly attached; if it drops them, they are missing.
- An entry stays until the hold time ends, so a device unplugged a minute ago is still listed.
- A missing neighbor may just have the protocol turned off. Check the MAC address table before you decide the diagram is wrong.
- Turn both off on ports facing users you do not trust or a provider. They reveal model, software and addresses.

---

## 2.4 Basic Layer 2 and Layer 3 troubleshooting

### Ping and extended ping

| Symbol | Meaning |
|---|---|
| `!` | Reply received |
| `.` | Timed out |
| `U` | A router said the destination is unreachable |
| `M` | Could not fragment: an MTU problem |

`.!!!!` is normal for the first ping, because the first packet waited for ARP.

A plain ping from a router uses the address of the **exit interface**. That can succeed while users fail, because the far side has a route back to the exit interface but not to the user subnet. Test as the user:

```
R1# ping 10.50.0.10 source vlan 10
R1# ping 10.50.0.10 size 1500 df-bit
```

The second one finds MTU problems.

### Traceroute

The last router that answers is the last one that worked. The fault is there or at the next hop.

| Output | Meaning |
|---|---|
| `* * *` once, then later hops answer | That router ignores probes. Not a fault |
| `* * *` to the end | The path stops, or a firewall drops the probes |
| `!H` or `!N` | Host or network unreachable |
| `!A` | Blocked by an access list |
| Two addresses repeating | A routing loop |

### Logs

`show logging` prints the buffer. Read the timestamps first, then the lowest severity numbers.

```
Jan 14 09:12:03: %PM-4-ERR_DISABLE: bpduguard error detected on Gi1/0/7, putting Gi1/0/7 in err-disable state
Jan 14 09:12:04: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/7, changed state to down
```

The second line is a result. The first is the cause.

### Packet captures

On IOS XE, embedded packet capture needs no extra device:

```
monitor capture CAP interface gigabitethernet0/0/1 both
monitor capture CAP match ipv4 host 10.10.10.25 any
monitor capture CAP start
monitor capture CAP stop
show monitor capture CAP buffer brief
monitor capture CAP export flash:cap.pcap      ! some releases: export location flash:cap.pcap
```

What the patterns mean:

| Pattern | Conclusion |
|---|---|
| SYN, SYN, SYN with no answer | Dropped on the way out or back. A firewall, ACL or missing return route |
| SYN, then RST | The host is reachable and nothing listens on that port, or a firewall rejects it actively |
| SYN, SYN-ACK, ACK, then retransmissions | The network works at small sizes. Suspect loss or MTU |
| ARP requests with no reply | Target is off, in another VLAN, or on another subnet |
| DHCP Discovers only | No server or relay heard them |
| DNS query, no response | DNS server down or UDP 53 blocked |
| DNS response NXDOMAIN | The network is fine. The name does not exist |

### A fixed order

1. `show ip interface brief`: are the interfaces up?
2. `show interfaces trunk` and `show vlan brief`: is the VLAN carried?
3. `show mac address-table address <mac>`: where does the switch see the host?
4. `show ip arp`: does the gateway know it?
5. `show ip route <destination>`, on **both** ends: there and back.
6. `show access-lists`: is a deny counter climbing?

---

## 2.5 Rapid PVST+

Rapid PVST+ runs one rapid spanning tree per VLAN. It blocks redundant links so frames cannot loop, and it opens them when a link fails.

### Electing the root

The **lowest bridge ID** wins. The bridge ID is priority, then MAC address. The priority shown includes the VLAN number, so the default for VLAN 10 is 32768 + 10 = **32778**.

```
spanning-tree mode rapid-pvst
spanning-tree vlan 10 root primary
spanning-tree vlan 20 root secondary
spanning-tree vlan 30 priority 4096
```

- `root primary` sets 24576 if that is enough to win. If the current root's priority is lower than that, it goes 4096 below the root's value.
- `root secondary` sets 28672, which beats the default but not the primary.
- These commands act **once**, when you type them. They do not defend the position later. Root guard does.
- If you never set a priority, the lowest MAC address wins, and that is often the oldest switch.

### Port roles

| Role | Where | State when stable |
|---|---|---|
| Root | One per non-root switch: its best path to the root | Forwarding |
| Designated | One per link: the best sender on it. Every port on the root | Forwarding |
| Alternate | A second path to the root through another switch | Discarding |
| Backup | A second port of the same switch on the same shared segment | Discarding |

### Choosing the root port, step by step

1. Lowest **total cost** to the root: the cost in the BPDU plus the cost of the port that received it.
2. If tied, lowest **sender bridge ID**.
3. If tied, because both links go to the same switch, lowest **sender port ID**. That is the port number on the **other** switch, not yours.

Worked example, short costs. SW3 can reach root SW1 directly at 100 Mbps, cost **19**. Or it can go through SW2 over two 1 Gbps links, cost 4 + 4 = **8**. The two-hop path wins. The root port faces SW2, and the direct link is alternate.

### States

| Rapid state | Learns MACs | Forwards |
|---|---|---|
| Discarding | No | No |
| Learning | Yes | No |
| Forwarding | Yes | Yes |

Old 802.1D had blocking, listening, learning and forwarding, and waited on timers. Rapid PVST+ uses a proposal and agreement handshake on point-to-point links, so a healthy link moves to forwarding almost at once. Half-duplex links count as shared and fall back to the timers.

### PortFast

A PortFast port goes straight to forwarding and does not trigger a topology change when it flaps. Put it on ports to end devices. A PortFast port that receives a BPDU loses its PortFast status and behaves like a normal port, and BPDU guard shuts it down.

```
spanning-tree portfast default                 ! all access ports
spanning-tree portfast bpduguard default       ! guard on every PortFast port
```

### The three guards

| Guard | Question it answers | Where | Result |
|---|---|---|---|
| BPDU guard | Has someone plugged in a switch? | Edge ports | Err-disabled. Needs a bounce or `errdisable recovery cause bpduguard` |
| Root guard | Is a switch that must not be root trying to become it? | Designated ports toward access or partner switches | `root-inconsistent`. Clears when the better BPDUs stop |
| Loop guard | Have BPDUs stopped on a link that should have them? | Root and alternate ports | `loop-inconsistent`. Clears when BPDUs return |

```
interface gigabitethernet1/0/7
 spanning-tree bpduguard enable
interface gigabitethernet1/0/23
 spanning-tree guard root
interface gigabitethernet1/0/24
 spanning-tree guard loop
```

Root guard and loop guard cannot both run on one port. They protect opposite roles.

### Reading the output

```
SW3# show spanning-tree vlan 10
VLAN0010
  Spanning tree enabled protocol rstp
  Root ID    Priority    24586
             Address     0011.2233.4401
             Cost        8
             Port        1 (GigabitEthernet1/0/1)
  Bridge ID  Priority    32778  (priority 32768 sys-id-ext 10)
             Address     0011.2233.4403

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- ----------------
Gi1/0/1          Root FWD 4         128.1    P2p
Gi1/0/2          Altn BLK 19        128.2    P2p
Gi1/0/9          Desg FWD 4         128.9    P2p Edge
```

- Root ID differs from Bridge ID, so this switch is not the root. The root prints "This bridge is the root".
- 24586 is 24576 + 10: someone used `root primary`.
- IOS prints discarding as `BLK`.
- `Edge` means PortFast is active.

---

## Terms to know

- **Native VLAN** - the VLAN for untagged frames on a trunk, which must match on both ends
- **SVI** - a virtual Layer 3 interface for a VLAN, up only when a port in that VLAN is forwarding
- **Routed port** - a switch port with `no switchport`, which takes an IP address directly
- **LACP active** - starts negotiation, and forms a channel with active or passive
- **LACP passive** - waits for the other side, so two passive ends never form a channel
- **Voice VLAN** - a tagged VLAN for the phone on a port that stays an access port for the PC
- **PoE budget** - the switch's total power, and when it is used up new devices are denied
- **Root port** - a switch's best path to the root, by cost, then sender bridge ID, then sender port ID
- **Designated port** - the forwarding port with the best path to the root on each link
- **Alternate port** - a discarding backup path to the root through another switch
- **BPDU guard** - err-disables an edge port as soon as a BPDU arrives
- **Root guard** - blocks a port that receives a better BPDU, so that neighbor cannot become root
- **Loop guard** - blocks a root or alternate port when BPDUs stop arriving
- **LLDP** - the vendor-neutral discovery protocol, off by default on IOS

---

## Quick self-test

1. You type `switchport trunk allowed vlan 30` on an uplink that carried 10 and 20. What happens?
2. `Po2(SU)` appears where you wanted a routed channel. What was missed?
3. Which AP needs a trunk: one with central switching through a controller, or a standalone AP with three SSIDs?
4. Two equal links go to the same upstream switch. Which port becomes the root port?
5. A router can ping a server but its users cannot. What is the next test?

<details>
<summary>Answers</summary>

1. VLANs 10 and 20 are cut off. The list is replaced, not extended.
2. `no switchport` on the members and the port channel.
3. The standalone AP.
4. The one connected to the **lower port ID on the upstream switch**.
5. Ping with the user VLAN as the source, to test the return path.

</details>

---

## References

- **[📖 Cisco: configuring spanning tree](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9600/software/release/17-4/configuration_guide/lyr2/b_174_lyr2_9600_cg/configuring_spanning_tree_protocol.html)** - roles, states, costs and root election
- **[📖 Cisco: optional spanning tree features](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9600/software/release/17-13/configuration_guide/lyr2/b_1713_lyr2_9600_cg/configuring_optional_spanning_tree_features.html)** - PortFast, BPDU guard, root guard, loop guard
- **[📖 Cisco: PoE configuration guide](https://www.cisco.com/c/en/us/td/docs/switches/lan/c9000/infra/poe/poe-configuration-guide.pdf)** - power budget and port modes
