# PayloadCMS Cloudflare Migration

Guides you through migrating a PayloadCMS project from MongoDB to Cloudflare's edge-native infrastructure.

## Task Routing

| Task Type | Go To | Description |
|-----------|-------|-------------|
| Inventory | `stages/01-inventory/CONTEXT.md` | Audit existing Payload config and MongoDB dependencies |
| Scaffold | `stages/02-scaffold/CONTEXT.md` | Clone and configure the Cloudflare template |
| Port Schema | `stages/03-port-schema/CONTEXT.md` | Adapt collections and globals for D1/SQLite |
| Storage | `stages/04-storage/CONTEXT.md` | Configure R2 for media uploads (optional) |
| Migrate | `stages/05-migrate/CONTEXT.md` | Export MongoDB data, import to D1 |
| Custom Code | `stages/06-custom-code/CONTEXT.md` | Refactor Mongo-specific hooks (optional) |
| Test | `stages/07-test/CONTEXT.md` | Local testing with Wrangler bindings |
| Deploy | `stages/08-deploy/CONTEXT.md` | Production deployment and verification |

## Shared Resources

| Resource | Location | Contains |
|----------|----------|----------|
| Cloudflare Config | `cloudflare-config/CONTEXT.md` | D1 patterns, R2 patterns, bindings reference |
| Migration Helpers | `shared/migration-helpers.md` | Scripts and utilities for data migration |
| Wrangler Template | `shared/wrangler-template.toml` | Base wrangler.toml configuration |
