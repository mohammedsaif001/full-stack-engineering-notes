# System Design & Backend Engineering — Easy-to-Hard Interview Study Guide

A consolidated, deduplicated study guide covering Backend Engineering, Databases, APIs, Caching, Messaging, Security, Reliability, Low-Level Design (LLD), and High-Level Design (HLD).

---

## Table of Contents

- [🟢 Level 1: Easy — Fundamentals](#-level-1-easy--fundamentals)
  - [Backend & Web Fundamentals (1–12)](#backend--web-fundamentals-112)
  - [Database Fundamentals (13–21)](#database-fundamentals-1321)
  - [Caching, Scaling & Reliability Basics (22–28)](#caching-scaling--reliability-basics-2228)
  - [Security, Auth & DevOps Basics (29–35)](#security-auth--devops-basics-2935)
- [🟡 Level 2: Medium — Applied & Trade-offs](#-level-2-medium--applied--trade-offs)
  - [Databases, Indexing & Concurrency (36–46)](#databases-indexing--concurrency-3646)
  - [APIs, Protocols & Rate Limiting (47–55)](#apis-protocols--rate-limiting-4755)
  - [Caching, CDN & Storage (56–62)](#caching-cdn--storage-5662)
  - [Messaging, Microservices & Reliability (63–72)](#messaging-microservices--reliability-6372)
  - [Auth, Security & Observability (73–78)](#auth-security--observability-7378)
  - [Low-Level Design (LLD) — Core Problems (79–84)](#low-level-design-lld--core-problems-7984)
- [🔴 Level 3: Hard — System Design, Scale & Production](#-level-3-hard--system-design-scale--production)
  - [Distributed Systems & Consistency Traps (85–93)](#distributed-systems--consistency-traps-8593)
  - [Production Debugging & Senior LLD (94–100)](#production-debugging--senior-lld-94100)
  - [High-Level System Design (HLD) Case Studies (101–116)](#high-level-system-design-hld-case-studies-101116)
- [📅 6-Week Practice Plan](#-6-week-practice-plan)

---

## 🟢 Level 1: Easy — Fundamentals

### Backend & Web Fundamentals (1–12)

### 1. What happens when you enter a URL in a browser?
- **Simple explanation:** The browser resolves the domain name to an IP address via DNS, opens a TCP (and TLS for HTTPS) connection to the server, sends an HTTP request, and renders the returned response.
- **Key details / Trade-offs:**
  - **DNS resolution:** Browser cache -> OS cache -> Recursive resolver -> Root -> TLD (`.com`) -> Authoritative DNS server.
  - **Transport & Security:** TCP 3-way handshake (`SYN`, `SYN-ACK`, `ACK`), followed by a TLS handshake on port `443` for HTTPS.
  - **Application flow:** HTTP request hits Load Balancer / Reverse Proxy -> App Server -> Cache / DB -> HTTP response -> Browser parses HTML and fetches CSS/JS/images.
- **Interview tip:** Mention DNS TTL caching and TLS termination at the load balancer to show practical production awareness.

### 2. TCP vs. UDP: How do they differ and when do you use each?
- **Simple explanation:** TCP is a connection-oriented protocol that guarantees reliable, ordered delivery, whereas UDP is connectionless, faster, and makes no delivery guarantees.
- **Key details / Trade-offs:**
  - **TCP:** 3-way handshake, ACKs, retransmissions, flow/congestion control, 20-byte header. Used for HTTP/HTTPS, databases, and file transfers.
  - **UDP:** No handshake, no ordering or retransmission overhead, 8-byte header. Used for DNS, VoIP, video streaming, online gaming, and QUIC (HTTP/3).
- **Interview tip:** Highlight that TCP's reliability causes head-of-line blocking under packet loss, which is why real-time media and HTTP/3 prefer UDP/QUIC.

### 3. HTTP vs. HTTPS and how the TLS handshake works
- **Simple explanation:** HTTPS is HTTP layered over TLS encryption, which protects data in transit with confidentiality, integrity, and server authentication.
- **Key details / Trade-offs:**
  - **Ports:** HTTP uses port `80` (plaintext); HTTPS uses port `443` (encrypted).
  - **TLS Handshake:** Client Hello (supported ciphers) -> Server Hello (chosen cipher + digital certificate) -> Client verifies cert against CA -> Asymmetric key exchange -> Symmetric session key used for fast bulk encryption.
- **Interview tip:** Clarify that TLS uses asymmetric encryption *only* during the handshake to agree on a symmetric key, because symmetric encryption is orders of magnitude faster.

### 4. Standard HTTP Methods and Idempotency
- **Simple explanation:** HTTP methods define the action on a resource, and an operation is idempotent if repeating it multiple times produces the same state as executing it once.
- **Key details / Trade-offs:**
  - `GET`: Fetch resource (Safe: Yes, Idempotent: Yes).
  - `POST`: Create resource / trigger action (Safe: No, Idempotent: No unless using an idempotency key).
  - `PUT`: Replace entire resource (Safe: No, Idempotent: Yes).
  - `PATCH`: Partially update resource (Safe: No, Idempotent: Not necessarily, e.g., incrementing a counter).
  - `DELETE`: Remove resource (Safe: No, Idempotent: Yes).
- **Interview tip:** Interviewers love asking why `PUT` is idempotent while `POST` is not—explain that `PUT` sets an absolute state whereas `POST` creates a new resource each time.

### 5. Essential HTTP Status Codes (2xx, 3xx, 4xx, 5xx)
- **Simple explanation:** HTTP status codes tell the client whether a request succeeded, redirected, failed due to client input, or failed due to a server error.
- **Key details / Trade-offs:**
  - **2xx (Success):** `200 OK`, `201 Created`, `204 No Content`.
  - **3xx (Redirect):** `301 Moved Permanently` (cached by browsers), `302 Found` (temporary), `304 Not Modified` (use cached copy).
  - **4xx (Client Error):** `400 Bad Request`, `401 Unauthorized` (unauthenticated), `403 Forbidden` (authenticated but lacks permission), `404 Not Found`, `429 Too Many Requests`.
  - **5xx (Server Error):** `500 Internal Server Error`, `502 Bad Gateway`, `503 Service Unavailable`, `504 Gateway Timeout`.
- **Interview tip:** Never confuse `401` (missing/invalid identity) with `403` (valid identity, insufficient permissions), or `301` vs. `302` in URL shortener designs.

### 6. REST API Principles & Resource Design
- **Simple explanation:** REST is an architectural style that models everything as resources identified by URLs and manipulated via standard, stateless HTTP methods.
- **Key details / Trade-offs:**
  - **6 Constraints:** Client-Server, Stateless, Cacheable, Uniform Interface, Layered System, Code on Demand (optional).
  - **Best practices:** Use plural nouns (`/users/{id}/orders`), not verbs (`/getUserOrders`); use query params for filtering/sorting/pagination (`?status=active&page=2`).
- **Interview tip:** Emphasize statelessness—each request must carry all auth and context needed so any backend instance can serve it.

### 7. Stateless vs. Stateful Services
- **Simple explanation:** Stateless services store no client session data between requests, whereas stateful services retain client state in local memory.
- **Key details / Trade-offs:**
  - **Stateless:** Any server can handle any request; effortless horizontal scaling and rolling deploys. State lives in external stores (DB, Redis) or signed tokens.
  - **Stateful:** Required for persistent WebSocket connections or in-memory game servers; harder to scale and requires sticky sessions or state migration on failure.
- **Interview tip:** Always keep your application tier stateless unless you specifically need persistent connections like WebSockets.

### 8. Synchronous vs. Asynchronous Communication
- **Simple explanation:** Synchronous calls block the caller until a response returns, while asynchronous communication lets the caller continue without waiting for immediate completion.
- **Key details / Trade-offs:**
  - **Synchronous (REST, gRPC):** Simple, immediate feedback, tight temporal coupling; cascading latency if downstream slows down.
  - **Asynchronous (Message Queues, Events):** Loose coupling, absorbs traffic spikes, improves user-perceived latency; introduces eventual consistency and harder debugging.
- **Interview tip:** Use synchronous calls for operations the user needs *now* (login, checkout validation) and async queues for side effects (emails, analytics, video encoding).

### 9. Concurrency vs. Parallelism (and Threads vs. Processes)
- **Simple explanation:** Concurrency is managing multiple tasks over overlapping time periods, whereas parallelism is executing multiple tasks simultaneously on multiple CPU cores.
- **Key details / Trade-offs:**
  - **Concurrency:** Works even on a single core via context switching or an event loop (great for I/O-bound work).
  - **Parallelism:** Requires multiple cores/CPUs (great for CPU-bound work).
  - **Process vs. Thread:** Processes have isolated memory spaces and heavier creation/IPC; threads share memory within a process, making communication fast but requiring synchronization (mutexes/locks).
- **Interview tip:** Explain that `async/await` gives you concurrency for I/O, *not* parallelism for CPU-heavy math.

### 10. How the Event Loop & Non-Blocking I/O Work (Node.js / Async Runtimes)
- **Simple explanation:** An event loop handles thousands of concurrent I/O connections on a single thread by offloading slow I/O to the OS/thread pool and executing callbacks when results are ready.
- **Key details / Trade-offs:**
  - **Flow:** Call Stack runs sync code -> I/O offloaded to OS/`libuv` thread pool (default 4 threads) -> Microtask Queue (`process.nextTick`, Promises) drains before the next Event Loop phase -> Macrotask phases (Timers, Poll, Check/`setImmediate`).
  - **Gotcha:** CPU-heavy loops block the single event loop thread, freezing all concurrent requests.
- **Interview tip:** Always mention that a single-threaded event loop excels at I/O-bound APIs but must offload CPU-intensive work to worker threads or separate services.

### 11. Layered Architecture: Middleware, Controllers, Services, Repositories
- **Simple explanation:** Separating an application into Middleware, Controllers, Services, and Repositories keeps HTTP concerns, business rules, and database queries cleanly decoupled.
- **Key details / Trade-offs:**
  - **Middleware:** Cross-cutting concerns (auth, logging, CORS, validation, rate limiting).
  - **Controller:** Parses HTTP request, calls Service, formats HTTP response.
  - **Service:** Pure business logic, independent of HTTP or DB frameworks.
  - **Repository:** Abstracts data access (SQL/NoSQL queries) behind a clean interface.
- **Interview tip:** Point out that isolating business logic in the Service layer makes unit testing fast without spinning up a web server or database.

### 12. Monolith vs. Modular Monolith vs. Microservices
- **Simple explanation:** A monolith deploys all features in one unit, whereas microservices split the system into independently deployed, domain-focused services communicating over a network.
- **Key details / Trade-offs:**
  - **Monolith:** Fast initial development, in-process calls, simple ACID transactions, single deployment; harder to scale independently as teams grow.
  - **Modular Monolith:** Single deployment with strict internal module boundaries—best starting point for most teams.
  - **Microservices:** Independent scaling, fault isolation, tech flexibility; high operational overhead (network latency, distributed tracing, eventual consistency).
- **Interview tip:** Never recommend microservices by default for a small team or MVP—state clearly that you start with a modular monolith and extract services only when scaling or team boundaries demand it.

---

### Database Fundamentals (13–21)

### 13. SQL vs. NoSQL: How to Choose
- **Simple explanation:** SQL databases store structured data in relational tables with strong ACID guarantees, while NoSQL databases trade strict schemas and joins for horizontal scalability and flexible data models.
- **Key details / Trade-offs:**
  - **SQL (PostgreSQL, MySQL):** Fixed schema, complex `JOIN`s, strong ACID transactions. Best for banking, orders, inventory.
  - **NoSQL Types:**
    - *Key-Value* (Redis, DynamoDB): Caching, sessions, high-throughput lookups.
    - *Document* (MongoDB): Semi-structured JSON, catalogs, profiles (embed for 1:few, reference for 1:many).
    - *Wide-Column* (Cassandra): Massive write throughput, time-series, chat history.
    - *Graph* (Neo4j): Social networks, fraud rings, recommendations.
- **Interview tip:** Frame your choice around access patterns, consistency requirements, and write/read scale—not hype.

### 14. Normalization vs. Denormalization
- **Simple explanation:** Normalization splits data into related tables to eliminate redundancy and anomalies, while denormalization intentionally duplicates data to speed up reads.
- **Key details / Trade-offs:**
  - **Normalization (`1NF` -> `3NF` -> `BCNF`):** Eliminates repeating groups, partial dependencies, and transitive dependencies. Great for write integrity; requires `JOIN`s on reads.
  - **Denormalization:** Pre-joins or embeds fields (e.g., storing `user_name` on `Orders`). Faster reads and fewer joins; costs extra storage and risks update anomalies.
- **Interview tip:** Explain that OLTP systems usually start normalized (`3NF`) and selectively denormalize hot read paths or reporting views only after measuring bottlenecks.

### 15. Primary Keys, Foreign Keys & Constraints
- **Simple explanation:** A Primary Key uniquely identifies each row in a table, while a Foreign Key links a row to another table's Primary Key to enforce referential integrity.
- **Key details / Trade-offs:**
  - **Primary Key:** `NOT NULL` + `UNIQUE`; often backed by a clustered index.
  - **Foreign Key:** Prevents orphan records using `ON DELETE CASCADE / SET NULL / RESTRICT`.
  - **Other Constraints:** `UNIQUE`, `NOT NULL`, `CHECK`, `DEFAULT`.
- **Interview tip:** Note that at extreme scale (sharded DBs), teams often drop database-enforced foreign keys across shards and enforce integrity in the application layer.

### 16. ACID Properties of Transactions
- **Simple explanation:** ACID guarantees that database transactions are reliable even under concurrent access and system crashes.
- **Key details / Trade-offs:**
  - **Atomicity:** All operations succeed or all roll back (no partial fund transfers).
  - **Consistency:** Every transaction moves the DB from one valid state (constraints/invariants intact) to another.
  - **Isolation:** Concurrent transactions do not corrupt each other's intermediate state.
  - **Durability:** Once committed, changes survive power loss via write-ahead logs (WAL).
- **Interview tip:** Contrast ACID with BASE (Basically Available, Soft state, Eventual consistency) used in distributed NoSQL stores.

### 17. Database Indexing Basics
- **Simple explanation:** An index is a sorted auxiliary data structure (like a book's index) that lets the database locate rows in `O(log n)` without scanning the entire table.
- **Key details / Trade-offs:**
  - **Pros:** Dramatically speeds up `WHERE`, `JOIN`, `ORDER BY`, and `GROUP BY` queries.
  - **Cons:** Consumes extra disk/RAM and slows down `INSERT`, `UPDATE`, and `DELETE` because every index must be updated.
- **Interview tip:** Always state the read-vs-write trade-off—never blindly add indexes to every column.

### 18. SQL Joins & `DELETE` vs. `TRUNCATE` vs. `DROP`
- **Simple explanation:** Joins combine rows from multiple tables on a related column, while `DELETE`, `TRUNCATE`, and `DROP` remove rows or entire table structures with different logging and rollback behavior.
- **Key details / Trade-offs:**
  - **Joins:** `INNER JOIN` (matching rows in both), `LEFT JOIN` (all left rows + matching right, `NULL` if none), `FULL JOIN` (all from both), `CROSS JOIN` (Cartesian product).
  - **`DELETE` (DML):** Removes filtered rows (`WHERE`), logged row-by-row, can be rolled back, slower.
  - **`TRUNCATE` (DDL):** Removes all rows at once, minimal logging, resets auto-increment, usually not rollback-safe.
  - **`DROP` (DDL):** Deletes all data *and* the table schema/indexes completely.
- **Interview tip:** Mention that `TRUNCATE` acquires a table-level metadata lock and bypasses row-level `DELETE` triggers.

### 19. Vertical vs. Horizontal Scaling
- **Simple explanation:** Vertical scaling (Scale Up) adds more CPU/RAM/SSD to one machine, while horizontal scaling (Scale Out) adds more machines behind a load balancer.
- **Key details / Trade-offs:**
  - **Vertical:** Simple, no distributed complexity, single-node ACID; hits hardware ceiling, expensive at the top end, often requires downtime.
  - **Horizontal:** Virtually unlimited scale, fault tolerant, cost-effective commodity nodes; requires stateless services, load balancing, and data partitioning.
- **Interview tip:** Databases usually scale vertically first (plus read replicas) before you pay the complexity tax of horizontal sharding.

### 20. Latency vs. Throughput (and P99 Tail Latency)
- **Simple explanation:** Latency is how long one request takes end-to-end, whereas throughput is how many requests the system processes per second.
- **Key details / Trade-offs:**
  - **Percentiles (`p50`, `p95`, `p99`):** Averages hide pain; `p99` is the latency experienced by the slowest 1% of requests (often your heaviest/paying users).
  - **Trade-off:** Batching increases throughput (more items per second) at the cost of slightly higher per-item latency.
- **Interview tip:** Always quote `p95`/`p99` instead of average latency when defining NFRs and SLOs.

### 21. Availability, Reliability & Single Point of Failure (SPOF)
- **Simple explanation:** Availability measures uptime percentage (`Uptime / Total Time`), reliability measures correctness over time (`MTBF`), and a SPOF is any single component whose failure brings down the entire system.
- **Key details / Trade-offs:**
  - **Nines:** `99.9%` = ~8.76 hours downtime/year; `99.99%` = ~52.6 minutes/year.
  - **Removing SPOFs:** Redundant load balancers, stateless app servers across multiple AZs, database replication with automatic failover, and multi-region DNS.
- **Interview tip:** Remind the interviewer that `99.99%` availability costs exponentially more than `99.9%`—align availability targets with business impact.

---

### Caching, Scaling & Reliability Basics (22–28)

### 22. How Caching Works (Cache Hit, Miss & Hit Ratio)
- **Simple explanation:** Caching stores frequently accessed data in fast RAM (like Redis) so future requests avoid slow disk/database queries.
- **Key details / Trade-offs:**
  - **Cache Hit:** Data found in cache -> fast microsecond/millisecond response, zero DB load.
  - **Cache Miss:** Data absent -> read from DB, populate cache, return response.
  - **Hit Ratio:** `Hits / (Hits + Misses)`. High hit ratios (>90%) dramatically cut DB load.
  - **Best candidates:** Read-heavy, rarely changing data (profiles, product catalogs, config).
- **Interview tip:** Every cache you draw in a system design diagram must have an explicit **TTL** and an **invalidation/stale-data** strategy.

### 23. What is a CDN and How Does It Reduce Latency?
- **Simple explanation:** A Content Delivery Network (CDN) is a globally distributed network of edge servers that caches static and media assets physically close to end users.
- **Key details / Trade-offs:**
  - **Flow:** User requests image/JS -> DNS/Anycast routes to nearest edge PoP -> Cache hit serves immediately; cache miss fetches from Origin, caches with `Cache-Control` TTL, and serves.
  - **Benefits:** Cuts round-trip network latency, absorbs massive traffic spikes, and protects origin servers.
- **Interview tip:** Mention versioned asset URLs (e.g., `app.v2.js` or content hashes) as the cleanest way to avoid painful CDN cache purges.

### 24. Load Balancing Basics & Algorithms
- **Simple explanation:** A load balancer sits in front of backend servers and distributes incoming requests across healthy instances to prevent overload and ensure high availability.
- **Key details / Trade-offs:**
  - **Algorithms:**
    - *Round Robin / Weighted Round Robin:* Evenly cycles through servers (good for uniform stateless requests).
    - *Least Connections:* Routes to the server with fewest active connections (best for varying request durations or WebSockets).
    - *IP Hash:* Maps client IP to a fixed server (used for sticky sessions).
  - **Health Checks:** Periodic `GET /health` or TCP checks automatically remove unhealthy nodes from rotation.
- **Interview tip:** Avoid sticky sessions whenever possible—they cause uneven load when one client/NAT IP generates heavy traffic; store sessions in Redis instead.

### 25. Active-Active vs. Active-Passive Deployment
- **Simple explanation:** Active-Active runs multiple nodes/regions serving traffic simultaneously, while Active-Passive keeps a standby backup idle until the primary fails.
- **Key details / Trade-offs:**
  - **Active-Active:** Zero-downtime failover, full resource utilization, lowest global latency; higher cost and complex data sync/conflict resolution.
  - **Active-Passive:** Simpler consistency, lower cost; standby resources sit idle and failover incurs brief downtime.
- **Interview tip:** State that Active-Active is ideal for stateless app tiers, while databases often start Active-Passive (Primary + Standby) to avoid multi-master write conflicts.

### 26. What is Rate Limiting and Why Use It?
- **Simple explanation:** Rate limiting caps how many requests a client can make in a time window to prevent abuse, protect backend capacity, and ensure fair usage.
- **Key details / Trade-offs:**
  - **Response:** Return `429 Too Many Requests` with `Retry-After` and `X-RateLimit-Remaining` headers.
  - **Throttling vs. Rate Limiting:** Rate limiting hard-rejects excess requests; throttling slows or queues them when the system is stressed.
- **Interview tip:** Always specify *what* you rate-limit by (User ID, API Key, IP address) and note that shared IP NATs can unfairly block legitimate users if you only limit by IP.

### 27. Asynchronous Processing & Background Job Queues
- **Simple explanation:** Offloading slow or non-urgent work (emails, PDFs, video transcoding) to a message queue lets the API return immediately while workers process jobs in the background.
- **Key details / Trade-offs:**
  - **Flow:** `API -> Push job to Queue (SQS/RabbitMQ/BullMQ) -> Return 202 Accepted -> Workers process asynchronously`.
  - **Benefits:** Lower API latency, smooths traffic spikes, built-in retries.
- **Interview tip:** Return `202 Accepted` with a job ID (for polling or WebSocket/webhook notification) when kicking off long-running async work.

### 28. Batch Processing vs. Stream Processing
- **Simple explanation:** Batch processing runs scheduled jobs over large static datasets, while stream processing continuously computes over real-time event streams with low latency.
- **Key details / Trade-offs:**
  - **Batch (Spark, Cron jobs):** High throughput, minutes-to-hours latency; used for billing, daily reports, ETL.
  - **Stream (Flink, Kafka Streams):** Milliseconds-to-seconds latency, stateful windowing; used for fraud detection, live dashboards, real-time recommendations.
- **Interview tip:** Mention that bulk/batch DB inserts (`INSERT INTO ... VALUES (...), (...)`) also drastically cut network round-trips compared to row-by-row inserts.

---

### Security, Auth & DevOps Basics (29–35)

### 29. Authentication (AuthN) vs. Authorization (AuthZ)
- **Simple explanation:** Authentication verifies *who you are* (identity), while Authorization determines *what you are allowed to do* (permissions).
- **Key details / Trade-offs:**
  - **Order:** AuthN always happens first (passwords, OTP, OAuth, JWT), followed by AuthZ (RBAC, ABAC, ACLs).
  - **HTTP Codes:** Failed AuthN -> `401 Unauthorized`; failed AuthZ -> `403 Forbidden`.
- **Interview tip:** Always verify authorization at the resource/object level (preventing IDOR), not just at the route/role level.

### 30. Password Hashing: Why `bcrypt` or `Argon2` (Not `SHA-256`)?
- **Simple explanation:** Passwords must be hashed with a slow, salted, adaptive key-derivation function like `Argon2` or `bcrypt`—never fast hashes like `SHA-256` or reversible encryption.
- **Key details / Trade-offs:**
  - **Why slow?** `SHA-256` can be brute-forced at billions of guesses/sec on GPUs; `bcrypt`/`Argon2` have configurable work factors (memory/CPU cost).
  - **Salting:** A unique random salt per user defeats precomputed rainbow tables even if two users share the same password.
- **Interview tip:** Explain the difference between *hashing* (one-way, for passwords/integrity) and *encryption* (two-way with a key, for sensitive data at rest).

### 31. Common Web Vulnerabilities: SQLi, XSS, CSRF, CORS & SSRF
- **Simple explanation:** Securing a backend requires defending against injection, browser-session hijacking, and unauthorized server-side requests.
- **Key details / Trade-offs:**
  - **SQL Injection (SQLi):** Attacker alters SQL via input. *Fix:* Parameterized queries / prepared statements.
  - **XSS (Cross-Site Scripting):** Malicious JS runs in user's browser. *Fix:* Escape/sanitize output, Content Security Policy (CSP), `HttpOnly` cookies.
  - **CSRF (Cross-Site Request Forgery):** Forged cross-site request rides on browser cookies. *Fix:* Anti-CSRF tokens, `SameSite=Lax/Strict` cookies.
  - **CORS:** Browser policy controlling cross-origin API calls (`Access-Control-Allow-Origin`). Never use `*` with `credentials: true`.
  - **SSRF (Server-Side Request Forgery):** Attacker tricks server into calling internal metadata/services (`169.254.169.254`). *Fix:* Allowlist domains/IPs and block private IP ranges.
- **Interview tip:** Remind the interviewer that CORS is a *browser* enforcement mechanism—it does not protect your API from `curl` or server-to-server abuse.

### 32. Secrets Management Best Practices
- **Simple explanation:** Never hardcode API keys, DB passwords, or signing secrets in source code; inject them at runtime from a dedicated secrets manager.
- **Key details / Trade-offs:**
  - **Dev:** `.env` files (strictly gitignored).
  - **Prod:** AWS Secrets Manager, HashiCorp Vault, or Kubernetes Secrets backed by KMS encryption, IAM least-privilege access, and automated rotation.
- **Interview tip:** Mention that rotating secrets (e.g., dual-key JWT verification during rotation) should require zero downtime.

### 33. Docker Images vs. Containers & Multi-Stage Builds
- **Simple explanation:** A Docker image is an immutable blueprint of code and dependencies, while a container is a running instance of that image.
- **Key details / Trade-offs:**
  - **Multi-stage builds:** Compile/build in a heavy `builder` stage, then copy only the compiled artifact into a minimal runtime image (`alpine`/`distroless`/`slim`).
  - **Benefits:** Smaller images, faster pulls/autoscaling, and a much smaller security attack surface.
- **Interview tip:** Always emphasize immutable images configured via environment variables so the exact same artifact moves from staging to production.

### 34. CI/CD Pipelines & Testing Pyramid
- **Simple explanation:** CI/CD automates building, testing, and deploying code changes, guided by a testing pyramid that balances speed and confidence.
- **Key details / Trade-offs:**
  - **Unit Tests:** Fast, isolated, mocked dependencies (Jest, JUnit, pytest) — largest share.
  - **Integration Tests:** Real DB/queues via Testcontainers or test DBs; contract tests (Pact) for microservices.
  - **E2E & Load Tests:** Full user flows (Playwright/Cypress) and traffic simulation (k6, JMeter, Locust) to find breaking points before prod.
- **Interview tip:** Distinguish **Continuous Delivery** (automated up to staging, manual prod gate) from **Continuous Deployment** (every green commit deploys to prod).

### 35. API Versioning & OpenAPI (Swagger)
- **Simple explanation:** API versioning lets you evolve endpoints with breaking changes without breaking existing clients, while OpenAPI documents the contract.
- **Key details / Trade-offs:**
  - **URL Path (`/v1/users`):** Simplest, cache-friendly, most common.
  - **Header (`Accept: application/vnd.api.v2+json`):** Keeps URLs clean; harder to test in browsers.
  - **Query Param (`/users?version=2`):** Easy, less RESTful.
- **Interview tip:** Prefer additive, backward-compatible changes (new optional fields) first so you rarely need to bump the major version.

---

## 🟡 Level 2: Medium — Applied & Trade-offs

### Databases, Indexing & Concurrency (36–46)

### 36. B-Tree vs. Hash vs. LSM-Tree Indexes (and Clustered vs. Non-Clustered)
- **Simple explanation:** B-Trees keep sorted keys for fast reads and range queries, Hash indexes give `O(1)` equality lookups, and LSM-Trees optimize high-throughput writes.
- **Key details / Trade-offs:**
  - **B-Tree (MySQL/Postgres default):** `O(log n)` reads/writes, supports range scans (`>`, `BETWEEN`, `ORDER BY`).
  - **Hash Index:** `O(1)` for `=`, cannot do range queries or sorting.
  - **LSM-Tree (Cassandra, RocksDB):** Appends writes to an in-memory MemTable + WAL, flushes to sorted SSTables, and compacts in the background—blazing fast writes, slightly slower reads (mitigated by Bloom filters).
  - **Clustered vs. Non-Clustered:** Clustered stores actual table rows in index leaf order (1 per table, usually PK); Non-Clustered stores pointers to rows (requires an extra lookup unless it's a **covering index**).
- **Interview tip:** Knowing *when* to pick B-Tree (read-heavy/OLTP) vs. LSM-Tree (write-heavy logs/telemetry) immediately signals senior DB depth.

### 37. Composite Indexes, Leftmost Prefix Rule & Index Selectivity
- **Simple explanation:** A composite index spans multiple columns, and the database can only use it efficiently if your query filters from the leftmost column(s) in order.
- **Key details / Trade-offs:**
  - **Example:** Index on `(user_id, created_at)` speeds up `WHERE user_id = 1` and `WHERE user_id = 1 AND created_at > ...`, but **not** `WHERE created_at > ...` alone.
  - **Selectivity:** `distinct_values / total_rows`. High selectivity (`email`, `user_id`) makes great indexes; low selectivity (`is_active`, `gender`) often triggers a full table scan anyway.
  - **Pitfalls causing Full Table Scans:** Wrapping indexed columns in functions (`WHERE LOWER(email) = ...`), leading wildcards (`LIKE '%foo'`), or `SELECT *` missing covering index benefits.
- **Interview tip:** Always put equality columns first and range columns last in a composite index, and verify with `EXPLAIN ANALYZE`.

### 38. The N+1 Query Problem & Query Optimization
- **Simple explanation:** N+1 happens when code runs 1 query to fetch N parent rows and then N separate queries in a loop to fetch each parent's children.
- **Key details / Trade-offs:**
  - **Example:** `SELECT * FROM users` (1) + `N` calls to `SELECT * FROM orders WHERE user_id = ?`. At 1,000 users, that's 1,001 round trips.
  - **Fixes:** Single `JOIN` query, batching with `WHERE user_id IN (...)`, ORM eager loading, or **DataLoader** batching in GraphQL.
- **Interview tip:** When an endpoint gets linearly slower as page size grows, check ORM lazy-loading for N+1 queries first.

### 39. Connection Pooling & Connection Pool Exhaustion
- **Simple explanation:** Connection pooling reuses a bounded set of pre-opened DB connections instead of paying TCP/TLS/auth handshake costs on every request.
- **Key details / Trade-offs:**
  - **Why pools exhaust:** Unclosed connections (missing `finally` / `try-with-resources`), slow queries holding connections, or making external HTTP calls *inside* an open DB transaction.
  - **Sizing:** `total_app_instances × pool_size` must stay safely below DB `max_connections` (or use a proxy like **PgBouncer**).
- **Interview tip:** Never make third-party network calls inside a DB transaction—it holds both locks and pool connections hostage.

### 40. Transaction Isolation Levels & Concurrency Anomalies
- **Simple explanation:** Isolation levels trade concurrency performance against read anomalies (Dirty, Non-Repeatable, and Phantom reads).
- **Key details / Trade-offs:**
  - **Read Uncommitted:** Allows Dirty Reads (reading uncommitted, possibly rolled-back data). Rarely used.
  - **Read Committed (Postgres default):** Prevents Dirty Reads; allows Non-Repeatable Reads (row changes between two reads in same txn) and Phantom Reads.
  - **Repeatable Read (MySQL InnoDB default):** Snapshot isolation prevents Dirty & Non-Repeatable Reads (InnoDB gap locks also prevent Phantoms).
  - **Serializable:** Full isolation, prevents all anomalies; lowest throughput due to locks or serialization aborts.
- **Interview tip:** Remember that **MVCC** (Multi-Version Concurrency Control) lets Postgres and InnoDB serve consistent snapshot reads without blocking writers.

### 41. Optimistic vs. Pessimistic Locking (and Deadlocks)
- **Simple explanation:** Pessimistic locking locks rows upfront assuming conflicts are likely, while optimistic locking skips locks and checks a version column at commit time.
- **Key details / Trade-offs:**
  - **Pessimistic (`SELECT ... FOR UPDATE`):** Best for high contention (last ticket/inventory). Blocks other transactions and can cause **deadlocks** (prevent by acquiring locks in a consistent global order + short txns).
  - **Optimistic (`UPDATE ... SET qty=qty-1, version=version+1 WHERE id=? AND version=?`):** Zero blocking, great for low contention; caller must retry if `0` rows affected.
- **Interview tip:** For hot inventory like a flash sale, pessimistic row locking or atomic Redis/DB decrements beat optimistic locking because high retry rates waste CPU.

### 42. Database Replication & Handling Replication Lag
- **Simple explanation:** Primary-Replica replication sends writes to the Primary and copies changes to Read Replicas to scale reads and provide failover.
- **Key details / Trade-offs:**
  - **Sync vs. Async:** Synchronous waits for replicas (zero data loss, higher write latency); Asynchronous returns immediately (fast writes, risks **replication lag** / stale reads). Semi-sync waits for at least 1 replica.
  - **Fixing Lag Issues (Read-Your-Writes):** Route a user's reads to the Primary for a few seconds after they write, read from Primary for critical flows (auth/payments), or track replication LSN/timestamps.
- **Interview tip:** Read replicas scale *reads* and improve HA, but they do *not* scale writes—all writes still hit the single Primary.

### 43. Partitioning vs. Sharding (and Choosing a Shard Key)
- **Simple explanation:** Partitioning splits a large table into smaller pieces within *one* database server, whereas sharding distributes data horizontally across *multiple* independent database servers.
- **Key details / Trade-offs:**
  - **Partitioning (Range/List/Hash):** Speeds up queries and archiving (e.g., `orders` by month) on a single node.
  - **Sharding (Range/Hash/Directory):** Scales both storage and **write throughput**.
  - **Good Shard Key:** High cardinality, even distribution, matches query patterns (e.g., `user_id` or `tenant_id`). Avoid monotonic timestamps (hotspots on the latest shard).
  - **Celebrity / Data Skew:** If one celebrity shard melts down, use **salted keys** (`celebrity_id + random(0..N)`), dedicated shards, or heavy caching.
- **Interview tip:** Avoid cross-shard joins and distributed transactions—design your shard key around your primary access pattern.

### 44. Offset vs. Cursor (Keyset) Pagination
- **Simple explanation:** Offset pagination skips `N` rows (`OFFSET 10000`), which gets slower as depth grows, while cursor pagination seeks directly from the last seen ID (`WHERE id > last_id`).
- **Key details / Trade-offs:**
  - **Offset (`LIMIT 20 OFFSET 10000`):** DB still scans and discards 10,020 rows (`O(N)`). Also causes duplicate or skipped items if new rows are inserted while paging.
  - **Cursor (`WHERE (created_at, id) < (last_ts, last_id) LIMIT 20`):** Uses an index seek (`O(log N)`), consistent under live inserts; cannot jump directly to "Page 47".
- **Interview tip:** Always choose cursor pagination for infinite feeds, chat history, and large datasets; use offset only for small, bounded admin tables.

### 45. Database Migrations & Zero-Downtime Schema Changes
- **Simple explanation:** Schema migrations must be backward-compatible so old and new application instances can run side-by-side during rolling deployments.
- **Key details / Trade-offs:**
  - **Expand-and-Contract pattern:** 1) Add nullable new column -> 2) Dual-write old + new columns & backfill -> 3) Switch reads to new column -> 4) Drop old column in a later deploy.
  - **Pitfalls:** Avoid `ALTER TABLE` locks on huge tables (use online schema change tools like `gh-ost` or `pg_repack`) and always test rollbacks.
- **Interview tip:** Never rename or drop a column in the same deploy that removes its code references—you'll break rolling updates and rollbacks.

### 46. Change Data Capture (CDC)
- **Simple explanation:** CDC streams row-level inserts, updates, and deletes directly from a database's transaction log (WAL/binlog) into downstream systems like Kafka or Elasticsearch.
- **Key details / Trade-offs:**
  - **Tools:** Debezium + Kafka Connect.
  - **Benefits:** Zero impact on app code, no dual-write bugs, keeps search indexes, caches, and data warehouses in sync near-real-time.
- **Interview tip:** CDC is one of the cleanest ways to implement the Outbox Pattern and sync OLTP databases to OLAP/search stores.

---

### APIs, Protocols & Rate Limiting (47–55)

### 47. REST vs. GraphQL vs. gRPC
- **Simple explanation:** REST is standard HTTP/JSON for public CRUD APIs, GraphQL lets clients query exact nested fields from one endpoint, and gRPC uses HTTP/2 + Protobuf for ultra-fast internal microservice calls.
- **Key details / Trade-offs:**
  - **REST:** Great HTTP caching, universal tooling; suffers from over-fetching/under-fetching.
  - **GraphQL:** Eliminates over-fetching for mobile/complex UIs; harder HTTP caching, risks N+1 resolvers and expensive nested query DoS (use query depth/complexity limits).
  - **gRPC:** Binary Protobuf, strongly typed contracts, bidirectional streaming, low latency; limited direct browser support (needs gRPC-Web).
- **Interview tip:** A classic winning pattern is **REST or GraphQL at the edge (API Gateway/BFF)** and **gRPC for internal service-to-service calls**.

### 48. HTTP/1.1 vs. HTTP/2 vs. HTTP/3
- **Simple explanation:** HTTP/2 added binary framing and stream multiplexing over TCP, while HTTP/3 replaces TCP with QUIC over UDP to eliminate transport-level head-of-line blocking.
- **Key details / Trade-offs:**
  - **HTTP/1.1:** Text-based, 1 request per TCP connection at a time (browsers open ~6 connections).
  - **HTTP/2:** Multiplexes many parallel streams over 1 TCP connection + HPACK header compression; still suffers TCP head-of-line blocking if 1 packet drops.
  - **HTTP/3 (QUIC/UDP):** Independent streams (1 lost packet only stalls that stream), faster 0-RTT/1-RTT connection setup, seamless Wi-Fi-to-cellular migration.
- **Interview tip:** Highlight that HTTP/2 multiplexing is what makes gRPC streaming so fast.

### 49. Polling vs. Long Polling vs. SSE vs. WebSockets
- **Simple explanation:** Choose your real-time transport based on directionality: Polling/SSE for server-to-client updates, and WebSockets for full-duplex bidirectional communication.
- **Key details / Trade-offs:**
  - **Short Polling:** Client asks every `N` seconds -> high wasted load.
  - **Long Polling:** Server holds request open until new data or timeout -> near real-time, HTTP overhead per message.
  - **Server-Sent Events (SSE):** Persistent HTTP stream, server-to-client only, auto-reconnects; great for live feeds, tickers, and **LLM token streaming**.
  - **WebSockets:** Persistent full-duplex TCP connection (`ws://` / `wss://`); ideal for chat, multiplayer games, collaborative editing.
- **Interview tip:** Don't over-engineer with WebSockets if you only need server-to-client pushes (like notifications or AI streaming)—SSE is simpler and HTTP-native.

### 50. Webhooks & Reliable Webhook Delivery
- **Simple explanation:** Webhooks are "reverse APIs" where a provider sends an HTTP `POST` to your registered callback URL when an event occurs (e.g., Stripe payment succeeded).
- **Key details / Trade-offs:**
  - **Security:** Verify HMAC signatures (`X-Signature` header) with a shared secret + timestamp check to prevent spoofing and replay attacks.
  - **Reliability:** Producer retries with exponential backoff + DLQ; consumer must respond `200 OK` quickly (offload heavy work to a queue) and handle duplicates **idempotently**.
- **Interview tip:** Always process webhooks asynchronously after verifying the signature—slow webhook handlers cause providers to time out and retry.

### 51. Idempotency Keys & Safe Retries
- **Simple explanation:** An idempotency key is a unique client-generated ID (e.g., UUID) attached to mutating requests (`POST /payments`) so retries return the original result instead of executing twice.
- **Key details / Trade-offs:**
  - **Flow:** Client sends `Idempotency-Key: k1` -> Server atomically checks/locks `k1` in Redis/DB -> If new, execute and save `(k1, status, response)` with a TTL (e.g., 24h) -> If exists, return stored response; reject with `409/422` if payload differs.
- **Interview tip:** Mention handling *concurrent* identical requests (in-flight lock or DB unique constraint) so two simultaneous clicks don't race past the check.

### 52. Rate Limiting Algorithms: Fixed Window, Sliding Window, Token Bucket, Leaky Bucket
- **Simple explanation:** Rate limiters enforce request quotas using different algorithms that trade memory, accuracy, and burst tolerance.
- **Key details / Trade-offs:**
  - **Fixed Window:** Counter per minute (`INCR` + `EXPIRE`). Simple, but allows **2x burst** at window boundaries (e.g., 100 at 00:59 + 100 at 01:01).
  - **Sliding Window Log / Counter:** Eliminates boundary spikes by tracking timestamps or weighting the previous window; slightly more memory/math.
  - **Token Bucket:** Bucket refills at rate `R` up to capacity `B`; allows controlled short bursts. (Industry standard: AWS, Stripe).
  - **Leaky Bucket:** Requests enter a queue and drain at a constant rate `R`; smooths traffic, drops bursts when full.
- **Interview tip:** Recommend **Token Bucket** for general APIs (allows natural bursts) and **Sliding Window Counter** in Redis for strict tier quotas.

### 53. Distributed Rate Limiting & Why "300 Requests Slip Through a 100 Limit"
- **Simple explanation:** In-memory per-server rate limiters fail behind a load balancer because each instance tracks its own count; distributed rate limiting centralizes state in Redis.
- **Key details / Trade-offs:**
  - **Why limits leak:** 1) Per-instance local counters (3 servers × 100 = 300). 2) Non-atomic `GET` then `SET` race conditions in Redis.
  - **Fix:** Use **Redis Lua scripts** (or `INCR` + `EXPIRE` atomically) to read-check-increment in a single atomic operation.
  - **Fail-open vs. Fail-closed:** If Redis goes down, fail-open (allow traffic) for non-critical APIs or fall back to local in-memory limits.
- **Interview tip:** Always mention Redis Lua scripts to prove you know how to prevent race conditions in distributed counters.

### 54. API Gateway vs. Reverse Proxy vs. Load Balancer
- **Simple explanation:** A Load Balancer distributes network traffic, a Reverse Proxy terminates SSL and forwards HTTP requests, and an API Gateway adds application-level API management.
- **Key details / Trade-offs:**
  - **Load Balancer (L4/L7 — AWS NLB/ALB, HAProxy):** Health checks, traffic distribution, SSL termination.
  - **Reverse Proxy (Nginx, Envoy):** Hides backend IPs, static caching, compression, routing.
  - **API Gateway (Kong, AWS API GW):** Auth/JWT validation, rate limiting, request/response transformation, API keys, BFF aggregation, observability.
- **Interview tip:** Keep business logic *out* of the API Gateway so it doesn't become a monolithic bottleneck.

### 55. Service Discovery & Backend-for-Frontend (BFF)
- **Simple explanation:** Service discovery dynamically maps service names to changing container IPs, while BFF provides tailored API aggregation layers for Web, iOS, or Android clients.
- **Key details / Trade-offs:**
  - **Client-side Discovery (Eureka, Consul):** Client queries registry and load-balances itself.
  - **Server-side Discovery (Kubernetes DNS, AWS ALB):** Client calls a virtual DNS/LB, which routes to healthy pods.
  - **BFF / API Composition:** Aggregates multiple microservice calls into one client-tailored payload, reducing mobile round trips.
- **Interview tip:** In modern Kubernetes stacks, server-side discovery via K8s Services/DNS + Envoy/Service Mesh is the standard.

---

### Caching, CDN & Storage (56–62)

### 56. Caching Strategies: Cache-Aside, Read-Through, Write-Through, Write-Back
- **Simple explanation:** Caching strategies define how your application and cache stay in sync with the database on reads and writes.
- **Key details / Trade-offs:**
  - **Cache-Aside (Lazy Loading):** App checks cache -> on miss, reads DB, writes to cache. *Pros:* Only caches needed data, resilient if cache dies. *Cons:* Cold miss latency, possible stale data.
  - **Read-Through:** Cache provider itself fetches from DB on miss. Simplifies app code.
  - **Write-Through:** App writes to cache and DB synchronously together. *Pros:* Strong cache consistency. *Cons:* Higher write latency, caches rarely-read writes.
  - **Write-Back (Write-Behind):** Write to cache immediately, flush to DB asynchronously in batches. *Pros:* Ultra-fast writes. *Cons:* Risk of data loss if cache crashes before flush.
- **Interview tip:** **Cache-Aside** is the default 90% answer; use **Write-Back** only for high-write counters/telemetry where slight loss is tolerable.

### 57. Redis vs. Memcached & Eviction Policies
- **Simple explanation:** Memcached is a simple, multi-threaded key-value cache, while Redis is a versatile in-memory data structure store with persistence, replication, and atomic operations.
- **Key details / Trade-offs:**
  - **Redis:** Strings, Hashes, Lists, Sets, Sorted Sets (leaderboards), Streams, Pub/Sub, Lua scripts, RDB/AOF persistence, Cluster mode.
  - **Memcached:** Simple strings, multi-threaded, zero persistence.
  - **Eviction Policies:** `allkeys-lru` (evict least recently used), `allkeys-lfu` (evict least frequently used—great for skewed hot keys), `volatile-ttl` (shortest TTL first), `noeviction` (return error).
- **Interview tip:** Choose Redis almost always unless you specifically need Memcached's multi-threaded raw string throughput with zero extra features.

### 58. Cache Stampede, Cache Penetration & Hot Keys
- **Simple explanation:** Cache stampede happens when a hot key expires and floods the DB, penetration happens when queries for non-existent keys bypass the cache, and hot keys overload a single cache shard.
- **Key details / Trade-offs:**
  - **Stampede (Thundering Herd):** *Fixes:* **Request coalescing / singleflight** (only 1 thread rebuilds cache), **TTL jitter** (randomize expiry), **stale-while-revalidate**, or background refresh-ahead.
  - **Penetration (non-existent IDs):** *Fixes:* Cache `null`/empty sentinel with short TTL, or use a **Bloom Filter** in front of the cache.
  - **Hot Keys (celebrity profile):** *Fixes:* Local in-memory L1 cache (with short TTL) on app servers, or replicate hot keys across multiple Redis shards (`key#1..N`).
- **Interview tip:** Mentioning **Bloom Filters** for cache penetration and **singleflight/mutex** for stampede protection sets strong candidates apart.

### 59. Consistent Hashing
- **Simple explanation:** Consistent hashing maps both servers and keys onto a circular hash ring so adding or removing a server only moves `~1/N` of the keys instead of reshuffling everything.
- **Key details / Trade-offs:**
  - **Why modulo (`hash(key) % N`) fails:** Changing `N` remaps almost 100% of keys, causing a massive cache miss storm.
  - **Virtual Nodes (vnodes):** Each physical server gets multiple positions on the ring to ensure uniform load distribution and smooth rebalancing when a node dies.
- **Interview tip:** Explain *virtual nodes*—without them, a small cluster of nodes on a hash ring suffers severe data skew.

### 60. HTTP Caching, `Cache-Control` & `ETag`
- **Simple explanation:** HTTP caching lets browsers and CDNs reuse responses locally or revalidate them cheaply with `ETag` hashes.
- **Key details / Trade-offs:**
  - **`Cache-Control`:** `public/private`, `max-age=3600`, `no-cache` (must revalidate), `no-store` (never cache—sensitive data), `immutable` (hashed static assets).
  - **`ETag` Flow:** Server sends `ETag: "v1"` -> Client sends `If-None-Match: "v1"` -> If unchanged, server returns `304 Not Modified` (no body, saves bandwidth).
- **Interview tip:** Clarify that `no-cache` does *not* mean "don't cache"—it means "cache, but always revalidate with the origin before using."

### 61. Block vs. File vs. Object Storage (and Erasure Coding)
- **Simple explanation:** Block storage provides raw disk volumes for DBs, File storage provides shared hierarchical folders (NFS/EFS), and Object storage (S3) stores unstructured blobs via HTTP APIs at massive scale.
- **Key details / Trade-offs:**
  - **Block (EBS):** Lowest latency, attached to one VM/DB.
  - **File (NFS/EFS):** POSIX filesystem shared across servers.
  - **Object (S3, GCS):** Flat namespace, metadata, 11 nines durability, cheap; accessed via HTTP. Uses **Erasure Coding** (splits data + parity blocks across nodes) for durability at lower cost than 3x replication.
- **Interview tip:** Never store user-uploaded images/videos as BLOBs inside your SQL database—store them in Object Storage (S3) and save only the URL/metadata in the DB.

### 62. Large File Uploads: Presigned URLs, Multipart Upload & Deduplication
- **Simple explanation:** Large files should upload directly from the client to Object Storage in parallel chunks using presigned URLs, bypassing your backend servers.
- **Key details / Trade-offs:**
  - **Presigned URLs:** Backend authenticates user and issues a short-lived signed S3 `PUT`/`GET` URL so media bytes never bottleneck app servers.
  - **Multipart Upload:** Splits a 5 GB video into 5–10 MB chunks uploaded in parallel with retries and resumability, then S3 stitches them together.
  - **Deduplication:** Hash file (`SHA-256`) on client/upload; if hash exists in metadata DB, point to existing object.
- **Interview tip:** Direct-to-S3 presigned URLs are one of the highest-leverage optimizations in any media-heavy system design.

---

### Messaging, Microservices & Reliability (63–72)

### 63. Message Queue vs. Pub/Sub vs. Event Streaming (RabbitMQ vs. Kafka vs. SQS)
- **Simple explanation:** Message queues (RabbitMQ, SQS) distribute tasks to competing workers and delete them once processed, while event streaming (Kafka) appends immutable events to a durable log that multiple consumer groups can replay.
- **Key details / Trade-offs:**
  - **RabbitMQ:** Smart broker, complex routing (direct/topic/fanout), per-queue ordering, deletes after `ack`; great for background job queues.
  - **Apache Kafka:** Dumb broker / smart consumer, partitioned append-only log, millions of events/sec, configurable retention & replayability; great for event streaming, CDC, analytics.
  - **Amazon SQS:** Fully managed serverless queue; Standard (high throughput, at-least-once, best-effort order) vs. FIFO (strict order, lower TPS).
- **Interview tip:** Say clearly: "I'd pick **RabbitMQ/SQS** for task queues with per-message ACKs, and **Kafka** for high-throughput event pipelines or replayable logs."

### 64. Kafka Topics, Partitions, Consumer Groups & Ordering
- **Simple explanation:** A Kafka topic is split into ordered partitions for parallelism, and each partition is assigned to at most one consumer within a consumer group.
- **Key details / Trade-offs:**
  - **Ordering:** Guaranteed *only within a single partition* (use `user_id` or `order_id` as the partition key to keep per-entity events ordered).
  - **Scaling Consumers:** Max parallelism in a consumer group equals the number of partitions. Adding more consumers than partitions leaves extras idle.
  - **Multiple Groups:** Different services (Billing, Analytics) each get their own consumer group and read the same topic independently.
- **Interview tip:** Always warn about "hot partitions" when a single celebrity partition key gets 50% of traffic.

### 65. Delivery Guarantees & Dead-Letter Queues (DLQ)
- **Simple explanation:** Distributed queues offer at-most-once, at-least-once, or exactly-once semantics; in practice, systems use at-least-once paired with idempotent consumers and a DLQ for poison pills.
- **Key details / Trade-offs:**
  - **At-most-once:** Fire and forget; fastest, may lose messages.
  - **At-least-once:** Retry until ACKed; no loss, **duplicates possible** (requires idempotent consumers).
  - **Exactly-once:** Expensive (Kafka transactions / dedup); still cannot guarantee external side effects like emails.
  - **DLQ:** After `N` failed retries, move the poison message to a Dead-Letter Queue so it doesn't block healthy messages, then alert and inspect.
- **Interview tip:** "At-least-once delivery + idempotent consumer" is the pragmatic gold standard in production.

### 66. Circuit Breaker Pattern
- **Simple explanation:** A circuit breaker stops your service from repeatedly calling a failing downstream dependency by failing fast until the dependency recovers.
- **Key details / Trade-offs:**
  - **3 States:**
    - `Closed`: Normal traffic; tracks error rate/timeouts. Trips to `Open` when threshold is breached.
    - `Open`: Immediately returns fallback/error without network call for a cooldown period.
    - `Half-Open`: Allows a few probe requests; if they succeed -> `Closed`, if they fail -> `Open`.
- **Interview tip:** Always pair a circuit breaker with a meaningful **fallback** (cached data, degraded response, or queued retry).

### 67. Timeouts, Retries, Exponential Backoff + Jitter & Retry Storms
- **Simple explanation:** Unbounded waits hang threads and naive immediate retries trigger retry storms; always set strict timeouts and retry transient errors with exponential backoff plus random jitter.
- **Key details / Trade-offs:**
  - **Timeouts:** Set separate connect + read timeouts; shrink timeouts down the call chain (e.g., Gateway 5s -> Service A 3s -> Service B 1s).
  - **Retry Storms:** 3 layers each retrying 3 times = `3 × 3 × 3 = 27x` load on a struggling DB.
  - **Fixes:** Retry *only* transient errors (`5xx`, timeouts, `429`) on idempotent calls, cap retries (2–3), retry at **one layer only**, and use `delay = base * 2^attempt + random_jitter`.
- **Interview tip:** Explaining the `3 × 3 × 3 = 27x` retry amplification trap is a huge green flag in senior interviews.

### 68. Bulkheads, Backpressure, Load Shedding & Graceful Degradation
- **Simple explanation:** These patterns contain blast radius and keep core functionality alive when a system is overloaded or a dependency fails.
- **Key details / Trade-offs:**
  - **Bulkhead:** Isolate thread/connection pools per dependency (e.g., slow Recommendation API cannot exhaust Payment threads).
  - **Backpressure:** Signal upstream producers to slow down (bounded queues, reactive streams, `429`) when consumers lag.
  - **Load Shedding:** Drop low-priority requests immediately (`503`) at the edge/queue when overloaded instead of letting all requests time out.
  - **Graceful Degradation:** Disable non-critical features (show generic trending items if personalized recs are down).
- **Interview tip:** When overloaded, **shedding low-priority traffic fast** is far better than queuing everything until all requests breach their timeout.

### 69. Microservices Boundaries (DDD) & Migration (Strangler Fig)
- **Simple explanation:** Define microservice boundaries around business capabilities (Bounded Contexts) with database-per-service, and migrate monoliths incrementally using the Strangler Fig pattern.
- **Key details / Trade-offs:**
  - **Database-per-Service:** Enforces loose coupling and independent scaling; forbids cross-service SQL joins.
  - **Strangler Fig Pattern:** Put an API Gateway/proxy in front of the monolith, build new features as microservices, and gradually route endpoints away from the monolith until it can be retired.
  - **Sidecar / Ambassador:** Helper containers in the same pod (e.g., Envoy) handling mTLS, retries, logging, and tracing.
- **Interview tip:** Never share a database between two microservices—it creates a "distributed monolith" with the worst of both worlds.

### 70. CAP Theorem & PACELC
- **Simple explanation:** During a network partition (`P`), a distributed data store must choose between Consistency (`C`) and Availability (`A`); PACELC adds that even without partitions (`E`), it trades off Latency (`L`) vs. Consistency (`C`).
- **Key details / Trade-offs:**
  - **Why P is mandatory:** Networks always drop or delay packets eventually, so real distributed systems are **CP** or **AP** (never purely CA).
  - **CP (ZooKeeper, etcd, HBase, Spanner):** Rejects writes/reads on the minority side of a partition to guarantee linearizable data.
  - **AP (Cassandra, DynamoDB, DNS):** Serves reads/writes on all reachable nodes, risking stale reads or conflicts (resolved via LWW/CRDTs).
  - **PACELC:** DynamoDB/Cassandra are `PA/EL` (fast, eventual); Spanner/Banking DBs are `PC/EC` (consistent, higher latency).
- **Interview tip:** Clarify a common trap: choosing **CP** does *not* mean zero availability during normal operation—it only sacrifices availability on the minority side *during a partition*.

---

### Auth, Security & Observability (71–78)

### 71. Session-Based Auth vs. JWT (and Token Revocation)
- **Simple explanation:** Server-side sessions store state in Redis/DB and send an opaque cookie ID, whereas JWTs are signed self-contained tokens verified statelessly by any service.
- **Key details / Trade-offs:**
  - **JWT (`header.payload.signature`):** Payload is Base64-encoded (readable, *not* encrypted—never put secrets in it). Fast verification, great for microservices.
  - **Revocation Trap:** Stateless JWTs cannot be revoked before expiry on their own.
  - **Fixes:** Keep **Access Tokens short-lived** (5–15 min) + store **Refresh Tokens** in `HttpOnly; Secure; SameSite` cookies with **refresh token rotation** (detecting reuse revokes the entire token family) or a short-TTL Redis blocklist on password reset/logout.
- **Interview tip:** Always discuss **lifecycle and revocation** when comparing JWTs vs. sessions—not just "JWTs are stateless."

### 72. OAuth 2.0 vs. OpenID Connect (OIDC)
- **Simple explanation:** OAuth 2.0 is an authorization framework for delegated API access (Access Token), while OIDC is an authentication layer on top of OAuth 2.0 that provides user identity (ID Token).
- **Key details / Trade-offs:**
  - **Authorization Code Flow (+ PKCE):** User logs in at Auth Server (Google) -> redirected back with short-lived `code` -> Backend exchanges `code` + `client_secret` for Access Token (+ ID Token in OIDC).
  - **Use cases:** OAuth 2.0 = "Let App X read my Google Drive"; OIDC = "Sign in with Google" (SSO).
- **Interview tip:** Emphasize that Access Tokens are never sent to the browser in Authorization Code Flow if using a BFF, and mobile/SPAs must use **PKCE**.

### 73. Access Control: RBAC vs. ABAC vs. ACL
- **Simple explanation:** RBAC grants permissions via roles, ABAC evaluates dynamic attributes/policies, and ACLs attach permission lists directly to individual resources.
- **Key details / Trade-offs:**
  - **RBAC (Role-Based):** `User -> Role -> Permissions` (Admin, Editor, Viewer). Simple, covers 80% of apps.
  - **ABAC (Attribute-Based):** Rules over user, resource, and environment (`user.dept == resource.dept && time < 18:00`). Fine-grained, scales to complex enterprise rules.
  - **ACL (Access Control List):** Per-file/folder permissions (Google Drive, S3).
- **Interview tip:** In multi-tenant SaaS, combine RBAC with strict tenant-ID enforcement at the repository/DB layer (e.g., Postgres Row-Level Security).

### 74. Observability: Logs, Metrics, Traces & Correlation IDs
- **Simple explanation:** Monitoring alerts you *when* a system is unhealthy using metrics, while observability lets you diagnose *why* using structured logs, metrics, and distributed traces.
- **Key details / Trade-offs:**
  - **Logs (ELK, Loki):** Discrete JSON events for debugging & audit.
  - **Metrics (Prometheus + Grafana):** Cheap, aggregated time-series numbers. Use **RED** (Rate, Errors, Duration) for services and **USE** (Utilization, Saturation, Errors) for hardware.
  - **Traces (OpenTelemetry, Jaeger):** End-to-end request path made of **spans** across microservices, linked via a propagated `X-Request-ID` / `Trace-ID` header.
- **Interview tip:** Always mention **OpenTelemetry + Correlation IDs** when asked how to debug a failure across 20 microservices.

### 75. SLIs, SLOs, SLAs & Error Budgets
- **Simple explanation:** An SLI is the measured metric, an SLO is your internal reliability target, an Error Budget is the allowed failure margin, and an SLA is the external customer contract.
- **Key details / Trade-offs:**
  - **Example:** SLI = `% of HTTP 200s < 200ms`; SLO = `99.95%`; Error Budget = `0.05%` (~21.6 min/month); SLA = `99.9%` (with billing credits if breached).
  - **Error Budget Policy:** If budget is healthy, ship features fast; if exhausted, freeze risky deploys and focus on reliability.
- **Interview tip:** Keep SLOs stricter than SLAs so your team gets alerted and fixes issues before violating customer contracts.

### 76. Deployment Strategies: Rolling, Blue-Green, Canary & Feature Flags
- **Simple explanation:** Modern deployment strategies decouple code rollout from user exposure to minimize blast radius and enable instant rollbacks.
- **Key details / Trade-offs:**
  - **Rolling:** Gradually replaces old pods with new ones; zero extra infra, slower rollback.
  - **Blue-Green:** Two identical environments; instant 100% traffic switch & instant rollback, 2x infra cost during deploy.
  - **Canary:** Routes 1% -> 10% -> 50% -> 100% traffic to new version while watching error/latency metrics; smallest blast radius.
  - **Feature Flags:** Toggle features at runtime without redeploying (kill switches, A/B tests).
- **Interview tip:** Remind the interviewer that rollbacks only work cleanly if your **database migrations are backward-compatible**.

### 77. Capacity Planning & Back-of-the-Envelope Estimation
- **Simple explanation:** Back-of-the-envelope estimation uses rough order-of-magnitude math to size QPS, bandwidth, storage, and server counts before choosing an architecture.
- **Key details / Trade-offs:**
  - **Cheat numbers:** `1 day = 86,400 sec ≈ 10^5 sec`. `1M req/day ≈ 12 RPS`. Peak RPS is typically `2x–5x` (or `10x` for flash sales) average RPS.
  - **Storage:** `DAU × items/day × size × retention × 3 (replication)`.
  - **Read:Write Ratio:** Determines whether you optimize for caching/read replicas (100:1 feed) or sharding/LSM/queues (1:1 chat/telemetry).
- **Interview tip:** State your assumptions out loud and round aggressively—interviewers test your *reasoning*, not mental arithmetic.

### 78. Health Checks, Liveness/Readiness Probes & Graceful Shutdown
- **Simple explanation:** Probes tell the orchestrator/LB when a container is alive and ready for traffic, while graceful shutdown drains in-flight requests before exiting.
- **Key details / Trade-offs:**
  - **Liveness Probe:** Is the process deadlocked? If it fails, restart the container.
  - **Readiness Probe:** Are DB/Redis pools connected and caches warmed? If it fails, stop sending traffic without restarting.
  - **Graceful Shutdown (`SIGTERM`):** Stop accepting new requests -> wait for in-flight requests to finish -> close DB/Redis connections -> exit `0`.
- **Interview tip:** Separating `/health/live` from `/health/ready` prevents Kubernetes from killing a healthy pod just because a downstream DB had a 2-second blip.

---

### Low-Level Design (LLD) — Core Problems (79–84)

### 79. LLD: Design an LRU Cache (`O(1)` `get` and `put`)
- **Simple explanation:** Combine a HashMap (for `O(1)` key lookup) with a Doubly Linked List (for `O(1)` eviction of the least recently used node).
- **Key details / Trade-offs:**
  - **Structure:** `HashMap<Key, Node>` + `DoublyLinkedList` (`head` = most recent, `tail` = least recent).
  - **`get(k)`:** If found, move `Node` to `head` and return value (`O(1)`).
  - **`put(k, v)`:** If exists, update & move to `head`. Else if at capacity, remove `tail.prev` from list and map, insert new node at `head` (`O(1)`).
  - **Concurrency:** Wrap with a `ReentrantLock` or shard into `N` segments (striped locking) for thread safety.
- **Interview tip:** Always use dummy `head` and `tail` sentinel nodes in the doubly linked list to eliminate null-pointer edge cases.

### 80. LLD: Design a Parking Lot System
- **Simple explanation:** Model a multi-level parking lot with vehicle types, spot allocation strategies, entry tickets, and pluggable fee calculation.
- **Key details / Trade-offs:**
  - **Core Entities:** `ParkingLot` (Singleton), `Floor`, `ParkingSpot` (`Compact`, `Large`, `EV`), `Vehicle` (`Bike`, `Car`, `Truck`), `Ticket`, `Payment`.
  - **Patterns:** **Strategy Pattern** for spot-finding (nearest to entrance) and pricing (hourly, flat, EV charging); **Factory** for Vehicle/Spot creation.
  - **Concurrency:** Lock per spot or per floor during assignment so two entry gates never assign the same spot simultaneously.
- **Interview tip:** Keep `SpotAllocationStrategy` and `PricingStrategy` as interfaces so new rules (e.g., weekend surge pricing) don't touch core classes.

### 81. LLD: Design an Elevator System
- **Simple explanation:** Coordinate multiple elevators across floors using a dispatcher that minimizes wait time while respecting capacity and direction.
- **Key details / Trade-offs:**
  - **Core Entities:** `ElevatorController`, `ElevatorCar` (`id`, `currentFloor`, `direction`, `state: IDLE/MOVING/MAINTENANCE`, `capacity`), `Request` (`sourceFloor`, `destFloor`), `Door`.
  - **Scheduling Algorithms (Strategy Pattern):**
    - *SCAN / LOOK (Elevator Algorithm):* Continue in current direction serving all requests on the way until none remain, then reverse.
    - *Cost-based Dispatch:* Pick the elevator with lowest distance/ETA moving in the same direction (or idle).
- **Interview tip:** Use **LOOK** (reverses at the highest/lowest requested floor) instead of naive SCAN (goes all the way to the top/bottom floor even when empty).

### 82. LLD: Design a Vending Machine & ATM (State Pattern)
- **Simple explanation:** Both Vending Machines and ATMs are classic **State Pattern** problems where valid actions depend strictly on the current machine state.
- **Key details / Trade-offs:**
  - **Vending Machine States:** `Idle` -> `HasMoney` -> `Dispensing` -> `OutOfStock` (with `Inventory` map and `Coin/Change` calculator).
  - **ATM States:** `Idle` -> `CardInserted` -> `PinVerified` -> `TransactionInProgress` -> `CashDispensing` (Chain of Responsibility for dispensing denominations: 500, 200, 100).
  - **Why State Pattern?** Eliminates brittle `if/else` or `switch` spaghetti when adding states or preventing invalid transitions (e.g., dispensing without payment).
- **Interview tip:** Mention **Chain of Responsibility** for ATM cash denomination dispensing and rollback/refund handling if cash jams mid-dispense.

### 83. LLD: Design Splitwise (Expense Sharing)
- **Simple explanation:** Track group expenses with flexible split strategies and compute simplified net balances to minimize settlement transactions.
- **Key details / Trade-offs:**
  - **Core Entities:** `User`, `Group`, `Expense`, `Split` (`EqualSplit`, `ExactSplit`, `PercentSplit`), `BalanceSheet`.
  - **Patterns:** **Strategy Pattern** for validating and computing splits (`sum(splits) == totalAmount`).
  - **Debt Simplification:** Build net balance per user (`+` owed, `-` owes); greedily match the largest creditor with the largest debtor using a min/max heap to minimize total transactions.
- **Interview tip:** Store all monetary values in **integer minor units (paise/cents)**, never floating-point `double`/`float`, to avoid rounding drift.

### 84. LLD: Design an API Rate Limiter & Logging Framework
- **Simple explanation:** Design extensible, thread-safe libraries using Strategy and Observer/Chain patterns for configurable policies and async output.
- **Key details / Trade-offs:**
  - **Rate Limiter:** `RateLimiter` interface (`allowRequest(clientId)`) with `TokenBucketStrategy`, `SlidingWindowStrategy`, per-tier `RuleConfig`, and `ConcurrentHashMap` + atomic/synchronized bucket updates.
  - **Logging Framework:** `Logger` (Singleton) -> `LogLevel` (`DEBUG < INFO < WARN < ERROR`) -> `LogFormatter` (JSON/Text) -> **Async BlockingQueue + Worker Thread** -> `LogAppender` (`Console`, `RollingFile` with size/time rotation).
- **Interview tip:** For the Logging Framework, emphasize an **async queue + background writer** so slow disk I/O never blocks application request threads.

---

## 🔴 Level 3: Hard — System Design, Scale & Production

### Distributed Systems & Consistency Traps (85–93)

### 85. Distributed Consensus: Raft, Paxos & Leader Election
- **Simple explanation:** Consensus algorithms let a cluster of nodes agree on a single leader and replicate a consistent log even when nodes crash or networks partition.
- **Key details / Trade-offs:**
  - **Raft (used in `etcd`, Consul, CockroachDB):** Breaks consensus into Leader Election (randomized election timeouts, term numbers, majority vote), Log Replication (leader appends and commits once majority ACKs), and Safety.
  - **Paxos:** Proposer/Acceptor/Learner roles with Prepare/Accept phases; very general, notoriously harder to implement.
  - **Split-Brain Prevention:** Only a partition with a **strict majority (`> N/2`)** can elect a leader or commit writes; minority partitions reject writes.
- **Interview tip:** Always use an **odd number of nodes (3 or 5)** in consensus clusters—4 nodes has the same fault tolerance (1 failure) as 3 nodes.

### 86. Quorum Replication (`R + W > N`) & Why It's Not Always Strongly Consistent
- **Simple explanation:** Quorum systems require `W` write acks and `R` read responses across `N` replicas such that `R + W > N`, guaranteeing at least one overlapping node has the latest write.
- **Key details / Trade-offs:**
  - **Example:** `N = 3, W = 2, R = 2` (`2 + 2 > 3`) tolerates 1 node failure while keeping overlap.
  - **Trap:** `R + W > N` does **not** guarantee linearizable reads under sloppy quorums, concurrent writes with clock skew, or partial write propagation before read repair completes.
  - **Repair mechanisms:** **Read Repair** (coordinator updates stale replicas on read) and **Anti-Entropy** (Merkle trees in background).
- **Interview tip:** Point out that `W=1, R=N` optimizes writes, `W=N, R=1` optimizes reads, and `R+W>N` only guarantees overlap under *strict* quorums.

### 87. Distributed Locks, TTL Traps & Fencing Tokens
- **Simple explanation:** A distributed lock (Redis `SET NX PX` or ZooKeeper ephemeral nodes) coordinates exclusive access across servers, but TTLs alone are unsafe without fencing tokens.
- **Key details / Trade-offs:**
  - **The Trap:** Process A acquires a 30s lock -> pauses for 40s (GC pause/network hiccup) -> lock expires -> Process B acquires lock and writes -> Process A wakes up and overwrites B's data!
  - **The Fix (Fencing Tokens):** Lock service issues a monotonically increasing token (`token = 34`) with each lock. The storage layer rejects any write with a token older than the highest token it has seen (`33 < 34`).
- **Interview tip:** Mentioning **GC pause + Fencing Tokens** is the definitive answer to any distributed locking question.

### 88. Clock Skew & Write Ordering Across Servers
- **Simple explanation:** Physical clocks on different machines drift (`clock skew`), so using local timestamps (`Last-Write-Wins`) can cause older writes to silently overwrite newer ones.
- **Key details / Trade-offs:**
  - **Why NTP isn't enough:** NTP syncs clocks within milliseconds, not microseconds, and can even jump backward.
  - **Solutions:** **Lamport Clocks / Vector Clocks** (logical causal ordering), **Hybrid Logical Clocks (HLC)** (used in CockroachDB), **TrueTime** (atomic clocks + GPS in Google Spanner), or single-leader/partition sequence IDs.
- **Interview tip:** Never rely on `Date.now()` from app servers to order distributed writes—assign sequence numbers at a single leader or use HLCs.

### 89. The Dual-Write Problem & Transactional Outbox Pattern
- **Simple explanation:** Updating a database and publishing to Kafka in two separate calls can leave them out of sync if one fails; the Outbox Pattern makes them atomic.
- **Key details / Trade-offs:**
  - **How Outbox works:** In the **same local DB transaction**, write the business row (`orders`) *and* an event row (`outbox`).
  - **Relay:** A separate worker polls `outbox` (or uses **CDC/Debezium** on the WAL) and publishes to Kafka, marking it sent. Consumers must still be **idempotent** (at-least-once relay).
- **Interview tip:** Pair Transactional Outbox + CDC (Debezium) + Idempotent Consumers as your go-to architecture for reliable event publishing.

### 90. Distributed Transactions: 2PC vs. Saga Pattern
- **Simple explanation:** Two-Phase Commit (2PC) locks resources across services for strong atomicity, whereas the Saga pattern runs local transactions with compensating actions for eventual consistency.
- **Key details / Trade-offs:**
  - **2PC (Prepare -> Commit):** Blocking protocol; if the coordinator crashes after Prepare, participants hold locks indefinitely. Poor fit for microservices.
  - **Saga Pattern:** Sequence of local transactions (`Create Order -> Reserve Stock -> Charge Card`). If step 3 fails, run compensating actions (`Release Stock -> Cancel Order`).
  - **Choreography vs. Orchestration:** Choreography (services react to events—loose coupling, hard to trace) vs. Orchestration (central state machine like Temporal/Step Functions—easy to monitor and debug).
- **Interview tip:** Emphasize that compensating transactions must be **idempotent and commutable**, and Saga provides *ACD* (no isolation—other users can see intermediate states).

### 91. CQRS & Event Sourcing
- **Simple explanation:** CQRS separates read and write models/databases for independent scaling, while Event Sourcing stores an append-only log of state-changing events instead of just current state.
- **Key details / Trade-offs:**
  - **CQRS:** Write to normalized Postgres -> async sync via Kafka -> read from denormalized Elasticsearch/Redis. Great for complex queries & asymmetric read/write load; introduces eventual consistency.
  - **Event Sourcing:** Current state is derived by replaying events (`AccountCredited`, `AccountDebited`), with periodic **snapshots** to avoid replaying millions of events. Ideal for financial ledgers and full audit trails.
- **Interview tip:** Clarify that you can use **CQRS without Event Sourcing** (much simpler), and only add Event Sourcing when you truly need time-travel, auditability, or replay.

### 92. Multi-Tenant Data Isolation & The "Forgotten Filter" Trap
- **Simple explanation:** Multi-tenant systems share infrastructure across customers, requiring structural enforcement so one bug (`WHERE tenant_id = ?` omitted) never leaks another tenant's data.
- **Key details / Trade-offs:**
  - **Models:** Shared DB + Shared Schema (`tenant_id` column), Shared DB + Separate Schemas, or Separate DBs per enterprise tenant.
  - **Structural Safety:** Use **Database Row-Level Security (RLS)** (e.g., Postgres policies bound to session variable), tenant-scoped Repository base classes, or middleware-enforced query interceptors—never rely on manual `WHERE` clauses.
- **Interview tip:** Mention Postgres Row-Level Security (RLS) as a defense-in-depth guarantee even if an engineer forgets a filter in application code.

### 93. Tail Latency at Fan-Out & Autoscaling on the Wrong Signal
- **Simple explanation:** Calling many services in parallel amplifies tail latency (`1 - 0.99^100 ≈ 63%` chance of a slow request), and autoscaling on CPU fails when services are I/O-bound.
- **Key details / Trade-offs:**
  - **Tail Latency at Fan-Out:** If 1 request fans out to 100 services each with 1% `p99` slowness, **63% of overall requests** will hit a slow node! *Fixes:* **Hedged requests** (send backup request after `p95` delay), caching, reducing fan-out depth, strict timeouts.
  - **Autoscaling on Wrong Signal:** Waiting on a slow downstream API keeps CPU at 10% while thread pools saturate. *Fix:* Autoscale on **request concurrency, queue depth, or p95 latency**—not just CPU.
  - **Cold Instances:** New instances passing `/health` immediately get 100% traffic before JIT/connection pools/local caches warm up. *Fix:* Slow-start / warmup weights in the load balancer.
- **Interview tip:** Memorize the `1 - 0.99^100 ≈ 63%` math—it blows interviewers away when discussing microservice fan-out.

---

### Production Debugging & Senior LLD (94–100)

### 94. Production Incident: Frozen Event Loop & One Hot Core
- **Simple explanation:** A Node.js API using `async/await` freezes if one request runs synchronous CPU-heavy work on the single event loop thread, and a 16-core machine shows 1 core at 100% if only 1 process is running.
- **Key details / Trade-offs:**
  - **Frozen Event Loop:** Heavy JSON parsing, regex backtracking (ReDoS), sync crypto/fs (`fs.readFileSync`), or large loops block the single thread for *all* users. *Fix:* Worker Threads, external job queues, streaming parsers.
  - **One Hot Core:** Single-threaded runtimes (Node.js, Python GIL) only use 1 core per process. *Fix:* Cluster mode / PM2 / multiple container replicas per host.
- **Interview tip:** State clearly that `async/await` only yields at I/O—a CPU loop inside an `async` function still blocks the entire event loop.

### 95. Production Incident: Memory Leaks vs. Thread Pool Exhaustion
- **Simple explanation:** Memory leaks show steadily rising heap after GC until `OutOfMemory` crash, whereas thread pool exhaustion shows low CPU (~10%) with high latency as all threads block on I/O.
- **Key details / Trade-offs:**
  - **Memory Leaks:** Unbounded in-memory caches (no max size/TTL), unremoved event listeners, unclosed streams. *Debug:* Heap dump (`--inspect`, `jmap`) -> find retained object references.
  - **Thread Pool Exhaustion:** All 200 threads waiting on a slow downstream with no timeouts. *Debug:* Thread dump (`jstack`) showing threads in `WAITING`/`TIMED_WAITING` -> add timeouts, bulkheads, bounded queues, or non-blocking I/O.
- **Interview tip:** Remember the diagnostic signature: **Rising heap floor after GC = Memory Leak**; **Low CPU + High Latency = Blocked Threads/Connections**.

### 96. Senior LLD: Payment Gateway & Idempotent Ledger
- **Simple explanation:** Design a resilient payment gateway supporting multiple PSPs, idempotency, state machines, and double-entry ledger reconciliation.
- **Key details / Trade-offs:**
  - **Core Entities:** `PaymentIntent` (`CREATED -> PENDING -> SUCCEEDED / FAILED / REFUNDED`), `PaymentProvider` interface (`StripeAdapter`, `RazorpayAdapter`), `LedgerEntry` (immutable double-entry debit/credit), `IdempotencyStore`.
  - **Resilience:** Circuit breaker + fallback PSP routing, webhook signature verification, async reconciliation cron job comparing internal ledger vs. PSP settlement reports.
- **Interview tip:** Emphasize **immutable double-entry accounting** (never `UPDATE balance = balance - 100` without an audit ledger row) and strict state transitions.

### 97. Senior LLD: Load Balancer & Circuit Breaker
- **Simple explanation:** Implement a thread-safe Load Balancer with dynamic health checks and a Circuit Breaker state machine with sliding-window failure tracking.
- **Key details / Trade-offs:**
  - **Load Balancer:** `ServerPool` (thread-safe list), `RoutingStrategy` (`RoundRobin`, `Weighted`, `LeastConnections`), background `HealthChecker` thread removing/restoring unhealthy nodes.
  - **Circuit Breaker:** `CircuitBreakerState` (`Closed`, `Open`, `HalfOpen`), ring buffer / sliding window tracking last `N` calls or `T` seconds, `AtomicInteger` counters for thread-safe state transitions without heavy locking.
- **Interview tip:** In `Half-Open`, use an atomic lock/counter so only `K` probe requests pass through—otherwise a flood of concurrent requests hits the recovering service at once.

### 98. Senior LLD: Inventory / Order Management System (OMS)
- **Simple explanation:** Coordinate inventory reservation, payment, and order confirmation under high concurrency with TTL-based holds and compensating rollbacks.
- **Key details / Trade-offs:**
  - **Two-step Reservation:** `AVAILABLE -> RESERVED` (with 10-min TTL) -> `SOLD` on payment success; background sweeper or Redis key-expiry event releases abandoned reservations.
  - **Concurrency:** Atomic conditional update (`UPDATE inventory SET available = available - ? WHERE sku = ? AND available >= ?`) or Redis Lua script for flash-sale SKUs.
- **Interview tip:** Never deduct inventory only *after* payment—reserve it with a short TTL *before* payment so two users don't pay for the last item.

### 99. Senior LLD: In-Memory Message Broker (Pub/Sub + Consumer Groups)
- **Simple explanation:** Model topics, partitioned queues, subscriber offsets, acknowledgements, retries, and backpressure in code.
- **Key details / Trade-offs:**
  - **Core Entities:** `Broker`, `Topic`, `Partition` (bounded `BlockingQueue` or append-only ring buffer), `ConsumerGroup` (tracks committed offset per partition), `DeadLetterQueue`.
  - **Mechanics:** Partition assignment to consumers, visibility timeout for un-ACKed messages, retry counter -> move to DLQ after `maxRetries`.
- **Interview tip:** Bounding the queue capacity (`ArrayBlockingQueue`) is how you enforce **backpressure** so fast producers don't OOM the broker.

### 100. Senior Judgment: "Your Design Is Overengineered" & "99.9% vs. 99.99%"
- **Simple explanation:** Senior engineers justify every component against actual requirements and business ROI, stripping unnecessary distributed complexity when simpler tools suffice.
- **Key details / Trade-offs:**
  - **De-engineering:** If traffic is 100 RPS, remove Kafka, sharding, and multi-region active-active; use a Modular Monolith + Managed Postgres + Redis.
  - **99.9% -> 99.99% (3x cost):** Calculate the business cost of ~8 hours/year vs. ~52 mins/year downtime. Justified for payments/healthcare; not justified for an internal dashboard.
  - **Hidden SPOFs:** Even with redundant app/DB nodes, check shared dependencies: **DNS, TLS cert expiry, IAM/Auth provider, Terraform/CI-CD, or a bad config push** that hits all regions at once.
- **Interview tip:** Always ask: *"What is the simplest architecture that meets today's NFRs with a clean path to evolve later?"*

---

### High-Level System Design (HLD) Case Studies (101–116)

### 101. The 45-Minute HLD Interview Framework
- **Simple explanation:** Structure every HLD round into 5 disciplined phases so you drive the conversation and leave time for deep dives.
- **Key details / Trade-offs:**
  1. **Requirements (5 min):** Clarify Functional (3–4 core features) & Non-Functional (scale, latency, consistency vs. availability).
  2. **Estimation (3 min):** DAU -> Avg/Peak RPS, Read:Write ratio, Storage/Bandwidth.
  3. **Core Entities & APIs (5 min):** Key tables/models + REST/gRPC/WebSocket endpoints.
  4. **High-Level Design (12 min):** End-to-end diagram (Client -> CDN/LB -> Services -> DB/Cache/Queue).
  5. **Deep Dives & Bottlenecks (15–20 min):** Sharding, caching, fan-out, concurrency, failure modes, monitoring.
- **Interview tip:** Never jump straight into drawing boxes—clarifying whether the system is read-heavy or write-heavy in minute 2 dictates your entire database and cache design.

### 102. Design a Distributed Unique ID Generator (Snowflake)
- **Simple explanation:** Generate 64-bit, roughly time-ordered, globally unique IDs across hundreds of servers without a central database bottleneck.
- **Key details / Trade-offs:**
  - **Snowflake Bit Layout (64 bits):** `1 bit` (unused sign) + `41 bits` (timestamp in ms, ~69 years) + `10 bits` (datacenter + worker ID, 1,024 nodes) + `12 bits` (sequence number, 4,096 IDs/ms per node).
  - **Pros:** Fit in `BIGINT`, B-tree index friendly (monotonically increasing), zero DB coordination per ID.
  - **Trap:** Clock skew moving backward can generate duplicate IDs—wait out small backward drifts or fail/alert on large drifts.
- **Interview tip:** Compare Snowflake against UUIDv4 (128-bit random—causes B-tree page splits and fragmentation) and DB auto-increment (single point of failure).

### 103. Design a URL Shortener (TinyURL / Bitly) & Pastebin
- **Simple explanation:** Map a long URL (or text paste) to a unique 7-character Base62 short code, optimized for 100:1 read-heavy redirects with low latency.
- **Key details / Trade-offs:**
  - **Short Code Generation:** `Base62(Snowflake_ID)` or pre-generated Key Generation Service (KGS) ranges—avoids hash collisions. (`62^7 ≈ 3.5 trillion` URLs).
  - **Redirect Status:** `301 Moved Permanently` (browser caches, less server load, loses click analytics) vs. `302 Found` (hits server every time, enables analytics).
  - **Scaling:** Redis cache for hot 20% URLs (80/20 rule), NoSQL/sharded DB by `short_code`, async Kafka pipeline for click analytics.
  - **Pastebin Delta:** Store large text in S3, metadata + TTL expiry in DB, sanitize output against XSS.
- **Interview tip:** Explain the `301` vs. `302` trade-off unprompted—it's a classic URL shortener litmus test.

### 104. Design a Real-Time Chat System (WhatsApp / Slack)
- **Simple explanation:** Maintain persistent WebSocket connections to stateful Chat Gateways backed by Redis presence, sharded message storage, and push notifications for offline users.
- **Key details / Trade-offs:**
  - **1:1 Flow:** `Client A -> WS Gateway 1 -> Chat Service -> Persist (Cassandra, partitioned by chat_id + message_id) -> Lookup User B's WS Gateway in Redis -> Push via WS Gateway 2` (or FCM/APNs if offline).
  - **Group Chat:** Fan-out via Message Queue to online group members (works well for small/medium groups like WhatsApp); pull-on-open for huge channels.
  - **Presence & Typing:** Ephemeral heartbeats in Redis with short TTL (`30s`)—don't write typing/online status to the main DB.
  - **Ordering & Deduplication:** Client-generated `client_msg_id` for idempotency + server-assigned sequence/Snowflake ID per `chat_id`.
- **Interview tip:** Clearly separate **media upload** (direct to S3 via presigned URL, send URL in message) from **text messaging** (lightweight WebSocket frames).

### 105. Design a Scalable Notification System
- **Simple explanation:** Decouple notification triggers from multi-channel delivery (Push, Email, SMS, In-App) using priority queues, rate limiters, and retry/DLQ pipelines.
- **Key details / Trade-offs:**
  - **Architecture:** `Producers -> Notification Service (checks user preferences, dedup, templates) -> Priority Kafka/SQS Topics (OTP/Critical vs. Marketing) -> Channel Workers -> FCM/APNs/SES/Twilio`.
  - **Reliability:** Idempotency key per notification prevents duplicate SMS/emails; exponential backoff + DLQ for provider outages; fallback SMS provider if primary fails.
  - **Strict Per-User Ordering:** Partition Kafka topic by `user_id` if order matters.
- **Interview tip:** Always separate **critical/transactional** queues (OTPs, fraud alerts) from **bulk/marketing** queues so a 10M-email campaign never delays an OTP.

### 106. Design a Social Media News Feed (Instagram / X)
- **Simple explanation:** Use a hybrid fan-out architecture: push posts to followers' Redis feed caches for normal users, and pull/merge at read time for celebrities with millions of followers.
- **Key details / Trade-offs:**
  - **Fan-out on Write (Push):** Fast `O(1)` feed reads from Redis (`ZSET` of `post_id`s); terrible write amplification for a celebrity with 20M followers.
  - **Fan-out on Read (Pull):** Zero write amplification; slow reads (must query and merge N followed users' posts).
  - **Hybrid Solution:** Push for regular users (`< 10k` followers); pull & merge top-K celebrity posts at read time + ML ranking service.
  - **Media:** Images/Reels stored in S3, resized async via workers, served via CDN.
- **Interview tip:** The **Celebrity Fan-Out Hybrid** is the centerpiece of any news feed interview—draw both paths clearly.

### 107. Design a Ticket Booking System (BookMyShow / IRCTC Tatkal)
- **Simple explanation:** Handle massive read spikes and strict seat concurrency using a virtual waiting room, short-TTL Redis/DB seat locks, and idempotent payment confirmation.
- **Key details / Trade-offs:**
  - **Preventing Double-Booking:** `AVAILABLE -> LOCKED (10-min TTL) -> BOOKED`. Enforce atomicity via DB `SELECT ... FOR UPDATE` (or conditional `UPDATE WHERE status='AVAILABLE'`) or Redis distributed lock + DB transaction as source of truth.
  - **Extreme Spike (10 AM Tatkal):** **Virtual Waiting Room / Queue** + rate limiting at API Gateway + heavy CDN/Redis caching for read-only seat maps.
  - **Expiry:** If payment fails or 10-min TTL expires, seat returns to `AVAILABLE`.
- **Interview tip:** Emphasize that **"the last seat is never sold twice"**—Redis locks can expire, so the final `COMMIT` in the relational DB must still atomically verify seat state.

### 108. Design a Payment System / UPI & Digital Wallet
- **Simple explanation:** Design a strongly consistent, idempotent financial pipeline backed by an immutable double-entry ledger, PSP routing, and async reconciliation.
- **Key details / Trade-offs:**
  - **UPI / VPA Resolution:** Payment app queries NPCI/central switch or PSP directory to resolve `user@okaxis` -> bank account + IFSC without accessing another app's DB directly.
  - **Correctness:** Mandatory `Idempotency-Key` on every charge; **Double-Entry Ledger** (`debit` + `credit` rows in one ACID transaction); **Saga / Outbox** for async notifications.
  - **Contradictory States:** Use a strict finite state machine (`INITIATED -> PENDING -> SUCCESS/FAILED`) where terminal states cannot be overwritten by delayed callbacks; run T+1 **reconciliation** jobs.
- **Interview tip:** Never mutate a balance column without writing an immutable ledger entry—auditors and reconciliation depend on it.

### 109. Design a Ride-Hailing Service (Uber / Ola)
- **Simple explanation:** Continuously ingest driver GPS locations into a spatial index (Geohash / H3 / Quadtree) to match riders with nearby drivers in sub-second latency.
- **Key details / Trade-offs:**
  - **Location Updates:** Drivers send GPS every 3–5s -> Location Service updates **Redis Geo / H3 hexagonal grid** in memory (ephemeral, high write throughput; only persist trip breadcrumbs to Cassandra/S3).
  - **Matching:** Query rider's H3 cell + 8 neighbors -> filter available drivers -> lock candidate driver (`5s` offer TTL) -> send push/WS offer; retry next driver if declined.
  - **Dynamic Pricing:** Track supply/demand ratio per H3 cell in real time (Kafka + Flink).
- **Interview tip:** Mention **Uber H3 (hexagons)** or **Geohash** and note that hexagons avoid the distance distortion of square grids at corners.

### 110. Design a Video Streaming Platform (YouTube / Netflix)
- **Simple explanation:** Transcode uploaded videos asynchronously into multiple bitrates and small chunks (`HLS`/`DASH`), then serve them globally via CDN using Adaptive Bitrate Streaming (ABR).
- **Key details / Trade-offs:**
  - **Upload & Transcoding:** Direct upload to S3 -> Kafka job -> DAG workers split video into GOPs, encode `240p/480p/720p/1080p/4K` + thumbnails + audio -> store chunks in S3.
  - **Streaming (ABR):** Client downloads `.m3u8`/MPD manifest and dynamically fetches `2–6s` chunks matching current bandwidth.
  - **Netflix vs. YouTube:** Netflix optimizes curated catalog + Open Connect ISP edge appliances + DRM; YouTube optimizes massive UGC upload pipeline + search/comments + watch-time recommendations.
- **Interview tip:** Explain *why* videos are split into `2–6s` chunks—it lets the player switch resolution mid-stream without rebuffering and maximizes CDN edge cache hits.

### 111. Design a Cloud File Storage & Sync Service (Google Drive / Dropbox)
- **Simple explanation:** Split files into deduplicated, content-hashed chunks uploaded directly to S3, while syncing metadata and version history across devices via a Notification/Sync service.
- **Key details / Trade-offs:**
  - **Chunking & Delta Sync:** Split files into fixed/content-defined chunks (`4 MB`), hash each (`SHA-256`). Only upload changed chunks (huge bandwidth savings).
  - **Metadata DB:** Relational DB (Postgres/MySQL) for ACID folder hierarchy, file versions, and ACL sharing permissions.
  - **Sync:** Long polling / WebSockets notify other devices of metadata changes so they pull only missing chunks.
- **Interview tip:** Highlight **block-level delta sync + content hashing**—that's what makes editing a 100 MB file upload only 4 MB.

### 112. Design Search Autocomplete & Full-Text Search
- **Simple explanation:** Serve sub-50ms typeahead suggestions using a precomputed Trie/prefix cache ranked by query popularity, and power full-text search with an inverted index (Elasticsearch).
- **Key details / Trade-offs:**
  - **Autocomplete:** Store top-`K` (e.g., 10) queries at *every* Trie prefix node for `O(1)` lookup; update Trie offline via Kafka + Spark/Flink popularity aggregation (never update on every keystroke).
  - **Client Optimizations:** Debounce typing (`150–200ms`), client-side caching, CDN caching for common prefixes.
  - **Full-Text Search:** Tokenization, stemming, **Inverted Index** (`term -> [doc_ids]`), ranked with **BM25** + fuzzy matching (Levenshtein/n-grams).
- **Interview tip:** Precomputing top-`K` results at each Trie node turns an expensive tree traversal into a single key lookup.

### 113. Design a Web Crawler & Distributed Job Scheduler
- **Simple explanation:** A Web Crawler schedules URLs politely from a prioritized URL Frontier, while a Distributed Job Scheduler reliably triggers cron/one-off tasks across worker pools.
- **Key details / Trade-offs:**
  - **Web Crawler:** `URL Frontier` (priority queue + per-domain politeness queue so you don't DDoS one host) -> `HTML Fetcher` (DNS cache, `robots.txt` check) -> `Content Dedup` (SimHash / Bloom Filter for URLs) -> `Indexer`.
  - **Job Scheduler:** Persistent DB (`jobs`, `next_run_at`, `status`) -> Leader/Partitioned Scheduler polls due jobs -> pushes to Kafka/SQS -> Idempotent Workers execute with heartbeats/leases + retries + DLQ.
- **Interview tip:** For the Crawler, always mention **politeness (per-domain rate limiting)** and **trap detection** (infinite calendar/URL loops).

### 114. Design a Collaborative Document Editor (Google Docs)
- **Simple explanation:** Synchronize concurrent character edits in real time over WebSockets using Operational Transformation (OT) or CRDTs so all users converge to the exact same document.
- **Key details / Trade-offs:**
  - **OT (Operational Transformation):** Central server transforms incoming operations against concurrent edits; requires a central authority, mature (Google Docs).
  - **CRDT (Conflict-Free Replicated Data Types):** Mathematically guaranteed convergence without a central coordinator; supports offline-first editing (Figma, Notion), slightly higher metadata overhead.
  - **Persistence:** Append operations to an edit log in memory/Redis, periodically compact into snapshots in S3/DB.
- **Interview tip:** Contrast OT (needs central server for ordering) with CRDTs (decentralized, great for offline sync).

### 115. Design a Real-Time Analytics / Top-K Trending Pipeline
- **Simple explanation:** Ingest millions of click/view events per second into Kafka, aggregate tumbling/sliding windows in Flink, and serve Top-K or dashboards from Redis/ClickHouse.
- **Key details / Trade-offs:**
  - **Lambda vs. Kappa Architecture:** Kappa simplifies to a single streaming pipeline (`Kafka -> Flink -> ClickHouse/Druid`) instead of maintaining separate batch + stream codebases.
  - **Approximate Counting:** Use **Count-Min Sketch** or **HyperLogLog** (unique visitors) when exact counts across billions of keys would blow up RAM.
- **Interview tip:** Mention **HyperLogLog** (12 KB per key for ~0.8% error unique counts) and **Count-Min Sketch** for Top-K heavy hitters.

### 116. Multi-Region Active-Active & Disaster Recovery (RPO / RTO)
- **Simple explanation:** Multi-region architectures route users to the nearest region via Geo-DNS/Anycast and plan failover targets using RPO (max data loss) and RTO (max downtime).
- **Key details / Trade-offs:**
  - **RPO vs. RTO:** `RPO = 0` requires synchronous cross-region writes (high latency); `RPO = seconds/minutes` uses async replication. `RTO = seconds` requires hot Active-Active or warm standby.
  - **Conflict Resolution (Active-Active DBs):** Regional pinning (shard users by home region), CRDTs, or globally distributed consensus DBs (CockroachDB, Google Spanner).
  - **Chaos Engineering:** Regularly run failover drills and fault injection (Chaos Monkey, Gremlin) to verify DR actually works.
- **Interview tip:** Pinning each user's writes to their home region while replicating globally gives you low latency *and* avoids multi-region write conflicts.

---

## 📅 6-Week Practice Plan

**Daily cadence:**
- **Weekdays (~1 hr/day):** Study 2 core topics. You are "Done" when you can state **what it is in 1 sentence**, **when to use it**, and **what it costs (trade-off)**.
- **Weekends (2 × 45 min):** Run 1–2 HLD/LLD designs out loud with a 45-min timer (`requirements -> estimation -> entities/API -> HLD -> deep dives`), then compare against a reference and study any weak deep dive the next day.

| Week | Focus Topics | Weekend Practice Designs | "Done When" Milestone |
|---|---|---|---|
| **Week 1** | HLD Framework, Estimation, Backend Architecture, API Design (REST/gRPC/Rate Limiting) | URL Shortener | You can run the full 45-min round out loud smoothly |
| **Week 2** | Databases (SQL/NoSQL, Indexing, Transactions, Locking, Replication, Sharding) | URL Shortener (deep dive); Google Drive | You can explain how to scale a DB, step by step, in order |
| **Week 3** | Caching (Redis, Strategies, Stampede, CDN), Distributed Systems (CAP, Consistent Hashing) | Instagram Feed; YouTube Streaming | Every cache in your diagram has a TTL and a stale-data answer |
| **Week 4** | Message Queues (Kafka/RabbitMQ, Outbox, Saga), Performance & Reliability (Circuit Breaker, Retries) | Notification System; WhatsApp Chat | A duplicate message or retry storm does zero harm |
| **Week 5** | Auth & Security (JWT/OAuth/RBAC/TLS), Observability (Logs/Metrics/Traces, SLOs), Deployments | Ticket Booking (BookMyShow/IRCTC); Payment System (UPI); Rate Limiter | The last seat is never sold twice and no user is double-charged |
| **Week 6** | Revise weak areas + LLD (LRU Cache, Parking Lot, Elevator, Payment Gateway) | Uber Ride Matching + 1 timed mock | Two full timed mocks finished within 45 min each |


---

## 📚 System Design Deep-Dive Reference (Chapter Links)

> Full chapter-by-chapter notes & diagrams: [system-design-notes (GitHub)](https://github.com/liquidslr/system-design-notes) · [Readable Web Notes](https://pagefy.io/system-design/system-design-interview-by-alex-xu)

| # | Topic / Chapter | Link |
|---|---|---|
| 1 | Scale From Zero To Millions Of Users | [Chapter 1](https://github.com/liquidslr/system-design-notes/tree/main/01.%20Scaling/) |
| 2 | Back-of-the-Envelope Estimation | [Chapter 2](https://github.com/liquidslr/system-design-notes/tree/main/02.%20Back%20Of%20the%20Envelope%20Estimation/) |
| 3 | A Framework For System Design Interviews | [Chapter 3](https://github.com/liquidslr/system-design-notes/tree/main/03.%20System%20Design%20Framework/) |
| 4 | Design A Rate Limiter | [Chapter 4](https://github.com/liquidslr/system-design-notes/tree/main/04.%20Rate%20Limiter/) |
| 5 | Design Consistent Hashing | [Chapter 5](https://github.com/liquidslr/system-design-notes/tree/main/05.%20Consistent%20Hashing/) |
| 6 | Design A Key-Value Store | [Chapter 6](https://github.com/liquidslr/system-design-notes/tree/main/06.%20Key-Value%20Store/) |
| 7 | Design A Unique ID Generator In Distributed Systems | [Chapter 7](https://github.com/liquidslr/system-design-notes/tree/main/07.%20Unique-Id%20Generator/) |
| 8 | Design A URL Shortener | [Chapter 8](https://github.com/liquidslr/system-design-notes/tree/main/08.%20URL%20Shortener/) |
| 9 | Design A Web Crawler | [Chapter 9](https://github.com/liquidslr/system-design-notes/tree/main/09.%20Web%20Crawler/) |
| 10 | Design A Notification System | [Chapter 10](https://github.com/liquidslr/system-design-notes/tree/main/10.%20Notification%20System/) |
| 11 | Design A News Feed System | [Chapter 11](https://github.com/liquidslr/system-design-notes/tree/main/11.%20News%20Feed%20System/) |
| 12 | Design A Chat System | [Chapter 12](https://github.com/liquidslr/system-design-notes/tree/main/12.%20Chat%20System/) |
| 13 | Design A Search Autocomplete System | [Chapter 13](https://github.com/liquidslr/system-design-notes/tree/main/13.%20Search%20Autocomplete/) |
| 14 | Design YouTube | [Chapter 14](https://github.com/liquidslr/system-design-notes/tree/main/14.%20Youtube/) |
| 15 | Design Google Drive | [Chapter 15](https://github.com/liquidslr/system-design-notes/tree/main/15.%20Google%20Drive/) |
| 16 | Proximity Service | [Chapter 16](https://github.com/liquidslr/system-design-notes/tree/main/16.%20Proximity%20Service/) |
| 17 | Nearby Friends | [Chapter 17](https://github.com/liquidslr/system-design-notes/tree/main/17.%20Nearby%20Friends/) |
| 18 | Design Google Maps | [Chapter 18](https://github.com/liquidslr/system-design-notes/tree/main/18.%20Google%20Maps/) |
| 19 | Distributed Message Queue | [Chapter 19](https://github.com/liquidslr/system-design-notes/tree/main/19.%20Distributed%20Message%20Queue/) |
| 20 | Metrics Monitoring and Alerting System | [Chapter 20](https://github.com/liquidslr/system-design-notes/tree/main/20.%20Metrics%20Monitoring%20and%20Alerting%20System/) |
| 21 | Ad Click Event Aggregation | [Chapter 21](https://github.com/liquidslr/system-design-notes/tree/main/21.%20Ad%20Click%20Event%20Aggregation/) |
| 22 | Hotel Reservation System | [Chapter 22](https://github.com/liquidslr/system-design-notes/tree/main/22.%20Hotel%20Reservation%20System/) |
| 23 | Distributed Email Service | [Chapter 23](https://github.com/liquidslr/system-design-notes/tree/main/23.%20Distributed%20Email%20Service/) |
| 24 | S3-like Object Storage | [Chapter 24](https://github.com/liquidslr/system-design-notes/tree/main/24.%20S3-like%20Object%20Storage/) |
| 25 | Real-time Gaming Leaderboard | [Chapter 25](https://github.com/liquidslr/system-design-notes/tree/main/25.%20Real-time%20Gaming%20Leaderboard/) |
| 26 | Payment System | [Chapter 26](https://github.com/liquidslr/system-design-notes/tree/main/26.%20Payment%20System/) |
| 27 | Digital Wallet | [Chapter 27](https://github.com/liquidslr/system-design-notes/tree/main/27.%20%20Digital%20Wallet/) |
| 28 | Stock Exchange | [Chapter 28](https://github.com/liquidslr/system-design-notes/tree/main/28.%20Stock%20Exchange/) |
