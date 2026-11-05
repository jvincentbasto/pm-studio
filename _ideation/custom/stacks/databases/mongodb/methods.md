# Methods

## Collection CRUD Methods

These methods create, read, update, and delete documents within a specific collection (`db.collection`):

| Category   | Method                | Purpose                                                                                  |
| :--------- | :-------------------- | :--------------------------------------------------------------------------------------- |
| **Create** | `insertOne()`         | Adds a single new document to a collection.                                              |
| **Create** | `insertMany()`        | Adds an array of multiple documents at once.                                             |
| **Read**   | `find()`              | Retrieves all documents matching a query filter as a cursor.                             |
| **Read**   | `findOne()`           | Returns only the first document that matches the filter.                                 |
| **Update** | `updateOne()`         | Modifies specific fields in the first matching document.                                 |
| **Update** | `updateMany()`        | Modifies specific fields in all matching documents.                                      |
| **Update** | `replaceOne()`        | Overwrites an entire matching document with a new one.                                   |
| **Delete** | `deleteOne()`         | Removes the first document that matches a filter.                                        |
| **Delete** | `deleteMany()`        | Removes all documents that match a filter.                                               |
| **Atomic** | `findOneAndUpdate()`  | Finds a document, updates it, and returns the document in one atomic step.               |
| **Atomic** | `findOneAndReplace()` | Finds a document, replaces it entirely, and returns the document atomically.             |
| **Atomic** | `findOneAndDelete()`  | Finds a document, deletes it, and returns the deleted document atomically.               |
| **Bulk**   | `bulkWrite()`         | Executes multiple mixed insert, update, replace, or delete operations in a single batch. |

### `Single & Atomic CRUD`

```js
// Raw

// Create
await db.collection("tables").insertOne({
  field: "value",
});

// Update (Atomic)
await db.collection("tables").findOneAndUpdate(
  // filter
  { field: "value" },
  // set
  { $set: { field: "value" } },
  { returnDocument: "after" },
);

// Delete
await db.collection("tables").deleteOne({ field: "value" });
```

```js
// Mongoose

// Create
await Table.create({
  field: "value",
});

// Update (Atomic)
await Table.findOneAndUpdate(
  { field: "value" },
  { $set: { field: "value" } },
  { new: true },
);

// Delete
await Table.deleteOne({ field: "value" });
```

### `Bulk CRUD`

- `insertMany`, `updateMany`, `deleteMany`, `bulkWrite`

```js
// Raw

// Bulk Create
await db
  .collection("tables")
  .insertMany([{ field: "value" }, { field: "value" }]);

// Bulk Update
await db
  .collection("tables")
  .updateMany({ field: "value" }, { $set: { field: "value" } });

// Bulk Delete
await db.collection("tables").deleteMany({ field: "value" });

// Mixed Bulk Write
await db.collection("tables").bulkWrite([
  { insertOne: { document: { field: "value" } } },
  {
    updateOne: {
      filter: { field: "value" },
      update: { $set: { field: "value" } },
    },
  },
  { deleteOne: { filter: { field: "value" } } },
]);
```

```js
// Mongoose

// Bulk Create
await Table.insertMany([{ field: "value" }, { field: "value" }]);

// Bulk Update
await Table.updateMany({ field: "value" }, { $set: { field: "value" } });

// Bulk Delete
await Table.deleteMany({ field: "value" });

// Mixed Bulk Write
await Table.bulkWrite([
  { insertOne: { document: { field: "value" } } },
  {
    updateOne: {
      filter: { field: "value" },
      update: { $set: { field: "value" } },
    },
  },
  { deleteOne: { filter: { field: "value" } } },
]);
```

## Query & Cursor Modifiers

When using `find()`, MongoDB returns a cursor that you can chain with modifier methods to shape the output:

- `cursor.sort()`
  - Orders the returned documents by specified fields in ascending (`1`) or descending (`-1`) order.
- `cursor.limit()`
  - Restricts the maximum number of documents returned in the result set.
- `cursor.skip()`
  - Bypasses a specified number of documents before returning results, which is useful for pagination.
- `cursor.project()`
  - Selects specific fields to include (`1`) or exclude (`0`) in the returned documents.
- `cursor.hint()`
  - Forces the query optimizer to use a specific index for the query.
- `db.collection.countDocuments()`
  - Returns the exact count of documents that match a given query filter.
- `db.collection.estimatedDocumentCount()`
  - Returns a fast, approximate count of all documents in a collection using metadata.
- `db.collection.distinct()`
  - Finds and returns an array of unique values for a specified field across a collection.

### `Querying, Projection & Pagination`

```js
// Raw

await db
  .collection("tables")
  .find({ field: { $[operator]: "value" } })
  .project({ field1: 1, field2: 1, _id: 0 })
  .sort({ field1: 1, field2: -1 })
  .skip(0)
  .limit(10)
  .toArray();

await db
  .collection("tables")
  .countDocuments({ field: "value" });
```

```js
// Mongoose

await User.find({ field: { $[operator]: "value" } })
  .select("field1 field2 -_id")
  .sort({ field1: 1, field2: -1 })
  .skip(0)
  .limit(10)
  .lean()
  .exec();

await User.countDocuments({ field: "value" });
```

## Aggregation & Indexing Methods

These methods handle complex data processing and query performance tuning:

- `db.collection.aggregate()`
  - Processes data records through a multi-stage pipeline (such as `$match`, `$group`, and `$project`) to return computed results.
- `db.collection.createIndex()`
  - Builds a single or compound index on fields to speed up query execution.
- `db.collection.createIndexes()`
  - Builds multiple indexes on a collection in a single operation.
- `db.collection.getIndexes()`
  - Lists all existing indexes currently defined on a collection.
- `db.collection.dropIndex()`
  - Removes a specific index from a collection.
- `db.collection.dropIndexes()`
  - Removes all non-`_id` indexes from a collection.
- `db.collection.reIndex()`
  - Rebuilds all existing indexes on a collection.
- `db.collection.explain()`
  - Displays detailed execution statistics to help analyze and optimize query performance.
- `db.collection.watch()`
  - Opens a change stream cursor to listen for real-time data changes on the collection.

### `Aggregation & Indexing`

```js
// Raw

// Aggregation
const stats = await db
  .collection("tables")
  .aggregate([
    { $match: { field: { $[operator]: "value" } } },
    { $group: { _id: "$role", totalUsers: { $sum: 1 } } },
  ])
  .toArray();

// Indexing
await db.collection("tables").createIndex({ email: 1 }, { unique: true });
await db.collection("tables").getIndexes();
```

```js
// Mongoose

// Aggregation
const stats = await User.aggregate([
  { $match: { field: { $[operator]: "value" } } },
  { $group: { _id: "$role", totalUsers: { $sum: 1 } } },
]);

// Indexing (defined via Schema)
userSchema.index({ email: 1 }, { unique: true });
await User.listIndexes();
```

## Database, Collection & Administrative Methods

Run on the `db` or `db.collection` objects, these methods manage database structure, sessions, and server status:

- `db.createCollection()`
  - Explicitly creates a new collection or view with custom options (such as validation rules or capped sizes).
- `db.getCollectionNames()`
  - Returns an array containing the names of all collections and views in the current database.
- `db.collection.drop()`
  - Deletes a specific collection and all of its indexes from the database.
- `db.collection.renameCollection()`
  - Renames an existing collection within the database.
- `db.collection.stats()`
  - Returns storage and index size statistics for a specific collection.
- `db.dropDatabase()`
  - Deletes the current database along with all of its collections and data.
- `db.getSiblingDB()`
  - Allows you to access and run operations on a different database without switching your active shell context.
- `db.runCommand()`
  - Executes low-level database administrative or diagnostic commands.
- `db.stats()`
  - Returns storage and performance metrics for the current database.
- `db.getMongo().startSession()`
  - Starts a client session for multi-document ACID transactions.

### `Database Administration & Transactions`

```js
// Raw
// List all collections
await db.listCollections().toArray();

// Get database stats
await db.stats();

// Multi-document Transaction
const session = client.startSession();
await session.withTransaction(async () => {
  await db
    .collection("tabels")
    .updateOne({ field: "value" }, { $inc: { field: "=int" } }, { session });
  await db
    .collection("tabels")
    .updateOne({ field: "value" }, { $inc: { field: "int" } }, { session });
});
await session.endSession();
```

```js
// Mongoose
// List all collections
await mongoose.connection.db.listCollections().toArray();

// Get database stats
await mongoose.connection.db.stats();

// Multi-document Transaction
const session = await mongoose.startSession();
await session.withTransaction(async () => {
  await Table.updateOne(
    { field: "value" },
    { $inc: { field: "-int" } },
    { session },
  );
});
```
