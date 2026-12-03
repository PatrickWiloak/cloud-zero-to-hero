---
last-updated: 2026-12-03
difficulty: any
reading-time: 4 min
---

# SRE and reliability

Site reliability engineering, observability, chaos engineering, and disaster recovery - everything in the repo about keeping systems up and knowing when they're not. SRE overlaps with [observability](./observability.md) but pulls in DR patterns, chaos engineering, multi-region design, and the certs that test those.

```mermaid
flowchart LR
  SLO[Define SLOs<br/>availability, latency, error rate] --> OBS[Observability:<br/>logs, metrics, traces]
  OBS --> DET[Detect: alerts on<br/>SLO burn]
  DET --> IR[Incident response:<br/>runbooks, on-call]
  IR --> POSTM[Postmortem +<br/>action items]
  POSTM --> CHAOS[Chaos eng:<br/>verify fixes hold]
  CHAOS --> SLO
```

---

## Learn

- [Observability basics](../learn/concepts/observability-basics.md) - logs, metrics, traces, the three pillars
- [Eventual consistency](https://data.noblerworks.com/learn/concepts/eventual-consistency/) - reliability under partial failure
- [Idempotency explained](../learn/concepts/idempotency-explained.md) - retry-safe operations are the foundation of resilience
- [Regions and availability zones](../learn/concepts/regions-and-availability-zones.md) - the geography of resilience
- [Queues vs streams](https://data.noblerworks.com/learn/concepts/queues-vs-streams/) - decoupling for reliability
- [High availability and fault tolerance](../learn/concepts/high-availability-and-fault-tolerance.md) - the nines, SPOFs, active-passive vs active-active
- [Disaster recovery: RPO and RTO](../learn/concepts/disaster-recovery-rpo-rto.md) - the four DR strategies and how to pick one
- [Well-Architected explained](../learn/concepts/well-architected-explained.md) - the reliability pillar in context

---

## Compare

- [Observability and monitoring](../resources/service-comparison-observability-monitoring.md) - CloudWatch vs Azure Monitor vs Cloud Operations vs Datadog vs New Relic
- [Messaging and queues](https://data.noblerworks.com/resources/service-comparison-messaging-queues/) - SQS, Service Bus, Pub/Sub, Kafka - decoupling layer

---

## Reference

- [Architecture pattern: disaster recovery](../resources/architecture-patterns/disaster-recovery-patterns.md) - backup/restore, pilot light, warm standby, multi-site
- [Architecture pattern: multi-region active-active](../resources/architecture-patterns/multi-region-active-active.md) - the always-on shape
- [Architecture pattern: chaos engineering](../resources/architecture-patterns/chaos-engineering-patterns.md) - failure-injection patterns
- [Architecture pattern: cell-based architecture](../resources/architecture-patterns/cell-based-architecture.md) - blast-radius reduction
- [Troubleshooting: AWS](../resources/troubleshooting/aws-troubleshooting.md), [Azure](../resources/troubleshooting/azure-troubleshooting.md), [GCP](../resources/troubleshooting/gcp-troubleshooting.md), [Kubernetes](../resources/troubleshooting/kubernetes-troubleshooting.md), [CI/CD pipelines](../resources/troubleshooting/cicd-pipeline-troubleshooting.md), [Terraform state and drift](../resources/troubleshooting/terraform-state-and-drift-troubleshooting.md)

---

## Learn from real incidents

The "Postmortem + action items" step in the flow above, as study guides built from public postmortems. Read them in this order, oldest first:

1. [AWS S3 us-east-1 outage, 2017](../resources/postmortem-aws-s3-2017.md) - a typo in a command removed far more S3 servers than intended
2. [GCP networking outage, 2019](../resources/postmortem-gcp-networking-2019.md) - a network configuration change interacted with software bugs and degraded multiple US regions for ~4 hours
3. [Cloudflare global outage from a regex, 2019](../resources/postmortem-cloudflare-regex-2019.md) - one WAF regex update brought CPUs to 100% across the global network for ~30 minutes
4. [CrowdStrike faulty content update, 2024](../resources/postmortem-crowdstrike-2024.md) - a Rapid Response Content update to the Falcon sensor on Windows caused a system crash on sensors that received it
5. [AWS us-east-1 DynamoDB DNS event, 2025](../resources/postmortem-aws-dynamodb-dns-2025.md) - a DNS fault on the DynamoDB regional endpoint started a chain of failures across many AWS services

---

## Build

- [Set up a monitoring stack](../resources/hands-on-projects/setup-monitoring-stack.md) - Prometheus + Grafana + Alertmanager
- [Run a DR drill](../resources/hands-on-projects/disaster-recovery-drill.md) - tested failover, measured RTO / RPO

---

## Prepare and practise

- [SRE, 1 hour](../resources/playlist-sre-1hour.md) - seven reads in order, ~60 minutes, start here if you are new to SRE
- [SRE interview guide](../resources/interview-prep/sre-interview.md) - reliability principles, incident management, observability and common interview scenarios

---

## Certify

Certs that test reliability and ops:

**Associate**
- [AWS SysOps / CloudOps (SOA-C02 / SOA-C03)](../exams/aws/associate/sysops-administrator-soa-c02/) - the AWS reliability cert
- [Azure Administrator (AZ-104)](../exams/azure/az-104/) - day-2 ops on Azure
- [GCP Associate Cloud Engineer](../exams/gcp/cloud-engineer/)
- [Kubernetes CKA](../exams/kubernetes/cka/) - K8s reliability

**Professional**
- [AWS DevOps Engineer Pro (DOP-C02)](../exams/aws/professional/devops-engineer-pro-dop-c02/) - the SRE-flavored AWS cert
- [Azure DevOps Engineer Expert (AZ-400)](../exams/azure/az-400/)
- [GCP Professional Cloud DevOps Engineer](../exams/gcp/cloud-devops-engineer/)
- [GCP Professional Cloud Architect](../exams/gcp/cloud-architect/) - reliability at scale

---

## Roadmap

The career-track view: **[DevOps / SRE roadmap](../resources/certification-roadmap-devops-sre.md)**.

## Related topics

- [Observability](./observability.md) - the telemetry foundation SRE depends on
- [Kubernetes](./kubernetes.md) - K8s ops is the modern SRE day job
- [FinOps](./finops.md) - reliability and cost are sibling concerns
