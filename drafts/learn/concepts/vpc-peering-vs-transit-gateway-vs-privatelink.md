---
last-updated: 2026-12-13
difficulty: intermediate
reading-time: 9 min
---

# VPC Peering vs Transit Gateway vs PrivateLink: Connecting Networks in the Cloud

> **9-minute read. Assumes you've read [VPC explained](./vpc-explained.md).**

## The one-line answer

Use **peering** to join two networks directly, a **transit hub** to join many networks through one place, and **private service endpoints** to let one network use one service in another without joining the networks at all.

They answer three different questions:

| Question | Pattern |
|---|---|
| "Should these two networks be able to talk to each other?" | Peering |
| "Should all of these networks be able to talk to each other (and to on-premises)?" | Transit hub |
| "Should consumers be able to reach this one service, and nothing else?" | Private service endpoint |

The first two connect **networks**. The third connects a **client to a service**. That difference is the most useful thing to remember, because it decides how much of your network you expose.

## What each one is called

The ideas are the same everywhere. The names are not.

| Pattern | AWS | Azure | Google Cloud |
|---|---|---|---|
| Direct network link | VPC peering | Virtual network peering | VPC Network Peering |
| Transit hub | Transit Gateway | Virtual WAN hub (or a hub VNet you build) | Network Connectivity Center |
| Service endpoint | AWS PrivateLink | Azure Private Link (private endpoints) | Private Service Connect |

**[📖 What is VPC peering? (AWS)](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html)** - the AWS definition and its limitations

**[📖 What is a transit gateway? (AWS)](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html)** - attachments, route tables and how the hub works

**[📖 What is AWS PrivateLink?](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html)** - interface endpoints and endpoint services

**[📖 Virtual network peering (Azure)](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview)** - regional and global peering

**[📖 What is Azure Private Link?](https://learn.microsoft.com/en-us/azure/private-link/private-link-overview)** - private endpoints and Private Link service

**[📖 About Azure Virtual WAN](https://learn.microsoft.com/en-us/azure/virtual-wan/virtual-wan-about)** - the managed hub-and-spoke option

**[📖 VPC Network Peering (Google Cloud)](https://cloud.google.com/vpc/docs/vpc-peering)** - how peering and route exchange work

**[📖 Private Service Connect (Google Cloud)](https://cloud.google.com/vpc/docs/private-service-connect)** - consumer endpoints for published services

**[📖 Network Connectivity Center overview](https://cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/overview)** - the hub model on Google Cloud

## Peering: a direct link between two networks

Peering joins two private networks so that resources in each can reach the other by private IP address. Traffic stays on the provider's backbone. There is no gateway appliance to size, and no separate hourly resource for the link itself.

The rules are strict, and they are where people get caught:

- **Address ranges cannot overlap.** If both networks use `10.0.0.0/16`, you cannot peer them. This is why IP planning belongs at the start of a project (see [Multi-account strategy and landing zones](./multi-account-and-landing-zones.md)).
- **Peering is not transitive.** If A peers with B and B peers with C, A cannot reach C through B. You would need a third peering, A to C.
- **You cannot borrow the other side's gateways.** On AWS, a peered VPC cannot use your VPN, your internet gateway or your NAT gateway. Check each provider's peering page for the current list of edge-to-edge restrictions.
- **Routes are still your job.** On AWS you add a route to each side's route table and allow the traffic in security groups. Google Cloud exchanges subnet routes automatically, but you still need firewall rules.

Because it is not transitive, peering scales as a mesh. The number of links for N networks is N x (N - 1) / 2.

| Networks | Peerings for a full mesh |
|---|---|
| 3 | 3 |
| 5 | 10 |
| 10 | 45 |
| 20 | 190 |

Every one of those links also has route tables, and often firewall rules, to keep in step. Past a handful of networks, the operational cost of a mesh is usually the reason teams move to a hub.

```mermaid
flowchart LR
    A[Network A] --- B[Network B]
    B --- C[Network C]
    A -. "no path: not transitive" .- C
```

This diagram shows two peerings, A to B and B to C. A and C cannot talk, because peering does not pass traffic through the middle network.

## Transit hub: many networks through one place

A transit hub is a router that networks attach to. Each network needs one connection to the hub, not one to every other network. The hub holds route tables that decide which attachments can reach which.

On AWS, a Transit Gateway takes **attachments**: VPCs, VPN connections, Direct Connect gateways, and peering to another Transit Gateway. Azure Virtual WAN and Network Connectivity Center follow the same model, with spokes attached to a hub.

```mermaid
flowchart TB
    subgraph Spokes
        P[Production network]
        D[Dev network]
        S[Shared services network]
    end
    H[Transit hub]
    O[On-premises via VPN or dedicated link]
    P --- H
    D --- H
    S --- H
    O --- H
```

This diagram shows three networks and an on-premises site, each with one connection to the hub instead of a link to every other member.

What the hub adds over peering:

- **Linear growth.** Adding the 21st network is one attachment, not twenty peerings.
- **Transitive routing.** Traffic can cross the hub from one spoke to another, and between a spoke and on-premises.
- **Segmentation by route table.** You can attach production and dev to the same hub and still stop them talking, by giving them separate route tables. This is the hub's main control feature. Without it, a hub is just a bigger flat network.
- **One place for on-premises.** A single VPN or dedicated link at the hub serves every attached network. See [Hybrid connectivity deep dive](../../resources/networking-deep-dives/hybrid-connectivity.md).

What it costs:

- **Money.** Hubs bill per attachment and per gigabyte processed. Check each provider's current pricing page before you compare. For a pair of busy networks, a direct peering can be cheaper than sending the same traffic through a hub.
- **A shared dependency.** The hub becomes a place where a bad route change can affect every spoke.
- **Regional scope varies.** An AWS Transit Gateway is a regional resource, so reaching another region means peering gateways, which is more route design. Google Cloud's Network Connectivity Center hub is global. Check your provider's docs for how its hub spans regions.

## Private service endpoints: expose a service, not a network

Peering and hubs both give the other side a path into your address space. Sometimes that is far too much. If a vendor, another team or another account needs to call one API, you do not want them routing to your whole network.

A private service endpoint solves that. The **provider** publishes a service (on AWS, one fronted by a Network Load Balancer or Gateway Load Balancer). The **consumer** creates an endpoint in their own network. That endpoint appears as a private IP address in the consumer's subnet. Calls to that address reach the provider's service, and nothing else.

```mermaid
flowchart LR
    subgraph Consumer network
        C[Client app] --> E[Endpoint: private IP]
    end
    subgraph Provider network
        L[Load balancer] --> S[Service]
    end
    E ==> L
```

This diagram shows a client calling a private IP in its own network. The endpoint carries the call to the provider's load balancer. The provider's other resources are not reachable.

Properties that make it different:

- **One direction.** The consumer starts connections to the provider. The provider cannot start connections back into the consumer's network.
- **Overlapping address ranges are fine.** The consumer only sees one private IP in its own range, so the two networks never need to agree on addressing. This makes it the standard answer for connecting to a vendor or an acquired company whose ranges clash with yours.
- **Approval is explicit.** The provider controls which consumers may connect and can accept or reject each request.
- **It works for provider services too.** The same feature lets you reach many managed cloud services (storage, key management and so on) over private IPs instead of the public internet. On AWS these are called interface endpoints. On Azure, the equivalent is a private endpoint. On Google Cloud it is Private Service Connect.

The limits to watch: it carries one service (typically one port and protocol family behind a load balancer), not general network access, and it usually bills per endpoint-hour and per gigabyte processed. Because each endpoint is a resource in a subnet, many consumers each create their own.

## How to choose

Work through these questions in order.

1. **Do the two sides need network-level access, or just one service?** If one service, use a private service endpoint and stop. It is the smallest exposure.
2. **Do the address ranges overlap, and can you not renumber?** Then peering and hubs are ruled out. Use a service endpoint, or put NAT in the path.
3. **How many networks are involved?** A few, with a stable list: peering is simplest and cheapest. Many, or a list that keeps growing: use a hub.
4. **Is on-premises connectivity needed from many networks?** Use a hub, so the VPN or dedicated link is built once.
5. **Do you need to keep some networks apart?** Use a hub with separate route tables, or a service endpoint.

There is no fixed network count that decides this, and it is not a provider limit. The right number is where managing the mesh costs you more than running the hub.

| Situation | Choice |
|---|---|
| Two networks, one team, ranges are distinct | Peering |
| App network needs a shared database network | Peering |
| 15 accounts plus an office VPN | Transit hub |
| Prod and dev share on-premises access but must not see each other | Hub with separate route tables |
| A SaaS vendor wants to reach one internal API | Service endpoint |
| Partner's ranges overlap yours | Service endpoint |
| Private access to a managed cloud service | Service endpoint |

These combine. A common design is a hub for the company's own networks, plus service endpoints for third parties and for reaching managed services.

## A worked example

A company has 12 application networks in separate accounts, an office VPN, and one payments API run by another team that three of the networks need to call.

- **Mesh of peerings:** 66 links to build and keep routed, and on AWS the office VPN would need to reach all twelve separately because AWS peering does not pass it along. Some providers have workarounds, such as Azure gateway transit and Google Cloud custom route exchange, but each needs per-peering setup.
- **Hub:** 12 attachments plus one VPN connection. Production and non-production use separate route tables.
- **Payments API:** published as a private service. The three consuming networks create endpoints. Nobody else sees it, and the payments team never has a route into the consumers.

The hub handles "who can talk to whom", and the service endpoint handles "who can use this one thing". Neither does the other's job well.

## Common mistakes

- **Assuming peering is transitive.** It is not. The failure looks like a timeout, not an error.
- **Overlapping ranges discovered late.** Plan addressing before the first network exists.
- **A hub with one shared route table.** Everything can then talk to everything, which defeats the purpose of segmentation.
- **Forgetting the return route.** Connectivity needs routes on both sides, plus firewall or security group rules.
- **Using peering where a service endpoint was enough.** You gave a vendor a path into a whole network to reach one API.
- **Ignoring data transfer charges.** Traffic through a hub or across regions is billed. See [Cloud egress and data transfer costs](./cloud-egress-and-data-transfer-costs.md).
- **Treating the hub as invisible.** It is a shared dependency. Control who may change its routes.

## What to look at next

- **[VPC explained](./vpc-explained.md)** - subnets, route tables and the building blocks used above
- **[Multi-account strategy and landing zones](./multi-account-and-landing-zones.md)** - why you end up with many networks, and where the hub lives
- **[Hybrid connectivity deep dive](../../resources/networking-deep-dives/hybrid-connectivity.md)** - bringing on-premises into the hub
- **[Multi-cloud networking deep dive](../../resources/networking-deep-dives/multi-cloud-networking.md)** - joining networks across providers
- **[Cloud egress and data transfer costs](./cloud-egress-and-data-transfer-costs.md)** - what the traffic through these links costs
- **[Security Zero to Hero](https://security.noblerworks.com/)** - network segmentation and least privilege, on the Security sibling site

## Check yourself

Try these before you move on. Each answer is collapsed; click it to check yourself.

1. Network A is peered with B, and B is peered with C. Why can't A reach C?

    <details>
    <summary>Answer</summary>
    Peering is not transitive. Traffic does not pass through B. You need a direct A to C peering, or a hub. See: <a href="#peering-a-direct-link-between-two-networks">Peering</a>
    </details>

2. A partner's network uses the same address range as yours and needs to call one API. What do you use?

    <details>
    <summary>Answer</summary>
    A private service endpoint. Peering and hubs need non-overlapping ranges, but an endpoint is a single private IP in the consumer's own range. See: <a href="#private-service-endpoints-expose-a-service-not-a-network">Private service endpoints</a>
    </details>

3. What is the main control a transit hub gives you that a flat network does not?

    <details>
    <summary>Answer</summary>
    Route tables per attachment, so you can attach production and dev to one hub and still stop them reaching each other. See: <a href="#transit-hub-many-networks-through-one-place">Transit hub</a>
    </details>

4. Roughly how many peerings does a full mesh of 10 networks need?

    <details>
    <summary>Answer</summary>
    45, from N x (N - 1) / 2. See: <a href="#peering-a-direct-link-between-two-networks">Peering</a>
    </details>
