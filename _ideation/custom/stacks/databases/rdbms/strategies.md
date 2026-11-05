# RDMBS Strategies

Choosing a primary key strategy impacts database write performance, storage footprint, security, and distributed scalability.

## Core Key Types Comparison

| Attribute | Sequential `BIGINT` | Random `UUIDv4` | Time-Ordered `UUIDv7` | 64-Bit Snowflake ID |
| :--- | :--- | :--- | :--- | :--- |
| **Storage Size** | **8 bytes** | **16 bytes** (binary) | **16 bytes** (binary) | **8 bytes** |
| **Insert Speed** | **Fastest** | **Slowest** | **Fast** | **Fastest** |
| **Index Fragmentation** | None | High (random page splits) | Low (sequential appends) | None |
| **Distributed Generation** | Hard (central bottleneck) | Easy (stateless) | Easy (stateless) | Moderate (worker IDs) |
| **Security / Privacy** | Low (enumerable) | High (unpredictable) | Moderate (leaks timestamp) | Moderate (leaks timestamp) |

## Architectural Approaches

### `Single-Column Strategies`

#### Standard Auto-Incrementing (`INT` / `BIGINT`)

- **How it works:**
  - The database automatically generates `1, 2, 3...` sequentially.
- **Pros:**
  - Fastest possible B-tree inserts, zero index fragmentation, and minimal RAM/disk footprint (4–8 bytes).
- **Cons:**
  - Requires central database coordination (hard to shard), leaks total record counts, and allows URL scraping/enumeration (`/users/101`, `/users/102`).
- **Best for:**
  - Internal analytics tables, join tables, or small-to-medium monolith apps where IDs are never exposed publicly.

#### Pure `UUIDv4` (Random)

- **How it works:**
  - 122 bits of pure randomness generated anywhere.
- **Pros:**
  - Completely unpredictable (safest against enumeration) and requires zero coordination between distributed servers.
- **Cons:**
  - Slowest write performance at scale. Random values scatter across the B-tree index, causing constant disk page splits, index bloat, and poor RAM cache locality.
- **Best for:**
  - Small tables where write throughput is low, or external tokens/API keys rather than primary keys.

#### Pure `UUIDv7` (Time-Ordered)

- **How it works:**
  - Combines a 48-bit Unix millisecond timestamp with random bits.
- **Pros:**
  - Almost as fast as `BIGINT` because new records append sequentially to the end of the B-tree. Supports stateless generation across microservices and includes built-in chronological sorting.
- **Cons:**
  - Exposes the exact creation timestamp of the record. Takes 16 bytes instead of 8 bytes.
- **Best for:**
  - Modern distributed applications, SaaS platforms, and general entities where creation time is not sensitive.

### `Hybrid Approaches (Dual / Multi-Key)`

#### Hybrid: `BIGINT` + `UUIDv4` (Classic Enterprise Pattern)

- **How it works:**
  - `BIGINT` is the internal `PRIMARY KEY` for joins and foreign keys; `UUIDv4` is a secondary unique indexed column used exclusively in public URLs and APIs.
- **Pros:**
  - Keeps internal joins and clustered indexes fast and compact (8 bytes) while exposing completely opaque, non-leaking IDs to the outside world.
- **Cons:**
  - Requires maintaining two indexes per table and mapping public UUIDs to internal integer IDs on API requests.
- **Best for:**
  - Single-database monoliths handling sensitive user or financial data.

#### Hybrid: `BIGINT` + `UUIDv7`

- **How it works:**
  - `BIGINT` is the internal `PRIMARY KEY`; `UUIDv7` is exposed publicly.
- **Pros:**
  - Same internal join efficiency as the `UUIDv4` hybrid, but the secondary public index also benefits from sequential inserts (less index fragmentation on the public column).
- **Cons:**
  - Still requires central coordination for the internal `BIGINT` and exposes creation timestamps publicly.
- **Best for:**
  - High-write monoliths where public resources are non-sensitive (e.g., e-commerce catalogs, public feeds).

#### Hybrid: All-In-One Tiered Architecture (`BIGINT` + `UUIDv7` + `UUIDv4`) - `Default`

- **How it works:**
  - Uses each identifier strictly for its specific strength across the system:
- **`BIGINT` (Internal):**
  - Used strictly for internal database joins, foreign keys, and fast analytical lookups.
- **`UUIDv7` (Public / Non-Sensitive):**
  - Exposed in APIs and URLs for harmless resources where creation order is fine or helpful (e.g., blog posts, public products, comments, forum threads).
- **`UUIDv4` (Public / Sensitive):**
  - Exposed in APIs and URLs for private or sensitive entities where leaking creation time or volume is unacceptable (e.g., user accounts, payment transactions, private invites, password reset tokens).
- **Pros:**
  - Maximum security and performance optimization tailored to each entity's exact risk profile.
- **Cons:**
  - Highest schema complexity; developers must enforce strict rules on which ID leaves the backend.
- **Best for:**
  - Large-scale platforms with strict compliance/privacy needs alongside high-volume public content.

### `Other Notable Options at Scale`

- **Snowflake IDs (64-Bit Custom Integers):**
  - Used by X (Twitter) and Discord. Packs a timestamp, worker machine ID, and sequence number into an 8-byte `BIGINT`.
  - Gives you distributed generation + sequential inserts + 8-byte storage, though it requires managing worker IDs.
- **ULID (Universally Unique Lexicographically Sortable - entifier):**
  - Very similar to `UUIDv7` (48-bit timestamp + 80-bit randomness), typically encoded as a clean 26-character Base32 string (e.g., `01ARZ3NDEKTSV4RRFFQ69G5FAV`).
  - Great for URLs, though `UUIDv7` has largely overtaken it due to official RFC standardization and native database support.
- **NanoID / Hashids / Sqids:**
  - Short, URL-friendly strings. **Sqids** (formerly Hashids) encodes sequential integers into short random-looking strings (e.g., `123` -> `Uk9`) on the fly without storing an extra column.
  - **Note: Sqids is obfuscation, not cryptographic security.**
- **Database-Native Sequential UUIDs:**
  - Functions like SQL Server's `NEWSEQUENTIALID()` or MySQL's `UUID_TO_BIN(UUID(), 1)` swap timestamp bytes to the front of older UUID versions to mimic `UUIDv7` behavior on legacy databases.

## Golden Rules for Implementation

- **Always Use Native Types:**
  - Store UUIDs in native 16-byte binary/UUID formats (`UUID` in Postgres, `BINARY(16)` in MySQL) rather than 36-character `VARCHAR` strings to avoid cutting performance and inflating index sizes.
- **Don't Worry About `BIGINT` Limits:**
  - A signed 64-bit `BIGINT` holds up to **9.22 quintillion** rows. You will hit distributed coordination bottlenecks long before you ever run out of numbers.
