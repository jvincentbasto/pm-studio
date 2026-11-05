# Vector Database Scaling

## Data Sharding & Partitioning

- ID-Based Sharding
  - Distributes vectors across nodes based on a unique identifier or deterministic hash.
- Vector Clustering / Vector-Space Partitioning
  - Clusters geometrically close vectors (e.g., via K-Means) onto the same node to optimize local similarity search.
- Random Projection Partitioning
  - Uses locality-sensitive hashing or random planes to evenly distribute high-dimensional spaces across partitions.

## Index Scaling & Compression

- Quantization (IVF-PQ / SQ)
  - Compresses floating-point vectors into compact byte codes to dramatically reduce RAM footprint per node.
- Graph Pruning (HNSW Optimization)
  - Limits maximum node degrees and link counts in proximity graphs to keep memory consumption scalable.
- Disk-Backed Indexing (e.g., DiskANN)
  - Stores the raw vectors and primary graph layout on NVMe SSDs while keeping only a cached index layout in RAM.

## Compute & Query Replication

- Read Replicas
  - Replicates indexed vector data across multiple nodes to horizontally scale query throughput (QPS).
- Leader-Follower Consolidation
  - Dedicates specific nodes to processing vector insertions and index building, streaming read-only views to search nodes.
- Distributed Aggregation (Scatter-Gather)
  - Broadcasts a single query vector to all shards simultaneously and merges top-K results at a coordinator level.

## Storage & Memory Tiering

- In-Memory Caching
  - Pinpoints frequently accessed high-dimensional clusters or top-level index nodes in RAM for ultra-low latency.
- Warm SSD Tiering
  - Moves less frequently queried vector payloads and metadata to fast persistent storage tiers.
- Cold Object Storage Offloading
  - Offloads historical vector segments and base backups to object storage (like AWS S3) for cost efficiency.

## Dynamic Cluster Management

- Autoscaling Coordinators
  - Automatically provisions or tears down stateless query routing layers based on active traffic spikes.
- Live Shard Rebalancing
  - Migrates clusters and vector segments between active nodes with zero downtime during cluster expansion.
- Consensus Protocols (Raft / Paxos)
  - Manages cluster topology metadata, node health, and consistent partition mapping across distributed environments.
