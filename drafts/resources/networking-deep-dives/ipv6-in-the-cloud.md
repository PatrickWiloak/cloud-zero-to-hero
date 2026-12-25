---
last-updated: 2026-12-20
difficulty: intermediate
reading-time: 9 min
---

# IPv6 in the Cloud

> **9-minute read. Assumes you know what a VPC is: see [VPC explained](../../learn/concepts/vpc-explained.md).**

## The short answer

Turn on IPv6 in the cloud as **dual-stack**: keep IPv4 and add IPv6 next to it. Give your public edge (load balancer, CDN, DNS) IPv6 first. Leave your private internals on IPv4 until you have a reason to move them.

The reason to do it is not fashion. IPv4 addresses are scarce, public IPv4 addresses cost money on at least one major cloud, and a growing share of mobile and ISP users reach you over IPv6 anyway. The reason to go slowly is that IPv6 changes one habit: **there is no NAT by default, so a public IPv6 address with a route to the internet is reachable unless a firewall blocks it.**

## What actually changes

| Topic | IPv4 habit | IPv6 reality |
|---|---|---|
| Address supply | Scarce, you plan around it | Effectively unlimited, you stop rationing |
| Private vs public | Private ranges (RFC 1918) plus NAT | Public addresses are globally unique; "private" is usually a routing and firewall decision (private IPv6 ranges exist too) |
| Outbound-only access | NAT gateway | No NAT needed; you block inbound instead |
| Subnet size | You pick a size to fit your hosts (limits differ by cloud) | Almost always a /64 |
| DNS record | `A` | `AAAA` (see [DNS explained](../../learn/concepts/dns-explained.md)) |
| Firewall rules | One rule set | A second rule set: IPv6 needs its own entries |

Two of those rows cause nearly all the incidents. Read them again: IPv6 needs its own firewall rules, and a missing rule can mean *open*, not *closed*, depending on the layer.

## How each cloud does it

All three support dual-stack. The details differ.

### AWS

- A VPC can get an IPv6 CIDR from Amazon's pool, from your own range (BYOIP) or from IPAM. With an Amazon-provided CIDR, the VPC gets a **/56** and each subnet gets a **/64** out of it. Other sources can allow other sizes, so check the VPC docs for your case.
- Public IPv6 addresses on AWS are globally unique. AWS also offers **private IPv6 addresses** through IPAM, which are never advertised to the internet and cannot reach it directly, even through an egress-only internet gateway. For public ranges, **outbound-only** access you use an **egress-only internet gateway**, which allows connections your instances start and blocks connections started from the internet. It is the IPv6 counterpart of what a NAT gateway does for IPv4.
- You can run **dual-stack subnets** or **IPv6-only subnets**. An IPv6-only subnet that needs to reach an IPv4-only service uses **DNS64 and NAT64**.
- Public IPv4 addresses are billed hourly, in use or not. That is a real incentive to put more of the stack on IPv6. Check the current rate on the pricing page before you plan around it.

**[📖 IP addressing for your VPCs and subnets](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-ip-addressing.html)** - how AWS assigns IPv4 and IPv6 ranges to VPCs and subnets.

**[📖 Enable outbound IPv6 traffic using an egress-only internet gateway](https://docs.aws.amazon.com/vpc/latest/userguide/egress-only-internet-gateway.html)** - the outbound-only pattern.

**[📖 IPv6 on AWS whitepaper](https://docs.aws.amazon.com/whitepapers/latest/ipv6-on-aws/ipv6-on-aws.html)** - the vendor's own adoption guidance.

**[📖 Amazon VPC pricing](https://aws.amazon.com/vpc/pricing/)** - where the public IPv4 charge is published.

### Azure

- A virtual network is dual-stack: you add an IPv6 address space to a network that **also keeps IPv4**. Azure virtual networks are not IPv6-only.
- IPv6 subnets are **/64**.
- Public load balancers and public IP addresses can carry IPv6, and network security groups take IPv6 rules.
- Some services lag others. Before you design around IPv6, confirm each service you depend on in the current limitations list.

**[📖 What is IPv6 for Azure Virtual Network?](https://learn.microsoft.com/azure/virtual-network/ip-services/ipv6-overview)** - supported scenarios and current limitations.

### Google Cloud

- You enable IPv6 per **subnet**, as a **dual-stack** or **IPv6-only** subnet (custom mode VPC networks only), and choose an **external** or **internal** IPv6 access type.
- Internal IPv6 uses unique local addresses (ULA) from a range allocated to the VPC network. External IPv6 uses globally routable addresses.
- Each VM with IPv6 gets a small range of addresses, not a single address, so do not assume one VM equals one IPv6 address in firewall rules and logs.

**[📖 IPv6 addresses](https://cloud.google.com/vpc/docs/ipv6-addresses)** - subnet access types and address ranges on Google Cloud.

## The firewall trap

On IPv4, an instance with a private address is unreachable from the internet by default because it has no route in. On IPv6 there is no NAT hiding it. If the instance has a public IPv6 address, a route to an internet gateway and an allow rule, it is reachable. That is the design, not a flaw. But it means your mental model of "it's in a private subnet, so it's safe" needs a second check.

```mermaid
flowchart TB
    Internet((Internet)) --> LB[Dual-stack load balancer]
    LB --> App[App instances]
    App --> DB[(Database)]
    App -. outbound IPv6 .-> EO[Egress-only gateway]
    EO --> Internet
    Internet -. inbound IPv6 blocked .-x DB
```

The diagram shows the safe shape: the internet reaches only the load balancer, the app calls out through an egress-only path, and the database has no inbound route or allow rule from the internet.

Checklist before you enable IPv6 on a subnet:

1. **Mirror every IPv4 firewall rule for IPv6.** Security groups, network security groups and VPC firewall rules are separate for each family in many places.
2. **Check route tables.** A `::/0` route to an internet gateway makes a subnet public for IPv6. Use an egress-only gateway for private subnets.
3. **Check host firewalls and Kubernetes network policies.** Some only match IPv4 CIDRs.
4. **Review the security tooling.** WAF rules, IP allowlists and log parsers that assume IPv4 will silently miss IPv6. For the security side, see the [Security Zero to Hero](https://security.noblerworks.com/) site.

## A worked example: add IPv6 to a public web app

Starting point: a web app behind a load balancer, app servers in private subnets, a managed database, DNS in front. IPv4 only.

1. **Add an IPv6 range to the network** and give the public subnets (where the load balancer lives) IPv6 /64s.
2. **Switch the load balancer to dual-stack.** Now it accepts both families and still talks to your app over IPv4 inside. Your app code does not change. See [Load balancing explained](../../learn/concepts/load-balancing-explained.md).
3. **Add `AAAA` records** next to the existing `A` records. Use the same health checks. A `AAAA` record that points at a broken IPv6 path is worse than no record, because some clients will try it first.
4. **Put a CDN in front if you have one.** Most CDNs already speak IPv6 to clients and IPv4 to your origin, which is the cheapest win. See [CDN explained](../../learn/concepts/cdn-explained.md).
5. **Update logs and rate limits.** Make sure your access logs store the IPv6 address and that per-IP rate limiting treats a /64 as one client, not each address as a separate one. A single user can hold a whole /64.
6. **Test from an IPv6-only vantage point** (`curl -6 https://example.com`) and confirm the TLS certificate, redirects and health checks all work.

The private tier stays IPv4. You get IPv6 reach for users and you did not touch the database.

## Where IPv6 breaks

- **IPv4-only dependencies.** A third-party API, package registry or SaaS endpoint with no `AAAA` record cannot be reached from an IPv6-only subnet without NAT64. Test before you remove IPv4 from a workload.
- **Client fallback delays.** Clients usually try IPv6 first and fall back to IPv4 ("Happy Eyeballs"). A half-working IPv6 path shows up as slow connects for some users, not as an outage. Watch connect time by address family.
- **Address planning mistakes.** Because space is huge, teams skip planning. Do not. Pick a consistent scheme for subnets by environment and tier so routing and firewall rules summarize cleanly.
- **Peering and hybrid links.** Check that your peering, transit and VPN or direct-connect links carry IPv6 routes. See [VPC peering vs Transit Gateway vs PrivateLink](../../learn/concepts/vpc-peering-vs-transit-gateway-vs-privatelink.md) for the building blocks, and [Hybrid connectivity](./hybrid-connectivity.md) for the on-premises side.
- **Cost surprises are rare, but check.** Data transfer pricing is generally set per direction and destination, not per IP family, but confirm on the vendor's pricing page. See [Cloud egress and data transfer costs](../../learn/concepts/cloud-egress-and-data-transfer-costs.md).

## Decision rules

- **Public web or API, user-facing:** dual-stack the edge now.
- **Mobile-heavy audience:** do it sooner; mobile carriers are often IPv6-first.
- **Private internal services:** stay on IPv4 until you run short of addresses or a platform needs it.
- **Huge Kubernetes clusters running out of pod IPs:** this is where IPv6 or dual-stack pays off most. Check your managed Kubernetes service's current support first.
- **IPv6-only anything:** only after you have inventoried every IPv4-only dependency.

## What to look at next

- **[VPC explained](../../learn/concepts/vpc-explained.md)** - the network that holds all of this
- **[Multi-cloud networking](./multi-cloud-networking.md)** - address planning across providers
- **[DNS deep dive](./dns-deep-dive.md)** - `AAAA` records and health-checked routing
- **[Load balancing deep dive](./load-balancing-deep-dive.md)** - dual-stack listeners in detail

## Check yourself

1. Why does IPv6 not need a NAT gateway for outbound-only access?

    <details>
    <summary>Answer</summary>
    Public IPv6 addresses are globally unique, so there is nothing to translate. You block inbound connections instead, for example with an egress-only internet gateway on AWS. See: <a href="#the-firewall-trap">The firewall trap</a>
    </details>

2. What is the safest first step to adopt IPv6 on a public web app?

    <details>
    <summary>Answer</summary>
    Make the edge dual-stack: load balancer or CDN plus `AAAA` records, with the private tiers staying IPv4. See: <a href="#a-worked-example-add-ipv6-to-a-public-web-app">A worked example</a>
    </details>

3. Why can per-IP rate limiting misbehave on IPv6?

    <details>
    <summary>Answer</summary>
    One user can control a whole /64, so treating every address as a separate client lets them dodge the limit. Count the /64 as one client. See: <a href="#a-worked-example-add-ipv6-to-a-public-web-app">A worked example</a>
    </details>
