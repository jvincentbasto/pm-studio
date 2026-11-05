# Cursor Modifiers

## Sort

```js
db.table.find({}).sort({
  field1: 1,
  "field2.prop1": -1,
  "field2.prop2": 1,
  "field2.prop3.prop1": -1,
  field3: 1
});

```

## Pagination

- **skip**
- **limit**

```js
db.table.find({})
  .skip("int")
  .limit("int");

```
