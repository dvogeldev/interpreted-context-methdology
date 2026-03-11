# Stage 04: Storage

Configure Cloudflare R2 for media uploads (optional).

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Previous stage | `../03-port-schema/output/` | Full directory | Current project state |
| Reference | cf-payload-kb `cloudflare/r2-storage.md` | Full file | R2 adapter configuration |
| Cloudflare config | `cloudflare-config/r2-patterns.md` | Full file | Project-specific patterns |

## Process

1. **SKIP CHECK:** Review Stage 01 inventory. If no media collections, skip this stage
2. Install `@payloadcms/plugin-cloud-storage`
3. Configure `r2Adapter` in `payload.config.ts`
4. Add R2 binding to `wrangler.toml`
5. Create local R2 bucket for development
6. Test file upload in admin UI

## Audit

| Check | Pass Condition |
|-------|---------------|
| Plugin installed | `@payloadcms/plugin-cloud-storage` in package.json |
| Adapter configured | R2 adapter in payload.config.ts |
| Binding set | R2 binding in wrangler.toml |
| Upload works | Test upload succeeds in local dev |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Updated config | `output/payload.config.ts` | TypeScript |
| R2 setup notes | `output/r2-setup.md` | Markdown |
