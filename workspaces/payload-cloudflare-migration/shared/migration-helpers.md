# Migration Helpers

Utilities for migrating data from MongoDB to D1.

## Export Script

```typescript
// scripts/export-mongo.ts
import { MongoClient } from 'mongodb'
import fs from 'fs'

const uri = '{{ORIGINAL_MONGODB_URI}}'
const client = new MongoClient(uri)

async function exportCollections() {
  await client.connect()
  const db = client.db('{{PROJECT_NAME}}')
  
  const collections = await db.listCollections().toArray()
  
  for (const coll of collections) {
    const docs = await db.collection(coll.name).find({}).toArray()
    fs.writeFileSync(
      `./exports/${coll.name}.json`,
      JSON.stringify(docs, null, 2)
    )
    console.log(`Exported ${coll.name}: ${docs.length} docs`)
  }
  
  await client.close()
}

exportCollections()
```

## Transform Script

```typescript
// scripts/transform.ts
import fs from 'fs'
import { v4 as uuidv4 } from 'uuid'

function transformDocument(doc: any) {
  return {
    id: uuidv4(),
    ...doc,
    _id: undefined, // Remove Mongo ObjectId
    createdAt: new Date(doc.createdAt).toISOString(),
    updatedAt: new Date(doc.updatedAt).toISOString(),
  }
}

// Transform all exported files
const files = fs.readdirSync('./exports')
for (const file of files) {
  const docs = JSON.parse(fs.readFileSync(`./exports/${file}`, 'utf8'))
  const transformed = docs.map(transformDocument)
  fs.writeFileSync(
    `./transformed/${file}`,
    JSON.stringify(transformed, null, 2)
  )
}
```

## Import Script

Use the Payload seed function to import transformed data into D1.
