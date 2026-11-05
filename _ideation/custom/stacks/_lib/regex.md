# Regular Expressions (Regex)

**Regex** are sequences of characters that define a search pattern used to find, match, validate, or replace text

## Core Building Blocks

Regex patterns are built by combining plain text with special symbols called **metacharacters**.

### `Character Classes (What to Match)`

Character classes act as wildcards for specific types of characters.

| Token | Matches | Example Match |
| :--- | :--- | :--- |
| `.` | Any single character (except a newline) | `c.t` matches `cat`, `cut`, `c9t` |
| `\d` | Any digit (`0` through `9`) | `\d\d` matches `42`, `99` |
| `\w` | Any word character (letters, numbers, underscore) | `\w\w\w` matches `dog`, `a_1` |
| `\s` | Any whitespace (space, tab, newline) | `a\sb` matches `a b` |
| `[abc]` | Any single character inside the brackets | `[cb]at` matches `cat` or `bat` |
| `[^abc]` | Any single character **not** inside the brackets | `[^c]at` matches `bat` or `hat`, not `cat` |
| `[a-z]` | Any character within a specified range | `[0-5]` matches `0`, `1`, `2`, `3`, `4`, or `5` |

#### Note

- Capitalizing `\D`, `\W`, and `\S` inverts the match
  - which means `not a digit`, `not a word character`, and `not whitespace`

### `Quantifiers (How Many Times)`

Quantifiers follow a character or group to specify how many times it should repeat.

- **Zero or more (`*`).**
  - Matches 0 or more occurrences. For example, `go*gle` matches `ggle`, `gogle`, and `google`.
- **One or more (`+`).**
  - Matches 1 or more occurrences. For example, `\d+` matches `5`, `42`, or `1000`.
- **Optional (`?`).**
  - Matches 0 or 1 occurrence. For example, `colou?r` matches both `color` and `colour`.
- **Exact count (`{n}`).**
  - Matches an exact number of times. For example, `\d{4}` matches a four-digit year like `2026`.
- **Range (`{n,m}`).**
  - Matches between `n` and `m` times. For example, `\w{3,5}` matches words that are 3 to 5 characters long.

### `Anchors (Where to Match)`

Anchors do not match characters themselves. Instead, they lock the match to a specific position in the text.

- **Start of line (`^`).**
  - `^Hello` only matches `Hello` if it appears at the very beginning of a string or line.
- **End of line (`$`).**
  - `world$` only matches `world` if it appears at the very end.
- **Word boundary (`\b`).**
  - `\bcat\b` matches the standalone word `cat`, ignoring words like `caterpillar` or `scatter`.

### `Groups, Alternation, and Escaping`

- **Alternation (`|`).**
  - Acts like a logical `OR`. `cat|dog` matches either `cat` or `dog`.
- **Grouping (`()`).**
  - Combines tokens into a single unit. `(ha)+` matches `ha`, `haha`, and `hahaha`. Parentheses also capture matched text so you can extract it later.
- **Escaping (`\`).**
  - Lets you match special characters literally. Because `.` normally means "any character," you must write `\.` to match an actual period.
