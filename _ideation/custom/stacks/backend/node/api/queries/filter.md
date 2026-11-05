# Query Filters

## Placeholder Legend

- **field** — Top-level field name or dot-noted nested path
- **comp** — Single-value comparison operator
  - eq, ne, gt, gte, lt, lte
- **compArr** — Multi-value array operator
  - in, nin, all
- **elem** — Single-value element operator
  - exists, size, type
- **bit** — Bitwise operator
  - bitsAllSet, bitsAnySet, bitsAllClear, bitsAnyClear
- **logical** — Logical grouping operator
  - or, and, nor
- **index** — Zero-based array index
  - 0, 1, 2...
- **value** — Single scalar value
  - string, number, bool, date
- **value1,value2**
  - Multiple values (comma-separated or repeated & keys)

## Paterns (Hierarchical)

```sh
# 1 Bracket (?filter[key]=...)
# single value
?filter[field]=value
?filter[field.prop]=value
?filter[text]=value

# multiple value ($in)
?filter[field]=value1,value2
?filter[field]=value1&filter[field]=value2
?filter[field.prop]=value1,value2
?filter[field.prop]=value1&filter[field.prop]=value2

```

```sh
# 2 Brackets (?filter[field][operator]=...)
# single value
?filter[field][comp]=value
?filter[field][elem]=value
?filter[field][regex]=value
?filter[field][bit]=value

# Multiple Values (list or fixed tuple)
?filter[field][compArr]=value1,value2
?filter[field][compArr]=value1&filter[field][compArr]=value2
?filter[field][mod]=divisor,remainder
?filter[field][near]=lng,lat
?filter[field][geoWithin]=lng1,lat1,lng2,lat2

```

```sh
# 3 Brackets (?filter[field][not][operator]=...)
# single value
?filter[field][not][comp]=value
?filter[field][not][elem]=value
?filter[field][not][regex]=value
?filter[field][not][bit]=value

# multiple value
?filter[field][not][compArr]=value1,value2
?filter[field][not][compArr]=value1&filter[field][not][compArr]=value2
?filter[field][not][mod]=divisor,remainder

```

```sh
# 3+ Brackets - Logical Grouping 
# (?filter[logical][index][...]=...)

# Wrapping Level 1 Brackets (Exact Match)
?filter[logical][index][field]=value
?filter[logical][index][field]=value1,value2
?filter[logical][index][field]=value1&filter[logical][index][field]=value2

# Wrapping Level 2 Brackets (Field + Operator)
?filter[logical][index][field][comp]=value
?filter[logical][index][field][elem]=value
?filter[logical][index][field][regex]=value
?filter[logical][index][field][compArr]=value1,value2
?filter[logical][index][field][mod]=divisor,remainder

# Wrapping Level 3 Brackets (Negated Operator)
?filter[logical][index][field][not][comp]=value
?filter[logical][index][field][not][compArr]=value1,value2

# Recursive Logical Nesting (logical inside logical)
?filter[logical][index][logical][index][field]=value
?filter[logical][index][logical][index][field][comp]=value
?filter[logical][index][logical][index][field][compArr]=value1,value2
```

## Pattern (By Data Types)

- scalar
  - logic: only or
- composite
  - logic: or/and

```sh
# comparison (comp): eq, ne, gt, gte, lt, lte
# element (elem): exists, size, type
# bit: bitsAllSet, bitsAnySet, bitsAllClear, bitsAnyClear
# logical: or, and, nor



# scalar
# basic
?filter[field]=value
?filter[field.prop]=value

# repeated keys
# scalar: same fields (only or)
?filter[field1]=value1&filter[field1]=value2

# comparision | elements
?filter[field][comp]=value
?filter[field][elem]=value
?filter[field][not][comp]=value
?filter[field][not][elem]=value

# search
?filter[field][regex]=value
?filter[field][not][regex]=value
?filter[text]=value

# bit
?filter[field][bit]=value
?filter[field][not][bit]=value



# logical
# basic
?filter[logical][index][field]=value

# repeated keys
# scalar: same fields (only or)
?filter[logical][index][field1]=value1&filter[logical][index][field1]=value2

# comparision | elements
?filter[logical][index][field][comp]=value
?filter[logical][index][field][elem]=value
?filter[logical][index][field][not][comp]=value

# search
?filter[logical][index][field][regex]=value

# recursive
?filter[logical][index][logical][index][field]=value
?filter[logical][index][logical][index][field][comp]=value

```

```sh
# comprison array (compArr): in, nin, all
# logical: or, and, nor



# composite
# basic - multiple value ($in)
?filter[field]=value1,value2

# composite:
?filter[field]=value&filter[field]=value
?filter[field]=value1,value2&filter[field]=value1,value2

# nested
?filter[field.prop]=value1,value2
?filter[field.prop]=value1&filter[field.prop]=value2

# comparison array
?filter[field][compArr]=value1,value2
?filter[field][compArr]=value1&filter[field][compArr]=value2
?filter[field][not][compArr]=value1,value2
?filter[field][not][compArr]=value1&filter[field][not][compArr]=value2

# range (tuple)
?filter[field][mod]=divisor,remainder
?filter[field][not][mod]=divisor,remainder

# geolocation (tuple)
?filter[field][near]=lng,lat
?filter[field][geoWithin]=lng1,lat1,lng2,lat2



# logical
# basic
?filter[logical][index][field]=value1,value2

# repeated keys
# composite
?filter[logical][index][field]=value1&filter[logical][index][field]=value2
?filter[logical][index][field]=value1,value2&filter[logical][index][field]=value1,value2


# comparison array
?filter[logical][index][field][compArr]=value1,value2
?filter[logical][index][field][not][compArr]=value1,value2

# range
?filter[logical][index][field][mod]=divisor,remainder


# recursive
?filter[logical][index][logical][index][field][compArr]=value1,value2

```

## Regex (MongoDB $regex)

**Not Allowed:**

- **comp** — Single-value comparison operator
  - eq, ne, gt, gte, lt, lte
- **elem** — Single-value element operator
  - exists, size, type
- **bit** — Bitwise operator
  - bitsAllSet, bitsAnySet, bitsAllClear, bitsAnyClear
- **text**
  - Takes a plain search string for text indexes, not a regular expression
- **tuples**
  - mod, near, geoWithin

**Allowed:**

- **regex** — use $regex inside a field
- **compArr** — Multi-value array operator
  - in, nin, all

## Pattern (By Value Types)

**Refer to percent-encoding:**

- categories
  - normal value
  - wrapped value

```sh
# comparison (comp): eq, ne, gt, gte, lt, lte
# element (elem): exists, size, type
# bit: bitsAllSet, bitsAnySet, bitsAllClear, bitsAnyClear

# comprison array (compArr): in, nin, all
# logical: or, and, nor



# normal
# basic
?filter[field]=value
?filter[field]=value1,value2

# repeated keys
# scalar: same fields (only or)
?filter[field1]=value1&filter[field1]=value2
# composite:
?filter[field]=value&filter[field]=value
?filter[field]=value1,value2&filter[field]=value1,value2

# nested
?filter[field.prop]=value
?filter[field.prop]=value1,value2
?filter[field.prop]=value1&filter[field.prop]=value2


# comparison | elements
?filter[field][comp]=value
?filter[field][elem]=value
?filter[field][not][comp]=value
?filter[field][not][elem]=value

# comparison array
?filter[field][compArr]=value1,value2
?filter[field][compArr]=value1&filter[field][compArr]=value2
?filter[field][not][compArr]=value1,value2
?filter[field][not][compArr]=value1&filter[field][not][compArr]=value2


# search
?filter[field][regex]=value
?filter[field][not][regex]=value
?filter[text]=value

# range (tuple)
?filter[field][mod]=divisor,remainder
?filter[field][not][mod]=divisor,remainder

# geolocation (tuple)
?filter[field][near]=lng,lat
?filter[field][geoWithin]=lng1,lat1,lng2,lat2



# logical 
# basic
?filter[logical][index][field]=value
?filter[logical][index][field]=value1,value2

# repeated keys
# scalar: same fields (only or)
?filter[logical][index][field1]=value1&filter[logical][index][field1]=value2
# composite:
?filter[logical][index][field]=value1&filter[logical][index][field]=value2
?filter[logical][index][field]=value1,value2&filter[logical][index][field]=value1,value2


# comparision | elements
?filter[logical][index][field][comp]=value
?filter[logical][index][field][elem]=value
?filter[logical][index][field][not][comp]=value

# comparison array
?filter[logical][index][field][compArr]=value1,value2
?filter[logical][index][field][not][compArr]=value1,value2


# search
?filter[logical][index][field][regex]=value

# range
?filter[logical][index][field][mod]=divisor,remainder


# recursive
?filter[logical][index][logical][index][field]=value
?filter[logical][index][logical][index][field][comp]=value
?filter[logical][index][logical][index][field][compArr]=value1,value2

```

```js
// wrapped
// - used when quotes exists ("") in a value
// - default: search for "exact value or phrase"
// - refer to percent-encoding for samples (wrapped values)

// query
// - comparison arrays: $in, $nin, $all
// - default: search for "exact value or phrase"
db.table.find({
  field: { $in: ["item1", "exact value/phrase"] },
  field: { $in: ["item1", "contains/parial value"] },
  field: { $in: ["item1", "start/ends with"] },
  field: { $in: ["item1", /safe_regex1/] }
});

```

```sh
# regex - $regex directly to a field
# comprison array (compArr): in, nin, all



# basic
?filter[field]="wrapped"
?filter[field]="wrapped",normal


# repeated keys
# scalar: same fields (only or)
?filter[field1]="wrapped1"&filter[field1]="wrapped2"

# composite:
?filter[field]="wrapped1"&filter[field]="wrapped1"
?filter[field1]="wrapped1",normal1&filter[field2]="wrapped1",normal1


# nested
?filter[field.prop]="wrapped"
?filter[field.prop]="wrapped1","wrapped2"
?filter[field.prop]="wrapped1"&filter[field.prop]="wrapped2"


# comparison array
?filter[field][compArr]="wrapped1","wrapped2"
?filter[field][compArr]="wrapped1"&filter[field][compArr]="wrapped2"
?filter[field][not][compArr]="wrapped1","wrapped2"
?filter[field][not][compArr]="wrapped1"&filter[field][not][compArr]="wrapped2"


# search
?filter[field][regex]="wrapped"
?filter[field][not][regex]="wrapped"



# logical 
# basic
?filter[logical][index][field]="wrapped"
?filter[logical][index][field]="wrapped1","wrapped2"

# repeated keys
# scalar: same fields (only or)
?filter[logical][index][field1]="wrapped1"&filter[logical][index][field1]="wrapped2"
# composite:
?filter[logical][index][field]="wrapped1"&filter[logical][index][field]="wrapped2"
?filter[logical][index][field]="wrapped1","wrapped2"&filter[logical][index][field]="wrapped1","wrapped2"



# comparison array
?filter[logical][index][field][compArr]="wrapped1","wrapped2"
?filter[logical][index][field][not][compArr]="wrapped1","wrapped2"


# search
?filter[logical][index][field][regex]="wrapped"


# recursive
?filter[logical][index][logical][index][field]="wrapped"
?filter[logical][index][logical][index][field][comp]="wrapped"
?filter[logical][index][logical][index][field][compArr]="wrapped1","wrapped2"

```

## Logic Scopes

- single field (sfield)
  - self scoped
  - logic: n/a, default (or)
  - categories: scalar, composite
- multiple field (mfield)
  - field to field scoped
  - logic: or/and
  - categories: scalar, composite

## Patterns (By Logic Scopes)

```sh
# sfield
# assuming fields are the same

# scalar (value: or), (field: n/a, default - or)
# combinations:
# - (value1 || value2)
# - (value1) or (value2) 

# normal:
?filter[field]=value1,value2
?filter[field][comp]=value1,value2
?filter[field][comp]=value1,value2
?filter[field1]=value1&filter[field1]=value2

# wrapped:
# default pattern
?filter[field1][regex]="wrapped"&filter[field1]=normal
# custom pattern - handle in api
# - $in: normal, normal1 normal2, 
# - $regex: wrapped, wrapped1, wrapped2
?filter[field]="wrapped",normal
?filter[field]="wrapped1",normal1,"wrapped2",normal2



# composite (value: or/and), (field: or)
# combinations:
# - (value1 || value2) or (value3 || value4)
# - (value1 || value2) or (value3 && value4)
# - (value1 && value2) or (value3 || value4)
# - (value1 && value2) or (value3 && value4)

# normal:
?filter[field1]=value1,value2&filter[field1]=value3,value4

# wrapped:
# custom pattern - handle in api
# - $in: normal1 normal2,
# - $regex: wrapped1, wrapped2
?filter[field1]="wrapped1",normal1&filter[field1]="wrapped2",normal2

```

```sh
# mfield

# scalar (value: or), (field: or/and)
?filter[field1]=value1,value2&filter[field1]=value3,value4
# combinations:
# - (value1 || value2) or (value3 || value4)
# - (value1 || value2) and (value3 || value4)

?filter[field1]=value1,value2&filter[field2]=value1,value2
# combinations:
# - (value1 || value2) or (value1 || value2)
# - (value1 || value2) and (value1 || value2)



# composite (value: or/and), (field: or/and)
?filter[field1]=value1,value2&filter[field1]=value3,value4
# combinations:
# - (value1 || value2) or (value3 || value4)
# - (value1 || value2) or (value3 && value4)
# - (value1 && value2) or (value3 || value4)
# - (value1 && value2) or (value3 && value4)
# - (value1 || value2) and (value3 || value4)
# - (value1 || value2) and (value3 && value4)
# - (value1 && value2) and (value3 || value4)
# - (value1 && value2) and (value3 && value4)

?filter[field1]=value1,value2&filter[field2]=value1,value2
# combinations:
# - (value1 || value2) or (value1 || value2)
# - (value1 || value2) or (value1 && value2)
# - (value1 && value2) or (value1 || value2)
# - (value1 && value2) or (value1 && value2)
# - (value1 || value2) and (value1 || value2)
# - (value1 || value2) and (value1 && value2)
# - (value1 && value2) and (value1 || value2)
# - (value1 && value2) and (value1 && value2)

```

```sh
# equation: 
# (value1 [op] value2) [op] (value3 [op] value4) [op] (value5 [op] value6)



# given:
# op (operator choices): 2 (or/and)
# g (groups per row): 3
# ig (items per group): 
# - even: 2
# - uneven: 2 (1st,2nd,3rd)


# operator
# opg (operators/group): 
# - even: ig-1 → 2-1 = 1 
# - uneven: ig-1 → 2-1 = 1 (1st, 2nd, 3rd)
# opr (operators/row): g-1 → 3-1 = 2

# top-groups (total inner operators/row): 
# - even: opg*g → 1*3 = 3
# - uneven: opg(1st+2nd+3rd) = 1+1+1=3
# top-row (total operators/row): 
# - even: top-groups+opr → 3+2 = 5
# - uneven: top-groups+opr → 3+2 = 5


# combination
# comg (combo/group): 
# - even: op^opg → 2^1 = 2
# - uneven: op^opg → 2^1 = 2
# - or, and
# comr (combo/row): op^opr → 2^2 = 4
# - (or or), (or and), (and or), (and and)
# comgb (combo/(group/block)): comg^g → 2^3 = 8
# - (or or or), 
# - (and or or), (or and or), (or or and)
# - (and and or), (or and and), (and or and)
# - (and and and), 

# b (blocks): comr → 4
# r (rows/block): comgb → 8
# tcombo (total combos): r*b (comr*comgb) → 8*4 = 32


# total
# ir (items/row): ig*g → 2*3 = 6
# ib (items/block): ir*r → 6*8 = 48
# titems (total items): ib*b → 48*4 = 192

# opb (operators/block): top-row*r → 5*8 = 40
# top-block (total operators/block): opb → 40
# top (total operators): opb*b = 40*4 = 160



# (value1 || value2) or (value3 || value4) or (value5 || value6)
# (value1 && value2) or (value3 || value4) or (value5 || value6)
# (value1 || value2) or (value3 && value4) or (value5 || value6)
# (value1 || value2) or (value3 || value4) or (value5 && value6)
# (value1 && value2) or (value3 && value4) or (value5 || value6)
# (value1 || value2) or (value3 && value4) or (value5 && value6)
# (value1 && value2) or (value3 || value4) or (value5 && value6)
# (value1 && value2) or (value3 && value4) or (value5 && value6)

# (value1 || value2) or (value3 || value4) and (value5 || value6)
# (value1 && value2) or (value3 || value4) and (value5 || value6)
# (value1 || value2) or (value3 && value4) and (value5 || value6)
# (value1 || value2) or (value3 || value4) and (value5 && value6)
# (value1 && value2) or (value3 && value4) and (value5 || value6)
# (value1 || value2) or (value3 && value4) and (value5 && value6)
# (value1 && value2) or (value3 || value4) and (value5 && value6)
# (value1 && value2) or (value3 && value4) and (value5 && value6)

# (value1 || value2) and (value3 || value4) or (value5 || value6)
# (value1 && value2) and (value3 || value4) or (value5 || value6)
# (value1 || value2) and (value3 && value4) or (value5 || value6)
# (value1 || value2) and (value3 || value4) or (value5 && value6)
# (value1 && value2) and (value3 && value4) or (value5 || value6)
# (value1 || value2) and (value3 && value4) or (value5 && value6)
# (value1 && value2) and (value3 || value4) or (value5 && value6)
# (value1 && value2) and (value3 && value4) or (value5 && value6)

# (value1 || value2) and (value3 || value4) and (value5 || value6)
# (value1 && value2) and (value3 || value4) and (value5 || value6)
# (value1 || value2) and (value3 && value4) and (value5 || value6)
# (value1 || value2) and (value3 || value4) and (value5 && value6)
# (value1 && value2) and (value3 && value4) and (value5 || value6)
# (value1 || value2) and (value3 && value4) and (value5 && value6)
# (value1 && value2) and (value3 || value4) and (value5 && value6)
# (value1 && value2) and (value3 && value4) and (value5 && value6)

```
