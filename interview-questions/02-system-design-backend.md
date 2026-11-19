# System Design & Backend Engineering — Interview Questions & Notes

> Consolidated from `scratchpad/Interview-Prep/02_System_Design_Backend/` and technical Instagram carousels.

---

## 1. Backend System Design Roadmap (PDF, `@decodingparinda`, 8 pages)
Source: https://drive.google.com/file/d/1AIzIb1vVQDzguhWm5lWG1J45eq3bqKsl/view
128 topics in 10 categories, 66 marked ★ MUST, 10 designs to practise, 6-week plan.
"Done" = you can say what it is in one sentence, when you'd use it, and what it costs (trade-off).

### 01 Backend Architecture
★ Monolith vs Microservices · Modular Monolith · ★ API Gateway · Backend for Frontend (BFF) · ★ Service Discovery · Service Mesh · ★ Event-Driven Architecture · Layered · Clean/Hexagonal · DDD · Multi-Tenant · Serverless (Lambda)

### 02 Database Design & Management
★ SQL vs NoSQL · Data Modeling & Schema · ★ Normalization vs Denormalization · ★ Indexing (B-tree, Composite) · ★ Replication (Leader–Follower) · ★ Sharding & Partitioning · ★ ACID & Transactions · ★ Isolation Levels · ★ Optimistic vs Pessimistic Locking · ★ Connection Pooling · ★ N+1 Query Problem · B-tree vs LSM · Change Data Capture · DB Migrations

### 03 API Design & Communication
★ REST API Design · ★ HTTP Methods & Status Codes · ★ Pagination (Offset vs Cursor) · ★ Idempotency · ★ Rate Limiting · ★ API Versioning · ★ GraphQL · ★ gRPC · ★ WebSockets · SSE · Long Polling · ★ Webhooks · ★ Request Validation & Error Handling · OpenAPI docs

### 04 Caching
★ Strategies (Cache-Aside, Write-Through, Write-Back) · ★ Invalidation & TTL · ★ Eviction (LRU, LFU) · ★ Redis basics & data structures · Distributed caching · ★ CDN & Object Storage (S3) · Client/HTTP caching · Cache stampede · Hot keys · Cache consistency · Redis vs Memcached

### 05 Distributed Systems & Scalability
★ Horizontal vs Vertical · ★ Load Balancing · ★ Consistent Hashing · ★ CAP · ★ Strong vs Eventual Consistency · ★ Distributed Locking · ★ Saga · ★ 2PC · Leader Election (Raft) · Quorum (R+W>N) · ★ Unique ID (Snowflake) · Fault Tolerance & Failover

### 06 Message Queues & Event-Driven
★ Queues & Kafka basics · ★ Kafka vs RabbitMQ vs SQS · ★ Pub/Sub · ★ Consumer Groups & Partitions · ★ Delivery Guarantees & Idempotent Consumers · Message Ordering · ★ DLQ · ★ Fan-out (Push vs Pull) · Transactional Outbox · Event Sourcing · ★ CQRS · Stream Processing · Backpressure

### 07 Authentication & Security
★ AuthN vs AuthZ · ★ Session vs JWT · ★ OAuth 2.0 & OIDC · Refresh Tokens · ★ RBAC · API Keys · ★ Password Hashing (bcrypt, Argon2) · ★ HTTPS & TLS · Encryption at Rest · ★ SQL Injection · ★ XSS & CSRF · Secrets Management

### 08 Performance & Reliability
★ Timeouts, Retries & Circuit Breaker · Bulkhead · Graceful Degradation · ★ Async Processing & Background Jobs · ★ Query Optimization · ★ Thread Pools & Non-Blocking I/O · Load Shedding · Health Checks · Graceful Shutdown · Latency Percentiles (p50/p99) · Load Testing · Disaster Recovery (RPO/RTO)

### 09 DevOps, Deployment & Observability
★ Logging, Metrics & Tracing · SLOs/SLAs & Alerting · ★ Docker · Kubernetes basics · Autoscaling · ★ CI/CD · ★ Blue-Green · ★ Canary · Feature Flags · IaC · Multi-Region

### 10 Real-World Designs
★ Interview Framework · ★ Back-of-the-envelope estimation.
Top 10 to practise: URL Shortener · Rate Limiter (IRCTC Tatkal) · WhatsApp/Chat · Instagram Feed · Notification System · Ticket Booking (BookMyShow/IRCTC) · Uber/Ride Matching · YouTube/Hotstar streaming · Payment System (UPI) · Google Drive/File Storage.
Also: Flash Sale · Top-K/Trending · Search Autocomplete · Web Crawler · Distributed Job Scheduler.

### 6-Week Plan (weekdays 2 MUST topics/day ~1 h; weekends 1–2 designs, 45 min each, out loud)
| Wk | Learn | Practise | Done when |
|---|---|---|---|
| 1 | Framework, estimation, Backend Architecture, API Design | URL shortener | You can run the round out loud in 40 min |
| 2 | Database Design | URL shortener again; Google Drive | You can say how you'd scale a DB, in order |
| 3 | Caching, Distributed Systems | Instagram feed; YouTube | Every cache has a TTL and a stale-data answer |
| 4 | Message Queues, Performance & Reliability | Notifications; WhatsApp | A duplicate message does no harm |
| 5 | Auth & Security, DevOps | Ticket booking; rate limiter; payments | The last seat is never sold twice |
| 6 | Revise ★ list + company-specific topics | Uber + one more as timed mocks | Two mocks finished in time |

How to practise a design: 45-min timer, paper/Excalidraw: requirements → core entities → API → high-level design → deep dives. Compare with one written solution; study the deep dive you couldn't defend the next day.

Free sources: Hello Interview "System Design in a Hurry"; Alex Xu Vol 1 & 2; YouTube: Sriniously (backend first principles), Gaurav Sen (system design), Piyush Garg (system design, Hindi), Arpit Bhayani (System Design Masterclass prerequisites), Abhishek Veeramalla (DevOps Zero to Hero).
