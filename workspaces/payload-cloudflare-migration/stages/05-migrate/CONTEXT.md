# Stage 05: Migrate

Export data from MongoDB, transform it, and import to D1.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| User project | MongoDB database | Full database | Source data |
| Previous stage | `../03-port-schema/output/` | Full directory | Ported schema |
| Reference | cf-payload-kb `cloudflare/d1-database.md` | Full file | D1 operations |
| Shared | `shared/migration-helpers.md` | Full file | Helper scripts |

## Process

1. Export data from MongoDB (`mongoexport` or custom script)
2. Transform for SQLite compatibility:
   - Flatten nested objects
   - Convert ObjectIds to UUIDs
   - Handle date formats
3. Create local D1 database: `wrangler d1 create {{D1_DATABASE_NAME}}`
4. Add D1 binding to `wrangler.toml`
5. Generate Payload migrations: `pnpm payload migrate:create`
6. Apply migrations: `pnpm payload migrate`
7. Create seed script to import data
8. Execute seed script

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 2 | Data export and transformation plan | Whether transformation logic is correct |
| 6 | Migrations applied to local D1 | Whether to proceed with data import or adjust schema |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Data exported | All collections exported from MongoDB |
| IDs converted | All ObjectIds converted to valid UUIDs |
| Migrations run | `pnpm payload migrate` succeeds without errors |
| Data importable | Seed script can execute without errors |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Migration files | `output/migrations/*.sql` | SQL |
| Data exports | `output/data-export/*.json` | JSON |
| Seed script | `output/seed.ts` | TypeScript |
| Migration log | `output/migration-log.md` | Markdown |
