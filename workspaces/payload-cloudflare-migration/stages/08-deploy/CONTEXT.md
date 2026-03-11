# Stage 08: Deploy

Deploy the migrated project to Cloudflare production.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Previous stage | `../07-test/output/` | Full directory | Tested project |
| Cloudflare config | `cloudflare-config/` | All files | Production patterns |
| User input | Cloudflare Account ID | Per-run | Production account |
| User input | Custom domain (optional) | Per-run | Production domain |

## Process

1. Collect per-run configuration:
   - Cloudflare Account ID
   - Custom domain (optional, can use Workers.dev)
2. Create production D1 database in Cloudflare dashboard
3. Create production R2 bucket (if using file storage)
4. Configure production bindings
5. Push migrations: `wrangler d1 migrations apply {{D1_DATABASE_NAME}} --remote`
6. Set environment variables and secrets
7. Deploy: `wrangler deploy` or GitHub integration
8. Configure custom domain (if provided)
9. Run post-deploy verification
10. Set up monitoring

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 1 | Collected account ID and domain preference | Confirm values are correct |
| 7 | Deployment completed, URL provided | Whether to configure custom domain now or later |

## Audit

| Check | Pass Condition |
|-------|---------------|
| DB migrated | Production D1 has all tables and data |
| Deploy success | `wrangler deploy` exits with code 0 |
| Site live | Custom domain or Workers.dev URL responds |
| Features work | Smoke test passes on production |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Deployment log | `output/deployment-log.md` | Markdown |
| Production checklist | `output/production-checklist.md` | Markdown |
| Environment docs | `output/environment.md` | Markdown |
