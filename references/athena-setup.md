# Athena Setup for S3 Inventory

> **Note**: All examples define `size` as `string` to match the raw CSV format. When aggregating, cast it: `CAST(size AS BIGINT)`.

---

## Option A: SymlinkTextInputFormat (Recommended)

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

### Add single partition

```sql
ALTER TABLE <TABLE_NAME> ADD PARTITION (dt='YYYY-MM-DD-HH-00') 
LOCATION 's3://<DEST-BUCKET>/s3-manifests/<SOURCE-BUCKET>/<CONFIG>/hive/dt=YYYY-MM-DD-HH-00/';
```

### Add multiple partitions

```sql
ALTER TABLE <TABLE_NAME> ADD PARTITION (dt='DATE1') LOCATION '...dt=DATE1/'
                     ADD PARTITION (dt='DATE2') LOCATION '...dt=DATE2/';
```

---

## Option B: Partition Projection (Auto-discovery)

Use `enum` type (safer than `date` type - only queries explicitly defined values):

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
  'projection.dt.type' = 'enum',
  'projection.dt.values' = '2025-05-09-01-00,2025-05-10-01-00,2026-01-01-01-00'
);
```

### Projection Types

| Type | Config | Behavior |
|------|--------|----------|
| enum | `'values'='d1,d2,d3'` | Only queries defined values (recommended) |
| date | `'range'='START,NOW'` | Queries all dates in range; `NOW` is literal Athena keyword. Format: `yyyy-MM-dd-HH-mm` |

> **Recommendation**: Use enum projection with explicit date values. Date projection fails if ANY file in the range is missing.

---

## Option C: Manual Without Symlinks

```sql
CREATE EXTERNAL TABLE <TABLE_NAME> (
  bucket string,
  key string,
  size string,
  last_modified_date string,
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

Filter to specific snapshot:

```sql
SELECT ... FROM <TABLE>
WHERE bucket = '<SOURCE-BUCKET>'
  AND key IN ('data/UUID1.csv.gz', 'data/UUID2.csv.gz', ...)
```

---

## Common Operations

### Show partitions

```sql
SHOW PARTITIONS <TABLE_NAME>;
```

### Drop partition

```sql
ALTER TABLE <TABLE_NAME> DROP PARTITION (dt='YYYY-MM-DD-HH-00');
```

---

## References

- [Query S3 Inventory with Athena](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-inventory-athena-query.html)
- [SymlinkTextInputFormat Explained](https://athena.guide/articles/stitching-tables-with-symlinktextinputformat)
- [Partition Projection](https://docs.aws.amazon.com/athena/latest/ug/partition-projection.html)
- [Five Ways to Add Partitions](https://athena.guide/articles/five-ways-to-add-partitions/)
