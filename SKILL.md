---
name: s3-inventory-analysis
description: Analyze AWS S3 buckets using S3 Inventory data with Athena. Use when the user mentions S3 buckets, inventory reports, Athena queries for S3 data, bucket analysis, storage optimization, or bucket size/count reporting.
---

# S3 Inventory Analysis

## Quick Overview

### What is S3 Inventory?

- Daily/weekly snapshots of bucket contents
- Stored as CSV/ORC/Parquet in a destination bucket
- Standard fields: `bucket`, `key`, `size`, `last_modified`, `storage_class`

### Quick Stats Command (cross-platform)

```bash
# Get bucket size from CloudWatch
aws cloudwatch get-metric-statistics \
  --namespace AWS/S3 \
  --metric-name BucketSizeBytes \
  --dimensions Name=BucketName,Value=<BUCKET> Name=StorageType,Value=StandardStorage \
  --start-time "$(python3 -c "from datetime import datetime, timedelta; print((datetime.now()-timedelta(days=1)).strftime('%Y-%m-%dT%H:%M:%S'))")" \
  --end-time "$(date -u +%Y-%m-%dT%H:%M:%S)" \
  --period 86400 --statistics Average --region <REGION>
```

### List S3 Buckets

```bash
aws s3api list-buckets --query 'Buckets[].Name' --output text
```

---

## Instructions for Claude

1. **Default to Quick Overview** unless the user asks for something specific.
2. **Ask clarifying questions** before running Athena queries:
   - "Which date should I analyze?"
   - "Do you want storage class breakdown or prefix statistics?"
3. **Use reference files** for detailed guidance on:
   - Inventory structure and formats (`references/layout.md`)
   - Athena table setup (`references/athena-setup.md`)
   - Analysis queries (`references/queries.md`)
   - Safe cleanup procedures (`references/cleanup.md`)

---

## Table of Contents

| Section | When to Load | Reference File |
|---------|--------------|---------------|
| Inventory Layout | "How is inventory stored?", manifest format, symlink format | `references/layout.md` |
| Athena Setup | Creating tables, adding partitions, partition projection | `references/athena-setup.md` |
| Analysis Queries | Prefix stats, storage class, age analysis, large objects | `references/queries.md` |
| Troubleshooting | Common errors, partition issues, data mismatch | `references/cleanup.md` |
| Safe Cleanup | Reducing inventory storage, removing old data | `references/cleanup.md` |

---

## Common Workflows

### Analyze latest inventory snapshot

```sql
-- Find the latest date
SHOW PARTITIONS <TABLE>;

-- Run analysis on latest
SELECT storage_class, COUNT(*), SUM(CAST(size AS BIGINT)) 
FROM <TABLE> 
WHERE dt = 'LATEST-DATE'
GROUP BY storage_class;
```

### Compare storage across prefixes

```sql
SELECT SPLIT_PART(key, '/', 1) as prefix,
       COUNT(*) as objects,
       SUM(CAST(size AS BIGINT)) as bytes
FROM <TABLE>
WHERE dt = 'LATEST-DATE'
GROUP BY 1
ORDER BY bytes DESC;
```

---

## Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| Wrong count | Querying all historical data | Add `WHERE dt = '...'` partition filter |
| Partition not found | Partition not added | Run `ALTER TABLE ADD PARTITION` |
| Empty results | Wrong bucket filter | Add `WHERE bucket = '<SOURCE>'` |
| Symlinks not followed | Wrong serde/inputformat | Use `SymlinkTextInputFormat` |
| Data mismatch with CloudWatch | Inventory delay | CloudWatch is authoritative |

### Common Pitfalls

1. **Athena table points to all historical data** — If table points to `main/data/`, it includes ALL snapshots
2. **File paths in key column** — Contains S3 object key, NOT inventory file path
3. **CloudWatch vs Inventory discrepancy** — CloudWatch is authoritative for totals
4. **Size field type** — `size` is stored as string; cast to BIGINT when aggregating: `CAST(size AS BIGINT)`
