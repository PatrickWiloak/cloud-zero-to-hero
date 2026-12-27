---
last-updated: 2026-12-27
difficulty: intermediate
reading-time: 9 min
---

# Object Storage Classes and Lifecycle Rules

> **9-minute read. Assumes you've read [Object, block, and file storage](./object-block-file-storage.md).**

## The one-line answer

A storage class is a price tag on your objects: the colder the class, the cheaper it is to store them and the more it costs (in money, time or both) to read them. A lifecycle rule is a written instruction that moves objects to a colder class, or deletes them, as they age. Together they stop you paying hot-storage prices for data nobody has touched in a year.

The catch is that cold storage is not free storage. Every cold class has a **minimum storage duration**, and most have a **retrieval fee**. A rule that moves the wrong data at the wrong time can cost more than it saves.

## The three-tier mental model

All three big clouds sell the same idea in slightly different packaging.

| Idea | AWS S3 | Azure Blob Storage | Google Cloud Storage |
|---|---|---|---|
| Hot: read often | Standard | Hot | Standard |
| Infrequent: read monthly | Standard-IA, One Zone-IA | Cool | Nearline |
| Cold: read a few times a year | Glacier Instant Retrieval | Cold | Coldline |
| Archive: compliance, almost never | Glacier Flexible Retrieval, Glacier Deep Archive | Archive | Archive |
| Let the cloud decide | Intelligent-Tiering | (lifecycle rules on last access time) | Autoclass |

Minimum storage durations, as documented by each vendor at the time of writing:

| Class | Minimum duration |
|---|---|
| S3 Standard-IA, One Zone-IA | 30 days |
| S3 Glacier Instant Retrieval, Glacier Flexible Retrieval | 90 days |
| S3 Glacier Deep Archive | 180 days |
| Azure Cool | 30 days |
| Azure Cold | 90 days |
| Azure Archive | 180 days |
| GCS Nearline | 30 days |
| GCS Coldline | 90 days |
| GCS Archive | 365 days |

Delete or move an object before its minimum is up and you are still billed for the remaining days. That is called an **early deletion charge**.

**[📖 Amazon S3 storage classes](https://aws.amazon.com/s3/storage-classes/)** - the current list of classes, minimum durations and retrieval behavior

**[📖 Azure Blob access tiers](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview)** - Hot, Cool, Cold and Archive, with minimum retention for each

**[📖 Cloud Storage classes](https://cloud.google.com/storage/docs/storage-classes)** - Standard, Nearline, Coldline and Archive, with minimum storage durations

## What "cold" actually costs you

Price per gigabyte stored is only one of four numbers. Look at all four before you pick a class.

1. **Storage price per GB-month.** Falls as the class gets colder.
2. **Retrieval fee per GB.** Zero in the hot class, rising as you go colder.
3. **Request price.** Reads and writes are billed per thousand, and colder classes charge more.
4. **Minimum duration and minimum object size.** Some classes bill every object as if it were at least a set size. S3 Standard-IA and Glacier Instant Retrieval use a 128 KB minimum billable size, for example.

Prices change often and differ by region. Use each vendor's pricing page and calculator for real numbers. This page deliberately gives none.

### Instant versus offline

This is the distinction that surprises people most.

- **Online cold classes** return data in milliseconds, like hot storage. S3 Glacier Instant Retrieval, Azure Cool and Cold, and all four GCS classes (including Archive) work this way. You pay in retrieval fees, not in waiting.
- **Offline classes** do not serve reads at all until you restore the object. S3 Glacier Flexible Retrieval and Deep Archive, and Azure Archive, work this way. A restore takes minutes to hours depending on the option you pay for. Azure documents rehydration from Archive as taking up to 15 hours at standard priority, with a high-priority option for small objects. S3 Glacier Flexible Retrieval offers expedited, standard and bulk retrievals with different speeds and prices.

If an application reads the object directly, an offline class will break it. Put offline classes behind a process that expects to wait.

**[📖 Rehydrate blob data from the Archive tier](https://learn.microsoft.com/en-us/azure/storage/blobs/archive-rehydrate-overview)** - how Azure restores archived blobs and the priority options

**[📖 Restoring an archived S3 object](https://docs.aws.amazon.com/AmazonS3/latest/userguide/restoring-objects.html)** - retrieval tiers and how long each takes

## How lifecycle rules work

A lifecycle rule is a filter plus one or more actions plus a time condition.

- **Filter:** which objects the rule applies to. Usually a prefix (`logs/`), a tag, or an object-size range.
- **Condition:** usually age in days since creation. Azure can also use days since last modification or last access.
- **Action:** move to another class (a **transition**), or delete (an **expiration**).

The rules are evaluated by the platform on its own schedule, not instantly. Azure documents that lifecycle management runs once a day. S3 and GCS also act asynchronously, so an object is not moved at the exact second it turns 30 days old.

```mermaid
flowchart LR
    A[Day 0: Hot / Standard] -->|30 days| B[Infrequent: IA / Cool / Nearline]
    B -->|90 days| C[Cold or Archive]
    C -->|7 years| D[Expire: delete]
    A -.->|Incomplete uploads, old versions| D
```

This diagram shows a typical log-retention rule set: data starts hot, moves to infrequent and then archive as it ages, and is finally deleted. The dotted line is the cleanup rules people forget.

### The cleanup rules everyone forgets

The cheapest savings often come from deleting things, not from moving them.

- **Abort incomplete multipart uploads.** Failed large uploads leave invisible parts that you are billed for. S3 and GCS both have a rule action for this.
- **Expire noncurrent versions.** If versioning is on, every overwrite keeps the old copy. Without a rule, old versions pile up forever.
- **Remove expired delete markers.** On a versioned S3 bucket, delete markers with no versions behind them are clutter.
- **Expire temporary prefixes.** `tmp/`, `exports/` and build artifacts rarely need to live past a few weeks.

**[📖 Managing the lifecycle of S3 objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)** - transitions, expirations and the constraints on each

**[📖 Azure Blob lifecycle management overview](https://learn.microsoft.com/en-us/azure/storage/blobs/lifecycle-management-overview)** - policy structure, rule conditions and the daily run

**[📖 Cloud Storage Object Lifecycle Management](https://cloud.google.com/storage/docs/lifecycle)** - conditions such as age and number of newer versions, and the available actions

## Platform differences that bite

For a side-by-side of the storage services themselves, see the [storage service comparison](../../resources/service-comparison-storage.md).

- **S3 transition rules have a waterfall.** A lifecycle rule can only move objects to colder classes in a defined order, and S3 documents a minimum of 30 days in S3 Standard before a lifecycle transition to Standard-IA or One Zone-IA.
- **Small objects.** S3 lifecycle transitions do not move objects under 128 KB by default, because they would cost more in IA than in Standard. You can override that with an object-size filter, but check the maths first.
- **Archive overhead on S3.** Glacier Flexible Retrieval and Deep Archive add a small amount of metadata per object. For millions of tiny objects, the overhead can outweigh the saving. Bundle small files into larger archives first.
- **GCS only goes colder.** A lifecycle `SetStorageClass` action moves objects to a colder class, not back to Standard. To warm data up you rewrite it.
- **Azure Archive is set per blob.** A blob in Archive is offline, and you must rehydrate it to Hot, Cool or Cold before reading.
- **One Zone classes lose the multi-zone copy.** S3 One Zone-IA stores data in a single Availability Zone, so the loss of that zone can lose the data. Use it only for data you can regenerate. See [Regions and availability zones](./regions-and-availability-zones.md).

## Let the cloud decide: Intelligent-Tiering and Autoclass

If you cannot predict access patterns, automatic tiering moves objects for you based on observed use.

**S3 Intelligent-Tiering** moves objects between access tiers automatically. It charges a small monitoring and automation fee per object, has no retrieval fees for moving between its automatic tiers, and does not auto-tier objects under 128 KB. Optional archive tiers have to be switched on.

**GCS Autoclass** moves each object between Standard, Nearline, Coldline and Archive based on access, and moves an object back to a warmer class when it is read.

The trade-off: you pay a management fee in exchange for not guessing. It is a good default for unpredictable data. It is a poor fit when you already know the pattern (for example, logs that are never read after 30 days), because a plain lifecycle rule costs less and does the same thing.

**[📖 Cloud Storage Autoclass](https://cloud.google.com/storage/docs/autoclass)** - how Autoclass moves objects and what it charges for

## Worked example: an application log bucket

A service writes 200 GB of logs a day. The team needs 30 days of fast search, then seven years of retention for audit, and almost never reads the old logs.

**Naive setup:** everything in hot storage for seven years. Simple, and the most expensive option by a wide margin.

**Better setup:**

1. Days 0-30: hot. Engineers search this data daily.
2. Day 30: move to an infrequent class. Reads are rare but possible, and instant.
3. Day 90: move to an archive class (Glacier Deep Archive, Azure Archive or GCS Archive). Audit requests are rare and can wait hours.
4. Year 7: expire.
5. Always: abort incomplete uploads after 7 days.

Check the rules against the traps:

- **Minimum duration:** each step happens after the previous class's minimum has passed (30 days in hot is fine; 60 days in the infrequent class clears its 30-day minimum). No early deletion charge.
- **Object size:** the logs are written as large compressed files, not millions of tiny ones, so the 128 KB minimum and metadata overhead do not matter. If they were tiny, batching them into daily archives first would be the fix.
- **Retrieval:** an auditor asks for last March's logs. Plan for a restore job and a wait, and for the retrieval fee on that data. That is acceptable because it happens rarely.
- **Compliance:** if regulators require the data to be immutable, add object lock or an immutability policy. That is a separate feature from lifecycle rules and is covered by each vendor's docs.

## A decision rule

Ask two questions of any dataset:

1. **How often will it be read after the first 30 days?** Never or rarely points to infrequent or archive. Regularly points to staying hot.
2. **Can the reader wait?** If yes, offline archive is allowed. If a user or a service reads it directly, stay with an online class.

Then check the math: expected monthly reads multiplied by the retrieval fee, against the monthly storage saving. If you read the whole dataset every month, a cold class loses.

If you truly do not know, use Intelligent-Tiering or Autoclass for a quarter, look at what the data did, and write explicit rules from that evidence.

## Common mistakes

- **Moving data that is still read.** Retrieval fees plus request charges can exceed the storage saving.
- **Moving millions of tiny objects.** Minimum billable size and per-object overhead eat the saving.
- **Ignoring early deletion.** A rule that archives on day 7 and deletes on day 20 pays for the full minimum in the archive class, because the object leaves it early. The hot class has no minimum.
- **Forgetting versioning.** A bucket with versioning and no noncurrent-version rule grows forever.
- **Putting an offline class behind a live app.** The app will fail on reads until someone restores the object.
- **Skipping the data transfer bill.** Reading cold data out to the internet or another region adds egress on top of retrieval. See [Cloud egress and data transfer costs](./cloud-egress-and-data-transfer-costs.md).
- **Not testing a rule.** Apply a new rule to a narrow prefix first and watch what it does for a week.

## What to look at next

- **[Object, block, and file storage](./object-block-file-storage.md)** - when object storage is the right shape at all
- **[Cloud cost basics](./cloud-cost-basics.md)** - where storage sits in the whole bill
- **[Disaster recovery: RPO and RTO](./disaster-recovery-rpo-rto.md)** - why backups and replicas are a different problem from archives
- **[Cloud egress and data transfer costs](./cloud-egress-and-data-transfer-costs.md)** - the other charge on reading data back out
- **[Data Zero to Hero](https://data.noblerworks.com/)** - the data-governance side of how long to keep things

## Check yourself

Try these before you move on. Each answer is collapsed; click it to check yourself.

1. What is an early deletion charge?

    <details>
    <summary>Answer</summary>
    A bill for the remaining days of a class's minimum storage duration when you delete or move an object before that minimum has passed. See: <a href="#the-three-tier-mental-model">The three-tier mental model</a>
    </details>

2. Why can an offline archive class break an application that works fine on an infrequent class?

    <details>
    <summary>Answer</summary>
    Offline classes (S3 Glacier Flexible Retrieval and Deep Archive, Azure Archive) do not serve reads until the object is restored, which takes minutes to hours. Online classes return data in milliseconds. See: <a href="#instant-versus-offline">Instant versus offline</a>
    </details>

3. Name two lifecycle rules that save money by deleting rather than moving data.

    <details>
    <summary>Answer</summary>
    Aborting incomplete multipart uploads, and expiring noncurrent versions on a versioned bucket. See: <a href="#the-cleanup-rules-everyone-forgets">The cleanup rules everyone forgets</a>
    </details>

4. When is a plain lifecycle rule a better choice than Intelligent-Tiering or Autoclass?

    <details>
    <summary>Answer</summary>
    When you already know the access pattern, such as logs that are never read after 30 days. The automatic options charge a management fee for guessing you do not need. See: <a href="#let-the-cloud-decide-intelligent-tiering-and-autoclass">Let the cloud decide</a>
    </details>
