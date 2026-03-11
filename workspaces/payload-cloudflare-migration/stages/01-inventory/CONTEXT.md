# Stage 01: Inventory

Audit your existing Payload CMS project to identify what needs migration.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| User project | `payload.config.ts` | Full file | Main configuration |
| User project | `src/collections/*.ts` | Full files | Collection definitions |
| User project | `src/globals/*.ts` | Full files | Global definitions |
| User project | `src/hooks/*.ts` | Full files | Custom hooks |
| User project | `.env` | MongoDB connection string | Source database info |
| Reference | cf-payload-kb `core/cloudflare-essentials.md` | Full file | Non-negotiable rules |

## Process

1. Read `payload.config.ts` and enumerate all collections, globals, and plugins
2. Scan each collection for MongoDB-specific patterns:
   - Mongoose queries or model access
   - Mongo aggregations (`$lookup`, `$group`, `$match`)
   - Custom indexes
   - Geospatial fields
3. Review all hooks for Mongo dependencies
4. Check file storage configuration
5. Document authentication implementation
6. Create structured inventory checklist

## Audit

| Check | Pass Condition |
|-------|---------------|
| Collections documented | Every collection listed with field types |
| Mongo flags | All Mongo-specific code clearly flagged |
| Storage noted | File storage approach documented |
| Hooks inventoried | All hooks listed with dependencies noted |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Project inventory | `output/project-inventory.md` | Markdown checklist |
