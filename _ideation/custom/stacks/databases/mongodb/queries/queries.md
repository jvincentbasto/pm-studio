# Queries

## Parts

- **filter**
- **projection**
- **cursor modifiers**: `.sort()`, `.limit()`, `.skip()`

```js
db.table
  .find(
    // Filter
    {
      field1: "value",
      field2: { $[operator]: "value" }
    }, 
    // Projection
    { field1: 1, field2: 0 }, 
  )
  // Cursor Modifiers
  .sort({ field1: 1, field2: -1 })
  .skip("int")
  .limit("int");

```

### References

- See: [Filter](filters.md)
- See: [Projection](projection.md)
- See: [Modifiers](modifiers.md)
