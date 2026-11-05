# Projection Queries

## Basic

```js
// projection query
db.table.find({},{
  _id: 0,
  field: 1,
  "field.prop": 1
});

// project method
db.table.find({}).project({
  _id: 0,
  field: 1,
  "field.prop": 1
});

```

## $slice

- show only a portion of an array
- [start, limit]

```js
// $slice
db.table.find({}).project({
  field: { $slice: ["start", "limit"] }
});

```

## $elemMatch

- show only fields with matching values

```js
// elemMatch
db.table.find(
  {},
  {
    field: {
      $elemMatch: {
        field1: "value",
        field2: { $[operator]: "value" },
      },
    },
  }
);

```
