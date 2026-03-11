# MongoDB Audit Checklist

Use this checklist when auditing your existing Payload project.

## Collections to Inventory

- [ ] List all collections from `payload.config.ts`
- [ ] Note field types for each collection
- [ ] Flag any geospatial fields (Point, Polygon)
- [ ] Flag any deeply nested JSON structures
- [ ] Note custom indexes defined in collection config

## Hooks to Review

- [ ] BeforeChange hooks
- [ ] AfterChange hooks
- [ ] BeforeRead hooks
- [ ] AfterRead hooks
- [ ] BeforeDelete hooks

For each hook, check:
- Does it use Mongoose models directly?
- Does it use MongoDB aggregations?
- Does it query other collections?

## Globals to Inventory

- [ ] List all globals from `payload.config.ts`
- [ ] Note if any have complex field types

## Plugins to Verify

- [ ] List all plugins
- [ ] Check if each supports D1/SQLite
- [ ] Note any that require MongoDB

## Storage Configuration

- [ ] Local disk storage?
- [ ] S3-compatible storage?
- [ ] Cloudinary or other third-party?
