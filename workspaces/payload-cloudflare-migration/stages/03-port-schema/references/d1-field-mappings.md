# D1 Field Type Mappings

## MongoDB to SQLite/D1

| MongoDB Type | SQLite Equivalent | Payload Config |
|--------------|-------------------|----------------|
| `ObjectId` | `TEXT` (UUID) | `idType: 'uuid'` |
| `String` | `TEXT` | `type: 'text'` |
| `Number` | `INTEGER` or `REAL` | `type: 'number'` |
| `Boolean` | `INTEGER` (0/1) | `type: 'checkbox'` |
| `Date` | `TEXT` (ISO 8601) | `type: 'date'` |
| `Array` | JSON or join table | `type: 'array'` |
| `Object` (nested) | JSON string | Handle carefully |

## Unsupported Mongo Features

The following MongoDB features have no direct D1 equivalent:

- **Geospatial queries** (`$near`, `$geoWithin`) - Use PostGIS or external service
- **Text search** (`$text`) - Implement with full-text search service
- **Aggregation pipeline** - Use SQL queries or application-level logic
- **Custom collations** - SQLite uses binary collation

## Common Adaptations

### Geospatial Data
```typescript
// Before (MongoDB)
{
  type: 'point',
  name: 'location',
}

// After (D1)
{
  type: 'group',
  name: 'location',
  fields: [
    { type: 'number', name: 'lat' },
    { type: 'number', name: 'lng' },
  ],
}
```

### Nested Objects
```typescript
// Store as JSON string if complex
{
  type: 'json',
  name: 'metadata',
}
```
