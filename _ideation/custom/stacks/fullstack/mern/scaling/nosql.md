# NoSQL Scaling Taxonomy

## Architectural Models

- Horizontal Scaling (Sharding)
  - Distributing data across multiple independent servers or nodes to handle load.
- Vertical Scaling (Scaling Up)
  - Increasing a single server's capacity by upgrading its CPU, RAM, or storage.

## Data Distribution Strategies

- Range-Based Sharding
  - Routing data to specific nodes based on ordered ranges of a shard key.
- Hash-Based Sharding
  - Applying a cryptographic hash function to keys to evenly distribute data across nodes.
- Directory-Based Sharding
  - Using a centralized lookup service to track which node holds specific data subsets.

## Replication Topologies

- Master-Slave (Primary-Secondary) Replication
  - Directing all writes to a primary node which replicates data to read-only secondaries.
- Multi-Master (Peer-to-Peer) Replication
  - Allowing any node in the cluster to accept both read and write operations.

## Consistency & Coordination

- Tunable Consistency
  - Allowing clients to dynamically adjust read/write quorum levels per operation.
- Gossip Protocol
  - Utilizing decentralized, peer-to-peer communication for nodes to share cluster state.
- Consensus Algorithms (Paxos/Raft)
  - Ensuring strict coordination and agreement across nodes during leader election and writes.
