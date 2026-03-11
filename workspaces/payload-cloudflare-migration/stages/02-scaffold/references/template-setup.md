# Cloudflare Template Setup

## Prerequisites

Before scaffolding:
- Node.js 18+ installed
- pnpm installed (`npm install -g pnpm`)
- Git configured

## Template Location

Official Payload Cloudflare template:
```
https://github.com/payloadcms/template-cloudflare
```

Or use create-payload-app:
```bash
npx create-payload-app@latest --template cloudflare
```

## Post-Clone Steps

1. Install dependencies: `pnpm install`
2. Run Wrangler login: `npx wrangler login`
3. Verify template works: `pnpm dev`
4. Then proceed with porting your schema
