# Percent-Encoding (RFC 3986)

- URL converted into a % followed by two hexadecimal digits
- Do not encode/decode manually
  - Use your language's encoder/decoder
    - js: encodeURIComponent, URLSearchParams, etc

## Allowed Without Encoding (Unreserved Characters)

- always safe to use directly without percent-encoding

```sh
# letters 
A–Z a–z 
# numbers 
0–9
# symbols (only 4) 
- (.) _ ~ 

```

## Allowed Only for Structure (Reserved Characters)

- act as delimiters to separate parts of a URL
- can be used directly when performing structural job
- must be encoded inside actual data (search, filename, etc)

```sh
# default
: / \# ? & = @ [] +

# sub-delimeters
# used in specific URI schemes
! $ '' () * , ;

```

| Symbol | Description | Percent-Encoding |
| :---: | --- | :---: |
| : | colon. separate ports | %3A |
| / | separate path segments (forward slash) | %2F |
| # | starts page achor | %23 |
| ? | starts query string | %3F |
| = | assigns value to key | %3D |
| & | separate query params | %26 |
| @ | separate user infro from host | %40 |
| [ ] | Encloses IPv6 addresses | %5B %5D |
| + | Represents a space in form data </br> (application/x-www-form-urlencoded) | %2B |

| Symbol | Description | Percent-Encoding |
| :---: | --- | :---: |
| ! | exclamtion mark | %21 |
| $ | dollar sign | %24 |
| ' | single quote | %27 |
| ( ) | paranthesis | %28 %29 |
| * | asterisk | %2A |
| , | comma | %2C |
| ; | semicolon | %3B |

## Not Allowed Raw (Must Always Be Encoded)

- URL must be converted into a % followed by two hexadecimal digits

```sh
# Unsafe ASCII symbols  
# strings:
`` "" 
# brackets:
<>  {} 
# others:
| \ (backslash) ^



# Non-ASCII characters
# accented letters, emojis, and non-Latin scripts
# samples:
ñ é 中



# Control characters
# reserved hex:
# hexadecimal (base-16) -> decimal (base-10) -> ASCII slots:
0–31 and 127

# invisible/control:
newlines, tabs, enter, backspace, escape 

# samples:
# must be % and 2 hexadecimal
site.com%0 

# 31 (hex) = 49 (decimal) -> ASCII slot 49 = 1 (digit)
site.com%31 -> site.com1

```

| Symbol | Description | Percent-Encoding |
| :---: | --- | :---: |
| space | Raw spaces are invalid or "+" inside HTML form submissions | %20 |
| % | percent sign | %25 |
| ` | backticks | %60 |
| " | double quote | %22 |
| <> | angle brackets | %3C %3E |
| {} | curly brackets | %7B %7D |
| \| | pipe | %7C |
| \ | backslash | %5C |
| ^ | caret | %5E |

### `Double Encoding`

```sh
% %25 (percent)
. %2E (dot)

# converts % (percent) from "%"2E (dot percent-encoded)
%25 (%) + %2E (.) -> %252E

```

### `Mostly Used`

```sh
# most commonly used percent-enccoding
# strings:
space %20
"" %22
'' %27
\ %5C (backslash)

# delimeter:
, %2C
; %3B

# keys:
: %3A
[ ] %5B %5D
{ } %7B %7D

# nesting (double encoding):
% %25 (percent)
. %2E (dot)
%252E

```

## Percent-Encoding Summary

```sh
# Allowed Without Encoding (Unreserved Characters)
A–Z a–z 0–9 - (.) _ ~ 



# Allowed Only for Structure (Reserved Characters)
# default
: / \# ? & = @ [] +
%3A %2F %23 %3F %26 %3D %40 (%5B %5D) %2B
# %3A %2F %23 %3F %26 %3D %40 %5B%5D %2B

# sub-delimeters
! $ '' () * , ;
%21 %24 %27 (%28 %29) %2A %2C %3B
# %21 %24 %27%27 %28%29 %2A %2C %3B



# Not Allowed Raw (Must Always Be Encoded)
# default:
space % `` "" <> {}
%20 %25 %60 %22 (%3C %3E) (%7B %7D)
# %20 %25 %60%60 %22%22 %3C%3E %7B%7D

# others:
| \ ^
%7C %5C %5E

```

## Conversion

### `Convertion Flow`

- original/unencoded value
- escape values (escape-sequence)
  - use only when quotes are included as data
  - ``" \"inner-quotes\" "``
- initial conversion
  - w/o spaces, quotes (outer), commas (delimeter)
    - ``" %5C%22inner-quotes%5C%22 "``
    - ``" value1%2Cvalue2 ",value1,value2``
- final conversion
  - w/ spaces:
    - default: %20
    - plus sign (alternative): +

#### Note

- this is just a visualization pattern for converting values
- implementation could be different, but should follow/match the pattern and results.

#### References

- See: [Escaep Sequences](escape-sequence.md)

### `Value Types`
  
- **Single Values**
  - normal value
  - wrapped value
- **Multiple Values**
  - normal value
  - wrapped value

### `Wrapped Values`

- **used for searching**
  - default: exact values or phrases
  - startsWith, endsWith
  - contains/partial values
  - regex values
  - etc
- values that has quotes will be treated as wrapped values
- value that has commas (,) should be wrapped in quotes

```sh
# single values
# value:
# it's the "best" value

# wrapped:
"it's the "best" value"

# value (escaped):
"it's the \"best\" value"



# multiple values
# value:
# it's the "best" value,value1,value2

# wrapped:
"it's the "best" value",value1,value2

# value (escaped):
"it's the \"best\" value",value1,value2
```

#### Double quotes ("")

- universal standard for exact-phrase search across almost all search engines:
  - Google, Elasticsearch, SQL full-text, Algolia
- odd/unbalanced quotes (handle options):
  - reject w/ 404 (no stripping) — best for Developer APIs
  - strip stray quotes — best for User-Facing Search Bars

#### Escape-Sequence

- optional: double the quotes
- use to escape values
- ``" \"double\" "`` or ``" ""double""" "``

#### Regex or a CSV-style splitter

- splits on commas only when they are outside double quotes
- do not use regular split function ``.split(,)``

```sh
# parser
# value (escaped):
" It's \"the\" 1st, 2nd, ""last"" ",value1,value2



# regex/csv splitter 
# parsed:
[" It's "the" 1st, 2nd, \"last\" ", value1, value2]


# regular split 
# parsed:
[" It's \"the\" 1st", 2nd, "\"last\" ", value1, value2]

```

```sh
# odd/unbalanced quotes

# without stripping strays:
# excess quotes are converted to \"
# " -> \"

# with stripping strays:
# excess quotes are removed completely
# " ->



# regex 
# - tries to pairs quotes first
# - if excess quotes exists, it groups the remaining and wraps them with quotes


# without commas:
# value: 
# - " \"escaped\" "e"x"c"e"s"s" "
# pair: " \"escaped\" "
# excess (6): e"x"c"e"s"s" "
# no strip: "e\"x\"c\"e\"s\"s\" \""
# strip: "excess "


# with commas:
# value: " \"escaped\" ,e,",x,",c,",e,",s,",s, "
# pair: " \"escaped\" ,e,"
# split: 
# - ,x,
# - ",c,"
# - ,e,
# - ",s,"
# - ,s,
# -  "
# no strip: 
# - "x"
# - ",c,"
# - "e"
# - ",s,"
# - "s"
# - "\""
# strip: 
# - "x"
# - ",c,"
# - "e"
# - ",s,"
# - "s"
# - removed

```

```json
// output
// " It's \"the\" 1st, 2nd, ""last"" "1"2" ",value1,value2


// without striping stray:
[
  {
    "value": " It's \"the\" 1st, 2nd, \"last\" ",
    "isPhrase": true
  },
  {
    "value": "1\"2\" \"",
    "isPhrase": false
  },
  {
    "value": "value1",
    "isPhrase": false
  },
  {
    "value": "value2",
    "isPhrase": false
  }
]

// with striping stray:
[
  {
    "value": " It's \"the\" 1st, 2nd, \"last\" ",
    "isPhrase": true
  },
  {
    "value": "12",
    "isPhrase": false
  },
  {
    "value": "value1",
    "isPhrase": false
  },
  {
    "value": "value2",
    "isPhrase": false
  }
]

```

```json
// output
// " It's \"the\" 1st, 2nd, ""last"" 1,"2,"3,", ",value1,value2


// without striping stray:
[
  {
    "value": " It's \"the\" 1st, 2nd, \"last\" 1,",
    "isPhrase": true
  },
  {
    "value": "2",
    "isPhrase": false
  },
  {
    "value": "3,",
    "isPhrase": true
  },
  {
    "value": "\"",
    "isPhrase": false
  },
  {
    "value": "value1",
    "isPhrase": false
  },
  {
    "value": "value2",
    "isPhrase": false
  }
]

// with striping stray:
[
  {
    "value": " It's \"the\" 1st, 2nd, \"last\" 1,",
    "isPhrase": true
  },
  {
    "value": "2",
    "isPhrase": false
  },
  {
    "value": "3,",
    "isPhrase": true
  },
  {
    "value": "value1",
    "isPhrase": false
  },
  {
    "value": "value2",
    "isPhrase": false
  }
]


```

### `Conversion by Percent-Endocing`

```sh
# Unreserved
# value: 
-._~ - . _ ~
# final:
-._~%20-%20.%20_%20~
# final+: 
-._~+-+.+_+~



# Reserved
# value:
: / # ? & = @ [] +
# intial: 
%3A %2F %23 %3F %26 %3D %40 %5B%5D %2B
# final:
%3A%20%2F%20%23%20%3F%20%26%20%3D%20%40%20%5B%5D%20%2B
# final+: 
%3A+%2F+%23+%3F+%26+%3D+%40+%5B%5D+%2B

# value:
! $ '' () * , ;
# initial:
%21 %24 %27%27 %28%29 %2A %2C %3B
# final: 
%21%20%24%20%27%27%20%28%29%20%2A%20%2C%20%3B
# final+: 
%21+%24+%27%27+%28%29+%2A+%2C+%3B



# Encode
# value:
% `` "" <> {}
# initial:
%25 %60%60 %22%22 %3C%3E %7B%7D
# final:
%25%20%60%60%20%22%22%20%3C%3E%20%7B%7D
# final+:
%25+%60%60+%22%22+%3C%3E+%7B%7D

# value:
| \ ^
# initial:
%7C %5C %5E
# final:
%7C%20%5C%20%5E
# final+:
%7C+%5C+%5E

```

### `Conversion by Value Types (Single Values)`

```sh
# normal value
# value:
value
exact value or phrase
-._~ - . _ ~
# it's the "best" value

# value (escaped):
value
exact value or phrase
-._~ - . _ ~
"it's the \"best\" value" # wrapped value

# initial:
value
exact value or phrase
-._~ - . _ ~
"it%27s the %5C%22best%5C%22 value"

# final:
value
exact%20value%20or%20phrase
-._~%20-%20.%20_%20~
%22it%27s%20the%20%5C%22best%5C%22%20value%22

# final+:
value
exact+value+or+phrase
-._~+-+.+_+~
%22it%27s+the+%5C%22best%5C%22+value%22

```

```sh
# wrapped value
# value:
"wrapped value or exact phrase"
"unreserved -._~"
"reserved : / # ? & = @ [square] +"
"reserved ! $ 'single' (parenthesis) * , ;"
"encode % `backtics` "double1" "double2" <angle> {curly}"
"encode | \ ^"

# value (escaped):
"wrapped value or exact phrase"
"unreserved -._~"
"reserved : / # ? & = @ [square] +"
"reserved ! $ 'single' (parenthesis) * , ;"
"encode % `backtics` \"double1\" ""double2"" <angle> {curly}"
"encode | \ ^"

# initial:
"wrapped value or exact phrase"
"unreserved -._~"
"reserved %3A %2F %23 %3F %26 %3D %40 %5Bsquare%5D %2B"
"reserved %21 %24 %27single%27 %28parenthesis%29 %2A %2C %3B"
"encode %25 %60backtics%60 %5C%22double1%5C%22 %22%22double2%22%22 %3Cangle%3E %7Bcurly%7D"
"encode %7C %5C %5E"

# final:
%22wrapped%20value%20or%20exact%20phrase%22 #
%22unreserved%20-._~%22 #
%22reserved%20%3A%20%2F%20%23%20%3F%20%26%20%3D%20%40%20%5Bsquare%5D%20%2B%22 #
%22reserved%20%21%20%24%20%27single%27%20%28parenthesis%29%20%2A%20%2C%20%3B%22 #
%22encode%20%25%20%60backtics%60%20%5C%22double1%5C%22%20%22%22double2%22%22%20%3Cangle%3E%20%7Bcurly%7D%22 #
%22encode%20%7C%20%5C%20%5E%22 #

# final+:
%22wrapped+value+or+exact+phrase%22 #
%22unreserved+-._~%22 #
%22reserved+%3A+%2F+%23+%3F+%26+%3D+%40+%5Bsquare%5D+%2B%22 #
%22reserved+%21+%24+%27single%27+%28parenthesis%29+%2A+%2C+%3B%22 #
%22encode+%25+%60backtics%60+%5C%22double1%5C%22+%22%22double2%22%22+%3Cangle%3E+%7Bcurly%7D%22 #
%22encode+%7C+%5C+%5E%22 #

```

### `Conversion by Value Types (Multilpe Values)`

```sh
# normal value
# value:
value1,value2
multipe value,value1,value2
# it's the "best," value,value1,value2

# value (escaped):
value1,value2
multipe value,value1,value2
"it's the \"best,\" value",value1,value2 # wrapped value

# initial:
value1,value2
multipe value,value1,value2
"it%27s the %5C%22best%2C%5C%22 value",value1,value2

# final:
value1,value2
multipe%20value,value1,value2
"it%27s%20the%20%5C%22best%5C%22%20value"%2Cvalue1%2Cvalue2

# final+:
value1,value2
multipe+value,value1,value2
%22it%27s+the+%5C%22best%5C%22+value%22"%2Cvalue1"%2Cvalue2

```

```sh
# wrapped value
# odd/unbalanced quotes

# value:
# " "escaped" "e"x"c"e"s"s" ",value1,value2
# " "escaped" ,e,",x,",c,",e,",s,",s, ",value1,value2

# value (escaped):
# " \"escaped\" "e"x"c"e"s"s" ",value1,value2
# " \"escaped\" ,e,",x,",c,",e,",s,",s, ",value1,value2

# initial:
" %5C%22escaped%5C%22 %22e%22x%22c%22e%22s%22s%22 ",value1,value2
" %5C%22escaped%5C%22 %2Ce%2C%22%2Cx%2C%22%2Cc%2C%22%2Ce%2C%22%2Cs%2C%22%2Cs%2C ",value1,value2

# final:
%22%20%5C%22escaped%5C%22%20%22e%22x%22c%22e%22s%22s%22%20%22%2Cvalue1%2Cvalue2
%23%20%22%20%5C%22escaped%5C%22%20%2Ce%2C%22%2Cx%2C%22%2Cc%2C%22%2Ce%2C%22%2Cs%2C%22%2Cs%2C%20%22%2Cvalue1%2Cvalue2

# final+:
%22+%5C%22escaped%5C%22+%22e%22x%22c%22e%22s%22s%22+%22%2Cvalue1%2Cvalue2
%23+%22+%5C%22escaped%5C%22+%2Ce%2C%22%2Cx%2C%22%2Cc%2C%22%2Ce%2C%22%2Cs%2C%22%2Cs%2C+%22%2Cvalue1%2Cvalue2

```
