# CCNA - 16 Lab Scenarios

Hands-on tasks for CCNA v2.0. About half ask you to **configure** and half give you output and ask you to **find the fault**, because that is how the v2.0 topics are written. Do them in Packet Tracer, CML, GNS3 or EVE-NG. Aim for 10 minutes each.

Answer before you open the solution, and write the command you would run next, not just the cause.

**Sitting v1.1 by February 2, 2027?** Do all of them except 10 and 14, which are v2.0 only. Add one WLAN in a controller GUI and one NTP client and server pair.

---

## Scenario 1 - Slow file server (1.1)

Users say a file server is slow. Pings work. The switch port shows:

```
GigabitEthernet1/0/5 is up, line protocol is up (connected)
  Half-duplex, 100Mb/s, media type is 10/100/1000BaseTX
     0 input errors, 0 CRC
     914 output errors, 6120 collisions
     914 late collision
```

What is wrong, where, and what do you change?

<details>
<summary>Solution</summary>

**Duplex mismatch.** The switch port is half duplex at 100 Mbps, and late collisions appear on the half-duplex side. The server was almost certainly fixed at 100 Mbps full duplex, so it stopped negotiating. The switch sensed the speed and fell back to half.

Fix it at the **server**: set it to autonegotiate. Both ends should then come up at 1 Gbps full duplex.

```
SW1(config)# interface gi1/0/5
SW1(config-if)# speed auto
SW1(config-if)# duplex auto
SW1# clear counters gi1/0/5
SW1# show interfaces gi1/0/5 | include duplex|collision
```

Setting only the switch to full also removes the mismatch, but it leaves the link at 100 Mbps and breaks again when someone resets either end.
</details>

---

## Scenario 2 - Address plan (1.3)

Divide `172.20.16.0/22` for: 400 users, 200 phones, 100 printers and cameras, and two router links. Give each subnet, its mask, and its usable range.

<details>
<summary>Solution</summary>

`172.20.16.0/22` runs from 172.20.16.0 to 172.20.19.255. Allocate the largest first.

| Need | Prefix | Subnet | Mask | Usable |
|---|---|---|---|---|
| 400 users | /23 (510) | 172.20.16.0 | 255.255.254.0 | 172.20.16.1 to 172.20.17.254 |
| 200 phones | /24 (254) | 172.20.18.0 | 255.255.255.0 | 172.20.18.1 to 172.20.18.254 |
| 100 devices | /25 (126) | 172.20.19.0 | 255.255.255.128 | 172.20.19.1 to 172.20.19.126 |
| Link 1 | /30 (2) | 172.20.19.128 | 255.255.255.252 | 172.20.19.129 to .130 |
| Link 2 | /30 (2) | 172.20.19.132 | 255.255.255.252 | 172.20.19.133 to .134 |

172.20.19.136 to 172.20.19.255 is left for growth.
</details>

---

## Scenario 3 - DHCP through a relay (1.7)

R1 connects VLAN 30 (10.30.0.0/24, gateway .1 on Gi0/0/1) to a server subnet. R2 at 10.50.0.2 is the DHCP server. Configure both so VLAN 30 gets addresses from .50 upward, a gateway, and DNS 10.50.0.53.

<details>
<summary>Solution</summary>

```
! R1
interface gigabitethernet0/0/1
 ip address 10.30.0.1 255.255.255.0
 ip helper-address 10.50.0.2
!
! R2
ip dhcp excluded-address 10.30.0.1 10.30.0.49
ip dhcp pool VLAN30
 network 10.30.0.0 255.255.255.0
 default-router 10.30.0.1
 dns-server 10.50.0.53
ip route 10.30.0.0 255.255.255.0 10.50.0.1
```

The last line (with R1 as 10.50.0.1) is the one people forget. R2 answers to the relay's address, 10.30.0.1, so it needs a route there.

Verify: `show ip dhcp binding` on R2. If it is empty, `show ip dhcp server statistics` shows whether the discovers arrived.
</details>

---

## Scenario 4 - Trunk outage after a change (2.1)

An engineer added VLAN 40 to the uplink with `switchport trunk allowed vlan 40`. VLAN 40 works. VLANs 10 and 20 stopped. Fix it in one line, then say how you would prove it.

<details>
<summary>Solution</summary>

The command replaced the list. Put the others back:

```
interface gigabitethernet1/0/24
 switchport trunk allowed vlan add 10,20
```

Prove it with `show interfaces trunk` on **both** ends. 10, 20 and 40 must appear in all three lists: allowed on the trunk, allowed and active, and forwarding and not pruned. If the native VLAN was in the old list, add it back too.
</details>

---

## Scenario 5 - Layer 3 EtherChannel (2.1)

Join two multilayer switches with Gi1/0/1 and Gi1/0/2 as one routed link using LACP. Use 10.0.0.0/30.

<details>
<summary>Solution</summary>

On the first switch. Use 10.0.0.2 on the second:

```
interface range gigabitethernet1/0/1 - 2
 no switchport
 channel-group 1 mode active
!
interface port-channel1
 no switchport
 ip address 10.0.0.1 255.255.255.252
```

Verify: `show etherchannel summary` shows `Po1(RU)` with both ports `(P)`. Ping 10.0.0.2. Unplug one member, and the ping continues.

If you see `Po1(SU)`, the port channel is Layer 2. Enter `no switchport` on the members before you add the channel group.
</details>

---

## Scenario 6 - Ports for four devices (2.2)

Configure one port for each:

1. Gi1/0/11: an IP phone with a PC behind it. Data VLAN 10, voice VLAN 20.
2. Gi1/0/12: an AP managed by a controller, with central switching. Management VLAN 99.
3. Gi1/0/13: a standalone AP. SSIDs in VLANs 10 and 50, management in VLAN 99, untagged.
4. Gi1/0/14: a hypervisor with VMs in VLANs 30 and 40.

<details>
<summary>Solution</summary>

```
interface gigabitethernet1/0/11
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 20
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface gigabitethernet1/0/12
 switchport mode access
 switchport access vlan 99
 spanning-tree portfast
!
interface gigabitethernet1/0/13
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,50,99
 spanning-tree portfast trunk
!
interface gigabitethernet1/0/14
 switchport mode trunk
 switchport trunk allowed vlan 30,40
 spanning-tree portfast trunk
```

The AP in step 2 tunnels client traffic to the controller, so it needs one VLAN. The AP in step 3 does not, so it needs them all.
</details>

---

## Scenario 7 - Predict the spanning tree (2.5)

Three switches in a triangle, all links 1 Gbps (cost 4). All priorities are default. MAC addresses: A ends in 0A, B ends in 0B, C ends in 0C.

1. Which is the root, and which port is blocked?
2. Make C the root for VLAN 10 and B its backup.
3. A partner switch hangs off B. Make sure it can never be root.

<details>
<summary>Solution</summary>

1. Priorities tie, so the lowest MAC wins: **A is root**. B and C each use their direct link to A as root port. On the B to C link, both have cost 4 to the root, so the lower bridge ID is designated: **B is designated and C's port toward B is blocked** (alternate).

2. On C, then on B:

```
C(config)# spanning-tree vlan 10 root primary
B(config)# spanning-tree vlan 10 root secondary
```

3. On B's port toward the partner:

```
interface gigabitethernet1/0/20
 spanning-tree guard root
```

Verify: `show spanning-tree vlan 10`. On C it says "This bridge is the root". If the partner sends better BPDUs, `show spanning-tree inconsistentports` lists the port.
</details>

---

## Scenario 8 - Diagram audit (2.3)

The diagram says ACC-1 Gi1/0/49 connects to DIST-1 Gi1/0/3, and ACC-1 Gi1/0/50 connects to DIST-2 Gi1/0/3. You see:

```
ACC-1# show cdp neighbors
Device ID   Local Intrfce   Holdtme   Capability  Platform   Port ID
DIST-1      Gig 1/0/50      152           R S I   C9300-24   Gig 1/0/3
DIST-1      Gig 1/0/49      149           R S I   C9300-24   Gig 1/0/4
```

What is wrong with the diagram, and why does it matter more than a typo?

<details>
<summary>Solution</summary>

**Both** uplinks go to DIST-1: local Gi1/0/50 to its Gi1/0/3, and local Gi1/0/49 to its Gi1/0/4. DIST-2 is not connected to ACC-1 at all.

It matters because the design promises that ACC-1 survives the loss of a distribution switch. It does not. If DIST-1 fails, ACC-1 is cut off. Correct the diagram to match today, and raise a change to move one uplink.

Before you report it, run `show cdp neighbors` on DIST-2 to confirm it does not see ACC-1. CDP could be off on one port.
</details>

---

## Scenario 9 - Which route? (3.1)

```
S*   0.0.0.0/0 [1/0] via 198.51.100.1
O    10.40.0.0/14 [110/12] via 10.0.0.2
O    10.42.0.0/17 [110/50] via 10.0.0.6
S    10.42.64.0/18 [200/0] via 10.0.0.10
```

Give the next hop for 10.42.70.9, 10.42.200.1, 10.43.1.1 and 10.44.1.1.

<details>
<summary>Solution</summary>

| Destination | Route | Next hop | Why |
|---|---|---|---|
| 10.42.70.9 | 10.42.64.0/18 | 10.0.0.10 | The /18 covers 10.42.64.0 to 10.42.127.255. It is the longest match, and its distance of 200 does not matter here |
| 10.42.200.1 | 10.40.0.0/14 | 10.0.0.2 | The /17 stops at 10.42.127.255. The /14 covers 10.40 to 10.43 |
| 10.43.1.1 | 10.40.0.0/14 | 10.0.0.2 | Only the /14 and the default match |
| 10.44.1.1 | Default | 198.51.100.1 | Just outside the /14 |
</details>

---

## Scenario 10 - OSPFv3 on an IPv6-only router (3.3)

R5 has only IPv6 addresses. Gi0/0/0 faces other routers, Gi0/0/1 faces users. Run OSPFv3 in area 0 on both, and form no neighbors on the user side.

<details>
<summary>Solution</summary>

```
ipv6 unicast-routing
!
ipv6 router ospf 1
 router-id 5.5.5.5
 passive-interface gigabitethernet0/0/1
!
interface gigabitethernet0/0/0
 ipv6 ospf 1 area 0
interface gigabitethernet0/0/1
 ipv6 ospf 1 area 0
```

Without `router-id`, the process has no IPv4 address to borrow and does not start. 5.5.5.5 is only a label. It does not need to exist or be reachable.

Verify: `show ipv6 ospf neighbor`, then `show ipv6 route ospf`. The next hops are `fe80::` addresses, which is correct.
</details>

---

## Scenario 11 - OSPF neighbors: four faults (3.3)

For each pair, name the fault and the fix:

1. Neighbors never appear. R1 shows hello 10, dead 40. R2 shows hello 5, dead 20.
2. Neighbors are stuck in EXSTART.
3. R4 and R5 sit at 2WAY on a switch shared by four routers.
4. R6 and R7 are FULL, but neither has the other's routes. R6 says "Network Type BROADCAST", R7 says "Network Type POINT_TO_POINT".

<details>
<summary>Solution</summary>

1. **Timer mismatch.** On R2's interface: `no ip ospf hello-interval` and `no ip ospf dead-interval`. The dead timer follows the hello timer unless it is set.
2. **MTU mismatch.** Compare `show ip interface` on both ends, and set the same MTU. `ip ospf mtu-ignore` hides the fault and does not fix it.
3. **No fault.** Both are DROTHERs. They become FULL with the DR and BDR only.
4. **Network type mismatch.** Set `ip ospf network point-to-point` on both ends if only two routers share the link.
</details>

---

## Scenario 12 - Gateway that will not take over (3.4)

SW-A should be the HSRP active router for VLAN 10. After a reload it is standby:

```
SW-A# show standby brief
Interface   Grp  Pri P State    Active       Standby   Virtual IP
Vl10        10   120   Standby  10.10.10.3   local     10.10.10.1
```

Why, and what do you add?

<details>
<summary>Solution</summary>

SW-A has priority 120 but no `P` in the P column, so **preempt is not configured**. The other switch became active during the reload and keeps the role.

```
interface vlan 10
 standby 10 preempt delay minimum 60
```

The delay gives routing time to converge before SW-A takes over. Without it, SW-A could attract traffic it cannot forward yet.

With VRRP this would not have happened, because preemption is on by default.
</details>

---

## Scenario 13 - Management access with a fallback (4.1)

Configure R1 so SSH logins use TACACS+ at 10.10.50.20 (key `TacKey`), fall back to a local user only if the server is unreachable, and land at privilege 15. Allow SSH only from 10.10.99.0/24. Then say what happens in two tests: the server is off, and the server is on but rejects the user.

<details>
<summary>Solution</summary>

```
username rescue privilege 15 secret Break-Glass
aaa new-model
tacacs server TAC1
 address ipv4 10.10.50.20
 key TacKey
aaa authentication login default group tacacs+ local
aaa authorization exec default group tacacs+ local
!
ip access-list standard MGMT
 permit 10.10.99.0 0.0.0.255
line vty 0 15
 transport input ssh
 access-class MGMT in
```

SSH also needs a hostname, a domain name and an RSA key. For TACACS+ users, the server must return privilege level 15, because exec authorization takes the level from the server.

- **Server off:** after a timeout, `rescue` logs in.
- **Server on, user rejected:** the login fails, even with `rescue`'s correct local password, unless `rescue` also exists on the server. A reject is an answer.

Cover the whole VTY range. If you protect only lines 0 to 4, lines 5 to 15 stay open.
</details>

---

## Scenario 14 - Secure file copies (4.2)

Back up R1's running config to `10.10.50.30` over SSH. Then let a workstation push an image to switch SW1.

<details>
<summary>Solution</summary>

Backup, either form:

```
R1# copy running-config scp://backup@10.10.50.30/r1.cfg
R1# copy running-config sftp://backup@10.10.50.30/r1.cfg
```

Before the SFTP form, set `ip ssh source-interface` to the interface that reaches the server. Cisco's guide lists it as a required step for the SFTP client.

SW1 as an SCP server:

```
aaa new-model
aaa authentication login default local
aaa authorization exec default local
username files privilege 15 secret F1le-Push
ip scp server enable
```

From the workstation: `scp -O image.bin files@10.10.99.5:flash:/image.bin`

Afterwards, check it with `verify /md5 flash:image.bin`. SW1 cannot be an SFTP server, so a workstation's plain `sftp` command will fail.
</details>

---

## Scenario 15 - NAT that stops at four users (4.3)

Four users can browse. The fifth cannot. The config is:

```
ip nat pool PUBLIC 203.0.113.33 203.0.113.36 netmask 255.255.255.0
ip access-list standard NAT-USERS
 permit 10.10.10.0 0.0.0.255
ip nat inside source list NAT-USERS pool PUBLIC
```

A new VLAN, 10.10.20.0/24, also has no internet. Fix both.

<details>
<summary>Solution</summary>

The pool has four addresses and no `overload`, so each active user takes one. The new VLAN is not in the NAT ACL.

```
no ip nat inside source list NAT-USERS pool PUBLIC
ip nat inside source list NAT-USERS pool PUBLIC overload
ip access-list standard NAT-USERS
 permit 10.10.20.0 0.0.0.255
interface vlan 20
 ip nat inside
```

IOS may refuse to remove the line while translations are in use. Run `clear ip nat translation *` first, in a quiet moment, since it interrupts sessions.

Verify: `show ip nat translations` shows several inside local addresses sharing one inside global address, with different ports.
</details>

---

## Scenario 16 - Lock down the access layer (4.7)

VLAN 10 uses ports 1 to 20. The DHCP server is through Gi1/0/24. A printer has the static address 10.10.10.200 and the MAC 0050.56aa.bb01. Configure DHCP snooping, DAI without breaking the printer, and port security that allows two addresses, logs, and does not shut the port. Then explain why the order matters.

<details>
<summary>Solution</summary>

```
ip dhcp snooping
ip dhcp snooping vlan 10
interface gigabitethernet1/0/24
 ip dhcp snooping trust
 ip arp inspection trust
!
arp access-list STATIC-HOSTS
 permit ip host 10.10.10.200 mac host 0050.56aa.bb01
ip arp inspection filter STATIC-HOSTS vlan 10
ip arp inspection vlan 10
!
interface range gigabitethernet1/0/1 - 20
 switchport mode access
 switchport access vlan 10
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation restrict
```

**Order:** enable snooping first and let clients renew, so the binding table fills. Then enable DAI. If DAI starts with an empty table, every DHCP client is dropped.

Verify: `show ip dhcp snooping binding`, `show ip arp inspection vlan 10`, `show port-security interface gi1/0/1`.
</details>

---

## Scoring guide

| Result | Next step |
|---|---|
| All 16, no notes, about 10 minutes each | You are close. Move to timed practice exams |
| 12 to 15 | Redo the ones you missed from an empty topology |
| Fewer than 12 | Go back to the notes for that domain, then rebuild the lab and break it yourself |

Cisco says the v2.0 exam has performance-based questions but does not publish how many. Practice until the commands come without thinking, and the count will not matter.
