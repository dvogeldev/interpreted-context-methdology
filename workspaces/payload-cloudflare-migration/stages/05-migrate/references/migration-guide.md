# Data Migration Reference

## Export from MongoDB

### Using mongoexport
```bash
# Export single collection
mongoexport --uri="{{ORIGINAL_MONGODB_URI}}" --collection=posts --out=posts.json

# Export all collections (loop)
for coll in posts users media; do
  mongoexport --uri="{{ORIGINAL_MONGODB_URI}}" --collection=$coll --out=$coll.json
done
```

### Using Node.js Script
See `shared/migration-helpers.md` for a full export script.

## Transform Data

Key transformations needed:
1. **ObjectId → UUID**: Convert MongoDB `_id` to UUID v4
2. **Date formatting**: Ensure ISO 8601 format
3. **Nested objects**: Flatten or stringify as needed
4. **Relations**: Update foreign key references

## Import to D1

### Using Payload Migrations
1. Generate migration: `pnpm payload migrate:create`
2. Review generated SQL
3. Apply migration: `pnpm payload migrate`
4. Run seed script to import data

### Direct SQL (for large datasets)
```bash
wrangler d1 execute {{D1_DATABASE_NAME}} --file=./import.sql
```

## Verification

After migration:
```bash
# Check row counts
wrangler d1 execute {{D1_DATABASE_NAME}} --command="SELECT name FROM sqlite_master WHERE type='table';"

# Sample data
wrangler d1 execute {{D1_DATABASE_NAME}} --command="SELECT * FROM {{PROJECT_NAME}}_posts LIMIT 5;"
```
