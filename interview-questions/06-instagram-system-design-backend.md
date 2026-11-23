# System Design & Backend Engineering — Cleaned Interview Questions & Notes

# System Design & Backend Engineering Interview Notes

## 1. System Design Question Bank — Part I: Scaling Your Backend

- **Q1.** Your backend API must handle 1 million requests per second. How would you design it?
- **Q2.** Service A depends on B, C, and D. They auto-scale and their IPs keep changing. Why doesn't your system break?
- **Q3.** Your database handles 1 million reads and writes. Both are slow, and scaling is not the answer. How do you fix this?
- **Q4.** Two microservices need to communicate. What are your options, and how do you decide?
- **Q5.** Your API is returning 1 million records. How do you design pagination?
- **Q6.** Your monolith was fast. You migrated to microservices with the same traffic and performance crashed. What actually broke it?
- **Q7.** You sharded your database by User ID for 500M records. One celebrity joins and one shard gets overloaded. How do you fix it without downtime?
- **Q8.** 100 million users refresh cricket scores simultaneously. Your database gets 100 million hits in 1 second. How does your system survive?
- **Q9.** Two users generate a TinyURL at the same time and both get the same short code. How do you prevent this?
- **Q10.** Your autocomplete API responds in 600ms while 10 million users are typing simultaneously. How do you fix it?
- **Q11.** IRCTC struggles during Tatkal booking at 10 AM while other large platforms handle massive traffic spikes. What is your system missing?
- **Q12.** You have 10 servers behind a load balancer. One is at 95% CPU while the other 9 are almost idle. Why is traffic so uneven?
- **Q13.** Server A crashes and traffic automatically moves to B. B crashes, then another server fails. What could be causing the entire system to fail?
- **Q14.** Redis is unavailable for 30 seconds. When it returns, 1 million requests hit the DB in 5 seconds. How do you prevent this?
- **Q15.** You designed an LRU cache on 3 servers, but users can be routed to different servers randomly. Is your cache still effective?
- **Q16.** Your backend depends on multiple third-party services (payments, email, maps). One of them is slow or down. How do you handle this?
- **Q17.** You need to serve both real-time and analytical data at the same time. How would you design the architecture?
- **Q18.** You have a global application with users across the world who complain about high latency. How would you design it for low latency globally?
- **Q19.** Your system needs to support file uploads (photos, videos, docs) for millions of users. How would you design it?
- **Q20.** You need to send 100 million notification emails within 1 hour. How would you design this system?
- **Q21.** Your application needs to support real-time chat for millions of users. How would you design it?
- **Q22.** You have a search feature that must return results in `< 100ms` for millions of users. How would you design it?
- **Q23.** Your recommendation system needs to handle millions of users with real-time updates. How would you design it?
- **Q24.** You need to generate reports (large datasets) for millions of users without affecting the main system performance. How would you design it?
- **Q25.** Your system stores activity logs for 1 billion users. The data grows rapidly and queries are getting slower. How would you design this?
- **Q26.** You need to generate unique IDs for 1 billion records across multiple servers without a central database. How would you design this?
- **Q27.** Your system needs to process 10 million events per second (clicks, payments, messages) in real time. How would you design it?
- **Q28.** Your backend services are deployed across multiple regions. Users should be able to access the application with low latency from anywhere in the world. How would you design it?
- **Q29.** You need to run batch jobs (e.g., generating reports, sending emails) for millions of users without affecting the main application. How would you design this?
- **Q30.** Your system handles both read- and write-heavy workloads with unpredictable spikes. How would you design a scalable and reliable architecture?

---

## 2. System Design Question Bank — Part II

### Microservices & APIs
*(Note: Questions on cascading server failures, Redis cache stampede on recovery, and per-server LRU cache effectiveness from Part I are deduplicated above as Q13–Q15.)*

- **Q1.** Netflix has 300 million users. Every watch event must update recommendations. How does Netflix actually do this?
- **Q2.** You send money from PhonePe to Google Pay. PhonePe has no access to Google Pay's database. How does PhonePe verify your UPI ID?
- **Q3.** Your API request touches 20 microservices. One fails somewhere in the chain, and logs are scattered across all 20 services. How do you trace exactly where it broke?

### Data Consistency & Replication

- **Q4.** Two users edit the same document simultaneously and one update overwrites the other. How do you prevent data loss?
- **Q5.** GitHub shows "This branch is 17 commits behind main" in a repo with millions of commits. How does Git calculate this instantly?
- **Q6.** A critical billing job runs at midnight. The server crashes at 12:15 AM. After recovery, the job runs again and 1,000 customers are charged twice. How do you prevent this?
- **Q7.** A user receives "Payment succeeded." Five minutes later, they receive "Payment failed." How do distributed systems prevent contradictory states?
- **Q8.** Service A generates a JWT, Service B validates it, and Service C logs user actions. A network partition occurs and the same token is accepted by B but rejected by C. How do you ensure consistent JWT validation?
- **Q9.** You designed a shopping cart service where users add items, but the cart disappears after an hour. How do you design a reliable, persistent shopping cart service that scales?

### System Design Patterns

- **Q10.** Your app is live in 100 countries. Users expect sub-100ms latency, but your data is stored in one US data center. How do you design for this?
- **Q11.** You are designing a system like Uber and need to show nearby drivers on a map. How do you efficiently query and update location data?
- **Q12.** You need to implement a rate limiter for your public API where users have different tiers such as free and pro. How do you design it to be accurate and scalable?
- **Q13.** Your backend uses a SQL database. Heavy reporting queries lock tables and slow down user requests. How do you separate OLTP and OLAP workloads?
- **Q14.** A user clicks "Place Order," triggering inventory check, payment, email, and shipping. How do you ensure all steps complete or none do?
- **Q15.** You are building a feed for a social media app like Instagram. How do you generate and deliver the feed efficiently?

### Advanced Topics & Real-World Scenarios

- **Q16.** Your system processes 10 terabytes of data every day and requires real-time analytics. How do you design a Big Data pipeline?
- **Q17.** You are designing a multiplayer game like Ludo and need real-time state synchronization between thousands of players. How do you do this?
- **Q18.** You are designing a real-time chat application where users want to know who is online and typing. How do you implement presence?
- **Q19.** Your public-facing API is under a DDoS attack while normal traffic continues. How do you protect your backend infrastructure?
- **Q20.** Design a CDN. How would you cache static assets globally to reduce latency for end users?
- **Q21.** What is the CAP Theorem? How do you choose between Consistency and Availability during a network partition?
- **Q22.** You are designing a notification system for push notifications. How do you ensure messages are delivered reliably/exactly once, even in the face of failures?
- **Q23.** Design a password reset feature. How do you handle the entire flow securely, from request to link generation, expiration, and password update?
- **Q24.** What is a Reverse Proxy, and what problems does it solve in a microservices architecture? How does it differ from a Load Balancer?
- **Q25.** Design a system for handling long-running background tasks such as video processing. How do you ensure tasks are processed reliably and efficiently under heavy load?

---

## 3. Low-Level System Design (LLD) Interview Questions

### SDE-1

- **Q1. Design a Parking Lot:** Design a multi-level parking lot with different vehicle types, parking spots, entry tickets, and fee calculation.
- **Q2. Design a Vending Machine:** Model product selection, payments, inventory, change calculation, and states such as idle, dispensing, and out of stock.
- **Q3. Design an Elevator System:** Handle multiple elevators, floor requests, direction, capacity, and elevator assignment.
- **Q4. Design an ATM:** Model card authentication, PIN validation, cash dispensing, balance inquiry, transaction states, and cash inventory.
- **Q5. Implement an LRU Cache:** Design a cache with `get` and `put` operations in `O(1)` average time, including eviction when capacity is reached.

### SDE-2

- **Q6. Design a Logging Framework:** Support log levels, multiple outputs, formatting, file rotation, and asynchronous logging.
- **Q7. Design Splitwise:** Track shared expenses, equal or percentage-based splits, user balances, and settlement suggestions.
- **Q8. Design an API Rate Limiter:** Enforce configurable request limits per user or API tier while handling concurrent requests and different limiting strategies.
- **Q9. Design a Notification Service:** Deliver email, SMS, and push notifications with user preferences, retries, templates, and duplicate handling.
- **Q10. Design a Chat Application:** Support conversations, message delivery, read receipts, online presence, and offline message handling.

### SDE-3

- **Q11. Design a Payment Gateway:** Support multiple payment providers, idempotency, retries, payment state transitions, reconciliation, and failure recovery.
- **Q12. Design a Load Balancer:** Distribute requests using configurable strategies, health checks, server weights, and automatic removal of unhealthy instances.
- **Q13. Design a Circuit Breaker:** Implement closed, open, and half-open states, failure thresholds, recovery timeouts, fallbacks, and configurable policies.
- **Q14. Design an Inventory / Order Management System:** Coordinate stock reservation, payment, order confirmation, and shipping, including concurrent purchases, cancellations, and compensating actions when a step fails.
- **Q15. Design a Message Broker:** Support topics, subscriptions, multiple consumers, message ordering, acknowledgements, retries, and backpressure.

---

## 4. Production Backend & Infrastructure Concepts Checklist (111 Topics)

### APIs, Resilience & Concurrency
1. Idempotency Keys *(avoid double-charge traps)*
2. Rate Limiting
3. Reverse Proxies
4. Connection Pooling
5. N+1 Queries *(silent DB killer)*
6. Caching Strategies
7. Cache Invalidation
8. Load Balancing
9. API Gateways
10. Timeouts
11. Retries
12. Exponential Backoff
13. Circuit Breakers *(stop cascading failures)*
14. Race Conditions
15. Deadlocks
16. Memory Leaks
17. Webhooks
18. CORS
19. Secrets Management

### Databases, Distributed Systems & Messaging
20. Database Indexing *(scan vs. seek)*
21. Query Optimization
22. Read Replicas
23. Database Migrations
24. Schema Versioning
25. Optimistic Locking
26. Pessimistic Locking
27. Distributed Locks
28. Sharding
29. Partitioning
30. Replication
31. Leader Election
32. CAP Theorem *(pick two)*
33. Eventual Consistency
34. Distributed Transactions
35. Saga Pattern
36. Message Queues
37. Pub/Sub
38. Event-Driven Architecture
39. Dead Letter Queues *(poison messages)*
40. Backpressure
41. Cron Jobs

### Security & Networking
42. SQL Injection *(Bobby Tables)*
43. XSS (Cross-Site Scripting)
44. CSRF (Cross-Site Request Forgery)
45. SSRF (Server-Side Request Forgery)
46. OAuth
47. JWT Rotation *(stolen tokens)*
48. IAM (Identity and Access Management)
49. TLS
50. Encryption at Rest
51. Encryption in Transit
52. WAF (Web Application Firewall)
53. DDoS Protection
54. WebSockets
55. Server-Sent Events (SSE)
56. Long Polling
57. gRPC
58. HTTP/2 & HTTP/3
59. TCP vs UDP
60. DNS *(it's always DNS)*

### DevOps, Deployments & Runtime
61. Docker
62. Kubernetes *(YAML boss fight)*
63. Helm Charts
64. Service Discovery
65. CI/CD
66. Build Caching
67. Infrastructure as Code
68. Terraform
69. Feature Flags
70. Blue-Green Deployment
71. Canary Releases *(test on 1%)*
72. Rolling Deployments
73. Rollbacks
74. Health Checks
75. Liveness & Readiness Probes
76. Dependency Hell
77. API Versioning
78. Semantic Versioning
79. Garbage Collection
80. Thread Safety

### Scaling, Performance & Reliability
81. Autoscaling
82. Horizontal Scaling
83. Vertical Scaling
84. CDN
85. Edge Caching
86. Cost Optimization *(cloud bill shock)*
87. Cold Starts
88. Serverless Limits
89. Latency
90. Throughput
91. P99 Latency *(real user pain)*
92. Tail Latency
93. Network Partitions
94. Clock Skew
95. Multi-Region Deployment
96. Failover
97. Backups
98. Disaster Recovery
99. Chaos Engineering

### Observability & Operations
100. Logging
101. Monitoring
102. Distributed Tracing *(follow request ID)*
103. Metrics
104. Alerts
105. Observability
106. SLIs (Service Level Indicators)
107. SLOs (Service Level Objectives)
108. Error Budgets *(velocity vs. stability)*
109. Production Incidents
110. On-Call *(3:14 AM pager)*
111. Postmortems

---

## 5. System Design Interview Questions & Answers

### System Design Fundamentals

- **Q1. What is system design?**
  System design is the process of designing a scalable, reliable, efficient, and maintainable system to meet specific functional and non-functional requirements.

- **Q2. What are functional requirements?**
  Functional requirements define what the system should do—the features and functionalities (e.g., user registration, search, payment).

- **Q3. What are non-functional requirements?**
  Non-functional requirements define how the system should perform, such as scalability, availability, reliability, security, latency, and throughput.

- **Q4. What is a bottleneck?**
  A bottleneck is a component in the system that limits overall performance because it cannot handle more load, causing increased latency or reduced throughput.

- **Q5. How do you identify a bottleneck?**
  By monitoring metrics like CPU usage, memory usage, disk I/O, network latency, and database query time to find the component with the highest resource usage or slowest response time.

- **Q6. What is latency?**
  Latency is the time taken for a request to travel from the client to the server and get a response, usually measured in milliseconds (`ms`).

- **Q7. What is response time?**
  Response time is the total time taken from when a request is sent by the client to when the complete response is received.

- **Q8. What is throughput?**
  Throughput is the number of requests or operations a system can handle per second, usually measured in requests per second (RPS) or transactions per second (TPS).

- **Q9. What is load and how is it measured?**
  Load is the amount of work a system has to handle, usually measured in requests per second (RPS), transactions per second (TPS), CPU usage, memory usage, and network traffic.

### Scalability & Performance

- **Q10. What is scalability?**
  Scalability is the ability of a system to handle an increasing amount of user load or data by adding resources, without degrading performance.

- **Q11. What are the types of scaling, and how do Vertical and Horizontal scaling compare?**
  - **Vertical scaling (Scale Up):** Increase the resources of a single server (CPU, RAM, SSD).
  - **Horizontal scaling (Scale Out):** Add more servers to distribute the load.

  | Feature | Vertical Scaling (Scale Up) | Horizontal Scaling (Scale Out) |
  | :--- | :--- | :--- |
  | **Approach** | Increase resources of a single server | Add more servers to distribute load |
  | **Example** | More CPU, RAM, SSD | Add multiple machines |
  | **Cost** | Expensive (hardware limits) | More cost-efficient at scale |
  | **Limitations** | Limited by hardware | More complex (data consistency/coordination) |
  | **Downtime** | Usually requires downtime | Can be done with minimal downtime |
  | **Use Case** | Small to medium systems | Large-scale systems |

- **Q12. How can we improve system performance?**
  1. Use caching
  2. Optimize database queries
  3. Use load balancing
  4. Reduce network latency
  5. Use a CDN for static content
  6. Use asynchronous processing
  7. Scale horizontally
  8. Profile and remove bottlenecks

- **Q13. What is a CDN and how does it improve performance?**
  A CDN (Content Delivery Network) is a network of servers distributed across different locations to serve static content (images, videos, CSS, JS) from the nearest server, reducing latency and improving load time.

- **Q14. How does caching help performance, and which data is suitable for caching?**
  Caching stores frequently accessed data in a fast storage layer (like Redis or an in-memory cache) so future requests can be served quickly, reducing database load and improving response time.
  - **Suitable data:** Frequently accessed and less frequently changing data (e.g., user profiles, product details, configuration data, static pages).

- **Q15. How does asynchronous processing improve performance?**
  Asynchronous processing (using message queues like Kafka, RabbitMQ, or SQS) offloads time-consuming tasks to background workers so the main application can respond quickly.

### Availability, Reliability & Fault Tolerance

- **Q16. What is availability?**
  Availability is the percentage of time a system is up, running, and accessible to users (e.g., 99.9% availability).

- **Q17. What is reliability?**
  Reliability is the ability of a system to perform its intended functions correctly over a period of time without failures.

- **Q18. What is the difference between availability and reliability?**

  | Aspect | Availability | Reliability |
  | :--- | :--- | :--- |
  | **Meaning** | System is up and accessible | System performs correctly over time |
  | **Measured By** | Uptime percentage (e.g., 99.9%) | Mean Time Between Failures (MTBF) |
  | **Focus** | Minimize downtime | Minimize failures |
  | **Example** | Using redundant servers | Using high-quality hardware and software |

- **Q19. What is fault tolerance?**
  Fault tolerance is the ability of a system to continue operating even if some components fail, usually achieved through redundancy, replication, and automatic failover mechanisms.

- **Q20. What is high availability (HA)?**
  High availability means designing a system with minimal downtime by using redundant components, automatic failover, and health checks.

- **Q21. What is the difference between failover and fallback?**
  - **Failover:** Automatically switches traffic to a backup system when the primary system fails.
  - **Fallback:** A graceful degradation mechanism where the system provides limited functionality instead of complete failure.

- **Q22. What is redundancy, and what are common redundancy strategies?**
  Redundancy means having duplicate components or resources (e.g., multiple servers, databases, network links) to ensure high availability and fault tolerance.
  - **Strategies:**
    1. Active-active deployment
    2. Database replication
    3. Multi-region deployment
    4. Redundant network links
    5. Load balancers
    6. Automated failover
    7. Backup and disaster recovery

- **Q23. What is a single point of failure (SPOF), and how do you remove it?**
  A single point of failure is a component whose failure can bring down the entire system. Remove SPOFs by using redundant components, distributing load, replicating data, and deploying across multiple availability zones or regions.

- **Q24. Active-active vs. Active-passive deployment?**

  | Feature | Active-Active | Active-Passive |
  | :--- | :--- | :--- |
  | **Servers** | All servers handle traffic | Standby server takes traffic on failure |
  | **Cost** | Higher | Lower |
  | **Failover Time** | No downtime (automatic) | Some downtime during failover |
  | **Availability** | High availability | Moderate |
  | **Use Case** | Large-scale systems | Small to medium systems |

- **Q25. What is disaster recovery (DR)?**
  Disaster recovery is the process of restoring systems and data after a major failure or disaster (e.g., data center outage). It involves regular backups, replication, and recovery plans.

- **Q26. What are MTBF and MTTR?**
  - **MTBF (Mean Time Between Failures):** Average time between two failures.
  - **MTTR (Mean Time To Repair):** Average time to recover from a failure.

- **Q27. What is a health check?**
  A periodic check (such as an HTTP ping or TCP check) sent to verify whether a server or service instance is healthy and ready to receive traffic.

### Load Balancing & Reverse Proxies

- **Q28. What is load balancing, and why do we need it?**
  Load balancing is the process of distributing client requests across multiple servers to ensure reliability and performance.
  - **Benefits:**
    1. Distribute traffic across servers and optimize resource utilization
    2. Prevent any single server from being overloaded
    3. Improve availability and fault tolerance
    4. Enable horizontal scaling
    5. Reduce latency
    6. Support rolling deployments and maintenance

- **Q29. What are the types of load balancers?**
  1. Hardware load balancers (e.g., F5, Citrix)
  2. Software load balancers (e.g., Nginx, HAProxy)
  3. Cloud load balancers (e.g., AWS ELB, GCP Load Balancer, Azure Load Balancer)

- **Q30. Layer 4 vs. Layer 7 load balancing?**

  | Feature | Layer 4 (Transport Layer) | Layer 7 (Application Layer) |
  | :--- | :--- | :--- |
  | **Works On** | IP and Port (TCP/UDP) | HTTP/HTTPS (Application Data) |
  | **Routing Based On** | IP address and port | Headers, cookies, URL, content |
  | **Performance** | Faster | Slower (more processing) |
  | **Use Case** | General traffic, high performance | Content-based routing, advanced routing |

- **Q31. What is a reverse proxy?**
  A reverse proxy is a server that sits in front of backend servers and forwards client requests to the appropriate server. It hides backend servers from the client and can provide security, caching, load balancing, and SSL termination.

- **Q32. Load balancer vs. Reverse proxy?**

  | Feature | Load Balancer | Reverse Proxy |
  | :--- | :--- | :--- |
  | **Main Purpose** | Distribute traffic across servers | Forward requests and provide additional features |
  | **Works At** | Layer 4 or Layer 7 | Layer 7 (mostly) |
  | **Functions** | Load distribution, health checks | Load balancing, caching, security, SSL termination |
  | **Examples** | Nginx (as LB), HAProxy, AWS ELB | Nginx (as reverse proxy), Apache |

- **Q33. What are common load balancing algorithms?**
  1. Round Robin
  2. Least Connections
  3. IP Hash
  4. Weighted Round Robin
  5. Least Response Time
  6. Random

- **Q34. What is round robin load balancing?**
  Requests are distributed to servers in sequential order so each server receives an equal share of requests.

- **Q35. What is least connections load balancing?**
  The server with the fewest active connections is chosen to handle the new request.

- **Q36. What is session affinity (sticky sessions)?**
  Session affinity ensures that a client's requests are always routed to the same server based on a session ID (e.g., cookie or IP hash). It is used when servers store user sessions in local memory.

- **Q37. How does a load balancer know if a server is healthy?**
  It uses health checks to periodically send requests to the server (e.g., HTTP ping, TCP check) and marks the server as healthy or unhealthy based on the response.

- **Q38. What is SSL termination?**
  SSL termination is the process of decrypting HTTPS traffic at the load balancer or reverse proxy so backend servers receive plain HTTP traffic.

- **Q39. What is a CDN and how does it work with a load balancer?**
  A CDN serves static content from edge servers close to users, reducing latency, while a load balancer distributes dynamic requests across backend origin servers.

- **Q40. What are the benefits of using a reverse proxy?**
  Hides backend server identities, centralizes SSL termination, enables caching and compression, enforces security/rate limiting, and simplifies routing.

### Caching & Cache Strategies

- **Q41. What is caching, and why do we need it?**
  Caching stores frequently accessed data in a fast storage layer so future requests are served quickly.
  - **Why:** Reduce database load, improve response time/latency, handle high read traffic, improve overall system performance, better resource utilization, and support scalability.

- **Q42. What are the types of caching?**
  1. In-memory cache (e.g., Redis, Memcached)
  2. Distributed cache
  3. Application-level cache
  4. Browser cache
  5. CDN cache
  6. Database query cache

- **Q43. Cache vs. Database comparison?**

  | Feature | Cache (e.g., Redis) | Database (e.g., MySQL, PostgreSQL) |
  | :--- | :--- | :--- |
  | **Purpose** | Speed up access | Permanent storage |
  | **Storage Type** | In-memory | Disk-based |
  | **Speed** | Very fast (microseconds) | Slower (milliseconds) |
  | **Data Persistence** | Temporary (can be evicted) | Permanent |
  | **Use Case** | Frequently accessed data | All application data |

- **Q44. What are common caching strategies?**
  1. Cache-Aside (Lazy Loading)
  2. Read-Through Cache
  3. Write-Through Cache
  4. Write-Back (Write-Behind)
  5. Refresh-Ahead
  6. Distributed Caching

- **Q45. Explain the Cache-Aside strategy.**
  The application first checks the cache. If data is not found, it fetches from the database, stores it in the cache, and returns it to the user.

- **Q46. Explain the Read-Through strategy.**
  The application always reads from the cache. If the data is not present, the cache itself fetches from the database, stores it, and returns it.

- **Q47. Explain the Write-Through strategy.**
  Data is written to both the cache and the database at the same time, ensuring consistency at the cost of higher write latency.

- **Q48. Explain the Write-Back (Write-Behind) strategy.**
  Data is first written to the cache and later asynchronously written to the database. It provides faster writes but risks data loss if the cache fails before data is persisted to the database.

- **Q49. What are common cache eviction policies?**

  | Policy | Description |
  | :--- | :--- |
  | **LRU (Least Recently Used)** | Removes the least recently accessed data |
  | **LFU (Least Frequently Used)** | Removes the least frequently accessed data |
  | **FIFO (First In, First Out)** | Removes the oldest entries |
  | **Random** | Removes random entries |
  | **TTL (Time To Live)** | Removes data after a specific time |

- **Q50. What is cache invalidation?**
  Cache invalidation is the process of removing or updating stale data from the cache to ensure users always get the latest data.

- **Q51. What are cache consistency strategies?**
  1. TTL-based expiration
  2. Event-based invalidation (e.g., after data update)
  3. Cache versioning
  4. Write-through strategy
  5. Manual invalidation
  6. Refresh-ahead

- **Q52. What is a cache stampede problem, and how do you solve it?**
  A cache stampede happens when a large number of requests try to access a key that has just expired, causing a sudden spike of load on the database.
  - **Solution:** Use distributed locking, request coalescing, or refresh-ahead.

### Database Fundamentals & Selection

- **Q53. What is a database?**
  A database is an organized collection of data that can be easily stored, accessed, managed, and updated for efficient storage and retrieval.

- **Q54. What is a DBMS?**
  A Database Management System (DBMS) is software that helps create, manage, and interact with databases (e.g., MySQL, PostgreSQL, MongoDB, Oracle).

- **Q55. What are the types of databases?**
  1. Relational (SQL)
  2. NoSQL Database (Non-relational)
  3. In-memory Database
  4. Graph Database
  5. Time-Series Database
  6. Object-Oriented Database

- **Q56. SQL vs. NoSQL comparison?**

  | Feature | SQL (Relational) | NoSQL (Non-relational) |
  | :--- | :--- | :--- |
  | **Data Model** | Tables (rows & columns) | Key-Value, Document, Column, Graph |
  | **Schema** | Fixed schema | Flexible schema |
  | **Scaling** | Vertical scaling (primarily) | Horizontal scaling |
  | **Transactions** | Strong ACID support | Often eventual consistency |
  | **Examples** | MySQL, PostgreSQL | MongoDB, Cassandra, Redis |

- **Q57. What is a relational database?**
  A database that stores structured data in tables with a predefined schema and relationships between tables, queried using SQL (e.g., MySQL, PostgreSQL).

- **Q58. What is a NoSQL database?**
  A non-relational database designed to handle large amounts of unstructured or semi-structured data with horizontal scalability (e.g., MongoDB, Cassandra).

- **Q59. When should you use SQL vs. NoSQL?**
  - **Use SQL when:** Data is structured, complex queries and joins are needed, strong consistency is required, and ACID transactions are important.
  - **Use NoSQL when:** Data is unstructured or semi-structured, high scalability and large data volumes are required, a flexible schema is needed, or rapid development and high write load are priorities.

- **Q60. What are ACID properties?**
  1. **Atomicity:** All or nothing.
  2. **Consistency:** Data remains in a valid state before and after the transaction.
  3. **Isolation:** Concurrent transactions do not interfere with each other.
  4. **Durability:** Committed data is permanently stored even after crashes.

- **Q61. Explain different NoSQL database types with examples.**

  | Type | Description | Examples |
  | :--- | :--- | :--- |
  | **Key-Value** | Stores data as key-value pairs | Redis, DynamoDB |
  | **Document** | Stores data as JSON/BSON documents | MongoDB, CouchDB |
  | **Column-Family** | Stores data in columns/column families | Cassandra, HBase |
  | **Graph** | Stores data as nodes and edges | Neo4j, Amazon Neptune |

- **Q62. What is an index, and what are the types of indexes?**
  An index is a data structure that improves the speed of data retrieval operations by allowing faster search on columns.
  - **Types:**
    1. Primary Index
    2. Unique Index
    3. Composite Index
    4. Full-Text Index
    5. Hash Index
    6. Bitmap Index

- **Q63. What is normalization?**
  Normalization is the process of organizing database tables to reduce redundancy and improve data integrity, divided into normal forms (1NF, 2NF, 3NF, etc.).

- **Q64. What is denormalization?**
  Denormalization is the process of intentionally adding redundancy in a database to improve read performance.

### Sharding & Partitioning

- **Q65. What is sharding, and why do we need it?**
  Sharding is the technique of horizontally splitting a database into smaller, independent parts called shards, hosted on different servers.
  - **Why:** Handle large amounts of data, improve read/write performance, distribute load across multiple servers, enable horizontal scaling, avoid a single point of failure, and support high traffic.

- **Q66. Sharding vs. Replication?**

  | Feature | Sharding | Replication |
  | :--- | :--- | :--- |
  | **Purpose** | Horizontal data splitting | Data copying for high availability |
  | **Distribution** | Partitioned across multiple servers | Same data copied on multiple servers |
  | **Main Benefit** | Scalability and write/read performance | Fault tolerance and high availability |
  | **Example** | User-based shards | Primary and read replicas |

- **Q67. What is partitioning?**
  Partitioning is the process of dividing a large table into smaller, more manageable pieces called partitions. It can be horizontal (rows) or vertical (columns).

- **Q68. Partitioning vs. Sharding?**

  | Feature | Partitioning | Sharding |
  | :--- | :--- | :--- |
  | **Scope** | Typically within a single database | Across multiple databases or servers |
  | **Purpose** | Manage large tables | Scale large datasets |
  | **Implementation** | Logical division | Physical division |
  | **Complexity** | Lower | Higher |
  | **Use Case** | Large table optimization | High-scale distributed systems |

- **Q69. What are the types of partitioning?**
  1. Horizontal partitioning (row-based)
  2. Vertical partitioning (column-based)
  3. Range partitioning (based on value range)
  4. Hash partitioning (based on hash of key)
  5. List partitioning (based on predefined values)
  6. Composite partitioning (combination of methods)

- **Q70. What are the types of sharding?**
  1. **Range-based sharding:** Data is divided into ranges based on a shard key (e.g., User IDs 1–1000 on Shard 1, 1001–2000 on Shard 2).
  2. **Hash-based sharding:** A hash function is applied to the shard key to determine which shard stores the data, providing even distribution.
  3. **Directory-based sharding:** A separate directory service or lookup table keeps track of which shard stores which data.

- **Q71. What is a shard key, and how do you choose a good one?**
  A shard key is a field or set of fields used to determine which shard stores a particular record.
  - **Criteria:**
    1. High cardinality
    2. Even data distribution
    3. Avoid frequently changing values
    4. Match query patterns
    5. Avoid causing hotspots
    6. Keep it simple

- **Q72. What is data skew, and how do you handle it?**
  Data skew happens when some shards receive significantly more data or traffic than others, leading to uneven load and performance issues.
  - **Solutions:**
    1. Choose a better shard key
    2. Use hashing
    3. Monitor distribution and rebalance
    4. Split hot shards
    5. Use adaptive sharding
    6. Combine multiple keys

### Replication & Consistency

- **Q73. What is replication, and why do we need it?**
  Replication is the process of maintaining multiple copies of the same data across different servers or data centers.
  - **Why:** High availability, fault tolerance, better read performance, disaster recovery, handling high read traffic, and reducing latency by serving users from the nearest region.

- **Q74. What are the types of replication?**
  1. Synchronous replication
  2. Asynchronous replication
  3. Semi-synchronous replication
  4. Master-slave (Primary-replica) replication
  5. Multi-master replication
  6. Multi-region replication

- **Q75. Synchronous vs. Asynchronous replication?**

  | Feature | Synchronous | Asynchronous |
  | :--- | :--- | :--- |
  | **Write Behavior** | Waits for all replicas to acknowledge | Does not wait for replicas |
  | **Latency** | Higher | Lower |
  | **Consistency** | Strong consistency | Eventual consistency |
  | **Use Case** | Financial systems, critical data | Scalable systems, high throughput |

- **Q76. Master-Slave vs. Multi-Master replication?**

  | Feature | Master-Slave (Primary-Replica) | Multi-Master |
  | :--- | :--- | :--- |
  | **Write Node** | Single master | Multiple servers |
  | **Complexity** | Lower | Higher |
  | **Conflict Handling** | Not required | Required |
  | **Use Case** | Most common, simple systems | Global systems, high write availability |

- **Q77. What is a read replica?**
  A read replica is a copy of the primary database used to handle read queries, reducing load on the primary and improving read performance.

- **Q78. What is replication lag, and how do you handle it?**
  Replication lag is the delay between a write on the primary and its propagation to the replica, typically occurring in asynchronous replication.
  - **Handling strategies:**
    1. Use read-after-write on primary for critical reads
    2. Use semi-synchronous replication
    3. Monitor replication lag
    4. Route consistent reads to the primary when needed
    5. Show user-friendly messages for recent updates
    6. Use versioning or timestamps to handle stale data

- **Q79. What is data consistency, and what are the consistency models?**
  Data consistency ensures replicas have the same view of data at a given time.
  - **Models:**
    1. Strong consistency
    2. Eventual consistency
    3. Causal consistency
    4. Read-your-writes consistency
    5. Monotonic reads
    6. Monotonic writes

- **Q80. What is eventual consistency?**
  Eventual consistency means that if no new updates are made, all replicas/nodes will eventually converge to the same data.

- **Q81. Strong consistency vs. Eventual consistency?**

  | Feature | Strong Consistency | Eventual Consistency |
  | :--- | :--- | :--- |
  | **Data Visibility** | Immediate across all replicas/nodes | Takes some time to propagate |
  | **Consistency** | Always consistent | Eventually consistent |
  | **Latency** | Higher | Lower |
  | **CAP Type** | CP systems | AP systems |
  | **Use Case / Examples** | Banking, financial systems (HBase, Spanner) | Social media, notifications, analytics (Cassandra, DynamoDB) |

- **Q82. How do you achieve strong consistency?**
  Use synchronous replication, a single leader for writes, and quorum/consensus protocols.

- **Q83. What are quorum systems?**
  A quorum is the minimum number of nodes that must agree on a read or write operation to consider it successful, helping ensure consistency and fault tolerance.

### CAP Theorem & Distributed Systems

- **Q84. What is the CAP theorem?**
  The CAP theorem states that in a distributed system, it is not possible to achieve all three guarantees simultaneously—Consistency, Availability, and Partition Tolerance—so we can only guarantee any two during a network partition.

- **Q85. Explain the three components of the CAP theorem.**
  1. **Consistency:** All nodes see the same data at the same time.
  2. **Availability:** Every request receives a non-error response (success or failure) without guarantee that it contains the most recent write.
  3. **Partition Tolerance:** The system continues to operate even when there is a network partition.

- **Q86. Why can't we achieve all three CAP properties at the same time?**
  During a network partition, we must choose between consistency and availability: if we wait for nodes to sync (consistency), some requests must fail or block (sacrificing availability); if we serve requests immediately (availability), data across nodes may be inconsistent (sacrificing consistency).

- **Q87. CAP theorem trade-offs and real-world examples?**

  | System Type | Consistency | Availability | Partition Tolerance | Examples |
  | :--- | :--- | :--- | :--- | :--- |
  | **CP** | Yes | No | Yes | HBase, MongoDB (strong consistency mode), ZooKeeper |
  | **AP** | No | Yes | Yes | Cassandra, DynamoDB, CouchDB, Riak |
  | **CA** | Yes | Yes | No | Single-node databases (MySQL, PostgreSQL) — not distributed |

- **Q88. What is a network partition, and how does a system behave during one?**
  A network partition occurs when a group of nodes in a distributed system cannot communicate with another group due to network failures or delays.
  - **If CP is chosen:** Some requests may fail or time out, but data remains consistent (e.g., HBase, ZooKeeper).
  - **If AP is chosen:** All nodes remain available to serve requests, but data may become inconsistent (e.g., Cassandra, DynamoDB).

- **Q89. What is a distributed system, and what are its key challenges?**
  A distributed system is a collection of computers (nodes) working together to appear to users as a unified whole.
  - **Key challenges:**
    1. Network failures
    2. Node failures
    3. Data consistency
    4. Latency and partial failures
    5. Clock synchronization
    6. Handling partitions and recovery

- **Q90. What is a distributed consensus algorithm, and what is the difference between Raft and Paxos?**
  A consensus algorithm helps multiple nodes agree on a single value or state even in the presence of failures (e.g., Raft, Paxos).
  - **Raft vs. Paxos:** Both are consensus algorithms. Raft is simpler and easier to understand and is commonly used in modern systems like `etcd` and Consul, whereas Paxos is more complex and flexible.

### API Design, REST & GraphQL

- **Q91. What is an API, and why do we need APIs?**
  An API (Application Programming Interface) is a set of rules and protocols that allows different software systems to communicate with each other.
  - **Why:** Allow systems to communicate, enable reusability of services, separate frontend and backend, improve scalability, support multiple clients (web, mobile, third-party), and enable modular development.

- **Q92. What are the types of APIs?**
  1. Public APIs (open to everyone)
  2. Private APIs (internal use only)
  3. Partner APIs (shared with specific partners)

- **Q93. REST vs. GraphQL?**

  | Feature | REST | GraphQL |
  | :--- | :--- | :--- |
  | **Architecture** | Multiple endpoints | Single endpoint |
  | **Data Fetching** | Fixed response structure | Client asks for exact fields needed |
  | **Over-fetching / Under-fetching** | Common | Reduced |
  | **Caching** | Easy (HTTP caching) | More complex |
  | **Use Case** | Simple CRUD, widely supported | Complex, flexible data requirements |

- **Q94. What are the standard HTTP methods in REST?**
  - `GET`: Retrieve data
  - `POST`: Create a new resource
  - `PUT`: Update an entire resource
  - `PATCH`: Update partial data
  - `DELETE`: Remove a resource

- **Q95. What is a REST API, and what are its key principles?**
  REST (Representational State Transfer) is an architectural style for building APIs using standard HTTP communication and resource-based URLs.
  - **Key principles:**
    1. Stateless
    2. Client-server architecture
    3. Resource-based URLs
    4. Use of standard HTTP methods
    5. Representations (JSON, XML)
    6. Cacheable responses
    7. Layered system
    8. Uniform interface

- **Q96. What is GraphQL, and what are its key concepts?**
  GraphQL is a query language for APIs that allows clients to request the exact data they need from a single endpoint.
  - **Key concepts:**
    1. **Schema:** Defines the structure of the API
    2. **Types:** Define data types
    3. **Query:** Read data
    4. **Mutation:** Modify data
    5. **Resolver:** Fetches data for fields
    6. **Subscription:** Real-time updates

- **Q97. Compare a REST API request vs. a GraphQL query.**
  - **REST:** `GET /api/users/1` returns the fixed user payload (e.g., `{"name": "Nikhil", "email": "nikhil@example.com", ...}`).
  - **GraphQL:**
    ```graphql
    query {
      user(id: 1) {
        name
        email
      }
    }
    ```

- **Q98. When should you use REST vs. GraphQL?**
  - **Use REST when:** Building simple CRUD APIs, HTTP caching is needed, integrating with third parties, or wide support and simplicity are priorities.
  - **Use GraphQL when:** Requirements are complex and flexible, different clients need different data shapes, mobile apps have limited bandwidth, or you want to avoid over-fetching and under-fetching.

- **Q99. What is API versioning?**
  API versioning is the practice of maintaining multiple versions of an API to ensure backward compatibility when making breaking changes.

### Message Queues & Event-Driven Architecture

- **Q100. What is a message queue, and why do we use them?**
  A message queue is a communication mechanism that allows different services to send and receive messages asynchronously, decoupling sender and receiver.
  - **Why:** Decouple services, handle traffic spikes, improve reliability, enable asynchronous processing, support retries and failure handling, and improve scalability and responsiveness.

- **Q101. Message Queue vs. Direct Communication?**

  | Feature | Direct Communication (e.g., HTTP) | Message Queue |
  | :--- | :--- | :--- |
  | **Coupling** | Tightly coupled | Loosely coupled |
  | **Communication** | Synchronous | Asynchronous |
  | **Failure Handling** | Harder | Supports retries and buffering |
  | **Scalability** | Limited | Highly scalable |
  | **Use Case** | Simple, real-time requests | Background tasks, event-driven systems |

- **Q102. What are popular message queue systems?**
  1. Apache Kafka
  2. RabbitMQ
  3. Amazon SQS
  4. Google Pub/Sub
  5. Apache ActiveMQ
  6. Redis Streams

- **Q103. RabbitMQ vs. Kafka vs. Amazon SQS?**

  | Feature | RabbitMQ | Apache Kafka | Amazon SQS |
  | :--- | :--- | :--- | :--- |
  | **Model** | Queue-based | Log-based pub-sub | Queue-based (managed) |
  | **Use Case** | Task queues, background jobs | High-throughput event streaming | Serverless / cloud applications |
  | **Throughput** | Moderate | Very high | High |
  | **Persistence** | Yes | Yes (durable commit log) | Yes |
  | **Ordering** | Per queue | Per partition | Best effort (standard) / strict (FIFO) |
  | **Ecosystem** | Wide | Very wide | AWS managed |

- **Q104. What is event-driven architecture?**
  Event-driven architecture is a design pattern where services communicate through events. When an event occurs, it is published to a message broker and interested services (consumers) react to it asynchronously.

- **Q105. Event-driven vs. Request-driven architecture?**

  | Feature | Request-Driven | Event-Driven |
  | :--- | :--- | :--- |
  | **Communication** | Synchronous (direct request & response) | Asynchronous (publish & subscribe to events) |
  | **Latency** | Lower | Higher (eventual consistency) |
  | **Scalability** | Limited | Highly scalable |
  | **Use Case** | Real-time operations | Background processing, analytics, microservices |

- **Q106. What are a producer and a consumer?**
  - **Producer:** Sends messages or events to a message queue or topic.
  - **Consumer:** Receives and processes those messages.

- **Q107. What is a topic and what are partitions in Kafka?**
  - **Topic:** A category or channel where events are published.
  - **Partitions:** A topic is divided into multiple partitions, each an ordered, immutable log of events, enabling Kafka to scale horizontally and process messages in parallel.

- **Q108. What are at-most-once, at-least-once, and exactly-once delivery?**
  1. **At-most-once:** Message may be lost, never delivered twice.
  2. **At-least-once:** Message is guaranteed to be delivered, may be delivered multiple times.
  3. **Exactly-once:** Message is delivered only once (requires idempotency/transactional mechanisms).

- **Q109. What is a dead letter queue (DLQ)?**
  A dead letter queue stores messages that cannot be processed even after multiple retries, helping analyze and handle failed messages without blocking the main queue.

- **Q110. How do you handle message failures?**
  1. Retry with exponential backoff
  2. Use a dead letter queue (DLQ)
  3. Idempotent processing
  4. Monitor for failures
  5. Use an acknowledgement mechanism
  6. Design for at-least-once or exactly-once delivery

- **Q111. What is idempotency in message processing?**
  Idempotency means processing the same message multiple times does not change the final result or cause duplicate side effects.

### Microservices & Monolithic Architecture

- **Q112. What is monolithic architecture vs. microservices architecture?**
  - **Monolithic:** A single, unified application where all components (UI, business logic, database access) are built and deployed together as one unit.
  - **Microservices:** An approach where an application is broken into small, independent services that can be developed, deployed, and scaled separately.

  | Feature | Monolithic | Microservices |
  | :--- | :--- | :--- |
  | **Architecture** | Single codebase | Multiple independent services |
  | **Deployment** | Deploy and scale whole application | Deploy and scale each service separately |
  | **Technology Stack** | Single technology stack | Different technologies allowed per service |
  | **Development Speed** | Slower as project grows | Faster across independent teams |
  | **Fault Isolation** | One failure can bring down entire app | Failures are isolated to a single service |
  | **Use Case** | Small to medium applications | Large, complex, scalable applications |

- **Q113. When should you use a monolithic architecture vs. microservices?**
  - **Use Monolithic when:** Building small to medium applications, simple business requirements, small teams, fast initial development, lower operational complexity, or low traffic requirements.
  - **Use Microservices when:** Building large and complex applications, independent growing teams, need to scale specific parts of the application, different technology requirements, continuous deployment/faster releases, or fault isolation is required.

- **Q114. What are the advantages and disadvantages of microservices?**
  - **Advantages:** Independent deployment, better scalability, technology flexibility, fault isolation, faster development with multiple teams, easier to maintain and update individual services.
  - **Disadvantages:** Increased complexity, more infrastructure and monitoring needed, network latency between services, distributed data management, more complex testing, higher operational cost.

- **Q115. What are the advantages and disadvantages of a monolithic architecture?**
  - **Advantages:** Simple to develop and deploy, easier testing and debugging, lower operational complexity, better in-process performance (low latency), shared code and resources, suitable for small teams and projects.
  - **Disadvantages:** Hard to scale specific components, longer deployment cycles, technology stack is locked in, one failure can affect the entire application, becomes complex as codebase grows, slower development for large teams.

- **Q116. How do microservices communicate with each other?**
  1. Synchronous communication (e.g., REST, gRPC)
  2. Asynchronous communication (e.g., message queues)
  3. Event-driven architecture
  4. API gateway for external access
  5. Service discovery for locating service instances
  6. Load balancing between service instances

- **Q117. What is an API gateway?**
  An API gateway acts as a single entry point for all client requests, routes requests to the appropriate microservices, and handles authentication, rate limiting, and other cross-cutting concerns.

- **Q118. What is service discovery?**
  Service discovery is a mechanism to automatically find and connect to service instances in a dynamic environment where instances can be added or removed.

- **Q119. What are monolith-to-microservices migration strategies?**
  1. Strangler Pattern (incremental migration)
  2. Decompose by business capability
  3. Decompose by subdomain
  4. Start with low-impact services
  5. Use an anti-corruption layer
  6. Migrate data carefully and gradually

- **Q120. What are common challenges in microservices?**
  1. Distributed data management
  2. Network latency and partial failures
  3. Monitoring and observability
  4. Complex deployment and versioning
  5. Maintaining consistency
  6. Increased operational and infrastructure cost

### Object Storage, CDN & File Systems

- **Q121. What is object storage, and what are its common use cases?**
  Object storage stores data as objects (data, metadata, and a unique ID) instead of files or blocks, accessed via an API (e.g., HTTP).
  - **Use cases:** Storing images, videos, and media files; backups and disaster recovery; data lakes and big data analytics; static website hosting; ML datasets and artifacts; archival storage (cold storage).

- **Q122. How is object storage different from file storage and block storage?**

  | Feature | Object Storage | File Storage | Block Storage |
  | :--- | :--- | :--- | :--- |
  | **Data Unit** | Objects with metadata | Files | Raw blocks |
  | **Structure** | Flat namespace | Hierarchical directories | Attached volumes to server |
  | **Access Method** | HTTP API | File protocols (NFS/SMB) | Low-level block I/O |
  | **Scalability** | Extremely scalable | Moderate | Tied to server/volume |
  | **Use Case** | Unstructured media, backups | Shared file access | Databases, VMs |
  | **Examples** | Amazon S3, Google Cloud Storage | NFS, SMB, AWS EFS | AWS EBS, SAN |

- **Q123. What is a CDN, and how does it work?**
  A CDN (Content Delivery Network) is a globally distributed network of servers that caches content closer to users, reducing latency and improving delivery speed and reliability.
  - **How it works:**
    1. User requests content (image, video, JS file).
    2. DNS routes the request to the nearest CDN edge server.
    3. CDN serves the cached content if present.
    4. If not cached, CDN fetches it from the origin server.
    5. CDN caches the content for future requests, reducing latency and origin load.

- **Q124. CDN vs. Origin Server?**

  | Feature | CDN | Origin Server |
  | :--- | :--- | :--- |
  | **Location** | Multiple edge locations | Single or few central locations |
  | **Content** | Cached static content | Primary source of content |
  | **Latency** | Lower | Higher |
  | **Load Handling** | Handles high traffic | Can be overloaded |
  | **Use Case** | Images, videos, JS, CSS | Dynamic content, data, APIs |
  | **Examples** | Cloudflare, Akamai, AWS CloudFront | Application/web servers (Nginx, etc.) |

- **Q125. What is a file system, and what are the types of file systems?**
  A file system is the method used by an operating system to organize, store, retrieve, and manage files on a storage device.

  | Feature | Local File System | Network File System | Distributed File System |
  | :--- | :--- | :--- | :--- |
  | **Location** | Single machine | Multiple machines over network | Multiple nodes across cluster |
  | **Access** | Local | Remote via network | Global across cluster |
  | **Scalability** | Limited | Moderate | Highly scalable |
  | **Fault Tolerance** | Low | Moderate | High (replication) |
  | **Use Case** | Personal systems | Shared files in a network | Big data, large-scale systems |
  | **Examples** | ext4, NTFS, APFS | NFS, SMB | HDFS, Ceph, GFS |

- **Q126. How does caching and cache invalidation work in a CDN?**
  Content is cached at edge servers based on cache policies (TTL). When expired or invalidated, it is refreshed from the origin.
  - **Cache invalidation strategies:**
    1. Use versioned file names (e.g., `app.v2.js`)
    2. Set appropriate cache TTL
    3. Manually purge cache when content updates
    4. Use cache-control headers (e.g., `no-cache`, `max-age`)
    5. Use content hashing
    6. Use CDNs with instant purge support (e.g., Cloudflare)

- **Q127. What is edge computing in a CDN?**
  Edge computing means processing or serving content closer to the user at edge servers instead of the origin server, reducing latency and improving performance.

- **Q128. What is multipart upload in object storage?**
  Multipart upload splits large files into smaller parts and uploads them in parallel, improving upload speed and reliability (commonly used in Amazon S3).

- **Q129. How do you secure object storage?**
  Use IAM policies/ACLs, bucket policies, pre-signed URLs for temporary access, encryption at rest and in transit, and block public access by default. *(Question prompt preserved from source; answer details expanded only from standard object-storage security concepts listed elsewhere in the notes.)*

### Authentication, Authorization & Security

- **Q130. What is authentication vs. authorization?**
  - **Authentication:** Verifying the identity of a user, device, or service ("Who are you?") using credentials like passwords, OTP, biometrics, or tokens.
  - **Authorization:** Determining what an authenticated user is allowed to do ("What are you allowed to do?") based on roles, permissions, and policies.

  | Feature | Authentication | Authorization |
  | :--- | :--- | :--- |
  | **Purpose** | Verify identity | Control access |
  | **Question** | Who are you? | What can you do? |
  | **Order** | Happens before authorization | Happens after authentication |
  | **Mechanism** | Credentials (password, token, biometric) | Roles, permissions, policies |
  | **Example** | Login with password | Access admin dashboard |

- **Q131. What are common authentication methods?**
  1. Password-based authentication
  2. Multi-factor authentication (MFA)
  3. OAuth and OpenID Connect (social login)
  4. Biometric authentication (fingerprint, face ID)
  5. API key authentication (for services)
  6. Token-based authentication (JWT, session tokens)

- **Q132. Session-based vs. Token-based authentication?**
  - **Session-based:** After login, the server creates a session (stored in memory or a database) and sends a session ID to the client (usually in a cookie), which the client sends with each request.
  - **Token-based:** The server issues a self-contained signed token (usually JWT) containing user claims; the client sends it in the `Authorization` header, and the server verifies the signature.

  | Feature | Session-Based | Token-Based (JWT) |
  | :--- | :--- | :--- |
  | **Storage** | Session stored on server | Token stored on client |
  | **State** | Stateful | Stateless |
  | **Scalability** | Harder (needs shared session store) | Easier (stateless) |
  | **Security** | Easier to invalidate server-side | Needs short expiry / refresh tokens |
  | **Use Case** | Traditional web apps | Modern web/mobile apps, APIs |

- **Q133. What is JWT (JSON Web Token) and what is its structure?**
  JWT is a compact, URL-safe token format used for securely transmitting information between parties in stateless authentication.

  | Part | Description | Example |
  | :--- | :--- | :--- |
  | **Header** | Algorithm and token type | `{"alg": "HS256", "typ": "JWT"}` |
  | **Payload** | User information (claims) | `{"userId": 1, "role": "admin"}` |
  | **Signature** | Used to verify token integrity | `HMACSHA256(base64Url(header) + "." + base64Url(payload), secret)` |

- **Q134. What is OAuth 2.0 and OpenID Connect?**
  1. **OAuth 2.0:** An authorization framework that allows third-party applications to access resources without sharing user credentials (e.g., Google/GitHub integration).
  2. **OpenID Connect (OIDC):** Built on top of OAuth 2.0, adding an authentication layer to retrieve user profile information.

- **Q135. What are RBAC, ABAC, and ACL?**

  | Model | Description | Use Case |
  | :--- | :--- | :--- |
  | **RBAC (Role-Based Access Control)** | Access based on roles | Simple, widely used (e.g., admin, user) |
  | **ABAC (Attribute-Based Access Control)** | Access based on attributes (user, resource, environment) | More flexible and fine-grained control |
  | **ACL (Access Control List)** | Permissions defined per resource | Common in file systems and cloud storage |

- **Q136. What are common security threats?**
  1. SQL Injection
  2. Cross-Site Scripting (XSS)
  3. Cross-Site Request Forgery (CSRF)
  4. Broken authentication and session management
  5. Insecure Direct Object References (IDOR)
  6. Man-in-the-middle attacks, DDoS, and brute-force attacks

- **Q137. How do you secure APIs?**
  1. Use HTTPS
  2. Use authentication (JWT, OAuth, API keys)
  3. Use authorization (RBAC/ABAC)
  4. Validate and sanitize inputs
  5. Apply rate limiting and throttling

- **Q138. What is the difference between encryption and hashing?**
  Encryption converts data into an unreadable form using a key that is reversible (can be decrypted), whereas hashing converts data into a fixed-length digest using a one-way function. *(Completed concisely as source OCR truncated mid-sentence.)*

### Logging, Monitoring & Observability

- **Q139. What are logging, monitoring, and observability, and how do they compare?**
  - **Logging:** Recording discrete events, actions, and errors in an application or system.
  - **Monitoring:** Collecting and tracking metrics and system health in real time to ensure systems run as expected.
  - **Observability:** Understanding internal system state through logs, metrics, and traces to find the root cause of issues in complex distributed systems.

  | Feature | Logging | Monitoring | Observability |
  | :--- | :--- | :--- | :--- |
  | **Purpose** | Record events | Track system health | Understand system behavior |
  | **Data** | Logs (text/JSON) | Metrics (numbers) | Logs + Metrics + Traces |
  | **Nature** | Historical record | Real-time alerts | Deep analysis and root cause |
  | **Use Case** | Debugging, auditing | Uptime, performance tracking | Troubleshooting complex distributed issues |
  | **Example** | Application error logs | CPU usage, error rate | Distributed trace + metrics |

- **Q140. What are the types of logs?**
  1. **Application logs:** Logs from application code
  2. **System logs:** Logs from OS/system services
  3. **Access logs:** Logs for incoming requests (e.g., web server)
  4. **Error logs:** Logs for errors and exceptions
  5. **Audit/Security logs:** Logs for security and compliance
  6. **Business logs:** Logs for business-specific events

- **Q141. What are metrics and traces, and how do Logs, Metrics, and Traces compare?**
  - **Metrics:** Numerical values collected at regular intervals representing system health or performance over time (CPU, memory, request rate, error rate, latency, disk usage, queue length).
  - **Traces:** Show the end-to-end flow of a request through services in a distributed system; made up of multiple **spans** (each span represents a single operation in a service).

  | Feature | Logs | Metrics | Traces |
  | :--- | :--- | :--- | :--- |
  | **Data Type** | Text (events) | Numbers (time-series) | Request flow (spans) |
  | **Granularity** | Detailed per-event | Aggregated | Distributed request flow |
  | **Use Case** | Debugging and auditing | Monitoring and alerting | Performance & bottleneck analysis |
  | **Retention** | Longer duration | Short to medium duration | Short to medium duration |
  | **Example** | Error stack trace | CPU usage | Request across microservices |

- **Q142. What are popular tools for logging, monitoring, and tracing?**

  | Category | Tools | Use Case |
  | :--- | :--- | :--- |
  | **Logging** | ELK (Elasticsearch, Logstash, Kibana), Loki | Collect, store, and search logs |
  | **Monitoring** | Prometheus, Grafana, Datadog, New Relic | Collect metrics and create alerts |
  | **Tracing** | Jaeger, Zipkin, OpenTelemetry, AWS X-Ray | Distributed tracing and request flow |
  | **All-in-One** | Datadog, New Relic, Prometheus + Grafana + Loki + Jaeger + OpenTelemetry | Unified logs, metrics, and traces |

- **Q143. What are Prometheus, Grafana, ELK Stack, and OpenTelemetry?**
  - **Prometheus:** An open-source monitoring and alerting tool that collects time-series metrics and stores them in a time-series database.
  - **Grafana:** A visualization tool used to create dashboards for metrics, logs, and traces from sources like Prometheus, Loki, and Elasticsearch.
  - **ELK Stack:** Elasticsearch (store and search logs), Logstash (collect and process logs), and Kibana (visualize and search logs) for centralized logging.
  - **OpenTelemetry:** An open-source observability framework providing a standard way to collect and export traces, metrics, and logs to backends like Jaeger and Prometheus.

- **Q144. What are the key concepts in observability?**
  Logs (detailed event records), Metrics (numerical measurements), Traces (end-to-end request paths), and Spans (single operations within a trace).

### Rate Limiting, Retries & Circuit Breakers

- **Q145. What is rate limiting, and why do we use it?**
  Rate limiting controls the number of requests a client can make to a service within a specific time window.
  - **Why:** Prevent API abuse and spam, protect backend services from overload, ensure fair usage among users, improve overall performance, and control costs (especially for third-party APIs).

- **Q146. Compare common rate limiting algorithms.**

  | Feature | Fixed Window | Sliding Window | Token Bucket | Leaky Bucket |
  | :--- | :--- | :--- | :--- | :--- |
  | **Mechanism** | Count requests per fixed time window | Rolling window of time | Tokens added at fixed rate | Queue processed at constant rate |
  | **Burst Handling** | Poor (edge spikes) | Better | Good (allows short bursts) | Poor (no bursts; smooths traffic) |
  | **Complexity** | Low (easy to implement) | Medium to High | Medium | Medium |
  | **Use Case** | Simple APIs | Production APIs | High-traffic systems | Traffic shaping / steady outflow |

- **Q147. How do you implement rate limiting?**
  1. Use an in-memory store (e.g., Redis)
  2. Choose an algorithm (e.g., Token Bucket)
  3. Track request count and timestamp
  4. Allow or reject requests accordingly
  5. Return proper error response (`429 Too Many Requests`)
  6. Use distributed rate limiting across multiple instances

- **Q148. What should the response be when a rate limit is exceeded?**
  - Return HTTP status code `429 Too Many Requests`
  - Include a clear error message
  - Add `Retry-After` header with wait time in seconds (e.g., `Retry-After: 60`)
  - Optionally include rate-limit headers (`X-RateLimit-Limit`, `X-RateLimit-Remaining`)
  - Inform the user about the limit and when to retry

- **Q149. What is retry logic, and when should/shouldn't we use retries?**
  Retry logic re-attempts a failed request after a delay to handle transient failures.
  - **Use retries for:** Network timeouts, temporary server errors (`5xx`), rate-limit responses (`429`, after waiting), transient database errors, unstable third-party services, and idempotent/safe operations.
  - **Do NOT use retries for:** Non-idempotent operations (e.g., create order, payment without idempotency key), client errors (`4xx` except `429`), authentication/authorization failures, permanent errors, or when overall retry time would exceed the SLA.

- **Q150. What are common retry strategies?**

  | Strategy | How It Works | Pros / Cons | Use Case |
  | :--- | :--- | :--- | :--- |
  | **Fixed Delay** | Wait a constant interval between retries | Simple, but can increase load | Low traffic, simple cases |
  | **Linear Backoff** | Increase wait time linearly | Moderate load reduction | Small-scale systems |
  | **Exponential Backoff** | Double wait time after each failure | Reduces load, slower recovery | Most common approach |
  | **Exponential Backoff with Jitter** | Exponential delay plus random jitter | Avoids thundering herd spikes | Production systems |

- **Q151. What is a circuit breaker, why use it, and what are its states?**
  A circuit breaker is a fault-tolerance pattern that prevents a system from repeatedly calling a failing service.
  - **Why:** Prevent cascading failures, give the failing service time to recover, reduce unnecessary retries/latency, and improve system stability and user experience.
  - **States & Transitions:**
    - **Closed:** Service is healthy; requests pass through and failures are counted. Moves to **Open** when failures exceed the threshold.
    - **Open:** Service is failing; requests fail fast immediately without calling the service. Moves to **Half-Open** after a recovery timeout.
    - **Half-Open:** Allows a limited number of test requests. If they succeed, transitions back to **Closed**; if failures continue, transitions back to **Open**.

### URL Shortener & Pastebin Design

- **Q152. What is a URL shortener, and why do we need one?**
  A service that takes a long URL and generates a shorter, easier-to-share URL that redirects to the original URL.
  - **Why:** Short and clean links, easy to share on social media, click tracking/analytics, hide complex URLs, marketing campaigns, and custom expiry.

- **Q153. What is the high-level architecture of a URL shortener?**

  | Component | Responsibility |
  | :--- | :--- |
  | **Load Balancer** | Distributes traffic across multiple instances |
  | **API Gateway** | Handles authentication, rate limiting, and routing |
  | **URL Shortener Service** | Generates short codes and stores URL mappings |
  | **Redirect Service** | Looks up original URL and returns `301`/`302` redirect |
  | **Database** | Stores short code, original URL, and metadata |
  | **Cache (Redis)** | Speeds up redirection by caching hot URLs |
  | **Analytics Service** | Tracks clicks, referrer, location, and device info |

- **Q154. How do you generate short codes, and how does Base62 encoding work?**
  - **Generation options:** Auto-incrementing ID converted to Base62, hashing + Base62 encoding (handling collisions), distributed ID generator (e.g., Snowflake), or user-provided custom aliases (checking availability).
  - **Base62 encoding:** Uses 62 URL-safe characters (`0-9`, `A-Z`, `a-z`) to convert a numeric database ID into a short string (e.g., `125` -> `21`).

- **Q155. What is a typical database schema for a URL shortener?**

  | Field | Type | Description |
  | :--- | :--- | :--- |
  | `id` | BigInt | Unique ID |
  | `short_code` | String | Short code |
  | `original_url` | String / Text | Original long URL |
  | `created_at` | Timestamp | When the link was created |
  | `expires_at` | Timestamp | Optional expiration time |
  | `user_id` | BigInt | User who created the link |
  | `click_count` | BigInt | Number of visits |
  | `metadata` | JSON | Referrer, location, device info |

- **Q156. How does redirection work, and how do you scale a URL shortener?**
  - **Redirection flow:** User clicks short URL -> server extracts short code -> looks up original URL in cache or database -> returns `301` or `302` redirect -> asynchronously increments click count and tracks analytics.
  - **Scaling:** Load balancer + stateless instances, Redis/CDN caching for hot URLs, read replicas for read-heavy traffic, database sharding for large scale, separate analytics storage, and message queues for async click events.

- **Q157. What is Pastebin, how is it similar to a URL shortener, and what extra features does it need?**
  Pastebin allows users to store text (code snippets, logs, notes) and share via a unique URL.
  - **Similarities:** Both generate unique short codes, store mappings in a DB, handle heavy read traffic, and rely on caching and load balancing.
  - **Additional features:** Expiry time (1 hour, 1 day, etc.), syntax highlighting, password protection, edit/delete options, and access control.
  - **Handling large content:** Enforce maximum paste size (e.g., 1 MB), store text blobs in object storage (S3), compress text content, stream large reads, use CDN for fast access, and clean up expired pastes.
  - **Security:** Validate and sanitize input (prevent XSS), enforce rate limiting, apply access control/password protection, and scan/moderate abusive content.

### WhatsApp, Chat & Notification Systems

- **Q158. What are the key requirements of a real-time chat system?**
  1. Real-time message delivery with low latency
  2. Support for one-to-one and group chats
  3. Message ordering and consistency
  4. Offline message storage and delivery
  5. Media file sharing and read receipts

- **Q159. What is the high-level architecture of a chat system?**

  | Component | Responsibility |
  | :--- | :--- |
  | **Client (Mobile / Web)** | Send and receive messages, maintain connection |
  | **API Gateway** | Authenticate users and route requests |
  | **WebSocket Server** | Maintain persistent connections for real-time messaging |
  | **Message Service** | Handle message send, storage, and delivery |
  | **Message Queue** | Handle async processing and fan-out to multiple users |
  | **Database** | Store messages, metadata, and user information |
  | **Cache (Redis)** | Store online presence, recent messages, and session mappings |
  | **Object Storage** | Store and serve images, videos, and documents |
  | **Notification Service** | Send push notifications to offline users |

- **Q160. How does real-time messaging work, and why use WebSockets over HTTP polling?**
  - **Flow:** Client connects to WebSocket server -> sends message -> stored in database -> pushed to online recipients via WebSocket; for offline recipients, stored for later delivery and a push notification is sent.

  | Feature | HTTP Polling | WebSocket |
  | :--- | :--- | :--- |
  | **Connection** | Short-lived (repeated requests) | Persistent bidirectional connection |
  | **Latency** | Higher | Lower |
  | **Real-Time Support** | Simulated (polling interval) | Native real-time |
  | **Server Load** | Higher overhead | Fewer requests |
  | **Use Case** | Simple updates / fallback | Real-time chat, presence, live updates |

- **Q161. One-to-one vs. Group chat?**

  | Feature | One-to-One Chat | Group Chat |
  | :--- | :--- | :--- |
  | **Participants** | Two users | Multiple users |
  | **Messaging** | Send to one recipient | Fan-out to all group members |
  | **Scalability** | Simpler | Harder for large groups |
  | **Use Case** | Personal messaging | Friends, teams, communities |

- **Q162. How do you store messages, handle delivery guarantees, and implement read receipts & typing indicators?**
  - **Storage:** Use Cassandra, MongoDB, or PostgreSQL; partition by `user_id` or `chat_id`; store metadata (`sender`, `timestamp`, `message_type`, `status`); use pagination for message history and object storage for media.
  - **Delivery guarantees:** At-most-once, at-least-once (most practical with unique message IDs for deduplication), and exactly-once (harder in distributed networks).
  - **Read receipts & typing indicators:** Send events for delivery/read status (`sent`, `delivered`, `read`) and update status in DB; send typing indicators as ephemeral WebSocket events (not persisted) and throttle them to avoid spam; track online/last-seen status via a presence service in Redis.

- **Q163. How does a notification system work, how do you handle offline users, and how do you scale chat/notifications?**
  - **Notification flow:** Application generates a notification event -> sent via message queue -> notification service dispatches via push (FCM, APNs), in-app (WebSocket), email, SMS, or web push; respects user preferences, logs history in DB, and retries failures with exponential backoff.
  - **Offline users:** Queue/store messages for offline users, send push notifications, and deliver pending messages upon reconnection.
  - **Scaling & Challenges:** Use load balancers for sticky WebSocket connections, shard databases and message storage, store online user lists in Redis, use message queues for async fan-out, and handle message ordering carefully.

### YouTube, Instagram & Netflix Design

- **Q164. What is the high-level architecture comparison for YouTube, Instagram, and Netflix?**

  | Component | YouTube | Instagram | Netflix |
  | :--- | :--- | :--- | :--- |
  | **Clients** | Mobile, Web, TV | Mobile, Web | Web, Mobile, Smart TV |
  | **API Gateway** | REST / gRPC | REST / gRPC | REST / gRPC |
  | **Core Service** | Video upload & streaming | Media upload & feed service | Streaming & content catalog service |
  | **Object Storage** | Large videos | Images & short videos | Movies & TV shows |
  | **Database** | Users, videos, comments | Posts, users, likes, comments | Users, watch history |
  | **Recommendation** | Video recommendation | Feed ranking | Personalized content catalog |
  | **CDN** | Global video delivery | Global media delivery | Global streaming delivery |

- **Q165. How does YouTube handle video upload processing?**
  1. Upload raw video to object storage (S3, GCS)
  2. Push job to a message queue for async processing (transcoding, thumbnail, metadata extraction)
  3. Generate multiple resolutions/bitrates (`240p`, `360p`, `720p`, `1080p`, `4K`)
  4. Store processed files and metadata
  5. Update search index and make video searchable
  6. Serve via CDN

- **Q166. How does video streaming work in YouTube and Netflix?**
  1. Videos are split into small chunks using HLS or DASH
  2. Chunks are cached in CDN edge servers globally
  3. Client requests chunks dynamically based on network bandwidth using Adaptive Bitrate Streaming (ABR)
  4. Supports multiple devices and resolutions seamlessly

- **Q167. How does Instagram handle feed generation and ranking?**
  1. Collect user activity (likes, comments, shares, watch time)
  2. Use ranking algorithms considering recency, popularity, and user relationship
  3. Personalize feed based on user interests
  4. Use Redis caching for hot feeds and continuously update ranking ML models

- **Q168. Compare the recommendation systems of YouTube, Instagram, and Netflix.**

  | Feature | YouTube | Instagram | Netflix |
  | :--- | :--- | :--- | :--- |
  | **Goal** | Increase watch time | Increase engagement | Maximize viewing hours / retention |
  | **Data Used** | Watch history, search, likes | Likes, comments, shares, follows | Watch history, ratings, preferences |
  | **Approach** | Collaborative & deep learning models | Engagement ranking ML models | Collaborative & content-based filtering |
  | **Use Case** | Recommended videos, Up Next | Home feed, Explore, Reels | Personalized catalog, movie/show rows |

- **Q169. How do you handle large-scale media storage, YouTube search, multi-device streaming, and user interactions at scale?**
  - **Storage:** Distributed object storage (S3, GCS), distributed metadata DBs, CDN delivery, compression + HLS/DASH formats, lifecycle policies for cold content, and cross-region replication.
  - **YouTube Search:** Crawl and index video metadata (title, description, tags) in Elasticsearch/OpenSearch; support autocomplete, filters, and ranking; cache popular queries; handle millions of QPS.
  - **Multi-device streaming (Netflix):** Support mobile, web, TV, consoles with Adaptive Bitrate Streaming (ABR), device capability/codec detection, DRM for content protection, and synced resume state across devices.
  - **User interactions (likes, comments, watch history):** Use write-optimized DBs (Cassandra, DynamoDB), Redis caching for recent/hot counts, async processing via queues for counters/aggregations, and data warehouses for detailed analytics.

- **Q170. What are the key system design differences between YouTube, Instagram, and Netflix?**

  | Aspect | YouTube | Instagram | Netflix |
  | :--- | :--- | :--- | :--- |
  | **Content Type** | Long & short user videos | Photos and short videos (Reels) | Curated movies & TV shows |
  | **User Interaction** | Like, comment, subscribe | Like, comment, share, follow | Watch, rate, watchlist |
  | **Processing** | Heavy user video transcoding | Image & short-video processing | High-quality encoding & DRM |
  | **Recommendation** | Watch-time based | Engagement based | Watch-history based |
  | **Main Challenge** | Massive video storage & streaming | High engagement & feed ranking | Personalization & global streaming quality |

- **Q171. How do you handle live streaming, content safety/abuse prevention, and analytics?**
  - **Live streaming (e.g., YouTube Live):** Ingest live stream via RTMP or WebRTC -> transcode in real time to HLS/DASH -> distribute via CDN for low latency -> handle massive concurrent viewers and live chat with high reliability.
  - **Abuse & content safety:** Use ML content moderation models, detect/block banned content, support user reporting and human review, filter spam/fake accounts, enforce rate limiting and CAPTCHA, and retain safety/compliance logs.
  - **Analytics & data processing:** Track user engagement events (watch time, clicks, drop-offs) in streaming pipelines to feed recommendations, creator dashboards, and capacity planning.

---

# Backend Engineering, System Design & Interview Prep Notes

## 100 Backend Concepts (Scalability, Availability & Fault Tolerance)

1. Scalability
2. Availability
3. Reliability
4. Fault Tolerance
5. Resilience
6. Latency
7. Throughput
8. Consistency
9. Durability
10. Partition Tolerance
11. CAP Theorem
12. PACELC Theorem
13. Load Balancing
14. Horizontal Scaling
15. Vertical Scaling
16. Auto Scaling
17. High Availability
18. Disaster Recovery
19. Redundancy
20. Failover
21. Database Indexing
22. Database Sharding
23. Database Replication
24. Partitioning
25. Denormalization
26. Normalization
27. ACID Properties
28. BASE Properties
29. Isolation Levels
30. Distributed Transactions
31. Eventual Consistency
32. Strong Consistency
33. Quorum
34. Leader Election
35. Consensus
36. Distributed Locking
37. Idempotency
38. Race Conditions
39. Deadlocks
40. Clock Synchronization
41. Caching
42. Cache Invalidation
43. Cache Eviction
44. Cache Stampede
45. CDN
46. Write-Through
47. Write-Back
48. Cache-Aside
49. Connection Pooling
50. Query Optimization
51. API Design
52. REST
53. GraphQL
54. gRPC
55. API Gateway
56. Rate Limiting
57. Throttling
58. Authentication
59. Authorization
60. Service Discovery
61. Microservices
62. Monolithic Architecture
63. Event-Driven Architecture
64. Message Queues
65. Event Streaming
66. Publish-Subscribe
67. Apache Kafka
68. Retry Mechanism
69. Exponential Backoff
70. Circuit Breaker
71. Bulkhead Pattern
72. Backpressure
73. Dead-Letter Queue
74. Event Sourcing
75. CQRS
76. Saga Pattern
77. Distributed Tracing
78. Observability
79. Logging
80. Metrics
81. SLI
82. SLO
83. SLA
84. Error Budget
85. Health Checks
86. Blue-Green Deployment
87. Canary Deployment
88. Rolling Deployment
89. Containerization
90. Orchestration
91. Object Storage
92. Blob Storage
93. Search Indexing
94. Full-Text Search
95. Bloom Filters
96. Consistent Hashing
97. WebSockets
98. Long Polling
99. Multi-Tenancy
100. Capacity Planning

---

## System Design Basics & Scalability Patterns

### 1. Caching (Redis)

Caching stores frequently accessed data in memory so it can be retrieved much faster than querying the database every time. Redis is one of the most popular in-memory caching solutions; it is fast and supports distributed caching.

- **Speed:** Very fast (microsecond access).
- **Cache Hit:** Data exists in Redis -> fast response directly from Redis.
- **Cache Miss:** Data is not in Redis -> slower first time (fetches from DB, stores in Redis, and returns to user); subsequent requests are fast (served from cache).

**Request Flow:**
1. **User Request:** User/application sends a request.
2. **Check Cache:** Check if data exists in Redis.
3. **Cache Hit:** Return data directly from Redis.
4. **Cache Miss:** Fetch data from DB -> store in Redis -> return data.

**Common Use Cases:**
- Notifications
- API response cache
- User sessions
- Page cache
- Product catalog

**Key Benefits:**
- **Ultra Fast:** Data stored in memory provides microsecond access.
- **Scalable:** Handles large volumes of requests with ease.
- **Reduces DB Load:** Less stress on the database, better performance, and cost savings.
- **Distributed:** Supports distributed caching across multiple servers.
- **Reliable:** Offers persistence options and rich data structures for every use case.

---

### 2. Consistent Hashing

Consistent hashing distributes requests across multiple servers arranged in a circular ring. When a server is added or removed, only a small portion of keys/requests are redistributed. In traditional hashing (`hash(key) % N`), adding or removing a server requires remapping most or all keys.

**How It Works (Minimal Redistribution):**
1. **Initial Setup:** Servers (e.g., Node 1..Node 4) and keys (Key 1..Key 4) are placed on a hash ring. Each key is mapped to the next server node in the clockwise direction.
2. **Add Server E:** Only keys falling in Server E's range are moved to the new server.
3. **Remove Server B:** Only keys that belonged to Server B are moved to the next clockwise node.

**Consistent Hashing vs. Traditional Hashing:**

| Aspect | Traditional Hashing | Consistent Hashing |
| --- | --- | --- |
| Adding a Server | Most / all keys are remapped | Only a small portion of keys are remapped |
| Removing a Server | Most / all keys are remapped | Only a small portion of keys are remapped |
| Distribution | Can be uneven | More uniform distribution |
| Scalability | Poor scalability | Excellent scalability |
| Complexity | Simple but inefficient | Slightly complex but efficient |

**Where It Is Used:**
- Distributed caches
- Load balancers
- CDNs
- Databases
- Peer-to-peer systems

**Key Takeaways:**
- Minimizes data movement when servers change.
- Improves scalability and performance.
- Ideal for distributed systems and in-memory caches.
- Ensures high availability and fault tolerance.

---

### 3. Optimistic Locking

Optimistic locking is used to prevent race conditions without holding database locks. Before updating a record, it checks whether another transaction has modified it using a `version` column. If the version has changed, another transaction has already updated the record and the current transaction fails.

**How It Works:**
1. **Read:** Read the record along with its version.
2. **Modify:** Make changes locally.
3. **Validate:** Before updating, check if the version in the DB is still the same.
4. **Update:** If the version matches, update the record and increment the version; otherwise, fail.

**Version Check Example:**
- Initial record in DB: `ID: 101 | Balance: 5000 | Version: 5`
- **User A** reads record (`Version 5`), updates balance to `6000`, checks `version = 5` (matches) -> **Update Success**, version becomes `6`.
- **User B** reads same record (`Version 5`), updates balance to `7000`, checks `version = 5` (current is `6`) -> **Update Fails** (record was already updated).

**Key Benefits:**
- **Prevents Race Conditions:** Ensures two transactions do not overwrite each other's changes.
- **High Performance:** No locks are held, improving concurrency and throughput.
- **Reduces Server Load:** Prevents unnecessary overwrites and rollback operations.
- **Ideal for Read-Heavy Systems:** Works best when write conflicts are rare.

---

### 4. Database Sharding

Database sharding is used for horizontal scaling. It splits a large database into smaller, independent databases called **shards**. Each shard stores a subset of the data, allowing the system to handle larger datasets more efficiently.

**How It Works:**
1. **Split:** A large database is split based on a **Sharding Key** (e.g., `User ID` ranges: Shard 1 = `1–1,000,000`, Shard 2 = `1,000,001–2,000,000`, Shard 3 = `2,000,001+`).
2. **Distribute:** Data is distributed across multiple independent shards.
3. **Route:** The application routes queries to the correct shard based on the Sharding Key.
4. **Combine:** Each shard handles its own queries independently; results (if spanning multiple shards) are combined and returned.

**Key Advantages & Benefits:**
- **Horizontal Scaling:** Easily scale by adding more shards as data grows.
- **Better Performance:** Smaller datasets per shard mean faster queries and responses.
- **High Availability & Fault Tolerance:** If one shard fails, others remain operational.
- **Reduced Load:** Reduces load on individual database servers.
- **Efficient Data Management:** Distributes load and storage for large-scale data.

---

### 5. Database Replication

Replication creates copies of a database across multiple servers (**replicas**) so data remains available even if one server fails. It also helps handle high read traffic by distributing read queries to replicas.

**How It Works (Read vs. Write Flow):**
1. **Write to Primary:** Client sends a write request (`INSERT`/`UPDATE`/`DELETE`) to the Primary DB, which acts as the source of truth and writes to a replication log (WAL / Binary Log).
2. **Replicate Changes:** Replicas read the log and apply changes (usually asynchronously, which can cause slight replication lag).
3. **Serve Read Requests:** Read queries are routed to Read Replicas to reduce load on the primary.

**Types of Replication:**
- **Synchronous:** Replica is updated before the write is considered successful.
  - *Trade-off:* No data loss, higher write latency.
- **Asynchronous:** Replica is updated after the write (usually within ms/sec).
  - *Trade-off:* Faster writes, possible replication lag.
- **Semi-Synchronous:** Waits for at least one replica to acknowledge the write.
  - *Trade-off:* Balance of speed and durability, slightly higher latency.

**Failover Scenario:**
- If the Primary fails, a Replica is promoted to Primary, and applications reconnect to the new Primary to ensure high availability.

**Key Benefits:**
- **High Availability:** System stays online even if a server fails.
- **Better Read Performance:** Distributes read traffic across replicas.
- **Scalability:** Easily add more replicas as read load grows.
- **Disaster Recovery:** Helps in data backup and quick recovery.

**Challenges:**
- Replication lag (stale data on replicas).
- Handling failover and data consistency.
- More infrastructure and operational complexity.
- Not suitable for heavy write workloads.
- Requires careful management of schema changes.

---

### 6. Load Balancing

Load balancing distributes incoming client requests across multiple servers so no single server is overloaded, improving availability, scalability, and fault tolerance.

**How It Works:**
1. **Receive Request:** Client sends a request to the load balancer.
2. **Choose Server:** Load balancer selects a healthy server using a routing algorithm.
3. **Forward Request:** Request is forwarded to the selected server.
4. **Return Response:** Server processes the request and returns the response to the client.

**Common Algorithms:**
- **Round Robin:** Distributes requests evenly in circular order.
- **Least Connections:** Sends the request to the server with the fewest active connections.
- **Weighted Round Robin:** Distributes requests based on assigned server capacity (weights).
- **IP Hashing:** Routes the same client IP to the same server (useful for session stickiness).
- **Random:** Randomly selects a server.

**Health Checks & Auto Scaling:**
- Periodic health checks (e.g., `/health`) monitor servers: healthy servers receive traffic, unhealthy servers are removed from rotation, and recovered servers are added back.
- Combined with Auto Scaling, servers can be added or removed dynamically based on traffic load (e.g., 10,000 requests/sec).

**Key Benefits:**
- **High Availability:** Keeps the application running even if a server fails.
- **Better Performance:** Distributes load and reduces response times.
- **Scalability:** Easily add more servers for increased traffic.
- **Fault Tolerance:** Automatically removes unhealthy servers from rotation.

**Challenges:**
- Adds an extra network layer and infrastructure cost.
- Requires proper health check configuration.
- Session handling can be tricky (may require sticky sessions or centralized session stores).
- Load balancer itself can become a single point of failure (mitigate using multiple load balancers).

---

### 7. API Rate Limiting

Rate limiting controls how many requests a client can make within a specific time period. It prevents abuse, protects servers from excessive traffic, and ensures fair usage.

**How It Works:**
1. **Client:** Sends an API request (e.g., limit = 100 requests/minute).
2. **Rate Limit Check:** Server checks if the request is within the allowed limit.
3. **Allow / Block:** Allow if within limit; otherwise block (e.g., 101st request returns `429 Too Many Requests`).
4. **Response:** Server returns the appropriate response.

**Common Strategies:**
- **Fixed Window:** Limits requests in a fixed time window (e.g., per minute).
- **Token Bucket:** Allows bursts of requests using tokens that refill over time.
- **Sliding Window:** Tracks requests in a rolling time window for smoother control.
- **Leaky Bucket:** Processes requests at a constant rate and queues or drops excess requests.

**Where It's Used:**
- Public APIs
- Authentication endpoints
- Payment gateways
- Search APIs
- Email / SMS services

**Why It Matters:**
- **Prevents Abuse:** Stops bots and malicious users from overloading APIs.
- **Protects Server:** Reduces server stress and prevents crashes under high traffic.
- **Fair Usage:** Ensures all users get a fair share of resources.
- **Better Experience:** Keeps the API fast, reliable, and available for everyone.

---

### 8. Pessimistic Locking

Pessimistic locking locks a record as soon as a transaction begins, preventing other transactions from modifying it until the lock is released. It avoids race conditions at the cost of higher latency when contention is high.

**How It Works:**
1. **Request:** Transaction `T1` requests access to a record.
2. **Lock:** Database places an exclusive lock on the record.
3. **Block Others:** Other transactions (`T2`, `T3`, ...) trying to access the record must wait (blocked).
4. **Process:** `T1` processes and updates the record.
5. **Release:** `T1` commits or rolls back and releases the lock.
6. **Unblock:** Waiting transactions (`T2`) acquire the lock one by one and proceed.

**Advantages:**
- Prevents race conditions effectively.
- Ensures data consistency and integrity.
- Simple to understand and implement.
- Best suited for write-heavy operations with high conflict rates.

**Disadvantages:**
- Causes blocking and wait times.
- Reduces concurrency and throughput.
- May lead to deadlocks in complex scenarios.
- Higher latency under heavy load.

---

### 9. Batch Processing

Batch processing executes database or system operations in grouped batches instead of one at a time, reducing the number of database calls and improving overall performance.

**How It Works:**
1. **Collect:** Collect multiple requests or records into a batch (e.g., 1,000 records).
2. **Group:** Group similar operations together.
3. **Process:** Execute all operations in a single batch call.
4. **Complete:** Return results after the batch finishes.

**Common Use Cases:**
- Importing CSV files
- Bulk inserts or updates
- Data migration and synchronization
- Generating reports and analytics
- Processing logs and events

**Why It Matters:**
- **Faster:** Fewer database calls mean less network/connection overhead and lower latency.
- **Efficient:** Better resource utilization and higher throughput.
- **Scalable:** Handles large volumes of data more effectively.

---

### 10. Database Indexing

An index is a data structure that helps the database locate rows faster without performing a full table scan, similar to an index in a book.

**How It Works (B-Tree Index):**
- Data is stored in a sorted tree structure (B-Tree) where each node holds a range of values.
- Without an index, `SELECT * FROM users WHERE email = 'alice@example.com'` triggers a **Full Table Scan** (slow).
- With an index, the database locates the value in the index and jumps directly to the exact table block/row (fast).

**Types of Indexes:**
- **B-Tree Index:** Most common index; sorted structure good for equality and range queries.
- **Hash Index:** Very fast for equality lookups (`=`), not useful for range queries.
- **Composite Index:** Index on multiple columns; useful for multi-condition queries (column order matters).
- **Unique Index:** Ensures all values are unique; automatically created for `PRIMARY KEY`.

**Key Benefits:**
- **Faster Reads:** Speeds up query lookups significantly.
- **Reduces I/O:** Fewer disk reads needed.
- **Better Performance & Scaling:** Handles large datasets and keeps queries fast as data grows.

**Things to Keep in Mind:**
- Slows down write operations (`INSERT`/`UPDATE`/`DELETE`) because indexes must also be updated.
- Consumes extra storage space.
- Too many indexes can degrade performance.
- Need to choose the right columns to index.

---

### 11. Idempotency

Idempotency ensures that making the same request multiple times produces the same result and side effects as executing it once. This is crucial in distributed systems where network timeouts or failures trigger automatic retries.

**Without vs. With Idempotency:**
- **Without Idempotency:** Retries on a `POST /payment` call can charge the user 3 times.
- **With Idempotency:** Client sends a unique `Idempotency-Key: abc-123`. First request processes the payment and stores the result; retries with the same key return the stored response (`200 OK`, `paymentId: pay_001`) without charging again.

**How It Works:**
1. **Client Sends Request with Idempotency Key:** e.g., `POST /payments` with header `Idempotency-Key: order_789`.
2. **Check If Key Exists:** Server checks if the key has already been processed.
3. **Execute or Return Previous Result:** If new, execute the operation and store `(key, response)`. If existing, return the stored response.
4. **Same Response Every Time:** All retries with the same key get the identical response without duplicate effects.

**Key Components:**
- **Unique Key:** Client generates a unique ID per operation (UUID or order ID).
- **Server Storage:** Store the result of the first request (`key + response`).
- **TTL / Expiry:** Retain keys for a fixed period (e.g., 24 hours) to bound storage growth.
- **Same Response:** Return the exact same response for all retries using that key.

**Key Benefits:**
- Prevents duplicate operations (payments, orders, emails).
- Handles retries and network failures safely.
- Ensures data consistency in distributed systems.
- Improves user experience (no double charges).
- Essential for APIs, message queues, and event processing.

**Challenges / Things to Consider:**
- Choosing a good idempotency key strategy.
- Handling key expiry and storage cleanup.
- Ensuring responses are deterministic for the same key.
- Not suitable for operations that must always execute on every call (e.g., append-only logs).

---

### 12. Circuit Breaker

A Circuit Breaker prevents an application from repeatedly calling a failing downstream service. When failures exceed a threshold, it "opens the circuit" and fails fast for a cooldown period before testing recovery in a half-open state.

**States of a Circuit Breaker:**
1. **Closed (Normal):** Requests pass through normally; monitors failures. If failures exceed the threshold (e.g., 5 failures), transitions to Open.
2. **Open (Fail Fast):** Immediately fails all requests without calling the external service. Waits for a cooldown period (e.g., 30 seconds).
3. **Half-Open (Test):** Allows a few test requests (e.g., 1–3 requests) after the cooldown. If they succeed, transitions back to Closed; if they fail, transitions back to Open.

**Example Scenario (Order Service -> Payment API):**
- Payment API fails 5 times (threshold = 5) -> Circuit **OPEN** for 30s -> requests fail fast -> after 30s, **HALF-OPEN** allows 1–3 test requests -> if successful, **CLOSED** and normal traffic resumes.

**Key Benefits:**
- **Improves Resilience:** Prevents cascading failures across services.
- **Reduces Latency:** Fails fast instead of waiting for long timeouts.
- **Protects Resources:** Avoids overwhelming an already failing service.
- **Better User Experience:** Keeps the application responsive.

**Challenges / Things to Consider:**
- Choosing the right failure threshold.
- Setting an appropriate cooldown duration.
- Handling partial failures.
- Deciding how many test requests to allow in the half-open state.
- Not a silver bullet—must be combined with retries, timeouts, and monitoring.

---

### 13. DB Connection Pooling

Database connection pooling maintains a pool of ready-to-use database connections so the application can reuse them instead of opening and closing a new connection for every request.

**Without vs. With Pooling:**
- **Without Pooling:** Every request must `OPEN -> USE -> CLOSE` a connection, which is slow and expensive in CPU, memory, and latency.
- **With Pooling:** Requests `BORROW -> USE -> RETURN` connections from a shared connection pool.

**How It Works:**
1. **Request:** Application needs to run a query.
2. **Borrow:** Gets an available connection from the pool.
3. **Use:** Executes queries using that connection.
4. **Return:** Returns the connection back to the pool for reuse.

**Why It Matters:**
- **Faster Response:** Eliminates connection creation overhead on every request.
- **Better Performance:** More efficient use of database resources.
- **More Stable:** Prevents connection spikes and database connection exhaustion.
- **Reusable:** Same connections serve many requests over time.

---

### 14. Event-Driven Architecture

In Event-Driven Architecture (EDA), services communicate asynchronously by publishing and consuming events through a message broker / event bus rather than making direct synchronous API calls. If one consumer fails, events stay in the broker until the consumer recovers.

**How It Works:**
1. **Publisher** (e.g., Order Service) publishes an event to the **Event Broker / Event Bus** (e.g., Apache Kafka, RabbitMQ).
2. **Event Broker** durably stores events until consumed.
3. **Consumers** (Service B, Service C) consume events independently.

**Event-Driven vs. Traditional (Synchronous API Call):**

| Aspect | Traditional (API Call) | Event-Driven (Event Bus) |
| --- | --- | --- |
| Coupling | Tight coupling between services | Loose coupling between services |
| Failure Impact | Failure in one service can break the flow | Other services continue if one fails |
| Latency / Scale | Real-time calls can add latency | Better scalability and fault tolerance |

**Common Examples:**
- **RabbitMQ:** Message broker enabling reliable messaging via queues and routing.
- **Apache Kafka:** Distributed event streaming platform designed for high throughput and scalability.

**Why It Matters:**
- **Loose Coupling:** Services are independent and easier to scale.
- **Resilience:** Failures do not cascade; the system stays stable.
- **Scalability:** Handles high loads and traffic spikes with ease.
- **Flexibility:** New consumers can subscribe to events without modifying publishers.

---

### 15. Pagination & Sorting

Fetching thousands of records at once increases response time and consumes excessive heap space on the application server. **Pagination** breaks large datasets into smaller chunks (pages), and **Sorting** orders results by a specified field (`asc` or `desc`).

**How It Works:**
1. **Client:** Requests a specific page and sort order (e.g., `GET /api/users?page=2&size=10&sort=age&order=asc`).
2. **Server:** Fetches only the required subset of records (e.g., records 11–20).
3. **Response:** Returns the records along with pagination metadata (`page`, `size`, `totalRecords`, `totalPages`).
4. **Client:** Displays the current page to the user.

**Why It Matters:**
- **Faster Response:** Smaller payload chunks mean faster processing and network transfer.
- **Lower Server Load:** Consumes less memory and reduces CPU utilization.
- **Better User Experience:** Organized, easy-to-navigate views over large datasets.

---

## Backend Interview Questions & Answers

### Topic 1: Backend Fundamentals & Web Basics

**Q1. What is a backend?**
- The server-side part of an application that handles business logic, database operations, authentication, and API endpoints.
- *Examples:* Node.js, Java, Python, Go.

**Q2. What is a frontend?**
- The client-side part of an application that handles the UI and user interactions. It communicates with the backend using APIs.
- *Examples:* React, Next.js, Angular, Vue.

**Q3. How does a web application work?**
1. Client (browser/app) sends a request to the server.
2. Server processes the request.
3. Server interacts with the database.
4. Server sends a response back to the client (usually JSON).

**Q4. What is a server?**
- A computer or program that provides resources or services to other computers (clients) over a network.
- *Examples:* Web server (Nginx), Application server (Node.js, Tomcat).

**Q5. What happens when you enter a URL in the browser?**
1. DNS resolves the domain name to an IP address.
2. Browser sends an HTTP/HTTPS request.
3. Request reaches the web server.
4. Server processes the request (may call the application server and database).
5. Response is sent back and the browser renders the page.

**Q6. What is a client?**
- A device or application that sends requests to a server and consumes the response.
- *Examples:* Web browser, mobile app, frontend application.

**Q7. What is the difference between a Web Server and an Application Server?**

| Web Server | Application Server |
| --- | --- |
| Handles HTTP requests | Runs business logic |
| Serves static files (HTML, CSS, JS, images) | Executes application code (e.g., Node.js, Java) |
| Examples: Nginx, Apache | Examples: Tomcat, Node.js, WildFly |

**Q8. What is the difference between Monolithic and Microservices architecture?**

| Monolithic | Microservices |
| --- | --- |
| Single codebase | Split into small, independent services |
| All features in one application | Each service (e.g., User, Order, Payment) is independent |
| Easier to develop initially | Easier to scale and maintain per service |
| Harder to scale and maintain as it grows | More complex deployment and operations |

**Q9. What is the difference between Stateless and Stateful?**

| Stateless | Stateful |
| --- | --- |
| No session stored on the server | Session/state stored on the server |
| Each request is independent | Server remembers client state |
| Easy to scale horizontally | Harder to scale |
| Example: REST APIs | Example: Traditional web apps, WebSocket sessions |

**Q10. What is the difference between Synchronous and Asynchronous communication?**

| Synchronous | Asynchronous |
| --- | --- |
| Request waits for the response | Does not wait for the response |
| Blocking | Non-blocking |
| Simpler to implement | Better for high-concurrency systems |

---

### Topic 2: HTTP, HTTPS & Web Protocols

**Q1. What is HTTP?**
- HTTP (HyperText Transfer Protocol) is an application-layer protocol used to transfer data between client and server. It works on a request-response model and is stateless.

**Q2. What is HTTPS and how is it different from HTTP?**
- HTTPS is the secure version of HTTP that uses TLS/SSL encryption to protect data in transit, ensuring confidentiality, integrity, and authentication.

| Feature | HTTP | HTTPS |
| --- | --- | --- |
| Security | No encryption | Encrypted (TLS/SSL) |
| Port | 80 | 443 |
| Data Safety | Not secure | Secure |
| Use Case | Internal / non-sensitive | Production / sensitive |

**Q3. What are the different HTTP methods?**
- `GET`: Retrieve data
- `POST`: Create a new resource
- `PUT`: Update an entire resource
- `PATCH`: Partially update a resource
- `DELETE`: Delete a resource
- `HEAD`: Get only response headers
- `OPTIONS`: Get supported HTTP methods

**Q4. What are HTTP status codes? Give some important ones.**
- HTTP status codes indicate the result of a request and are grouped into 5 categories:
  - `1xx` (Informational): `100 Continue`
  - `2xx` (Success): `200 OK`, `201 Created`
  - `3xx` (Redirection): `301 Moved Permanently`, `304 Not Modified`
  - `4xx` (Client Error): `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`
  - `5xx` (Server Error): `500 Internal Server Error`, `502 Bad Gateway`, `503 Service Unavailable`

**Q5. What are HTTP headers? Give some examples.**
- HTTP headers carry metadata about the request or response:

| Header | Purpose |
| --- | --- |
| `Content-Type` | Type of data (e.g., `application/json`) |
| `Authorization` | Auth token (e.g., `Bearer <token>`) |
| `Content-Length` | Size of the request/response body |
| `Accept` | Type of response expected |
| `User-Agent` | Client information (browser/app) |
| `Cache-Control` | Caching rules |
| `Set-Cookie` | Set cookie in browser |

**Q6. What are cookies and how do they work?**
- Cookies are small pieces of data stored in the browser. They are sent automatically with every request to the same domain and are often used for session management, authentication, and tracking.
- Example header:
  ```http
  Set-Cookie: sessionId=abc123; HttpOnly; Secure; Path=/; Max-Age=3600
  ```

**Q7. What is CORS? Why is it needed?**
- CORS (Cross-Origin Resource Sharing) is a security mechanism that allows a server to specify which origins/domains (e.g., `https://app.com` calling `https://api.com`) can access its resources. Browsers block cross-origin requests by default to prevent malicious attacks.

**Q8. What is a WebSocket?**
- WebSocket is a full-duplex communication protocol that enables real-time, bidirectional communication between client and server over a single persistent connection.

**Q9. What is the difference between a web server and a reverse proxy?**
- *(Interview prompt noted in source: compare a web server serving content directly vs. a reverse proxy forwarding client requests to backend servers.)*

---

### Topic 3: REST API & API Design

**Q1. What is a REST API?**
- REST (Representational State Transfer) is an architectural style for designing networked applications. It uses standard HTTP methods to perform CRUD operations on resources and is stateless.

**Q2. What are the principles of REST?**
- Stateless communication
- Client-server architecture
- Uniform interface
- Resource-based URLs
- Use of standard HTTP methods
- Representations (JSON/XML)
- Cacheable responses
- Layered system

**Q3. What are the HTTP methods used in REST APIs?**

| Method | Purpose | Idempotent? |
| --- | --- | --- |
| `GET` | Retrieve resource | Yes |
| `POST` | Create resource | No |
| `PUT` | Update entire resource | Yes |
| `PATCH` | Partially update resource | No (not always) |
| `DELETE` | Delete resource | Yes |

**Q4. What is the difference between `PUT` and `PATCH`?**

| `PUT` | `PATCH` |
| --- | --- |
| Replaces the entire resource | Partially updates the resource |
| Requires full data | Requires only modified fields |
| Idempotent | Not always idempotent |
| Used to overwrite the resource | Used for partial updates (e.g., update only user's email) |

**Q5. How are HTTP status codes categorized in REST APIs?**

| Category | Range | Examples |
| --- | --- | --- |
| Informational | `1xx` | `100 Continue` |
| Success | `2xx` | `200 OK`, `201 Created` |
| Redirection | `3xx` | `301 Moved Permanently`, `304 Not Modified` |
| Client Error | `4xx` | `400 Bad Request`, `401 Unauthorized`, `404 Not Found` |
| Server Error | `5xx` | `500 Internal Server Error`, `502 Bad Gateway` |

**Q6. What is the difference between `401` and `403`?**
- **`401 Unauthorized`:** Client is not authenticated (missing or invalid token/credentials) and needs to provide valid credentials.
- **`403 Forbidden`:** Client is authenticated, but does not have permission to access the resource (e.g., lacks admin rights).

**Q7. How do you design a good REST API?**
- Use meaningful, resource-based URLs.
- Follow standard HTTP methods.
- Return proper HTTP status codes.
- Version your APIs (e.g., `/v1`).
- Use pagination for large datasets.
- Implement filtering, sorting, and searching.
- Follow consistent naming conventions.
- Use proper error handling and clear error messages.

**Q8. What is API versioning? Why is it needed?**
- API versioning maintains multiple versions of an API (e.g., `/v1/users`, `/v2/users`) so breaking changes can be introduced without breaking existing clients.
- **Versioning Strategies:**
  - **URL Versioning:** `/v1/users`
  - **Header Versioning:** `Accept: application/vnd.app.v1+json`
  - **Query Parameter:** `/users?version=1`
  - **Content Negotiation:** Based on media type

---

### Topic 4: Authentication & Authorization

**Q1. What is authentication and authorization?**
- **Authentication:** Verifies who you are (identity).
- **Authorization:** Determines what you are allowed to access (permissions).

**Q2. What is JWT and how does it work?**
- JWT (JSON Web Token) is a compact, self-contained token used for authentication and authorization. It contains user claims in JSON format and is digitally signed (`header.payload.signature`).
- The client sends the JWT in the `Authorization` header, and the server verifies the signature to ensure the token has not been tampered with before granting access.

**Q3. What are the advantages of JWT?**
- Stateless (no server-side session storage required)
- Can be shared across multiple services
- Self-contained (carries user information)
- Works well for microservices
- Supports built-in token expiration
- Lightweight and compact

**Q4. What is the difference between session-based authentication and JWT?**

| Feature | Session-based | JWT |
| --- | --- | --- |
| Storage | Server-side (session store) | Client-side (token) |
| Scalability | Harder (needs shared store) | Easier (stateless) |
| Security | More control on server (easy revocation) | Needs careful handling (expiry/rotation) |
| Performance | Store lookup required | No store lookup needed |
| Use Case | Traditional web apps | Modern web & mobile apps |

**Q5. What is the difference between an access token and a refresh token?**

| Feature | Access Token | Refresh Token |
| --- | --- | --- |
| Purpose | Access protected resources | Obtain a new access token |
| Lifetime | Short (e.g., 15 min) | Long (e.g., days/weeks) |
| Usage | Sent with every API request | Used only when the access token expires |
| Security | Limited impact if leaked | More sensitive; must be stored securely |
| Example | Short-lived JWT | Opaque token or long-lived JWT |

**Q6. What is OAuth 2.0 and where is it used?**
- OAuth 2.0 is an authorization framework that allows third-party applications to access user resources without sharing user passwords/credentials.
- Commonly used for social login (Google, GitHub, Facebook) and delegated API access.

**Q7. How do you securely store passwords?**
- Never store passwords in plain text.
- Use strong adaptive hashing algorithms like `bcrypt`, `scrypt`, or `Argon2`.
- Always use a unique salt for each password.
- Use a sufficient cost factor (e.g., `bcrypt` with 10–12 rounds).
- Example (Node.js):
  ```js
  const bcrypt = require('bcrypt');
  const salt = await bcrypt.genSalt(12);
  const hash = await bcrypt.hash(password, salt);
  ```

**Q8. What is `bcrypt` and why is it used?**
- `bcrypt` is a password hashing algorithm intentionally designed to be slow and computationally expensive. It combines salting and multiple hashing rounds, making it resistant to rainbow-table and brute-force attacks.
- Example:
  ```js
  const bcrypt = require('bcrypt');
  const hashedPassword = await bcrypt.hash('mypassword', 12);
  const isMatch = await bcrypt.compare('mypassword', hashedPassword);
  ```

---

### Topic 5: Node.js Fundamentals & Event Loop

**Q1. What is Node.js?**
- Node.js is a JavaScript runtime built on Chrome's V8 engine that runs JavaScript on the server side. It is event-driven, non-blocking, and uses an event loop for asynchronous operations.

**Q2. What are the key features of Node.js?**
- Event-driven and non-blocking I/O
- Built on the V8 JavaScript engine
- Single-threaded event loop, highly scalable
- Large package ecosystem (npm)
- Cross-platform
- Well-suited for real-time applications (chats, streaming)
- Same language (JavaScript) for frontend and backend
- Lightweight and fast

**Q3. How does Node.js work?**
1. Executes JavaScript using the V8 engine.
2. Uses an event loop to manage asynchronous operations.
3. Offloads I/O operations (file system, network, DB) to `libuv` (and its thread pool).
4. Once an operation completes, its callback is pushed to the event queue.
5. The event loop picks the callback from the queue and executes it on the call stack.

**Q4. What is `npm`?**
- `npm` (Node Package Manager) is the default package manager for Node.js, used to install, manage, and share JavaScript libraries.
- Common commands: `npm init`, `npm install <package>`, `npm install`, `npm uninstall <package>`, `npm update`.

**Q5. What is the V8 engine?**
- V8 is a high-performance open-source JavaScript engine developed by Google that compiles JavaScript directly into native machine code for fast execution. It powers both Chrome and Node.js.

**Q6. What is a module in Node.js?**
- A module is a reusable piece of code. Node.js uses CommonJS (`require` / `module.exports`) by default, and also supports ES Modules (`import` / `export` via `.mjs` or `"type": "module"` in `package.json`).
- Example (CommonJS):
  ```js
  // math.js
  function add(a, b) {
    return a + b;
  }
  module.exports = { add };

  // app.js
  const { add } = require('./math');
  console.log(add(2, 3)); // 5
  ```

**Q7. What is the difference between `require` and `import`?**

| Feature | `require` (CommonJS) | `import` (ES Modules) |
| --- | --- | --- |
| Syntax | `const x = require('x')` | `import x from 'x'` |
| Module Type | CommonJS (legacy default in Node.js) | ES Modules (modern standard) |
| Loading | Synchronous | Asynchronous |
| File / Config | `.js` or `.cjs` | `.mjs` or `"type": "module"` |
| Use Case | Older Node.js projects | Modern Node.js projects |

**Q8. What is a callback function?**
- A callback is a function passed as an argument to another function and executed after an operation completes.
- Example:
  ```js
  fs.readFile('file.txt', 'utf8', (err, data) => {
    if (err) {
      console.log('Error:', err);
    } else {
      console.log('Data:', data);
    }
  });
  ```

**Q9. What is the difference between synchronous and asynchronous code in Node.js?**
- Synchronous code blocks execution until an operation completes; asynchronous code initiates the operation and continues executing other tasks while waiting for a callback/Promise to resolve.

**Q10. What is the `fs` module and how is it used?**
- The built-in `fs` (File System) module is used to read, write, update, and manage files and directories in Node.js.

**Q11. What is the Node.js event loop and how does it work?**
- The event loop is the mechanism that enables Node.js to perform non-blocking asynchronous operations on a single thread by offloading heavy I/O tasks to `libuv` / OS APIs.
- **Execution Steps:**
  1. Execute synchronous code in the call stack.
  2. Offload async operations to OS APIs or `libuv`.
  3. When complete, place callbacks in the appropriate queue.
  4. Event loop checks queues and pushes callbacks onto the call stack.
  5. Callback executes.

**Q12. What are the phases of the Node.js event loop?**
1. **Timers:** Executes `setTimeout()` and `setInterval()` callbacks.
2. **Pending Callbacks:** Executes I/O callbacks deferred to the next loop iteration.
3. **Idle, Prepare:** Internal use only.
4. **Poll:** Retrieves new I/O events and executes I/O callbacks.
5. **Check:** Executes `setImmediate()` callbacks.
6. **Close Callbacks:** Executes close event callbacks (e.g., `socket.on('close', ...)`).

**Q13. What is the difference between `setTimeout`, `setImmediate`, and `process.nextTick`?**

| Feature | `setTimeout` | `setImmediate` | `process.nextTick` |
| --- | --- | --- | --- |
| Execution | Runs in Timers phase | Runs in Check phase | Runs before the next event loop phase/iteration |
| Delay | Minimum delay (e.g., `0ms`) | No minimum delay | No delay (highest priority) |
| Use Case | Delay execution | Execute after current I/O poll phase | Execute immediately after current operation |

**Q14. Explain the execution order of the following code:**
```js
console.log('Start');
setTimeout(() => console.log('setTimeout'), 0);
setImmediate(() => console.log('setImmediate'));
process.nextTick(() => console.log('nextTick'));
Promise.resolve().then(() => console.log('Promise'));
console.log('End');
```
- **Output (most common):**
  1. `Start`
  2. `End`
  3. `nextTick`
  4. `Promise`
  5. `setTimeout` (or `setImmediate`)
  6. `setImmediate` (or `setTimeout`)
- *Note:* In the main module, the order between `setTimeout(..., 0)` and `setImmediate()` can vary depending on system timing, whereas inside an I/O callback `setImmediate` always runs before `setTimeout`.

**Q15. What is the `libuv` thread pool?**
- `libuv` is a C library used by Node.js to handle asynchronous I/O operations. It provides a thread pool (default size: `4`) for tasks like file system operations, DNS lookups, crypto, and compression.
- You can configure the pool size using the environment variable `UV_THREADPOOL_SIZE`.

**Q16. What is the difference between blocking and non-blocking I/O?**

| Blocking I/O | Non-blocking I/O |
| --- | --- |
| Blocks the execution thread until complete | Does not block the execution thread; uses callbacks/Promises |
| Slower and less scalable under concurrency | Faster and more efficient for I/O-heavy workloads |
| Traditional synchronous model | Event-driven Node.js model |
| Example: `fs.readFileSync()` | Example: `fs.readFile()` |

**Q17. What are streams in Node.js?**
- Streams read or write data in chunks instead of loading the entire dataset into memory, making them ideal for large files and network payloads.
- **Types:** `Readable`, `Writable`, `Duplex`, `Transform` (e.g., `readable.pipe(transform).pipe(writable)` for compression).

---

### Topic 6: Java & JVM Backend Concepts

**Q1. What is Java and what are its key features?**
- Java is a high-level, object-oriented programming language developed by Sun Microsystems. It is platform-independent and widely used in backend development.
- **Key Features:** Object-oriented, platform-independent (Write Once, Run Anywhere), robust and secure, multithreading support, rich standard library, high performance (via JIT), automatic memory management (Garbage Collection), backward compatibility, and large community support.

**Q2. What are JVM, JRE, and JDK?**
- **JVM (Java Virtual Machine):** Executes Java bytecode (`.class`).
- **JRE (Java Runtime Environment):** JVM + standard libraries required to run Java programs.
- **JDK (Java Development Kit):** JRE + development tools (`javac`, debugger, etc.) required to develop and run Java programs (`JDK > JRE > JVM`).

**Q3. What is the Java compilation and execution process?**
1. Write source code (`.java` file).
2. Compile using `javac` into platform-independent bytecode (`.class` file).
3. Bytecode is loaded and executed by the JVM.
4. JVM interprets and compiles hot bytecode into native machine code using the JIT (Just-In-Time) compiler.

**Q4. What are the different memory areas in the JVM?**

| Memory Area | Used For |
| --- | --- |
| Method Area | Stores class metadata, static variables, and method bytecode |
| Heap | Stores objects and instance variables |
| Stack | Stores method call frames and local variables |
| PC Register | Stores the address of the current instruction |
| Native Method Stack | Used for native (C/C++) method calls |

**Q5. What is Garbage Collection in Java?**
- Garbage Collection (GC) is an automatic memory management process in the JVM that identifies and removes unreferenced objects from the Heap.
- **Popular GC Algorithms:**
  - **Serial GC:** For small single-threaded applications.
  - **Parallel GC:** Throughput-focused collector.
  - **CMS (Concurrent Mark Sweep):** Legacy low-pause old-gen collector.
  - **G1 GC (Garbage-First):** Default collector for large apps, balancing throughput and pause times.
  - **ZGC:** Low-latency collector for large heaps.
  - **Shenandoah:** Low-pause-time collector.

**Q6. Differentiate between Stack and Heap memory in Java.**

| Stack Memory | Heap Memory |
| --- | --- |
| Stores method calls and local variables | Stores objects and instance variables |
| Small size | Large size |
| Managed automatically when method exits | Managed by Garbage Collector |
| Faster access | Slower than stack |
| Thread-specific | Shared among all threads |

**Q7. What is the difference between `==` and `equals()` in Java?**

| `==` (Equality Operator) | `equals()` Method |
| --- | --- |
| Compares values for primitives and memory references for objects | Compares logical content of objects (when overridden) |
| Faster | Slightly slower |
| Cannot be overridden | Can be overridden |

```java
String a = new String("hello");
String b = new String("hello");
System.out.println(a == b);      // false (different object references)
System.out.println(a.equals(b)); // true (same content)
```

**Q8. What is a constructor in Java? What are its types?**
- A constructor is a special method used to initialize objects. It has the same name as the class and has no return type.
- **Types:** Default constructor, Parameterized constructor, Copy constructor (custom).
```java
class User {
  String name;
  User() { this.name = "Unknown"; }           // Default
  User(String name) { this.name = name; }     // Parameterized
}
```

---

### Topic 7: Databases & SQL for Backend

**Q1. What is a database and what are its types?**
- A database is an organized collection of structured data stored and managed efficiently.
- **Types:**
  - **Relational Database (SQL):** MySQL, PostgreSQL, Oracle
  - **NoSQL Database:** MongoDB, Cassandra, DynamoDB
  - **In-Memory Database:** Redis
  - **Columnar Database:** ClickHouse

**Q2. What is the difference between SQL and NoSQL?**

| Feature | SQL (Relational) | NoSQL (Non-Relational) |
| --- | --- | --- |
| Data Model | Tables (structured) | Document, Key-Value, Column, Graph |
| Schema | Fixed schema | Flexible schema |
| Scalability | Primarily vertical scaling | Horizontal scaling |
| Transactions | ACID compliant | Usually eventual consistency |
| Examples | MySQL, PostgreSQL, Oracle | MongoDB, Cassandra, Redis, DynamoDB |

**Q3. What are the ACID properties?**
- **Atomicity:** All or nothing—either all operations in a transaction succeed or none take effect.
- **Consistency:** Database remains in a valid state before and after the transaction.
- **Isolation:** Concurrent transactions do not interfere with each other.
- **Durability:** Once committed, changes are permanently stored even after a crash.

**Q4. What is normalization? Why is it used?**
- Normalization organizes data into smaller related tables to reduce redundancy and improve data integrity.

| Normal Form | Condition |
| --- | --- |
| `1NF` | Eliminate duplicate columns; atomic values only |
| `2NF` | `1NF` + no partial dependency |
| `3NF` | `2NF` + no transitive dependency |
| `BCNF` | Stronger version of `3NF` |

**Q5. What is indexing? How does it work?**
- An index is a data structure (such as a B-Tree or Hash) that speeds up data retrieval operations. Like a book index, it allows the database to locate rows quickly (e.g., `WHERE id = 10`) without scanning the entire table.

**Q6. Explain the different types of indexes.**

| Index Type | Use Case |
| --- | --- |
| Primary Index | Automatically created for `PRIMARY KEY` |
| Unique Index | Ensures all values in column(s) are unique |
| Composite Index | Index spanning multiple columns |
| Full-Text Index | Text search queries (e.g., in MySQL) |
| Hash Index | Equality lookups / in-memory stores |
| B-Tree Index | Most common index in MySQL and PostgreSQL |
| Bitmap Index | Low-cardinality columns |
| Spatial Index | Geospatial data |

**Q7. What is the difference between `INNER JOIN` and `LEFT JOIN`?**
- **`INNER JOIN`:** Returns only matching records present in both tables.
- **`LEFT JOIN`:** Returns all records from the left table and matching records from the right table (`NULL` if no match).

**Q8. What is the difference between `DELETE`, `TRUNCATE`, and `DROP`?**

| Feature | `DELETE` | `TRUNCATE` | `DROP` |
| --- | --- | --- | --- |
| Type | DML | DDL | DDL |
| Removes | Selected rows | All rows | Entire table structure and data |
| `WHERE` clause | Yes | No | No |
| Rollback | Yes | No (in most DBs) | No |
| Resets identity | No | Yes | Yes (table removed) |
| Performance | Slower | Faster | Fastest |

**Q9. Write a SQL query to find the second highest salary.**
- *(SQL coding prompt from interview bank.)*

**Q10. Write a SQL query to find duplicate records based on a column.**
- *(SQL coding prompt from interview bank.)*

---

### Topic 8: Express.js Fundamentals

**Q1. What is Express.js and why is it used?**
- Express.js is a minimal, lightweight, and unopinionated web application framework for Node.js. It simplifies building web servers, REST APIs, and web applications by providing routing, middleware, request/response helpers, and other utilities.

**Q2. What are the key features of Express.js?**
- Minimal and lightweight
- Flexible routing for endpoints
- Middleware support
- Easy integration with databases (MongoDB, MySQL, PostgreSQL, etc.)
- Template engine support (EJS, Pug, etc.)
- Centralized error handling
- Built-in request/response utilities
- Large community and rich npm ecosystem

**Q3. What is routing in Express.js? How do you define routes?**
- Routing maps incoming client requests (URLs + HTTP methods like `GET`, `POST`, `PUT`, `DELETE`, `PATCH`) to handler functions.
```js
const express = require('express');
const app = express();

app.get('/', (req, res) => res.send('Home page'));
app.post('/user', (req, res) => res.send('Create User'));
```

**Q4. What is middleware in Express.js?**
- Middleware functions have access to `req`, `res`, and `next` in the request-response cycle. They can execute code, modify `req`/`res`, end the cycle, or pass control to `next()`.
- **Common Use Cases:** Logging, authentication, request body parsing, error handling, CORS, static file serving.
```js
app.use((req, res, next) => {
  console.log('Request URL:', req.url);
  next();
});
```

**Q5. What is the difference between `app.use()` and route middleware?**

| Feature | `app.use()` | Route Middleware |
| --- | --- | --- |
| Scope | Global or path-prefix across routes | Specific to a single route |
| Usage | `app.use(middleware)` | `app.get('/path', middleware, handler)` |
| Execution | Runs for every matching request | Runs only for that specific route |

**Q6. What is the difference between `app.use()` and `app.get()` in Express.js?**
- `app.use()` mounts middleware and handles all HTTP methods matching the path prefix.
- `app.get()` is a route handler that only handles HTTP `GET` requests for a specific route.

**Q7. How do you parse JSON and request bodies in Express.js?**
- Use built-in middleware `express.json()` to parse JSON payloads into `req.body`. Other built-in parsers include `express.urlencoded()` (form data) and `express.text()` (plain text).
```js
app.use(express.json());
app.post('/user', (req, res) => {
  console.log(req.body);
});
```

**Q8. How do you serve static files in Express.js?**
- Use `express.static('public')` to serve HTML, CSS, images, and other static assets.
```js
app.use(express.static('public'));
// Access http://localhost:3000/index.html or /style.css
```

**Q9. How do you structure a typical or scalable Express.js application?**
- Follow a modular MVC / layered folder structure to separate concerns and improve maintainability:
  ```text
  /project
    config/       # DB, env, etc.
    controllers/  # Request handlers / business orchestration
    routes/       # API route definitions
    models/       # Database models
    middlewares/  # Auth, validation, error handlers
    services/     # Business logic
    utils/        # Helper functions
    app.js        # Express app setup
    server.js     # HTTP server startup
    package.json
    .env
  ```

**Q10. What is the purpose of `app.js` and `server.js`?**
- `app.js` configures the Express application (middleware, routes, error handling) and exports `app`.
- `server.js` imports `app` and starts the HTTP server listening on a port.
```js
// app.js
const express = require('express');
const app = express();
app.use(express.json());
app.use('/api/users', userRoutes);
module.exports = app;

// server.js
const app = require('./app');
const PORT = process.env.PORT || 3000;
app.listen(PORT, () => console.log(`Server running on port ${PORT}`));
```

**Q11. How do you connect Express.js with a database (e.g., MongoDB)?**
- Use database drivers/ODMs such as `mongoose` (MongoDB), `mysql2` (MySQL), `pg` (PostgreSQL), or `redis` (Redis).
```js
const mongoose = require('mongoose');
mongoose
  .connect(process.env.MONGO_URI)
  .then(() => console.log('MongoDB connected'))
  .catch((err) => console.error('Connection error:', err));
```

**Q12. What are controllers in Express.js?**
- Controllers encapsulate request-handling and business logic so route files stay clean and maintainable.
```js
const getUser = async (req, res) => {
  try {
    const users = await User.find();
    res.json(users);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
};
module.exports = { getUser };
```

**Q13. What are models in Express.js (with MongoDB)?**
- Models define the structure and constraints of database records using a schema.
```js
const mongoose = require('mongoose');
const userSchema = new mongoose.Schema({
  name: String,
  email: { type: String, unique: true },
  age: Number,
});
module.exports = mongoose.model('User', userSchema);
```

**Q14. What is the difference between synchronous and asynchronous route handlers?**

| Feature | Synchronous | Asynchronous |
| --- | --- | --- |
| Execution | Blocks the event loop | Non-blocking |
| Performance | Slower under I/O | Faster and scalable |
| Use Case | Simple in-memory calculations | I/O operations (DB, API calls) |

**Q15. How do you handle `404` (Not Found) errors in Express.js?**
- Add a catch-all middleware at the end of all defined routes:
```js
app.use((req, res, next) => {
  res.status(404).json({ message: 'Route not found' });
});
```

**Q16. How do you implement centralized error handling, async error catching, and custom error classes in Express.js?**
- Define a global error-handling middleware with 4 parameters `(err, req, res, next)` **after all routes**.
- Wrap `async` route handlers with an `asyncHandler` helper so rejected promises forward automatically to `next(err)`.
- Create custom `AppError` classes for consistent status codes and messages, and hide stack traces in production (`NODE_ENV !== 'development'`).
```js
class AppError extends Error {
  constructor(message, statusCode) {
    super(message);
    this.statusCode = statusCode;
  }
}

const asyncHandler = (fn) => (req, res, next) =>
  Promise.resolve(fn(req, res, next)).catch(next);

// Global Error Middleware (must be last)
const errorHandler = (err, req, res, next) => {
  console.error(err.stack);
  const statusCode = err.statusCode || 500;
  res.status(statusCode).json({
    success: false,
    message: err.message || 'Internal Server Error',
    ...(process.env.NODE_ENV === 'development' && { stack: err.stack }),
  });
};
app.use(errorHandler);
```

---

### Topic 9: Express.js Middleware, Security & Operations

**Q1. What is a cookie and how do you use it in Express.js?**
- A cookie is small data stored in the user's browser (limited to ~4KB) for session state or user preferences. Use `cookie-parser` to read cookies and `res.cookie()` to set them.
- **Common Options:** `httpOnly`, `secure`, `maxAge`, `expires`, `sameSite`.
```js
const cookieParser = require('cookie-parser');
app.use(cookieParser());

app.get('/set', (req, res) => {
  res.cookie('token', 'abc123', { httpOnly: true, maxAge: 24 * 60 * 60 * 1000 });
  res.send('Cookie set');
});
app.get('/get', (req, res) => {
  console.log(req.cookies.token);
});
```

**Q2. What is a session in Express.js and how is it different from a cookie?**
- A session stores user data on the **server** (accessed via `req.session`), while only a session ID (`connect.sid`) is stored in the client cookie. Use `express-session` to manage sessions.

| Feature | Cookie | Session |
| --- | --- | --- |
| Storage | Client (browser) | Server |
| Data Size | Limited (~4KB) | Larger |
| Security | Less secure | More secure |
| Middleware | `cookie-parser` | `express-session` |

**Q3. What is CORS and how do you enable it in Express.js?**
- CORS allows a web app on one origin to access resources on another origin. Use the `cors` middleware to configure `origin`, `methods`, `allowedHeaders`, `exposedHeaders`, and `credentials`.
```js
const cors = require('cors');
app.use(
  cors({
    origin: 'https://example.com',
    methods: ['GET', 'POST', 'PUT', 'DELETE'],
    allowedHeaders: ['Content-Type', 'Authorization'],
    credentials: true,
  })
);
```

**Q4. How do you use environment variables in Express.js?**
- Use the `dotenv` package to load variables from a `.env` file into `process.env`, keeping secrets (DB URIs, JWT secrets, API keys) out of source code and supporting per-environment configurations.
```js
require('dotenv').config();
const PORT = process.env.PORT || 3000;
```

**Q5. How do you implement authentication using JWT in Express.js?**
- Use `jsonwebtoken` to sign a token on login and verify it from the `Authorization` header in an authentication middleware to protect routes.
```js
const jwt = require('jsonwebtoken');

// Generate token
const token = jwt.sign(
  { userId: user._id, email: user.email },
  process.env.JWT_SECRET,
  { expiresIn: '1h' }
);

// Auth middleware
const authenticate = (req, res, next) => {
  const token = req.headers.authorization;
  if (!token) return res.status(401).json({ message: 'No token' });
  jwt.verify(token, process.env.JWT_SECRET, (err, decoded) => {
    if (err) return res.status(403).json({ message: 'Invalid token' });
    req.user = decoded;
    next();
  });
};
```

**Q6. How do you implement rate limiting in Express.js?**
- Use `express-rate-limit` to restrict requests per IP within a time window and return `429 Too Many Requests` when exceeded, protecting against abuse and DDoS attacks.
- **Options:** `windowMs`, `max`, `message`, `skip`, `keyGenerator`.
```js
const rateLimit = require('express-rate-limit');
const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // 100 requests per IP
  message: 'Too many requests, try again later',
});
app.use(limiter);
```

**Q7. How do you implement input validation and sanitization in Express.js?**
- Use `express-validator` or `Joi` to validate and sanitize incoming request data, preventing invalid payloads and XSS/SQL injection attacks.
```js
const { body, validationResult } = require('express-validator');
app.post(
  '/register',
  body('email').isEmail(),
  body('password').isLength({ min: 6 }),
  (req, res) => {
    const errors = validationResult(req);
    if (!errors.isEmpty()) {
      return res.status(400).json({ errors: errors.array() });
    }
    res.send('Valid input');
  }
);
```

**Q8. How do you secure an Express.js application?**
- Use `helmet` for secure HTTP headers (`X-DNS-Prefetch-Control`, `X-Content-Type-Options`, `Referrer-Policy`, `Content-Security-Policy`).
- Use `cors` to restrict allowed origins.
- Use `express-rate-limit` to prevent abuse.
- Validate and sanitize inputs (`express-validator`) to prevent XSS/SQL injection.
- Use `hpp` to prevent HTTP parameter pollution.
- Store secrets in environment variables (`dotenv`), enforce HTTPS, hide stack traces in production, and keep dependencies updated.

**Q9. How do you implement API versioning in Express.js?**
- Common strategies: **URL-based** (`/api/v1`, `/api/v2`), **Header-based** (`Accept-Version`), or **Query parameter**. URL-based versioning is most common:
```js
app.use('/api/v1', require('./routes/v1'));
app.use('/api/v2', require('./routes/v2'));
```

**Q10. How do you implement request timeouts in Express.js?**
- Use `connect-timeout` middleware (or custom `setTimeout`) and check `req.timedout` to handle long-running DB/API calls gracefully.
```js
const timeout = require('connect-timeout');
app.use(timeout('5s'));
app.use((req, res, next) => {
  if (!req.timedout) next();
});
```

**Q11. How do you implement compression in Express.js?**
- Use the `compression` middleware to gzip response bodies, reducing payload size, saving bandwidth, and improving performance for JSON/HTML responses.
```js
const compression = require('compression');
app.use(compression());
```

**Q12. How do you handle database transactions in Express.js?**
- Use database transactions (e.g., MongoDB sessions or SQL `BEGIN`/`COMMIT`/`ROLLBACK`) to ensure data consistency across multi-step operations.

**Q13. How do you implement caching in Express.js?**
- Use `node-cache` for single-instance in-memory caching or **Redis** (or Memcached) for distributed multi-instance caching using the cache-aside pattern with TTL expiration and invalidation on updates.
```js
// Redis example
const redis = require('redis');
const client = redis.createClient();
await client.connect();

app.get('/products', async (req, res) => {
  const cacheKey = 'products:list';
  const cachedData = await client.get(cacheKey);
  if (cachedData) return res.json(JSON.parse(cachedData));

  const data = await getProductsFromDB();
  await client.setEx(cacheKey, 3600, JSON.stringify(data));
  res.json(data);
});
```

**Q14. How do you implement logging and analytics in Express.js?**
- Use `morgan` for HTTP request logging (formats: `'dev'`, `'combined'`, `'common'`, `'tiny'`) and `winston` or `pino` for structured application/error logs written to files or external tools (Datadog, New Relic).
- **What to log:** API requests, response times, error logs, user activity, important events.
```js
const morgan = require('morgan');
const winston = require('winston');
const fs = require('fs');

const accessLogStream = fs.createWriteStream('logs/access.log', { flags: 'a' });
app.use(morgan('combined', { stream: accessLogStream }));

const logger = winston.createLogger({
  transports: [new winston.transports.Console(), new winston.transports.File({ filename: 'app.log' })],
});
```

**Q15. How do you implement unit and integration testing in Express.js?**
- Use **Jest** (or Mocha + Chai, Sinon for mocks) for unit tests (controllers, services) and **Supertest** for API/integration tests (endpoints, status codes, response payloads, validation, auth, error handling).
```js
const request = require('supertest');
const app = require('../app');

test('GET /api/users should return 200', async () => {
  const res = await request(app).get('/api/users').expect(200);
  expect(Array.isArray(res.body)).toBe(true);
});
```

**Q16. How do you implement API documentation using Swagger in Express.js?**
- Use `swagger-jsdoc` and `swagger-ui-express` to auto-generate interactive OpenAPI 3.0 documentation for testing APIs and onboarding developers.
```js
const swaggerJsdoc = require('swagger-jsdoc');
const swaggerUi = require('swagger-ui-express');
const specs = swaggerJsdoc({
  definition: { openapi: '3.0.0', info: { title: 'My API', version: '1.0.0' } },
  apis: ['./routes/*.js'],
});
app.use('/api-docs', swaggerUi.serve, swaggerUi.setup(specs));
```

**Q17. How do you implement health checks and monitoring in Express.js?**
- Create a `/health` endpoint that verifies dependencies (DB `SELECT 1`, `redis.ping()`) and integrate monitoring tools like Prometheus, Grafana, Datadog, New Relic, or AWS CloudWatch.
```js
app.get('/health', async (req, res) => {
  try {
    await db.query('SELECT 1');
    await redis.ping();
    res.json({ status: 'OK', timestamp: new Date(), services: { db: 'OK', redis: 'OK' } });
  } catch (err) {
    res.status(500).json({ status: 'ERROR' });
  }
});
```

**Q18. How do you implement graceful shutdown in Express.js?**
- Listen for `SIGINT` and `SIGTERM` signals, stop accepting new requests, finish ongoing requests, close DB/Redis connections, and release file handles.
```js
const server = app.listen(3000, () => console.log('Running on port 3000'));
const shutdown = async () => {
  await db.close();
  await redis.quit();
  server.close(() => console.log('Server closed'));
};
process.on('SIGINT', shutdown);
process.on('SIGTERM', shutdown);
```

**Q19. How do you optimize the performance of an Express.js application?**
- Use Node.js `cluster` module or PM2 for multi-core CPU utilization.
- Implement caching (Redis / in-memory).
- Optimize DB queries and add proper indexes.
- Enable gzip compression and use pagination.
- Write non-blocking `async/await` code and monitor bottlenecks.
```js
const cluster = require('cluster');
const os = require('os');
if (cluster.isMaster) {
  for (let i = 0; i < os.cpus().length; i++) cluster.fork();
} else {
  const app = require('../app');
  app.listen(3000);
}
```

**Q20. What are the best practices while building a production Express.js application?**
- Use a modular project structure (MVC / layered).
- Validate and sanitize all inputs (`express-validator`).
- Use environment variables (`dotenv`).
- Use `async/await` with centralized error handling.
- Add structured logging (`morgan`, `winston`).
- Implement authentication & authorization (`jsonwebtoken`).
- Apply rate limiting and security headers (`express-rate-limit`, `helmet`, `cors`).
- Write modular reusable code, automated tests, and Swagger API documentation (`swagger-ui-express`).

**Q21. How do you deploy an Express.js application in production?**
- *(Deployment scenario prompt from interview bank—typically involves process managers like PM2, Docker containers, reverse proxy like Nginx, environment variables, HTTPS, and CI/CD.)*

---

### Topic 10: Express.js Real-World Scenarios

**Q1. How do you handle file and image uploads (including validation and AWS S3 storage) in Express.js?**
- Use `multer` to parse `multipart/form-data` (`upload.single()`, `upload.array()`, `upload.fields()`).
- Access file metadata via `req.file` (`fieldname`, `originalname`, `path`, `mimetype`, `size`).
- Validate file mimetype, size limits, and file count; generate unique filenames; and optionally scan files.
- For cloud storage, use `multer.memoryStorage()` and `@aws-sdk/client-s3` (`PutObjectCommand`) to upload to S3 and save the returned file URL in the database.
```js
const multer = require('multer');
const { S3Client, PutObjectCommand } = require('@aws-sdk/client-s3');

const upload = multer({
  storage: multer.memoryStorage(),
  limits: { fileSize: 5 * 1024 * 1024 }, // 5MB
  fileFilter: (req, file, cb) => {
    const allowedTypes = ['image/png', 'image/jpeg'];
    if (!allowedTypes.includes(file.mimetype)) {
      return cb(new Error('Invalid file type'), false);
    }
    cb(null, true);
  },
});

const s3 = new S3Client({ region: 'ap-south-1' });
app.post('/upload', upload.single('file'), async (req, res) => {
  await s3.send(
    new PutObjectCommand({
      Bucket: process.env.AWS_BUCKET,
      Key: `${Date.now()}-${req.file.originalname}`,
      Body: req.file.buffer,
      ContentType: req.file.mimetype,
    })
  );
  res.send('File uploaded to S3');
});
```

**Q2. How do you implement file downloads in Express.js?**
- Use `res.download()` (sends file as an attachment triggering browser download) or `res.sendFile()` (serves file inline for viewing in browser), with error handling.
```js
app.get('/download', (req, res) => {
  const filePath = path.join(__dirname, 'files', 'notes.pdf');
  res.download(filePath, 'express_notes.pdf', (err) => {
    if (err) res.status(500).send('Error downloading file');
  });
});
```

**Q3. How do you implement search, filtering, sorting, and pagination in Express.js?**
- Read `page`, `limit`, `search`, `sort`, and filter parameters (e.g., `category`) from `req.query`, build a dynamic query, compute `skip = (page - 1) * limit`, and return paginated data with total count. Use indexed fields and consider cursor-based pagination for very large datasets.
```js
app.get('/products', async (req, res) => {
  const { search, category, page = 1, limit = 10, sort = 'name' } = req.query;
  const query = {
    ...(search && { title: { $regex: search, $options: 'i' } }),
    ...(category && { category }),
  };
  const skip = (Number(page) - 1) * Number(limit);
  const [data, total] = await Promise.all([
    Product.find(query).sort({ [sort]: 1 }).skip(skip).limit(Number(limit)),
    Product.countDocuments(query),
  ]);
  res.json({ page: Number(page), limit: Number(limit), total, data });
});
```

**Q4. How do you build a REST API for a blog or CMS system in Express.js?**
- Design CRUD routes (`GET /posts`, `GET /posts/:id`, `POST /posts`, `PUT /posts/:id`, `DELETE /posts/:id`, `GET /categories`) backed by controllers and a `Post` schema (`title`, `content`, `category`, `author`, `isPublished`, `createdAt`, `updatedAt`), adding validation, pagination, search, and admin/editor auth.

**Q5. How do you implement Role-Based Access Control (RBAC) in Express.js?**
- Create a `checkRole(roles)` middleware that inspects `req.user.role` (e.g., `admin`, `editor`, `user`) after JWT authentication and allows or denies access.
```js
const checkRole = (roles) => (req, res, next) => {
  if (!req.user || !roles.includes(req.user.role)) {
    return res.status(403).send('Access Denied');
  }
  next();
};
```

**Q6. How do you implement email sending, email verification, and password reset in Express.js?**
- Use `nodemailer` (with Gmail, SendGrid, Mailgun, or AWS SES) for transactional emails (OTP, welcome, notifications, password reset).
- For verification/password reset: generate a secure token, store it with `tokenExpiry` in DB/cache, email the verification link, and validate token + expiry on `/verify`.
```js
app.get('/verify', async (req, res) => {
  const { token } = req.query;
  const user = await User.findOne({
    emailToken: token,
    tokenExpiry: { $gt: Date.now() },
  });
  if (!user) return res.status(400).send('Invalid or expired token');
  user.isVerified = true;
  user.emailToken = null;
  await user.save();
  res.send('Email verified');
});
```

**Q7. How do you implement real-time communication, chat, and notifications in Express.js?**
- Attach `socket.io` to `http.createServer(app)` for bidirectional WebSocket communication (live notifications, chat rooms, online users, collaborative tools, live tracking). Store chat/notifications in DB if persistence is needed, and use a Redis adapter to scale across multiple server instances.
```js
const http = require('http');
const { Server } = require('socket.io');
const server = http.createServer(app);
const io = new Server(server, { cors: { origin: '*' } });

io.on('connection', (socket) => {
  socket.on('message', (msg) => io.emit('message', msg));
  socket.on('sendNotification', (data) => {
    io.to(data.userId).emit('notification', data);
  });
});
```

**Q8. How do you implement cron jobs and background job queues in Express.js?**
- **Scheduled Tasks (`node-cron` / `agenda`):** Run recurring jobs (daily reports, data cleanup, third-party sync) using cron expressions (`minute hour day-of-month month day-of-week`, e.g., `'0 2 * * *'` for daily at 2 AM, `'*/5 * * * *'` for every 5 minutes).
- **Background Job Queues (`Bull` / `BullMQ` with Redis):** Offload heavy async tasks (sending emails, generating reports, processing uploads) out of the HTTP request cycle.

**Q9. How do you implement soft delete in Express.js?**
- Mark records with `isDeleted: true` and `deletedAt: new Date()` instead of permanently removing them, preserving audit logs, history, and data recovery.
```js
await User.updateOne({ _id: id }, { isDeleted: true, deletedAt: new Date() });
```

**Q10. How do you implement localization (i18n) in Express.js?**
- Use `i18n` middleware with per-language JSON translation files (e.g., `locales/en.json`, `locales/hi.json`) and detect the user's locale from headers, query parameters, or cookies.
```js
const i18n = require('i18n');
i18n.configure({
  locales: ['en', 'hi'],
  directory: __dirname + '/locales',
  defaultLocale: 'en',
  queryParameter: 'lang',
});
app.use(i18n.init);
app.get('/greet', (req, res) => res.json({ message: res.__('welcome') }));
```

### Express.js Interview Preparation Summary
- Master core concepts: middleware, routing, error handling, and the request-response cycle.
- Follow best practices for security, performance, scalability, and maintainability.
- Be comfortable implementing real-world scenarios: authentication, file upload, caching, background jobs, logging, and deployment.
- Practice coding and system design questions alongside theory.

---

## Backend Production Engineering Concepts (1–111)

### Concepts 1–19
1. Rate Limiting
2. Caching
3. Load Balancing
4. Reverse Proxies
5. API Gateways
6. CI/CD
7. Docker
8. Kubernetes
9. Service Discovery
10. Circuit Breakers
11. Timeouts
12. Retries
13. Exponential Backoff
14. Idempotency
15. Message Queues
16. Pub/Sub
17. Event-Driven Architecture
18. Distributed Transactions
19. Saga Pattern

### Concepts 20–41
20. Dead Letter Queues
21. Cron Jobs
22. WebSockets
23. Long Polling
24. Server-Sent Events
25. Database Indexing
26. Query Optimization
27. N+1 Queries
28. Connection Pooling
29. Read Replicas
30. Sharding
31. Partitioning
32. Replication
33. Leader Election
34. CAP Theorem
35. Eventual Consistency
36. Optimistic Locking
37. Pessimistic Locking
38. Distributed Locks
39. Race Conditions
40. Deadlocks
41. Memory Leaks

### Concepts 42–59
42. Garbage Collection
43. Thread Safety
44. Backpressure
45. Autoscaling
46. Horizontal Scaling
47. Vertical Scaling
48. CDN
49. Edge Caching
50. Cache Invalidation
51. Feature Flags
52. Blue-Green Deployment
53. Canary Releases
54. Rolling Deployments
55. Rollbacks
56. Health Checks
57. Liveness & Readiness Probes
58. Monitoring
59. Logging

### Concepts 60–82
60. Distributed Tracing
61. Metrics
62. Alerts
63. SLOs
64. SLIs
65. Error Budgets
66. Observability
67. Secrets Management
68. IAM
69. OAuth
70. JWT Rotation
71. TLS
72. Encryption at Rest
73. Encryption in Transit
74. WAF
75. DDoS Protection
76. CORS
77. CSRF
78. SQL Injection
79. XSS
80. SSRF
81. Database Migrations
82. Schema Versioning

### Concepts 83–101
83. Disaster Recovery
84. Backups
85. Failover
86. Multi-Region Deployment
87. Chaos Engineering
88. Cost Optimization
89. Cold Starts
90. Serverless Limits
91. Latency
92. Throughput
93. P99 Latency
94. Tail Latency
95. Network Partitions
96. Clock Skew
97. DNS
98. TCP vs UDP
99. HTTP/2 & HTTP/3
100. gRPC
101. Webhooks

### Concepts 102–111
102. API Versioning
103. Infrastructure as Code (IaC)
104. Configuration Management
105. Build Systems
106. Feature Toggles
107. Postmortems
108. Incident Management
109. On-Call Systems
110. Reliability Engineering
111. Scalable Backend Systems

---

# Backend & System Design Interview Questions

---

## Backend Interview Questions

### Backend Development Fundamentals

1. **Q1. What is Backend Development?**
   - Backend development refers to building and maintaining the server-side part of a web application.
   - It handles business logic, database operations, authentication, APIs, server configuration, and everything users do not see directly.
   - The backend communicates with the frontend through APIs (usually HTTP) and interacts with databases, caches, message queues, and other services.
   - **Role of Backend in a Web App:** `Frontend (Client: HTML, CSS, JS)` --(HTTP Request)--> `Backend (Server: Business Logic, APIs, Auth)` <--> `Database (MySQL, PostgreSQL, MongoDB, etc.)` --(HTTP Response: JSON / HTML)--> `Frontend`.

2. **Q2. What is the difference between Frontend and Backend?**

   | Aspect | Frontend | Backend |
   | --- | --- | --- |
   | **What it is** | User interface (UI) | Server-side logic |
   | **Languages** | HTML, CSS, JavaScript | Python, Java, Node.js, Go, PHP, etc. |
   | **Runs on** | Browser | Server |
   | **Handles** | UI/UX, user interaction | Business logic, data processing, authentication |
   | **Interacts with** | Backend via APIs | Database, external services |
   | **Output** | UI (web pages) | Data (JSON, HTML, etc.) |

3. **Q3. What is Client-Server Architecture?**
   - A client (e.g., browser, mobile app, another service) sends a request to a server, and the server processes it and returns a response.
   - Multiple clients can communicate with a single server.
   - Common in web applications, mobile apps, and microservices.
   - **Request-Response Flow:** `Client` --(HTTP Request)--> `Server (handles requests, runs business logic)` <--> `Database` --(HTTP Response)--> `Client`.

4. **Q4. What is the Backend Request-Response Lifecycle?**
   1. Client sends an HTTP request (`GET`, `POST`, etc.) to a server.
   2. Server receives the request and routes it to the appropriate handler/endpoint.
   3. Middleware (if any) processes the request (e.g., authentication, logging, validation).
   4. Business logic is executed (e.g., data processing, database queries).
   5. Database returns query results to the server.
   6. Response is generated (usually in JSON or HTML) and sent back to the client.
   7. Client receives the response and updates the UI.

5. **Q5. What is the difference between Monolithic and Distributed Architecture?**
   - **Monolithic Architecture:**
     - All components (UI, business logic, database access) are in a single application.
     - Easier to develop, deploy, and test initially.
     - Tightly coupled; harder to scale and maintain as it grows.
     - Suitable for small to medium applications.
   - **Distributed Architecture (e.g., Microservices):**
     - Application is divided into multiple independent services (e.g., User Service, Order Service, Product Service, Payment Service), each handling a specific functionality.
     - Services communicate via APIs (HTTP/gRPC).
     - Easier to scale and maintain independently, suitable for large, scalable applications.
     - More complex (requires service management, monitoring, deployment, etc.).

6. **Q6. What are Backend Frameworks and Runtimes?**
   - A **framework** provides a structured way to build backend applications.
   - A **runtime environment** executes the backend code.

   | Language | Popular Frameworks | Runtime / Engine |
   | --- | --- | --- |
   | **JavaScript** | Express.js, NestJS | Node.js (V8 engine) |
   | **Python** | Django, Flask, FastAPI | Python Runtime (CPython) |
   | **Java** | Spring Boot | JVM (Java Virtual Machine) |
   | **Go** | Gin, Echo | Go Runtime |
   | **PHP** | Laravel | PHP Runtime |
   | **C#** | ASP.NET Core | .NET Runtime (CLR) |

7. **Q7. What is the difference between Stateless and Stateful Applications?**

   | Stateless | Stateful |
   | --- | --- |
   | Server does not store any client session data. | Server stores client session data (e.g., in memory, database). |
   | Each request is independent. | Requests depend on previous state. |
   | Easier to scale (can use multiple servers). | Harder to scale. |
   | Common in REST APIs (e.g., JWT-based authentication). | Example: Traditional session-based authentication. |

8. **Q8. What are Middleware and Business Logic?**
   - **Middleware:** Functions that run before the request reaches the main handler; used for authentication, logging, validation, error handling, etc.
   - **Business Logic:** Core application logic that processes data, applies rules, and interacts with databases and external services.
   - Middleware helps keep business logic clean and separated.

---

### HTTP, HTTPS & Web Protocols

1. **Q1. What is HTTP?**
   - HTTP (HyperText Transfer Protocol) is an application-layer protocol used for communication between a client and a server.
   - It follows a request-response model and is stateless.
   - Used to transfer resources like HTML, JSON, images, etc.
   - Works on top of TCP (usually port 80).

2. **Q2. What does an HTTP Request and Response look like?**
   - **HTTP Request (Client -> Server):**
     ```http
     GET /api/users HTTP/1.1
     Host: example.com
     User-Agent: Mozilla/5.0
     Accept: application/json
     Authorization: Bearer token123

     (optional Request Body for POST/PUT/PATCH)
     ```
   - **HTTP Response (Server -> Client):**
     ```http
     HTTP/1.1 200 OK
     Content-Type: application/json
     Content-Length: 123
     Set-Cookie: sessionId=abc123

     { "name": "Abhinav" }
     ```

3. **Q3. What are the common HTTP Methods?**

   | Method | Purpose | Request Body | Idempotent | Safe | Example |
   | --- | --- | --- | --- | --- | --- |
   | `GET` | Fetch resource | No | Yes | Yes | `GET /users` |
   | `POST` | Create resource | Yes | No | No | `POST /users` |
   | `PUT` | Replace entire resource | Yes | Yes | No | `PUT /users/1` |
   | `PATCH` | Partial update | Yes | No | No | `PATCH /users/1` |
   | `DELETE` | Delete resource | Optional/No | Yes | No | `DELETE /users/1` |

4. **Q4. What are common HTTP Status Codes?**

   | Code | Description | Category | Meaning |
   | --- | --- | --- | --- |
   | `200` | OK | Success | Request succeeded (data returned) |
   | `201` | Created | Resource created | New resource created successfully |
   | `400` | Bad Request | Client error | Invalid request syntax or data |
   | `401` | Unauthorized | Auth required | Missing or invalid authentication |
   | `403` | Forbidden | Access denied | Authenticated but not allowed |
   | `404` | Not Found | Not found | Resource does not exist |
   | `500` | Internal Server Error | Server error | Unexpected error on server |

5. **Q5. What are Headers, Cookies, and Sessions?**
   - **Headers:** Key-value pairs sent with request/response containing metadata. Common headers:
     - `Content-Type: application/json` -> type of data being sent
     - `Authorization: Bearer <token>` -> authentication token
     - `Accept: application/json` -> expected response type
     - `Host: example.com` -> domain name
     - `Content-Length: 123` -> size of body
   - **Cookies:** Small pieces of data stored in the browser and sent with every request to the same domain. Set by the server using the `Set-Cookie` header; used for session management, authentication, user preferences, etc.
   - **Sessions:** Server-side way to store user data. Client gets a session ID (stored in a cookie), and the server keeps session data in memory/DB (e.g., Redis).

6. **Q6. What are HTTPS and TLS, and how does the TLS Handshake work?**
   - **HTTPS** = HTTP + TLS (Transport Layer Security).
   - Provides encryption, authentication (using certificates), and data integrity.
   - Prevents eavesdropping, tampering, and man-in-the-middle attacks.
   - Works on port 443 (default).
   - **TLS Handshake Flow (Client <-> Web Server):**
     1. **Client Hello:** Client sends supported TLS cipher suites.
     2. **Server Hello:** Server responds with selected cipher suite and digital certificate.
     3. **Certificate Verification:** Client verifies the server's certificate.
     4. **Key Exchange:** Client and server generate/exchange a shared secret.
     5. **Encrypted Communication:** Subsequent communication uses the symmetric session key.

7. **Q7. How do HTTP/1.1, HTTP/2, and HTTP/3 compare?**

   | Feature | HTTP/1.1 | HTTP/2 | HTTP/3 |
   | --- | --- | --- | --- |
   | **Year** | 1997 | 2015 | 2022 |
   | **Underlying Protocol** | TCP | TCP | QUIC (on UDP) |
   | **Connection** | Keep-Alive (multiple requests) | Multiplexing (multiple streams) | Multiplexing over QUIC |
   | **Requests per Connection** | Sequential | Parallel (multiplexed) | Parallel (multiplexed) |
   | **Header Compression** | No | HPACK | QPACK |
   | **Server Push** | No | Yes | Yes |
   | **Performance** | Good | Better | Best (lower latency) |

8. **Q8. What is the difference between TCP and UDP?**

   | Feature | TCP | UDP |
   | --- | --- | --- |
   | **Connection** | Connection-oriented | Connectionless |
   | **Reliability** | Reliable (acknowledgement, retransmission) | Unreliable |
   | **Ordering** | Guarantees order | No ordering guarantee |
   | **Speed** | Slower | Faster |
   | **Use cases** | HTTP, HTTPS, FTP, SMTP | DNS, VoIP, Streaming, Gaming |

9. **Q9. What is DNS (Domain Name System) and how does it work?**
   - DNS converts domain names (e.g., `google.com`) to IP addresses (e.g., `142.250.190.78`).
   - Works in a hierarchical manner (Root -> TLD -> Authoritative server) and usually uses UDP port 53.
   - **Resolution Flow:**
     1. Client (Browser) queries recursive DNS server for `google.com`.
     2. Recursive resolver queries Root Server.
     3. Recursive resolver queries TLD Server (`.com`).
     4. Recursive resolver queries Authoritative DNS Server (`google.com`).
     5. IP address (`142.250.190.78`) is returned to the client.

10. **Q10. What are the common network ports?**

    | Port | Protocol | Use Case |
    | --- | --- | --- |
    | `80` | HTTP | Web traffic (non-secure) |
    | `443` | HTTPS | Web traffic (secure) |
    | `53` | DNS | Domain name resolution |
    | `21` | FTP | File transfer |
    | `22` | SSH | Remote login |
    | `25` | SMTP | Email sending |
    | `110` | POP3 | Receive email |
    | `143` | IMAP | Email access |

---

### REST APIs & API Design

1. **Q1. What are REST APIs?**
   - REST (Representational State Transfer) is an architectural style for building web APIs using standard HTTP methods and stateless communication.
   - Resources are identified using URLs (endpoints) and manipulated using HTTP methods (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`).
   - Data is usually transferred in JSON format.
   - REST is simple, scalable, and widely used in web and mobile applications.

2. **Q2. What are the 6 REST Principles (Constraints)?**
   1. **Client-Server:** Separation of client and server concerns.
   2. **Stateless:** Server does not store client state between requests.
   3. **Cacheable:** Responses can be cached to improve performance.
   4. **Uniform Interface:** Standardized way of interacting via resources, HTTP methods, and representations (JSON).
   5. **Layered System:** Intermediate layers (proxies, load balancers) are allowed.
   6. **Code on Demand (optional):** Server can provide executable code (rarely used).

3. **Q3. How do REST, SOAP, and GraphQL compare?**

   | Feature | REST | SOAP | GraphQL |
   | --- | --- | --- | --- |
   | **Type** | Architectural style | Protocol | Query language |
   | **Data Format** | JSON (usually) | XML (only) | JSON |
   | **Communication** | HTTP | HTTP / SMTP | HTTP |
   | **Flexibility** | High | Low | High |
   | **Learning Curve** | Easy | Hard | Moderate |
   | **Use Case** | Web & mobile APIs | Enterprise apps, payment systems | APIs with flexible data requirements |
   | **Caching** | Yes | Limited | Yes (client-side) |
   | **Performance** | Good | Heavy (XML) | Good (single query) |
   | **Standard** | Widely adopted | Strict standard | Growing adoption |

4. **Q4. What does a JSON Request and Response Format look like?**
   - **Example: Create a new user (`POST /users`)**
   - **Request (HTTP):**
     ```http
     POST /users HTTP/1.1
     Host: example.com
     Content-Type: application/json
     Authorization: Bearer token123

     {
       "name": "Abhinav",
       "email": "abhinav@example.com",
       "role": "student"
     }
     ```
   - **Response (HTTP):**
     ```http
     HTTP/1.1 201 Created
     Content-Type: application/json

     {
       "id": 123,
       "name": "Abhinav",
       "email": "abhinav@example.com",
       "role": "student",
       "createdAt": "2024-01-01T10:00:00Z"
     }
     ```
   - **Common HTTP Status Codes for APIs:**

     | Status Code | Meaning | Use Case |
     | --- | --- | --- |
     | `200 OK` | Success | Successful `GET`, `PUT`, `PATCH`, `DELETE` |
     | `201 Created` | Resource created | Successful `POST` |
     | `400 Bad Request` | Client error | Invalid input, missing parameters |
     | `401 Unauthorized` | Authentication needed | Missing or invalid token |
     | `403 Forbidden` | Access denied | Authenticated but no permission |
     | `404 Not Found` | Resource not found | Invalid endpoint or ID |
     | `500 Internal Server Error` | Server error | Unexpected error on server |

5. **Q5. What are the best practices for Endpoint and Resource Design?**
   - Use nouns to represent resources (not verbs).
   - Use plural names for collections.
   - Use hierarchical structure to show relationships.
   - Use appropriate HTTP methods.

   | Action | Method | Endpoint | Description |
   | --- | --- | --- | --- |
   | Get all users | `GET` | `/users` | Fetch all users |
   | Get single user | `GET` | `/users/{id}` | Fetch a user by ID |
   | Create user | `POST` | `/users` | Create a new user |
   | Update user | `PUT` | `/users/{id}` | Replace entire user |
   | Partial update | `PATCH` | `/users/{id}` | Update specific fields |
   | Delete user | `DELETE` | `/users/{id}` | Delete a user |

6. **Q6. What is the difference between Path Parameters and Query Parameters?**
   - **Path Parameter (`/users/{id}`):**
     - Part of the URL path.
     - Used to identify a specific resource (e.g., `/users/123`).
   - **Query Parameter (`?key=value`):**
     - Optional parameters after `?`.
     - Used to filter, search, sort, or paginate data (e.g., `/users?role=admin&page=2`).

7. **Q7. How does API Versioning work?**
   - Used to introduce changes without breaking existing clients.

   | Approach | Example | Pros | Cons |
   | --- | --- | --- | --- |
   | **URL Versioning** | `/v1/users` | Simple, widely used | Changes URL |
   | **Header Versioning** | `Accept: application/vnd.myapi.v2+json` | Clean URL | Less common |
   | **Query Versioning** | `/users?version=2` | Easy to implement | Less RESTful |

8. **Q8. How do Pagination and Filtering work in REST APIs?**
   - Used to handle large datasets and return limited results.
   - Common query parameters: `page`, `limit`, `sort`, `filter`, `search`.
   - **Common filtering parameters:**
     - `role=admin` (filter by role)
     - `status=active`
     - `search=abhinav` (keyword search)
     - `sort=createdAt` (field to sort)
     - `order=asc | desc`
   - **Pagination response format:**
     ```json
     {
       "data": [],
       "page": 1,
       "limit": 10,
       "total": 100,
       "totalPages": 10
     }
     ```

9. **Q9. What is Idempotency in REST APIs?**
   - An operation is idempotent if making the same request multiple times has the same effect as making it once.
   - `GET`, `PUT`, and `DELETE` are idempotent.
   - `POST` is not idempotent (usually), unless handled with idempotency keys.
   - Used to prevent duplicate operations (e.g., payments, order creation).

10. **Q10. What is API Documentation with OpenAPI (Swagger)?**
    - OpenAPI is a standard to describe REST APIs in a machine-readable format (YAML or JSON).
    - Helps generate interactive documentation (Swagger UI).
    - Defines endpoints, request/response schemas, authentication, examples, etc.
    - **Tools:** Swagger UI, ReDoc, Postman.

---

### Backend Languages, Frameworks & Middleware

1. **Q1. How does Node.js and its Event Loop work?**
   - Node.js is a JavaScript runtime built on Chrome's V8 engine.
   - It uses a single-threaded event loop to handle asynchronous I/O operations efficiently.
   - Non-blocking I/O allows it to handle many concurrent connections.
   - **Event Loop Architecture:** `JavaScript Code` -> `Call Stack (execute code)` -> `Web APIs (timers, I/O, etc.)` -> `Callback Queue (callbacks, promises)` -> `Event Loop` -> `Call Stack`.
   - **Event Loop Phases (simplified):** Timers -> Pending Callbacks -> Idle, Prepare -> Poll -> Check (`setImmediate`) -> Close Callbacks.
   - Executes callbacks from the queue when the call stack is empty; handles async operations using callbacks, promises, or `async/await`.

2. **Q2. How does Express.js Middleware work?**
   - Middleware functions have access to `req`, `res`, and `next()`.
   - They can perform tasks like logging, authentication, validation, etc., and are executed in the order they are registered.
   - **Middleware Flow:** `Request` -> `Middleware 1 (req, res, next)` -> `Middleware 2 (req, res, next)` -> `Route Handler (req, res)` -> `Response`.
   - **Example (Custom Middleware in Express.js):**
     ```javascript
     const express = require('express');
     const app = express();

     // Middleware
     const logger = (req, res, next) => {
       console.log(`${req.method} ${req.url}`);
       next(); // pass control to next middleware
     };

     app.use(logger);

     app.get('/users', (req, res) => {
       res.json({ message: 'users list' });
     });
     ```
   - **Common Middleware Use Cases:** Logging requests, Authentication (JWT), Request validation, Error handling, Parsing request body, CORS, Rate limiting.

3. **Q3. How do Spring Boot and Dependency Injection (DI) work?**
   - Spring Boot is a Java framework to build production-ready applications with minimal configuration.
   - It uses Dependency Injection (DI) for loose coupling and better testability; the Spring Container (IoC) manages object creation and dependencies (`@Controller UserController` <- `@Service UserService` <- `@Repository UserRepository`).
   - **Types of DI:** Constructor Injection (recommended), Setter Injection, Field Injection.
   - **Example (Constructor Injection):**
     ```java
     @Service
     public class UserService {
       private final UserRepository repo;

       @Autowired // optional if single constructor
       public UserService(UserRepository repo) {
         this.repo = repo;
       }
     }
     ```
   - **Advantages:** Loose coupling, easier testing, better maintainability, supports interface-based design.

4. **Q4. What are FastAPI and Asynchronous Endpoints?**
   - FastAPI is a modern, high-performance Python framework built on Starlette and Pydantic with `async/await` for asynchronous endpoints.
   - Automatically generates API documentation (OpenAPI at `/docs`).
   - **Key Features:** Async endpoints, automatic docs (`/docs`), type hints & validation, high performance, supports dependency injection, WebSocket support.
   - **Example (Async Endpoint in FastAPI):**
     ```python
     from fastapi import FastAPI

     app = FastAPI()

     @app.get("/users/{user_id}")
     async def get_user(user_id: int):
         # async database call (e.g., using async SQLAlchemy)
         return {"id": user_id, "name": "Abhinav"}
     ```

5. **Q5. What are Routing and Controllers?**
   - **Routing** maps incoming HTTP requests to specific handler functions.
   - **Controllers** handle the request, call the service layer, and return the response, keeping code organized and separated by responsibility.
   - **Express.js Routing Example:**
     ```javascript
     const express = require('express');
     const router = express.Router();

     router.get('/users', getUsers);
     router.post('/users', createUser);

     module.exports = router;
     ```
   - **Spring Boot Controller Example:**
     ```java
     @RestController
     @RequestMapping("/users")
     public class UserController {
       @GetMapping
       public List<User> getUsers() { ... }

       @PostMapping
       public User createUser(@RequestBody User user) { ... }
     }
     ```

6. **Q6. What are the Service and Repository Layers?**
   - **Flow:** `Client (HTTP Request)` -> `Controller (validate, call service)` -> `Service (business logic)` -> `Repository (database access)` -> `Database`.
   - **Controller:** Handles HTTP request/response.
   - **Service:** Contains business logic.
   - **Repository:** Handles data access (database operations).
   - **Example (Java - Spring Boot):**
     ```java
     @Service
     public class UserService {
       private final UserRepository repo;

       public List<User> getAllUsers() {
         return repo.findAll();
       }
     }
     ```
   - **Benefits:** Separation of concerns, easier testing, reusable business logic, cleaner and maintainable code.

7. **Q7. How does Request Validation work?**
   - Validates incoming request data to ensure correctness and security, preventing invalid or malicious data from entering the application.
   - **Express.js (using Joi):**
     ```javascript
     const Joi = require('joi');
     const schema = Joi.object({
       name: Joi.string().required(),
       age: Joi.number().min(18)
     });
     const { error } = schema.validate(req.body);
     ```
   - **FastAPI (using Pydantic):**
     ```python
     from pydantic import BaseModel

     class User(BaseModel):
         name: str
         age: int

     @app.post("/users")
     async def create_user(user: User):
         return user
     ```

8. **Q8. What is Dependency Management?**
   - Used to manage project dependencies (libraries, packages); automatically downloads, updates, and resolves dependencies.

   | Ecosystem | Tool | Config File | Example Dependencies |
   | --- | --- | --- | --- |
   | **Node.js** | npm | `package.json` | `express`, `axios` |
   | **Python** | pip | `requirements.txt` | `fastapi`, `uvicorn` |
   | **Java (Maven)** | Maven | `pom.xml` | `spring-boot-starter-web` |
   | **Java (Gradle)** | Gradle | `build.gradle` | `spring-boot-starter-web` |

9. **Q9. How are Environment Variables and Configuration managed?**
   - Used to store configuration values outside the code (e.g., API keys, DB URLs).
   - Keeps sensitive data secure and allows different configs for `dev`/`staging`/`prod`.
   - Commonly stored in a `.env` file and accessed via libraries.
   - **Node.js (`dotenv`):**
     ```javascript
     require('dotenv').config();
     const dbUrl = process.env.DB_URL;
     const port = process.env.PORT || 3000;
     ```
   - **Spring Boot (`application.properties`):**
     ```properties
     spring.datasource.url=...
     spring.datasource.username=...
     spring.datasource.password=...
     ```

---

### SQL & Relational Databases

1. **Q1. What is the difference between SQL and NoSQL?**

   | Feature | SQL (Relational DB) | NoSQL (Non-Relational DB) |
   | --- | --- | --- |
   | **Data Model** | Structured (tables) | Unstructured / Semi-structured (document, key-value, etc.) |
   | **Schema** | Fixed schema | Flexible schema |
   | **Query Language** | SQL (standardized) | Varies (e.g., MongoDB query, Cassandra CQL) |
   | **Relationships** | Supports (joins, foreign keys) | Limited / Not primary focus |
   | **Scalability** | Vertical (scale-up) | Horizontal (scale-out) |
   | **ACID** | Strong support | Often eventual consistency (BASE) |
   | **Use Case** | Transactional systems, financial apps | Large scale, real-time apps, logs, caching |

2. **Q2. What are Primary and Foreign Keys?**
   - **Primary Key (PK):** Uniquely identifies each record in a table; cannot be `NULL` and must be `UNIQUE`. Ensures entity integrity.
   - **Foreign Key (FK):** Refers to the primary key of another table; maintains referential integrity between tables.
   - **Example (`Users` and `Orders` tables):**
     - `Users(id [PK], name, email)` -> `(1, Abhinav, a@x.com)`, `(2, Rohit, r@x.com)`
     - `Orders(id [PK], user_id [FK], product)` -> `(101, 1, ...)`, `(102, 2, ...)`, `(103, 1, ...)` where `user_id` refers to `Users(id)`.
   - **Key points:** A table can have multiple foreign keys; foreign keys can have `ON DELETE` and `ON UPDATE` actions (`CASCADE`, `SET NULL`, `RESTRICT`).

3. **Q3. What are Joins and Relationships in SQL?**
   - Joins are used to combine rows from two or more tables based on a related column.
   - **Types:** `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`, `FULL JOIN`, `CROSS JOIN`.

   | Join Type | Description | Result Set |
   | --- | --- | --- |
   | `INNER JOIN` | Only matching records | `A ∩ B` |
   | `LEFT JOIN` | All from left, matching from right | `A` |
   | `RIGHT JOIN` | All from right, matching from left | `B` |
   | `FULL JOIN` | All records from both tables | `A ∪ B` |
   | `CROSS JOIN` | Cartesian product | All combinations |

   - **Example:**
     ```sql
     SELECT u.name, o.product
     FROM users u
     INNER JOIN orders o
       ON u.id = o.user_id;
     ```

4. **Q4. What are Normalization and Denormalization?**
   - **Normalization:** Process of organizing data to reduce redundancy and improve data integrity.
     - **1NF:** Atomic values (no repeating groups).
     - **2NF:** 1NF + no partial dependency (non-key attribute depends on whole primary key).
     - **3NF:** 2NF + no transitive dependency (non-key attribute depends only on primary key).
     - **BCNF:** Stronger version of 3NF.
   - **Denormalization:** Intentionally adding redundancy to improve read performance (used in high-traffic systems).
   - **When to Denormalize:** Read-heavy applications, when complex joins are slow, reporting and analytics, caching frequently accessed data.
   - **Example:**
     - Normalized (3NF): `Users(id, name)`, `Orders(id, user_id, product_id)`, `Products(id, name)`.
     - Denormalized (for read): `Orders(id, user_id, user_name, product_name)`.

5. **Q5. What are Database Constraints and Indexes?**
   - **Constraints:** Rules to maintain data integrity.
     - `PRIMARY KEY`: Unique identification
     - `FOREIGN KEY`: Referential integrity
     - `UNIQUE`: No duplicate values
     - `NOT NULL`: Disallows `NULL` values
     - `CHECK`: Validates data using a condition
     - `DEFAULT`: Sets default value
   - **Indexes:** Special data structures to speed up query performance.
     - **Primary Index:** Created automatically on PK
     - **Unique Index:** Ensures uniqueness
     - **Composite Index:** Multiple columns
     - **Regular Index:** Speeds up search
     - **Full-text Index:** Text search (e.g., MySQL)
     - **Hash Index:** Fast equality search

6. **Q6. What are Views and Stored Procedures?**
   - **Views:** Virtual tables based on the result of a query; do not store data. Used for abstraction and security; acts like a read-only table.
     ```sql
     CREATE VIEW active_users AS
     SELECT id, name, email
     FROM users
     WHERE is_active = 1;
     ```
   - **Stored Procedures:** Precompiled SQL statements stored in the database; can accept parameters and contain business logic. Reduces network overhead and improves reusability.
     ```sql
     DELIMITER //
     CREATE PROCEDURE getUserOrders(IN uid INT)
     BEGIN
       SELECT * FROM orders WHERE user_id = uid;
     END //
     DELIMITER ;
     ```

7. **Q7. What is a Database Transaction and what are ACID properties?**
   - A transaction is a sequence of SQL operations treated as a single unit.
   - **ACID Properties:**
     - **Atomicity:** All or nothing
     - **Consistency:** Maintains data integrity
     - **Isolation:** Transactions do not interfere
     - **Durability:** Changes are permanent
   - **Example:**
     ```sql
     START TRANSACTION;
     UPDATE accounts SET balance = balance - 100 WHERE id = 1;
     UPDATE accounts SET balance = balance + 100 WHERE id = 2;
     COMMIT; -- OR ROLLBACK on error
     ```

8. **Q8. What are best practices for Database Schema Design?**
   - Identify entities and relationships (ER diagram).
   - Define primary keys, foreign keys, and constraints.
   - Choose appropriate data types and indexes.
   - Consider normalization, query patterns, and scalability.
   - Use naming conventions and keep schema extensible.
   - **Simple E-commerce Schema Example:** `Users` (1:N) -> `Orders(id, user_id, date)` (1:N) -> `OrderItems` <- (N:1) `Products(id, name, price)`.

---

### NoSQL, MongoDB & Data Modeling

1. **Q1. What is NoSQL?**
   - NoSQL (Not Only SQL) refers to a class of databases that store and manage data in non-relational formats.
   - Designed for large scale, high availability, flexible schema, and horizontal scaling.
   - Common types: Document, Key-Value, Graph, Wide-Column.
   - Used in modern applications with big data, real-time analytics, and highly scalable systems.

2. **Q2. What are the Types of NoSQL Databases?**

   | Type | Description | Example | Use Cases |
   | --- | --- | --- | --- |
   | **Document** | Stores data in JSON-like documents | MongoDB, CouchDB | Content management, user profiles |
   | **Key-Value** | Stores data as key-value pairs | Redis, DynamoDB | Caching, sessions, real-time data |
   | **Wide-Column** | Stores data in columns and column families | Cassandra, HBase | Large-scale analytics, time series |
   | **Graph** | Stores data as nodes and edges | Neo4j, JanusGraph | Social networks, recommendations |

3. **Q3. How do MongoDB Documents and Collections work?**
   - MongoDB is a popular document-based NoSQL database.
   - Data is stored in BSON (Binary JSON) format; a collection is a group of related documents within a database (e.g., `myapp` database containing `users` and `orders` collections).
   - **Example Document (BSON/JSON):**
     ```json
     {
       "name": "Abhinav",
       "email": "abhinav@example.com",
       "age": 20,
       "address": {
         "city": "Pune",
         "pincode": 411057
       }
     }
     ```

4. **Q4. What is the difference between Embedding and Referencing in NoSQL?**
   - **Embedding:** Store related data inside a single document.
   - **Referencing:** Store related data in separate documents and use references (`ObjectId`).

   | Aspect | Embedding | Referencing |
   | --- | --- | --- |
   | **How it works** | Related data stored in same document | Use reference (`ObjectId`) to link documents |
   | **Best for** | One-to-few relationships (frequently accessed together) | One-to-many or many-to-many relationships |
   | **Read performance** | Faster (single query) | Slower (requires multiple queries or `$lookup`) |
   | **Write performance** | Slower (document grows) | Faster (separate documents) |
   | **Document size** | Limited to 16 MB (MongoDB) | No such limit |
   | **Use case** | User with addresses, Product with reviews | Orders and Users, Posts and Comments |

5. **Q5. How does Schema Flexibility work in NoSQL?**
   - NoSQL databases (like MongoDB) allow a flexible schema: different documents in the same collection can have different fields.
   - Useful for evolving requirements and rapid development, though lack of a strict schema can lead to inconsistent data.
   - **Example (different documents in the same collection):**
     - User 1: `{ "name": "Abhinav", "email": "a@x.com" }`
     - User 2: `{ "name": "Rohit", "age": 22, "phone": "9876..." }`
     - User 3: `{ "name": "Sneha", "address": { "city": "Pune" } }`

6. **Q6. What are the CAP Theorem Fundamentals?**
   - In a distributed system, you can only achieve two out of three properties at the same time:
     - **Consistency (C):** All nodes see the same data at the same time.
     - **Availability (A):** Every request receives a response (no failures).
     - **Partition Tolerance (P):** System continues to work even if there is a network partition (nodes cannot communicate).

7. **Q7. What is Eventual Consistency?**
   - In distributed NoSQL databases, updates may not be immediately visible to all nodes, but will eventually become consistent (e.g., write `name = "Abhinav"` to Node A, replicated asynchronously to Node B and Node C).
   - Common in systems like DynamoDB, Cassandra, and MongoDB (replica sets).
   - Improves availability and partition tolerance.

8. **Q8. What are Data Modeling Trade-offs in NoSQL?**
   - Designing a data model involves balancing performance, scalability, consistency, and flexibility.

   | Consideration | Embedded Model | Referenced Model |
   | --- | --- | --- |
   | **Data access** | Fewer queries, fast reads | Multiple queries, slower reads |
   | **Data consistency** | Higher (single document) | Need to handle manually |
   | **Updates** | Complex if large document | Easier (update separate docs) |
   | **Scalability** | Limited by document size | More scalable |
   | **Use when** | Data is closely related and read together | Data is large or frequently updated independently |

9. **Q9. How do you choose between SQL and NoSQL?**

   | Criteria | SQL (Relational DB) | NoSQL (Non-Relational DB) |
   | --- | --- | --- |
   | **Data structure** | Structured (tables) | Unstructured / semi-structured |
   | **Schema** | Fixed schema | Flexible schema |
   | **Scalability** | Vertical scaling (scale-up) | Horizontal scaling (scale-out) |
   | **Transactions** | Strong ACID support | Often eventual consistency |
   | **Relationships** | Joins, foreign keys | Limited / no joins (use embedding) |
   | **Best for** | Complex queries, consistency | Large scale, high availability, flexible data |
   | **Examples** | MySQL, PostgreSQL, SQL Server | MongoDB, Cassandra, Redis, Neo4j |

10. **Q10. What are the key interview takeaways for NoSQL & Data Modeling?**
    - Understand different NoSQL types and when to use each.
    - Know MongoDB document structure, collections, and `ObjectId`.
    - Be able to explain embedding vs referencing with real examples.
    - Understand the CAP theorem and eventual consistency.
    - Discuss trade-offs in data modeling (read vs write, consistency vs scalability).
    - Know when to choose SQL vs NoSQL based on application requirements.
    - Be aware of the document size limit in MongoDB (16 MB) and common best practices.

---

### Database Indexing & Query Optimization

1. **Q1. How do Database Indexes work?**
   - An index is a special data structure that stores a sorted copy of selected column(s) to speed up data retrieval.
   - Instead of scanning the entire table, the database uses the index (B-tree / Hash) to find the matching key, get the pointer/reference to the actual row, and fetch it from the table.
   - Extra storage is required, and indexes slow down write operations (`INSERT`, `UPDATE`, `DELETE`).

2. **Q2. What is the difference between B-tree and Hash Indexes?**
   - **B-tree Index (default in most RDBMS):**
     - Balanced tree structure that keeps keys sorted.
     - Supports range queries (`>`, `<`, `BETWEEN`).
     - Time complexity: `O(log n)` for search, insert, and delete.
   - **Hash Index:**
     - Uses a hash function to map keys to buckets (`hash(id)` -> bucket).
     - Very fast (`O(1)`) for equality lookups (`=`).
     - Does not support range queries.

3. **Q3. What is the difference between Clustered and Nonclustered Indexes?**

   | Feature | Clustered Index | Nonclustered Index |
   | --- | --- | --- |
   | **Data Storage** | Actual data rows stored in index | Separate index structure with pointer to data rows |
   | **Number per table** | Only one | Multiple allowed |
   | **Ordering** | Physically orders data | Logical ordering only |
   | **Performance** | Faster for range queries | Slightly slower (extra lookup) |
   | **Example** | Primary key in most DBs | Secondary indexes |

4. **Q4. What are Composite Indexes and the Leftmost Prefix Rule?**
   - A composite index is an index on multiple columns (e.g., `(user_id, created_at)`).
   - The order of columns matters (**leftmost prefix rule**); useful for queries that filter/sort on multiple columns.
   - **Can the index `(user_id, created_at)` be used?**
     - `WHERE user_id = ?` -> **Yes** (uses leftmost column)
     - `WHERE user_id = ? AND created_at = ?` -> **Yes** (uses both columns)
     - `WHERE created_at = ?` -> **No** (leftmost column `user_id` missing)

5. **Q5. What is Index Selectivity?**
   - Selectivity measures how unique the values are in a column: `Selectivity = (Number of distinct values) / (Total number of rows)`.
   - **High selectivity** (many unique values, e.g., `user_id`): Index is very effective.
   - **Low selectivity** (few unique values, e.g., `gender`): Index may not help.

6. **Q6. What is a Full Table Scan and when does it happen?**
   - When no suitable index is used, the database scans the entire table (also called a sequential scan).
   - **Happens when:**
     - No index on filtered columns.
     - Function used on an indexed column (e.g., `WHERE LOWER(name) = 'abhi'`).
     - Low selectivity (index not useful).
     - Very small tables (DB optimizer may choose a full scan).

7. **Q7. What are Query Execution Plans?**
   - An execution plan shows how the database executes a query, helping identify if indexes are used, table scans, joins, sorting, etc.
   - **Tools by DB:** MySQL (`EXPLAIN`), PostgreSQL (`EXPLAIN ANALYZE`), SQL Server (Actual Execution Plan), Oracle (`EXPLAIN PLAN`).
   - **MySQL Example:** `EXPLAIN SELECT * FROM users WHERE id = 5;` -> shows `id`, `select_type: SIMPLE`, `table: users`, `type: const`, `key: PRIMARY`, `rows: 1`.

8. **Q8. What are common Query Optimization Techniques?**
   - Use appropriate indexes.
   - Write selective queries (avoid `SELECT *`).
   - Filter early (in the `WHERE` clause).
   - Use proper data types.
   - Avoid functions on indexed columns.
   - Use **covering indexes** (include required columns so the query can be answered using only the index without reading the table, e.g., `CREATE INDEX idx_user ON users(id, name, email);`).
   - Use query hints if needed.
   - Analyze execution plans and identify bottlenecks.

9. **Q9. What is the N+1 Query Problem and how do you solve it?**
   - Occurs when an application runs 1 query to fetch main records, then N additional queries to fetch related data, leading to high latency and poor performance.
   - **Problem Example:**
     1. `SELECT * FROM users;` -> 1 query
     2. For each user: `SELECT * FROM orders WHERE user_id = ?;` -> N queries (Total: `1 + N` queries)
   - **Solutions:**
     - Use `JOIN` to fetch data in a single query.
     - Use batch queries (`IN` clause).
     - Use ORM features like eager loading (e.g., fetch join).

10. **Q10. What is Connection Pooling?**
    - Maintains a pool of reusable database connections, avoiding the overhead of creating a new connection for each request.
    - Improves performance and resource utilization; commonly used in web applications to handle high concurrency.
    - **Benefits:** Faster response time, reduced connection overhead, better resource management, handles high concurrency.
    - **Considerations:** Configure optimal pool size, close idle connections, use libraries (e.g., HikariCP, PgBouncer), monitor connection leaks.

---

### Transactions, ACID & Concurrency

1. **Q1. What is a Transaction?**
   - A transaction is a sequence of database operations that are executed as a single logical unit (`BEGIN` -> Operation 1, Operation 2, Operation 3 -> `COMMIT` if all succeed, or `ROLLBACK` if any fail).
   - Used to maintain data consistency in concurrent environments.

2. **Q2. What are ACID Properties?**

   | Property | Meaning | Example |
   | --- | --- | --- |
   | **Atomicity** | All operations succeed or all fail (no partial update) | Fund transfer: either debit and credit both or none |
   | **Consistency** | Database moves from one valid state to another | Constraints, rules, and invariants are maintained |
   | **Isolation** | Concurrent transactions do not interfere with each other | Two users updating same record should not see intermediate state |
   | **Durability** | Once committed, changes persist even if system fails | Data remains after crash (using logs, replication) |

3. **Q3. What are Transaction Isolation Levels?**
   - Isolation level controls how much one transaction is isolated from the effects of others.

   | Level | Dirty Read | Non-repeatable Read | Phantom Read | Performance | Use Case |
   | --- | --- | --- | --- | --- | --- |
   | **Read Uncommitted** | Yes | Yes | Yes | Highest | Rarely used |
   | **Read Committed** | No | Yes | Yes | High | General use |
   | **Repeatable Read** | No | No | Yes (No in InnoDB gap locks) | Medium | Default in MySQL |
   | **Serializable** | No | No | No | Low | Highest consistency / critical data |

4. **Q4. What are Dirty Reads, Non-repeatable Reads, and Phantom Reads?**
   - **Dirty Read:** Reading uncommitted data from another transaction (e.g., T1 updates `x = 50` without committing; T2 reads `x = 50`, then T1 rolls back).
   - **Non-repeatable Read:** Reading the same row twice within a transaction gives different results because another transaction updated and committed it in between.
   - **Phantom Read:** Re-running a query returns additional or fewer rows because another transaction inserted or deleted matching rows and committed.

5. **Q5. What is a Deadlock and how do you prevent or handle it?**
   - A deadlock occurs when two or more transactions are waiting for each other's resources in a circular wait and none can proceed (e.g., T1 holds lock on A and waits for B; T2 holds lock on B and waits for A).
   - **Prevention / Handling:**
     - Use consistent lock ordering.
     - Set timeouts and retry.
     - Deadlock detection (wait-for graph).
     - Use an appropriate isolation level and minimize transaction duration.

6. **Q6. What is the difference between Optimistic and Pessimistic Locking?**

   | Aspect | Optimistic Locking | Pessimistic Locking |
   | --- | --- | --- |
   | **Assumption** | Assumes low conflict | Assumes high conflict |
   | **Mechanism** | No lock; checks at commit via version number / timestamp | Locks resource before use (e.g., `SELECT ... FOR UPDATE`) |
   | **Performance** | Better for low contention | Better for high contention |
   | **Use Case** | Read-heavy systems | Write-heavy or critical data |
   | **Example** | `UPDATE ... WHERE id = ? AND version = ?` | `BEGIN; SELECT ... FOR UPDATE; UPDATE ...; COMMIT;` |

7. **Q7. What is MVCC (Multi-Version Concurrency Control)?**
   - MVCC maintains multiple versions of data (e.g., V1, V2, V3) so that reads do not block writes.
   - Each transaction sees a consistent snapshot of the data based on its start time.
   - Used in databases like PostgreSQL and MySQL (InnoDB).
   - **Benefits:** Higher concurrency, no read locks, consistent reads, reduces blocking.

8. **Q8. What are Race Conditions and how do you avoid them?**
   - Occurs when multiple transactions/threads access shared data concurrently and the final result depends on timing (common in counters, inventory, bank balance updates).
   - **Lost Update Example:** T1 reads balance = 100; T2 reads balance = 100; T1 updates balance = 150; T2 updates balance = 200 -> Final balance = 200 (T1 update lost).
   - **How to Avoid:** Use proper isolation levels, locking (pessimistic/optimistic), atomic operations, transactions, and versioning/timestamps.

9. **Q9. What are Distributed Transactions?**
   - Transactions that span multiple databases or services (e.g., microservices).
   - More complex due to network failures, partial commits, and distributed nodes; requires a protocol to ensure atomicity across all participating systems.

10. **Q10. How does Two-Phase Commit (2PC) work?**
    - A protocol involving a **Coordinator** and multiple **Participants** to ensure distributed transactions are atomic.
    - **Phase 1 — Prepare (Voting) Phase:** Coordinator asks all participants to prepare; each participant votes `YES` or `NO`.
    - **Phase 2 — Commit/Rollback Phase:** If all vote `YES`, Coordinator sends `Commit`; if any vote `NO`, Coordinator sends `Rollback`.

---

### Authentication & Authorization

1. **Q1. What is the difference between Authentication and Authorization?**
   - Authentication happens first, then authorization.

   | Aspect | Authentication | Authorization |
   | --- | --- | --- |
   | **Meaning** | Verifies identity of user | Checks access rights |
   | **Answer to** | Who are you? | What can you do? |
   | **Examples** | Password, OTP, JWT, OAuth | Roles, Permissions, ACL |
   | **When** | During login / each request | After successful authentication |
   | **Result** | Authenticated user (identity) | Allowed / Denied access |

2. **Q2. How does Session-based Authentication work?**
   - Server creates a session after successful login and stores user data in a session store (in-memory / Redis / DB).
   - Client receives a session ID (usually in a `Set-Cookie: sessionId=...` header) and sends it with subsequent requests for validation.
   - **Advantages:** Simple to implement, secure (session stored on server), easy to invalidate (logout).
   - **Disadvantages:** Not ideal for stateless systems, requires server storage (scaling), not suitable for mobile/cross-domain APIs without extra configuration.

3. **Q3. What is a JWT (JSON Web Token) and how is it validated?**
   - JWT is a self-contained token used for stateless authentication, consisting of 3 base64url-encoded parts: `Header.Payload.Signature` (widely used in APIs, microservices, and SPAs).
   - **Header:** Algorithm (`alg`, e.g., `HS256`) and token type (`typ: "JWT"`).
   - **Payload (Claims):** e.g., `sub` (subject / user ID), `exp` (expiration time), `iat` (issued at), `iss` (issuer), `aud` (audience), `role` (custom).
   - **Signature:** Verifies integrity, e.g., `HMACSHA256(base64Url(header) + "." + base64Url(payload), secret_key)`.
   - **Validation Steps:**
     1. Decode header and check algorithm.
     2. Verify signature using secret/public key.
     3. Check claims (`exp`, `iat`, `iss`, `aud`, `sub`, etc.).
     4. If valid, accept; else reject.

4. **Q4. What is the difference between Access Tokens and Refresh Tokens?**

   | Aspect | Access Token | Refresh Token |
   | --- | --- | --- |
   | **Purpose** | Access APIs | Get new access token |
   | **Lifetime** | Short (e.g., 5–15 mins) | Long (e.g., days/weeks) |
   | **Stored in** | Memory / Secure Cookie | HttpOnly Cookie (recommended) |
   | **Sent with requests?** | Yes (`Authorization` header) | No (only sent to refresh endpoint) |
   | **Scope** | Limited permissions | Usually only to refresh token |
   | **If compromised** | Smaller risk (short-lived) | Higher risk (long-lived) |

   - **Flow:** When access token expires, Client sends Refresh Token to Auth Server -> Auth Server validates refresh token -> returns new access token (+ optional new refresh token).

5. **Q5. What are OAuth 2.0 and OpenID Connect (OIDC)?**
   - **OAuth 2.0:** Authorization framework allowing third-party apps to access resources on behalf of a user without sharing passwords.
     - **Authorization Code Flow:** Client -> User logs in & authorizes on Authorization Server (e.g., Google) -> returns Authorization Code -> Client exchanges code + client secret for Access Token -> accesses Resource Server (e.g., Google APIs).
   - **OpenID Connect (OIDC):** Identity layer built on top of OAuth 2.0 that adds authentication using an **ID token (JWT)** containing user identity (`name`, `email`, etc.). Used for Single Sign-On (SSO) with providers like Google, Microsoft, Auth0, Okta.

6. **Q6. What is Role-Based Access Control (RBAC)?**
   - Users are assigned roles, and roles have permissions to access resources (e.g., User `Abhinav` -> Role `Admin` -> Permissions `read, write, delete` on `Users, Orders`).
   - **Example Roles & Permissions:**
     - **Admin:** read, write, delete (all resources)
     - **Manager:** read, write (limited resources)
     - **User:** read (own data)
     - **Guest:** read (public data)
   - **Flow:** User authenticates -> System fetches user role(s) -> Checks if role has permission for requested resource/action -> Allow or deny access.

7. **Q7. How do Secure Logout and Token Revocation work?**
   - **Session-based auth:** Delete session from server and clear cookie.
   - **JWT (stateless):**
     - Maintain a blacklist of revoked tokens (in DB/Redis).
     - Use short-lived access tokens + refresh token rotation.
     - Token versioning (increment user token version).
     - Rotate signing key (forces all tokens to become invalid for critical systems).
   - **OAuth/OIDC:** Revoke refresh token and logout from provider.
   - **Best Practices:** Use short-lived access tokens, store refresh tokens in `HttpOnly` secure cookies, implement refresh token rotation, invalidate tokens on logout, and monitor/log suspicious activity.

---

### Backend Security & Vulnerabilities

1. **Q1. What are Common Security Threats in the Backend?**
   - Backend security protects data, prevents unauthorized access, and ensures system integrity.
   - Major threats: SQL Injection, XSS, CSRF, Broken Auth, Sensitive Data Exposure, Insecure APIs, etc.
   - Follow secure coding practices and OWASP guidelines.

2. **Q2. What is SQL Injection (SQLi) and how do you prevent it?**
   - An attacker injects malicious SQL code through user input to manipulate database queries and read, modify, or delete data.
   - **Vulnerable Example:** `String query = "SELECT * FROM users WHERE email = '" + email + "'";` (input `' OR '1'='1` returns all users).
   - **Parameterized Query (Safe):** `SELECT * FROM users WHERE email = ?`
   - **Prevention:** Use parameterized queries (prepared statements), validate and sanitize input, and use ORMs (e.g., JPA, Hibernate).

3. **Q3. What is Cross-Site Scripting (XSS) and how do you prevent it?**
   - An attacker injects malicious JavaScript into a web page, which executes in the user's browser (stealing cookies, session tokens, redirecting users, etc.).
   - **Types:** Stored XSS (stored in DB and shown to users), Reflected XSS, DOM-based XSS.
   - **Prevention:** Escape/encode user input, use Content Security Policy (CSP), validate and sanitize input, and use frameworks that auto-escape (e.g., React, Angular).

4. **Q4. What is Cross-Site Request Forgery (CSRF) and how do you prevent it?**
   - Tricks authenticated users into performing unwanted actions on a trusted site (e.g., changing email, transferring money) by making the user's browser send a forged request with valid cookies.
   - **Prevention:** Use CSRF tokens in state-changing requests (`POST`, `PUT`, `DELETE`), check `Origin`/`Referer` headers, use `SameSite` cookies, and avoid using `GET` for state changes.

5. **Q5. What is Cross-Origin Resource Sharing (CORS)?**
   - A browser security mechanism to allow or restrict requests from different origins (domain, protocol, port), controlled by the server using CORS headers:
     - `Access-Control-Allow-Origin: https://example.com`
     - `Access-Control-Allow-Methods: GET, POST, PUT, DELETE`
     - `Access-Control-Allow-Headers: Content-Type, Authorization`
   - **Key Points:** Use a specific origin instead of `*` in production; allow only required methods and headers; CORS is a browser mechanism, not a complete security mechanism by itself.

6. **Q6. How do Input Validation and Sanitization work?**
   - Always validate user input on the server side (even if validated on the frontend): check data type, length, format, allowed values, etc.
   - Sanitize input to remove or escape malicious characters.
   - **Examples:**
     - **String:** Check allowed characters (e.g., `/^[a-zA-Z ]+$/`)
     - **Number:** Check range (e.g., `0 < age < 150`)
     - **Email:** Use regex and a proper validation library
     - **File upload:** Validate file type, size, and scan for malware
     - **SQL/HTML input:** Use parameterized queries and escape special characters

7. **Q7. How do Rate Limiting and Brute-Force Protection work?**
   - Rate limiting restricts the number of requests a user can make in a time window, helping prevent brute-force attacks (e.g., login attempts).
   - Can be implemented using an in-memory store (Redis), API Gateway, or middleware.
   - **Techniques:** Fixed window, Sliding window, Token bucket; block IP after multiple failed login attempts; use CAPTCHA for repeated failures; implement exponential backoff.
   - **Redis Example:** `INCR key`, `EXPIRE key 60`, `if count > limit: block request`.

8. **Q8. What are best practices for Secrets Management?**
   - Never hardcode sensitive information (DB credentials, JWT secret key, third-party API keys, TLS certificates, encryption keys).
   - **Best Practices:** Use `.env` files only in development; use a secrets manager in production (AWS Secrets Manager, HashiCorp Vault, Azure Key Vault); limit access using IAM roles and permissions; rotate and audit secrets regularly.

9. **Q9. What is the difference between Encryption and Hashing?**

   | Aspect | Encryption | Hashing |
   | --- | --- | --- |
   | **Purpose** | Convert data to ciphertext (reversible) | Convert data to fixed hash (irreversible) |
   | **Use case** | Store sensitive data (e.g., credit card) | Store passwords, verify integrity |
   | **Algorithm** | AES, RSA | bcrypt, Argon2, SHA-256 |
   | **Key required?** | Yes (for decryption) | No |
   | **Output** | Ciphertext (variable length) | Fixed-length hash |
   | **Example** | `encrypt(data, key)` -> encrypted data | `bcrypt("password")` -> hash |

10. **Q10. What is the OWASP Top 10 (2021) and general backend security best practices?**
    1. Broken Access Control — unauthorized access to resources.
    2. Cryptographic Failures — sensitive data exposed (weak encryption).
    3. Injection — SQLi, NoSQLi, OS command injection.
    4. Insecure Design — design flaws, missing threat modeling.
    5. Security Misconfiguration — default configs, unnecessary services.
    6. Vulnerable and Outdated Components — using old libraries.
    7. Identification and Authentication Failures — weak auth, session issues.
    8. Software and Data Integrity Failures — untrusted updates, insecure CI/CD.
    9. Security Logging and Monitoring Failures — no proper logging/alerting.
    10. Server-Side Request Forgery (SSRF) — server makes unintended requests.
    - **General Best Practices:** Follow principle of least privilege, validate and sanitize all inputs, use secure headers (`CSP`, `HSTS`, etc.), keep dependencies updated, and enable logging and monitoring.

---

### Caching & Redis

1. **Q1. What is Caching and how does it work?**
   - Caching stores frequently accessed data in fast storage (cache) so future requests can be served quickly, reducing latency and database load.
   - Can be implemented at different levels: application, database, HTTP/Browser, CDN, etc.
   - **Flow:**
     - **First Request (Cache Miss):** Client requests data -> Cache misses -> Fetch from Database -> Store in Cache (Redis) -> Return data.
     - **Subsequent Request (Cache Hit):** Client requests data -> Cache hits -> Return data directly (fast).

2. **Q2. How do Redis and Memcached compare?**

   | Feature | Redis | Memcached |
   | --- | --- | --- |
   | **Data structures** | Strings, Hashes, Lists, Sets, Sorted Sets, etc. | Only key-value (String) |
   | **Persistence** | Yes (RDB, AOF) | No (in-memory only) |
   | **Replication** | Yes (master-replica, cluster) | Basic (limited) |
   | **Advanced features** | Pub/Sub, Lua scripting, Transactions, Streams | Minimal features |
   | **Performance** | Very high | Very high (simple) |
   | **Use cases** | Caching, session store, rate limiting, queues, etc. | Simple caching (key-value) |

3. **Q3. What are the main Caching Strategies?**
   1. **Cache-Aside (Lazy Loading):** Application checks cache first; on miss, fetches from DB and stores in cache. Most commonly used.
   2. **Write-Through:** Write to cache and DB together synchronously. Keeps cache always consistent, but has higher write latency.
   3. **Write-Behind (Write-Back):** Write to cache immediately, update DB later asynchronously. Lower write latency, but risks data loss if cache crashes before writing to DB.

4. **Q4. What is the difference between a Cache Hit and a Cache Miss?**

   | Aspect | Cache Hit | Cache Miss |
   | --- | --- | --- |
   | **Definition** | Requested data found in cache | Data not found in cache |
   | **Response time** | Very fast (ms) | Slower (DB query) |
   | **Load on DB** | None | Yes |
   | **Steps** | Read from cache | Read from DB + store in cache |
   | **Metric** | `Hit Ratio = Hits / (Hits + Misses)` | — |

5. **Q5. What are TTL and Eviction Policies in Redis?**
   - **TTL (Time To Live):** Time after which a key automatically expires (`EXPIRE key seconds` or `SET key value EX 60`).
   - **Common Redis Eviction Policies:**
     - `noeviction`: Return error when memory is full (default).
     - `allkeys-lru`: Remove least recently used key (from all keys).
     - `volatile-lru`: Remove LRU key among keys with TTL.
     - `allkeys-lfu`: Remove least frequently used key (from all keys).
     - `volatile-ttl`: Remove key with shortest TTL.
     - `allkeys-random`: Remove random key (from all keys).
     - `volatile-random`: Remove random key among keys with TTL.

6. **Q6. What is Cache Invalidation?**
   - Removing or updating stale data from the cache when underlying data changes.
   - **Approaches:**
     1. TTL-based expiration (automatic).
     2. Manual invalidation on data update (e.g., `UPDATE users ...` -> `DEL user:1` in Redis).
     3. Versioning (store version in key).
     4. Event-based invalidation (e.g., message queue for updates).

7. **Q7. What is Cache Stampede (Thundering Herd Problem) and how do you prevent it?**
   - Occurs when a hot key expires and many requests hit the DB simultaneously, causing high load.
   - **Solutions:** Add random TTL (jitter), use locking (only one request rebuilds cache), use stale-while-revalidate (serve old data while refreshing), or use background refresh.

8. **Q8. What is Distributed Caching?**
   - Cache shared across multiple application servers, commonly implemented using Redis Cluster or managed services (AWS ElastiCache, Azure Cache).
   - Supports replication (master + replicas), sharding (partitioning data across nodes), and automatic failover for high availability and scalability.

9. **Q9. How do HTTP Caching and ETags work?**
   - HTTP caching allows browsers and CDNs to cache responses.
   - **ETag (Entity Tag):** A unique identifier (usually a hash) for a resource used with conditional requests to check if the resource changed.
   - **Flow:**
     1. Client requests resource -> Server responds with data + `ETag: "abc123"` and `Cache-Control: public, max-age=3600`.
     2. Next request, client sends `If-None-Match: "abc123"`.
     3. If unchanged -> `304 Not Modified` (no body, saves bandwidth); if changed -> `200 OK` with new data + new ETag.

---

### Performance, Scalability & Load Balancing

1. **Q1. What is the difference between Latency and Throughput?**
   - **Latency:** Time taken to process a single request end-to-end (e.g., `120 ms`). Lower latency gives a better user experience.
   - **Throughput:** Number of requests processed per unit time (e.g., `500 req/sec`). Higher throughput means the system can handle more load.
   - Both are important; optimize based on the use case.

2. **Q2. What is the difference between Vertical and Horizontal Scaling?**

   | Aspect | Vertical Scaling (Scale Up) | Horizontal Scaling (Scale Out) |
   | --- | --- | --- |
   | **What** | Increase resources of single server (CPU, RAM, SSD) | Add more servers to distribute load |
   | **How** | Upgrade hardware | Add multiple instances |
   | **Cost** | Expensive at high scale | Cost-effective and flexible |
   | **Downtime** | May require downtime | Minimal / zero downtime |
   | **Limit** | Limited by hardware | Can scale almost indefinitely |
   | **Use case** | Small/medium apps, databases (initially) | High-traffic apps, microservices, distributed systems |

3. **Q3. What are Load Balancers and what algorithms do they use?**
   - Distribute incoming traffic across multiple servers to improve availability, reliability, and scalability.
   - Can be hardware-based (F5, Citrix) or software-based (Nginx, HAProxy, AWS ALB/ELB).
   - **Types of Load Balancing Algorithms:**
     - **Round Robin:** Requests distributed sequentially.
     - **Least Connections:** Sends to server with fewest active connections.
     - **IP Hash:** Same client IP always goes to the same server.
     - **Weighted:** Assigns different weights to servers based on capacity.

4. **Q4. How do Health Checks work in a Load Balancer?**
   - Load balancer periodically checks if a server is healthy (e.g., `GET /health` returning `200 OK`).
   - If a server fails health checks, it is removed from rotation.
   - **Types:** HTTP health check, TCP health check, custom endpoint (e.g., `/health`).

5. **Q5. What is a Reverse Proxy?**
   - Sits in front of application servers and forwards client requests (e.g., Nginx, Apache, Traefik, Envoy).
   - **Benefits:** Hides internal infrastructure, load balancing, SSL termination, caching static files, compression, routing, rate limiting, and security filtering.

6. **Q6. How do you identify and resolve System Bottlenecks?**
   - A bottleneck is a component that limits overall system performance, found using monitoring, profiling, and metrics.

   | Bottleneck Area | Symptom | How to Identify | Possible Solution |
   | --- | --- | --- | --- |
   | **CPU** | High CPU usage | Monitoring (`top`, Prometheus) | Optimize code, scale instances |
   | **Memory** | High memory usage, leaks | Heap dump, metrics | Increase memory, fix leaks |
   | **Database** | High query time | Slow query logs | Add indexes, read replicas, caching |
   | **Disk I/O** | High disk latency | `iostat`, monitoring | Use SSD, optimize I/O |
   | **Network** | High response time | Tracing, metrics | Use CDN, reduce payload size |
   | **External API** | Slow third-party responses | APM, logs | Caching, retries, async processing |

7. **Q7. How do Connection Limits work?**
   - Each server, database, or service has a limit on concurrent connections (e.g., PostgreSQL `max_connections` defaults to 100).
   - Too many connections cause high latency, timeouts, or crashes.
   - **Solution:** Use connection pooling (e.g., HikariCP, PgBouncer) to reuse connections, set appropriate limits, and use queuing/rate limiting.

8. **Q8. What are Database Read Replicas?**
   - Copies of the primary database used for read (`SELECT`) operations while writes (`INSERT`, `UPDATE`, `DELETE`) go to the primary (master) and replicate asynchronously.
   - **Benefits:** Reduces load on primary DB, improves read performance, high availability, scales read traffic easily.
   - **Considerations:** Replication lag (eventual consistency), read-after-write consistency; best for read-heavy workloads.

9. **Q9. What is a CDN and how does Static Asset Delivery work?**
   - A CDN (Content Delivery Network) stores static assets (images, CSS, JS, videos, fonts) at edge locations closer to users (e.g., Cloudflare, AWS CloudFront, Akamai, Fastly).
   - **Benefits:** Faster content delivery (lower latency), reduces bandwidth usage and load on origin server, improves global availability, handles high traffic and spikes.
   - Used alongside HTTP caching headers.

---

### Microservices & API Gateway

1. **Q1. What is the difference between Monolith and Microservices?**

   | Aspect | Monolith | Microservices |
   | --- | --- | --- |
   | **Architecture** | Single codebase (UI, business logic, DB in one unit) | Multiple small, independent services |
   | **Deployment** | Deployed as one unit | Independent deployment |
   | **Scalability** | Difficult (scale whole app) | Scale individual services |
   | **Technology** | Single stack | Can use different stacks |
   | **Fault isolation** | Low (one bug can bring down app) | High (service failures isolated) |
   | **Development** | Simple initially | Complex (needs DevOps) |
   | **Best for** | Small/medium apps | Large, complex, rapidly growing apps |

2. **Q2. How do you define Service Boundaries?**
   - A service boundary defines the scope and responsibility of a microservice (each service handles a single, well-defined business capability, e.g., User Service, Product Service, Order Service, Notification Service).
   - **Guidelines:**
     1. Base on business domain (Domain-Driven Design — DDD).
     2. High cohesion, low coupling.
     3. Own data and logic.
     4. Communicate via well-defined APIs/events.

3. **Q3. What is an API Gateway?**
   - Acts as a single entry point for all client requests, routing them to appropriate microservices.
   - **Common Features:** Request routing, authentication & authorization, rate limiting, request/response transformation, caching, monitoring & logging.

4. **Q4. What is Service Discovery?**
   - Helps services dynamically find the network location (`IP:port`) of other services as instances scale and change frequently.
   - **Types:**
     1. **Client-side Discovery:** Client queries a service registry to get a list of instances, then load balances requests (e.g., Netflix Eureka, Consul).
     2. **Server-side Discovery:** Client sends request to a load balancer or API Gateway, which queries the service registry (e.g., Kubernetes DNS, AWS Cloud Map).

5. **Q5. What are the protocols for Inter-service Communication?**

   | Protocol | Description | Use Case | Trade-offs |
   | --- | --- | --- | --- |
   | **REST (HTTP)** | Text-based, widely supported | Simple services, external APIs | Simple, higher latency, more overhead |
   | **gRPC** | Binary, uses Protocol Buffers | Internal service communication | High performance, strong typing, more complex setup |
   | **Message Queue (Kafka / RabbitMQ)** | Asynchronous communication | Events, background tasks | Decoupled, resilient, not real-time, more complex |

6. **Q6. What is the difference between Synchronous and Asynchronous Communication?**
   - **Synchronous (Request-Response):** Client waits for response (HTTP/gRPC); tight coupling; used for real-time operations (e.g., user login, fetch product, payment).
   - **Asynchronous (Event-Driven):** Client does not wait; uses message queues (Kafka, RabbitMQ, SNS/SQS); loose coupling; used for background jobs and events (e.g., send confirmation email, process orders, analytics).

7. **Q7. What is the Database-per-Service pattern?**
   - Each microservice owns its own database (e.g., User Service -> MySQL, Product Service -> PostgreSQL, Order Service -> MongoDB) instead of sharing one DB.
   - **Benefits:** Independent scaling, technology flexibility, fault isolation, clear ownership of data.
   - **Challenges:** Distributed transactions, data consistency, data duplication.

8. **Q8. What is Distributed Tracing?**
   - Tracks a request as it flows through multiple services (e.g., Client Request -> Trace ID `123` -> API Gateway -> User Service -> Order Service -> Payment Service), useful for debugging latency issues and understanding service dependencies.
   - **Common Tools:** Jaeger, Zipkin, OpenTelemetry, AWS X-Ray.
   - **Benefits:** End-to-end visibility, identify slow services, isolate failures easily.

9. **Q9. What are the Trade-offs of Microservices?**
   - **Advantages:** Scale individual services, use different tech stacks, fault isolation, faster independent development for small teams, clear data ownership (DB per service), flexible/resilient/scalable.
   - **Disadvantages:** More infrastructure and operational complexity/cost, requires strong DevOps and team skills, more network calls and failure points, API contracts and versioning complexity, requires strong logging and monitoring, distributed transactions and consistency challenges.

---

### Message Queues & Event-Driven Architecture

1. **Q1. What is the difference between Message Queues and Event Streaming?**
   - **Message Queue:** Stores messages temporarily, processes and removes them after consumption (task processing and async communication).
   - **Event Streaming:** Stores a continuous, ordered stream of events (often persisted longer) for real-time analytics, event sourcing, logs, etc.

   | Aspect | Message Queue | Event Streaming |
   | --- | --- | --- |
   | **Purpose** | Task processing (work queue) | Real-time event data (stream) |
   | **Retention** | Short-term (until consumed) | Long-term (configurable) |
   | **Consumption** | Usually once (removed) | Multiple consumers (replayable) |
   | **Examples** | RabbitMQ, ActiveMQ, SQS | Kafka, Kinesis, Pulsar |
   | **Use cases** | Background jobs, email, file processing | Log aggregation, analytics, event sourcing, real-time ML |

2. **Q2. How do Kafka and RabbitMQ compare?**

   | Aspect | Kafka | RabbitMQ |
   | --- | --- | --- |
   | **Model** | Event streaming (log-based) | Message queue (broker-based) |
   | **Architecture** | Distributed, partitioned | Broker with exchanges/queues |
   | **Ordering** | Per partition | Per queue |
   | **Throughput** | Very high (millions/sec) | Moderate (thousands/sec) |
   | **Persistence** | Disk-based, configurable | In-memory (can persist) |
   | **Routing** | Topic-based (pub/sub) | Flexible (direct, topic, fanout) |
   | **Best for** | Event streaming, large-scale data pipelines | Task queues, complex routing, reliable messaging |

3. **Q3. What are Producers and Consumers?**
   - **Producer:** Publishes messages to a topic/queue.
   - **Consumer:** Reads and processes messages.
   - Multiple producers and multiple consumers can scale horizontally; common in microservices and event-driven architectures.

4. **Q4. How do Topics, Partitions, and Consumer Groups work in Kafka?**
   - **Topic:** Logical channel to which producers publish messages (e.g., `orders`).
   - **Partition:** Topic divided into multiple partitions for parallelism (order is maintained within a partition; different partitions can be consumed in parallel).
   - **Consumer Group:** Group of consumers sharing partitions (each partition is consumed by only one consumer in a group; add more consumers up to partition count to increase throughput).

5. **Q5. What are Acknowledgments (ACK)?**
   - After processing a message, the consumer sends an acknowledgment to the broker (Kafka: offset commit; RabbitMQ: `ack`/`nack`).
   - If not acknowledged, the message may be redelivered (at-least-once).

6. **Q6. How do Retries and Dead-Letter Queues (DLQ) work?**
   - **Retries:** Used when message processing fails due to a temporary error; use exponential backoff to avoid overwhelming the system.
   - **Dead-Letter Queue (DLQ):** Stores messages that fail even after N retries (permanent failure, invalid data, external service down, business rule violation) for inspection and reprocessing.

7. **Q7. What are Message Delivery Semantics?**

   | Semantic | Definition | Pros | Cons | Use Cases |
   | --- | --- | --- | --- | --- |
   | **At-most-once** | Message delivered 0 or 1 time (may be lost) | Low latency, no duplicates | Possible message loss | Non-critical data (logs, analytics) |
   | **At-least-once** | Message delivered 1 or more times (duplicates possible) | No message loss | Duplicates need to be handled (idempotency) | Most common in practice |
   | **Exactly-once** | Message delivered and processed exactly once | No loss, no duplicates | Complex and higher overhead | Critical financial events, idempotent processing |

8. **Q8. How does Eventual Consistency work in Event-Driven Systems?**
   - Updates propagate asynchronously via events (e.g., Profile Service publishes `UserUpdated` -> Email, Analytics consume it), so data may be temporarily inconsistent across services, but eventually all services see the same data.

9. **Q9. What is Event-Driven Architecture (EDA)?**
   - Services communicate via events instead of direct calls (e.g., Order Service publishes `order_created` event -> Payment Service, Notification Service, Inventory Service each react independently).
   - Provides loose coupling, better scalability, and resilience.

10. **Q10. What are Key Interview Points & Best Practices for Messaging & EDA?**
    - **Interview Points:** When to use message queues vs event streaming; how Kafka ensures high throughput; difference between topic and partition; role of consumer groups; handling duplicates (idempotency); designing retry mechanisms and DLQs; exactly-once processing in Kafka; ensuring ordering of messages; achieving eventual consistency; real-world EDA use cases.
    - **Best Practices:** Design idempotent consumers, use retries with exponential backoff, monitor queue lag and consumer health, set appropriate partition counts, use DLQs for failed messages, keep messages small and self-contained, use a schema registry (Avro/Protobuf), implement tracing and monitoring, choose the right tool (Kafka for streams, RabbitMQ for task queues), and handle event versioning.

---

### Asynchronous Programming & Concurrency

1. **Q1. What is the difference between Synchronous and Asynchronous Execution?**

   | Aspect | Synchronous | Asynchronous |
   | --- | --- | --- |
   | **Execution** | Sequential (waits for previous task) | Non-blocking, concurrent |
   | **Thread usage** | Blocked while waiting | Can do other work |
   | **Response time** | Higher (waits) | Lower (doesn't wait) |
   | **Use cases** | Simple logic, CPU-bound | I/O-bound (APIs, DB, file) |

2. **Q2. What is the difference between Concurrency and Parallelism?**

   | Aspect | Concurrency | Parallelism |
   | --- | --- | --- |
   | **Meaning** | Handle multiple tasks over time (progress overlaps) | Run multiple tasks at the same time (simultaneous) |
   | **Requires** | Can work on a single core (context switching, event loop) | Multiple cores/CPUs |
   | **Goal** | Better responsiveness | Increase throughput |
   | **Example** | Event loop, multithreading | Multi-core processing, multiprocessing |

3. **Q3. What is the difference between Threads and Processes?**

   | Aspect | Process | Thread |
   | --- | --- | --- |
   | **Memory** | Separate memory space | Shared memory |
   | **Creation time** | Slower | Faster |
   | **Communication** | IPC (pipes, sockets, etc.) | Shared memory (easy) |
   | **Isolation** | High | Low (shares memory) |
   | **Use cases** | Independent applications | Concurrent tasks in same app |

4. **Q4. How does the Event Loop enable Single-Threaded Concurrency?**
   - Allows non-blocking I/O in a single-threaded environment (e.g., Node.js) without creating new threads for I/O.
   - **Event Flow:**
     1. Execute synchronous code (Call Stack).
     2. Pick tasks from the **Microtask Queue** (Promises) — higher priority.
     3. Then pick tasks from the **Callback/Task Queue** (macrotasks: `setTimeout`, I/O).
     4. Repeat continuously.

5. **Q5. How do Promises and `async/await` work in JavaScript?**
   - **Promise:** Represents a value that may be available now, later, or never. States: `Pending` -> `Fulfilled` / `Rejected`.
   - **`async/await`:** Syntactic sugar over promises that makes async code look synchronous.
   - **Promise Chain Example:**
     ```javascript
     fetchData()
       .then(res => process(res))
       .then(data => save(data))
       .catch(err => handle(err));
     ```
   - **Async/Await Example:**
     ```javascript
     async function getData() {
       try {
         const res = await fetchData();
         const data = await process(res);
         await save(data);
       } catch (err) {
         handle(err);
       }
     }
     ```

6. **Q6. What is the difference between Blocking and Non-Blocking I/O?**

   | Aspect | Blocking I/O | Non-Blocking I/O |
   | --- | --- | --- |
   | **Behavior** | Thread waits until operation completes | Operation initiated and control returns immediately |
   | **CPU usage** | Low (thread idle) | Higher (can do other work) |
   | **Complexity** | Simple | More complex (callbacks, event loop) |
   | **Examples** | Traditional file read, synchronous API call | Node.js I/O, Java NIO, `async/await` |

7. **Q7. What are Thread Pools?**
   - A thread pool maintains a pool of worker threads to execute tasks from a task queue, avoiding expensive thread creation and limiting concurrency (e.g., Java `ExecutorService`, Node.js worker pool).
   - **Benefits:** Reuse threads, control concurrency, better resource usage, improves performance.

8. **Q8. What are Race Conditions and Synchronization Techniques?**
   - A race condition occurs when multiple threads/tasks access and modify shared data concurrently, leading to incorrect results (e.g., two threads executing `counter++` simultaneously).
   - **Synchronization Techniques:** Locks/Mutex (`lock.acquire(); counter++; lock.release();`), Semaphores, Atomic operations, Synchronized blocks/methods, Immutability (avoid shared state).

9. **Q9. How do Timeouts and Cancellation work?**
   - **Timeout:** Set a maximum time to wait for an operation (e.g., API call, DB query).
   - **Cancellation:** Ability to stop an ongoing operation (e.g., user closed request).
   - **JavaScript Example (Fetch with Timeout):**
     ```javascript
     const controller = new AbortController();
     setTimeout(() => controller.abort(), 5000);
     fetch(url, { signal: controller.signal })
       .then(res => ...)
       .catch(err => console.log("Request cancelled"));
     ```
   - **Best Practices:** Set reasonable timeouts, handle cancellation properly, release resources on abort, use retry with backoff if needed, propagate cancellation in microservices (e.g., request timeouts at API Gateway).

---

### Docker, Deployment & CI/CD

1. **Q1. What is the difference between Docker Images and Containers?**

   | Aspect | Docker Image | Docker Container |
   | --- | --- | --- |
   | **Nature** | Read-only template (code, deps, config) | Running instance of an image |
   | **State** | Immutable | Mutable (has state) |
   | **Size** | Larger (includes all dependencies) | Lightweight (uses image layers) |
   | **Lifespan** | Persistent until deleted | Created, started, stopped, removed |
   | **Example** | `node:18`, `myapp:v1` | Container ID (e.g., `ab12cd`) |
   | **Analogy** | Class / Blueprint | Object / Instance |

2. **Q2. What is a Dockerfile and how do Multi-Stage Builds work?**
   - **Dockerfile:** Text file with instructions to build a Docker image.
   - **Multi-stage build:** Uses multiple stages so build dependencies stay only in the build stage, producing smaller, faster, and more secure production images.
   - **Basic Dockerfile:**
     ```dockerfile
     FROM node:18
     WORKDIR /app
     COPY package*.json ./
     RUN npm install
     COPY . .
     EXPOSE 3000
     CMD ["node", "server.js"]
     ```
   - **Multi-stage Build Example:**
     ```dockerfile
     # Build stage
     FROM node:18 AS builder
     WORKDIR /app
     COPY package*.json ./
     RUN npm install
     COPY . .
     RUN npm run build

     # Production stage
     FROM node:18-slim
     WORKDIR /app
     COPY --from=builder /app/dist ./dist
     COPY package*.json ./
     RUN npm install --production
     CMD ["node", "dist/server.js"]
     ```

3. **Q3. How does Container Networking work in Docker?**
   - Containers can communicate using service names in user-defined networks (e.g., `docker network create app-net`, then run `db` and `app` on `--network app-net` so `app` connects to `db`).

   | Network Type | Description |
   | --- | --- |
   | `bridge` | Default; containers on same bridge can communicate |
   | `host` | Uses host network stack directly (no network isolation) |
   | `none` | No network access |
   | `overlay` | Used in multi-host setups (Docker Swarm) |
   | `macvlan` | Assigns MAC address to container (acts like physical device) |

4. **Q4. How is Environment-specific Configuration handled in Containers?**
   - Avoid hardcoding config values in images; use different configs for `dev`, `staging`, and `production`.
   - Use environment variables (`docker run -e NODE_ENV=production myapp:v1`), `.env` files (`env_file: .env` in `docker-compose.yml`), or Kubernetes ConfigMaps/Secrets.
   - Keep secrets in secret managers (not in code).

5. **Q5. What is CI/CD (Continuous Integration / Continuous Delivery / Continuous Deployment)?**

   | Aspect | Continuous Integration (CI) | Continuous Delivery (CD) | Continuous Deployment (CD) |
   | --- | --- | --- | --- |
   | **Goal** | Integrate code frequently | Prepare for release | Automatically deploy to production |
   | **Triggered by** | Code commit | After successful CI | After successful tests |
   | **Steps** | Build, test, lint | Build, test, deploy to staging | Build, test, deploy to production |
   | **Human intervention** | Not required | Manual approval (optional) | Not required |
   | **Benefit** | Early bug detection | Reliable releases | Faster delivery |

6. **Q6. How do Build and Deployment Pipelines work?**
   - A pipeline automates steps from code commit to deployment: Checkout code -> Build Docker image -> Run tests (unit/integration) -> Push image to registry (Docker Hub/ECR) -> Deploy to staging/production -> Run health checks -> Notify (Slack/Email).
   - **Common Tools:** GitHub Actions, GitLab CI, Jenkins, CircleCI.
   - **Simplified GitHub Actions Example:**
     ```yaml
     name: CI/CD
     on: [push]
     jobs:
       build:
         runs-on: ubuntu-latest
         steps:
           - uses: actions/checkout@v3
           - run: docker build -t myapp .
           - run: docker push myrepo/myapp:latest
           - run: kubectl apply -f k8s/
     ```

7. **Q7. What are Kubernetes Fundamentals?**
   - Kubernetes (K8s) is a container orchestration platform for deploying, scaling, and managing containers.
   - **Architecture:** Master Node / Control Plane (`API Server`, `Scheduler`, `Controller Manager`, `etcd`) + Worker Nodes.
   - **Common Objects:**
     - **Pod:** Smallest deployable unit
     - **Deployment:** Manages replicas
     - **Service:** Exposes pods
     - **Ingress:** External HTTP access
     - **ConfigMap:** Non-sensitive configuration
     - **Secret:** Sensitive data
     - **Horizontal Pod Autoscaler (HPA):** Auto-scales based on CPU/memory

8. **Q8. How do Rolling Deployments and Rollbacks work?**
   - **Rolling Deployment:** Gradually replaces old version (`v1`) pods with new version (`v2`) pods for zero downtime.
   - **Rollback:** Reverts to the previous version if issues occur.
   - **Kubernetes Commands:** `kubectl set image deployment/app ...`, `kubectl rollout status deployment/app`, `kubectl rollout undo deployment/app`.

9. **Q9. What is the difference between Blue-Green and Canary Deployments?**

   | Aspect | Blue-Green Deployment | Canary Deployment |
   | --- | --- | --- |
   | **Environments** | Two identical environments (blue & green) | Single environment (gradual rollout) |
   | **Traffic switch** | Switch 100% at once | Incremental (e.g., 10% -> 50% -> 100%) |
   | **Risk** | Low (easy rollback) | Lower (gradual, real user feedback) |
   | **Resource cost** | Higher (full duplicate env) | Lower |
   | **Use case** | Critical releases, low-risk instant switch | Test with real traffic, reduce blast radius |

---

### Backend Testing & Code Quality

1. **Q1. What is the difference between Unit, Integration, and End-to-End (E2E) Testing?**

   | Aspect | Unit Test | Integration Test | End-to-End (E2E) Test |
   | --- | --- | --- | --- |
   | **Scope** | Single function/class in isolation | Multiple components (e.g., service + DB) | Complete application user flow (frontend to backend) |
   | **Environment / Dependencies** | Mocked dependencies | Real or partially mocked components | Real environment (DB, external services, UI) |
   | **Speed** | Fast | Moderate | Slow |
   | **Reliability** | High | Medium | Lower (can be flaky) |
   | **Cost** | Low | Medium | High |
   | **Tools** | JUnit, pytest, Jest | Spring Boot Test, Testcontainers | Cypress, Selenium, Playwright |
   | **Example** | Test `calculateTotal()` / service method | Test API with DB | Test user signup flow |

2. **Q2. What is API Testing and what should you test?**
   - Validates API endpoints for correctness, performance, and security (types: functional, negative, security, load testing).
   - **What to test:** Status codes (`200`, `400`, `401`, `500`), response schema and data, headers (`Content-Type`, cache headers, etc.), authentication and authorization, rate limiting, and error handling/edge cases.
   - **Tools:** Postman, `curl`, REST Assured, pytest, Supertest, Newman.
   - **Example (`curl`):**
     ```bash
     curl -X POST http://localhost:8080/api/users \
       -H "Content-Type: application/json" \
       -d '{"name": "John", "age": 20}'
     ```

3. **Q3. What is the difference between Mocking and Stubbing?**

   | Aspect | Mocking | Stubbing |
   | --- | --- | --- |
   | **Purpose / Focus** | Replace real dependency with a mock object and verify interactions/behavior | Provide predefined/fixed responses without verifying interactions |
   | **Use case** | Unit testing | Unit / Integration testing |
   | **Example** | Mock DB call and verify it was called | Return mock user data / stub external API response |
   | **Tools** | Mockito (Java), Jest (JS), `unittest.mock` (Python) | Mockito, WireMock, Jest, Sinon |

4. **Q4. What are Test Fixtures?**
   - Pre-defined setup data and environment used for tests to keep them consistent and reusable (e.g., test database, mock objects, sample files/data, environment config, test users).
   - **Types:** Setup fixture (before test), Teardown fixture (after test), Shared fixture (reused across tests), Parameterized fixture (different datasets).
   - **Example (`pytest` fixture with setup/teardown):**
     ```python
     import pytest

     @pytest.fixture
     def client():
         # setup code
         c = create_test_client()
         yield c
         # teardown code
     ```

5. **Q5. What is Contract Testing?**
   - Ensures that the API contract (request/response schema) between provider and consumer does not change unexpectedly (validates structure, not business logic).
   - **Flow:** Consumer (expects contract) -> Contract schema -> Provider (verifies contract).
   - **Tools:** Pact, Spring Cloud Contract.

6. **Q6. How does Database Testing work?**
   - Verifies that data is stored, updated, and deleted correctly; tests CRUD operations, schema constraints (`UNIQUE`, `NOT NULL`, `FK`), transactions and rollback, complex queries/stored procedures, data consistency, and schema migrations.
   - Always use a separate test database—never production.
   - **Approaches / Tools:** Real DB (Testcontainers), in-memory DB (H2, SQLite), `pytest`, Flyway (migrations).
   - **Integration Test Flow:** 1. Insert test data -> 2. Call API/service -> 3. Verify data in DB -> 4. Cleanup after test.

7. **Q7. What is the difference between Load Testing and Stress Testing?**

   | Aspect | Load Testing | Stress Testing |
   | --- | --- | --- |
   | **Goal** | Measure performance under expected traffic | Find system limits / breaking point beyond normal capacity |
   | **Load** | Expected traffic | Higher than expected |
   | **Metrics** | Response time (avg/mean, p95, p99), throughput (req/sec), error rate (%), CPU/memory/DB connections | Same + breaking point |
   | **Use case** | Ensure system meets SLA | Identify bottlenecks and failure behavior |
   - **Tools:** JMeter, k6, Gatling, Locust.

8. **Q8. What is Test Coverage?**
   - Measures how much code is executed by tests: Line coverage, Branch coverage, Function coverage, and Statement coverage.
   - High coverage helps catch bugs, but 100% is not necessary—focus on meaningful tests, not just coverage numbers.
   - **Example (Java — JaCoCo):** `mvn test` followed by `mvn jacoco:report` generates an HTML coverage report.

9. **Q9. What should you look for in Code Reviews?**
   - Review code before merging to maintain quality and catch issues early.
   - **What to look for:** Correctness and edge cases, code readability and maintainability, proper error handling, security issues (input validation, auth), performance bottlenecks, tests added and coverage, adherence to coding standards.
   - **Best Practices:** Keep PRs small and focused, be constructive and respectful, use automated checks (lint, tests), discuss design choices, share knowledge with the team, and avoid nitpicks in favor of important issues.

10. **Q10. How do Clean Architecture principles enable Testable Code?**
    - Write modular, loosely coupled code by separating business logic from frameworks (DB, web, etc.) and using dependency injection, interfaces, and abstractions.
    - **Principles:** Single Responsibility Principle (SRP), Dependency Inversion Principle (DIP), keep business logic independent, use interfaces/abstractions, prefer composition over inheritance.
    - **Layered Architecture:** `Controllers (API layer)` -> `Services (Business logic)` -> `Repositories (Data access)` — write tests for each layer independently.

---

### Distributed Systems & Reliability Patterns

1. **Q1. How does the CAP Theorem apply in practice?**
   - In a distributed system, you cannot guarantee Consistency (C), Availability (A), and Partition Tolerance (P) simultaneously.
   - Since network partitions can happen in distributed systems, Partition Tolerance (P) is mandatory, so systems usually choose between **CP** and **AP**.

   | Model | Consistency (C) | Availability (A) | Partition Tolerance (P) | Examples |
   | --- | --- | --- | --- | --- |
   | **CA** | Yes | Yes | No | Traditional single-node RDBMS (no network partitions) |
   | **CP** | Yes | No (during partition) | Yes | HBase, MongoDB (strong config), banking systems |
   | **AP** | No (eventual) | Yes | Yes | Cassandra, DynamoDB, Redis (cluster), DNS, social feeds |

2. **Q2. How does the Circuit Breaker Pattern work?**
   - Prevents cascading failures by temporarily stopping requests to a failing dependent service.
   - **States:**
     - **Closed (Normal):** Requests flow normally. If failures exceed threshold -> transition to **Open**.
     - **Open (Fail Fast):** Requests fail immediately without calling the failing service. After timeout -> transition to **Half-Open**.
     - **Half-Open (Testing):** Allows limited test requests. On success -> reset to **Closed**; on failure -> return to **Open**.
   - **Benefits:** Prevents overload, faster failure response, improves system stability.

3. **Q3. How do Retry Policies and Exponential Backoff work?**
   - Retries handle temporary failures (network issues, timeouts, `5xx` errors).
   - Exponential backoff increases wait time between retries to avoid overloading the system: `delay = base * 2^n` (e.g., `base = 100ms`: Attempt 1 -> `100ms`, Attempt 2 -> `200ms`, Attempt 3 -> `400ms`).
   - Often combined with **random jitter** to avoid the thundering herd problem.

4. **Q4. What are Timeouts and Bulkheads?**
   - **Timeouts:** Set a maximum time to wait for a response to prevent requests from hanging forever. Configure separate timeouts for connect (`connectTimeout = 1s`), read (`readTimeout = 2s`), and write (`writeTimeout = 2s`), and return a fallback response on timeout.
   - **Bulkheads:** Isolate resources (separate thread pools or connection pools per service) so a failure in one service does not exhaust resources for others, improving fault isolation and stability.

5. **Q5. How do Idempotency Keys work?**
   - Ensures the same request can be processed multiple times without changing the result after the first successful execution (common in payment APIs, webhooks, retries).
   - **How it works:**
     1. Client generates a unique key for the request (e.g., `POST /payments` with header `Idempotency-Key: 12345`).
     2. Server stores the key along with the response/result.
     3. If the same key is sent again, the server returns the stored result instead of processing again.

6. **Q6. What are Sagas and Compensating Transactions?**
   - **Saga:** Pattern to manage distributed transactions across multiple services where each service performs a local transaction and publishes an event.
   - If any step fails, **compensating transactions** execute to undo previous steps (e.g., 1. Create Order -> 2. Process Payment -> 3. Update Inventory [fails] -> Compensate: Cancel Payment, Cancel Order).

7. **Q7. How does the Outbox Pattern solve the Dual-Write Problem?**
   - Ensures reliable event publishing alongside database changes (solving dual-write inconsistency between DB update and message broker publish).
   - **How it works:** Application writes business data and the event to an `outbox` table in the **same single DB transaction**; a separate Event Publisher worker reads the outbox table and publishes events to the message queue (Kafka/RabbitMQ).

8. **Q8. How does Leader Election work?**
   - Selects a single leader among multiple nodes to coordinate tasks (distributed task scheduling, managing cluster state, primary DB node, avoiding split-brain).
   - **How it works:** Each node tries to acquire a lock/lease -> one node becomes leader and sends periodic heartbeats -> if leader fails, another node is elected.
   - **Popular Tools:** ZooKeeper, etcd, Consul (using heartbeats and leases).

9. **Q9. What are Failure Recovery and Graceful Degradation?**
   - **Failure Recovery:** Detect failures, retry, restore service, and recover state.
   - **Graceful Degradation:** System continues operating with limited functionality instead of failing completely.
   - **Techniques & Examples:** Health checks and auto-restart; fallback responses (serve cached data if DB is down); feature toggles (if recommendation service is down, show popular items instead); queuing requests for later processing; read replicas and failover; allowing COD if online payment service is slow.

---

## System Design Interview Questions & Trade-offs

### System Design Fundamentals

1. **Q1. What is system design?**
   - System design is the process of designing a scalable, reliable, maintainable, and efficient software system to meet specific requirements.
   - It involves making architectural decisions, choosing technologies, and defining components and data flow.
   - **Goal:** Build a system that satisfies both functional and non-functional requirements.

2. **Q2. What is the difference between High-Level Design (HLD) and Low-Level Design (LLD)?**

   | Aspect | High-Level Design (HLD) | Low-Level Design (LLD) |
   | --- | --- | --- |
   | **Purpose** | Overall system architecture | Detailed component design |
   | **Focus** | What the system does | How to implement |
   | **Level** | Macro level | Micro level |
   | **Includes** | Components, services, DB, communication, architecture | Classes, methods, schemas, APIs, algorithms |
   | **Audience** | Stakeholders, architects | Developers |
   | **Output** | Architecture diagrams | Detailed design docs |

3. **Q3. What is the difference between Functional and Non-Functional Requirements?**

   | Functional Requirements | Non-Functional Requirements |
   | --- | --- |
   | Define **what** the system should do | Define **how well** the system should work |
   | Feature-specific | Quality attributes |
   | Examples: user login, search, place order | Examples: scalability, performance, availability, security |
   | Measured in terms of features | Measured using metrics (e.g., latency, uptime) |

4. **Q4. What is the difference between Vertical and Horizontal Scaling?**

   | Vertical Scaling (Scale Up) | Horizontal Scaling (Scale Out) |
   | --- | --- |
   | Increase resources of a single machine (CPU, RAM, storage) | Add more machines/instances |
   | Limited by hardware | Highly scalable; handles large traffic |
   | Easy to implement; single server | Requires load balancing |
   | Example: upgrade server to higher CPU/RAM | Example: add more app servers behind a load balancer |

5. **Q5. What is reliability in system design?**
   - Reliability is the ability of a system to perform its intended function correctly and consistently over time.
   - A reliable system has a low failure rate and recovers gracefully from failures.
   - Related concepts: availability, fault tolerance, data consistency.

6. **Q6. What is maintainability, and why is it important?**
   - Maintainability is the ease with which a system can be modified, updated, and fixed over time.
   - **Important because:** Requirements change over time; easier to add new features; reduces long-term costs; improves development speed and code quality.

7. **Q7. What is scalability in system design?**
   - Scalability is the ability of a system to handle increased load by efficiently adding resources without significant performance degradation.
   - **Types:** 1) Vertical scaling, 2) Horizontal scaling.

8. **Q8. What is availability in a distributed system?**
   - Availability is the ability of the system to remain accessible and operational for users when needed, measured as uptime percentage:
     - `Availability = Uptime / (Uptime + Downtime) * 100%`
   - Example: `99.9%` availability = ~8.76 hours of downtime per year.

9. **Q9. What is fault tolerance?**
   - Fault tolerance is the ability of a system to continue operating properly even if some components fail.
   - Achieved through redundancy, replication, failover mechanisms, and graceful degradation.
   - **Goal:** Minimize service disruption during failures.

10. **Q10. What is a Single Point of Failure (SPOF)?**
    - A component whose failure can bring down the entire system (e.g., single database, single server, single load balancer).
    - **How to avoid:** Use redundancy, replication, failover mechanisms, and distributed architecture.

11. **Q11. What is a distributed system?**
    - A distributed system is a collection of independent computers that work together to appear as a single system to users.
    - Components communicate over a network and coordinate to achieve a common goal (e.g., microservices, distributed databases, cloud systems).

12. **Q12. What is the difference between Monolithic and Distributed Architecture?**

    | Aspect | Monolithic Architecture | Distributed Architecture |
    | --- | --- | --- |
    | **Structure** | Single codebase, single deployment | Multiple services, independent deployment |
    | **Scalability** | Harder to scale | Easier to scale |
    | **Fault Isolation** | Low (one failure affects all) | High (isolated services) |
    | **Development** | Simpler initially | More complex |
    | **Use Cases** | Small to medium applications | Large-scale applications |

13. **Q13. What is a system design trade-off?**
    - A trade-off is a balance between two or more conflicting factors due to constraints.
    - **Examples:** Consistency vs Availability, Performance vs Cost, Simplicity vs Scalability, Strong Consistency vs High Throughput.
    - **Goal:** Choose the best balance based on requirements.

14. **Q14. How do you approach a system design interview?**
    1. Understand requirements (Functional & Non-Functional).
    2. Clarify assumptions and constraints.
    3. Estimate scale (back-of-the-envelope).
    4. Design high-level architecture (draw diagram).
    5. Deep dive into components (DB, cache, scaling, etc.).
    6. Consider failure cases and edge cases.
    7. Summarize and conclude.

15. **Q15. What factors determine the architecture of a software system?**
    - Scale of application (users, data, traffic)
    - Functional and non-functional requirements
    - Latency and performance requirements
    - Availability and reliability needs
    - Budget / cost constraints
    - Team size and expertise
    - Technology ecosystem and integrations
    - Regulatory and security requirements
    - Expected growth and future needs

---

### Requirements, Estimation and Capacity Planning

1. **Q1. How do you gather functional requirements for a system?**
   - Understand the problem domain and business goals.
   - Identify key users and their use cases.
   - Conduct stakeholder interviews and discussions.
   - List core features and user stories.
   - Define inputs, outputs, data to be stored, and main workflows.
   - Validate with real-world examples and edge cases.
   - **Example (Ride-hailing app):** User signup, search ride, book ride, track ride, make payment, view history.

2. **Q2. How do you identify non-functional requirements (NFRs)?**
   - Discuss expected scale, performance, availability, and security needs with stakeholders.
   - Consider business and user expectations, cost/regulatory/compliance constraints, and industry benchmarks.
   - **Common NFRs:** Scalability, performance (latency), availability, reliability, security, maintainability, observability.
   - **Example:** System should handle 1M users with `< 200ms` response time and `99.9%` availability.

3. **Q3. What is back-of-the-envelope estimation?**
   - A quick, rough estimation technique to get an order-of-magnitude number using assumptions and simple calculations.
   - Focuses on clarity of assumptions, not exact numbers (e.g., estimating RPS for a social media app).

4. **Q4. How do you estimate Daily Active Users (DAU)?**
   - Use product requirements, market research, and benchmarks; consider Monthly Active Users (MAU) and active ratio:
     - `DAU = MAU × (DAU / MAU ratio)`
   - **Example:** If `MAU = 10M` and `20%` are daily active -> `DAU = 10M × 0.2 = 2M`.

5. **Q5. How do you estimate Requests Per Second (RPS)?**
   - Step 1: Estimate total requests per day (e.g., `100M` requests/day).
   - Step 2: Divide by seconds in a day (`86,400`): `RPS = 100M / 86,400 ≈ 1,157 RPS`.
   - Step 3: Consider read/write ratio and peak RPS.

6. **Q6. How do you estimate bandwidth requirements?**
   - `Bandwidth = Data transferred per second = Average response size × RPS` (consider both ingress uploads and egress downloads).
   - **Example:** If avg response size = `100 KB` and `RPS = 3,500` -> `100 KB × 3,500 = 350,000 KB/s ≈ 341 MB/s ≈ 2.7 Gbps`.

7. **Q7. How do you calculate storage requirements for a system?**
   - `Storage = (Total data per user × Total users × Replication factor) + Overhead (indexes, metadata, backups)`.
   - **Example (Social Media):** Avg `5 MB` per user × `100M` users × replication factor `3` = `1,500M MB = 1.5 PB`; with overhead ≈ `2 PB`.

8. **Q8. What is peak traffic, and how do you estimate it?**
   - Peak traffic is the highest expected load in a given period (e.g., during launches or flash sales).
   - `Peak RPS = Average RPS × Peak factor` (common peak factors: `2x` to `10x`).
   - **Example:** Average RPS = `1,000`, peak factor = `5` -> `Peak RPS = 5,000`.

9. **Q9. What is read-to-write ratio?**
   - The ratio of read operations to write operations in a system; helps choose database, caching strategy, and scaling.
   - **Read-heavy systems:** Social media feeds, content platforms.
   - **Write-heavy systems:** Chat apps, real-time gaming.
   - **Example:** `9,000` reads and `1,000` writes per minute -> Read-to-Write ratio = `9:1`.

10. **Q10. What is capacity planning?**
    - The process of estimating and provisioning required resources (servers, storage, network) to meet current and future demand efficiently.
    - **Process:** Estimate workload -> Project future growth -> Calculate resource needs -> Provision & monitor -> Adjust and scale.

11. **Q11. How do you estimate the number of servers required?**
    - Step 1: Calculate total RPS and resource usage per request (CPU, Memory), e.g., Total RPS = `5,000`.
    - Step 2: Find capacity of one server (e.g., `500 RPS`).
    - Step 3: `Servers needed = Required capacity / Capacity per server` -> `5,000 / 500 = 10` servers.
    - Step 4: Add buffer for redundancy and peak load (e.g., `13` servers).

12. **Q12. What is a Service-Level Agreement (SLA)?**
    - A formal contract between service provider and customer defining the expected level of service, measurable metrics (uptime, response time), and penalties for breaches.
    - **Example:** `99.9%` uptime (max ~43 minutes downtime per month).

13. **Q13. What is a Service-Level Objective (SLO)?**
    - A target value for a specific service metric used internally by engineering teams to define desired reliability or performance (e.g., `99.95%` successful requests, `200ms` p95 latency).

14. **Q14. What is a Service-Level Indicator (SLI), and how do SLI, SLO, and SLA relate?**
    - **SLI:** Actual measured value of a service metric tracking real-time performance (e.g., request success rate, latency, error rate, throughput), used to determine if an SLO is being met.
    - **Relationship:** `SLA (contract with customer)` -> `SLO (internal target level)` -> `SLI (measured metric)`.

15. **Q15. How do you prioritize features when designing a system?**
    - Start with core features (MVP), prioritize by business value, user impact, non-functional requirements (scale, security, availability), technical feasibility, dependencies, cost/resources, and time to market.
    - Use frameworks like **MoSCoW** (`Must Have`, `Should Have`, `Could Have`, `Won't Have` in current scope) and iterate based on feedback.

---

### Networking and Communication Protocols

1. **Q1. What happens when you enter a URL in a browser?**
   1. URL is parsed (protocol, domain, path, etc.).
   2. DNS query resolves domain name to IP address.
   3. TCP connection is established (3-way handshake).
   4. If HTTPS, TLS handshake happens.
   5. HTTP request is sent to the server.
   6. Server processes the request and sends a response.
   7. Browser receives response, parses HTML, and requests additional resources (CSS, JS, images).
   8. Browser renders the page.

2. **Q2. What is the difference between TCP and UDP?**

   | Aspect | TCP | UDP |
   | --- | --- | --- |
   | **Connection** | Connection-oriented | Connectionless |
   | **Reliability** | Reliable (ACK, retransmission) | Unreliable (no guarantee) |
   | **Ordering** | Maintains order | No ordering guarantee |
   | **Flow control** | Yes | No |
   | **Header size** | 20 bytes (larger) | 8 bytes (smaller) |
   | **Speed** | Slower | Faster |
   | **Use cases** | HTTP, HTTPS, FTP, email, file transfer | Video streaming, gaming, VoIP, DNS, real-time apps |

3. **Q3. What is the difference between HTTP and HTTPS?**

   | Aspect | HTTP | HTTPS |
   | --- | --- | --- |
   | **Meaning** | HyperText Transfer Protocol | HTTP over SSL/TLS |
   | **Port number** | 80 | 443 |
   | **Security** | Not secure (data in plaintext; can be read/modified) | Encrypted using SSL/TLS |
   | **Performance** | Faster (no encryption) | Slightly slower |
   | **Use cases** | Internal/trusted networks | Most modern web applications |

4. **Q4. What is DNS, and how does it work?**
   - DNS (Domain Name System) converts human-readable domain names (e.g., `www.google.com`) to IP addresses using a hierarchical, distributed system.
   - **Process:**
     1. Browser checks local cache.
     2. If not found, queries recursive DNS server.
     3. Recursive server queries Root Server -> TLD Server -> Authoritative DNS Server.
     4. Gets IP address and returns it to the client.
     5. IP is cached for future requests (based on TTL).

5. **Q5. What is the difference between HTTP/1.1, HTTP/2, and HTTP/3?**

   | Aspect | HTTP/1.1 | HTTP/2 | HTTP/3 |
   | --- | --- | --- | --- |
   | **Format** | Text-based | Binary | Uses QUIC (over UDP) |
   | **Connection** | One request at a time | Multiplexed streams | Multiplexed over UDP |
   | **Head-of-line blocking** | Yes | Yes (at TCP level) | No (QUIC fixes it) |
   | **Header Compression** | No | Yes (HPACK) | Yes (QPACK) |
   | **Transport** | TCP | TCP | UDP (QUIC) |
   | **Performance** | Slower | Faster | Fastest (less latency) |
   | **Use cases** | Basic web browsing | Modern web apps | High-performance apps |

6. **Q6. What is a REST API?**
   - REST (Representational State Transfer) is an architectural style for building web services using standard HTTP methods and stateless communication with resources in JSON/XML.
   - Principles: stateless, client-server, cacheable, uniform interface, layered system.

7. **Q7. What is the difference between REST and SOAP?**

   | Aspect | REST | SOAP |
   | --- | --- | --- |
   | **Type** | Architectural style | Protocol |
   | **Data format** | JSON, XML, etc. | Only XML |
   | **Performance** | Faster, lightweight | Slower, heavy |
   | **Flexibility** | More flexible | Strict standards |
   | **State** | Stateless | Can be stateful |
   | **Security** | Uses HTTPS, JWT, etc. | Built-in WS-Security |
   | **Use cases** | Web & mobile apps | Enterprise systems (banking, etc.) |

8. **Q8. What is GraphQL, and when should it be used?**
   - GraphQL is a query language for APIs developed by Facebook that allows clients to request only the specific data they need using a single endpoint and schema, reducing over-fetching and under-fetching.
   - **Use when:** Multiple clients have different data needs, complex data relationships exist, or you want to reduce multiple API calls.
   - **Example Query:**
     ```graphql
     query {
       user(id: 1) {
         name
         posts {
           title
         }
       }
     }
     ```

9. **Q9. What are WebSockets?**
   - WebSockets provide a full-duplex, persistent connection between client and server, allowing real-time bidirectional communication where both sides can send messages independently.
   - **Use cases:** Chat apps, live notifications, online gaming, real-time updates.

10. **Q10. What is the difference between Polling, Long Polling, and WebSockets?**

    | Aspect | Polling | Long Polling | WebSockets |
    | --- | --- | --- | --- |
    | **Mechanism** | Client requests at regular intervals | Client keeps request open until data arrives | Persistent full-duplex connection |
    | **Server load** | High (many empty requests) | Medium | Low |
    | **Real-time** | Not real-time | Near real-time | Real-time |
    | **Complexity** | Simple | Moderate | Higher |
    | **Use cases** | Simple status checks | Notifications | Chat, gaming, live updates |

11. **Q11. What is gRPC?**
    - gRPC is a high-performance, open-source RPC framework developed by Google using HTTP/2 for transport and Protocol Buffers (protobuf) for serialization.
    - Supports multiple languages, bi-directional streaming, and efficient communication; widely used for internal microservices communication.

12. **Q12. What is the difference between Synchronous and Asynchronous Communication?**

    | Aspect | Synchronous | Asynchronous |
    | --- | --- | --- |
    | **Blocking** | Client waits for response (blocking) | Client does not wait (non-blocking) |
    | **Coupling** | Tight coupling | Loose coupling |
    | **Example** | HTTP request-response, RPC | Message queues (Kafka, RabbitMQ) |
    | **Use cases** | Simple immediate requests | High throughput, background processing |

13. **Q13. What is a CDN, and how does it work?**
    - A CDN (Content Delivery Network) caches content at geographically distributed edge servers closer to users to reduce latency and improve availability.
    - **Flow:** User requests resource -> CDN serves from nearest edge server if cached; if not cached, fetches from origin server and caches it.

14. **Q14. What is a Reverse Proxy?**
    - A server that sits in front of one or more backend servers, receives client requests, and forwards them to backend servers (handling load balancing, caching, SSL termination, security, etc.).

15. **Q15. What is the difference between a Forward Proxy and a Reverse Proxy?**
    - **Forward Proxy:** Sits in front of clients, hides client IP/identity, enforces client-side policies/filtering, and forwards client requests to the internet.
    - **Reverse Proxy:** Sits in front of backend servers, hides internal server infrastructure, and handles load balancing, SSL termination, caching, and security.

---

### Load Balancing and Traffic Management

1. **Q1. What is load balancing?**
   - Load balancing distributes incoming network traffic across multiple servers to ensure efficient resource utilization, high availability, and better performance, avoiding overloading any single server.

2. **Q2. Why is a load balancer required in distributed systems?**
   - Distributes traffic evenly among multiple servers.
   - Prevents a single server from being overwhelmed.
   - Improves availability and fault tolerance (routes only to healthy servers).
   - Enables horizontal scaling and zero-downtime deployments.
   - Handles traffic spikes efficiently.
   - Provides health checks, SSL termination, rate limiting, and session persistence.

3. **Q3. What is the difference between Layer 4 and Layer 7 load balancing?**

   | Aspect | Layer 4 Load Balancer | Layer 7 Load Balancer |
   | --- | --- | --- |
   | **OSI Layer** | Transport layer (TCP/UDP) | Application layer (HTTP/HTTPS) |
   | **Routing based on** | IP address, port number | URL, headers, cookies, content |
   | **Protocols** | TCP, UDP | HTTP, HTTPS (application-level) |
   | **Content inspection** | No (only packet info) | Yes (full request/response) |
   | **Performance** | Faster, lower latency | Slightly slower (more processing) |
   | **Use cases** | General traffic, non-HTTP apps (DB, game servers) | Web apps, microservices, API routing, content-based routing |
   | **Examples** | AWS NLB, HAProxy (L4) | AWS ALB, Nginx, Envoy, HAProxy (L7) |

4. **Q4. What is round-robin load balancing?**
   - Requests are distributed to servers in a fixed cyclic order.
   - Simple and easy to implement; works well when all servers have similar capacity.
   - Does not consider server load or health unless combined with health checks.

5. **Q5. What is least-connections load balancing?**
   - Each new request is sent to the server with the fewest active connections.
   - Considers real-time server load; suitable for applications with varying processing times or long-lived connections (e.g., WebSocket, database connections).

6. **Q6. What is session persistence or sticky sessions?**
   - Ensures that a user's requests are always routed to the same server for a given session (useful when the server stores session data in memory).
   - Implemented via IP hashing, cookies, or session ID in requests.
   - **Drawback:** Can lead to uneven load distribution if not handled properly.

7. **Q7. What is active-passive load balancing?**
   - One active server handles all traffic while a passive/standby server remains idle and takes over on failover.
   - **Drawback:** Standby server is underutilized (wasted resources).

8. **Q8. What is active-active load balancing?**
   - Multiple servers are active simultaneously and share the load, providing higher availability and better resource utilization (if one fails, others continue handling traffic). Common in large-scale distributed systems.

9. **Q9. What is the difference between a Load Balancer and an API Gateway?**

   | Aspect | Load Balancer | API Gateway |
   | --- | --- | --- |
   | **Primary role** | Distribute network traffic | Manage and route API requests |
   | **Layer** | Layer 4 / Layer 7 | Application layer (Layer 7) |
   | **Main function** | Route requests to healthy servers | Routing, authorization, rate limiting, request/response transformation |
   | **Works with** | All TCP/UDP/HTTP traffic | Mainly HTTP/HTTPS APIs |
   | **Features** | Health checks, traffic distribution, SSL termination | Authentication, rate limiting, caching, protocol translation |
   | **Examples** | Nginx, HAProxy, AWS ALB/NLB | Kong, Apigee, AWS API Gateway |

10. **Q10. What is consistent hashing in load balancing?**
    - A hashing technique that distributes traffic or data across multiple servers while minimizing redistribution when servers are added or removed.
    - Servers and keys (e.g., `userId`/IP) are mapped onto a hash ring, and requests route to the nearest server clockwise. Commonly used in distributed caches and load balancing.

11. **Q11. What is health checking in a load balancer?**
    - Load balancer periodically checks backend server health (via HTTP/HTTPS `GET /health`, TCP port check, or custom application checks).
    - Unhealthy servers are automatically removed from the pool for high availability and automatic recovery.

12. **Q12. What is rate limiting?**
    - Restricts the number of requests a client can make in a given time window (e.g., 100 requests per minute per user), usually rejecting excess requests to prevent abuse, ensure fair usage, and protect backend systems.

13. **Q13. What is throttling, and how does it differ from rate limiting?**
    - Throttling reduces/slows down the rate of requests when the system is under high load rather than completely blocking everything.
    - **Rate Limiting:** Prevent abuse; rejects excess requests based on a fixed limit.
    - **Throttling:** Handle system overload; slows down excess requests when the system is under stress.

14. **Q14. What are token-bucket and leaky-bucket algorithms?**
    - **Token Bucket:** Tokens are added to a bucket (capacity N) at a fixed rate; each request consumes a token; if no tokens remain, the request is rejected/queued. Allows controlled bursts of traffic.
    - **Leaky Bucket:** Requests enter a queue/bucket and are processed at a constant fixed rate; if the bucket is full, new requests are dropped. Smooths traffic and prevents bursts.

15. **Q15. How do you prevent a traffic spike from overwhelming your backend?**
    - Use a load balancer and auto-scaling to add instances dynamically.
    - Use a CDN for static content.
    - Apply rate limiting and throttling.
    - Use caching (e.g., Redis, CDN) to reduce backend/DB load.
    - Use queue-based architecture (e.g., Kafka, SQS) to process spikes asynchronously.
    - Implement circuit breakers and backpressure.
    - Serve degraded responses if needed (graceful degradation).
    - Monitor traffic and set up alerts for unusual spikes.

---

### Database Fundamentals

1. **Q1. What is the difference between SQL and NoSQL databases?**

   | Aspect | SQL (Relational) | NoSQL (Non-Relational) |
   | --- | --- | --- |
   | **Data model** | Structured tables (rows, columns) | Document, key-value, wide-column, graph |
   | **Schema** | Fixed schema | Flexible schema |
   | **Query language** | SQL | Varies (MongoDB query, Cassandra CQL, etc.) |
   | **Consistency** | Strong ACID compliance | Often eventual consistency (BASE) |
   | **Scalability** | Vertical (can scale horizontally with sharding) | Designed for horizontal scaling |
   | **Use cases** | Transactional systems (Banking, ERP, e-commerce) | Large scale, unstructured data (Social media, logs, IoT) |
   | **Examples** | MySQL, PostgreSQL, Oracle, SQL Server | MongoDB, Cassandra, Redis, DynamoDB, HBase, Neo4j |

2. **Q2. When would you choose a relational database?**
   - When data is structured and has clear relationships.
   - When strong consistency and ACID transactions are required.
   - When complex queries with joins are needed.
   - When data integrity is critical (e.g., banking, inventory management, ERP, e-commerce) and schema changes are less frequent.

3. **Q3. When would you choose a NoSQL database?**
   - When dealing with large scale and high write/read throughput.
   - When data is unstructured or semi-structured (JSON, logs, user data).
   - When horizontal scalability and flexible/evolving schemas are needed.
   - When eventual consistency is acceptable (e.g., social media, real-time analytics, content stores, IoT, caching).

4. **Q4. What is database normalization?**
   - Organizing data to reduce redundancy and improve data integrity by splitting large tables into smaller related tables and defining relationships.
   - Avoids update, insert, and delete anomalies. Normal forms: `1NF`, `2NF`, `3NF`, `BCNF`.

5. **Q5. What is database denormalization?**
   - Intentionally adding redundancy to improve read performance by reducing joins and complex queries (e.g., storing `user_name` inside `Orders`).
   - Used in read-heavy systems (analytics, reporting). Trade-off: higher storage cost and possible data inconsistency.

6. **Q6. What are primary keys and foreign keys?**
   - **Primary Key:** Uniquely identifies each record in a table, cannot be `NULL`, ensures entity integrity.
   - **Foreign Key:** A field in one table referencing the primary key of another table, ensuring referential integrity.

7. **Q7. What is an index in a database?**
   - A data structure that speeds up data retrieval operations (search, filtering, sorting) like an index in a book.
   - Improves read performance but increases storage and slows down write operations (`INSERT`/`UPDATE`/`DELETE`).
   - **Types:** B-tree, Hash, Bitmap, Full-text, etc.

8. **Q8. What is the difference between clustered and non-clustered indexes?**

   | Aspect | Clustered Index | Non-Clustered Index |
   | --- | --- | --- |
   | **Data Storage** | Data stored in index (physical order of rows) | Separate structure with pointers to data |
   | **Count per table** | Only one | Multiple allowed |
   | **Performance** | Faster for range queries | Slower (needs extra lookup) |
   | **Size** | Smaller (no extra pointers) | Larger (stores pointers) |
   | **Use case** | Usually primary key | Used for additional search columns |

9. **Q9. How does a B-tree index work?**
   - A balanced tree data structure used in most relational databases that stores keys in sorted order and keeps all leaf nodes at the same level.
   - Each node can hold multiple keys and children, providing `O(log n)` search, insert, and delete.

10. **Q10. What is a composite index?**
    - An index on multiple columns in a table (e.g., `CREATE INDEX idx ON orders(user_id, order_date);`) that improves queries filtering/sorting on those columns together.
    - Column order matters (**leftmost prefix rule**).

11. **Q11. What is database partitioning?**
    - Dividing a large table into smaller partitions based on a key (Range, List, or Hash partitioning) stored separately within the **same database server** (e.g., partition `orders` table by year/date).
    - Improves query performance, management, and maintenance.

12. **Q12. What is database sharding?**
    - Splitting data across **multiple database servers (nodes)** where each shard holds a subset of data based on a sharding key (e.g., `user_id` 1–1000 on Shard 1, 1001–2000 on Shard 2).
    - Used for horizontal scaling to handle very large datasets and high traffic.

13. **Q13. What is the difference between partitioning and sharding?**

    | Aspect | Partitioning | Sharding |
    | --- | --- | --- |
    | **Scope** | Within a single database server | Across multiple servers |
    | **Data location** | Partitions on same server | Shards on different servers |
    | **Complexity** | Lower | Higher (needs routing/rebalancing) |
    | **Use case** | Large table, query performance | Scale horizontally for very large datasets & traffic |
    | **Example** | Partition `orders` table by date | Shard `users` by `user_id` |

14. **Q14. What is database replication?**
    - Maintaining copies of the same data across multiple servers for high availability, fault tolerance, and read scaling (`Primary` handles writes -> `Replicas` handle reads).
    - **Types:** Synchronous replication (strong consistency) and Asynchronous replication (better performance).

15. **Q15. How do you choose a database for a new application?**
    1. Understand data requirements (structured vs unstructured).
    2. Evaluate query patterns and relationships (joins, complex queries).
    3. Assess consistency and availability needs (ACID vs eventual).
    4. Consider expected scale and read/write throughput.
    5. Consider ecosystem and team expertise.
    6. Evaluate cost and operational complexity.
    7. Prototype and benchmark if needed (SQL for transactional/structured data; NoSQL for large scale/flexible schema; NewSQL for SQL with horizontal scaling).

---

### Database Scaling and Transactions

1. **Q1. What is read replication?**
   - Maintaining multiple copies (read replicas) of a primary database (leader) to handle read traffic while all writes go to the primary and replicate to replicas.
   - Scales read-heavy workloads and improves availability.

2. **Q2. What is the difference between synchronous and asynchronous replication?**

   | Aspect | Synchronous Replication | Asynchronous Replication |
   | --- | --- | --- |
   | **Write commit** | Waits for replicas to acknowledge | Does not wait for replicas |
   | **Consistency** | Strong consistency | Eventual consistency |
   | **Latency** | Higher (more round trips) | Lower |
   | **Availability** | Lower (if replica is slow/down) | Higher |
   | **Use cases** | Financial systems, critical data | Read scaling, high-performance systems |
   | **Examples** | PostgreSQL synchronous replication | MySQL async replication |

3. **Q3. What is replication lag?**
   - The delay between a write on the primary database and when the change appears on a replica (measured in time or pending transactions).
   - Caused by network latency, high write load, large transactions, or a slow replica; can lead to stale reads on replicas.

4. **Q4. What is database failover?**
   - Automatically (or manually) switching to a standby database when the primary database fails, ensuring high availability and minimal downtime.

5. **Q5. What is a database transaction?**
   - A sequence of one or more database operations executed as a single logical unit of work: either all operations succeed (`COMMIT`) or all fail (`ROLLBACK`), ensuring data consistency (e.g., transferring money from Account A to Account B).

6. **Q6. What are ACID properties?**

   | Property | Description |
   | --- | --- |
   | **Atomicity** | All operations in a transaction succeed or all fail |
   | **Consistency** | Database remains in a valid state after transaction |
   | **Isolation** | Transactions do not interfere with each other |
   | **Durability** | Once committed, changes persist even after failures |

7. **Q7. What is connection pooling?**
   - Maintains a pool of pre-established database connections that can be reused by multiple clients, reducing the overhead of creating/closing connections and improving performance under high traffic.

8. **Q8. What is the difference between optimistic and pessimistic locking?**

   | Aspect | Optimistic Locking | Pessimistic Locking |
   | --- | --- | --- |
   | **Approach** | Assumes low conflict | Assumes high conflict |
   | **How it works** | Checks for conflict at commit time (`version`/`timestamp`) | Locks the data before update |
   | **Performance** | Better in low contention | Better in high contention |
   | **Blocking** | No blocking | Blocks other transactions |
   | **Use cases** | Read-heavy systems | Write-heavy systems |
   | **Example** | Version column check on `UPDATE` | `SELECT ... FOR UPDATE` |

9. **Q9. What is transaction isolation?**
   - Defines how transaction operations are visible to other concurrent transactions, controlled using isolation levels (`Read Uncommitted`, `Read Committed`, `Repeatable Read`, `Serializable`).
   - Higher isolation gives more consistency at the cost of lower performance.

10. **Q10. What are dirty reads, non-repeatable reads, and phantom reads?**
    - **Dirty Read:** Reading uncommitted data from another transaction (occurs in Read Uncommitted).
    - **Non-Repeatable Read:** Same query returns a different result for a row within a transaction because another transaction committed an update (occurs in Read Uncommitted, Read Committed).
    - **Phantom Read:** New rows appear in a result set when the same query is run again (occurs in Read Uncommitted, Read Committed, Repeatable Read).

11. **Q11. What is a deadlock in a database?**
    - Occurs when two or more transactions wait for each other to release locks (e.g., T1 locks Row A and waits for Row B; T2 locks Row B and waits for Row A), preventing either from proceeding.
    - **Handling:** Deadlock detection (wait-for graph), timeout and rollback one transaction, consistent locking order.

12. **Q12. What is eventual consistency?**
    - Updates propagate to all replicas over time, and the system eventually reaches a consistent state.
    - Offers high availability and low latency; common in distributed systems and NoSQL databases (DynamoDB, Cassandra).

13. **Q13. What is strong consistency?**
    - Once a write is committed, all subsequent reads from any node will see the latest data (no stale reads).
    - Comes at the cost of higher latency and lower availability (e.g., traditional relational databases, Google Spanner).

14. **Q14. What is the difference between offset and cursor-based pagination?**

    | Aspect | Offset Pagination | Cursor Pagination |
    | --- | --- | --- |
    | **Mechanism** | Uses `OFFSET` and `LIMIT` | Uses a cursor (last seen value, e.g., `WHERE id > ?`) |
    | **Performance** | Slower for large offsets | Faster for large datasets |
    | **Consistency** | Can miss or duplicate data if rows change | More consistent |
    | **Use case** | Small datasets, simple page-number UIs | Large datasets, real-time feeds |
    | **Example** | `SELECT * FROM users LIMIT 20 OFFSET 40` | `SELECT * FROM users WHERE id > 40 LIMIT 20` |

15. **Q15. How would you scale a database handling millions of requests?**
    - Use read replicas to handle read traffic.
    - Implement sharding/partitioning (with a sharded DB for writes/scale).
    - Use proper indexing and query optimization; optimize schema and avoid expensive joins.
    - Use connection pooling.
    - Cache frequently accessed data (e.g., Redis) and archive/purge old data if possible.
    - Use asynchronous processing for non-critical writes.
    - Monitor and auto-scale metrics (CPU, I/O, QPS), or use distributed databases (e.g., CockroachDB, DynamoDB) if needed.

---

### Caching and Content Delivery

1. **Q1. What is caching in system design?**
   - Storing frequently accessed data in a faster storage layer closer to the user/application to reduce latency and avoid repeated computation or DB queries.
   - Can be applied at client, CDN, server, and database levels (e.g., storing user profile in Redis).

2. **Q2. Why is caching used in large-scale applications?**
   - Reduces response time and latency.
   - Decreases load on backend services and databases.
   - Improves throughput and scalability.
   - Handles high traffic and burst loads.
   - Reduces infrastructure cost.
   - Enhances user experience and helps fault tolerance (can serve stale data).

3. **Q3. What is the difference between client-side and server-side caching?**

   | Aspect | Client-side Caching | Server-side Caching |
   | --- | --- | --- |
   | **Location** | User's device (browser/app) | Server (app/cache server) |
   | **Data cached** | Static files, API responses | Application data, query results, sessions |
   | **Control** | Managed by browser or app | Managed by application |
   | **Examples** | Browser cache, local storage | Redis, Memcached, in-memory cache |
   | **Use cases** | Static assets, UI data | Dynamic data, database queries, sessions |

4. **Q4. What is an in-memory cache?**
   - A cache storing data in RAM for extremely fast access (microsecond latency) for frequently accessed query results, sessions, counters, etc.
   - Volatile (data lost on restart unless persistence is enabled). Examples: Redis, Memcached, Hazelcast, Caffeine.

5. **Q5. What is Redis, and when would you use it?**
   - An open-source, in-memory data store supporting rich data structures (strings, hashes, lists, sets, sorted sets, bitmaps, streams), TTL, persistence, and replication.
   - **Use cases:** Caching, session store, leaderboards, real-time analytics, rate limiting, pub/sub, distributed locks, user presence, queues (via streams/lists).

6. **Q6. What is Memcached?**
   - A high-performance, distributed, multi-threaded, lightweight in-memory key-value store designed solely for simple caching (no complex data structures or persistence).
   - **Use cases:** Simple caching of DB queries, session storage, static/dynamic content.

7. **Q7. What is the difference between Redis and Memcached?**

   | Aspect | Redis | Memcached |
   | --- | --- | --- |
   | **Data structures** | Strings, hashes, lists, sets, sorted sets, etc. | Only key-value |
   | **Persistence** | Yes (RDB / AOF) | No (in-memory only) |
   | **Features** | TTL, replication, pub/sub, transactions, Lua scripting | Basic caching |
   | **Performance** | Very fast (slightly more overhead for features) | Very fast (simple, multi-threaded) |
   | **Use cases** | Caching, real-time features, queues, counters | Simple caching, session store |

8. **Q8. What are cache hit ratio and cache miss ratio?**
   - **Cache Hit Ratio:** Percentage of requests served from cache: `(Cache Hits / Total Requests) × 100`.
   - **Cache Miss Ratio:** Percentage of requests not found in cache: `(Cache Misses / Total Requests) × 100`.
   - Higher hit ratio = better performance.

9. **Q9. What is cache-aside caching?**
   - Also called lazy caching: application checks cache first; if not found (miss), fetches from DB, stores in cache, and returns to client. Most commonly used pattern.

10. **Q10. What is read-through caching?**
    - Cache handles data loading automatically: application always reads from cache, and the cache internally fetches from the database on a miss, simplifying application code.

11. **Q11. What is write-through caching?**
    - Data is written to cache and database simultaneously; ensures cache is always consistent with DB at the cost of higher write latency.

12. **Q12. What is write-back caching?**
    - Data is written to cache first (updated immediately) and later asynchronously written to the database.
    - Gives lower write latency, but carries risk of data loss if the cache fails before writing to DB.

13. **Q13. What is cache invalidation?**
    - Process of removing or updating stale data from cache when underlying data changes:
      - Time-based expiration (TTL)
      - Explicit invalidation (on write/update)
      - Event-based invalidation (using pub/sub)
      - Versioning (store version in key)

14. **Q14. What are cache stampedes and cache penetration?**
    - **Cache Stampede (Thundering Herd):** Occurs when a large number of requests miss the cache at the same time (e.g., hot key expires) and all hit the database simultaneously.
      - **Mitigation:** TTL with random jitter, distributed locks, stale-while-revalidate, pre-warming cache.
    - **Cache Penetration:** Occurs when requests for non-existent keys repeatedly bypass cache and hit the DB (can be exploited by attackers querying random keys).
      - **Mitigation:** Bloom filters, caching null/empty values, input validation, rate limiting.

15. **Q15. How would you design a caching strategy for a high-traffic application?**
    1. Identify cacheable data (read-heavy, frequently accessed, less volatile).
    2. Choose the right cache layer (in-memory, CDN, client).
    3. Decide caching pattern (cache-aside / read-through).
    4. Set TTL and eviction policy (LRU, LFU).
    5. Handle cache invalidation (on updates, events).
    6. Prevent stampede & penetration (TTL jitter, distributed locks, Bloom filter).
    7. Use multi-level caching (`Client -> CDN -> App -> Cache -> DB`).
    8. Monitor metrics (hit ratio, latency, memory usage).
    9. Plan for high availability (replication, clustering).
    10. Test with realistic traffic and optimize.

---

### Distributed Systems and the CAP Theorem

1. **Q1. What is a distributed system?**
   - A collection of independent computers (nodes) that communicate via message passing over a network (no shared memory) and work together to appear as a single system.
   - Designed for scalability, fault tolerance, and high availability (e.g., Google Search, Amazon, Kubernetes, distributed databases).

2. **Q2. What is the CAP theorem?**
   - States that in a distributed system, it is impossible to simultaneously guarantee all three properties during a network partition: **Consistency (C)**, **Availability (A)**, and **Partition Tolerance (P)** — you can choose at most two.

3. **Q3. What do consistency, availability, and partition tolerance mean in CAP?**
   - **Consistency (C):** All nodes see the same data at the same time; a read always returns the latest write (strong consistency).
   - **Availability (A):** Every request receives a response (success or failure); no request is left hanging.
   - **Partition Tolerance (P):** The system continues to operate even if there is a network partition (messages between nodes are lost or delayed).

4. **Q4. Why can't a distributed system guarantee all three CAP properties during a network partition?**
   - During a network partition, some nodes cannot communicate with others.
   - To remain **Available** (respond to requests), a node may return stale data -> violates **Consistency**.
   - To maintain **Consistency**, a node may reject requests -> violates **Availability**.
   - Since Partition Tolerance is mandatory in real-world distributed systems, we choose between Consistency and Availability during a partition.

5. **Q5. What is the PACELC theorem?**
   - Extends CAP by considering both partition and normal scenarios:
     - If there is a **P**artition -> choose **A**vailability or **C**onsistency.
     - **E**lse (no partition) -> choose **L**atency or **C**onsistency.
   - Most real systems prefer low latency during normal operation.

6. **Q6. What is consensus in distributed systems?**
   - Ensuring all nodes in a distributed system agree on a single value (e.g., leader identity or committed state) for leader election, state replication, and configuration changes.
   - **Properties:** Safety (all non-faulty nodes agree on the same value), Liveness (system eventually reaches a decision), Fault tolerance (works even if some nodes fail).
   - **Algorithms:** Raft, Paxos, ZAB (ZooKeeper).

7. **Q7. What is the Raft consensus algorithm?**
   - A consensus algorithm designed to be simpler and easier to understand than Paxos; elects a leader and replicates a log of commands across follower nodes using term-based elections.
   - **Roles:** Leader (handles client requests, replicates log), Follower (responds to leader), Candidate (starts election if leader fails). Ensures strong consistency and fault tolerance.

8. **Q8. What is the Paxos algorithm?**
   - A consensus algorithm widely used in distributed systems with three roles: **Proposer** (suggests a value), **Acceptor** (accepts a value), **Learner** (learns chosen value).
   - Uses `Prepare` and `Accept` phases; tolerates node failures as long as a majority of nodes are available.

9. **Q9. What is leader election?**
   - Selecting one node as the leader among multiple nodes to coordinate tasks (handling writes, managing state).
   - **Requirements:** At most one leader at a time, fault tolerant, eventually elect a new leader on failure.
   - **Algorithms/Tools:** Raft, Paxos, Bully algorithm, ZooKeeper.

10. **Q10. What is split-brain in a distributed system?**
    - Occurs when a network partition causes multiple nodes to believe they are the leader simultaneously, leading to inconsistent data and conflicting writes.
    - **Mitigation:** Quorum-based voting, fencing tokens or distributed locks, majority-based leader election (e.g., ZooKeeper, Raft).

11. **Q11. What is quorum-based replication?**
    - Ensures a majority of nodes agree on read and write operations: `W + R > N` (where `N` = total replicas, `W` = write acknowledgments, `R` = nodes read from).
    - **Example:** `N = 3`, `W = 2`, `R = 2` (`2 + 2 > 3`), ensuring consistency even with some node failures.

12. **Q12. What is distributed locking?**
    - Ensures only one node/process can access a shared resource at a time in a distributed system to prevent race conditions.
    - **Common Approaches:** Redis (`SET NX` with expiry), ZooKeeper (ephemeral nodes), `etcd`, database-based locking.

13. **Q13. What is clock skew, and why does it matter?**
    - Difference in time between clocks of different machines due to hardware differences, network delays, or lack of sync.
    - Matters because it affects event ordering, log timestamps, TTL/expiry, and distributed locks.
    - **Mitigation:** Use NTP (Network Time Protocol) for clock synchronization.

14. **Q14. What is idempotency in distributed systems?**
    - Performing the same operation multiple times has the same effect as performing it once (important when requests are retried after network failures, e.g., `PUT /resource/1`, payment APIs).
    - **Techniques:** Unique request/idempotency IDs, conditional writes, upsert operations.

15. **Q15. How do distributed systems handle partial failures?**
    - Use replication across multiple nodes, retry mechanisms with exponential backoff, timeouts and circuit breakers (prevent cascading failures), consensus algorithms (Raft, Paxos), graceful degradation, monitoring and alerting, and design for resilience (stateless services, idempotent APIs).

---

### Microservices Architecture

1. **Q1. What is microservices architecture?**
   - An architectural style where a large application is broken into small, independent services, each responsible for a specific business capability, developed, deployed, and scaled independently, communicating over a network (HTTP/gRPC) (e.g., Amazon, Netflix, Uber, Flipkart).

2. **Q2. What is the difference between Monolithic and Microservices architecture?**

   | Aspect | Monolithic | Microservices |
   | --- | --- | --- |
   | **Structure** | Single codebase | Multiple independent services |
   | **Deployment** | Single deployable unit | Each service deployed independently |
   | **Scalability** | Harder (scale entire app) | Scale individual services |
   | **Tech stack** | Usually single stack | Different stacks allowed |
   | **Fault isolation** | One failure can bring down app | Isolated failures per service |
   | **Development** | Slower as codebase grows | Faster (small independent teams) |
   | **Communication** | In-memory calls | Network (HTTP / gRPC / Queues) |
   | **Use case** | Small to medium apps | Large, complex, high-scale apps |

3. **Q3. What are the advantages and disadvantages of microservices?**
   - **Advantages:** Independent development & deployment, better scalability, technology flexibility, fault isolation, faster time to market, supports large teams, easier to maintain small codebases.
   - **Disadvantages:** Increased complexity, network latency, complex deployment & monitoring, distributed transactions are hard, more infrastructure cost, requires DevOps and automation, debugging and tracing are difficult.

4. **Q4. How do you identify service boundaries?**
   - Use business capabilities and domain boundaries (apply DDD principles).
   - Look for bounded contexts, not technical layers.
   - Consider data ownership and loose coupling; avoid creating too many tiny services (nanoservices).
   - **Example (E-commerce):** User Service, Product Service, Order Service, Payment Service.

5. **Q5. What is Domain-Driven Design (DDD)?**
   - A software design approach focusing on the business domain and domain logic using ubiquitous language, bounded contexts, and domain models to align technical design with business requirements and identify clear service boundaries.

6. **Q6. What is a bounded context in DDD?**
   - A clearly defined boundary within which a specific domain model, data, rules, and ubiquitous language apply.
   - Different bounded contexts may model the same concept differently (e.g., "Order" in Order Service vs "Order" in Inventory Service).

7. **Q7. What is service discovery?**
   - Automatically finding the network location (IP/port) of a service instance in a dynamic environment: services register with a service registry and look up other services at runtime (client-side or server-side discovery).
   - **Examples:** Netflix Eureka, Consul, `etcd`, Kubernetes Service Discovery (DNS).

8. **Q8. What is an API gateway in microservices?**
   - A single entry point for all client requests to multiple microservices, hiding internal structure and handling routing, authentication, rate limiting, logging, monitoring, and request/response transformation.
   - **Examples:** Nginx, Kong, AWS API Gateway, Apigee.

9. **Q9. How do microservices communicate with one another?**
   - **Synchronous communication:** HTTP/REST, gRPC — used for immediate responses; simple to implement.
   - **Asynchronous communication:** Message queues (Kafka, RabbitMQ, SQS) — used for event-driven systems; decouples services and improves resilience.

10. **Q10. What is the database-per-service pattern?**
    - Each microservice owns its own database (services do not share the same database), providing data isolation, loose coupling, and freedom to choose the best database per service.
    - Requires APIs/events to share data instead of direct DB access.

11. **Q11. What is the difference between Orchestration and Choreography?**

    | Aspect | Orchestration | Choreography |
    | --- | --- | --- |
    | **Control** | Central coordinator | Decentralized, event-driven |
    | **Communication** | Coordinator sends commands | Services react to events |
    | **Coupling** | Higher (depends on coordinator) | Lower (self-contained) |
    | **Visibility** | Easier to track | Harder to track |
    | **Failure handling** | Centralized | Distributed |
    | **Examples** | Temporal, AWS Step Functions | Kafka, RabbitMQ (event-driven) |

12. **Q12. What is the Circuit Breaker pattern?**
    - Prevents a service from repeatedly calling a failing service: when failures exceed a threshold, the circuit opens to block requests for a cooldown period, then enters half-open state to test recovery.
    - **Examples:** Netflix Hystrix, Resilience4j.

13. **Q13. What is the Bulkhead pattern?**
    - Isolates resources (separate thread pools, connection pools, or limits) for different services so a failure in one service does not affect others (preventing cascading failures, like compartments in a ship).

14. **Q14. How do you handle distributed transactions in microservices?**
    - Use the **Saga pattern** (choreography or orchestration) with compensating actions to ensure eventual consistency (e.g., if Payment fails after Order creation, cancel the order using a compensating transaction).

15. **Q15. When should you avoid microservices?**
    - When the application is small or simple, the team is small, services don't need independent scaling, operational complexity/cost outweighs benefits, or strong ACID transactions across entities are critical (early-stage startups/MVPs often do better with a monolith).

---

### Messaging Queues and Event-Driven Architecture

1. **Q1. What is a message queue?**
   - An asynchronous communication mechanism that stores messages in a queue until processed by a consumer, decoupling producer and consumer and increasing scalability and reliability (e.g., Kafka, RabbitMQ, SQS, Azure Service Bus).

2. **Q2. What is the difference between a Message Queue and a Pub/Sub System?**

   | Feature | Message Queue | Pub/Sub |
   | --- | --- | --- |
   | **Delivery model** | Point-to-point (1 consumer per message) | Broadcast to multiple subscribers |
   | **Message retention** | Until consumed | Depends on system |
   | **Consumers** | Single consumer (typically) | Multiple subscribers |
   | **Use case** | Task processing, work queues | Event streaming, notifications |
   | **Examples** | RabbitMQ, SQS | Kafka, Google Pub/Sub |

3. **Q3. What is Event-Driven Architecture (EDA)?**
   - A design pattern where services communicate via events (e.g., `OrderCreated`) published to an event bus (Kafka, Pub/Sub) rather than direct synchronous calls, allowing Email, Inventory, and Analytics services to react independently.
   - Decouples services and enables scalability and real-time processing.

4. **Q4. What is Apache Kafka?**
   - A distributed event streaming platform (originally developed at LinkedIn) for high-throughput, low-latency, fault-tolerant real-time data pipelines, log aggregation, stream processing, and event-driven systems.
   - **Key features:** High throughput, horizontal scalability, partitioning, replication, fault tolerance.

5. **Q5. How do Topics, Partitions, and Offsets work in Kafka?**
   - **Topic:** Logical channel/category for messages (e.g., `orders`).
   - **Partition:** A topic is divided into partitions for scalability and parallelism; each partition is an ordered, immutable log.
   - **Offset:** A unique, sequential ID for each message within a partition.

6. **Q6. What is a Consumer Group in Kafka?**
   - A set of consumers working together to consume a topic: each partition is consumed by only one consumer in the group at a time, enabling horizontal scaling and failover.
   - Multiple consumer groups can read the same topic independently with separate offsets.

7. **Q7. What is the difference between Kafka and RabbitMQ?**

   | Feature | Kafka | RabbitMQ |
   | --- | --- | --- |
   | **Type** | Distributed event streaming platform | Traditional message queue (broker) |
   | **Architecture** | Log-based, partitioned | Queue-based (AMQP) |
   | **Throughput** | Very high | Moderate |
   | **Ordering** | Per partition | Per queue |
   | **Use case** | Event streaming, real-time data pipelines | Task queues, work distribution |
   | **Examples** | LinkedIn, Uber | Traditional apps, microservices |

8. **Q8. What is at-most-once message delivery?**
   - Message is delivered at most once without retries; may result in message loss on failure.
   - **Use case:** Non-critical data (e.g., analytics, logging).

9. **Q9. What is at-least-once message delivery?**
   - Message is guaranteed to be delivered at least once; duplicates are possible, so consumers must be idempotent.
   - **Use case:** Most real-world applications.

10. **Q10. What is exactly-once processing and what are its limitations?**
    - Ensures a message is processed exactly once (no loss, no duplicates), achieved using idempotent producers, transactions, or deduplication.
    - **Limitations:** Higher latency, increased complexity, and not always possible across external systems/side effects.

11. **Q11. What is a Dead-Letter Queue (DLQ)?**
    - A separate queue where failed or unprocessable messages are sent (due to invalid data, processing errors, or max retries exceeded) to aid debugging and reprocessing.

12. **Q12. How does message ordering work in distributed queues?**
    - Ensures messages are processed in a specific sequence.
    - In Kafka, ordering is guaranteed **within a partition** (not across partitions); for global ordering, use a single partition (which reduces scalability).

13. **Q13. What is backpressure in message processing?**
    - Occurs when consumers cannot process messages as fast as producers generate them, causing growing queue sizes and higher latency.
    - **Handled using:** Flow control, rate limiting, scaling consumers, pausing consumption, or buffering mechanisms.

14. **Q14. What is the Transactional Outbox Pattern?**
    - Ensures reliable event publishing with database transactions by storing events in an `outbox` table inside the **same DB transaction**, while a separate process reads the outbox and publishes events to the message queue.

15. **Q15. How would you design a reliable event-driven notification system?**
    - **Components:** Event producer (`OrderPlaced`), message queue (Kafka/RabbitMQ), notification service, worker/consumers (Email/SMS/Push), DLQ, monitoring.
    - **Key considerations:** Scalability, fault tolerance, retries with backoff, idempotency, DLQ, at-least-once/exactly-once semantics, monitoring & alerting.

---

### API Design and Security

1. **Q1. What makes a good API design?**
   - Simple and intuitive -> easy to understand and use.
   - Follows consistent naming conventions and standards (e.g., `GET /api/v1/users/{userId}`).
   - Uses proper HTTP methods and status codes.
   - Well-defined request/response structure (e.g., JSON) and proper error handling with meaningful messages.
   - Versioning strategy to avoid breaking changes.
   - Security (authentication, authorization, rate limiting).
   - Well documented (e.g., OpenAPI/Swagger).
   - Scalable, reliable, and backward compatible.

2. **Q2. What is API versioning?**
   - Maintaining multiple versions of an API so changes do not break existing clients.

   | Approach | Example | Pros | Cons |
   | --- | --- | --- | --- |
   | **URL versioning** | `/api/v1/users` | Simple, widely used | Changes URL |
   | **Header versioning** | `Version: v1` | Clean URLs | Less common |
   | **Query parameter** | `/api?version=1` | Easy to implement | Not RESTful |
   | **Content negotiation** | `Accept: application/vnd.api.v1+json` | Flexible | More complex |

3. **Q3. What is idempotency in API design?**
   - An API operation is idempotent if multiple identical requests have the same effect as a single request (`GET`, `PUT`, `DELETE` are idempotent; `POST` is not).
   - **Use case:** Handling retries safely (e.g., due to network failures).

4. **Q4. What is the difference between PUT and PATCH?**

   | Aspect | PUT | PATCH |
   | --- | --- | --- |
   | **Meaning** | Replace entire resource | Partially update resource |
   | **Request body** | Complete resource | Only fields to update |
   | **Idempotent** | Yes | Not necessarily |
   | **Use case** | Full update (`PUT /users/1`) | Partial update (`PATCH /users/1`) |
   | **Example** | `{"name": "John", "age": 20}` | `{"age": 21}` |

5. **Q5. How do pagination, filtering, and sorting work in APIs?**
   - Used to efficiently fetch large datasets:
     - **Pagination:** Splits data into pages (`page`, `size`/`limit`).
     - **Filtering:** Returns only data matching conditions (`category=...`).
     - **Sorting:** Orders results by a field (`sort=price&order=asc`).
   - **Example:** `GET /api/v1/products?category=books&page=1&size=20&sort=price_asc`

6. **Q6. What is API rate limiting?**
   - Restricts the number of API requests a client can make in a given time window (e.g., 100 requests per minute per user) to prevent abuse, ensure fair usage, and maintain stability.
   - **Common algorithms:** Fixed Window, Sliding Window, Token Bucket.

7. **Q7. What is authentication?**
   - The process of verifying the identity of a user or client (e.g., API Key, Basic Auth, OAuth 2.0, JWT, SSO).
   - **Flow:** Client sends credentials -> Auth Server validates -> returns access token (e.g., JWT).

8. **Q8. What is authorization?**
   - Determines what an authenticated user is allowed to do (permissions) after authentication, based on roles, permissions, or attributes (e.g., a user can read data but not `DELETE /users/1`).

9. **Q9. What is the difference between OAuth 2.0 and OpenID Connect (OIDC)?**

   | Aspect | OAuth 2.0 | OpenID Connect (OIDC) |
   | --- | --- | --- |
   | **Purpose** | Authorization framework | Authentication layer on top of OAuth 2.0 |
   | **Provides** | Access token for resource access | User identity (ID token) + Access token |
   | **Main use case** | Access to APIs (e.g., Google Drive) | Single Sign-On (SSO) and user authentication |
   | **Example** | Allow app to read files | Login with Google |

10. **Q10. What is a JSON Web Token (JWT)?**
    - A compact, self-contained token (`header.payload.signature`) used to securely transmit information between parties.
    - **Header:** Algorithm and token type.
    - **Payload:** Claims (e.g., user ID, role, expiry).
    - **Signature:** Verifies token integrity.

11. **Q11. What are access tokens and refresh tokens?**
    - **Access token:** Short-lived token used to access protected resources.
    - **Refresh token:** Long-lived token used to obtain a new access token when it expires.
    - **Flow:** Client logs in -> Auth Server issues short-lived Access Token + long-lived Refresh Token.

12. **Q12. What is Role-Based Access Control (RBAC)?**
    - Access control model where permissions are assigned to roles and users are assigned to roles (e.g., Admin: read/write/delete; User: read only).

13. **Q13. What is Attribute-Based Access Control (ABAC)?**
    - Access control based on attributes of user, resource, and environment using flexible policies and conditions (e.g., allow access if `user.department == "sales"` and `resource.type == "report"`).

14. **Q14. How do you protect an API against abuse and attacks?**
    - Use authentication and authorization.
    - Apply rate limiting and throttling.
    - Perform input validation and sanitization (prevent injection attacks).
    - Use HTTPS (TLS) and encrypt sensitive data.
    - Use WAF, API Gateway, monitoring, and anomaly detection.
    - Prevent common attacks: DDoS, SQL injection, XSS, CSRF, etc.

15. **Q15. How would you design secure authentication for a multi-device application?**
    - Use OAuth 2.0 + OpenID Connect for user authentication.
    - Give each device its own refresh token (token binding).
    - Use short-lived access tokens and long-lived refresh tokens.
    - Support per-device token revocation (logout from a specific device).
    - Store tokens securely (Keychain on iOS, Keystore/EncryptedSharedPreferences on Android, HttpOnly cookies on web).
    - Implement Multi-Factor Authentication (MFA) for sensitive actions.

---

### Reliability, Fault Tolerance and Resilience

1. **Q1. What is fault tolerance?**
   - The ability of a system to continue operating correctly even when some components fail (achieved via redundancy, replication, failover, and proper error handling).
   - Does not mean zero failures, but the ability to handle and recover from them.

2. **Q2. What is the difference between reliability and availability?**

   | Aspect | Reliability | Availability |
   | --- | --- | --- |
   | **Meaning** | Probability system works correctly without failures | Probability system is accessible and usable at a given time |
   | **Focus** | Correctness and consistency over time | Uptime and accessibility |
   | **Measured by** | MTBF (Mean Time Between Failures) | Uptime percentage (e.g., `99.9%`) |
   | **Example** | System handles failures and produces correct results | System is reachable by users when needed |

3. **Q3. What is redundancy in system design?**
   - Having multiple copies of components so that if one fails, others can take over (hardware, server, data replication, network, multi-AZ/region).
   - Used in load balancers, databases, DNS, storage, etc., to improve availability and fault tolerance.

4. **Q4. What is graceful degradation?**
   - System continues working with reduced functionality when some components fail (disabling non-critical features instead of failing completely, e.g., showing basic content if recommendation service is down).

5. **Q5. What is a circuit breaker pattern?**
   - Prevents a system from repeatedly calling a failing service: when failures exceed a threshold, the circuit opens (`Closed` -> `Open`) and blocks requests for a cooldown period, then enters `Half-Open` to test if the service has recovered.

6. **Q6. What are retries and exponential backoff?**
   - **Retry:** Re-sending a failed request (for transient failures).
   - **Exponential backoff:** Increasing wait time exponentially between retries (`wait_time = base * 2^attempt`, e.g., `1s, 2s, 4s, 8s` with random jitter) to reduce load on the failing service.

7. **Q7. Why can uncontrolled retries make an outage worse?**
   - If many clients retry aggressively, they cause a **retry storm**, overloading an already failing service, consuming more resources, increasing latency, and cascading the failure to dependent services.
   - **Solution:** Exponential backoff, jitter, rate limiting, and circuit breakers.

8. **Q8. What is a timeout, and how should it be configured?**
   - Maximum time to wait for a response from a service before failing/retrying.
   - Configure connection, read, and write timeouts separately based on expected latency, SLA, and UX—typically slightly higher than the `p99` latency of the service.

9. **Q9. What is bulkheading in a distributed system?**
   - Isolating resources (separate thread pools, connection pools, queues, or instances per service—e.g., separating payment service pool from user service pool) so a failure in one component does not cascade to others.

10. **Q10. What is failover, and how does it work?**
    - Automatically switching to a backup resource when the primary resource fails (active-passive/standby or active-active), e.g., database failover to a replica or shifting traffic to another region.

11. **Q11. What is disaster recovery?**
    - Ability to recover the entire system after a major failure or disaster (region outage, data loss) using backups, replication, multi-region deployment, and a recovery plan focused on business continuity.

12. **Q12. What are RTO and RPO?**
    - **RTO (Recovery Time Objective):** Maximum acceptable time to restore the system after a failure.
    - **RPO (Recovery Point Objective):** Maximum acceptable amount of data loss (time since last successful backup).

13. **Q13. What is chaos engineering?**
    - Intentionally injecting failures into a system to uncover weaknesses and improve reliability/resilience (tools: Chaos Monkey, Gremlin, AWS Fault Injection Simulator).

14. **Q14. How do you design a system to survive failure of an entire Availability Zone (AZ)?**
    - Deploy services across multiple Availability Zones (AZs).
    - Use stateless services and replicated data stores (multi-AZ or multi-region).
    - Use a global/multi-AZ load balancer to route traffic only to healthy AZs.
    - Ensure automatic failover, health checks, and no single-AZ dependency.

15. **Q15. How do you eliminate single points of failure (SPOF) in a critical service?**
    - Identify all critical components (servers, databases, load balancers, network, DNS).
    - Add redundancy for each component (multi-AZ/region, replication).
    - Use auto-scaling, health checks, and automatic failover mechanisms.
    - Regularly test with failover drills and chaos engineering.

---

### Storage Systems and File Processing

1. **Q1. What is the difference between block, file, and object storage?**

   | Aspect | Block Storage | File Storage | Object Storage |
   | --- | --- | --- | --- |
   | **Data unit** | Blocks (fixed size) | Files (hierarchical) | Objects (data + metadata) |
   | **Access method** | Block level (e.g., via volume) | File system protocols | HTTP/REST API |
   | **Use case** | Databases, VMs, high performance | Shared files (team collaboration) | Large unstructured data (images, videos, backups) |
   | **Examples** | Amazon EBS, Azure Disk | NFS, SMB, Amazon EFS | Amazon S3, Google Cloud Storage, Azure Blob Storage |

2. **Q2. What is object storage, and when should it be used?**
   - Stores data as objects along with metadata in a flat namespace (no hierarchy), accessed via HTTP/REST APIs.
   - Highly scalable, durable, and cost-effective; used for unstructured data like images, videos, backups, logs, ML datasets, and static files.

3. **Q3. What is Amazon S3?**
   - Amazon Simple Storage Service (S3) is a managed object storage service by AWS offering 11 nines (`99.999999999%`) durability, scalability, and availability.
   - **Features:** Buckets, objects, versioning, lifecycle policies, access control (IAM), encryption, presigned URLs, multipart upload.
   - **Use cases:** Static website hosting, backups, media storage, data lake.

4. **Q4. What is a distributed file system?**
   - Stores files across multiple machines while providing a single unified namespace, handling replication, fault tolerance, consistency, and scalability (e.g., HDFS, GFS, Amazon EFS, Ceph, GlusterFS).

5. **Q5. What is data replication in storage systems?**
   - Storing multiple copies of data on different nodes or regions (synchronous or asynchronous) for high availability, fault tolerance, and low latency across object storage, file systems, and databases.

6. **Q6. What is erasure coding?**
   - Splits data into multiple data and parity fragments stored across different nodes (e.g., 4 data blocks + 2 parity blocks can recover if any 2 nodes fail), providing durability comparable to replication at lower storage cost.

7. **Q7. What is a presigned URL?**
   - A time-limited URL granting temporary access to a file in object storage (e.g., S3) without sharing credentials, specifying expiry time and allowed operations (`GET`/`PUT`). Used for secure upload/download.

8. **Q8. How would you design a file upload service for large files?**
   - Use **multipart upload** to upload large files in chunks.
   - Client requests an `uploadId` and presigned URLs for each part from the Upload Service.
   - Client uploads parts in parallel directly to Object Storage (e.g., S3).
   - Track uploaded parts progress in DB; once all parts upload, complete upload to combine parts.
   - Handle failures with retries and checksum validation.

9. **Q9. What is multipart upload?**
   - Splits a large file into smaller numbered parts uploaded independently and then combined into the final file, enabling faster, reliable, and resumable uploads.

10. **Q10. How would you design a secure file download service?**
    - Authenticate and authorize user (e.g., via user token) and check permissions before generating a short-lived presigned URL over HTTPS.
    - Client downloads directly from S3 using the presigned URL; for extra-sensitive files, stream through the backend if needed.

11. **Q11. How do you store and serve images efficiently?**
    - Store original and resized versions (thumbnail, medium, large) in object storage (S3).
    - Use a CDN (e.g., CloudFront) for low-latency delivery.
    - Use efficient formats (`WebP`, `JPEG`) and proper caching headers.

12. **Q12. How do you design a video storage and streaming platform?**
    - Store videos in object storage; use multipart upload for large videos.
    - Transcode videos into multiple resolutions (`240p`, `480p`, `720p`, `1080p`).
    - Store metadata (title, codec, duration) in DB.
    - Use CDN and `HLS`/`DASH` for adaptive bitrate streaming based on client bandwidth.

13. **Q13. What is metadata storage in a file-processing system?**
    - Stores file info (name, size, type, owner, creation time, permissions, tags, storage location) in a database (SQL/NoSQL) instead of object storage, enabling fast search, indexing, access control, and file management.

14. **Q14. How do you handle duplicate file uploads?**
    - Compute a cryptographic hash (e.g., `MD5`/`SHA-256`) of the file, check if the hash exists in metadata DB, and reuse/reference the existing file instead of re-uploading. Can also use content-defined chunking for large files.

15. **Q15. How would you design a storage system for billions of files?**
    - Use distributed object storage with horizontal scaling.
    - Use consistent hashing or partitioning for metadata storage in a scalable DB (e.g., DynamoDB, Cassandra).
    - Use CDN and caching for hot files.
    - Use erasure coding or replication for durability.
    - Support lifecycle policies (move old files to cheaper storage), monitoring, and automatic healing.

---

### Search Indexing and Data Processing

1. **Q1. How does a search engine work at a high level?**
   - **Crawling:** Fetches web pages using bots.
   - **Indexing:** Parses content and builds an inverted index.
   - **Query processing:** Analyzes query (tokenization, spelling correction, ranking).
   - **Ranking:** Ranks results using algorithms (TF-IDF, BM25, PageRank, ML models).
   - **Serving:** Returns top-K results with low latency.

2. **Q2. What is an inverted index?**
   - A data structure mapping terms (words) to a postings list of document IDs containing that term (often along with term frequency, position in document, and metadata) for fast full-text search.

3. **Q3. What is Elasticsearch?**
   - A distributed, open-source search and analytics engine built on Apache Lucene providing full-text search, real-time indexing, aggregations, REST API, horizontal scalability, rich query DSL, and schema-less JSON documents (used for log search, product search, app search).

4. **Q4. What is the difference between database search and full-text search?**

   | Aspect | Database Search | Full-Text Search |
   | --- | --- | --- |
   | **Data type** | Structured data | Unstructured text |
   | **Matching** | Exact match | Relevance-based (partial, fuzzy) |
   | **Index** | B-tree, hash index | Inverted index |
   | **Query** | SQL (`WHERE`, `LIKE`) | Full-text query (`BM25`, `TF-IDF`) |
   | **Use case** | User records, transactions | Documents, articles, product search |
   | **Example** | MySQL, PostgreSQL | Elasticsearch, Solr |

5. **Q5. What is autocomplete, and how would you implement it?**
   - Suggests possible completions in real time as a user types.
   - **Approaches:** 1) In-memory Trie for prefix search; 2) Search engine (Elasticsearch) with prefix queries; 3) Rank suggestions using popularity/frequency.

6. **Q6. What is prefix search?**
   - Finds all terms starting with a given prefix (e.g., `"app"` -> `["apple", "application", "appointment"]`), commonly implemented with a Trie or inverted index for autocomplete and search suggestions.

7. **Q7. What is fuzzy search?**
   - Finds results even when a query has typos or approximate matches (e.g., `"systm"` -> `"system"`, `"systems"`), using Levenshtein Edit Distance, n-grams, or phonetic matching.

8. **Q8. What is a recommendation engine?**
   - Suggests relevant items (products, videos, content) based on user behavior, history, preferences, and item features/metadata.
   - **Types:** Collaborative filtering, content-based filtering, hybrid.

9. **Q9. What is collaborative filtering?**
   - Recommends items based on the behavior of similar users using a user-item ratings matrix (user-based and item-based, e.g., "users who watched X also watched Y").

10. **Q10. What is content-based filtering?**
    - Recommends items similar to what the user has liked before using item features/metadata (e.g., genre, category, keywords—if a user watches sci-fi movies, recommend other sci-fi movies).

11. **Q11. What is a data pipeline?**
    - A set of processes to collect, ingest (APIs, Kafka, Kinesis), process/transform (batch/stream), store, and serve data from source to destination for analytics, ML, reporting, and real-time dashboards.

12. **Q12. What is the difference between batch and stream processing?**

    | Aspect | Batch Processing | Stream Processing |
    | --- | --- | --- |
    | **Data type** | Large, static datasets | Real-time, continuous data |
    | **Processing time** | Scheduled (hourly, daily) | Real-time (low latency) |
    | **Use case** | ETL, analytics, ML training | Real-time analytics, monitoring, fraud detection |
    | **Tools** | Hadoop, Spark (batch) | Apache Flink, Spark Streaming, Kafka Streams |
    | **Latency** | Higher (minutes to hours) | Lower (milliseconds to seconds) |

13. **Q13. What is Apache Spark?**
    - A distributed data processing engine for large-scale analytics supporting batch, stream, ML, and graph processing with in-memory computation and APIs in Scala, Python, and Java (used for ETL, analytics, ML pipelines).

14. **Q14. What is Apache Flink?**
    - A distributed stream processing engine designed for stateful, real-time data processing supporting exactly-once processing, event-time processing, windowing, low latency, and fault tolerance.

15. **Q15. How would you design a real-time analytics pipeline?**
    - **Flow:** `Clients (events/logs)` -> `Message Queue (Kafka)` -> `Stream Processing (Flink)` -> `Analytical Store (Cassandra / ClickHouse)` -> `Real-time Dashboards (Grafana / custom UI)`.

---

### Concurrency and Performance Optimization

1. **Q1. What is concurrency in system design?**
   - Multiple tasks making progress within overlapping time periods (not necessarily simultaneously) using multi-threading, async I/O, and event-driven systems to handle concurrent requests and background tasks efficiently.

2. **Q2. What is the difference between concurrency and parallelism?**

   | Aspect | Concurrency | Parallelism |
   | --- | --- | --- |
   | **Meaning** | Multiple tasks make progress over time | Multiple tasks run at the exact same time |
   | **Execution** | May run on a single core (time-slicing) | Runs on multiple cores/CPUs |
   | **Goal** | Better responsiveness and resource utilization | Higher throughput and faster execution |
   | **Example** | Async programming, multi-threading | Multi-threading on multi-core, distributed systems |

3. **Q3. What is a race condition?**
   - Occurs when multiple threads/processes access and modify shared data concurrently without proper synchronization, leading to inconsistent results (e.g., two threads reading `counter = 5` and both incrementing to `6` instead of `7`).

4. **Q4. What is a mutex?**
   - A mutual exclusion synchronization primitive allowing only **one thread** to enter a critical section and access a shared resource at a time; others block until the lock is released.

5. **Q5. What is a semaphore?**
   - Controls access to a resource by maintaining a count of available permits (`counting semaphore` allows N threads; `binary semaphore` is 0 or 1). Unlike a mutex, it can allow multiple threads concurrently.

6. **Q6. What is thread safety?**
   - Code is thread-safe if it can be executed concurrently by multiple threads without causing inconsistent results, achieved using locks, immutable data, or atomic operations.

7. **Q7. What is a deadlock?**
   - Occurs when two or more threads wait for each other to release resources (`Thread A` holds `Lock1`, waits for `Lock2`; `Thread B` holds `Lock2`, waits for `Lock1`).
   - **Coffman Conditions:** Mutual exclusion, Hold and wait, No preemption, Circular wait.

8. **Q8. What is the difference between synchronous and asynchronous processing?**

   | Aspect | Synchronous | Asynchronous |
   | --- | --- | --- |
   | **Execution** | Request waits for response | Request does not wait |
   | **Response time** | Higher (blocking) | Lower (non-blocking) |
   | **Use case** | Simple operations, immediate results | Long-running tasks, improve scalability |
   | **Example** | REST API request | Message queue, async job, event-driven systems |

9. **Q9. What is an asynchronous job queue?**
   - Stores tasks (jobs) in a queue (Kafka, RabbitMQ, AWS SQS, Celery, Sidekiq) to be processed asynchronously by background workers (e.g., sending emails, generating reports, video processing), decoupling request handling from heavy execution.

10. **Q10. What is connection pooling, and how does it improve performance?**
    - Maintains a pool of pre-opened connections to a database or external service for reuse instead of opening/closing one per request, eliminating handshake/auth overhead, reducing latency, and handling higher concurrency.

11. **Q11. What is batching, and when is it useful?**
    - Grouping multiple small operations/requests together and processing them as a single request (e.g., inserting 100 records in one DB query instead of 100 individual queries) to reduce per-request overhead and improve throughput.

12. **Q12. What is the N+1 query problem?**
    - Running 1 query to fetch a list of N items (e.g., 100 users) and then N additional queries to fetch related data for each item (101 total queries).
    - **Solution:** Use `JOIN`, eager loading, batch queries (`IN`), or caching.

13. **Q13. How do you identify performance bottlenecks in a backend service?**
    - Use monitoring and profiling tools (metrics, logs, distributed tracing).
    - Check CPU, memory, disk I/O, network, and DB query latency.
    - Analyze slow queries and API response times (`p95`/`p99`).
    - Use load testing to reproduce issues and flame graphs to profile slow functions.
    - Check external dependencies (DB, third-party APIs).

14. **Q14. How do you optimize a system with high CPU utilization?**
    - Profile to find CPU-intensive code; optimize algorithms and data structures.
    - Use caching to avoid repeated computations.
    - Reduce unnecessary serialization/deserialization.
    - Use asynchronous or batch processing.
    - Scale horizontally (more instances) or use multi-threading/parallelism.

15. **Q15. How do you improve response times without compromising reliability?**
    - Use caching (in-memory, CDN) to reduce latency.
    - Optimize database queries and use proper indexing.
    - Use async processing and background jobs for non-critical tasks.
    - Use connection pooling and batching.
    - Use load balancing and horizontal scaling.
    - Configure proper timeouts, retries with backoff, and circuit breakers; monitor SLAs and maintain redundancy.

---

### Observability, Monitoring and Deployment

1. **Q1. What is observability in system design?**
   - The ability to understand the internal state of a system from its external outputs (**logs, metrics, and traces**), enabling root cause analysis and debugging beyond basic monitoring.

2. **Q2. What is the difference between monitoring and observability?**

   | Aspect | Monitoring | Observability |
   | --- | --- | --- |
   | **Definition** | Tracks known metrics and alerts on thresholds | Helps understand unknown issues and root causes |
   | **Scope** | Predefined metrics (CPU, memory, latency) | Logs, metrics, traces with deeper analysis |
   | **Approach** | Reactive (detects issues) | Proactive + investigative |
   | **Goal** | Know if system is healthy | Understand why an issue happened |
   | **Example** | `CPU > 80%` alert | Trace a slow request across services |

3. **Q3. What are logs, metrics, and traces?**
   - **Logs:** Detailed, timestamped unstructured/structured text records of events (what happened, e.g., Elasticsearch).
   - **Metrics:** Numerical time-series measurements over time for monitoring and alerting (how the system is performing, e.g., Prometheus).
   - **Traces:** End-to-end request flow tracking calls and latencies across services (e.g., Jaeger).

4. **Q4. What is distributed tracing?**
   - Tracks a request across multiple microservices (e.g., `Trace ID: abc123` showing Client -> Service A `20ms` -> Service B `50ms` -> Service C `30ms` -> DB `40ms`, Total `140ms`) to identify slow services and bottlenecks.
   - **Tools:** Jaeger, Zipkin, AWS X-Ray, OpenTelemetry.

5. **Q5. What is correlation ID propagation?**
   - Adding a unique ID (e.g., `X-Request-ID: 123` or `Trace-ID`) to each request and propagating it across all downstream service calls so logs, metrics, and traces for the same request can be correlated.

6. **Q6. What is the RED method for monitoring services?**
   - Used for request-based services (e.g., HTTP APIs):
     - **Rate:** Requests per second / throughput.
     - **Errors:** Rate of failed requests (`4xx`/`5xx` count).
     - **Duration:** Request latency distribution (`p95`, `p99` response time).

7. **Q7. What is the USE method for resource monitoring?**
   - Used for system resources (CPU, memory, disk, network):
     - **Utilization:** How much of the resource is used (`% CPU`, memory, disk).
     - **Saturation:** Demand queued on the resource (CPU run queue length).
     - **Errors:** Resource errors (disk I/O errors, packet drops).

8. **Q8. What is Prometheus?**
   - An open-source monitoring and alerting tool that collects and stores time-series metrics using a pull-based scraping model (`/metrics`), supports `PromQL` queries, and pairs with Grafana for visualization.

9. **Q9. What is Grafana?**
   - An open-source visualization and alerting tool used to build dashboards for metrics, logs, and traces across multiple data sources (Prometheus, Elasticsearch, Jaeger, etc.).

10. **Q10. What is the difference between blue-green and canary deployment?**

    | Aspect | Blue-Green Deployment | Canary Deployment |
    | --- | --- | --- |
    | **Traffic switch** | Switches 100% traffic to new version at once | Gradually shifts small % of traffic (e.g., `10%` -> `100%`) |
    | **Risk** | Lower risk, easy rollback | Lower risk, validates with real users |
    | **Resource usage** | Requires duplicate environment (blue & green) | Only small % on new version |
    | **Rollback** | Quick (switch back to old environment) | Stop rollout and redirect traffic |
    | **Use case** | Fast and simple rollback needed | Gradual validation with real traffic |

11. **Q11. What is a rolling deployment?**
    - Gradually replaces old instances (`v1`) with new ones (`v2`) with zero downtime, maintaining availability (commonly used in Kubernetes).

12. **Q12. What is containerization?**
    - Packaging an application and its dependencies into a lightweight, portable container (e.g., Docker) to ensure a consistent environment across dev, test, and production.

13. **Q13. What is Kubernetes, and why is it used?**
    - Kubernetes (K8s) is an open-source container orchestration platform used to deploy, manage, and scale containerized applications—handling scheduling, scaling, self-healing, and load balancing.

14. **Q14. What is autoscaling?**
    - Automatically increasing or decreasing the number of instances based on demand (CPU, memory, traffic) in cloud platforms and Kubernetes (HPA).

15. **Q15. How would you monitor and deploy a critical production service safely?**
    - Add comprehensive monitoring (RED/USE metrics, logs, traces, alerts).
    - Use blue-green or canary deployment with health checks.
    - Set up automated rollback on errors.
    - Monitor key metrics (latency, error rate, resource usage) post-deployment.
    - Use feature flags and gradual traffic rollouts, with an incident response and alerting system in place.

---

### System Design Patterns and Architecture Trade-offs

1. **Q1. What is the Repository pattern?**
   - Abstracts data access logic and provides a clean interface to the underlying data source (DB, API, etc.) so business logic can switch databases (e.g., MySQL to MongoDB) without changing.

2. **Q2. What is the CQRS pattern?**
   - **Command Query Responsibility Segregation** separates write operations (Commands -> Write Model -> Primary DB) and read operations (Queries -> Read Model -> denormalized Read DB) for better scalability, performance, and complex read handling.

3. **Q3. What is Event Sourcing?**
   - Instead of storing only current state, stores an immutable sequence of events in an append-only Event Store describing all state changes; current state is rebuilt by replaying events (useful for audit, history, debugging—e.g., bank transactions, order status).

4. **Q4. What is the Saga pattern?**
   - Manages distributed transactions across multiple services by breaking a transaction into local transactions with compensating actions if any step fails (via choreography or orchestration), e.g., `Order -> Payment -> Inventory -> Shipping`.

5. **Q5. What is the Strangler Fig pattern?**
   - Enables gradual, low-risk migration from a monolith to microservices by building new features as separate services and incrementally routing traffic from the legacy monolith to the new services via a router/API Gateway.

6. **Q6. What is the Sidecar pattern?**
   - A separate helper container/service running alongside the main application container (in the same pod/VM) to handle cross-cutting concerns like logging, monitoring, security, and service discovery (e.g., Envoy service mesh sidecar, log collector).

7. **Q7. What is the Ambassador pattern?**
   - A separate local proxy container handling outgoing network communication from the application to external services (providing TLS, retries, circuit breaking—e.g., Envoy ambassador proxy).

8. **Q8. What is the Adapter pattern in software architecture?**
   - Acts as a bridge between two incompatible interfaces, converting the interface of a class or third-party service into the interface the client expects.

9. **Q9. What is the API Composition pattern?**
   - Combines data from multiple microservices through an aggregation layer (API Gateway or dedicated Backend-for-Frontend / BFF) to return a single response to clients, reducing multiple client round trips.

10. **Q10. What is materialized view maintenance?**
    - A materialized view is a precomputed, stored query result; maintenance keeps it updated when underlying data changes via batch updates, triggers, or real-time stream processing—improving read speed at the cost of storage and update overhead.

11. **Q11. What is the difference between CQRS and Event Sourcing?**

    | Aspect | CQRS | Event Sourcing |
    | --- | --- | --- |
    | **Core idea** | Separate read and write models | Store all changes as events |
    | **Data storage** | Different models (read DB, write DB) | Event store (append-only) |
    | **Focus** | Performance and scalability | Audit, history, and state reconstruction |
    | **Can be used together?** | Yes (CQRS can use Event Sourcing for write model) | Yes (Event Sourcing is often used with CQRS) |
    | **Example** | Read from Elasticsearch, write to MySQL | Store order events instead of only current order state |

12. **Q12. What is the difference between Choreography and Orchestration?**

    | Aspect | Choreography | Orchestration |
    | --- | --- | --- |
    | **Control** | No central controller; services react to events | Central orchestrator manages the flow |
    | **Communication** | Event-driven (pub/sub) | Direct commands from orchestrator |
    | **Coupling** | Loosely coupled | More tightly coupled |
    | **Complexity** | Harder to manage for complex flows | Easier to manage and monitor |
    | **Example** | Order service publishes `OrderCreated` event | Orchestrator calls Payment -> Inventory -> Shipping |

13. **Q13. When should you use synchronous communication instead of asynchronous messaging?**
    - When low latency and an immediate response are required.
    - When the operation is simple and quick (e.g., reading data, user login, fetching user profile, real-time validation).
    - When strong consistency is needed or the caller needs the result before proceeding.

14. **Q14. How do you decide between consistency and latency?**
    - Strong consistency increases latency (requires coordination), whereas eventual consistency offers lower latency and higher availability.
    - Match business requirements (payments require strong consistency; social feeds can be eventual) and use caching, read replicas, and async processing where acceptable.

15. **Q15. How do you evaluate architectural trade-offs in a system design interview?**
    1. Understand requirements (scale, latency, consistency, cost, team skills).
    2. Identify multiple possible approaches.
    3. Compare trade-offs (performance, scalability, consistency, complexity, cost, maintainability).
    4. Explain pros, cons, and reasoning clearly.
    5. Show awareness of real-world constraints (time, team, infrastructure, reliability).

---

### Popular System Design Problems — Part 1

1. **Q1. How would you design a URL shortener like Bitly?**
   - Generate a short unique ID (e.g., Base62 encoding) for a long URL and store `shortURL -> longURL` in DB.
   - Redirect users (`301`/`302`) with low latency and high availability using a Load Balancer, URL Shortener Service, Redis cache, DB, and analytics for popular links.

2. **Q2. How would you design a rate limiter?**
   - Limit requests per user/IP/API key within a time window using algorithms like Token Bucket, Leaky Bucket, Fixed Window, or Sliding Window.
   - Store counters in Redis for distributed enforcement and return `429 Too Many Requests` when exceeded.

3. **Q3. How would you design a notification service?**
   - Support multiple channels (email, SMS, push, in-app), templates, user preferences, high throughput, retries, and delivery tracking.
   - Flow: `Application -> Notification Service -> Message Queue (Kafka/RabbitMQ) -> Worker Services (email/SMS/push) -> 3rd-Party Providers`.

4. **Q4. How would you design a distributed cache?**
   - Use an in-memory key-value store (Redis/Memcached) with replication and sharding for high availability.
   - Use consistent hashing for key distribution, plus TTL, eviction policies (LRU), and cache invalidation strategies.

5. **Q5. How would you design a Pastebin service?**
   - Allow users to paste and share text/code, generate a unique short ID with optional expiry time, support public/private pastes and syntax highlighting, and store content in DB / Object Storage.

6. **Q6. How would you design a file-sharing service like Google Drive?**
   - Support large file uploads (multipart upload), versioning, shareable links, and access control/permissions.
   - Store files in Object Storage (e.g., S3) with metadata in DB, plus CDN and background processing.

7. **Q7. How would you design a photo-sharing platform like Instagram?**
   - Support image upload, storage, feed, likes, and comments.
   - Store images in Object Storage with CDN, handle media processing (resizing, thumbnails), generate feeds (fanout/pull), and use caching and sharding for scalability.

8. **Q8. How would you design a news feed?**
   - Collect posts from followed users/pages using push-based (fanout) or pull-based (or hybrid) models.
   - Rank posts using engagement score, recency, and ML; store feeds in Redis cache for fast retrieval.

9. **Q9. How would you design a chat application?**
   - Support 1-to-1 and group chats with real-time delivery via WebSockets (`Client -> Load Balancer -> Chat Service -> DB [NoSQL with indexing]`), Presence Service (Redis), and Push Notifications for offline messages, read receipts, and typing indicators.

10. **Q10. How would you design a real-time messaging service like WhatsApp?**
    - Global scale, low latency, high availability using persistent WebSocket connections (`Client -> Gateway -> Message Service -> Sharded Message Store`), Presence Service, Push Notifications, delivery guarantees (`ack`/retry), end-to-end encryption, and multi-region sharded architecture.

11. **Q11. How would you design a video streaming platform like YouTube?**
    - Support video upload, async processing, and transcoding into multiple bitrates; store videos in Object Storage, distribute via CDN with adaptive bitrate streaming (`HLS`/`DASH`), and build search and recommendation systems.

12. **Q12. How would you design a music streaming service like Spotify?**
    - Store and stream audio files via CDN (`HLS`) for low latency; manage playlists, likes, and user preferences; build collaborative/content-based recommendation systems; handle a large music catalog and user data.

13. **Q13. How would you design a search autocomplete service?**
    - Provide real-time suggestions as the user types using a Trie / Prefix Tree or search index (Elasticsearch), ranked by query popularity, with caching and precomputed suggestions for high QPS.

14. **Q14. How would you design a web crawler?**
    - Distributed crawlers pulling URLs from a URL Frontier (queue), fetching/indexing pages (`Crawler -> Content Storage & Indexer`), handling politeness (rate limiting), `robots.txt`, and duplicate content detection.

15. **Q15. How would you design a distributed job scheduler?**
    - Schedule and execute background jobs (cron jobs, emails, data processing) reliably with persistent job metadata in DB (`Scheduler Service -> DB [job metadata] -> Job Queue -> Workers -> Monitor & Retry`), supporting retries, failure handling, and high availability.

---

### Popular System Design Problems — Part 2

1. **Q1. How would you design an e-commerce platform like Amazon?**
   - Key services: User, Search, Cart, Order, Payment, Inventory, Delivery using microservices and event-driven architecture.
   - Scale reads (product search) with caching & Elasticsearch; scale writes (orders) with DB sharding (`Client -> API Gateway -> Microservices -> Sharded DB`).

2. **Q2. How would you design an online payment system?**
   - Handle payment initiation, validation, routing to Payment Gateway/banks, security, idempotency, retries, transaction state storage, and reconciliation (`Client -> Payment Service -> DB [transactions] & Message Queue [events] -> Payment Gateway`).

3. **Q3. How would you design a digital wallet?**
   - Maintain user balance and transactions supporting top-up, send, receive, and withdraw using transactional updates and a Fraud/Rules Engine (`User -> Wallet Service -> Fraud/Rules Engine -> DB`).

4. **Q4. How would you design a ticket booking system?**
   - Handle high concurrent requests for limited seats using DB locking / optimistic concurrency, a queue, and a short reservation window (e.g., 5–10 mins via Redis seat lock: `User -> Booking Service -> Seat Lock [Redis] & DB`).

5. **Q5. How would you design a ride-hailing service like Uber?**
   - Real-time driver matching based on live location stored in a geo-hash / spatial index (`Map Service`), surge pricing, ETA, and trip lifecycle tracking (`Rider -> Matching Service -> Trip Service -> DB [trips]`).

6. **Q6. How would you design a food delivery / order fulfillment service (e.g., UberEats / DoorDash)?**
   *(Note: Source slide repeated the Google Drive title from Part 1 over an Order/Delivery/Notification service architecture diagram; preserved here with its distinct architecture.)*
   - Handle order placement, restaurant/delivery partner dispatch, real-time tracking, and notifications using `User -> Order Service -> Delivery Service & Notification Service -> DB`.

7. **Q7. How would you design a hotel reservation system?**
   - Search hotels with filters (location, price, dates), check availability, book rooms, and handle cancellations and inventory updates (`Client -> Search Service / Booking Service -> Inventory DB`).

8. **Q8. How would you design a stock trading platform?**
   - Low-latency order placement and live market data streaming via WebSocket/Kafka and an Order Matching Engine (`Client -> API -> Order Service -> Matching Engine -> DB [orders]`, plus `Market Data Stream -> WebSocket Server -> Client`).

9. **Q9. How would you design a logging and monitoring service?**
   - Collect logs from services via agents (`App -> Log Agent [Fluentd/Beats] -> Log Pipeline [Kafka] -> Storage [Elasticsearch] -> Visualization [Kibana/Grafana] & Alerting`).

10. **Q10. How would you design a metrics collection system?**
    - Collect time-series metrics using pull (Prometheus `/metrics`) or push (StatsD) models, store in a Time-Series DB (TSDB), visualize with Grafana dashboards, and configure alerts.

11. **Q11. How would you design a social network like LinkedIn?**
    - Manage profiles, connections, posts, and jobs using a graph database / adjacency lists for connections (`Connection Service [graph + relational]`), plus `Profile Service`, `Feed Service` with ranking and caching, behind an API Gateway.

12. **Q12. How would you design a recommendation system?**
    - Collect user interactions (clicks, views, likes) via a Data Pipeline (`Kafka + Spark` offline/online) into a Feature Store, and serve predictions via a Recommendation Service using collaborative filtering, content-based, and hybrid models.

13. **Q13. How would you design an online collaborative document editor (e.g., Google Docs)?**
    - Support concurrent editing with Operational Transformation (OT) or CRDTs to merge changes, synced in real time via WebSocket servers and persisted in DB (`User A / User B -> WebSocket Server -> OT/CRDT -> DB`).

14. **Q14. How would you design an online multiplayer gaming service?**
    - Manage game sessions, matchmaking, and state synchronization using low-latency authoritative game servers (`UDP`/`WebSocket`), scaled globally with region-based edge load balancers (`Client -> Region/LB [edge] -> Matchmaking Service -> Authoritative Game Server -> DB [player data]`).

15. **Q15. How would you design a live streaming platform?**
    - Ingest video from streamers (`RTMP`/`WebRTC`), transcode into multiple bitrates (`HLS`/`DASH`), distribute globally via CDN for low latency, and handle live comments (`Chat Service` via WebSockets) and viewer counts (`Analytics`).

---

## System Design Trade-Offs

### 30 Core System Design Trade-Offs

1. Monolith vs Microservices
2. SQL vs NoSQL
3. REST vs GraphQL
4. Synchronous vs Asynchronous Processing
5. Direct API Calls vs Message Queues
6. Stateless vs Stateful Services
7. JWT Tokens vs Server-Side Sessions
8. Polling vs WebSockets / Server-Sent Events
9. Strong vs Eventual Consistency
10. Consistency vs Availability (During a Network Partition)
11. Normalization vs Denormalization
12. Single Primary Database vs Read Replicas
13. One Database vs Sharding
14. Offset vs Cursor Pagination
15. Caching vs Direct Database Reads
16. Cache-Aside vs Write-Through Caching
17. Object Storage vs Database File Storage
18. Optimistic vs Pessimistic Locking
19. Database Transaction vs Saga
20. At-Most-Once vs At-Least-Once Delivery
21. Idempotency vs Naive Retries
22. Retry vs Circuit Breaker
23. FIFO vs Priority Queues
24. Fail Fast vs Graceful Degradation
25. Vertical vs Horizontal Scaling
26. Latency vs Throughput
27. Batch Processing vs Real-Time Processing
28. Rate Limiting vs Concurrency Limiting
29. CDN vs Origin Server Delivery
30. Active-Active vs Active-Passive Multi-Region

---

### Trade-Off Deep Dives

#### Trade-Off #7: JWT Tokens vs Server-Side Sessions

- **The Question:** Where should login session information live?
- **Engineering Lens:** Authentication state is not simply a choice between "old" and "modern" technology. Server-side sessions make revocation and centralized control straightforward, while JWTs reduce repeated session lookups but make lifecycle, expiry, and revocation more nuanced.
  - Treat token contents as readable claims unless encryption is explicitly provided.
  - Short lifetimes and refresh strategies matter when tokens must be revoked quickly.
  - Choose around client types, threat model, operational controls, and authorization needs.
- **Option A — Server-Side Sessions:**
  - The server stores session data and gives the browser a session identifier.
  - **Choose when:** You want straightforward session revocation and server-controlled login state.
- **Option B — JWT Tokens:**
  - A signed token carries claims that a server can verify without looking up a session on every request.
  - **Choose when:** Token-based authentication fits your services, clients, and authorization architecture.
- **Example:** A traditional web application may use secure session cookies; a service API may accept short-lived access tokens.
- **Watch Out:** JWTs are not automatically more secure or more scalable. Revoking them before expiry requires extra infrastructure, and sensitive information should not be placed in readable token claims.
- **At Scale:** Token-based auth still needs a reliable revocation and rotation strategy; server-side sessions centralize control but require shared session storage (e.g., Redis) across multiple app instances. Security, expiry, refresh, logout, and key rotation matter more than the token format itself.
- **Interview Framing:** Discuss lifecycle and revocation, not just token size or statelessness.

#### Trade-Off #21: Idempotency vs Naive Retries

- **The Question:** What happens when a client retries a request after a timeout?
- **Engineering Lens:** Retries are only safe when repeating the operation does not accidentally repeat the business effect. Idempotency turns an uncertain network outcome into predictable application behavior by allowing the same request or event to be recognized and safely replayed.
  - Identify the business operation before adding automatic retries.
  - Use an idempotency key or durable operation identifier where duplicate effects would be harmful.
  - Keep the idempotency record long enough to cover realistic retry and replay windows.
- **Option A — Naive Retry:**
  - Client sends the operation again without checking whether the first attempt already succeeded.
  - **Risk:** One user action can create duplicate orders, charges, or LLM requests.
- **Option B — Idempotent Processing:**
  - System associates retries with the same operation identifier and recognizes requests already processed.
  - **Choose when:** A repeated request must not repeat the business effect (payments, order creation, costly API calls).
- **Example:** If an order request times out, the client retries with the same idempotency key; the server returns the stored result instead of creating another order.
- **Watch Out:** The server must store and check the key atomically/safely, define its retention period, and reject incompatible reuse of the same key.
- **At Scale:** Retries without idempotency turn transient network glitches into duplicate irreversible business actions.
- **Interview Framing:** Describe the duplicate scenario that would hurt the business and how the idempotency key prevents it.

---

### Quick Decision Cheat Sheet

| Situation | Consider |
| --- | --- |
| Work can finish later | Asynchronous processing |
| Traffic arrives in bursts | Message queue |
| Requests should work on any server | Stateless services |
| Session revocation must be straightforward | Server-side sessions |
| Frequent live, two-way updates | WebSockets |
| Old/stale data is unacceptable | Strong consistency |
| Read traffic outgrows the primary | Read replicas |
| One database has reached practical limits | Sharding |
| Large, changing feed | Cursor pagination |
| Repeated, cacheable reads | Caching |
| Conflicts are uncommon | Optimistic locking |
| A workflow spans multiple services | Saga |
| Retries might repeat a business action | Idempotency |
| A dependency keeps failing | Circuit breaker |
| Some tasks matter more than others | Priority queue |
| Partial functionality remains safe | Graceful degradation |
| One machine is no longer enough | Horizontal scaling |
| Huge workloads can wait | Batch processing |
| Requests consume substantial resources | Concurrency limiting |
| Static assets delivery at low latency | CDN |
| Regional failure tolerance | Multi-region failover (Active-Active / Active-Passive) |

### 5 Key Questions Before Choosing a Technology (Interview Framework)

Stop memorizing definitions; learn when to choose what across:
1. Architecture & Communication
2. Data & Consistency
3. Databases, Caching & Storage
4. Concurrency & Reliability
5. Scaling, Performance, High Availability & Operations

---

## Production & Backend Engineering Checklist (102 Concepts)

### Databases & Data Modeling
1. Indexes
2. N+1 queries
3. Connection pooling
4. Migrations
5. Migration rollbacks
6. Backups
7. Testing a restore
8. Transactions
9. Race conditions
10. Row locking
11. Unique constraints
12. Foreign keys
13. Soft deletes
14. Pagination
15. Timezones

### Caching, Resilience & Async Processing
16. Caching
17. Cache invalidation
18. Load testing
19. Cold starts
20. Timeouts
21. Retries with backoff
22. Idempotency
23. Queues
24. Background jobs
25. Dead letter queues
26. Cron jobs
27. Webhooks
28. Webhook retries
29. Debouncing
30. Autoscaling

### Frontend Performance & Observability
31. CDN
32. Image optimization
33. Bundle size
34. Error tracking
35. Structured logs
36. Uptime monitoring
37. Alerts
38. Health checks
39. Error boundaries
40. Friendly error pages
41. Status page
42. Rollbacks
43. Feature flags
44. Kill switches
45. Circuit breakers
46. Fallbacks
47. Postmortems

### Security & Auth
48. Input validation
49. SQL injection
50. XSS
51. CSRF
52. CORS
53. SSRF
54. Password hashing
55. Session expiry
56. Token rotation
57. OAuth scopes
58. 2FA
59. Webhook signatures
60. Upload limits
61. Dependency updates
62. Least privilege

### Engineering Workflow, Infra & Delivery
63. Git branches
64. Code review
65. Tests
66. CI/CD
67. Staging
68. Dev vs prod
69. Preview deploys
70. Seed data
71. Versioning
72. Changelogs
73. Infra as code
74. DNS
75. SSL renewal
76. Email SPF + DKIM

### Billing, Compliance & Product Readiness
77. Stripe webhooks
78. Failed payments
79. Refunds
80. Proration
81. Sales tax and VAT
82. Invoices
83. Usage limits
84. Account deletion
85. Data export
86. Privacy policy
87. Cookie consent
88. Analytics
89. Accessibility
90. SEO basics

### AI / LLM Engineering in Production
91. Prompt injection
92. Token costs
93. Spend caps
94. Context limits
95. Model fallbacks
96. Streaming
97. Provider rate limits
98. Evals
99. Hallucination checks
100. Embeddings
101. Vector search
102. Caching AI answers

---

## High-Level System Design (HLD) Interview Questions

### SDE-1 (Beginner)

- **Q1.** Design a URL Shortener.
- **Q2.** Design a Read-heavy News Feed.
- **Q3.** Design a Notification System (push, email, in-app).
- **Q4.** Design Autocomplete / Typeahead for Search.
- **Q5.** Design a Rate Limiter for Public APIs.
- **Q6.** Design a CDN at a high level.
- **Q7.** Design a Basic 1:1 Messaging Service.
- **Q8.** Design an Image Hosting/Serving System with thumbnails.
- **Q9.** Design a File Storage & Sync Service.
- **Q10.** Design a Ride-Hailing Dispatch System.

### SDE-2 (Intermediate)

- **Q11.** Design Video-on-Demand Streaming.
- **Q12.** Design an E-commerce Core (product, cart, orders).
- **Q13.** Design a Recommender System for home feed ranking.
- **Q14.** Design a Global Distributed Cache Service.
- **Q15.** Design a Payment Processing Service with ledger & idempotency.
- **Q16.** Design a Multi-tenant Feature Flag/Config Service.
- **Q17.** Design Real-time Analytics Counters.
- **Q18.** Design a Real-time Event Ingestion & Streaming Pipeline.

### SDE-3 (Senior / Architect)

- **Q19.** Design a Collaborative Docs Platform with OT/CRDT.
- **Q20.** Design an Ads Serving System (targeting, pacing, auction).
- **Q21.** Design a Global Secondary Search / Index.
- **Q22.** Design a Data Lake with Batch/Stream ETL.
- **Q23.** Design a Multi-region Active-Active Architecture.
- **Q24.** Design a Privacy-aware Data Platform (PII, RBAC, lineage).
- **Q25.** Design a Large-scale Observability Stack (logs, metrics, traces).

---

## AI Engineering, Backend & System Design Interview Traps

### Handbook Structure & Study Tracks

**Parts & Sections Overview:**
- **Part I — Backend Engineering: Beyond CRUD** *(Backend fundamentals examined through production behavior rather than textbook definitions)*
  1. The Backend Execution Traps
  2. API Design, HTTP & Network Edge Cases
  3. Database Concurrency & Transaction Traps
  4. Caching, Redis & Performance Illusions
  5. Security, Authentication & API Abuse
- **Part II — Distributed Systems & Scalability** *(Engineering systems that survive failure)*
  6. Distributed Systems & Consistency Traps
  7. Message Queues, Kafka & Event Processing
  8. Microservices & Distributed Transactions
  9. Load Balancing, Scaling & Traffic Spikes
  10. Reliability, Observability & Production Incidents
- **Part III — AI Engineering & LLM Production Traps** *(Model behavior, retrieval failures, evaluation, serving, safety, and AI production architecture)*
  11. LLM Fundamentals & Reasoning Traps
  12. Embeddings, Vector Search & Retrieval
  13. RAG Architecture & Hallucination Traps
  14. AI Agents, Tool Calling & Workflow Failures
  15. LLM Inference, Latency & Cost Engineering
  16. AI Safety, Evaluation & Model Reliability
- **Part IV — Real-World Engineering Challenges** *(Designing systems under changing constraints)*
  17. System Design Under Changing Constraints
  18. AI System Design Case Studies
  19. Production Incident Simulations
- **Part V — The Final Interview Gauntlet** *(Judgment under ambiguity)*
  20. Senior-Level Judgment & Hidden Follow-Ups

**Suggested Study Tracks:**
- **Backend / SDE:** Sections 01–10, 17, 19, 20
- **AI Engineer:** Sections 11–16, 18, 19, 20
- **System Design:** Sections 06–10, 17–20

**Question Design Principles:**
- **No definition-only questions:** Every question requires reasoning, application, diagnosis, or a meaningful trade-off.
- **No artificial difficulty:** Short, realistic scenarios reveal more than complex vocabulary.
- **No repetitive traps:** Each question introduces a distinct failure mode, constraint, or engineering decision.
- **Test reasoning, not memorization:** Practice diagnosing behavior without relying on memorized answers.

### Backend Execution Traps

*Why correct code fails under real workloads.*

**Core Topics:**
- `async`/`await` misconceptions
- Event loop blocking and thread starvation
- CPU-bound vs. I/O-bound workloads
- Race conditions in seemingly sequential code
- Connection pool exhaustion
- Memory leaks and garbage collection
- Hidden bottlenecks in asynchronous APIs
- Thread safety and shared mutable state

- **Q1. The Frozen Event Loop** *(L2 • Production Trap • Backend Runtime)*
  Your Node.js API uses `async/await` everywhere, yet one request freezes the entire server. How is that possible?
- **Q2. One Hot Core** *(L2 • Production Trap • Backend Runtime • Debug)*
  Your backend has 16 CPU cores, but one core remains at 100% while the others are mostly idle. What could explain this?
- **Q3. Collapse at 500 Users** *(L2 • Production Trap • Backend Runtime • Scenario)*
  A service works perfectly with 10 concurrent users but collapses at 500, even though CPU and memory utilization remain below 40%. What would you investigate?
- **Q4. Async Is Not Parallel** *(L1 • Foundation Trap • Backend Runtime • Trap)*
  A teammate says that marking a function `async` makes it run on another thread. Your CPU-heavy function is now `async`, and latency has not improved. Why?
- **Q5. Leaked / Idle Database Connections** *(L2 • Production Trap • Backend Runtime • Debug)*
  Your service intermittently hangs with every database connection marked in use, yet the database itself reports almost no active queries. Where are the connections going?

### Security, Authentication & API Abuse

*Security failures that hide behind apparently valid authentication.*

**Core Topics:**
- JWT revocation
- OAuth and OIDC misuse
- Authentication vs. authorization
- IDOR / BOLA vulnerabilities
- Refresh-token rotation
- CSRF and CORS misconceptions
- SSRF
- Distributed rate limiting
- Replay attacks
- Multi-tenant data isolation
- Secrets management

- **Q1. Valid Token, Wrong Data** *(L2 • Production Trap • Security • Trap)*
  Your API validates JWT signatures correctly. How can an authenticated user still access another customer's private records?
- **Q2. Revoking a Stateless Token** *(L3 • Architecture Trap • Security • Scenario)*
  A user changes their password, but an attacker continues using an old access token. How would you design revocation?
- **Q3. 300 Requests Through a 100 Limit** *(L3 • Architecture Trap • Security)*
  Your rate limiter allows 100 requests per minute, yet some users successfully send 300 requests. What distributed-system behavior could cause this?
- **Q4. The Forgotten Tenant Filter** *(L3 • Architecture Trap • Security • Debug / Trap)*
  Your multi-tenant SaaS filters by tenant ID in every query that developers write by hand. How could a single forgotten filter expose one customer to another, and how do you make the mistake structurally harder?
- **Q5. Stolen Refresh Token Detection** *(Security • Scenario)*
  A refresh token is stolen and used from another country while the real user is still logged in. How can rotation help you detect this, and what does your server do?

### Distributed Systems & Consistency Traps

*Why independently correct services produce globally incorrect behavior.*

**Core Topics:**
- CAP and PACELC misunderstandings
- Network partitions
- Split-brain
- Linearizability vs. serializability
- Clock skew
- Consensus and leader election
- Quorum limitations
- Distributed locks
- Fencing tokens
- Eventual consistency

- **Q1. Distributed Lock Failure** *(L3 • Architecture Trap • Distributed Systems • Trap)*
  You acquire a distributed lock with a 30-second TTL. Your process pauses for 40 seconds and then resumes. Can it safely continue writing?
- **Q2. Two Primaries** *(L3 • Architecture Trap • Distributed Systems • Scenario)*
  Two database replicas both believe they are the primary after a network partition. How would you prevent conflicting writes?
- **Q3. Quorum Is Not a Guarantee** *(L4 • Senior Challenge • Distributed Systems • Trade-Off)*
  A system uses quorum reads and writes where `R + W > N`. Does that guarantee strongly consistent reads under every failure condition?
- **Q4. CAP, Misunderstood** *(L1 • Foundation Trap • Distributed Systems • Trap)*
  Someone says "we chose CP, so we have no availability." Why is this an oversimplification, and what does a CP system do during normal operation?
- **Q5. Clock Skew & Write Ordering** *(Distributed Systems • Debug)*
  Two servers use their local clocks to decide which write is newer, and users report that old values overwrite new ones. What went wrong, and what are your alternatives?

### Load Balancing, Scaling & Traffic Spikes

- **Q1. Sticky Sessions, Uneven Load** *(L3 • Architecture Trap • Scaling • Scenario)*
  Session affinity keeps users on the same server, and one server is overloaded while others sit idle. Why does this happen, and how do you fix it without logging users out?
- **Q2. Tail Latency at Fan-Out** *(L3 • Architecture Trap • Scaling • Trap)*
  A request calls 100 backend services in parallel, and each has a 1% chance of being slow. How often is the overall request slow?
- **Q3. Cold Instances, Full Traffic** *(L3 • Architecture Trap • Scaling • Scenario)*
  New instances receive full traffic the moment they pass health checks, then respond slowly for two minutes. What is missing from the rollout?
- **Q4. Shed or Queue** *(L3 • Architecture Trap • Scaling • Trade-Off)*
  Your system is overloaded. When is rejecting requests better than queuing them, and which requests do you reject first?
- **Q5. Estimating Capacity** *(L3 • Architecture Trap • Scaling • Scenario)*
  A product expects 2 million daily active users, each making 30 requests per day. How do you estimate peak load, and what do you check before trusting the number?
- **Q6. Autoscaling on the Wrong Signal** *(L3 • Architecture Trap • Scaling • Trap)*
  Your autoscaler uses CPU utilization, but your service is bound by waiting on a downstream API. What happens during a traffic spike?
- **Q7. Thundering Herd on Reconnect** *(Scaling • Debug — partially occluded in source OCR)*
  After a short [...], all clients reconnect at once. How do you prevent the second failure?

### LLM Fundamentals & Reasoning Traps

*Understanding what language models actually do.*

**Core Topics:**
- Tokenization edge cases
- Temperature and sampling
- Long-context degradation
- Context-window limitations
- Attention complexity
- Hallucinations
- Prompt sensitivity
- Quantization
- Structured output reliability
- Model calibration

- **Q1. Temperature Zero, Different Output** *(L2 • Production Trap • LLM Fundamentals • Trap)*
  You set temperature to zero. Why can the model still produce different outputs for identical prompts?
- **Q2. The Long-Context Decline** *(L1 • Production Trap • LLM Fundamentals • Scenario)*
  Your model performs well with 8,000 tokens of context but becomes less accurate when given 100,000 tokens. Why?
- **Q3. Bigger Model, Worse Product** *(L3 • Architecture Trap • LLM Fundamentals • Trade-Off)*
  A larger model achieves higher benchmark accuracy but performs worse in your production application. What could explain the difference?
- **Q4. Tokens Are Not Words** *(L1 • Foundation Trap • LLM Fundamentals • Trap)*
  Your cost estimates were based on word counts, and your bill is 2.5 times higher than expected for users writing in Hindi. Why?
- **Q5. The Invented Citation** *(LLM Fundamentals • Debug — partially occluded in source OCR)*
  Your assistant co[...] in your system d[...] model's training and [...] add?

### Embeddings, Vector Search & Retrieval

*Why semantic similarity doesn't necessarily mean relevance.*

**Core Topics:**
- Embedding model selection
- Cosine similarity limitations
- Approximate nearest neighbors
- HNSW indexing
- Embedding drift
- Vector quantization
- Multi-tenant retrieval
- Hybrid search
- BM25
- Metadata filtering
- Reranking

- **Q1. High Similarity, Wrong Answer** *(L2 • Production Trap • Vector Search • Trap)*
  Your vector database returns results with similarity scores above 0.95, but the answers are still irrelevant. Why?
- **Q2. Filtering Kills Recall** *(L3 • Architecture Trap • Vector Search • Debug)*
  You add metadata filters to vector search, and recall drops sharply. What could be happening inside the retrieval system?
- **Q3. Mixed Embedding Spaces** *(L3 • Architecture Trap • Vector Search • Scenario)*
  You change your embedding model. Why might re-embedding only newly uploaded documents break search quality?
- **Q4. Similar Is Not Relevant** *(L1 • Foundation Trap • Vector Search • Trap)*
  A query for cheap flights ranks pages about expensive flights very high. Why can embeddings place opposites close together?
- **Q5. Approximate Is Not Exact** *(L3 • Architecture Trap • Vector Search • Trade-Off — partially occluded in source OCR)*
  Your HNSW index returns results ten times faster than brute force but misses some true nearest neighbors. How [...]

### System Design Under Changing Constraints

*Designing systems while requirements evolve.*

**Core Topics:**
- URL shorteners
- Notification systems
- News feeds
- Search autocomplete
- Chat systems
- File storage
- Ticket booking
- Payment processing
- Multi-region deployments
- Disaster recovery

- **Q1. Notifications, Then Strict Ordering** *(L3 • Architecture Trap • System Design • Design)*
  Design a notification system handling 10 million notifications per hour. Halfway through, the interviewer adds strict per-user ordering and a 99.99% delivery target. What changes?
- **Q2. Chat at Every Scale** *(L3 • Architecture Trap • System Design • Scenario)*
  Your chat application works for one million users. The interviewer now requires message history across devices, offline delivery, and per-conversation ordering. How would your architecture evolve?
- **Q3. The Global URL Shortener** *(L4 • Senior Challenge • System Design • Trade-Off)*
  You designed a global URL shortener. Now users demand that newly created links work immediately in every region during network partitions. Which guarantees can you realistically provide?
- **Q4. The Feed and the Celebrities** *(L3 • Architecture Trap • System Design • Design)*
  Design a news feed for 50 million users. Halfway through, the interviewer points out that a few accounts have 20 million followers. What changes in your approach to fan-out?

### AI System Design Case Studies

*Designing end-to-end AI systems with real operational constraints.*

**Core Topics:**
- Enterprise RAG
- AI coding assistants
- Document intelligence
- Customer-support agents
- Real-time voice AI
- AI observability
- AI search
- Recommendation systems
- Multimodal retrieval
- Model gateways

- **Q1. Enterprise RAG, Instant Revocation** *(L4 • Senior Challenge • AI System Design • Design)*
  Design an enterprise RAG assistant serving 100,000 employees. Documents have different access permissions, and revoked access must take effect immediately. How would you enforce this?
- **Q2. Voice AI in 500ms** *(L3 • Architecture Trap • AI System Design • Scenario)*
  Your voice AI assistant must respond within 500ms while supporting interruptions and tool calls. Which parts of the pipeline would you optimize first?
- **Q3. A Coding Assistant with Write Access** *(L4 • Senior Challenge • AI System Design • Trade-Off)*
  Design an AI coding assistant that can modify repositories. How would you prevent it from executing unsafe commands or leaking private source code?
- **Q4. Document Intelligence** *(L3 • Architecture Trap • AI System Design • Design)*
  Design a system that extracts fields from millions of scanned invoices in varying formats. How do you handle low-confidence extractions and measure accuracy over time?
- **Q5. The Support Agent with a Refund Limit** *(L3 • Architecture Trap • AI System Design • Design)*
  Design an AI support agent that can look up orders and issue refunds up to a limit. How do you handle escalation and prevent abuse?

### Senior-Level Judgment & Hidden Follow-Ups

*Questions with no universally correct answer, built to test judgment under ambiguity.*

**Core Topics:**
- Ambiguous requirements
- Organizational constraints
- Simplicity
- Cost versus correctness
- Difficult engineering trade-offs
- Failure analysis

- **Q1. Overengineered?** *(L4 • Senior Challenge • Senior Judgment • Trap)*
  Your architecture meets every performance requirement, but the interviewer says it is overengineered. How would you determine what to remove?
- **Q2. From 99.9% to 99.99%** *(L4 • Senior Challenge • Senior Judgment • Trade-Off)*
  You can improve system availability from 99.9% to 99.99%, but infrastructure costs will triple. How would you decide whether the investment is justified?
- **Q3. Agent or Workflow?** *(L4 • Senior Challenge • Senior Judgment • Scenario)*
  Your team wants to replace a deterministic backend workflow with an AI agent. What evidence would convince you that this is the right engineering decision?
- **Q4. No Single Point of Failure** *(L4 • Senior Challenge • Senior Judgment • Follow-Up)*
  You designed a system with no single point of failure. What shared dependencies could still cause a complete outage?
- **Q5. Six Weeks, a Small Team** *(L4 • Senior Challenge • Senior Judgment • Design)*
  You must launch an AI-powered financial assistant in six weeks with a small engineering team. Which features would you deliberately refuse to build in version one?

### Self-Assessment Scorecard

A practical rubric for evaluating your own answers (score 0–5 per dimension; total 0–30):

| Dimension | Score Range |
| --- | --- |
| Requirement clarification | 0–5 |
| Technical correctness | 0–5 |
| Failure-mode reasoning | 0–5 |
| Trade-off awareness | 0–5 |
| Production readiness | 0–5 |
| Communication clarity | 0–5 |
| **Total** | **0–30** |

**Interpreting Your Total:**
- **0–12:** Revisit foundational concepts and practice structured explanations.
- **13–20:** Improve production reasoning and failure analysis.
- **21–26:** Practice changing constraints and defending trade-offs.
- **27–30:** Strong practice performance. Validate it through timed mock interviews.

*(Note: This is a practice rubric, not a validated predictor of hiring outcomes.)*

---

## Common Production Issues Every Developer Should Know

### 1. Memory Leaks

*Runs fine after deploy, then crashes every few days.*

- **In simple words:** Memory the app no longer needs but never frees, so it slowly fills up until the server crashes (`GC runs, but the floor keeps rising` -> hits memory limit -> `OutOfMemory` crash -> restart).
- **Analogy:** Like never taking out the trash.
- **Why it happens:**
  - Caches that only grow
  - Listeners never removed
  - Unclosed streams / connections
- **How to spot it:**
  - Memory climbs and never drops after GC
  - Longer and longer GC pauses
  - A restart fixes it, for a while
- **How to fix it:**
  - Take a heap dump; find what holds references
  - Max size + TTL on every cache
  - Close streams, remove listeners
  - Soak-test; alert at ~80% memory
- **Interview takeaway:** *"Memory that keeps rising after GC means a leak; I would take a heap dump and see what holds the references."*

### 2. Connection Pool Exhaustion

*Site crawls: "timeout waiting for connection from pool".*

- **In simple words:** The app reuses a small set of DB connections. When all are busy (e.g., 5 connections all busy while 9 requests wait), new requests wait in line, then fail.
- **Analogy:** Like 10 tables: diners never leave, new guests wait outside.
- **Why it happens:**
  - Connections never released
  - Slow queries hold them too long
  - Remote calls inside transactions
- **How to spot it:**
  - `"Timeout waiting for connection"` errors
  - Threads stuck waiting for a connection
  - DB looks healthy, requests hang
- **How to fix it:**
  - Always release (`try-with-resources` / `finally`)
  - Turn on leak detection (e.g., HikariCP)
  - Short transactions, no remote calls inside
  - Size the pool: `instances x pool` under DB max
- **Interview takeaway:** *"Connections are held longer than they are needed. I would fix leaks and slow queries first, then resize the pool."*

### 3. Slow Database Queries

*Instant with 1,000 rows; 30 seconds with 10 million.*

- **In simple words:** A query that reads far more data than it needs, so it gets slower as the data grows (no index: full scan taking 30s; with index: jumps in 3 steps taking 10ms).
- **Analogy:** Like reading the whole phone book to find one name.
- **Why it happens:**
  - Missing index: full table scan
  - N+1 queries
  - `SELECT *` and deep `OFFSET` paging
- **How to spot it:**
  - p95 latency grows with the data
  - High DB CPU / disk I/O
  - Same queries in the slow query log
- **How to fix it:**
  - Run `EXPLAIN` on the slow query
  - Add the right index (mind column order)
  - Fix N+1 with joins or batching
  - Use keyset pagination; cache hot reads
- **Interview takeaway:** *"I would check the slow query log, run EXPLAIN to spot a full scan, and fix the index before reaching for caching."*

### 4. Timeouts

*One slow call and the whole service hangs.*

- **In simple words:** A timeout is the longest you will wait for another system. Without one, you can wait forever; with a 2-second timeout, it gives up at 2s and returns a fast fallback/error (`"Sorry, try again"`).
- **Analogy:** Like staying on hold forever instead of hanging up and retrying.
- **Why it happens:**
  - No timeout set (default can be infinite)
  - Connect timeout set, but no read timeout
  - Inner timeout longer than the outer one
- **How to spot it:**
  - Requests hang instead of failing fast
  - Threads pile up on one dependency
  - Users see spinners, not errors
- **How to fix it:**
  - Connect + read timeouts on every call
  - Shrink them down the chain (e.g., 5s -> 3s -> 1s)
  - Return a fallback or a clear error
  - Circuit breaker; alert on timeout rate
- **Interview takeaway:** *"Every network call needs a timeout, and timeouts shrink as you go deeper, so nobody waits longer than their caller."*

### 5. Cascading Failures

*One small service slows down, then the whole site is down.*

- **In simple words:** A failure spreads like falling dominoes, because services keep waiting on each other (`DB slow` -> `Orders` -> `Website` -> `Users`). One slow service drags down everything that waits on it.
- **Analogy:** Like one broken signal jamming the whole city.
- **Why it happens:**
  - Synchronous calls between services
  - No timeouts or circuit breakers
  - Shared thread / connection pools
- **How to spot it:**
  - One dependency slows, many services alert
  - Errors spread upstream in minutes
  - Healthy services run out of threads
- **How to fix it:**
  - Timeouts + circuit breakers
  - Bulkheads: separate pools per dependency
  - Fallbacks: cached or partial data
  - Load shedding and rate limiting
- **Interview takeaway:** *"I would isolate failures with timeouts, circuit breakers, and bulkheads, plus fallbacks so one slow service cannot take down the rest."*

### 6. Thread Pool Exhaustion

*CPU is at 10%, yet the app stopped responding.*

- **In simple words:** The server has a fixed number of threads (e.g., 200 threads). When all are stuck waiting, new requests just queue up (e.g., 5,000 waiting while CPU is only at 10% because threads are waiting, not working).
- **Analogy:** Like 5 bank clerks all waiting on the same phone.
- **Why it happens:**
  - Threads blocked on a slow downstream
  - No timeouts on I/O
  - Unbounded queue hides the problem
- **How to spot it:**
  - Low CPU but high latency
  - Thread dump shows many threads waiting
  - Growing queue, `503` / rejected tasks
- **How to fix it:**
  - Take a thread dump (`jstack`) to find what they wait on
  - Timeouts on every blocking call
  - Bulkhead: separate pool per dependency
  - Bound the queue; size `threads = rate x latency`
- **Interview takeaway:** *"Low CPU with high latency means threads are blocked, not busy. I would take a thread dump, add timeouts, and isolate with a bulkhead."*

### 7. Retry Storms

*A tiny blip becomes an outage: everyone retried at once.*

- **In simple words:** Clients retry failed calls. If all retry together across layers (e.g., 3 layers each retrying 3 times: `3 x 3 x 3 = 27` DB calls per 1 user request), the extra traffic keeps the struggling service down.
- **Analogy:** Like everyone redialing a busy helpline at once.
- **Why it happens:**
  - Instant retries with no backoff or jitter
  - Retries at every layer (`3 x 3 x 3 = 27`)
  - Retrying errors that never succeed
- **How to spot it:**
  - Traffic spikes right after a failure
  - The downstream never recovers
  - Duplicate actions from retries
- **How to fix it:**
  - Exponential backoff + jitter
  - Max 2–3 retries, transient errors only
  - Retry at one layer only
  - Retry budget + circuit breaker; idempotency keys
- **Interview takeaway:** *"Capped retries with exponential backoff and jitter, at one layer only, plus a circuit breaker so retries cannot overload a recovering service."*

---

## Core Backend Engineering Topics

- **SOLID design principles**
- **Design patterns:** Factory, Decorator, Singleton, Observer
- **Databases:** SQL, indexing, transactions
- **API design:** REST, pagination, rate limiting
- **Caching**
- **Idempotency**
- **Multithreading and concurrency**
- **Messaging and streaming:** Kafka, RabbitMQ
- **Security:** JWT, OAuth, SSL/TLS
- **Scalability:** Load balancing, replication, sharding
