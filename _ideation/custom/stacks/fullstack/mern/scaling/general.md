# Database Scaling

## Horizontal Scaling (Sharding / Scale-Out)

- Horizontal Partitioning
- Database Sharding
- Read Replicas

## Vertical Scaling (Scale-Up)

- Hardware Upgrades
- Connection Pooling
- Query Optimization

## Architectural Approaches

- Distributed Databases
  - Systems designed natively to spread data processing and storage across multiple nodes seamlessly.
- Caching Layer
- Multi-Master Replication
  - Allowing multiple database instances to accept read and write operations simultaneously while syncing changes.

## Data Consistency & Strategies

- ACID Transactions
  - Prioritizing absolute data reliability and consistency, typical in traditional SQL scaling.
- BASE Consistency
  - Favoring high availability and eventual consistency, commonly used in distributed NoSQL networks.
- CQRS (Command Query Responsibility Segregation)
  - Separating the data models used for writing data from the models used for reading data.
