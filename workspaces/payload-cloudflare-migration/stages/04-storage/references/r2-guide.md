# R2 Storage Guide

## When to Use

Configure R2 storage if your Payload project has:
- Upload-enabled collections
- Media management
- File attachments

## Adapter Installation

```bash
pnpm add @payloadcms/plugin-cloud-storage
```

## Configuration

See `cloudflare-config/r2-patterns.md` for full configuration.

## Migration from Local/S3

### From Local Storage
1. Install R2 adapter
2. Configure adapter in payload.config.ts
3. Upload existing files to R2 bucket
4. Update file URLs in database

### From S3
1. Copy files from S3 to R2 (R2 is S3-compatible)
2. Update adapter configuration
3. Credentials remain the same structure

## Testing Locally

R2 bindings work in local Wrangler dev mode:
```bash
wrangler dev --local
```

Uploaded files go to a local R2 emulator.
