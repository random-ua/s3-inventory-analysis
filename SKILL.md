# S3 Inventory Analysis Skill

## Progressive Disclosure Structure

```
S3 Inventory Analysis
│
├── 1. Quick Overview (Default)
│   ├── What is S3 Inventory
│   ├── CloudWatch metrics summary
│   └── Quick bucket stats
│
├── 2. Inventory Layout (On Request)
│   ├── S3 directory structure
│   ├── manifest.json format
│   ├── symlink.txt format
│   ├── Hive partition structure
│   ├── data file format
│   └── [References](#references)
│
├── 3. Athena Setup (On Request)
│   ├── Option A: SymlinkTextInputFormat
│   ├── Option B: Partition Projection
│   ├── Option C: Manual Partitions
│   ├── Adding/removing partitions
│   ├── Query examples
│   └── [References](#references)
│
├── 4. Analysis Queries (On Request)
│   ├── Prefix statistics
│   ├── Storage class distribution
│   ├── Age analysis
│   └── Large objects
│
└── 5. Troubleshooting (On Request)
    ├── Common issues
    └── Solutions
```

---

## 1. Quick Overview (Default)

### What is S3 Inventory?
- Daily/weekly snapshots of bucket contents
- Stored as CSV/ORC/Parquet in a destination bucket
- Standard fields: `bucket`, `key`, `size`, `last_modified`, `storage_class`

### Quick Stats Command
```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/S3 \
  --metric-name BucketSizeBytes \
  --dimensions Name=BucketName,Value=<BUCKET> Name=StorageType,Value=StandardStorage \
  --start-time "$(date -u -v-1d +%Y-%m-%dT%H:%M:%S)" \
  --end-time "$(date -u +%Y-%m-%dT%H:%M:%S)" \
  --period 86400 --statistics Average --region <REGION>
```

### List S3 Buckets
```bash
aws s3api list-buckets --query 'Buckets[].Name' --output text
```

---

## 2. Inventory Layout (On Request)

### S3 Directory Structure
```
s3://<DEST-BUCKET>/s3-manifests/<SOURCE-BUCKET>/<CONFIG-ID>/
├── YYYY-MM-DDTHH-MMZ/              # Daily snapshot folder
│   ├── manifest.json                   # Lists data files for this snapshot
│   └── manifest.checksum
├── data/                              # All inventory CSV files (historical)
│   ├── UUID1.csv.gz
│   └── UUID2.csv.gz
├── hive/                              # Hive-style partitions
│   └── dt=YYYY-MM-DD-HH-MM/
│       └── symlink.txt                # Points to data files
```

### manifest.json
```json
{
  "sourceBucket": "SOURCE-BUCKET",
  "destinationBucket": "arn:aws:s3:::DEST-BUCKET",
  "creationTimestamp": "1773795600000",
  "fileFormat": "CSV",
  "files": [
    {"key": "data/UUID.csv.gz", "size": 37633156}
  ]
}
```

### symlink.txt
```
s3://DEST-BUCKET/s3-manifests/SOURCE-BUCKET/config/data/UUID1.csv.gz
s3://DEST-BUCKET/s3-manifests/SOURCE-BUCKET/config/data/UUID2.csv.gz
```

### Inventory CSV Format
```csv
"bucket","key","size","last_modified","storage_class"
"BUCKET","prefix/file.parquet","1048576","2025-03-01T12:00:00.000Z","STANDARD"
```

> **📚 Documentation:**
> - [AWS S3 Inventory Overview](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-inventory.html)
> - [S3 Inventory with Athena](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-inventory-athena-query.html)
> - [Athena SymlinkTextInputFormat Guide](https://athena.guide/articles/stitching-tables-with-symlinktextinputformat)
> - [Hive Style Partitioning](https://athena.guide/articles/hive-style-partitioning/)
> - [Five Ways to Add Partitions](https://athena.guide/articles/five-ways-to-add-partitions/)

---

## 3. Athena Setup (On Request)

### Option A: SymlinkTextInputFormat (Recommended for S3 Inventory)

```sql
CREATE EXTERNAL TABLE <TABLE_NAME> (
  bucket string,
  key string,
  size string,
  last_modified_date string,
  storage_class string
)
PARTITIONED BY (dt string)
ROW FORMAT SERDE 'org.apache.hadoop.hive.serde2.OpenCSVSerde'
WITH SERDEPROPERTIES (
  'separatorChar' = ',',
  'quoteChar' = '"'
)
STORED AS INPUTFORMAT 'org.apache.hadoop.hive.ql.io.SymlinkTextInputFormat'
OUTPUTFORMAT 'org.apache.hadoop.hive.ql.io.IgnoreKeyTextOutputFormat'
LOCATION 's3://<DEST-BUCKET>/s3-manifests/<SOURCE-BUCKET>/<CONFIG>/hive/';
```

**Add single partition:**
```sql
ALTER TABLE <TABLE_NAME> ADD PARTITION (dt='YYYY-MM-DD-HH-00') 
LOCATION 's3://<DEST-BUCKET>/s3-manifests/<SOURCE-BUCKET>/<CONFIG>/hive/dt=YYYY-MM-DD-HH-00/';
```

**Add multiple partitions:**
```sql
ALTER TABLE <TABLE_NAME> ADD PARTITION (dt='DATE1') LOCATION '...dt=DATE1/'
                     ADD PARTITION (dt='DATE2') LOCATION '...dt=DATE2/';
```

### Option B: Partition Projection (Auto-discovery)

```sql
CREATE EXTERNAL TABLE <TABLE_NAME> (
  bucket string,
  key string,
  size string,
  last_modified_date string,
  storage_class string
)
PARTITIONED BY (dt string)
ROW FORMAT SERDE 'org.apache.hadoop.hive.serde2.OpenCSVSerde'
WITH SERDEPROPERTIES (
  'separatorChar' = ',',
  'quoteChar' = '"'
)
STORED AS INPUTFORMAT 'org.apache.hadoop.hive.ql.io.SymlinkTextInputFormat'
OUTPUTFORMAT 'org.apache.hadoop.hive.ql.io.IgnoreKeyTextOutputFormat'
LOCATION 's3://<DEST-BUCKET>/s3-manifests/<SOURCE-BUCKET>/<CONFIG>/hive/'
TBLPROPERTIES (
  'projection.enabled' = 'true',
  'projection.dt.type' = 'date',
  'projection.dt.format' = 'yyyy-MM-dd-HH-mm',
  'projection.dt.range' = 'START-DATE,NOW',
  'projection.dt.interval' = '1',
  'projection.dt.interval.unit' = 'HOURS'
);
```

### Option C: Manual Without Symlinks

```sql
CREATE EXTERNAL TABLE <TABLE_NAME> (
  bucket string,
  key string,
  size bigint,
  last_modified string,
  storage_class string
)
ROW FORMAT SERDE 'org.apache.hadoop.hive.serde2.OpenCSVSerde'
WITH SERDEPROPERTIES (
  'separatorChar' = ',',
  'quoteChar' = '"'
)
STORED AS TEXTFILE
LOCATION 's3://<DEST-BUCKET>/s3-manifests/<SOURCE-BUCKET>/<CONFIG>/data/'
TBLPROPERTIES ('skip.header.line.count'='1');
```

**Filter to specific snapshot:**
```sql
SELECT ... FROM <TABLE>
WHERE bucket = '<SOURCE-BUCKET>'
  AND key IN ('data/UUID1.csv.gz', 'data/UUID2.csv.gz', ...)
```

### Show Partitions
```sql
SHOW PARTITIONS <TABLE_NAME>;
```

### Drop Partition
```sql
ALTER TABLE <TABLE_NAME> DROP PARTITION (dt='YYYY-MM-DD-HH-00');
```

### Limit Partitions (Restrict Projection Range)
```sql
ALTER TABLE <TABLE_NAME> SET TBLPROPERTIES (
  'projection.enabled' = 'true',
  'projection.dt.type' = 'date',
  'projection.dt.format' = 'yyyy-MM-dd-HH-mm',
  'projection.dt.range' = 'LATEST-DATE,LATEST-DATE',
  'projection.dt.interval' = '1',
  'projection.dt.interval.unit' = 'HOURS'
);
```

> **📚 Documentation:**
> - [Query S3 Inventory with Athena](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-inventory-athena-query.html)
> - [SymlinkTextInputFormat Explained](https://athena.guide/articles/stitching-tables-with-symlinktextinputformat)
> - [Partition Projection](https://docs.aws.amazon.com/athena/latest/ug/partition-projection.html)
> - [Five Ways to Add Partitions](https://athena.guide/articles/five-ways-to-add-partitions/)

---

## 4. Analysis Queries (On Request)

### Prefix Statistics
```sql
SELECT 
  SPLIT_PART(key, '/', 1) as prefix,
  COUNT(*) as object_count,
  SUM(CAST(size AS BIGINT)) as total_size,
  SUM(CASE WHEN storage_class = 'GLACIER' THEN CAST(size AS BIGINT) ELSE 0 END) as glacier_size
FROM <TABLE>
WHERE dt = 'LATEST-DATE'
GROUP BY SPLIT_PART(key, '/', 1)
ORDER BY COUNT(*) DESC;
```

### Storage Class Distribution
```sql
SELECT 
  storage_class,
  COUNT(*) as object_count,
  SUM(CAST(size AS BIGINT)) as total_size
FROM <TABLE>
WHERE dt = 'LATEST-DATE'
GROUP BY storage_class;
```

### Age Analysis
```sql
SELECT 
  DATE_TRUNC('day', CAST(last_modified_date AS TIMESTAMP)) as date,
  COUNT(*) as objects,
  SUM(CAST(size AS BIGINT)) as size
FROM <TABLE>
WHERE dt = 'LATEST-DATE'
GROUP BY 1
ORDER BY 1 DESC;
```

### Large Objects (>1GB)
```sql
SELECT key, size, storage_class, last_modified_date
FROM <TABLE>
WHERE dt = 'LATEST-DATE'
  AND CAST(size AS BIGINT) > 1073741824
ORDER BY CAST(size AS BIGINT) DESC;
```

### Glacier Coverage by Prefix
```sql
SELECT 
  SPLIT_PART(key, '/', 1) as prefix,
  COUNT(*) as total_objects,
  SUM(CASE WHEN storage_class = 'GLACIER' THEN 1 ELSE 0 END) as glacier_objects,
  ROUND(
    SUM(CASE WHEN storage_class = 'GLACIER' THEN 1 ELSE 0 END) * 100.0 / COUNT(*), 
    2
  ) as glacier_pct
FROM <TABLE>
WHERE dt = 'LATEST-DATE'
GROUP BY 1
ORDER BY total_objects DESC;
```

---

## 5. Troubleshooting (On Request)

| Issue | Cause | Solution |
|-------|-------|----------|
| Wrong count | Querying all historical data | Add `WHERE dt = '...'` partition filter |
| Partition not found | Partition not added | Run `ALTER TABLE ADD PARTITION` |
| Empty results | Wrong bucket filter | Add `WHERE bucket = '<SOURCE>'` |
| Symlinks not followed | Wrong serde/inputformat | Use `SymlinkTextInputFormat` |
| Data mismatch with CloudWatch | Inventory delay | CloudWatch is authoritative |
| Too many partitions | Using auto-projection | Restrict range or use manual partitions |

### Common Pitfalls

1. **Athena table points to all historical data** — If table points to `main/data/`, it includes ALL snapshots
2. **File paths in key column** — Contains S3 object key, NOT inventory file path
3. **CloudWatch vs Inventory discrepancy** — CloudWatch is authoritative for totals

---

## References

> **📚 Documentation:**
> - [S3 Inventory](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-inventory.html)
> - [Athena + S3 Inventory](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-inventory-athena-query.html)
> - [SymlinkTextInputFormat](https://athena.guide/articles/stitching-tables-with-symlinktextinputformat)
> - [Hive Style Partitioning](https://athena.guide/articles/hive-style-partitioning/)
> - [Five Ways to Add Partitions](https://athena.guide/articles/five-ways-to-add-partitions/)
> - [Athena User Guide](https://docs.aws.amazon.com/athena/latest/ug/what-is.html)
