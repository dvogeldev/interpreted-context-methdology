# Stage 07: Test

Run full local testing with Wrangler bindings.

## Inputs

| Source | File/Location | Section/Scope | Why |
|--------|--------------|---------------|-----|
| Previous stages | All prior outputs | Full directories | Complete project |
| Reference | cf-payload-kb `troubleshooting/cloudflare-errors.md` | Full file | Common issues |
| Reference | cf-payload-kb `troubleshooting/payload-errors.md` | Full file | Debugging patterns |

## Process

1. Start local dev: `wrangler dev --local`
2. Verify admin UI loads at `http://localhost:8787/admin`
3. Test CRUD on each collection
4. Test file uploads (if Stage 04 completed)
5. Test API endpoints
6. Test authentication flows
7. Check browser console and Wrangler logs
8. Document issues and fixes

## Checkpoints

| After Step | Agent Presents | Human Decides |
|------------|---------------|---------------|
| 3 | Test results summary | Whether to fix issues or proceed to deployment |

## Audit

| Check | Pass Condition |
|-------|---------------|
| Admin loads | `/admin` accessible without errors |
| CRUD works | Create, read, update, delete all function |
| API responds | All endpoints return expected data |
| Auth functional | Login/logout and permissions work |
| No console errors | Browser console shows no errors |

## Outputs

| Artifact | Location | Format |
|----------|----------|--------|
| Test results | `output/test-results.md` | Markdown checklist |
| Bug fixes log | `output/fixes.md` | Markdown |
