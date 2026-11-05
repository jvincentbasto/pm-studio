# Query Parameters

## Requirements

- Query strings should be readable as much as possible so that the links can be sharable
- Query string should also be readable and easy to define for developers
- Avoid invalid/conflicting queries/characters (refer to percent-encoding)
- Should have a backup query patterns that is safety first
- all query params should be able to do these operations (if possible)
  - single operations
  - multiple operations
  - nested operations
- implement and integrate all these query parameters as a callable tool and middleware for backend api

## Flow/Chaining

**Each phase is optional:**

```sh
# samples

table -> search -> sort -> fieldsets -> pagination
table -> filter -> sort -> fieldsets -> pagination
table -> search -> filter -> sort -> fieldsets -> pagination

```

## Operations

- See: [Filters](queries/filter.md)
- See: [Search](queries/search.md)
- See: [Sort](queries/sort.md)
- See: [Fieldsets](queries/fieldsets.md)
- See: [Pagination](queries/pagination.md)
