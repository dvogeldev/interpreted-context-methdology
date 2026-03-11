# Stage 06: Custom Code

Refactor MongoDB-specific hooks and custom logic (optional).

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Previous stage | `../05-migrate/output/` | Full directory | Migrated data |
| Stage 01 | `../01-inventory/output/project-inventory.md` | Mongo-specific section | What needs refactoring |
| Reference | cf-payload-kb `payload/hooks.md` | Full file | Hook patterns |
| Reference | cf-payload-kb `troubleshooting/hook-loops.md` | Full file | Common issues |

## Process

1. **SKIP CHECK:** Review Stage 01 inventory. If no Mongo-specific code flagged, skip this stage
2. For each flagged component:
   - Rewrite Mongoose aggregations as Payload queries
   - Replace Mongo operators with SQL equivalents
3. Update authentication logic
4. Fix custom endpoints
5. Test all hooks with `context?.disableRevalidate` checks
6. Verify no circular hook loops

## Audit

| Check | Pass Condition |
|-------|---------------|
| No Mongo refs | No Mongoose imports or Mongo operators remain |
| Hooks tested | All hooks execute without errors |
| No loops | No infinite hook loops detected |
| Auth works | Authentication flows complete successfully |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Updated hooks | `output/hooks/*.ts` | TypeScript |
| Updated endpoints | `output/endpoints/*.ts` | TypeScript |
| Changes log | `output/changes.md` | Markdown |
