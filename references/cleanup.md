# Safe Inventory Cleanup

## Critical Rule

> **CRITICAL**: Both `manifest.json` and `symlink.txt` are authoritative and immutable. Never delete or modify either.

These files define the complete, consistent state of each inventory snapshot. Modifying them can corrupt inventory integrity and cause Athena queries to fail or return incorrect data.

---

## What You CAN Delete

- CSV.gz data files that are completely unreferenced by both any `manifest.json` AND any `symlink.txt`

---

## What You CANNOT Touch

| File | Purpose | Action |
|------|---------|--------|
| `manifest.json` | Authoritative list of inventory files for that snapshot | **Never modify or delete** |
| `manifest.checksum` | Manifest integrity file | **Never modify or delete** |
| `symlink.txt` | Defines which files Athena reads for that partition | **Never modify or delete** |

---

## Safe Deletion Workflow

To reduce storage by removing old/unused inventory data:

```
1. DETERMINE must-keep UUIDs:
   - Parse ALL manifest.json files → collect file keys
   - Parse ALL symlink.txt files → collect file paths
   - UNION = must-keep set

2. LIST actual data files:
   aws s3 ls data/ | grep -v PRE | awk '{print $4}'

3. IDENTIFY true orphans:
   Files in data/ that are NOT in must-keep set

4. DELETE only true orphans:
   aws s3 rm "data/ORPHAN-UUID.csv.gz" ...

5. VERIFY Athena queries still work
```

### Example: Collect must-keep UUIDs

```bash
# From all manifest.json files (requires jq)
aws s3 ls s3://<BUCKET>/ | grep -E '^[0-9]{4}' | while read date time dir; do
  aws s3 cp "s3://<BUCKET>/${dir}manifest.json" - 2>/dev/null | jq -r '.files[].key'
done | sed 's|.*/||' | sort -u > must_keep.txt

# From all symlink.txt files
aws s3 ls s3://<BUCKET>/hive/ | grep PRE | sed 's|.*dt=||' | while read dt; do
  aws s3 cp "s3://<BUCKET>/hive/dt=$dt/symlink.txt" - 2>/dev/null
done | sed 's|.*/||' | sort -u >> must_keep.txt

# Now find orphans
comm -23 <(aws s3 ls s3://<BUCKET>/data/ | grep -v PRE | awk '{print $4}' | sort) must_keep.txt
```

---

## Why This Works

Since you never touch manifests or symlinks, all Athena partitions remain valid. Queries will continue to work because the authoritative sources are unchanged. Only truly orphaned data files (not referenced anywhere) are removed.
