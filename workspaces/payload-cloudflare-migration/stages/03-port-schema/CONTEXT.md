# Stage 03: Port Schema

Copy and adapt your collections and globals for D1/SQLite compatibility.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Previous stage | `../01-inventory/output/project-inventory.md` | Full file | What needs porting |
| Previous stage | `../02-scaffold/output/project-skeleton/` | Full directory | Base project |
| User project | Original collection files | Full files | Source definitions |
| Reference | cf-payload-kb `payload/collections.md` | Full file | D1-compatible patterns |
| Reference | cf-payload-kb `cloudflare/d1-database.md` | Full file | SQLite constraints |
| Reference | cf-payload-kb `templates/collection-template.md` | Full file | Boilerplate code |

## Process

1. Copy collection definitions from original project
2. For each collection, adapt for D1:
   - Remove geospatial field types
   - Convert nested JSON to strings if needed
   - Ensure `idType: 'uuid'` is set
3. Copy globals
4. Port access control functions (replace Mongo queries)
5. Port hooks (remove Mongoose, use Payload API)
6. Port plugins (verify D1 compatibility)
7. Update `payload.config.ts` with all collections/globals

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 3 | Draft ported collections | Whether field adaptations are correct |
| 7 | Complete ported config | Whether to test locally or adjust further |

## Audit

| Check | Pass Condition |
|-------|---------------|
| No Mongo imports | No `mongoose` or MongoDB references remain |
| UUID IDs | All collections have `idType: 'uuid'` |
| Valid TypeScript | No type errors in ported files |
| Config complete | All collections and globals in payload.config.ts |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Ported collections | `output/collections/*.ts` | TypeScript |
| Ported globals | `output/globals/*.ts` | TypeScript |
| Updated config | `output/payload.config.ts` | TypeScript |
| D1 notes | `output/d1-notes.md` | Markdown |
