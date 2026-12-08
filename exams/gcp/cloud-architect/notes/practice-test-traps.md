---
last-updated: 2026-12-07
applies-to: Professional Cloud Architect exam guide v6.1, checked 2026-12-01
difficulty: advanced
reading-time: 25 min
---

# Practice-Test Traps: Lessons From Missed Questions

Every section here comes from a practice question that was answered wrong, or right for a shaky reason. Each one states the trap, the rule that beats it, and the AWS service you already know, so the GCP name sticks. The connectivity guide in the middle is the one to reread before the exam: VPN, Interconnect, peering, PSC and the serverless connectors are where most "looks right" answers hide.

**[📖 Professional Cloud Architect exam guide (PDF)](https://services.google.com/fh/files/misc/professional_cloud_architect_exam_guide_english.pdf)** - the sections the exam follows.

## How to read the question

These habits fixed more misses than any single fact.

1. **"Select TWO" usually means two alternatives, not two parts.** When every option is a complete design (a compute half plus a storage half), each correct option must work on its own. You would build one of them, never both. When the options are steps ("Create...", "Grant...", "Enable..."), they are parts you do together.
2. **Check the storage half before the compute half.** An option with perfect compute and the wrong data store is wrong. Match the store to the access pattern first.
3. **"Ensure compliance with GDPR / HIPAA / PCI" wants the whole strategy.** No single tool makes you compliant. Security Command Center detects, IAM restricts, but only a complete data protection strategy *ensures*. Any option saying Google's certifications make you compliant is wrong: shared responsibility means your side is still yours.
4. **Do the math when you get a size and a bandwidth.** The answer turns on hours versus weeks, not on the size alone. See [the transfer table](#data-transfer-pick-by-transfer-time).
5. **Ask which direction the traffic flows.** Users coming *in* to an app: IAP, Cloud Armor, load balancer. The app going *out* to a database or on-premises: a network path (VPN, Interconnect, a serverless connector, PSC).
6. **Never trust the dying machine.** If the fix depends on code running on an instance that is being preempted or deleted, it is the trap. React to the event the platform records instead.
7. **Diagnose before you fix.** When the ask is "let the specialist troubleshoot", an option that changes config (a new template, new network settings) is guessing. Pick the one that keeps the broken thing alive and grants access.
8. **Least change wins.** If a one-setting fix exists, don't pick the option that re-addresses or re-architects.
9. **Lookalike names are written to catch you.** VPC Service Controls is not a firewall. Private Google Access, Private Service Connect and Private Services Access are three different things. Storage Transfer Service is not a network connection.

## Hybrid and private connectivity: what each one is and when to pick it

### The building blocks

- **Cloud Router** - a managed BGP speaker in your VPC. It learns and advertises routes for HA VPN and Interconnect. Custom route advertisements let you share only chosen subnets, which is how you avoid overlapping ranges.
- **HA VPN** - IPsec tunnels over the public internet between your VPC and another network (on-premises, another cloud, or another VPC). Encrypted, quick to set up, cheap. About 3 Gbps per tunnel; add tunnels for more. 99.99% SLA when both gateway interfaces have tunnels. AWS: Site-to-Site VPN.
- **Classic VPN** - the older single-interface VPN with a 99.9% SLA. If an option offers HA VPN instead, pick HA VPN.
- **Dedicated Interconnect** - your own physical fiber from your data center router to Google, in a colocation facility. 10 or 100 Gbps circuits, bundled for more (3 x 10 Gbps = 30 Gbps). Private, low latency, never touches the internet, not encrypted by default (add HA VPN over Interconnect or MACsec if encryption is required). AWS: Direct Connect dedicated connection.
- **Partner Interconnect** - the same private path, but through a service provider. 50 Mbps to 50 Gbps. Pick it when you can't reach a Google colocation facility or need less than 10 Gbps. AWS: Direct Connect hosted connection.
- **Cross-Cloud Interconnect** - a dedicated physical link from Google to another cloud (AWS, Azure, Oracle, Alibaba). Pick it for high-bandwidth private links between clouds.
- **VPC Network Peering** - joins two VPCs (same or different organizations) so they route to each other by internal IP. Shares *all* subnet routes, so **no subnet ranges may overlap** anywhere in either VPC. Not transitive: A-B and B-C does not give A-C. AWS: VPC peering.
- **Shared VPC** - one host project owns the network; service projects in the same organization put their resources in it. Central network control, separate billing and IAM per project. It is not a way to connect two organizations.
- **Network Connectivity Center** - a hub that connects many VPCs, VPNs and Interconnects with transitive routing. AWS: Transit Gateway.
- **Private Google Access** - a subnet setting. VMs with no external IP can reach Google APIs (Cloud Storage, BigQuery). No endpoint to create. The simplest answer to "private VMs need to reach Cloud Storage".
- **Private Service Connect (PSC)** - gives one service a private IP *inside your VPC*. The consumer creates an endpoint; the producer publishes the service with a service attachment in front of an internal load balancer. Works across projects and organizations, **overlapping IP ranges don't matter**, traffic is one direction (consumer to producer), and the consumer sees only that one service. Works for Google APIs, Google-managed services and **your own apps**. AWS: PrivateLink (interface endpoint plus endpoint service behind an NLB).
- **Private Services Access** - the older peering-based way to give Cloud SQL, Memorystore and similar managed services a private IP in your VPC. You reserve a range and Google peers to it.
- **Serverless VPC Access connector** - lets serverless apps (App Engine standard, Cloud Run, Cloud Run functions) send traffic into your VPC, and from there over VPN or Interconnect to on-premises. AWS: putting a Lambda in a VPC.
- **Direct VPC egress** - the newer way for Cloud Run to send traffic into a VPC without a connector. Recommended for Cloud Run where available.
- **Cloud NAT** - lets private VMs reach *out* to the internet without an external IP. Outbound only. It does nothing for on-premises connectivity. AWS: NAT gateway.

### Pick one

| The question says... | Pick | Not |
|---|---|---|
| On-premises to GCP, fast and cheap, a few Gbps, encryption fine | **HA VPN** | Interconnect (overkill, weeks to provision) |
| On-premises to GCP, 10+ Gbps, low latency, private, Google-recommended | **Dedicated Interconnect** (bundle 10 Gbps links) | VPN (bandwidth), Cloud CDN (that's for internet users) |
| Same, but no colocation access or under 10 Gbps | **Partner Interconnect** | Dedicated |
| GCP to AWS or Azure, high bandwidth, private | **Cross-Cloud Interconnect** | Dedicated Interconnect (that's for your own data center) |
| Two VPCs, full two-way routing, **no overlapping ranges** | **VPC Network Peering** | VPN (more parts than needed) |
| Two VPCs or two orgs **with overlapping ranges**, share only some subnets | **HA VPN + Cloud Router custom advertisements** | Peering (refuses to create), Interconnect (for on-premises) |
| Expose one app to another team, org or customer privately, IPs may overlap | **Private Service Connect** | Peering, VPN |
| Many VPCs and on-premises sites need transitive routing | **Network Connectivity Center** | Chains of peering (not transitive) |
| Private VMs need Google APIs | **Private Google Access** (or a PSC endpoint for Google APIs if you want a specific IP) | Cloud NAT |
| Private VMs need the internet | **Cloud NAT** | Private Google Access |
| App Engine standard, Cloud Run or functions need a private IP or on-premises | **Serverless VPC Access connector** (Cloud Run: or Direct VPC egress) + VPN/Interconnect | IAP, a load balancer |
| App Engine flexible or GKE needs on-premises | **Cloud VPN or Interconnect** (they already live in your VPC) | IAP |
| Central network team, many projects, one org | **Shared VPC** | Peering every project |

```mermaid
flowchart TB
  Q{What are you connecting?}
  Q -->|On-premises data center| BW{Bandwidth and latency?}
  BW -->|Few Gbps, internet OK, fast setup| VPN[HA VPN]
  BW -->|10+ Gbps, low latency, can reach colo| DI[Dedicated Interconnect]
  BW -->|Under 10 Gbps or no colo| PI[Partner Interconnect]
  Q -->|Another cloud| CCI[Cross-Cloud Interconnect or HA VPN]
  Q -->|Another VPC| OV{Any overlapping subnets?}
  OV -->|No, want full routing| PEER[VPC Network Peering]
  OV -->|Yes, need whole subnets| VPN2[HA VPN + Cloud Router custom advertisements]
  OV -->|Yes or no, only one service| PSC[Private Service Connect]
  Q -->|Google APIs from private VMs| PGA[Private Google Access]
  Q -->|Serverless app to private network| SVA[Serverless VPC Access connector or Direct VPC egress]
```

The diagram reads top to bottom: start from what you are connecting, then let bandwidth (for on-premises) or overlapping ranges (for VPC to VPC) decide.

## Security lookalikes: what each one controls

Ask *what* is being controlled, then pick.

| Controls | Tool | Misses that came from it |
|---|---|---|
| Packets between VMs, ports, tiers | **VPC firewall rules** with network tags or service accounts as source and target | Picked VPC Service Controls for web, API and DB tiers |
| Firewall rules every project must obey | **Hierarchical firewall policies** (org or folder) | |
| Data leaving Google services (BigQuery, Cloud Storage), even with stolen credentials | **VPC Service Controls** | |
| Who may call an API or change a resource | **IAM** | |
| Which *people* reach a web app, no VPN | **IAP** | Picked IAP for an app connecting to an on-premises database |
| SSH or RDP to VMs with no external IP | **IAP TCP forwarding** + OS Login | Bastion hosts are the legacy answer |
| SQL injection, DDoS, geo or IP blocking at the load balancer | **Cloud Armor** | |

- **VPC Service Controls** - a perimeter around Google-managed services so data can't be copied out of it, even by someone holding valid keys. Clue words: exfiltration, stolen credentials, service perimeter. It never sees VM-to-VM traffic.
- **VPC firewall rules** - stateful, allow and deny with priorities, attached to the VPC and aimed at VMs by tag or service account. Implied deny for ingress, allow for egress. They do the jobs of both AWS security groups and NACLs. A tag plays the part of "allow from security group X".
- **Health check ranges** - load balancer health checks come from Google's probe ranges `35.191.0.0/16` and `130.211.0.0/22`, not from the load balancer or the internet. Without a firewall rule allowing them, healthy VMs fail their checks and a MIG keeps replacing them. The rule that fixes it names those **source ranges**; a target tag alone only says which VMs the rule covers. Best practice is both (target tag + source ranges). Public IPs and longer check intervals are traps. IAP TCP forwarding uses `35.235.240.0/20`. AWS: allow from the ALB's security group.
- **Routes** - decide where packets go, never whether they are allowed. A route can't block web-to-database traffic.
- **Identity-Aware Proxy (IAP)** - checks a user's identity and IAM role on every request before it reaches the app. It can front on-premises apps too, so the rule is not "cloud only"; the rule is "a person logging in", not "an app connecting". AWS: Verified Access, or ALB with Cognito.

## Storage: match the store to the access pattern

| Need | Fits | Doesn't |
|---|---|---|
| Structured records, fast lookups by key, scales on its own | **Firestore / Datastore**, **Bigtable** (very large scale) | Cloud Storage |
| Relational, regional, moderate scale | **Cloud SQL** | |
| Relational, global, horizontal scale | **Spanner** | |
| Files, blobs, backups, archives | **Cloud Storage** | Per-user lookups |

Missed: a landing page collecting user preferences at 200 to 1,000,000 clicks. Correct pair: App Engine + Datastore, and a managed instance group + Bigtable. Cloud Run + Cloud Storage was wrong because Cloud Storage can't serve quick per-user lookups. A managed instance group counts as managed (autoscaling, autohealing).

- **Static site** - Cloud Storage bucket + external HTTPS load balancer + Cloud CDN, or Firebase Hosting. Cloud Run can serve static files too, but needs compute; a page that *takes input* needs compute plus a database.

## Data transfer: pick by transfer time

Work out the time first. 10 TB over 1 Gbps is about 22 hours, so send it online; a Transfer Appliance takes weeks to ship and costs more.

| Data | 100 Mbps | 1 Gbps | 10 Gbps |
|---|---|---|---|
| 1 TB | ~1 day | ~2.5 hours | ~15 minutes |
| 10 TB | ~10 days | ~1 day | ~2.5 hours |
| 100 TB | ~3 months | ~10 days | ~1 day |
| 1 PB | years | ~3 months | ~10 days |

- **gcloud storage cp** - one-time copies that finish in hours or days over the link you have. Parallel uploads use the full bandwidth.
- **Storage Transfer Service** - managed, scheduled, incremental copies into Cloud Storage from S3, Azure Blob, other buckets, URL lists or on-premises file systems (with agents). It moves data; it does not create a network connection. AWS: DataSync.
- **Transfer Appliance** - a shipped storage device for when the online transfer would take weeks or months. AWS: Snowball.
- **BigQuery Data Transfer Service** - loads SaaS and scheduled sources into BigQuery. It does not load Cloud Storage from on-premises databases.
- **Database Migration Service** - moves databases (MySQL, PostgreSQL, SQL Server, Oracle) into Cloud SQL or AlloyDB.

## Operations: logs, audit and events

- **Google Cloud Observability** - the umbrella name. Formerly Operations Suite, before that Stackdriver. All three names mean the same tools. AWS: CloudWatch + X-Ray.
- **Cloud Monitoring** - metrics, dashboards, alerting, uptime checks. Works without an agent for hypervisor metrics (CPU, disk I/O, network).
- **Cloud Logging** - log storage, search and routing.
- **Ops Agent** - installed on Compute Engine VMs for memory, disk space, process metrics, app logs and third-party apps. Replaces the legacy Monitoring (collectd) and Logging (fluentd) agents. Not needed on GKE, Cloud Run or App Engine. AWS: CloudWatch agent.
- **Cloud Trace** - latency across services. AWS: X-Ray.
- **Cloud Profiler** - which code uses CPU or memory. AWS: CodeGuru Profiler.
- **Error Reporting** - groups exceptions and alerts on new ones.
- **Cloud Audit Logs** - the CloudTrail of GCP, stored in Cloud Logging.
- **Admin Activity audit logs** - config and metadata writes. Always on, free, can't be disabled, 400 days.
- **Data Access audit logs** - reads of config (ADMIN_READ) and reads or writes of user data (DATA_READ, DATA_WRITE). Off by default except BigQuery, paid, 30 days. "Who viewed the config" needs these turned on, unlike AWS where management reads are logged by default.
- **System Event audit logs** - changes Google made, such as live migration or preemption. Always on, free.
- **Policy Denied audit logs** - requests blocked by VPC Service Controls.
- **Log sink** - a routing rule: a filter plus a destination. Cloud Storage to archive, BigQuery to analyze, Pub/Sub to trigger something or stream to a SIEM, another bucket or project to centralize. An aggregated sink at the org or folder level collects every project. AWS: a CloudWatch Logs subscription filter, plus S3 export and an org trail.
- **Access Transparency** - logs of Google staff accessing your data. No AWS equivalent.

Missed: preemptible VMs in a MIG leave stale Redis keys because the shutdown script dies first. Answer: a log sink filtered to the instance-removed audit events, sent to Pub/Sub, triggering the cleanup function. Pushing a Pub/Sub message from the shutdown script still trusts the dying VM. Make the function idempotent, because Pub/Sub delivers at least once. AWS: an EventBridge rule or ASG lifecycle hook to Lambda.

Missed: MIG instances restart in a loop on failed health checks, and a specialist must troubleshoot. Answer: disable the health check (autohealing) so the VMs stay up, and grant SSH access. A new template guesses at a fix; a rolling restart is one more restart; shrinking the group still autoheals. AWS: suspend the ReplaceUnhealthy process or put the instance in Standby.

## Compute and scaling

- **Horizontal Pod Autoscaler (HPA)** - changes the number of pods. Use for traffic spikes on stateless apps.
- **Vertical Pod Autoscaler (VPA)** - changes each pod's CPU and memory requests. Use for right-sizing, apps that can't run as several copies, and recommendation-only mode (updateMode Off). It may restart pods. Don't run it with HPA on the same CPU or memory metric.
- **Cluster Autoscaler** - adds and removes nodes when pods can't be scheduled or nodes sit idle. Pair it with HPA for "scale nodes on CPU load".
- **Node auto-provisioning** - creates new node pools with machine types that pending pods need. Extends the Cluster Autoscaler; it doesn't scale pods.
- **GKE Autopilot** - Google runs the nodes. Often the answer for "minimal ops" on Kubernetes.
- **App Engine standard** - runs in Google's sandbox outside your VPC; needs a Serverless VPC Access connector to reach private IPs.
- **App Engine flexible** - runs on Compute Engine VMs inside your VPC, so it can use a VPN or Interconnect directly.

## Data processing

| Service | What it is | Pick when | AWS |
|---|---|---|---|
| **Dataflow** | Managed Apache Beam, batch and streaming, serverless | New pipelines, streaming from Pub/Sub | Glue ETL, Managed Service for Apache Flink |
| **Dataproc** | Managed Spark and Hadoop clusters | Existing Spark or Hadoop jobs, minimal code changes | EMR |
| **Serverless for Apache Spark** | Spark jobs with no cluster (was Dataproc Serverless) | Spark with minimal ops | EMR Serverless |
| **Dataprep** | Visual, no-code data cleaning (partner-run, runs on Dataflow) | Analysts cleaning data without code | Glue DataBrew |
| **Data Fusion** | Visual pipeline builder with connectors | No-code ETL from many sources | Glue Studio |
| **Dataform** | SQL transformations inside BigQuery | Data already in BigQuery | dbt-style |

Dataproc habits the exam rewards: keep data in Cloud Storage not HDFS, use short-lived clusters per job, and use Spot secondary workers for fault-tolerant batch.

## AWS to GCP quick map

| AWS | GCP |
|---|---|
| Security groups + NACLs | VPC firewall rules (stateful, allow and deny, priorities) |
| Firewall Manager | Hierarchical firewall policies |
| Route table per subnet | Routes per VPC (can target network tags) |
| NAT gateway | Cloud NAT |
| Transit Gateway | Network Connectivity Center |
| Site-to-Site VPN | HA VPN |
| Direct Connect (dedicated / hosted) | Dedicated / Partner Interconnect |
| PrivateLink, interface endpoints | Private Service Connect |
| Gateway endpoint for S3 | Private Google Access |
| Lambda in a VPC | Serverless VPC Access connector |
| SSM Session Manager | IAP TCP forwarding + OS Login |
| Verified Access, ALB + Cognito | Identity-Aware Proxy |
| WAF + Shield | Cloud Armor |
| Data perimeter (endpoint policies + SCPs) | VPC Service Controls |
| CloudWatch / CloudWatch agent / X-Ray | Cloud Monitoring + Logging / Ops Agent / Cloud Trace |
| CloudTrail management / data events | Admin Activity / Data Access audit logs |
| Logs subscription filter | Log sink |
| Auto Scaling group | Managed instance group |
| Elastic Beanstalk | App Engine |
| DynamoDB | Firestore / Datastore (Bigtable at very large scale) |
| RDS | Cloud SQL |
| DataSync / Snowball | Storage Transfer Service / Transfer Appliance |
| EMR / EMR Serverless | Dataproc / Serverless for Apache Spark |
