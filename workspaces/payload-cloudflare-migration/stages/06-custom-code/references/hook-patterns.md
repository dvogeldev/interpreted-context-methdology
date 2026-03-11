# Hook Migration Guide

## Common MongoDB Patterns

### Before: Mongoose Model Access
```typescript
// MongoDB - accessing raw Mongoose model
const hook: CollectionBeforeChangeHook = async ({ doc, req }) => {
  const mongooseModel = req.payload.db.collections.posts
  const related = await mongooseModel.aggregate([
    { $match: { category: doc.category } },
    { $sort: { views: -1 } },
    { $limit: 5 }
  ])
  doc.relatedPosts = related
  return doc
}
```

### After: Payload Local API
```typescript
// D1 - using Payload's query API
const hook: CollectionBeforeChangeHook = async ({ doc, req }) => {
  const related = await req.payload.find({
    collection: 'posts',
    where: {
      category: { equals: doc.category }
    },
    sort: '-views',
    limit: 5,
    req,
  })
  doc.relatedPosts = related.docs
  return doc
}
```

## Aggregation Alternatives

### Before: MongoDB Aggregation
```typescript
const stats = await Model.aggregate([
  { $group: { _id: '$status', count: { $sum: 1 } } }
])
```

### After: SQL via Drizzle (if needed)
```typescript
import { drizzle } from 'drizzle-orm/d1'

const hook: CollectionBeforeOperationHook = async ({ req }) => {
  const db = drizzle(req.payload.db.connection)
  const stats = await db
    .select({ status: posts.status, count: count() })
    .from(posts)
    .groupBy(posts.status)
    .all()
  return stats
}
```

## Revalidation Safety

Always check `context.disableRevalidate` in hooks:
```typescript
const hook: CollectionAfterChangeHook = async ({ doc, req, context }) => {
  if (context?.disableRevalidate) {
    return doc
  }
  // Revalidation logic here
  return doc
}
```
