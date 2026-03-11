# R2 Patterns

Cloudflare R2 storage configuration for {{PROJECT_NAME}}.

## R2 Adapter Setup

```typescript
// payload.config.ts
import { r2Adapter } from '@payloadcms/plugin-cloud-storage/r2'

plugins: [
  cloudStorage({
    collections: {
      media: {
        adapter: r2Adapter({
          config: {
            accountId: process.env.CLOUDFLARE_ACCOUNT_ID,
            bucket: '{{R2_BUCKET_NAME}}',
          },
        }),
      },
    },
  }),
]
```

## Wrangler Binding

```toml
# wrangler.toml
[[r2_buckets]]
binding = 'R2_BUCKET'
bucket_name = '{{R2_BUCKET_NAME}}'
```

## Local Development

Create local bucket:
```bash
wrangler r2 bucket create {{R2_BUCKET_NAME}}
```
