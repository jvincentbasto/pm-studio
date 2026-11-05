# Filter Queries

MongoDB filter queries with methods like `find()`, `findOne()`, `updateMany()`, or the `$match` aggregation stage to select specific records

## Basic

```js
// default/all
db.table.find({});

// fields
db.table.find({
  // check for exact match
  field: "value",
});
db.table.find({
  field1: "value",
  field2: "int",
  field3: "boolean",
});

// multilpe
db.table.find({ field: ["value1", "value2"] });

// nested fields
db.table.find({
  field1: "value",
  "field2.prop1": "value",
  "field2.prop2": "value",
  "field3.prop": "value",
});
```

## Comparison Operators

### `Scalar Values`

- **$eq**: equal
- **$ne**: not equal
- **$lt**: lesser than
- **$lte** lesser than and equal
- **$gt**: greater than
- **$gte** greater than and equal

```js
// comp: eq, ne, lt, lte, gt, gte
// default logic for multiple operator: "and"

// eq, ne
db.table.find({ field: { $eq: "value" } });
db.table.find({ field: { $ne: "value" } });
db.table.find({ field: { $not: { $eq: "value" } } });
db.table.find({ field: { $not: { $ne: "value" } } });

// lt, lte, gt, gte
db.table.find({
  field1: { $lt: "int" },
  field2: { $lte: "int" },
  field3: { $lt: "int", $lte: "int" },
  field4: { $not: { $lt: "int", $lte: "int" } },
});
db.table.find({
  field1: { $gt: "int" },
  field2: { $gte: "int" },
  field3: { $gt: "int", $gte: "int" },
  field4: { $not: { $gt: "int", $gte: "int" } },
});
db.table.find({
  field1: {
    // logic: and
    $gt: "int",
    $gte: "int",
    $lt: "int",
    $lte: "int",
  },
  field2: {
    $not: {
      // logic: and
      $gt: "int",
      $gte: "int",
      $lt: "int",
      $lte: "int",
    },
  },
});
```

### `Composite Values`

- **$in**: in
- **$nin**: not in
- **$all**: all (contains)

```js
// compArr: in, nin, all

// in, nin
db.table.find({
  field1: { $in: ["value1", "value2"] },
  field2: { $not: { $in: ["value1", "value2"] } },
});
db.table.find({
  field1: { $in: ["value1", "value2"] },
  field2: { $not: { $nin: ["value1", "value2"] } },
});
// all
db.table.find({
  field1: { $all: ["value1", "value2"] },
  field2: { $not: { $all: ["value1", "value2"] } },
});

// combinations
db.table.find({
  field1: { $in: ["value1", "value2"] },
  field2: { $nin: ["value1", "value2"] },
  field3: { $all: ["value1", "value2"] },
});
db.table.find({
  field1: { $not: { $in: ["value1", "value2"] } },
  field2: { $not: { $nin: ["value1", "value2"] } },
  field3: { $not: { $all: ["value1", "value2"] } },
});
```

## Element Operators (elem)

- **$exists** (boolean)
- **$type**
  - filters by type
  - **bson datetypes**: string, int, bool, array
- **$size** (int)
  - get array legnth

```js
// elem: exists, type, size

// exists
db.table.find({
  // check if non-null values exists
  field1: {
    $exists: true,
    $ne: null,
  },
  // check if these values exists
  field2: {
    $exists: true,
    $in: ["value1", "value2"],
  },
});
db.table.find({
  // check if null values exists
  field1: {
    $not: {
      $exists: true,
      $ne: null,
    },
  },
  // check if any aside these values exists
  field2: {
    $not: {
      $exists: true,
      $in: ["value1", "value2"],
    },
  },
});

// type
// values: string, int, bool, array
db.table.find({ field: { $type: "string" } });
db.table.find({ field: { $not: { $type: "string" } } });

// size
db.table.find({ field: { $size: "int" } });
db.table.find({ field: { $not: { $size: "int" } } });
```

## Search

- **$regex**
- **$text** full-text search
  - properties: $search, $caseSensitive (boolean)
  - negation (-)
  - not sorted by default, use `$meta and sort`

```js
// exact
db.table.find({ field: "exact" });
db.table.find({ field: /^exact$/i });
db.table.find({
  field: { $regex: "exact" },
});
db.table.find({
  field: { $regex: "exact", $options: "i" },
});

// partial/contains
// without quotes
db.table.find({ field: /partial or contains/ });
db.table.find({ field: /partial or contains/i });
// with quotes
db.table.find({ field: /"partial or contains"/ });
db.table.find({ field: /"partial or contains"/i });

// single quotes
db.table.find({ field: { $regex: '"partial or contains"' } });
// double quotes (preferred)
db.table.find({ field: { $regex: '"partial or contains"' } });

// case-sensitive:
db.table.find({ field: { $regex: '"partial or contains"' } });
// case-insensitive:
db.table.find({ field: { $regex: '"partial or contains"', $options: "i" } });

// startsWith
db.table.find({ field: /^startsWith/ });
db.table.find({ field: /^startsWith/i });
db.table.find({ field: { $regex: "startsWith" } });
db.table.find({ field: { $regex: "startsWith", $options: "i" } });

// endsWith
db.table.find({ field: /endsWith$/ });
db.table.find({ field: /endsWith$/i });
db.table.find({ field: { $regex: "endsWith" } });
db.table.find({ field: { $regex: "endsWith", $options: "i" } });
```

```js
// text
// properties: search, caseSensitive
// negation (-)
db.table.find({
  $text: {
    $search: "value1 value2 -negatedValue",
    caseSensitive: "boolean",
  },
});
// sorted
db.table
  .find({
    $text: {
      $search: " \"exact phrase\" ",
      caseSensitive: "boolean",
    },
    { score: { $meta: "textScore" } }
  })
  .sort({ score: { $meta: "textScore" } });

```

## Range

- **$mod**
  - tuple: [quantity, remainder]

```js
// mod
db.table.find({ field: { $mod: [quantity, remainder] } });
```

## Object

- **$jsonSchema**
  - match json schema
  - properties: required, properties

```js
// jsonSchema
// - required (fields)
// - properties (fields, bson type)
db.table.find({
  $jsonSchema: {
    required: ["field1", "field2"],
    properties: {
      field1: { bsonType: "string" }
      field2: { bsonType: "int" }
    }
  },
});

```

## Geospatial

- **$near**
  - **$geometry**
    - type: Point
    - coordinates: [longitude, latitude]
  - minmax(int): **$maxDistance**, **$minDistance**
- **geoWithin**
  - **$geometry**
    - type: Polygon
    - array of multiple coordinates
    - first and last coordinates must match to close the loop

```js
// near
// geometry, maxDistance, minDistance
// coordinates: lng, lat
db.table.find({
  field: {
    $near: {
      $geometry: {
        type: "Point",
        coordinates: ["lng", "lat"],
      },
      $maxDistance: "int",
      $minDistance: "int",
    },
  },
});

// geoWithin
// geometry
db.table.find({
  field: {
    $geoWithin: {
      $geometry: {
        type: "Polygon",
        coordinates: [
          // 1st coordinates
          [
            ["same lng", "same lat"],
            ["lng", "lat"],
            ["same lng", "same lat"],
          ],
          // 2nd coordinates
          [
            ["same lng", "same lat"],
            ["lng", "lat"],
            ["lng", "lat"],
            ["lng", "lat"],
            ["same lng", "same lat"],
          ],
        ],
      },
    },
  },
});
```

### Bitwise Operators

used to check for permissions

- **$bitsAllSet**
  - check if all specified bit positions are 1
- **$bitsAnySet**
  - check if at least one specified bit position is 1
- **$bitsAllClear**
  - check if all specified bit positions are 0
- **$bitsAnyClear**
  - check if at least one specified bit position is 0

```js
// binary: on (1), off (0)

// Every position in a binary number is worth double (2x) the one to its right
// - Switch #3: 8 points (far left)
// - Switch #2: 4 points
// - Switch #1: 2 points
// - Switch #0: 1 point (far right)
```

| sw3 (8) | sw2 (4) | sw1 (2) | sw0 (1) | Total                    |
| ------- | ------- | ------- | ------- | ------------------------ |
| 0 (OFF) | 0 (OFF) | 0 (OFF) | 1 (ON)  | 1 (any)                  |
| 0 (OFF) | 0 (OFF) | 1 (ON)  | 1 (ON)  | 3 (2 + 1)                |
| 0 (OFF) | 1 (ON)  | 0 (ON)  | 1 (ON)  | 5 (4 + 1)                |
| 1 (ON)  | 1 (ON)  | 1 (ON)  | 1 (ON)  | 15 (8 + 4 + 2 + 1) (all) |

```js
// bit = switch
// [bit,bit]

// sample permissions:
// - 1 (Read, bit 0) - binary 0001
// - 2 (Write, bit 1) - binary 0010
// - 4 (Delete, bit 2) - binary 0100
// - 8 (Admin, bit 3) - binary 1000

// - 5 (Read + Delete, 1+4 = 5) - binary 0101
```

```js
// bit: bitsAllSet, bitsAnySet, bitsAllClear, bitsAnyClear

// on: bitsAllSet, bitsAnySet
// off: bitsAllClear, bitsAnyClear
// bit position: 0 read, 1 write, 2 delete, 3 admin

// bitsAllSet
db.table.find({
  // check permissions for both read, delete
  field: {
    $bitsAllSet: [0, 2],
  },
});
// bitsAnySet
db.table.find({
  // check any permissions for read, delete
  field: {
    $bitsAnySet: [0, 2],
  },
});

// bitsAllClear
db.table.find({
  // check if "no permissions" for both read, delete
  field: {
    $bitsAllClear: [0, 2],
  },
});
// bitsAnyClear
db.table.find({
  // check if "no permissions" for any of read, delete
  field: {
    $bitsAnyClear: [0, 2],
  },
});
```

## Logical Operators

- **$not**
- **$and**
- **$or**
- **$nor**

```js
// logic: not, and, for, nor
// logicArr: and, for, nor

// not
db.table.find({
  field: {
    $not: { $[operator]: "value" },
  },
});


// and
db.table.find({
  // check if non-null values exists
  $and: [
    { field1: { $exists: true } },
    { field1: { $ne: null } },
  ],
});
// or
db.table.find({
  $or: [
    { field1: "value" },
    { field1: { $[operator]: "value" } },
    { field1: { $[operator]: ["value1","value2"] }},
  ],
});
db.table.find({
  $or: [
    { field1: { $not: { $eq: "value" }} },
    { field2: { $not: { $[operator]: "value" }} },
    { field2: { $not: { $[operator]: ["value1","value2"] }} },
  ],
});
db.table.find({
  $or: [
    { field1: "value" },
    { field1: { $[operator]: "value" }},
    { field2: { $[operator]: ["value1","value2"] }},
    { field3: { $not: { $[operator]: "value" }} },
  ],
});



// nor
db.table.find({
  $nor: [
    { field1: "value" },
    { field1: { $[operator]: "value" }},
  ],
});
db.table.find({
  $nor: [
    { field1: { $not: { $eq: "value" } }},
    { field2: { $not: { $[operator]: ["value1","value2"] }} },
  ],
});
db.table.find({
  $nor: [
    { field1: "value" },
    { field1: { $[operator]: "value" }},
    { field2: { $[operator]: ["value1","value2"] }},
    { field3: { $not: { $[operator]: "value" }} },
  ],
});



// nested
db.table.find({
  $and: [
    {
      $and: [
        { field1: "value" },
        { field2: "value" },
      ]
    },
    {
      $or: [
        { field1: "value" },
        { field2: "value" },
      ]
    },
    {
      $nor: [
        { field1: "value" },
        { field2: "value" },
      ]
    },
  ],
});
db.table.find({
  $[logicArr]: [
    {
      $[logicArr]: [
        {
          $[logicArr]: [
            { field1: "value" },
            { field2: "value" },
          ]
        }
      ]
    },
    {
      $[logicArr]: [
        {
          $[logicArr]: [
            { field1: "value" },
            { field2: "value" },
          ]
        }
      ]
    }
  ],
});

```
