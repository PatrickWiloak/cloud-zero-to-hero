# 04 - Network Services and Security (Domain 4, 20%)

v2.0 merges the old IP Services and Security Fundamentals domains. What is left is hands-on: log in safely, move files safely, translate addresses, diagnose names, describe VPNs, filter traffic, and protect the access layer.

**v2.0 topics:** 4.1 local users and AAA, 4.2 SFTP and SCP, 4.3 NAT and PAT, 4.4 DNS records, 4.5 IPsec VPNs, 4.6 ACLs, 4.7 Layer 2 security.

**Sitting v1.1?** These topics are in your domains 4 and 5. RA guard, storm control and the SFTP and SCP setup are v2.0 only. Your exam adds NTP, QoS, TFTP and FTP, security concepts and password policy: see [06-v11-only-topics.md](06-v11-only-topics.md). SNMP and syslog are in [05](05-automation-programmability.md).

---

## 4.1 Local users and AAA for management access

### SSH with local users

```
hostname R1
ip domain name example.com
crypto key generate rsa modulus 2048
ip ssh version 2
username admin privilege 15 secret S3cure-Pass
line vty 0 4
 transport input ssh
 login local
```

- `login` asks for the **line password**. `login local` asks for a **local username**. With plain `login` and no line password set, IOS refuses the connection.
- `secret` stores a hash. `password` stores clear text, or the weak type 7 form.
- **Privilege 15** lands at `R1#`. Without a privilege level the user lands at level 1, `R1>`, and needs `enable`.

### AAA with a server

```
aaa new-model
!
tacacs server TAC1
 address ipv4 10.10.50.20
 key TacKey
!
aaa authentication login default group tacacs+ local
aaa authorization exec default group tacacs+ local
aaa accounting exec default start-stop group tacacs+
!
username rescue privilege 15 secret Break-Glass
```

**The fallback rule.** IOS tries the next method only when the current one gives **no answer**: the server is down or unreachable, or (with TACACS+) the shared key does not match. If the server answers "no", the login fails there. A local user with the right password does **not** get in while the server is healthy.

- `aaa new-model` takes effect at once on all lines. Create a local user first, and keep your session open while you test from a second one.
- Put `local` last in every list, so a dead server does not lock you out.
- Accounting records what people did. It never blocks a login.

| | TACACS+ | RADIUS |
|---|---|---|
| Transport | TCP 49 | UDP 1812 and 1813 |
| Encrypts | The whole body | Only the password |
| Authentication and authorization | Separate, so each command can be checked | Combined in one reply |
| Typical use | Device administration | Wi-Fi, VPN and 802.1X users |

The RADIUS version has the same shape. Set the ports: many IOS releases default to the older 1645 and 1646.

```
radius server RAD1
 address ipv4 10.10.50.21 auth-port 1812 acct-port 1813
 key RadKey
!
aaa authentication login default group radius local
aaa authorization exec default group radius local
```

Troubleshoot with `test aaa group tacacs+ admin S3cure-Pass legacy`, `show aaa servers`, and `debug aaa authentication`.

---

## 4.2 Moving files with SFTP and SCP

Both run over SSH on TCP 22. TFTP and FTP send everything in clear text, and v2.0 no longer lists them.

| | SCP | SFTP |
|---|---|---|
| IOS as client | `copy flash:cfg.txt scp://user@10.10.50.30/` | `copy flash:cfg.txt sftp://user@10.10.50.30/` |
| IOS as server | Yes, with `ip scp server enable` | No, client only |

### Letting a workstation push an image to the switch

```
ip ssh version 2
aaa new-model
aaa authentication login default local
aaa authorization exec default local
username files privilege 15 secret F1le-Push
ip scp server enable
```

From the workstation: `scp -O image.bin files@10.10.99.5:flash:/image.bin`. Newer OpenSSH clients need `-O`, because `scp` now uses the SFTP protocol by default and the switch is not an SFTP server.

If SSH login works but the copy is refused, check three things: `ip scp server enable`, **exec authorization**, and privilege 15 for the user.

### Around the copy

- **Space:** `dir flash:` before you start.
- **Integrity:** `verify /md5 flash:image.bin`, compared with the value on Cisco's download page.
- **Backup first:** `copy running-config scp://user@10.10.50.30/r1.cfg`.
- **Direction:** the first argument is the source. `copy startup-config running-config` **merges**. It does not replace.
- **Source address:** `ip ssh source-interface loopback0`. Cisco's guide lists it as a required step before using the SFTP client, and it gives the server's firewall one address to expect.

---

## 4.3 NAT and PAT on IOS XE

### The four names

| Term | Meaning | Example |
|---|---|---|
| Inside local | The inside host's real address | 192.168.1.10 |
| Inside global | What the outside sees for that host | 203.0.113.5 |
| Outside local | The outside host as the inside sees it | 198.51.100.7 |
| Outside global | The outside host's real address | 198.51.100.7 |

The two outside values are usually identical. They differ only when you also translate outside addresses.

### The three forms

```
interface gigabitethernet0/0/0
 ip nat inside
interface gigabitethernet0/0/1
 ip nat outside
!
! Static: one to one, works in both directions
ip nat inside source static 192.168.1.20 203.0.113.20
! Static for one port
ip nat inside source static tcp 192.168.1.21 443 203.0.113.21 443
!
! Dynamic pool: one public address per active host
ip access-list standard NAT-USERS
 permit 192.168.1.0 0.0.0.255
ip nat pool PUBLIC 203.0.113.32 203.0.113.35 netmask 255.255.255.0
ip nat inside source list NAT-USERS pool PUBLIC
!
! PAT: everyone shares one address
ip nat inside source list NAT-USERS interface gigabitethernet0/0/1 overload
```

Use either the pool or the PAT statement for a given list, not both.

### Faults

| Symptom | Cause |
|---|---|
| The first few users work, then no one else | A pool without `overload` has run out. `show ip nat statistics` shows misses and the pool fully allocated |
| One VLAN has no internet, the rest do | The NAT ACL does not permit that subnet |
| No translations at all | `ip nat inside` or `ip nat outside` is missing or swapped |
| Outbound works, a published server is unreachable | No static entry, or the inbound ACL blocks it |
| Translations exist but no replies come back | The provider has no route to your public range |

**ACL and NAT order.** Traffic from outside is checked by the inbound ACL **before** NAT changes the address. An inbound ACL on the outside interface must therefore match the **inside global** address, the public one.

The NAT ACL decides what is **translated**, not what is allowed. Traffic it denies is still routed, with its private address.

```
R1# show ip nat translations
Pro  Inside global        Inside local        Outside local       Outside global
tcp  203.0.113.5:51022    192.168.1.10:51022  198.51.100.7:443    198.51.100.7:443
---  203.0.113.20         192.168.1.20        ---                 ---
```

The line with no protocol and no outside address is a static entry. It is always there.

---

## 4.4 DNS records

| Record | Maps | You need it when | If it is wrong |
|---|---|---|---|
| A | Name to IPv4 | Anything over IPv4 | Name fails, address works |
| AAAA | Name to IPv6 | Anything over IPv6 | Dual-stack clients stall or fail, IPv4-only clients are fine |
| CNAME | Alias to another name | Pointing `www` at a provider's name | The alias fails but the target works |
| MX | Domain to mail servers | Receiving mail | Mail bounces while the website works |
| NS | Zone to its name servers | Delegating a zone | The whole zone disappears |
| PTR | Address to name | Reverse lookup, mail checks, tidy logs | Mail is marked as spam, traceroute shows bare addresses |

Rules that make good questions:

- An **MX** record points to a **name**, never an address, and that name needs its own A or AAAA record. The lowest preference number is tried first.
- A **CNAME** cannot share its name with other records, so you cannot put one at the top of a zone beside the MX and NS records.
- **PTR** records live in a separate reverse zone, usually run by whoever owns the address block. Changing the A record does not change the PTR.
- **TTL** is how long resolvers keep an answer. After a change, some users get the old address until it runs out. Lower it before a planned move.

```
nslookup www.example.com
nslookup -type=mx example.com
nslookup 203.0.113.20
dig www.example.com AAAA +short
dig -x 203.0.113.20
dig @10.10.50.53 intranet.example.com
```

The last one asks a **specific server**. If the company server answers and the client still fails, the client is using a different resolver or a cached answer.

| Result | Meaning |
|---|---|
| NXDOMAIN | The name does not exist |
| No error, empty answer | The name exists, but has no record of that type |
| SERVFAIL | The server could not finish the lookup |
| Timeout | No reply. A reachability or firewall problem |

On IOS: `ip name-server 10.10.50.53` and `ip domain lookup`.

---

## 4.5 IPsec VPNs

| | Site-to-site | Remote access |
|---|---|---|
| Connects | Two networks, through two gateways | One user to a network |
| Who runs it | Routers or firewalls. Users see nothing | Client software on the laptop |
| Always on | Usually | When the user connects |
| Protocols | IPsec | IPsec with IKEv2, or TLS |

### The pieces

| Protocol | Job | Number |
|---|---|---|
| IKE (v1, v2) | Authenticates the peers and agrees the keys | UDP 500 |
| NAT traversal | Wraps ESP in UDP so it survives NAT | UDP 4500 |
| ESP | Encrypts and authenticates the data | IP protocol 50 |
| AH | Authenticates only, no encryption. Does not work across NAT | IP protocol 51 |

The order is: IKE builds a protected channel and authenticates the peers with a pre-shared key or certificates, then it negotiates the IPsec security associations that carry the data. IKEv1 calls these phase 1 and phase 2.

### Tunnel and transport mode

| | Tunnel | Transport |
|---|---|---|
| Protects | The **whole original packet**, including its IP header | The payload only |
| IP header | A new outer one is added | The original one stays |
| Use | Gateway to gateway, and remote access | Host to host, or over GRE that already has an outer header |

With private addresses at both sites, you need tunnel mode: the internet must see only the gateways' public addresses.

**GRE over IPsec** exists because plain IPsec carries unicast only. GRE can carry multicast, such as OSPF hellos, and IPsec then encrypts the GRE packet.

Encryption overhead shrinks the usable packet size. If small pings cross the VPN and large transfers hang, suspect MTU.

---

## 4.6 IPv4 access control lists

### The rules

1. Read top to bottom. The **first match** decides, and the rest is ignored.
2. Every list ends with an invisible `deny ip any any`.
3. One ACL per interface, per direction, per protocol.
4. A list needs at least one `permit`, or it blocks everything.
5. An interface ACL does not filter traffic the router itself **creates** in the outbound direction.

| | Standard | Extended |
|---|---|---|
| Numbers | 1 to 99, 1300 to 1999 | 100 to 199, 2000 to 2699 |
| Matches | Source address | Protocol, source, destination, ports |
| Place | Near the **destination** | Near the **source** |

### Writing one

Numbered lists are typed line by line in global configuration. A standard one, then an extended one:

```
access-list 10 permit 10.10.10.0 0.0.0.255
access-list 110 permit tcp 10.10.10.0 0.0.0.255 any eq 443
```

Named lists do the same job and are easier to edit:

```
ip access-list extended USERS-IN
 10 permit udp any eq bootpc any eq bootps
 20 permit tcp 10.10.10.0 0.0.0.255 host 10.10.50.80 eq 443
 30 permit udp 10.10.10.0 0.0.0.255 host 10.10.50.53 eq 53
 40 deny   ip 10.10.10.0 0.0.0.255 10.10.0.0 0.0.255.255 log
 50 permit ip 10.10.10.0 0.0.0.255 any
!
interface vlan 10
 ip access-group USERS-IN in
```

- Line 10 lets DHCP through. Client requests come from 0.0.0.0, so a list that permits only 10.10.10.0/24 would block them.
- Lines 20 and 30 must come **before** line 40.
- To insert a line, use its number: `15 permit icmp ...`. To remove one: `no 40`.

**The port goes after the address it belongs to.** `permit tcp any any eq 443` is traffic **to** a web server. `permit tcp any eq 443 any` is the reply coming **back**.

**Wildcards:** 0 means "must match", 1 means "any". `host 10.1.1.1` equals `10.1.1.1 0.0.0.0`. For a /20 it is `0.0.15.255`.

### Protecting the device itself

```
ip access-list standard MGMT
 permit 10.10.99.0 0.0.0.255
line vty 0 4
 access-class MGMT in
```

It is `access-class` on a VTY line and `access-group` on an interface.

### Checking

`show access-lists` prints hit counts. Send test traffic and see which number moves. `show ip interface vlan 10` says which list is applied and in which direction. Denies from the invisible last line are not counted, so add your own `deny ip any any log` if you need to see them.

---

## 4.7 Layer 2 security

| Feature | Attack or fault it stops | Trust goes on |
|---|---|---|
| DHCP snooping | A rogue DHCP server | The uplink toward the real server |
| Dynamic ARP Inspection | ARP spoofing | The uplink |
| Storm control | Broadcast, multicast or unicast floods | n/a |
| RA guard | A rogue IPv6 router | The port toward the real router |
| Port security | Too many or unknown MAC addresses | n/a |

### DHCP snooping

```
ip dhcp snooping
ip dhcp snooping vlan 10
interface gigabitethernet1/0/24
 description Uplink to the DHCP server
 ip dhcp snooping trust
interface range gigabitethernet1/0/1 - 20
 ip dhcp snooping limit rate 15
```

- You need **both** global lines. The first turns the feature on, the second picks the VLANs.
- Untrusted ports may send client messages only. Offers and acknowledgements arriving on them are dropped.
- **If no one gets an address after you turn it on, the uplink is not trusted.**
- It builds a table of MAC, IP, VLAN and port: `show ip dhcp snooping binding`. DAI depends on it.
- If requests vanish at the upstream router, option 82 may be the cause. `no ip dhcp snooping information option` stops the switch adding it.

### Dynamic ARP Inspection

```
ip arp inspection vlan 10
interface gigabitethernet1/0/24
 ip arp inspection trust
```

DAI compares each ARP packet on an untrusted port with the snooping table and drops what does not match. A device with a **static address** never used DHCP, so it has no entry and is cut off. Give it an ARP ACL:

```
arp access-list PRINTERS
 permit ip host 10.10.10.200 mac host 0050.56aa.bb01
ip arp inspection filter PRINTERS vlan 10
```

Turn on snooping first and let clients renew. Otherwise DAI drops everyone. Untrusted ports are also limited to 15 ARP packets a second by default, and a port that goes over is err-disabled.

### Storm control

```
interface gigabitethernet1/0/5
 storm-control broadcast level 5.00 3.00
 storm-control action shutdown
```

Blocking starts at 5 percent of bandwidth and stops when it falls under 3 percent. **Without an action line, the switch drops the excess and the port stays up.** `action shutdown` err-disables the port. `action trap` sends an SNMP trap.

### RA guard

Any host can send a router advertisement, and IPv6 hosts will believe it. RA guard drops them on ports that should only have hosts.

```
ipv6 nd raguard policy HOSTS
 device-role host
ipv6 nd raguard policy ROUTER
 device-role router
interface range gigabitethernet1/0/1 - 20
 ipv6 nd raguard attach-policy HOSTS
interface gigabitethernet1/0/24
 ipv6 nd raguard attach-policy ROUTER
```

The sign of a rogue: hosts suddenly have an extra IPv6 prefix, or a default gateway that is not your router's link-local address. IPv4 is unaffected, which confuses people.

### Port security

```
interface gigabitethernet1/0/11
 switchport mode access
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation restrict
```

| Mode | Drops | Counts and logs | Port |
|---|---|---|---|
| `protect` | Yes | No | Stays up |
| `restrict` | Yes | Yes | Stays up |
| `shutdown` (default) | Yes | Yes | Err-disabled |

- Nothing happens until the bare `switchport port-security` line is present. The other lines only set values.
- The port must be a fixed access or trunk port, not dynamic.
- A phone with a PC behind it needs at least 2 addresses.
- Sticky addresses go into the **running** config. Save it, or they are gone after a reload.
- To recover: unplug the offender, then `shutdown` and `no shutdown`, or set `errdisable recovery cause psecure-violation`.

---

## Terms to know

- **AAA fallback** - the next method is tried only when a server does not answer, never after a reject
- **TACACS+** - TCP 49, encrypts the whole body, and authorizes each command separately
- **RADIUS** - UDP 1812 and 1813, hides only the password, used for Wi-Fi and VPN logins
- **Inside global address** - the public address that outside hosts see for an inside host
- **PAT (overload)** - many inside hosts share one public address, told apart by port
- **MX record** - names the mail servers for a domain, lowest preference first
- **CNAME record** - an alias that points one name at another name
- **PTR record** - maps an address back to a name, in a separate reverse zone
- **ESP** - IP protocol 50, encrypts and authenticates IPsec traffic
- **Tunnel mode** - IPsec protects the whole original packet and adds a new outer IP header
- **DHCP snooping** - drops server messages on untrusted ports and builds the binding table
- **Dynamic ARP Inspection** - drops ARP packets that do not match the snooping table or an ARP ACL
- **RA guard** - drops router advertisements on ports that should only have hosts
- **Storm control** - drops traffic above a threshold, and keeps the port up unless an action is set

---

## Quick self-test

1. TACACS+ is up and rejects your password. `local` is next in the list and your local password is right. Do you get in?
2. SSH works but `scp` to the switch is refused. Name two settings to check.
3. Ten of fifty users can browse, the rest cannot. The NAT line names a pool of ten. What is missing?
4. The website works but mail to the domain bounces. Which record?
5. After enabling DAI, only the printer is offline. Why?

<details>
<summary>Answers</summary>

1. No. A reject is final. Fallback happens only when the server does not answer.
2. `ip scp server enable`, exec authorization, and privilege 15 for the user.
3. `overload`.
4. MX, or the A record of the name it points to.
5. It has a static address, so there is no snooping entry. It needs an ARP ACL.

</details>

---

## References

- **[📖 Cisco: secure copy on Catalyst](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9500/software/release/17-6/configuration_guide/sys_mgmt/b_176_sys_mgmt_9500_cg/secure_copy.pdf)** - SCP server requirements
- **[📖 Cisco: configuring SFTP](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9500/software/release/17-16/configuration_guide/sec/b_1716_sec_9500_cg/configuring_sftp.html)** - the IOS XE SFTP client
- **[📖 Cisco: dynamic ARP inspection](https://www.cisco.com/c/en/us/td/docs/switches/lan/c9000/sec-crypto/fhs-sisf/fhs-and-sisf-configuration-guide/dynamic-arp-inspection.html)** - trust, ARP ACLs, rate limits
- **[📖 Cisco: storm control](https://www.cisco.com/c/en/us/td/docs/switches/lan/c9000/lyr2-fwd/flowcontrol-stormcontrol/flow-control-and-storm-control-configuration-guide/m-storm-control.html)** - thresholds and actions
- **[📖 Cisco: IPv6 RA guard](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/sec-vpn/b-security-vpn/m_ip6-ra-guard.html)** - policies and device roles
