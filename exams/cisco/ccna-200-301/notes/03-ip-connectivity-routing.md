# 03 - IP Routing (Domain 3, 20%)

Four topics: read a routing table, fix static routes, configure OSPF for IPv4 and IPv6, and read the state of a redundant gateway.

**v2.0 topics:** 3.1 routing table, 3.2 static routing, 3.3 single-area OSPFv2 and OSPFv3, 3.4 HSRP and VRRP status.

**Sitting v1.1?** This is your largest domain at 25%. OSPFv3 configuration is v2.0 only. First hop redundancy is concepts only on v1.1.

---

## 3.1 Reading the routing table

```
R1# show ip route        (shortened)
Gateway of last resort is 203.0.113.1 to network 0.0.0.0

S*    0.0.0.0/0 [1/0] via 203.0.113.1
C        10.0.0.0/30 is directly connected, GigabitEthernet0/0/0
L        10.0.0.1/32 is directly connected, GigabitEthernet0/0/0
O        10.20.0.0/16 [110/20] via 10.0.0.2, 00:14:52, GigabitEthernet0/0/0
O        10.20.8.0/22 [110/30] via 10.0.0.6, 00:14:52, GigabitEthernet0/0/1
S        10.20.9.0/24 [1/0] via 10.0.0.10
```

One line has these parts: **code**, **prefix and length**, **[distance/metric]**, **next hop**, **age**, **exit interface**.

- `C` is the connected subnet. `L` is the router's own address on it, always a /32.
- `S*` is a static route that is also the default. "Gateway of last resort is not set" means there is no default route, so unknown destinations are dropped.

### Two separate decisions

People mix these up, and the exam uses that.

1. **Which route goes into the table?** When two sources offer the **same prefix and length**, the lowest administrative distance wins. If one source offers several, the lowest metric wins. Equal metrics are both installed and share the load.
2. **Which route forwards this packet?** The **longest matching prefix**, whatever its distance or metric.

In the table above, a packet to `10.20.9.5` matches the /16, the /22 (10.20.8.0 to 10.20.11.255) and the /24. The /24 wins. A packet to `10.20.10.5` matches the /16 and the /22, so the /22 wins even though its metric is worse. A packet to `10.99.0.1` matches only the default.

| Source | Distance |
|---|---:|
| Connected | 0 |
| Static | 1 |
| eBGP | 20 |
| EIGRP | 90 |
| OSPF | 110 |
| IS-IS | 115 |
| RIP | 120 |
| EIGRP external | 170 |
| iBGP | 200 |
| Never installed | 255 |

`show ip route 10.20.10.5` does the lookup for you and prints the route the router would use.

---

## 3.2 Static routing, IPv4 and IPv6

```
! Default
ip route 0.0.0.0 0.0.0.0 203.0.113.1
ipv6 route ::/0 2001:db8:ffff::1
! Network
ip route 10.30.0.0 255.255.0.0 10.0.0.2
ipv6 route 2001:db8:30::/48 2001:db8:0:1::2
! Host
ip route 10.30.5.9 255.255.255.255 10.0.0.6
ipv6 route 2001:db8:30::9/128 2001:db8:0:1::2
! Floating: distance 200, so OSPF at 110 is preferred while it lasts
ip route 10.30.0.0 255.255.0.0 10.0.0.10 200
```

### Faults and how they look

| Fault | Symptom |
|---|---|
| Next hop is not reachable | The route is in the config but not in the table |
| Exit interface is down | Same |
| Wrong mask | Too much or too little traffic follows the route |
| Only one side has a route | Traffic arrives and the reply is lost. Ping fails both ways |
| Floating route has no distance, or one **below** the dynamic route | The backup carries traffic all the time |
| Floating route uses a longer prefix than the primary | It always wins, whatever its distance |
| IPv6 next hop is link-local with no interface | IOS rejects it. The same `fe80::` address can exist on every link, so name one: `ipv6 route 2001:db8:30::/48 gigabitethernet0/0/1 fe80::2` |
| IPv6 routes are present but nothing is forwarded | `ipv6 unicast-routing` is missing |
| Two defaults pointing at each other | A loop. Traceroute shows two addresses repeating |

**Give Ethernet static routes a next hop, not just an interface.** With an interface alone, the router treats every destination as directly connected and ARPs for each one. It works only while the neighbor answers by proxy ARP.

**A floating static route tests the interface, not the path.** If the primary is also static and the provider fails beyond the next hop, the interface stays up, the dead route stays in the table, and the backup never takes over. With OSPF as the primary, the route leaves when the neighbor is lost.

To test a floating route, shut the primary link, run `show ip route` and check that the backup appears with its own distance.

---

## 3.3 Single-area OSPF

### OSPFv2

```
router ospf 1
 router-id 1.1.1.1
 passive-interface default
 no passive-interface gigabitethernet0/0/0
 network 10.0.0.0 0.0.0.3 area 0
 network 10.10.10.0 0.0.0.255 area 0
```

Or per interface, which is easier to read:

```
interface gigabitethernet0/0/0
 ip ospf 1 area 0
```

- The process ID is local. Neighbors can use different numbers. The **area** must match.
- A `network` statement does not advertise the network you type. It **selects interfaces** whose address matches, and OSPF then runs there and advertises their subnets.
- The wildcard is the inverse of the mask. For /30 it is 0.0.0.3, for /22 it is 0.0.3.255, and `0.0.0.0` matches one exact address.
- A passive interface is still advertised. It just sends no hellos.
- `default-information originate` shares a default route, if this router has one.

### OSPFv3

```
ipv6 unicast-routing
!
ipv6 router ospf 1
 router-id 1.1.1.1
 passive-interface gigabitethernet0/0/1
!
interface gigabitethernet0/0/0
 ipv6 ospf 1 area 0
interface gigabitethernet0/0/1
 ipv6 ospf 1 area 0
```

Newer IOS XE also has `router ospfv3 1` with address families and `ospfv3 1 ipv6 area 0` on the interface. Know both forms by sight.

| | OSPFv2 | OSPFv3 |
|---|---|---|
| Carries | IPv4 | IPv6 (also IPv4, with address families) |
| Turned on by | `network` statement or the interface | The interface only |
| Neighbors and next hops use | IPv4 interface address | **Link-local** address |
| Needs the same subnet | Yes | No, only the same link |
| Router ID | 32-bit | **Still 32-bit**, written like an IPv4 address |
| Groups | 224.0.0.5, 224.0.0.6 | `ff02::5`, `ff02::6` |

**The IPv6-only router trap.** If a router has no IPv4 address anywhere and you did not set a router ID, OSPFv3 has nothing to pick from and does not start. Set `router-id` by hand.

### Router ID

1. The `router-id` command.
2. The highest IPv4 address on a loopback that is up.
3. The highest IPv4 address on any other interface that is up.

It is chosen when the process starts. After a change, run `clear ip ospf process` or reload. Two routers with the **same** router ID will not become neighbors.

### Cost

Cost is reference bandwidth divided by interface bandwidth, and the default reference is 100 Mbps. So 100 Mbps, 1 Gbps and 10 Gbps all cost **1** unless you change it:

```
router ospf 1
 auto-cost reference-bandwidth 100000     ! Mbps, the same on every router
```

With that, 1 Gbps costs 100 and 10 Gbps costs 10. Path cost is the sum of the **outgoing** interface costs toward the destination. `ip ospf cost 50` sets one interface by hand.

### Neighbors: the checklist

| Must match | Where to see it |
|---|---|
| Area | `show ip ospf interface` |
| Hello and dead timers (10 and 40 s on Ethernet) | `show ip ospf interface` |
| Subnet and mask (OSPFv2, broadcast) | `show ip interface brief`, running config |
| Stub flag and authentication | `show ip ospf`, running config |
| MTU | `show interfaces`, `show ip interface` |
| Network type | `show ip ospf interface` |

And these must be **different**: router IDs and IP addresses. Neither side may be passive.

| State | Meaning | If it stays there |
|---|---|---|
| Down | No hello received | Passive, shut, ACL, wrong area or timers |
| Init | I hear you, you do not list me | One-way traffic |
| 2-Way | We hear each other | **Normal** between two DROTHERs |
| Exstart, Exchange | Comparing databases | MTU mismatch |
| Loading | Requesting details | Rare; loss on the link |
| Full | Synchronized | This is the goal |

**Full, but no routes.** One side is `broadcast` and the other `point-to-point`. The timers are the same, so the neighbors reach Full, but the two routers describe the link differently and do not install each other's routes. Compare the network type on both ends.

### Point-to-point and broadcast

Ethernet is `broadcast` by default, so it elects a DR and BDR even with two routers. On a link that only ever has two, this is cleaner:

```
interface gigabitethernet0/0/0
 ip ospf network point-to-point
```

`show ip ospf neighbor` then shows `FULL/  -`, with no DR role. Set it on **both** ends.

### DR and BDR

On a shared segment, every router becomes Full with the DR and BDR only.

- Highest interface **priority** wins (default 1, range 0 to 255), then highest router ID.
- Priority **0** means never DR or BDR.
- **No preemption.** A better router that arrives later waits. If the DR fails, the BDR takes over, and a new BDR is elected.
- So the DR is often the router that started first, not the one with the best numbers.

```
R4# show ip ospf neighbor
Neighbor ID     Pri   State           Dead Time   Address         Interface
1.1.1.1           1   FULL/DR         00:00:35    10.1.1.1        Gi0/0/0
2.2.2.2         100   FULL/BDR        00:00:31    10.1.1.2        Gi0/0/0
3.3.3.3           1   2WAY/DROTHER    00:00:38    10.1.1.3        Gi0/0/0
```

Nothing here is broken. 2.2.2.2 has the higher priority but joined late. R4 and 3.3.3.3 are both DROTHERs, so they stop at 2-Way. R4's own role is in `show ip ospf interface`, not in this table.

---

## 3.4 HSRP and VRRP status

Hosts point at a **virtual** IP. Two or more routers share it, and one answers.

| | HSRP | VRRP |
|---|---|---|
| Owner | Cisco | Open standard |
| Forwarding router | Active | Master |
| Waiting router | Standby | Backup |
| Default priority | 100 | 100, or 255 for the router that owns the virtual IP as its real address |
| Preempt | **Off** by default | **On** by default |
| Hello | 3 s, hold 10 s | 1 s |
| Virtual MAC (IPv4) | `0000.0c07.acXX` v1, `0000.0c9f.fXXX` v2 | `0000.5e00.01XX` |

XX is the group number in hex. Group 10 in HSRP v1 is `0000.0c07.ac0a`.

```
R1# show standby brief
                     P indicates configured to preempt.
                     |
Interface   Grp  Pri P State   Active          Standby         Virtual IP
Vl10        10   110   Standby 10.10.10.3      local           10.10.10.1
```

What to conclude:

- This router is **Standby**. 10.10.10.3 is forwarding.
- It has priority 110, which may be higher than the other router's, but the **P is missing**. Without preempt, a router that comes back after a failure does not take over. Add `standby 10 preempt` if it should.
- `local` always means "this router".

HSRP states:

| State | Meaning |
|---|---|
| Init | HSRP is not running yet, for example because the interface is down |
| Learn | Waiting to hear the virtual IP from the active router |
| Listen | Knows the virtual IP, and is neither active nor standby |
| Speak | Sending hellos, taking part in the election |
| Standby | Next in line |
| Active | Forwarding for the virtual IP |

VRRP has only three states: Init, Backup and Master. Its table has different columns:

```
R1# show vrrp brief
Interface          Grp Pri Time  Own Pre State   Master addr     Group addr
Vl10               10  110 3570       Y  Backup  10.10.10.3      10.10.10.1
```

- **State** is this router's role. **Master addr** is the router forwarding now, and **Group addr** is the virtual IP.
- **Pre** shows `Y` without any extra command. **Own** is marked only when this router's real address is the virtual IP, and its priority is then 255.
- Since preempt is on, a Backup should have a lower priority than the master (or a lower address, if they tie). If it does not, check the other router for `no vrrp 10 preempt`.
- Newer standards (RFC 9568) say Active where older ones, and this output, say Master.

**Both routers say Active, or both say Master.** They cannot hear each other. Look for a VLAN missing from a trunk, an ACL blocking the hellos, different group numbers, or different protocol versions.

**Highest priority wins, then highest interface IP.** In VRRP, preemption being on means the higher priority router takes over by itself when it returns.

**Tracking** lowers the priority when an uplink fails. The peer then takes over, but only if its priority is now higher **and** it has preempt configured.

A healthy pair does not prove users have a path out. HSRP watches the LAN side only, unless tracking is set up.

---

## Troubleshooting order for "I cannot reach it"

1. `show ip route <destination>`: is there a route, and is it the one you expect?
2. If not, `show ip ospf neighbor`: is the neighbor there and Full?
3. If there is no neighbor, `show ip ospf interface brief` on both ends: is OSPF on that interface, and in which area?
4. Check the route **back** from the far side.
5. Ping with the source set to the user subnet.
6. Check ACLs.

---

## Terms to know

- **Longest prefix match** - the most specific matching route forwards the packet, whatever its distance
- **Administrative distance** - trust in a route's source, compared only for the same prefix and length
- **Floating static route** - a backup with a higher distance than the route it protects
- **Host route** - a route to one address, /32 in IPv4 and /128 in IPv6
- **OSPF cost** - reference bandwidth divided by interface bandwidth, added up along the path
- **OSPF router ID** - a 32-bit label: configured, else highest loopback, else highest interface address
- **2-Way state** - the normal final state between two OSPF routers that are neither DR nor BDR
- **Exstart state** - where OSPF neighbors stick when their MTU values differ
- **Passive interface** - advertised by OSPF but sends no hellos, so no neighbor can form there
- **DR election** - highest priority, then highest router ID, with no preemption
- **HSRP preempt** - lets a higher priority router take the active role back, off by default
- **VRRP** - the open standard gateway protocol with master and backup roles, preempt on by default

---

## Quick self-test

1. The table has `10.20.0.0/16 [110/20]` and `10.20.8.0/22 [110/30]`. Which one carries `10.20.10.5`?
2. A backup static route carries traffic while OSPF is healthy. Give two possible causes.
3. OSPFv3 will not start on a router that has only IPv6 addresses. Why?
4. Neighbors are stuck in Exstart. What do you compare?
5. An HSRP router with priority 120 came back from a reload and stays Standby. Why?

<details>
<summary>Answers</summary>

1. The /22. Longest match, whatever the metric.
2. Its distance is lower than 110 (the default is 1), or its prefix is longer than the OSPF route.
3. It has no IPv4 address to use as a router ID. Set one by hand.
4. MTU on both ends.
5. Preempt is not configured, and HSRP leaves it off by default.

</details>

---

## References

- **[📖 Cisco: OSPF neighbor states and problems](https://www.cisco.com/c/en/us/support/docs/ip/open-shortest-path-first-ospf/13699-29.html)** - what each stuck state means
- **[📖 Cisco: OSPF routes in the database but not in the routing table](https://www.cisco.com/c/en/us/support/docs/ip/open-shortest-path-first-ospf/7112-26.html)** - network type mismatch and similar causes
- **[📖 Cisco: VRRP configuration](https://www.cisco.com/c/en/us/td/docs/switches/lan/c9000/lyr3-fwd/fhrp/fhrp-configuration-guide/vrrp.html)** - priority, preemption, timers
- **[📖 Cisco: configuring HSRP](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9600/software/release/17-6/configuration_guide/ip/b_176_ip_9600_cg/configuring___hsrp.pdf)** - states, preempt, tracking
