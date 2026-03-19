# S3 Inventory Layout

## S3 Directory Structure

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

## manifest.json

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

> **Important**: `manifest.json` is the authoritative source of truth for each daily snapshot. Never modify or delete it.

## symlink.txt

```
s3://DEST-BUCKET/s3-manifests/SOURCE-BUCKET/config/data/UUID1.csv.gz
s3://DEST-BUCKET/s3-manifests/SOURCE-BUCKET/config/data/UUID2.csv.gz
```

> **Important**: `symlink.txt` defines which files Athena reads for each partition. Never modify or delete it.

## Inventory CSV Format

```csv
"bucket","key","size","last_modified","storage_class"
"BUCKET","prefix/file.parquet","1048576","2025-03-01T12:00:00.000Z","STANDARD"
```

> **Note**: The `size` field is stored as string. Cast to BIGINT when aggregating: `CAST(size AS BIGINT)`.

---

## References

- [AWS S3 Inventory Overview](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-inventory.html)
- [S3 Inventory with Athena](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-inventory-athena-query.html)
- [Athena SymlinkTextInputFormat Guide](https://athena.guide/articles/stitching-tables-with-symlinktextinputformat)
- [Hive Style Partitioning](https://athena.guide/articles/hive-style-partitioning/)
- [Five Ways to Add Partitions](https://athena.guide/articles/five-ways-to-add-partitions/)
