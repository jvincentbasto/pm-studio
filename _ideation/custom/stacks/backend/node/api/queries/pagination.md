# Pagination

- default record limit is 100
- max record limit is 100

**Modes:**

- offset
  - page
  - limit
- cursor
  - cursor
  - limit

```sh
# offset
?page=index # default limit: 100
?limit=limit # default page: 1st page
?page=index&limit=limit

# cursor
&limit=limit
?cursor=string # default page: 1st page
?cursor=string&&limit=limit

```
