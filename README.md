# Building a Nightly Data Lake on S3, Parquet and Athena

![records per run](https://img.shields.io/badge/records%2Frun-43%2C991-0A66C2)
![success](https://img.shields.io/badge/success%20rate-99.88%25-2EA44F)
![partitions](https://img.shields.io/badge/partitions-98-0A66C2)
![marketplaces](https://img.shields.io/badge/marketplaces-7-0A66C2)
![format](https://img.shields.io/badge/storage-Parquet-50ABF1)
![aws](https://img.shields.io/badge/AWS-S3%20%7C%20Athena%20%7C%20Glue-FF9900?logo=amazonaws&logoColor=white)

A pipeline that collects **43,991 product x marketplace pairs per run at 99.88% success** across 7
marketplaces and 98 partitions, and makes all of it queryable in SQL by morning.

> Design write-up. The implementation belongs to my employer and is not published here.

---

## Results

| Metric | Value |
|---|---:|
| Pairs collected per run | 43,991 |
| Success rate | 99.88% |
| Marketplaces | 7 |
| Partitions | 98 |
| Query interface | Athena SQL, no engineer in the loop |
| Reporting before this | manually refreshed spreadsheets |

---

## The problem

Product data — price, availability, rank, content — lives on retailer pages and behind rate-limited APIs.
It changes daily, there is no export, and the business needs to ask questions nobody can predict in
advance: *"which SKUs lost the buy box in Germany last week?"*

The status quo was spreadsheets: manually refreshed, inconsistent, impossible to query historically.

## Architecture

```mermaid
flowchart TD
    SC["Scrapers<br/>Playwright / requests"] --> N
    API["Marketplace APIs<br/>rate limited"] --> N
    N["Normalise + validate"] --> DQ{"Data-quality<br/>audit"}
    DQ -- "fails" --> ALERT["Alarm, partition not published"]
    DQ -- "passes" --> P["Partitioned Parquet (PyArrow)"]
    P --> S3[("s3://.../marketplace=&lt;m&gt;/dt=&lt;date&gt;/")]
    S3 --> GL["Glue Data Catalog"]
    GL --> ATH[("Athena external tables + views")]
    ATH --> AN["Analysts"]
    ATH --> DASH["Dashboards"]
    ATH --> TOOL["LLM tool server"]
    ST[("Resumable run state")] -.-> SC
    CW["CloudWatch<br/>duration, success rate, freshness"] -.-> DQ
```

---

## Design decisions

### Partition by marketplace and date

98 partitions across 7 marketplaces. Athena scans only what a query touches, so cost tracks the question
asked rather than the size of the lake. Date partitioning also makes a failed run trivially re-runnable:
drop the partition, run again, no deduplication logic anywhere.

### Parquet over CSV, columnar over row

Most queries touch 3 or 4 columns out of ~40. Columnar storage plus compression cut scan sizes — and
therefore Athena cost — by roughly an order of magnitude versus the CSV version, with no query changes.

### Resumable state, because collection fails

At this volume something always fails: a block, a timeout, a layout change. The run keeps per-item state,
so a restart resumes instead of re-fetching 40,000 pages. Cron jobs are wrapped in `flock` so a slow run
never overlaps the next one.

> **99.88% is not luck.** It is retries with backoff, per-marketplace concurrency limits, and treating
> partial failure as normal rather than exceptional.

### Data-quality audits inside the run

Every run emits counts, null rates and distribution checks against the previous run. A run that completes
but produces nonsense is worse than one that fails loudly, because people trust it.

### Monitoring

CloudWatch metrics and alarms on run duration, success rate and partition freshness. "Is today's data
there?" has an answer that does not require opening the pipeline.

---

## What I would do differently

- **A manifest per run from the start.** Knowing exactly which files belong to a run makes repair and audit
  far easier than inferring it from paths.
- **A schema-evolution plan up front.** Adding a column to Parquet is easy. Discovering six months later
  that three partitions have a different schema is not.
- **Separate raw and curated layers earlier.** I compressed collection and normalisation into one step and
  later wanted to re-normalise without re-collecting.

## Stack

`Python` `PyArrow / Parquet` `AWS S3` `AWS Athena` `Glue Data Catalog` `Playwright`
`requests / BeautifulSoup` `cron + flock` `CloudWatch`
