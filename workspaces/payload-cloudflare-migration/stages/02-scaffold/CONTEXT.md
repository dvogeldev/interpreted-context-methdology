# Stage 02: Scaffold

Clone the official Payload Cloudflare template and configure it for your project.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| External | GitHub payload-cloudflare-template | Full repo | Base project structure |
| Reference | cf-payload-kb `core/payload-fundamentals.md` | Full file | Payload basics |
| Reference | cf-payload-kb `cloudflare/bindings.md` | Full file | D1/R2 binding patterns |
| Shared | `shared/wrangler-template.toml` | Full file | Base Wrangler config |

## Process

1. Clone official Payload Cloudflare template
2. Run `pnpm install`
3. Copy `shared/wrangler-template.toml` and customize with project details
4. Update `payload.config.ts`:
   - Replace `mongooseAdapter` with `sqliteAdapter`
   - Add `idType: 'uuid'` to all collections
5. Add R2 storage adapter placeholder
6. Run `wrangler login`

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 6 | Project scaffolded, wrangler.toml configured | Whether to proceed with schema porting or adjust configuration |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Dependencies installed | `node_modules/` exists with all packages |
| Adapter swapped | `payload.config.ts` uses `sqliteAdapter` |
| Wrangler ready | `wrangler.toml` has valid project name and bindings |
| Login complete | `wrangler login` succeeded |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Project skeleton | `output/project-skeleton/` | Directory |
