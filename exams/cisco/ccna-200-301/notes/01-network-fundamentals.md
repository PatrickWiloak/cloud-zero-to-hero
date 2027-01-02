# 01 - Network Infrastructure and Connectivity (Domain 1, 25%)

This domain is about getting one device onto the network and proving why it is not. Five of its seven v2.0 topics say "diagnose" or "troubleshoot". The habit to build is the same each time: start at the cable and work up.

**v2.0 topics:** 1.1 interface and cable issues, 1.2 hypervisors, VMs and containers, 1.3 IPv4, 1.4 IPv6, 1.5 wireless principles, 1.6 client connectivity, 1.7 DHCPv4 on IOS.

**Sitting v1.1?** All of this applies to your Domain 1 as well. Topology designs, TCP compared to UDP, IPv6 anycast and multicast, VRFs and MAC learning are in [06-v11-only-topics.md](06-v11-only-topics.md).

---

## 1.1 Interface and cable issues

### Read the two status words

`show ip interface brief` and `show interfaces` give a pair: **Status** (layer 1) and **Protocol** (layer 2).

| Status / Protocol | Meaning | First check |
|---|---|---|
| up / up | Working at layers 1 and 2 | Look higher: VLAN, address, route, ACL |
| up / down | Signal present, layer 2 not agreed | Encapsulation or keepalive mismatch; rare on Ethernet |
| down / down | No usable signal | Cable, transceiver, far end off, speed mismatch |
| administratively down / down | `shutdown` | `no shutdown` |
| down / down (err-disabled) | The switch shut it on purpose | `show interfaces status err-disabled`, fix the cause, then bounce the port |

### Error counters

```
SW1# show interfaces gigabitethernet1/0/5
GigabitEthernet1/0/5 is up, line protocol is up (connected)
  Full-duplex, 100Mb/s, media type is 10/100/1000BaseTX
     0 runts, 0 giants, 0 throttles
     4821 input errors, 4797 CRC, 0 frame, 0 overrun, 0 ignored
     0 output errors, 0 collisions, 2 interface resets
     0 late collision, 0 deferred
```

| Counter | What it means | Usual cause |
|---|---|---|
| CRC | A frame arrived damaged | Bad cable or connector, electrical noise, dirty fiber, duplex mismatch |
| Runts | Frame under 64 bytes | Collisions, duplex mismatch |
| Giants | Frame larger than the MTU allows | MTU differs between the two ends |
| Collisions | Two half-duplex stations sent at once | Normal in small numbers on half duplex, never on full |
| Late collisions | Collision after the first 64 bytes | Duplex mismatch, or a copper run over 100 m |
| Output drops | Queue full | Congestion, not a cable fault |

**Counters are totals since the last clear.** An old fault leaves a big number behind. Run `clear counters gi1/0/5`, wait, and look again. Only a number that is still climbing matters.

### Duplex and speed mismatch

Autonegotiation needs both ends. If one end is hard-coded, it stops negotiating. The other end can still sense the **speed** from the signal at 10 and 100 Mbps, but it cannot sense the **duplex**, so it falls back to **half**.

That gives the classic pair of symptoms:

- **Half-duplex side:** late collisions. It hears the other side talking over it.
- **Full-duplex side:** CRC errors and runts. It receives the fragments of frames the other side abandoned.

The link stays up and pings work, then large transfers crawl. Fix it by setting both ends to auto, or both ends to the same fixed values. A **speed** mismatch is different: the link does not come up.

### Cable types, distance, pinout

| Medium | Reach | Notes |
|---|---|---|
| Copper (Cat 5e, 6, 6A) | 100 m, including patch cords | Cat 6A for 10 Gbps at the full 100 m |
| Multimode fiber (MMF) | Roughly tens to hundreds of meters | Wider core, usually 850 nm optics |
| Single-mode fiber (SMF) | Kilometers | Narrow core, 1310 or 1550 nm optics |

- **Pinout:** 10 and 100 Mbps use pins 1, 2, 3 and 6. 1000BASE-T uses all four pairs. A cable with a broken blue or brown pair can work at 100 Mbps and fail or fall back at 1 Gbps.
- **Straight-through or crossover:** T568B on both ends is straight-through. T568A on one end and T568B on the other is crossover. Auto-MDIX sorts this out on modern ports, but it relies on speed and duplex being auto.
- **Console cables** are a different pinout (rollover) or USB. They never carry Ethernet.

### Fiber signal levels

Receive power is measured in dBm, a log scale where less negative is stronger. `show interfaces transceiver detail` prints the current value next to the alarm and warning thresholds stored in the optic:

```
SW1# show interfaces gi1/1/1 transceiver detail
                 Optical            High Alarm  High Warn  Low Warn   Low Alarm
                 Receive Power      Threshold   Threshold  Threshold  Threshold
Port             (dBm)              (dBm)       (dBm)      (dBm)      (dBm)
---------        -----------------  ----------  ---------  ---------  ---------
Gi1/1/1          -25.3              1.0         -3.0       -19.0      -23.0
```

Read it in this order:

1. **Receive power below the low alarm** (as here): light is arriving, but not enough. Clean the connectors first, then look for a tight bend, a bad patch or a run too long for the optic.
2. **No light at all**, often shown as about -40 or N/A: broken strand, far-end transmitter off, or transmit and receive strands swapped. Swap the two strands at one end.
3. **Receive power above the high alarm:** a long-range optic on a short link. Add an attenuator, or the receiver can be damaged.
4. **Power fine but errors climbing:** the two ends may be different types. Both must use the same wavelength and fiber type.

Transmit power on this side tells you about this side's laser. Receive power tells you about the far laser plus everything in between.

---

## 1.2 Hypervisors, virtual machines and containers

| | Virtual machine | Container |
|---|---|---|
| What is virtualized | Hardware | The operating system |
| Kernel | Each VM has its own | Shared with the host |
| Start time | Boots an OS | Starts a process |
| Isolation | Stronger | Lighter |
| Runs on | A hypervisor | A container runtime |
| Choose it when | You need a different OS or kernel, or a hard boundary | You want many copies of one app, started quickly |

- A **Type 1** hypervisor runs on the hardware: VMware ESXi, Microsoft Hyper-V, KVM. Servers use this.
- A **Type 2** hypervisor runs as an application on a normal OS: VirtualBox, VMware Workstation. Laptops use this.
- The hypervisor shares out CPU, memory, storage and network, and keeps the VMs apart.
- A **virtual switch** inside the host connects VMs to each other and to the physical NIC. VMs on the same host and VLAN can talk without a frame ever reaching your switch, so you will not see that traffic on the physical port.

**The network side:** a host carrying VMs in several VLANs needs a **trunk** to the switch, and one physical port will show many MAC addresses. Port security with a maximum of 1 breaks it at once. See topic 2.2 in the next file.

---

## 1.3 IPv4 configuration, assignment and subnetting

### A method that works under time pressure

For `10.20.30.45/27`:

1. The mask's last octet is 224. **Block size** is 256 - 224 = **32**.
2. Count in 32s: 0, **32**, 64. The address is in the block that starts at 32.
3. Network `10.20.30.32`. Next network `10.20.30.64`. Broadcast `10.20.30.63`. Hosts `.33` to `.62`.

For a mask shorter than /24, do the same in the third octet. `172.16.77.9/20`: the mask is 255.255.240.0, block size 16, blocks 64 then 80. Network `172.16.64.0`, broadcast `172.16.79.255`.

### Choosing a size (VLSM)

Find the smallest block whose usable hosts (two to the power of the host bits, minus 2) cover the need, and **allocate the biggest subnet first** so the blocks stay aligned. From `192.168.40.0/24`:

| Need | Prefix | Subnet | Hosts |
|---|---|---|---|
| 100 users | /25 (126) | 192.168.40.0/25 | .1 to .126 |
| 50 phones | /26 (62) | 192.168.40.128/26 | .129 to .190 |
| 20 printers | /27 (30) | 192.168.40.192/27 | .193 to .222 |
| A router link | /30 (2) | 192.168.40.224/30 | .225 to .226 |

### Faults to recognize

| Symptom | Cause |
|---|---|
| Reaches its own subnet, nothing else | Wrong or missing default gateway |
| Gateway outside the host's own subnet | Wrong mask or wrong gateway. The host cannot ARP for it |
| Reaches some neighbors but not others | Mask too long on one host. It thinks a neighbor is remote |
| `% 10.1.1.0 overlaps with GigabitEthernet0/0` | Two router interfaces were given overlapping subnets. IOS refuses |
| `Bad mask /27 for address 10.1.1.32` | You typed the network or broadcast address as a host address |
| Address is 169.254.x.x, or a Linux host with no IPv4 address | No DHCP lease arrived |
| Works, then drops at random | Duplicate address. Look for `%IP-4-DUPADDR` |

Private ranges (10/8, 172.16/12, 192.168/16) are not routed on the internet, so those hosts need NAT. Check the second one with care: `172.32.0.1` is **public**.

---

## 1.4 IPv6 configuration, assignment and prefix sizing

### Configuring it

```
ipv6 unicast-routing
!
interface gigabitethernet0/0/1
 ipv6 address 2001:db8:10:1::1/64
 ipv6 address fe80::1 link-local
 no shutdown
!
interface gigabitethernet0/0/2
 ipv6 address 2001:db8:10:2::/64 eui-64
```

Every IPv6 interface has a link-local address as well as any global one. Routers use link-local addresses as next hops, and hosts use the router's link-local address as their default gateway.

### How a host gets an address

| Method | Address from | Other settings from |
|---|---|---|
| Static | You | You |
| SLAAC | The prefix in the router advertisement plus an interface ID the host makes | The advertisement, or stateless DHCPv6 |
| Stateless DHCPv6 | SLAAC | DHCPv6 (DNS, domain) |
| Stateful DHCPv6 | DHCPv6 | DHCPv6 |

The **default gateway always comes from the router advertisement**, never from DHCPv6.

If hosts have only an `fe80::` address, no usable advertisement is arriving. In order of likelihood: `ipv6 unicast-routing` is missing, the LAN prefix is not a /64, the router is in another VLAN, or RA guard is blocking a port it should trust.

### Prefix sizing

- **/64** for every LAN. SLAAC and EUI-64 both need a 64-bit interface ID.
- **/127** is common on router-to-router links, **/128** on loopbacks.
- **Counting subnets:** the number of /64s in a prefix is two to the power of (64 minus the prefix length). A /48 holds 65,536 and a /56 holds 256. Each hex digit is four bits, so a /52, /56 or /60 falls on a clean digit boundary.

### Modified EUI-64, both ways

From MAC `0050.56aa.bb01`:

1. Split it: `0050.56` and `aa.bb01`.
2. Insert `fffe`: `0050:56ff:feaa:bb01`.
3. Flip the seventh bit of the first byte. `00` is `0000 0000`, which becomes `0000 0010`, so `02`.
4. Result: `0250:56ff:feaa:bb01`.

Going back, `ff:fe` in the middle tells you EUI-64 was used. Remove it and flip the same bit again. In short, add or subtract 2 in the second hex digit: 0 and 2, 4 and 6, 8 and a, c and e.

Most laptops and phones use random interface IDs for privacy, so a missing `fffe` is not a fault.

---

## 1.5 Wireless principles

### Bands and channels

| Band | Channels that do not overlap (20 MHz) | Character |
|---|---|---|
| 2.4 GHz | 1, 6, 11 | Long reach, crowded, shared with Bluetooth and microwave ovens |
| 5 GHz | Many; some are DFS | Good default for business |
| 6 GHz | Many more, no old devices | Shorter reach. Needs Wi-Fi 6E or newer clients |

- **Wider channels** (40, 80, 160 MHz) carry more data but leave fewer channels to reuse. Busy offices often stay at 20 or 40 MHz so neighboring APs do not share a channel.
- **DFS** channels (52 to 144 in the 5 GHz band) are shared with radar. An AP that detects radar must leave the channel, and it cannot return for 30 minutes. Clients drop or roam when that happens. If a site near an airport has random drops on one AP, check for DFS events.

### RF characteristics

| Term | Meaning |
|---|---|
| RSSI | Received signal strength in dBm. -50 is strong, -80 is weak |
| Noise floor | Background energy, for example -95 dBm |
| SNR | Signal minus noise. A signal of -65 over noise of -95 is an SNR of 30 dB |
| Absorption | Walls, water and people soak up signal |
| Reflection | Metal and glass bounce it, which causes multipath |
| Attenuation | Loss over distance. Higher frequencies lose more |

Changes of 3 dB double or halve power. Changes of 10 dB are ten times or one tenth.

**SNR decides the data rate, not RSSI alone.** A strong signal in a noisy room is still slow.

### Causes of interference

| Type | Cause | Fix |
|---|---|---|
| Co-channel | APs on the same channel hear each other and take turns | Different channels, lower transmit power |
| Adjacent-channel | Partly overlapping channels, such as 1 and 3 | Use only 1, 6 and 11 |
| Non-Wi-Fi | Microwave ovens, cordless phones, video senders, Bluetooth | Move to 5 or 6 GHz, or remove the source |

Turning power up is usually the wrong answer. The AP gets louder but the phone does not, so clients hold on to an AP that can barely hear them.

### Security protocols

| Protocol | Encryption | Key exchange | Use |
|---|---|---|---|
| WEP, WPA (TKIP) | Broken or deprecated | | Never |
| WPA2-Personal | AES-CCMP | Pre-shared key | Older devices |
| WPA2-Enterprise | AES-CCMP | 802.1X with RADIUS | Business, per-user login |
| WPA3-Personal | AES | SAE, which stops offline password guessing | Modern default |
| WPA3-Enterprise | AES, optional 192-bit mode | 802.1X | Business |
| Enhanced Open (OWE) | AES, no password | Key exchange only | Guest networks |

- WPA3 requires **protected management frames (PMF)**.
- **6 GHz does not allow WPA2.** It needs WPA3 or Enhanced Open.
- **Transition mode** runs WPA2 and WPA3 on one SSID so old and new clients can join.

---

## 1.6 Wired and wireless client connectivity

### The same four questions on every system

1. Does it have a correct address, mask, gateway and DNS server?
2. Can it ping its gateway?
3. Can it ping a remote address?
4. Can it resolve a name?

The first "no" tells you where the fault is. If 3 works and 4 does not, it is DNS, not routing.

| Task | Windows | macOS | Linux |
|---|---|---|---|
| Address and DNS | `ipconfig /all` | `ifconfig`, `scutil --dns` | `ip addr`, `resolvectl status` |
| Default gateway | `route print` | `netstat -rn` | `ip route` |
| ARP table | `arp -a` | `arp -a` | `ip neigh` |
| Renew DHCP | `ipconfig /release`, then `/renew` | `sudo ipconfig set en0 DHCP` | `nmcli connection up NAME` |
| Path | `tracert` | `traceroute` | `traceroute` or `tracepath` |
| DNS lookup | `nslookup` | `dig` or `nslookup` | `dig` or `nslookup` |
| Clear DNS cache | `ipconfig /flushdns` | `sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder` | `resolvectl flush-caches` |
| Wi-Fi details | `netsh wlan show interfaces` | Option-click the Wi-Fi icon | `iw dev wlan0 link`, `nmcli dev wifi` |

### Reading what you find

| Finding | Meaning |
|---|---|
| `169.254.x.x` on Windows or macOS; on Linux often no IPv4 address at all | DHCP failed. Check the VLAN, the relay and the pool |
| `ip route` shows no `default via` line | Local traffic works, everything else fails |
| Gateway's MAC missing or incomplete in the ARP table | Layer 2 fault: wrong VLAN, unplugged, wrong subnet |
| Right address from the wrong subnet | The port is in the wrong VLAN, or a rogue DHCP server answered |
| Windows says "No internet" but ping by address works | DNS |

### When Wi-Fi will not join

- **SSID is not listed:** wrong band (an older laptop cannot see 6 GHz), hidden SSID, or a wrong country setting.
- **Listed but fails at once:** security mismatch. A WPA2-only client cannot join a WPA3-only SSID.
- **Asks for the password again and again:** wrong pre-shared key.
- **Enterprise login fails:** wrong credentials, a certificate the client does not trust, or the RADIUS server is unreachable. If every user fails at once, suspect the server.
- **Joins but gets 169.254.x.x:** wireless is fine. The WLAN's VLAN, trunk or DHCP relay is not.

---

## 1.7 DHCPv4 client, server and relay on IOS

Discover, Offer, Request, Acknowledge. The first message is a broadcast, so it stops at the router unless a relay picks it up.

```
! Server
ip dhcp excluded-address 10.10.10.1 10.10.10.20
ip dhcp pool USERS
 network 10.10.10.0 255.255.255.0
 default-router 10.10.10.1
 dns-server 10.10.50.53
 lease 1
!
! Relay, on the interface that faces the clients
interface vlan 10
 ip address 10.10.10.1 255.255.255.0
 ip helper-address 10.10.50.10
!
! Client
interface gigabitethernet0/0/0
 ip address dhcp
```

### How relay picks the pool

The relay writes its **own client-side interface address** into the giaddr field and sends the request to the server as unicast. The server uses giaddr to choose a pool whose network contains it. Two faults follow:

- **The helper is on the wrong interface.** It belongs where the broadcast arrives, not on the interface facing the server.
- **The server has no pool for that subnet.** The request arrives, and nothing is offered.

The server also needs a **route back** to the giaddr address.

### Troubleshooting table

| Check | Command | Looking for |
|---|---|---|
| Leases | `show ip dhcp binding` | Is the client listed? |
| Pool use | `show ip dhcp pool` | Leased addresses equal to total: the pool is full |
| Conflicts | `show ip dhcp conflict` | Addresses the server set aside because something answered a ping, or a client refused the address as a duplicate. Clear with `clear ip dhcp conflict *` |
| Messages | `show ip dhcp server statistics` | Discovers counted but no offers: no matching pool |
| Relay | `show ip interface vlan 10` | "Helper address is ..." |
| Client | `show ip interface brief`, `show dhcp lease` | Method `DHCP` and an address. If it is `unassigned`, check the cable and that `ip address dhcp` is on the right interface |
| Service | `show running-config \| include service dhcp` | `no service dhcp` turns off both server and relay |

If clients get an address but cannot leave the subnet, the pool is missing `default-router`. If names fail, it is missing `dns-server`. If a static device clashes with a client, its address was never excluded.

---

## Terms to know

- **Late collision** - a collision after the first 64 bytes, usually a duplex mismatch or too long a cable
- **CRC error** - a frame that arrived damaged, from cable, connector, noise or a duplex mismatch
- **Receive power** - light arriving at a fiber port in dBm, compared with the optic's alarm thresholds
- **Type 1 hypervisor** - runs directly on server hardware and shares it between virtual machines
- **Container** - an isolated process that shares the host's kernel, so it starts in seconds
- **Block size** - 256 minus the interesting octet of the mask, the step between subnets
- **Modified EUI-64** - interface ID made by splitting the MAC, inserting fffe and flipping the seventh bit
- **SLAAC** - the host builds its own IPv6 address from the /64 prefix in a router advertisement
- **giaddr** - the relay's client-side address, which the DHCP server uses to choose a pool
- **DFS channel** - a 5 GHz channel shared with radar, which an AP must leave when it detects radar
- **SNR** - signal minus noise in dB, the value that sets the wireless data rate
- **Enhanced Open (OWE)** - encryption with no password, used for guest Wi-Fi
- **169.254.x.x address** - self-assigned by a client that did not get a DHCP lease

---

## Quick self-test

1. One side shows late collisions, the other CRC errors. What is wrong, and which side is half duplex?
2. What are the network and broadcast of `172.16.77.9/20`?
3. A host has only an `fe80::` address. Name three causes.
4. Which wireless security options are allowed at 6 GHz?
5. Discovers are counted on the server but it sends no offers. What do you check?

<details>
<summary>Answers</summary>

1. Duplex mismatch. The side with late collisions is half duplex.
2. `172.16.64.0` and `172.16.79.255`.
3. No `ipv6 unicast-routing`, a prefix that is not /64, the wrong VLAN, or RA guard on the router's port.
4. WPA3 (Personal or Enterprise) and Enhanced Open.
5. Whether a pool's network contains the giaddr, then whether that pool is full.

</details>

---

## References

- **[📖 Cisco: wireless RF reference guide](https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/technical-reference/wireless-rf-reference-guide.html)** - channels, signal, noise and interference
- **[📖 Cisco: WPA3 deployment guide](https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/technical-reference/wpa3-dg.pdf)** - SAE, OWE, PMF and the 6 GHz rules
- **[📖 Cisco: configuring IPv6 unicast routing](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9600/software/release/17-11/configuration_guide/rtng/b_1711_rtng_9600_cg/configuring_ipv6_unicast_routing.html)** - addressing, EUI-64 and router advertisements
- **[📖 Cisco: DHCP server configuration](https://www.cisco.com/en/US/docs/ios/12_4t/ip_addr/configuration/guide/htdhcpsv.pdf)** - pools, exclusions, conflicts
