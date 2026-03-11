# Deployment Guide

## Pre-Deployment Checklist

- [ ] All tests passing locally
- [ ] Environment variables documented
- [ ] Secrets identified (not committed)
- [ ] Custom domain ready (if using)

## Cloudflare Dashboard Setup

### Create D1 Database
1. Go to Workers & Pages → D1
2. Click "Create database"
3. Name: `{{D1_DATABASE_NAME}}`
4. Note the database ID for wrangler.toml

### Create R2 Bucket (if needed)
1. Go to R2 Object Storage
2. Click "Create bucket"
3. Name: `{{R2_BUCKET_NAME}}`
4. Configure CORS if accessing from browser

### Configure Bindings
1. Go to Workers & Pages → Your Worker
2. Settings → Variables and Secrets
3. Add D1 binding (DATABASE)
4. Add R2 binding (R2_BUCKET)

## Deploy Commands

```bash
# 1. Apply migrations to production
wrangler d1 migrations apply {{D1_DATABASE_NAME}} --remote

# 2. Deploy worker
wrangler deploy

# 3. Set secrets
wrangler secret put PAYLOAD_SECRET
wrangler secret put CLOUDFLARE_API_TOKEN
```

## Post-Deploy Verification

- [ ] Workers.dev URL responds
- [ ] Admin UI loads
- [ ] Can create/read data
- [ ] Custom domain configured (if applicable)
- [ ] SSL certificate active
- [ ] No errors in Workers logs

## Rollback Plan

If deployment fails:
1. Revert to previous version via Git
2. Redeploy: `wrangler deploy`
3. Restore MongoDB if data migration corrupted
