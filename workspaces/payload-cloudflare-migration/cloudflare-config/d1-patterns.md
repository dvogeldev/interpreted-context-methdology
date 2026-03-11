# D1 Patterns

SQLite/D1 patterns specific to {{PROJECT_NAME}}.

## Database Configuration

```typescript
// payload.config.ts
db: sqliteAdapter({
  client: {
    url: process.env.DATABASE_URI,
  },
  idType: 'uuid', // Required for D1
})
```

## Common Queries

### Find by ID
```sql
SELECT * FROM {{PROJECT_NAME}}_posts WHERE id = ?
```

### List with Pagination
```sql
SELECT * FROM {{PROJECT_NAME}}_posts 
ORDER BY created_at DESC 
LIMIT ? OFFSET ?
```

## Migrations

Run migrations with:
```bash
pnpm payload migrate
```

Apply to production:
```bash
wrangler d1 migrations apply {{D1_DATABASE_NAME}} --remote
```
