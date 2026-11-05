# Search

- search values can be:
  - direct: no wrapping quotes needed
  - wrapped (preferred):
    - wrapped in quotes ("")
    - safety first, specially for regex values
- Always escape special regex characters before building regex patterns to avoid breaking the query or trigger ReDoS attacks

```sh
# escape
., *, +, ?, (, ), [, ], ^, $, \
```

**types:**

- single
- multiple
  - max: 5 search queries
  - logical
    - and (default)
    - or

**match types:**

- exact
  - "value or phrase"
- partial or contains
- starstWith, endsWith
- smart (default)
  - exact then partial

**casing:**

- sensitive (default)
- insensitve

```sh
# single
# basic
# direct (no wrapping):
?search[q]=no-wrapped values 
# wrapped:
?search[q]="wrapped" 

# fields
?search[q]="wrapped"&search[fields]=field
?search[q]="wrapped"&search[fields]=field.prop
?search[q]="wrapped"&search[fields]=field1,field2.prop

# casing type (ct)
# sensitive (default), insensitive
?search[q]="wrapped"&search[casing]=ct

# match type (mt)
# - smart (default),
# - exact, (partial or contains), 
# - startsWith, endsWith,
?search[q]="wrapped"&search[match]=mt



# combinations
?search[q]="wrapped"&search[fields]=field1,field2.prop&search[match]=mt&search[casing]=ct

```

```sh
# multiple

# backward-compatible
# indexed:
?search[0][q]="wrapped"&search[0][fields]=field&search[0][match]=mt&search[casing]=ct
# single equivalent:
?search[q]="wrapped"&search[fields]=field&search[match]=mt&search[casing]=ct


# logical: 
# default: same with logical "and"
?search[0][q]="wrapped"&search[0][fields]=field&search[0][match]=mt&search[casing]=ct
&search[1][q]="wrapped"&search[1][fields]=field&search[1][match]=mt&search[casing]=ct

# logic: and
?search[logic]=and
?search[0][q]="wrapped"&search[0][fields]=field&search[0][match]=mt&search[casing]=ct
&search[1][q]="wrapped"&search[1][fields]=field&search[1][match]=mt&search[casing]=ct

# logic: or
?search[logic]=or
?search[0][q]="wrapped"&search[0][fields]=field&search[0][match]=mt&search[casing]=ct
&search[1][q]="wrapped"&search[1][fields]=field&search[1][match]=mt&search[casing]=ct

```
