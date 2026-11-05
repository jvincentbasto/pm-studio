# Server scaling

## Architectural Scaling Strategies

- Horizontal Scaling (Scaling Out)
  - Adding more server instances to distribute the load across a network.
- Vertical Scaling (Scaling Up)
  - Increasing the resources (CPU, RAM, Storage) of a single existing server.
- Microservices Architecture
  - Breaking a monolithic application into smaller, independently scalable services.
- Serverless Computing
  - Offloading infrastructure management to a cloud provider that scales automatically per request.

## Traffic Distribution & Load Balancing

- Layer 4 Load Balancing
  - Routing traffic at the transport layer based on IP routing and TCP/UDP ports.
- Layer 7 Load Balancing
  - Routing traffic at the application layer based on HTTP headers, cookies, or URL paths.
- DNS Load Balancing
  - Distributing traffic by returning different server IP addresses during domain name resolution.
- Content Delivery Networks (CDN)

## Database Scaling & Optimization

- Database Sharding
- Read Replicas (Master-Slave Replication)
- Connection Pooling
- NoSQL Migration

## Caching Layers

- Application Caching
  - Storing frequently accessed data or computation results in server memory (e.g., using In-Memory caches).
- Distributed Caching
  - Utilizing an external, shared cache cluster (e.g., Redis, Memcached) accessible by all server instances.
- Database Query Caching
  - Storing the results of expensive database queries to avoid repetitive disk I/O.
- HTTP Caching
  - Using web proxies or browser caches to store entire HTTP responses.

## Asynchronous Processing & Concurrency

- Message Queues
  - Offloading heavy tasks to background workers asynchronously using tools like RabbitMQ or Kafka.
- Event-Driven Architecture
  - Triggering and consuming decoupled service behaviors via asynchronous state-change events.
- Connection Handling Models
  - Utilizing non-blocking asynchronous I/O frameworks (e.g., Node.js, Go goroutines) to handle massive concurrent connections.

## Resource Management & Automation

- Autoscaling Policies
  - Dynamically adjusting the number of active server instances based on real-time metrics like CPU utilization.
- Containerization & Orchestration
- Rate Limiting & Throttling
