# RDBMS Scaling

## Vertical Scaling (Scale-Up)

- Hardware Upgrades
- Storage Optimization
  - Structuring disks with RAID configurations or faster filesystems to eliminate I/O bottlenecks.
- Instance Tuning
  - Adjusting database configuration variables (e.g., buffer pool sizes, connection limits) to utilize maximum hardware.

## Horizontal Scaling (Scale-Out)

- Read Replicas
- Database Sharding
- Multi-Master Replication

## Partitioning & Data Distribution

- Horizontal Partitioning
  - Splitting a single table's rows across multiple tables within the same database instance.
- Vertical Partitioning
  - Splitting a table's columns into separate tables to optimize data loading and memory usage.
- Functional Partitioning
  - Separating entire databases or tables based on business logic or bounded contexts (e.g., Auth vs. Billing).

## Caching & Offloading

- Application Caching
  - Storing frequent query results in-memory (e.g., Redis, Memcached) to completely bypass the RDBMS.
- Query Caching
  - Utilizing the database engine's built-in memory layer to instantly serve identical incoming queries.
- Materialized Views
  - Storing the pre-computed results of heavy, complex queries physically on disk for rapid access.

## Database Architecture & Query Optimization

- Connection Pooling
- Indexing Strategies
  - Creating B-Tree, Hash, or Composite indexes to drastically speed up search and retrieval operations.
- Read/Write Splitting
  - Routing write traffic to the primary node and read queries to replica nodes via middleware.
- CQRS (Command Query Responsibility Segregation)
