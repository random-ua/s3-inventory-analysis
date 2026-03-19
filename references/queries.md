# S3 Inventory Analysis Queries

> **Note**: The `size` field is stored as string. Always cast when aggregating: `CAST(size AS BIGINT)`.

---

## Prefix Statistics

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

---

## Storage Class Distribution

```sql
SELECT 
  storage_class,
  COUNT(*) as object_count,
  SUM(CAST(size AS BIGINT)) as total_size
FROM <TABLE>
WHERE dt = 'LATEST-DATE'
GROUP BY storage_class;
```

---

## Age Analysis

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

---

## Large Objects (>1GB)

```sql
SELECT key, size, storage_class, last_modified_date
FROM <TABLE>
WHERE dt = 'LATEST-DATE'
  AND CAST(size AS BIGINT) > 1073741824
ORDER BY CAST(size AS BIGINT) DESC;
```

---

## Glacier Coverage by Prefix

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
