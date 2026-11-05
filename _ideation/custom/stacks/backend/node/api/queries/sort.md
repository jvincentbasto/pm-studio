# Sort

- multi-sorting
- default: sort by the lastest record to oldest

**Modes:**

uses top-level sorting by default

- asc
- desc (-)

**Nested Types:**

- top-level (default)
  - sorted in the same level
    - all 1st layer and nested fields
- structured/scoped
  - sorted per scope/layer

```sh
# modes

# asc
?sort=field
?sort=field1,field2

# desc
?sort=-field
?sort=-field1,-field2

# nested
?sort=field.prop
?sort=field1.prop1,-field1.prop2,field1.prop3.prop1
```

```sh
# top-level (default)

?sort=field1,field2.prop1,-field2.prop2,-field3.prop1.prop1,-field3
# field1, field2.prop1,-field2.prop2, -field3.prop1.prop1

```

```sh
# structured/scoped

?sort[field1]=prop
?sort[field1]=prop1,-prop2
?sort[field1.prop1]=-prop1,prop2

?sort=field1&sort[field2]=prop1,-prop2&sort[field3.prop1]=-prop1,prop2
# layer 1: field1
# layer 2: field2.prop1, -field2.prop2
# layer 3: -field3.prop1.prop1, field3.prop1.prop2

```
