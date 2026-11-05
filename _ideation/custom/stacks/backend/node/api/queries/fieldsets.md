# Fieldsets

Selects all fields by default

**Methods:**

- whitelist
  - show only what's specified
- blacklist
  - hide only what's specified
- filtering ($elemMatch)
  - deduplicate overlaps
- slicing ($slice)
  - range: start, limit
  - max limit: 100
- sub-selection
  - show/hide fields in an array field
  - make sure the field selected is an array

**Order:**

```sh
# main fields
whitelist/blacklist

# aggregates
filtering -> slicing -> sub-selection

```

```sh
# hide sensitive fields like (optional):
# mongodb: _id, __v, etc
# fields: passwords, tokens, etc

# whitelist
?fields=field
?fields=field.prop
?fields=field1,field2.prop,field3.prop1.prop1


# blacklist
?fields=-field
?fields=-field.prop
?fields=-field1,-field2.prop,-field3.prop1.prop1

```

```sh
# mf: main field
# nf: nested field
# pf: fields in main>

# comparison (comp): eq, ne, gt, gte, lt, lte
# - refer to filters for operators



# filtering
?fields[mf][filter][pf]=value
?fields[mf.nf][filter][pf]=value
?fields[mf.nf.nf][filter][pf][comp]=value

# deduplicate overlaps
# initial:
?fields=field,field.prop
# deduplicate
?fields=field



# slicing (tuple)
?fields[field][slice]=5 # start 5
?fields[field][slice]=-3 # start -3 (reverse)
?fields[field][slice]=10,5 # start 10, limit 5



# sub-selection
?fields[mf][select]=field
?fields[mf.nf][select]=field1,-field2

```
