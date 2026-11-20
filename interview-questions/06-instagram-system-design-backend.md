# Instagram Slides OCR — System Design & Backend Engineering

> Extracted via Windows OCR from `scratchpad/instagram_slides/` (17 technical carousels).


## Table of Contents

1. [System Design Question Bank Part I](#1-dd_krciicme) (`Dd_KRCiICme`)

2. [System Design Question Bank Part II](#2-deb1wpalbms) (`DeB1WPAlBMs`)

3. [Low-Level System Design (LLD) Interview Questions](#3-dedsnrrdimu) (`DedsNrrDImu`)

4. [Full-Stack & Backend Concepts (Idempotency, Rate Limiting, etc.)](#4-dejl2vjix5l) (`Dejl2VjiX5L`)

5. [300 System Design Interview Questions & Answers](#5-dejxcafh9iy) (`DejxCaFH9IY`)

6. [100 Backend Concepts (Scalability, Availability, Fault Tolerance)](#6-delc_ore12r) (`Delc_ORE12r`)

7. [System Design Basics & Scalability Patterns Explained Visually](#7-demcjutkmo6) (`DemcjuTkmo6`)

8. [300 Backend Interview Questions & Answers (@abhi_techhub)](#8-demtomwk8sn) (`DeMTOmWk8Sn`)

9. [Backend Production Engineering Concepts](#9-deoynlbmvv8) (`DeoYNLBmvv8`)

10. [Backend Interview Questions (@techyy_bandaa)](#10-dermrntimpj) (`DeRMrnTiMPj`)

11. [System Design Interview Questions & Trade-offs](#11-detgzwbik_f) (`DeTgZWBiK_f`)

12. [30 System Design Trade-Offs (@darpan.decoded)](#12-deunms4eg86) (`DeUnms4Eg86`)

13. [Database & Backend Engineering Concepts (Indexes, N+1, Pooling)](#13-dfe6e08djfv) (`DfE6E08DjFV`)

14. [High-Level System Design (HLD) Interview Questions](#14-dfmn5k5kyxx) (`DfmN5k5kyXx`)

15. [300+ AI Engineering, Backend & System Design Interview Traps (@darpan.decoded)](#15-dfsy-w2kjp5) (`DfSY-w2kjp5`)

16. [Common Production Issues Every Developer Should Know](#16-dfxbmdsd_ol) (`DfXBMdsD_Ol`)

17. [Backend Engineering Topics (@iamsaumyaawasthi)](#17-dghg-2-sr02) (`DgHG-2-sR02`)


---


## 1. System Design Question Bank Part I {#1-dd_krciicme}

﻿# Instagram Carousel: Dd_KRCiICme
Source: https://www.instagram.com/p/Dd_KRCiICme/
Slides: 7

### Slide 01 (01.jpg)
SYSTEM
DESIGN
QUESTION BANK
PART I

### Slide 02 (02.jpg)
QUESTION BANK
PART I
SCALING YOUR BACK EUD
PART 1: SCALING YOUR BACKEND
QI.
Q2.
Q3.
Q5.
Your backend API must handle 1 MILLION
requests per second. How would you design it?
Service A depends on B, C, D. They auto-scale
and their IPs keep changing.
Why doesn't your system break?
Your database handles 1 million reads and writes.
Both are slow. Scaling is not the answer.
How do you fix this?
Two microservices need to communicate.
What are your options? How do you decide?
Your API is returning 1 MILLION records.
How do you design pagination?
Your monolith was fast. You migrated to microservices
with the same traffic and performance crashed.
What actually broke it?
SY STEM QUESTION BANK
02 / 07

### Slide 03 (03.jpg)
SYSTEM DESIGN
QUESTION BANK
p ART I
SCALING YOUR BACKEND
PART 1: SCALING YOUR BACKEND
Q8.
Q10.
Qll.
Q12.
You sharded your database by User ID for 500M records.
One celebrity joins and one shard gets overloaded.
How do you fix it without downtime?
100 million users refresh cricket scores simultaneously.
Your database gets 100 million hits in 1 second.
How does your system survive?
Two users generate a TinyURL at the same time and
both get the same short code.
How do you prevent this?
Your autocomplete API responds in 600ms.
10 million users are typing simultaneously.
How do you fix it?
IRCTC struggles during Tatkal booking at 10 AM
while other large platforms handle massive traffic spikes.
What is your system missing?
You have 10 servers behind a load balancer. One is at
95% CPU while the other 9 are almost idle.
Why is traffic so uneven?
SYSTEM DESI u N QUESTION BANK
03 / 07

### Slide 04 (04.jpg)
SYSTEM DESIGN
QUESTION BANK
pART I
SCALING YOUR BACKEND
PART 1: SCALING YOUR BACKEND
Q13.
Q15.
Q16.
Q17.
Q18.
SYSTEM DESIGN
Server A crashes and traffic automatically moves to B.
B crashes, then another server fails.
What could be causing the entire system to fail?
Redis is unavailable for 30 seconds. When it returns,
1 million requests hit the DB in 5 seconds.
How do you prevent this?
You designed an LRU cache on 3 servers, but users can
be routed to different servers randomly.
Is your cache still effective?
Your backend depends on multiple third-party services
(payments, email, maps). One of them is slow or down.
How do you handle this?
You need to serve both real-time and analytical data
at the same time.
How would you design the architecture?
You have a global application with users across the world.
Users complain about high latency.
How would you design it for low latency globally?
QUESTION BANK
O
04 / 07

### Slide 05 (05.jpg)
SYSTEM DESIGN
QUESTION BANK
p ART I
SCALING Y OUR BACKEND
PART 1: SCALING YOUR BACKEND
Q19.
Q20.
Q21.
Q22.
Q23.
Q24.
SYSTEM DESIGN
Your System needs to support file uploads (photos,
videos, docs) for millions of users.
How would you design it?
You need to send 100 million notification emails
within 1 hour.
How would you design this system?
Your application needs to support real-time chat
for millions of users.
How would you design it?
You have a search feature that must return results
in < 100ms for millions of users.
How would you design it?
Your recommendation system needs to handle
millions of users with real-time updates.
How would you design it?
You need to generate reports (large datasets) for millions
of users without affecting the main system performance.
How would you design it?
QUESTION BANK
O
05 / 07

### Slide 06 (06.jpg)
SYSTEM DESIGN
QUESTION BANK
SCALING YOUR BACKEND
PART 1: SCALING YOUR BACKEND
Q25.
Q26.
Q27.
Q28.
Q29.
Q30.
SYSTEM DESIGN
Your system stores activity logs for 1 billion users.
The data grows rapidly and queries are getting slower.
How would you design this?
You need to generate unique IDs for 1 billion records
across multiple servers without a central database.
How would you design this?
Your system needs to process 10 million events per second
(clicks, payments, messages) in real time.
How would you design it?
Your backend services are deployed across multiple regions.
Users should be able to access the application with low
latency from anywhere in the world.
How would you design it?
You need to run batch jobs (e.g., generating reports,
sending emails) for millions of users without affecting
the main application.
How would you design this?
Your system handles both read and write heavy workloads
with unpredictable spikes.
How would you design a scalable and reliable architecture?
QUESTION BANK
06 / 07

### Slide 07 (07.jpg)
SYSTEM DESIGN
QUESTION BANK
p ART 11
COMING NEXT
NEXT UP
PART 11
MORE SYSTEM DESIGN QUESTIONS
01.
02.
03.
04.
05.
06.
MICROSERVICES & APIs
DISTRIBUTED SYSTEMS
DATA CONSISTENCY
REPLICATION & SHARDING
SYSTEM DESIGN PATTERNS
ADVANCED TOPICS
FOLLOW FOR PART 11
SYSTEM DESIGN QUESTION BANK
07 / 07

---


## 2. System Design Question Bank Part II {#2-deb1wpalbms}

﻿# Instagram Carousel: DeB1WPAlBMs
Source: https://www.instagram.com/p/DeB1WPAlBMs/
Slides: 8

### Slide 01 (01.jpg)
SYSTEM
DESIGN
QUESTION BANK
PART 11

### Slide 02 (02.jpg)
SYSTEM DESIGN
QUESTION BANK
p ART 11
MICROSERVICES & APIS
PART 11: MICROSERVICES & APIs
QI.
Q3.
Server A crashes and traffic automatically moves to B.
B crashes, then another server fails.
What could be causing the entire system to fail?
Redis is unavailable for 30 seconds. When it returns,
1 million requests hit the DB in 5 seconds.
How do you prevent this?
You designed an LRU cache on 3 servers, but users can
be routed to different servers randomly.
Is your cache still effective?
Netflix has 300 million users. Every watch event must
update recommendations.
How does Netflix actually do this?
You send money from PhonePe to Google Pay. PhonePe
has no access to Google Pay's database.
How does PhonePe verify your UPI ID?
Your API request touches 20 microservices. One fails
somewhere in the chain. Logs are scattered across all
20 services.
How do you trace exactly where it broke?
SYSTEM
DESIGN
QUESTION BANK
02 / 06

### Slide 03 (03.jpg)
SYSTEM DESIGN
QUESTION BANK
p ART 11
DATA CONSISTENCY & REPLICATION
PART 11: DATA CONSISTENCY & REPLICATION
Q10.
Qll.
Q12.
SYSTEM DESIGN
Two users edit the same document simultaneously.
One update overwrites the other.
How do you prevent data loss?
GitHub shows "This branch is 17 commits behind main."
Your repo has millions of commits.
How does Git calculate this instantly?
A critical billing job runs at midnight. The server crashes
at 12:15 AM. After recovery, the job runs again and
1000 customers are charged twice.
How do you prevent this?
A user receives "Payment succeeded." Five minutes later,
they receive "Payment failed."
How do distributed systems prevent contradictory states?
Service A generates a JWT. Service B validates it.
Service C logs user actions. A network partition occurs.
The same token is accepted by B but rejected by C.
How do you ensure consistent JWT validation?
You designed a shopping cart service. Users add items,
but the cart disappears after an hour.
How do you design a reliable, persistent shopping cart
service that scales?
QUESTION BANK
O
03 / 06

### Slide 04 (04.jpg)
Sys Titans
Transforming Engineers
into Sys Titans
effer
eers.
WEEKEND BATCH
COMBO COHOR
DESIGN I
BUILD I GET INTERVIEW READY
STARTING
10 OCTOBER
15+
LLD PROBLEMS
15+
HLD CASE STUDIES
HANDS ON
PRACTICALS
WEEKEND
LIVE CLASS
LIVE CLA
+ DOUBT S
PRACTICE WITH REAL TOOLS
Redis
Kafka
Databases
EasticSearch
OTED
rs ONLY
ENROLL NOW >
TRANSFORMING DEVELOPERS INTO sys TITANS
Docker
Interview
Focused
Kubc
Career
Growth

### Slide 05 (05.jpg)
SYSTEM DESIGN
QUESTION BANK
p ART 11
SYSTEM DESIGN PATTERNS
PART 11: SYSTEM DESIGN PATTERNS
Q13.
Q 14.
Q15.
Q16.
Q17.
Q18.
SYSTEM DESIGN
Your app is live in 100 countries. Users expect
sub-100ms latency, but your data is stored in one
US data center.
How do you design for this?
You are designing a system like Uber. You need to show
nearby drivers on a map.
How do you efficiently query and update location data?
You need to implement a rate limiter for your public API.
Users have different tiers such as free and pro.
How do you design it to be accurate and scalable?
Your backend uses a SQL database. Heavy reporting
queries lock tables and slow down user requests.
How do you separate OLTP and OLAP workloads?
A user clicks "Place Order." This triggers inventory check,
payment, email and shipping.
How do you ensure all steps complete or none do?
You are building a feed for a social media app like
Instagram.
How do you generate and deliver the feed efficiently?
QUESTION BANK
04 / 06

### Slide 06 (06.jpg)
SYSTEM DESIGN
QUESTION BANK
PART 11
ADVANCED TOPICS &
INTERVIEW PREP
PART 11: ADVANCED TOPICS & INTERVIEW PREP
Q19.
Q20.
Q21.
Q22.
Q23.
Q24.
SYSTEM DESIGN
Your system processes 10 terabytes of data every day
and requires real-time analytics.
How do you design a Big Data pipeline?
You are designing a multiplayer game like Ludo. You need
real-time state synchronization between thousands of players.
How do you do this?
You are designing a real-time chat application. Users want
to know who is online and typing.
How do you implement presence?
Your public-facing API is under a DDoS attack and traffic
is normal.
How do you protect your backend infrastructure?
Design a CDN. How would you cache static assets globally
to reduce latency for end users?
What is the CAP Theorem?
How do you choose between Consistency and Availability
during a network partition?
QUESTION BANK
O
05 / 06

### Slide 07 (07.jpg)
SYSTEM DESIGN
QUESTION BANK
p ART 11
MORE REAL WORLD
QUESTIONS
PART 11: MORE REAL WORLD QUESTIONS
Q25.
Q26.
Q27.
Q28.
You are designing a notification system for push
notifications.
How do you ensure messages are delivered exactly
once, even in the face of failures?
Design a password reset feature.
How do you handle the entire flow securely, from
request to link generation, expiration and password
update?
What is a Reverse Proxy, and what problems does it
solve in a microservices architecture?
How does it differ from a Load Balancer?
Design a system for handling long-running background
tasks such as video processing.
How do you ensure tasks are processed reliably and
efficiently under heavy load?
FOLLOW FOR MORE SYSTEM DESIGN CONTENT
SYSTEM DESIGN QUESTION BANK
06 / 06

### Slide 08 (08.jpg)
Live
Strategy
Client
+ execute()
ConcreteA
+ execute()
ConcreteB
+ execute()
MEEKENDE,O
—COHOR
From Concepts to Code
Live
Classes
reu
O
& SOLID
nciples
15+ Real-world
Mock
Notes &
LLD Problems
Interviews
Resources
Starting
31st OCTOBER
Core Design
Patterns
Hands-on
Implementation
(in Java)
Problem Solving
& Discussion
JOIN NOW
Limited Seats Only
Don't Miss Out!
Let's build
the next you!

---


## 3. Low-Level System Design (LLD) Interview Questions {#3-dedsnrrdimu}

﻿# Instagram Carousel: DedsNrrDImu
Source: https://www.instagram.com/p/DedsNrrDImu/
Slides: 5

### Slide 01 (01.jpg)
LOW-LEVEL
SYSTEM DESIGN
Interview Questions

### Slide 02 (02.jpg)
Part 1: SDE-I
1. Design a Parking Lot
01
Design a multi-level parking lot with different
vehicle types, parking spots, entry tickets and
fee calculation.
2. Design a Vending Machine
Model product selection, payments, inventory,
change calculation and states such as idle,
dispensing and out of stock.
3. Design an Elevator System
Handle multiple elevators, floor requests,
direction, capacity and elevator assignment.
4. Design an ATM
Handle multiple elevators, floor requests,
direction, capacity and elevator assignment.
5. Implement an LRU Cache
Design a cache with get and put operations in \
(0(1)\) average time, including eviction when
capacity is reached.

### Slide 03 (03.jpg)
Part 2: SDE-2
02
1. Design a Logging Framework
Support log levels, multiple outputs,
formatting, file rotation and asynchronous
logging.
2. Design Splitwise
Track shared expenses, equal or percentage-
based splits, user balances and settlement
suggestions.
3. Design an API Rate Limiter
Enforce configurable request limits per user or
API tier while handling concurrent requests
and different limiting strategies.
4. Design a Notification Service
Deliver email, SMS and push notifications with
user preferences, retries, templates and
duplicate handling.
5. Design a Chat Application
Support conversations, message delivery, read
receipts, online presence and offline message
handling.

### Slide 04 (04.jpg)
Part 2: SDE-3
03
1. Design a Payment Gateway
Support multiple payment providers,
idempotency, retries, payment state
transitions, reconciliation and failure recovery.
2. Design a Load Balancer
Distribute requests using configurable
strategies, health checks, server weights and
automatic removal of unhealthy instances.
3. Design a Circuit Breaker
Implement closed, open and half-open states,
failure thresholds, recovery timeouts, fallbacks
and configurable policies.
4. Design an Inventory MS
Coordinate stock reservation, payment, order
confirmation and shipping, including
concurrent purchases, cancellations and
compensating actions when a step fails.
5. Design a Message Broker
Support topics, subscriptions, multiple
consumers, message ordering,
acknowledgements, retries and backpressure.

### Slide 05 (05.jpg)
https://livecohortbypradeep.com/
sys TITANS
Transforming Developers to Sys Titans
C\ßsses
LLD+KLD
Weekend Live Cohort
Design. Build. Scale. Get Interview Ready.
client
Balancer
Servc
service
HLD Weekend
Starts
24th October
LLD Weekend
Starts
31st October
Live Weekend Classes
Interactive sessions with real-world examples
Structured Curriculum
LLD, HLD, System Design + 2 weeks Al
Assignments & Mock Interviews
Personalized feedback

---


## 4. Full-Stack & Backend Concepts (Idempotency, Rate Limiting, etc.) {#4-dejl2vjix5l}

﻿# Instagram Carousel: Dejl2VjiX5L
Source: https://www.instagram.com/p/Dejl2VjiX5L/
Slides: 7

### Slide 01 (01.jpg)
LORO'S GONNA TELL
VIBE CODERS ABOVT...
1.
2.
3.
k.
5.
6.
7.
8.
q.
10.
11.
12.
13.
ILI.
15.
16.
17.
18.
18.
Idempotency Keys
Rafe Limiting
Reverse Proxies
Connection Pooling
N+l Queries
Caching Strategies
Cache Invalidation
Load Balancing
API Gateways
Timeouts
Refries
Exponential Backoff
Circuit Breakers
Race Conditions
Deadlocks
Memory Leaks
Webhooks
CORS
Secrets Management
4- double charge trap
silent DB killer
stop ca adl% foils

### Slide 02 (02.jpg)
20.
21.
22.
23.
2k.
25.
26.
n.
28.
29.
30.
31.
32.
33.
3k.
35.
36.
3m
38.
38.
40.
91.
Database Indexing
Query Optimization
Read Replicas
Database Migrations
Schema Versioning
Optimistic Locking
Pessimistic Locking
Distributed Locks
Sharding
Partitioning
Replication
Leader Election
CAP Theorem
scan vs seek
pick two
Eventual Consistency
Distributed Transactions
Saga Pattern
Hessage Queues
Pub/Sub
Event-Driven Architecture
Dead Leffer Queues
poison msgs
Backpressure
Cron Jobs

### Slide 03 (03.jpg)
42.
93.
95.
1-16.
48.
50.
51.
52.
53.
5k.
55.
56.
58.
59.
60.
SQL Injection
xss
CSRF
SSRF
OAuth
JWT Rotation
IAH
TLS
Encryption af Rest
Encryption in Transit
WAF
DDoS Protection
WebSockefs
Server-Sent Events
Long Polling
gRPC
HTTP/2 & HTTP/3
TCP vs UDP
DNS
Bobby Tables
stolen tokens
it's always DNS

### Slide 04 (04.jpg)
61.
62.
63.
69.
65.
66.
R.
68.
69.
YI.
u.
80.
Docker
Kubernetes
Helm Charts
Service Discovery
CI/CD
Build Caching
YAML boss fight
Infrastructure as Code
Terraform
Feature Flags
Blue-Green Deployment
Canary Releases
test on 1%
Rolling Deployments
Rollbacks
Health Checks
Liveness & Readiness Probes
Dependency Hell
API Versioning
Semantic Versioning
Garbage Collection
Thread Safety

### Slide 05 (05.jpg)
81.
82.
83.
85.
86.
n.
88.
89.
90.
91.
92.
93.
95.
96.
98.
qq.
Autoscaling
Horizontal Scaling
Vertical Scaling
CDN
Edge Caching
Cosf Optimization
Cold Sfarfs
Serverless Limits
Latency
Throughput
P qq Latency
Tail Latency
Network Partitions
Clock Skew
cloud bill shock
real user pain
Hulfi-Region Deployment
Failover
Backups
Disaster Recovery
Chaos Engineering
@Code baitbak

### Slide 06 (06.jpg)
100.
Logging
Honiforing
101.
Distributed Tracing
102.
Hetrics
103.
Alerts
10k.
Observability
105.
106. SLJs
10m SLOs
108.
109.
110.
111.
follow request ID
Error Budgets
velocitg vs stabilitg
Production Incidents
On-Call
Postmortems
3:14 AM pager
...and that's just to keep prod alive.

### Slide 07 (07.jpg)
VIBE CODING GETS THE DEMO.
SYSTEM DESIGN SAVES 3 AM.
1-1014) TO VSE THIS ni-Ltsn
1 1. Save this carousel for your next build
2. Grab the full Ill-topic list in comments
3. Feed it to Claude / Cursor fo audit your repo I
: "Audit mg repo against these Ill prod checks" :
yours in prod,

---


## 5. 300 System Design Interview Questions & Answers {#5-dejxcafh9iy}

﻿# Instagram Carousel: DejxCaFH9IY
Source: https://www.instagram.com/p/DejxCaFH9IY/
Slides: 20

### Slide 01 (01.jpg)
SYSTEM DESIGN
INTERVIEW QUESTIONS
AND ANSWERS
300 QUESTIONS
FROM BASICS TO ADVANCED
Explanations
Diagrams
Trade-offs
Real World Examples
Reliable
Cost Efficiera
Concepts
Client
CDN
Load
Balancer
Object Storage
(S3)
300 Interview Questions
Detailed Answers
System Design Diagrams
Real World Examples
scaling & Trade Offs
Design Framework
Tips for Interviews
•sö-z-e
Application
Servers
Message Queue
(Kafka)
Client
Load Balancer
11
Cache
(Redis)
Microservices
Requirements
Capacity Estimation
Level Design
Database Design
U API Design
Scalability
Trade- offs
Monitoring
Real World Examples
Database
(PostgreSQL / MySQL)
Monitorin
(Prometheus + rafana)
Scalability
Distributed Systems
Databases
Caching
Messaging Queues
Microser
Securit
0b
Servabilit
Y
1
uber

### Slide 02 (02.jpg)
• QI.
Q2.
Q3.
Q4.
Q5.
• Q6.
• Q9.
QIO.
Qli.
Q12.
Q13.
S stem Desi n Fundamentals (Ql- Q15)
What is system design .
System design Is the process of designing a scalable, reliable, efficient and maintainable
system to meet specific functional and non-functional requirements.
What are functional requirements ?
Functional requirements define what the system should do, i.e.,
the features and
functionalities (e.g., user registration, search, payment).
What are non-functional requirements ?
Non-functional re uirements define how [he system should perform, such as scalabllity,
availability, reliability, security, latency and throughput.
What is scalability ?
is the Of a system to handle an amount Of user load or
data by adding resources, wdhout degrading performance.
Vertical vs Horizontal scaling
Feature
Definition
Exam le
Cost
Limitations
use case
(Scale U )
Vertical Scalin
Increase resources of a le server
More cpu, RAM, SSD
Ex ensive (hardware limits)
Limited b hardware
Small to medium systems
(Scale Out)
Horizontal Sca
Add more servers to distrLbute load
Add multi le machines
More cost efficient
More complex (data
Large scale systems
What is availability ?
codedsoul_05
Availabillty is the measure of time a system Is up and running and accessible to users.
It is often measured in percentage, e.g., 99.9% availability.
What is reliability ?
Reliability is the abllity of a system to perform its intended functions correctly
over a period of åme without failures.
What is fault tolerance ?
Fault tolerance is the abdity of a s stem to continue operatlng even if some components
fail, usually through redundancy and ailover mechanisms.
What is latency .
Latency is the time taken for a request to travel from the cllent to the server and
get a response, usually measured in milliseconds (ms)
What is throughput ?
Throughput is the number of requests or operations a system can handle per second,
usually measured in requests per second (RPS) or transactions per second (T PS).
What is a bottleneck ?
A bottleneck is a component in the system that limits the overall performance because
cannot handle more load, causing increased latency or reduced throughput.
What is a single point of failure (SPOF) ?
A single point of failure Is a component whose failure can bring
It should be identified and eliminated to improve
What is redundancy ?
Redundancy means having duplLcate components or resources (e.g.
databases, or network links) to ensure high availability and fault
down the entire system.
multiple servers,
tolerance.

### Slide 03 (03.jpg)
Q16.
Q17.
Q18.
Q19.
Q20.
021.
022.
023.
024.
Q25.
026
Q27.
Q28.
Q29.
Scalablllty and Performance (Q16 - Q30)
What is scalability ?
Scalability is the Of a system to handle increasing load by resources
without degrading per mance.
Types of ?
Vertical scaling scale up) : Increase Ehe resources of a single server (CPU, RAM, etc.)
Horizontal scaång (scale out) : Add more servers to distribute the load
Vertical scali vs Horizontal scali
Feature
A roach
Cost
Llrnlt
Downåme
use case
Vertical Scalin (Scale U )
Increase server resources
Ex enslve
Limited b hardware
usuall re uires downtime
small to medium s stems
Horizontal Scalin (Scale Out)
Add more servers
More cost
can scale [0 e s stems
Can be done with rnlnirnal downtime
Lar e scale s sterns
What is load and how is measured ?
Loud Ls the amount of work a system has to handle, usually measured In requests per second
(RPS), transactions per second (T PS), CPI_I usage, memory usage and network traffic.
What is throughput ?
Throughput Is the number of requests or operations a system Can handle per second
It Ls measured Ln RPS or TPS
What is latency ?
Latency is the time taken for a request Eo travel from the client to the server and get response.
It usually measured milllseconds (ms)
What is response time
Response Elme Is the total Elme Eaken from when a request Ls sent by the client to when
the complete response is recelved
How can we improve system performance
1. use caching
2 . Optimize database queries
3. Use load balanclng
4. Reduce network latency
What is a bottleneck ?
5. Use CDN for stahc content
6 use asynchronous processing
7 Scale horizontally
8 Profile and remove bottlenecks
A bottleneck is ct component the system the Overall performance because it
cannot handle more load, causlrL3 increased latency or reduced throughput
How do you Identify a bottleneck ?
By mon±orins metrics like CPU usage, memory usage, dlsk 1/0, network latency and database
query Eime to find the component with the hLghesE resource usage or slowest response time
What is a CDN and how does improve performance ?
A CDN (Content Dellvery Network) a network of servers distributed across dlfferent locations
to serve stahc content (images, videos, CSS, JS) from [he nearest server, reducing latency
and improving load time.
What is caching how does help ?
Cachlng stores frequently accessed data a fast stora e layer (Ilke Redis or In-memory cache)
so that future requests can be served quickly, reduclng atabase load and improvLng response time
Which data is suitable for caching
Frequently accessed and less frequently chan data
Examples: user profiles, product details, con isurahort data, stahc pages
How does asynchronous processing improve performance .
Asynchronous processing (IISins message queues like Kafka, RabbitMQ, SQS) offloads Eme
consumlng tasks Eo background workers, so the main application can respond clulckly

### Slide 04 (04.jpg)
031.
Q32.
033.
Q34.
035.
Q36.
037.
Q38.
Q39.
Q40.
Q41.
042.
Q43.
Q 44.
Availability, Reliability and Fault Tolerance (Q31-Q45)
What is availability ?
AvailablltEy Is Ehe percenEase of hme system is u und accessible Eo users.
IE is usually measured as percentage, e.g.,
99.9% availability
Reliability is the ability of a sysEem to perform Its intended functions correcEly
over period of Ilme without fallures
Difference between avall(1btlLt and reliabilit ?
As ect
Me
Metsured b
Focus
Exam le
Availabllit
S stern is u and accessible
U hme ercenta e (e.
, 99.9%)
Mlnlmize downtime
redundant servers
usi
Rellcbilit
S stern erforms correctl over 1 Ime
Mean Tlme Between Failures (MTBF)
Minimize fadures
usin h- ualit hardware and software
What is fault tolerance
Faull tolerance Is the of a system to conhnue operating even if some components fad.
It is achleved through redundancy, repllcahon and automatlc fallover mechanisms.
What Ls h availability (HA) ?
High availabll[ means deslyning a system with rnlnimal downtime by uslng redundant
components, au ornahc failover and health checks.
What is the difference between failover and fallback ?
Fadover automuhcall switches traffic Io a backup sysEem when the primary sysEem fails.
Fallback is a grace ILI degradation mechanLsm where the system provides lirnlted funcEIonallEy
Lnstead of complete fallure.
codedsoul 05
What Is redundancy ?
Redundancy means havi dupllcate components or resources ( e.g.
servers, databases, network links)
Io ensure high availabüy and fault tolerance.
What are common redundancy strategies ?
1. Active-active de loyment
3 Database replication
4. Mulli-region deployment
What is single point of failure (SPOF) ?
5
6
7
8
Redundant network links
Load balancers
Automated fallover
Backup and disaster recovery
A slngle point of failure is component whose failure can bring down the enhre system,
SPOFs should be Idenhfied and ehrninated by using redundancy
How to remove single points of failure
use redundant components, dis[ribute load, repllcate and deploy across mulhple
availablllhd zones or redtons
Active-active vs Active- assLve de Io ment ?
Feature
Servers
Cosi
Fallover time
use case
All servers handle traffic
her
No downhme (auEomaEic)
Hi h availabllLE
La e scale s stems
Standb server handles traffic
Lower
some downåme durln fadover
Small to medlum s sterns
What Ls dLscster recovery (DR) ?
Disaster recovery is the process of restoring systems and dala after major fadure or disaster
(e.g., center
involves regular backups, replication and recovery plans,
What MTBF and MTTR ?
MTBF (Mean Time BeEween Failures) Is the average time beEween Ewo fadures.
MT TR (Mean Time To Repair) is the average ume to recover from a fallure
What Is a health check ?

### Slide 05 (05.jpg)
Q46.
Q47.
Q48.
Q49.
050.
Q51.
Q52.
053.
Q54.
Q55.
Q56.
Q57.
Q58.
059.
Load Balancing and Reverse Proxies (Q46 -Q60)
What Ls load balancing
Load balancin Is Ehe rocess of dis[ribuhng client reques[s across multiple servers
ensure reliability and performance.
Why do we need load balancing
1. Distribute traffic across servers
resource
2. Prevent any single server from being overloaded
Reduce Latency
6
7. Support rolltng deployments and maintenance
3. Improve availability and fault [olerance
4. Enable horizontal scaling
Types of load balancers
l. Hardware load balancer (e.g., F 5, CLErix)
2. Software load balancer (e.g., N Inx, HAProxy)
3. Cloud load balancer (e.g., AWS PLB, GCP Load Balancer, Azure Load Balancer)
La er 4 vs La er 7 load balancin ?
Feature
Works on
Routing based on
Performance
use Case
La er 4 (Transport L er)
IP and Port (TCP/UDP)
IP address and ort
Faster
General traffic, hi h erformance
La er 7 (A plication La er)
HTTP/HTTPS (A Data)
Headers, cookies, uRL, content
Slower more rocess(n )
Content based rou[ln , advanced rout'
Is reverse proxy
A reverse proxy Is a server that front Of backend servers and forwards client requests [0 the
appropriate server. It hdes Ehe backend servers from [he client and can also provide security,
caclün9, load balancing and SSL Eerrnlnation.
Load balancer vs Reverse rox
Feature
Main ur ose
Works
Functions
Exam le
Load Balancer
DisEribuEe traffic across servers
Layer 4 or Layer 7
Load distribution, health checks
N lnx (as LB), H,AProx , ELB
What are common load balancing algorithms ?
l. Round Robin
2. Least Connecåons
4. Weighted Round Robin 5. Least Response Time
What is round robin load balancing ?
Reverse Prox
Forward re uesEs and rovde additional features
Layer 7 (mostly)
Load balunclng, caching, securlty, termination
rox ) , A ache
N inx as reverse
3. IP Hash
6. Random
RequesEs are distributed Io servers in a sequential order. Each server gets an equal number of requests.
What Ls least connections load balancing ?
The server with the least number of achve connections is chosen to handle Che new request.
What is session affinity (sticky sessions) ?
Sessü)n affinity ensures that chent's requests are always routed to the same server based on a
sesslon ID (e.g., cookie or IP hash). It Is used when servers store user session memory,
How does a load balancer know if a server Is healthy ?
It uses heulEh checks to periodically send requests Eo the server (e.g., HTTP piny, TCP check) and
marks {he server as healthy or unhealthy based on {he response.
What Is SSL terminahon ?
SSL termination Is the process of decrypElns HTTPS traffic the load balancer or reverse proxy
so backend servers receive HTTP
What is a CDN and how does work with a load balancer
A CDN (content Dehvery Network) serves static content from edge servers close Io users, reducing
Latency. IE can work with a load balancer to distrlbute dynamic requests Co backend servers.
What are the benefits of ustnq a reverse proxy

### Slide 06 (06.jpg)
Q61.
062.
Q63.
Q65.
067.
Q68.
069.
Q70.
Q71.
072.
Q73.
Caching and Cache Strategles (Q61- Q 75)
What is caching ?
Cackünq is the process of storing frequentlt accessed data In a fush shorage layer (cache)
so fuEure requests can be served
database load improving response
Why do we need caching ?
Reduce daE1base load
2
Improve response time and latency
3. Handle high read {rufflc
What are the types of caching ?
In-memory cache (e.g., Redis, Memcached)
2 DistribuEed cache
3. Application level c ache
Cache vs Database com arison
4
5
6
4.
5
6
Improve overall s stem performance
Beder resource ilizaEion
Support
Browser cache
CDN cache
Database query cache
Feature
Pur ose
Stora e e
S eed
Data ersistence
Use case
Cache (e. . , Redis)
S eed access
In-memor
Ver fast ( microseconds)
(can be evicted)
Ten Orar
Frequent accessed data
Database (e. M SQL, Post reSQL)
Permanenl stora e
DIsk based
Slower (milligsconds)
Permanent
All ap licahort data
are common caching strategies ?
Cache Aslde (Lazy Loading)
2. Read Through Cache
3. Write Through Cache
Explain Cache Aside strategy
4 WrtEe Back ( Wrde Behind)
5 Refresh Ahead
6 Distributed Caching
codedsoul 05
In Cache Aslde, the plication irsE checks Ehe cache. If data is not found, felches from Ehe
database, stores it irt he cache and Chen reburns to Che user.
Explain Read Through strategy
In Read T hrouqh, the application s reads from the cache. If Ehe data is not. present,
Ehe cache Itselfv fetches from Ehe database, stores and returns it.
Explain Write Through strategy
In Write Through, data Is written Eo both cache and database at Ehe same Elme, ensuring
consistency but hL3her write latency,
Explain Write Back (Wrde Behind) strategy
In Write Back, Is f Irsl written Io Ehe cache and later asynchronousl written to the database.
provldes faster wrdes but risks loss cache before the is written 10 [he database,
Cache eviction olicLes
Polic
L RIJ ( Least Recent Used)
LFU (Least Fre uenEl Used)
FIFO (First In First out)
Random
TTL (Time TO Live)
What is cache invalidation ?
Removes
Removes
Removes
Removes
Removes
Descri hon
least recentl accessed
Ehe least fre uenEl accessed data
Ehe oldest
random entries
after specific time
Cache invalidation is the process of removing or updating stale data from Ehe cache Io ensure
that users always gel the latest
What are cache consistency strategies
l. TTL based expiration
Event based invalidation (e.g., after data update)
2.
3. Cache versioning
What is a cache stampede problem
4. through strategy
5. Manual invalidahon
Refresh ahead
6
Cache stampede happens when a Large number Of try to access a key has just expired,
causlng a sudden load on the daEabase
Solution: Use locking, request coalesclng or refresh ahead.

### Slide 07 (07.jpg)
Q76.
Q77.
Q78,
Q79
Q80.
Q81.
Q83.
(285.
Q86.
Q87.
Q88.
Database Fundamentals and Selechon (Q 76 — Q 90)
What is a database ?
A database Is an or anized collection of can be easily stored, accessed,
managed and updated 11 allows efficient and retrieval.
What is DBMS ?
A Database Management System (DBMS) is software Kelps Eo create, manage and
interact with databases. Examples: MySQL, PostgreSQL,
What are the types Of databases ?
Relational (SQL)
2. NoSQL Database (Non-relahonal)
3.
In-memory Database
SQL vs NoSQL com arison .
4
5
6
Feature
Data model
Schema
Scalül
Transactions
Exam Les
SQL (Relational)
Tables
Fixed schema
Veråcal scall
SEron ACID su or-E
M SQL, Post reSQL
MongoDB, Oracle,
Graph
T Ime Series Database
Object Oriented Database
NoSQL (Nort-relational)
Ke -Value, Document, Column, Gra h
Flexible schema
HorczonEal scalin
Often eventual consisEenc
Mon ODB, Cassandra, Rechs
What is a relational database ?
A stores predefined schema relationships
beEweer1 tables lb uses SQL for Example: MySQL, PostgreSQL.
What a NoSQL database ?
A NoSQL database is a des19ned LO handle large amounts Of
unstructured or semi-structured Example: MonsoDB, Cassandra,
When to use SQL and when to use NoSQL ?
Use SQL when
Duta Ls structured
Complex aeries and •oins are needed
Stron consls[enc Is re uired
Transachons are 1m orEanE
What are ACID properties ?
Use NoSQL when
Data is unstructured or semi-structured
Hi h scalability and lar e data volume
Flexd)le schema Is needed
Ra id develo ment and h' h write load
I Atomicity
2 Consistency
Isolation
3
4 Durability
All or nothing
Data remains in valid state
Transactions do not interfere each other
Committed data is permanenEly stored
What Is CAP theorem ?
In distributed system, Ls not posslble Eo achieve all three properties simultaneously.
We can only aclüeve two Out Of three: Consistency, Partlåon Tolerance.
Ex lain different NoSQL es with exam les.
Key - Value
Document
Column Furni
Gra h
What is an index ?
Descri
Shores data as ke -value türs
stores as JSON documents
Stores data in columrus
SEores data as nodes and ed es
Exam les
Redis, D namoDB
Mon ODB, CouchDB
Cassandra, HBase
Ne04', Amazon Ne Eune
An index is data structure thab improves Ehe speed of daha retrieval operahons
by allowlng faster search on columns.
What are the types Of indexes ?
primary Index
2 IJrüque Index
3. CornposiEe Index
What is normalization ?
Full Text Index
4.
Hash Index
5.
6. Bitmap Index
Normallztltlort the process Of orgarüzlng database 10 reduce redundancy
and improve is divided into normal forms (INF, 2NF, 3NF, etc)
What is denormalizahon ?
Denormalization is ERe process of inkenåonally addln3 redundancy in a database Io improve

### Slide 08 (08.jpg)
Q91.
Q92.
Q93.
094.
095.
Q96.
(297.
(298.
(299.
QIOO.
QIOI.
0102.
Q103.
Q104.
and Parhhorüng (Q 91 — Q 105)
What is sharding ?
is Eechnlque of horizontally a database Into smaller, independenE
purls called shards. Each shard stores a subset of Ehe data cund can be hosted on dlfferenE servers.
Why do we need ?
1. Handle large amounts of data
Improve read and wrlEe performance
2.
3 Distribute across multiple servers
Shardi vs Re Licahon
4
5
6
Enable horizontal
Avold single point of fadure
support traffic
Pur ose
dlsErLbuhon
Main beneflE
Exam le
Horizontal data s
ParhEioned across rnulh le servers
ScalabLl± and erformance
User based shards
for h' h availabilit
Data co
Same data on multi le servers
Fault tolerance and h' h avadabilit
Prlrnar and read re Ilcas
Partitioning is the process of dlvldln a lar e [able LnEo smaller, more manageable pieces
rows or verhcal (columns)
called partitions. IL can be horizont
Partitioning vs Sharding
Feature
Sco e
Pur ose
1m lemeråahon
Corn [exit.
Use case
Part ilio
T ictll within a sln le dahabase
Mana e lar e Eubles
L [cal cmÅsLon
Lower
Lar e Etlble o Eirnizahon
Across rnulE• le databases or servers
Scale lar e datasets
Ph sical Chvlsion
her
H' h scale chsErLbuEed s sEems
Types of partitioning ?
HorlzonEul parhEiorüng (row based)
2. VerElcal partiåonLns (column based)
Range parhElonirt3 (based on value range)
3.
Types of sharding ?
Ranse based
2
Hash based sharding
3 , l) IrecE0ry based
Range based sharding ?
Data Is chvlded into ranges based on a
1001-2000 Shard 2
Hash based shardins
A hash function Ls applied on shard
provides even
Directory based sharding ?
4,
5
6,
4
5.
6
Hash partitioning (based on hash of key)
partitioning (based on predefined values)
ComposLEe parEihonLng (cornbLnaEion of methods)
based
shard
key Eo
A separate dLrectory servLce or lookup Is
What is a shard key ?
key. Example: User IDs 1—1000 on Shard l,
deEernüne which shard store
used 10 keep track Of shard stores whlch data,
A shard key is field Or of fields used 10 determlne shard will store particular record,
should be chosen carefully to ensure evert dlstrlbdion and avoid hotspots
How 10 choose a good shard keg ?
Should have h cardLnuliE
Should be
2.
3. Avold frequenELy changing values
What Is skew ?
4. Should mabch query paEEerns
5. Avoid Causln3 hotspoEs
6
Keep slrnple
Data skew happens when some shards receive sisnlficanEly more data or traffic [hart others,
leading Eo uneven load performance Issues.
How 10 handle data skew ?
l. Choose (1 betcer shard k ey
2, Use Rashlns
3. Monitor distribution and rebalance
4
5
6
hot shards
Use adaptive
Combine rnulELpLe kegs

### Slide 09 (09.jpg)
Q106.
Q107.
Q108.
Q109.
0110.
Qill.
Qli2.
Qli3.
Qli4.
Qli5.
0116.
Qi17.
Qli8.
Qli9.
Replication and Conslstency (Q 106 — QI 20)
Replicahon Is the process OF maintaining multiple Coples of the sarne across dlfferenE servers
or centers Eo improve availabdLEy, reliabllLEy and read performance.
Why do we need replicahon
High avadabilåy
Faull tolerance
2.
Befter read performance
3
Types of replication ?
Synchronous replication
2. replication
Seml-synchronous repllcaåon
3.
'P
S nchronous vs As nchronous re
4
5
6
5,
6
Disas&r recover
Handle high
Reduce lutency by serving users fron neares€ reglon
MaQer slave replicaEion
Mulh-region repllcahon
Feature
verde
Latenc
Consistenc
Use case
Master slave vs
Feature
Wrde 0
com
Conflict handlin
Use case
Mulh
S nchronous
Wails for all re hcas Eo acknowled e
her
stro
cons(sEenc
Financial s stems, crLEical data
mcster re licahon ?
Master Slave
master
Lower
NOE re uired
MOSE common, sun le s
As nchronous
Does not wad for re Licas
Lower
Eventual. consistenc
Scalable s sterns, h' h thro hpul
Mulh Master
le servers
her
Global s hi h wrlte
What Is read replica ?
A read reptca Ls cop of the prlrnury cluEubuse used Io handle read queries. helps Io reduce
load on Ehe primary improves read
Is wrtte replication ?
Is delay between write on the is
on the repllca. can happen asynchronous replication.
How Eo handle replicuhon ?
1. Use read after wrLEe on primary for crihcal 4. Use consiQer,l read from primary when needed
2, Use sernl-synchronous replication
3. Monitor replication lag
What is data conscstency
Show user friendly messages for recent updates
6. Use versioning or limesEamps Eo handle s{ale data
ensures replicms have same a given
Types Of consistency models ?
I SErong consistency
2. Eventual consistency
3 _ Causal consisEency
Strong vs Eventual consistency
4
5,
6.
Feature
Data vCsIbdiE
Conslstenc
Lalertc
Use case
Stron CortsisEenc
Immedülle across re Ilcas
Alwa s
, FinancLaL s
Read your writes conslstency
M Or10E0r11c reads
Monohonlc writes
Eventual CortsisEenc
M take Sorne I Lrne
Eventuml consis&nt
Lower
soclaL medla, nohftcahons, anal tics
Is quorum systems
A uorurn Is minimum number OF nodes musk agree on a read or write operahon Eo conslder successful.
It kelps and fault
What Ls eventual consLsEenc
EvenEual conslsEency means i no new updates are made, all replicas wtll eventually
How to achieve strong consistency
Use synchronous replicaåon
Use sinqle leader
4
have Ehe same daEa.
for wråes

### Slide 10 (10.jpg)
Q121.
Q122.
Q123.
QIN.
Q125.
Q126
Q127.
Q128.
Q129
Q130.
Q131
Q132.
0133.
Q134.
CAP Theorem and Dlstrlbuted Systems (Q 121 —Q 135)
What is CAP theorem .
CAP Eheorem slates In a dlstributed system, is nol posslble Eo uchLeve all three guarar,Eees
sLmullaneousLy We can only achieve any two oub of three: ConstsEency, Availability and Par-billon Tolerance.
Explain the three components of CAP Eheorem.
l. ConsisEency — All nodes see Ehe sarne daEct Ehe same hme.
— Every retuesE recelves a response success or Fadure).
2. AvailablliE
Parl-ilion olerance — SysEem conbnues [o work even Ehere is a neEwork parhhon.
3.
Why can't we achieve all three at the same tine
During tl network we have EO choose between cortsis[ency IF we For
nodes Io sync (consistenc
, some re uesEs may (availubdåy), and we serve requesEs (availabildy),
Ehe data may be inconsts ent (consts ency)
CAP theorem trade Offs exam les.
S stem
CP
CA
ConslsEenc
Yes
Yes
AvalLubilLt
No
Yes
Yes
ParhEion Tolerance
Yes
Yes
Ex le
HBase, Mon ODB (conf' ur-able)
Cassandra, D narnoDB, Rlak
Sin le node database (not distributed)
What is network parhhon
A network occurs when a. group of nodes in
nnother group Of nodes due 10 neEwork failures or delays,
How does a s stem behave duri a arhhon ?
If we choose
Sone requests rna fad or timeout
remcüns consistent
Exam let HBase, ZooKee er
What are real world sustems for each model ?
dlsEribuLed system cannot communicate
If we choose
All
Data ma become inconsisåmt
Exum [e: Cassandra, D namoDB
— HBase, (strong conslslency mode), ZooKeeper
2 AP — Cassandra, DynamoDB, CouchDB
3. CA — ( sutgle node), PostgreSQL node)
codedsoul_05
What Is eventual consLstency
Even[ual consistenc means if no new updates ore made, all nodes will have same
is y used in like DynamoDB Cassandra,
consistenc vs Eventual consistenc ?
Stro Consistenc
All nodes have Ehe same data ImmedQIEe
Hi her latenc
used CP s stems
Exum lei HBase, S unner
is System ?
A system is a collectlon
a system Io users, appearing
What are the key challenges in
Network failures
2 Node failures
3 , Data consistency
What is dlslributed consensus
A consensus algorithnt helps rnulhple
of fallures. Examples: Raft, Paxos.
Raft vs Paxos (basic difference)
Eventual Consistenc
Nodes will have Ehe same data eventuall
Lower LaEenc
used Ln AP s sterns
Exam [e. Cassandra, l) namoDB
Of computers (nodes) work 10 provide
as a unfled whole.
distributed systems
and partial
5. Clock synchronization
6. Handllns parhhons and recovery
alsoråhm ?
nodes asree on a slnsle value or stake even in the presence
Both are consensus akorlthrns. Raft is simpler und easier to understand, whlle Paxos is more cornplex
more flexible, Ra Is commonly used modern sysEems eEcd and Consul.
What Is quorum distributed s seems

### Slide 11 (11.jpg)
Q136.
Q137.
Q138
Q139.
0140.
0141.
0142.
Q143.
(2144.
Q145.
Q147.
Q148.
API Design, REST GraphQL (Q136- Q150)
Ls an API ?
An API (Ap IlcaElort Prosramrnlns lnEerFace) is a seb of rules and probocols allows
each Other.
Why do we need APIs ?
l. Allow dLffererLE sysEems [o cornrnunicaEe
Enable reusabiliE OF services
2.
Separate fromke and backend
3
What are the pes of APIs ?
Public APIs
en Eo everyone
PrivaEe APIs (fnEernal use only)
2
Partner APIs (Shared with specific parEners)
3
4.
5.
6.
REST vs Gru hQL ?
F eat ure
ArchdecEure
felc
Over-fetc
Under-fåchL
Cnciün
Use case
REST
le endpoLnEs
axed struceure
Conunon
Common
Eas (HTTP caclü
Sim le CRUD, widel
Improve scalabil&.y
Support rnulåple ctenEs (web, nobde, third party)
Enable development
Sin le end
Client as s for exac[
Reduced
Reduced
More com lex
Corn lex re uirernenEs
What are HTTP methods in REST ?
GET
POST
PUT
PATCH
DELETE
Refrieve
Create new resource
I.J date enhre resource
Update paråal data
Remove u resource
WhuE Is a REST API ?
REST (Representational Transfer) IS art
standard HTTP cornmunlcation
What are Che key principles of REST ?
codedsoul_05
archdecbural style for buildLng APIs uslng
resource bused URLs.
ShlEeLess
Cllen[ server archdeccure
Resource based URLs
3.
Use of standard HTTP methods
4.
What is GraphQL ?
GraphQl_ Is query for APIs
endpoint _
Key concepts Ln GraphQL ?
Schema — Defines [he structure
Deftnes data Eypes
- Read data
3.
Query
REST API le.
GET /api/users/l
allows
6.
7.
4
6
GraphQL
query {
RepresenEaEions (JSON, XML)
Cacheable responses
Layered system
Unform inEerface
request exacEly need
MuEahon — ModIF1d data
Febch dahl
Resolver —
Subscriphon —
Real Eune upda[es
example.
Response :
name
email" :
"nlkhil@example.corn
When to use REST vS Gra hQL ?
Use REST when
st CRUD
Beuer cach• needed
Inkegrahons
WLde su orEed and easLer Eo ' lernenE
API versioning us Ehe practice of maintaining
compatibllilg when makin changes
Common do
mulhple
user ad: l) {
name
email
Use
hQL When
Com lex flexible re LirernenEs
DiFFerenE chenEs need
Mobile a s LLmLCed bandwLdEh
You wanE ko avod and under-Feec
versions of an API Eo ensure backward

### Slide 12 (12.jpg)
0151.
Q152.
Q153.
Q154.
Q155.
0156.
0157.
Q158.
Q15q,
0160.
Q161.
Q162.
0163.
Q164.
Message Queues and Event-Driven Archilecture (Q151- Q165)
What is message queue
A message queue Is a communication mechanism Ehat allows ALF Ferent services [o send and recewe
messages asynchronously. decouples Ehe sender and receiver, enabling reliable and scalable sysLems.
Why do we use message queues .
Decouple servLces
2. Handle traffic spikes
3 Improve r
Messa e ueue vs Direct communication ?
4. Enable asynchronous rocessLng
Suppor€ retries and Failure handhng
5.
6 Improve scalability and responsiveness
Feature
Cou an
Communication
Failure hanÅLin_
ScaLmbdLE
Use case
DlrecE Cornrnunicahon e.
T L cou led
S nchronous
Harder
I-LrnLEed
[e, real-Cime re
, HTTP
ueshs
4,
5.
6
Messa e Queue
LoosellJ_æpLeÅ
As nchronous
reErLes and
HI hl scallble
Back round Easks, event-driven s slens
What are poh:r message queue systems ?
1. Apache a
RabbitMQ
Amazon SQS
RabbitMQ vs Kafka vs SQS ?
Google Pub/ Sub
Apache AchveMQ
Streams
Kafka
Feature
Model
Use case
Throu
PersLsEence
Ordering
Ecos stem
RabbitMQ
Queue based
Task ueues, back round
Moderate
Yes
Per queue
Wide
Obs
Lo based ub-sub
F.hrou h event stre
Ver h
Yes durable Lo
Per partition
Ver wLde
codedsou[ 05
Arnazon SQS
Queue based man ed
Serverless
licatians
Yes
Best effort (standard),
mana ed
What Is event-driven architecture
Event-driven architecture is a design paL{ern where services comrnunicaEe Otrou9h evertEs. When an event.
occurs, it. is published 10 a message broker and LrOveresleÅ services (consumers) react. 1.0 asynchronously.
Event-drlven vs Re uesE-drLven archiEecEure
Feature
Communicahon
Latenc
Scalabilå.
Use case
Re uest-driven S nchronous
DLrecE relued arv reponse
Lower
Limited
Real-Eine o erahons
Event-driven As nchronous
Publish and subscrlbe Io evenEs
Back round
her (eventual
Hi scalable
rocessln , anal Eics, microservlces
is a producer and consumer
A producer sends messages or events Eo a message queue or topic
A consumer receives and processes those messages.
What is topic Ln Kafka ?
A Eopic Is a category or channel where events are published. is dlvided Io enable
parallel processüls and throughput.
What are partitions In Kafka ?
åivlded into mulåpLe arEiEions. Each par-Khon u; an ordered, Irnmuåable Log of evenés.
A Io ic is
partitions allow Kafka Eo scale (orizoncally and process messages [n parallel.
What is at-least-once, at-most-once and exactly-once delivery ?
Message may be Lost, never dellvered Ewlce
Aé-leasb-once
Message is guaranEeed [o be delivered, ma be delivered mulhple hrnes
2.
Message is dellvered only once (requlres mechanisms)
Exactly-once
3
Is dead Leffer queue (DL_Q) ?
A dead leder ueue slores messases cannot be processed even after rnL11hple retry
helps Eo a Yze and handle Failed messages blocklns Eke main queue.
How Eo handle message failures
Refry exponential backoff
Use dead lei-Eer queue
Idempocen€ processing
3.
What is idempotency in message processing
Idempotency means processunq Ehe same nessaqe rnul[lple hrnes not chanqe Ehe result or
4,
5.
Monitor for fadures
Use acknowledsernenE mechanism
Design for exactly -once or aE-leasE-once dellvery

### Slide 13 (13.jpg)
0166.
0167.
0168.
0169.
0170.
0171.
Q172.
Q173.
0174,
0175.
Q176.
0177.
0178.
0179
Mlcroservlces crud Monoldhic ArchbcEure (Q 166 —Q 180)
WhaE Ls a monolithic architecture ?
A archibectt_Lre Is Slagle, uraFied application where all cornponenEs IJI, business
and daEabase access are builE deployed €03eEher as one
What Is microservices architecEure
A mLcroservlces archi.EecEure is an approach where an applicahort Is broken inEo small, Independenl servLces
LhaE can be developed, deployed and scaled separately
Monolithic vs Microser•-nces
F euture
Archå„ecLure
De Io nerd
Technolog slack
Develo s eed
FaulE
Use case
Monolithic
le codebase
De
Scale whole
le Eecknolo
Slower as ro-ecb
rows
One failure can br- down entire a
Small medlum licuEiorus
Microservices
Mull' le inde ended servLces
De log each service seraEeL
Scale servlces
Di/ Feren[ [echnolosles allowed
Fast-er and [ecrus
Failures are ßolal.ed [o sln le service
Lar e , corn Lex scalable [cahons
When use monolithic architecture ?
Small [o medium slzed applLcahons
2, Slrnple buslness requü•ernenbs
learn
3
When Io use rnlcroservlces architecture
Large and conplex applicahons
1.
Independent growlng Learns
2
3.
Need f.o scale speciftc parcs OF [Ke applicahon
are advantages Of microservices ?
Independen\. deploymenE
Beåer scalabillEtJ
Technology
3.
codedsoul_05
WhCLE cre disadvantages Of nicroservuces ?
Increased cornplexiE.LJ
2. More irlFrasEructure and moniü)rlng
3.
Network latency between servlces
4
5
6
4.
5.
6.
4.
6,
4.
5.
6.
are Ehe advantages of monolithic archiEecEure ?
Sinple [0 develop and deploy
Easler Leshns and debugging
Lower operahonal cornplex&y
3.
4.
5.
6.
are the disadvantages Of architecture ?
Hard Eo scale speclflc cornponenEs
Longer deployment
3.
Technology slack is
4
5.
6.
How do nicroservices cornnunLcde wilh each other ?
Synchronous communication (e.g., REST, 3RPC)
4
2. Asynchronous cornrnunicahon (e.g., message queues) 5.
Service dlscovery For service Instances
3
6
is API
F ask. development
Lower operational cornplexå
When requlrernen s are low
Different technology requLremenEs
IsoLaåon
Conhnuous depyoyrnen[ and fader releases
Faull Isol(1Eion
Fader development, wibh rnulåple leans
Easler Eo malnbaLn and update
Distributed due-a management
More cornplex EesEing
Higher operablonal cost
Becker perfornance (low Latency)
Shared code and resources
Suitable for small Learns and projects
One failure can affect enhre application
Becomes cornplex as grows
Slower developrnenE large [earns
API gak.eway for exEernaL access
Load balancing beEween service inslances
Using event driven archlEecEure
An API sateway as single entry point For all. requestx routes reqLLesEs to the approprlate
microservices, handles authentication, rale and other cross culling concerns.
What is service discovery
Servuce discovery Is a mechanlsrn to aulornahcally find and conned Eo service LnsEances a dynunüc
envLronrnenE where services cart be added or removed
Monolith Eo microservices rrügrahon strabegies ?
SEransler PIELern GncremenEal mLsrahon)
Decompose by busness
3, Decompose by subdomain
What are common challenges microservices ?
l, DIsErlbuEed data mana emenl
Network
2_
3. Mondorins observability
4.
5.
6
4,
5.
6.
SEark. wdK irnpacE services
Use anti corruphort layer
MfraEe data carefully and gradually
deployment and versioning
MalnEaLnins consistency
Increased operaåonal and LnFrasErucEure cosL

### Slide 14 (14.jpg)
Q181.
Q182.
Q183.
Q184.
Q185.
Q186.
Q187.
Q188.
0189.
Q190.
Q191.
Q192.
Q193.
0194.
Object Storage, CDN and File SysEens (Q181 —QI 95)
Is object storage
Objed storage is a pe of sEora e s sEem Eha\. séores dala as objecbs InsEead of Fles or blocks.
Each object conlains EYhe data, me ada?a and a unique ID, and is accessed vLa an API (e.g., HTTP).
How Is 0b shor e differenE from file stor e block sto
FeaEure
Data unt
StrucEure
Access method
Use case
Exam le
0b •ect Slor e
with
HTTP API
Unshruc&ured
hLy scalable
Amazon S3,G le Cloud SEO e
File Stora
File
HlerarchLcal direcEorLes
File s NFS/SMB
Shared file access
Modercde
NFS, +18, EFS
Block Skor e
Block
Raw blocks
Adached F.o server
Dahlbases, VMS
Lo server
EBS, SAN
What are cornrnon use cases of object storage ?
SEorir.9 Lma es, vdeos and mediu Files
Backups
er recover
Data lakes and big data ana glics
What is CDN (Content Delivery NeEwork) ?
A CDN Ls [1 globally distributed network OF servers
Lmproving Ehe speed and relLabLLåg of conlenb delivery.
How does CDN work ?
User requests conhen{ (e. ., Image, video, JS file)
DNS routes Che requesE Ehe neared CDN server
CDN server serves Ehe cached conEenb
cache
4
5.
6.
CDN vs Or' Server
Feature
Concerti,
Latent?!
Load handlin
Use case
Exam Le
Whal Ls file syslern ?
CDN
Mulli le edge locutions
Cached sbaElc conienE
Lower
Handles hi h Iraffic
des Images, videos, JS, CSS
Cloudflare, Akurna[, AWS CloudFront
Seahc hosh
ML dabase[s and arhFacCs
Archlvul Qarase (cold
contenb closer users, reducing Latency and
[f not cached, feéckes Fron or191n server
CDN caches [he concenb For FuEure retEuesCs
Reduces Idency and load on orLgin server
Server
Sin Le Or locations
source of content.
Higher
Can be overloaded
D nanüc content, (lulu, APIs
Your web server e. N ink,
A file sysEem method used by an operating syåem Io or anLze, slore and manage Files on tl storage device.
IL defines how daEu is shored, rebrleved and organized in direc orLes.
Types of fde systems ?
Local (e + exi4, NTFS, APES)
2. Network f Ile sysEerns (e, . , NFS, s MB)
DLsfrLbuEed File systems e.g., HDFS, Google File Systern)
3.
Local vs Network vs file s sLem
Feature
Locaåan
Access
Scalubllik
Faulk- Eolerunce
use case
Exam le
Local File S dern
SLn le machLne
Loccl
LimiEed
Low
Personal s stems
NTFS
Network ale S stem
Mull le machines over ndwork
Remde via network
Moderate
Modera{e
Shared files in nebwork
NFS, SMB
[hsErlbuEed File S stem
[e rudes
Global, across clusber
h sculuble
H' re [talion
ducti, lar e scale s slems
HDFS, Ce K, GFS
How does cachinq work In CDN ?
Conbené is cacied edge servers based on cache policies (T T L)
2, When a user requests the same concenE, is served From Ehe edge server
3. Cache Is refreshed when contenc expires or is invalldaEed
How Io handle cache in CDN ?
Use versloned file names (e.g., app.v2.js)
Set appropriate cache TTL
3. Manually purge cache when conbene updales
is edge computing In CDN ?
Use cache headers (e,s., no-cache,
Use cordenl hashinq
5
Use CDNs with LnsianE purge supporl (e.g., Cloudflare)
6.
Edge corrtpuhns neans processlns or serving content closer to Lhe user the edge server of the origin server,
reducing Lc1Eency and Improvütg per?orrnance.
Wha[ Ls mulELparE upload In object storage
MulQpark- upload allows lar9e files Eo be srnaller parEs and uploaded In parallel, which improves
upload speed and reliabillhy. is commonly used In servlces like Amazon S3.
How Io secure objecE storage ?

### Slide 15 (15.jpg)
0196.
0197.
Q198.
0199.
Q200.
Q201.
Q202.
Q203.
Q204.
Q205.
0206.
Q207.
Q208.
Q209.
Aulhenhcahon, Authorlzahon and Securdy (Q196 — Q210)
Ls auEhenELcahon
Auk-henhcaåort is Ehe process of verifying {he Idenhéld of '1 user, devlce or service. IL answers
Ehe question "Who are you ? " using credenåals like pcsswords, OT P, biomeErics, Eokens, eec.
is authorization ?
Authorization Is the process of debermlnins what an auEheråicaEed user Is allowed Eo do.
answers the quesEion "What are you allowed Eo do ? " based on roles, perrusslons and policles.
AuEhenhcahon vs AuthorLzaELon ?
FeaEure
Purpose
Queshon
Happens
Exam le
AuEhenEicahon
Verlfy
Who are ou .
Before authorlzalion
Credentials assword, {oken, blomeErLc
Lo in ssword
AuEKorLzation
Control access
can _æou do?
After authenlicaEion
Roles ,
Accesso admin dashboard
Common authentication methods ?
Password based aulhenhcahon
2. Malu-factor uuEhenhcaCion (MFA)
()AIÆh and OpenID Connect (social login)
3.
Whak is sesslon and how does work ?
uuEhenEicahon (fingerprinE, face d)
4.
5. API ke auhhenhcahon (for servlces)
Token ased auEhenhcaEion (JWT, session tokens)
6.
A sess'on Is a way user's state ort the server. After Io In, server a session (stored In memory
or dabubase) and sends sessLon ID Eo clienb (usually In a cookLe The client sends sessü)n 11) with each request.
What Ls (1 token and how does work ?
A Eoken is self-conémned piece of daül (usually JWT) Ehab conla(ns user inforrnaåon and Is signed by EKe server.
The client sends this token Ehe Aubhorizuhon header with each requesb. The server verffies the token's signaEure.
Session based vS Token based ?
Feature
ffor•agg_
Stale
ScalablliQå—
SecurLE
Use case
Session based
Session stored on server
Harder needs shared session slorg)
More secure can Invalidate server side
Tradiåonal web a s
Token based JWT
Token stored an cued
Sl.uteless
Stabe)
Needs short refresh tokens
Modern web and mobile
s, APIs
What JWT (JSON Web Token) ?
codedsoul 05
JWT is a compact, URL safe [oken formab used for securely transrntbin Inforrntlbion between parties.
contains a header, payload und sisnaEure. is cornrnonly used For henhcahon In så1Eeless systerns,
J WT structure
Parl
Hender
S • nuEure
Descr Eion
Al orthm [oken EM e
User information (claims)
Used verlf token rib
"HS25C, "JWT"
"userld": l, "role": )
" " + base64Url( loud), secrel)
What Ls OAuth 2.0 cund OpenID ConnecE ?
OAuth 20 Ls an authorizahon Framework allows Elürd-paråy applicahons Io access resources sharing
user credenhnls (e.g., Google logln, GiEHub logln).
2. OpenID Connecb budb on of 2.0 and adds an layer gel user profile informahon.
What RBAC, ABAC und ACL ?
Model
R8AC Role Based Access
ABAC (Adrlbube Based Access control)
ACL (Access Conerol LISE
Desc
Access based ort roles
Access based on aEérhLEes
user, resource, environmenE
Permissions deftned er resource
Use cuse
Stm le wde used e. _ , adrrün, user
More flexible and fine grcüned conbroL
Common in File s sterns and cloud shorn e
are cornrnon securiby threats ?
SQL Injection
2 Cross slEe scripting
3 Cross requesE Forgery (CSRF)
How Eo secure APIs ?
use HTTPS
use authentication (JWT, OAuEh, API keys)
IJse and
3,
What Is encryption and Rushing ?
a reversble form
ru conver
5.
Broken and session mana ernent
Insecure direcC objech references (IDOR
Man in Lhe middle ablacks, DDoS, bruce Force abbacks
Validule and suniåze inpués
(RBAC)
IOS

### Slide 16 (16.jpg)
0211.
0212.
Q213.
0214.
0215.
0216.
0217.
0218.
0219.
0220.
0221.
0222.
Q223.
Q224.
1.0991ng, Monitoring and Observabddy (Q211— Q225)
What Ls loqging
Loggins is Eve process of recording even[s, QcEions and errors happen Ln upplLcabion or system.
Logs help in debugging, auditing, rnorüEorLn9 and understandlns sysbern behavior.
Whab Ls noniloring ?
MoniEorLns is Ehe process of collecEing and [racking rneErLcs and sysEerTL herllbh in red Eine Ko ensure
appllcahons and InfrasErucEure are running IS expecEed.
WhaE Is observabllil ?
Of a b logs, and
IE helps in Findlng Ehe rod cause OF Issues even complex disErLbuéed systems
1.099Lng vs MoniEorLng vs Observabil&y ?
Feak ure
Pur se
Duta
Nature
Use case
Exam Le
Types of loss ?
Record evenls
Lo 5 (Lexi
Hisbor•lccl record
Debu ,
A Licuh011 Io s
Monikor•
Track s stem health
Mdrlcs (nuntbers)
Real time alerts
U ume, erformance
Observablld
Urudersland s stem behavior
Lo s + Metrics + Traces
Dee an and roob cause
Troubleshoot
lex Issues
DIsErLbuEed [rad and rneb-lcs
CPU us e, error rabe
l. Applicahon logs - logs fron b he applicahort code
2.
System Logs - logs from sys[errt services
- logs for incoming reques{s (e.g., web server)
3. Access logs
What are metrlcs ?
Error logs - logs for errors and excepkions
4
5. logs — logs for secunåJ compliance
6. Business logs - logs for business specfic evenhs
MeErLcs are numerical values [hill, represenE Lhe or performance of a sgsEern over Ilme.
They are colleåed at regular Intervals cxnd help in monitor-Ing and alerting,
Conmort metrics: cpu memory usage, request rate, error rate, latency, disk usage, queue lengt.h.
are braces ?
Traces show 4te flow o? a requesE Ehrou9h services in a dlsEribubed syslern.
A [race is made up of nulhple spans, where each span represents a slngle operalion In a servlce,
Logs vs MeErics vs Traces
codedsoul 05
Feature
Duül E e
Granuluri\.
Use case
Stored for
Exam
Popular Loots for
Cale or
L in
Mondon
Tracin
All one
em surce
1.0 s
Text (evenLs)
Delailed
Debu and mudihn
er duration
Error slack [race
Metrics
Numbers (Elme serLes
A srsled
Moni[orin and alerb
Shori to medurn duraåor,
CPU us e
10991ng, noniEorLng and EracLng ?
p
Tools
ELK Elasåcsearch, Lo shash, Kibana , Loki
Pronebheus, Grafana, DaEaÅo New Reuc
Jae er, kln, O enTeleme&• , L hésbe
New Relic,
ProneEheus, Grafana, Loki, Jae er, enTelemeå•
Traces
Re uesE flow (spans)
ms[ribuied flow
Perpormance anal sls
Short rnedlum durahon
Re ues[ across nicroservices
Use case
Collecb., shore and search Io s
Collecb rneErics create derEs
DisErLbuEed brach and re ues{ now
Lo s, rne[rics and [races eEher
used and carnmunil_ su rEed
What Ls ProneEheus ?
Promehheus us an open source and alerhng Lool. collecEs Eime serLes metrLcs from applications
and Infraslrucéure and slores Ehen in a firne series dalabase,
What is Grafana
Grafana Is rl vlsualLzt1hon used create dashboards For rneErucs, loss Eraces fron mulhple sources
like Prometheus, LokL, Elashcsearck, elc.
ELK Slack ?
ELK Stack consists of Elasticsearch (dore and search loss), (collecE process loss) and
Kibana (visuallze and search loss). Ls widely used for cerå.ralized logging.
Ls Open Telenebry ?
Open TelemeEry is an open source observabdLEy framework provldes u s[undard way Eo collec[, ex orb
and logs, 11 works like Jaeger, and
Key concepEs Ln observabllLEy ?
Lo s - Debuded even[ records
4.
Spans — le operabLorL u [race

### Slide 17 (17.jpg)
0226.
0227.
0228.
0229.
0230.
0231.
0232.
0233.
0234.
0235.
0236.
Q237
0238.
Q23q.
Rabe I-inthrL9, Retry cutd Circulb Breakers (Q226 —Q240)
Ls rabe Lirnihng ?
Rabe Is Io control Lhe rumber of requesEs a clienE can make [o a service
a specLfic [Irne window, prolecEs system from abuse, prevents overload and ensures
Fair ususe of resolirces_
Why do we use rabe ?
Prevent API abuse and spam
2
Protect backend services from overload
3. Ensure usage anons users
Cornrnon rabe oribhrns ?
4.
5
6.
Pros
Stmple
Smoother
Improve overall per for nance
ConEroL COSEs (especially For Ehird party API usage)
Al oriEKn
How works
fixed Windcw Count re uesls per Fixed lime woldow
Slidin Window
Rolhn wlndow OF hrne
Tokens are added ab cl Fixed rabe Allows short bursts
Token
Leak Bucket
Re uesEs rccessed at consEcnl Smooth und stead
Fixed Wlr,dow vs Window vs Token BuckeE Vs Leak
F eature
Tme wutdow
Burst handlin
Use case
Fixed Window
Fixed
Poor
Low
Sim le APIs
S Window
Belier
Mediun
Producåon APIs
C ons
wtndow
More corn Lex
Easy to
Lemer•.b
No bwrsEs dlowed
Buckeb ?
Token BuckeE
Token based
Good
Medium
Allows bur-ds
Use case
S le APIs
General ur ose
H' h Eraffic s dens
Shend cordrol
Queue based
Poor
Medium
Smooth EraFFlc
How Eo rate ?
Use in-memory shore
Choose art algoriEhn (e.g., [oken bucket)
Track COLLnE and hrnesEurnp
4.
Allow or reject Eke retiuesb
Reburn proper error response (429 Too Many Reques&)
5.
Use chsErQbuEed rate for rnulhple Instances
6.
What should response be when rate is exceeded ?
HTTP slacus code 42 q (Too Many Requests)
Incli_lde a clear error message
3. Add refry after header w [Eh L Ime (in seconds)
ExanpLe:
Retry -After: 60
4.
()phortcllly include rate headers
5.
Inform user aboul limit and when Eo refry
6.
"'odedsoul
What is retry Logic ?
Retry logic is a mechanism {0 refry failed request after a certain delay
1k. [s used for handling [runsienl. P alures such as network issues, Eerrtporurtd server errors (e.g., 5xx).
When should we use reErLes ?
NeEwork hmeouEs
Ternporary server errors (5xx)
Rale responses (429, afEer walling)
When should we use refries ?
Non operaåons (e g. , crede order,
CILenE errors (4xx excepl 429)
3. ALåKenhcahon or atLEhorizaEiort f adures
Cornrnon reEr SbraEe ies ?
payment)
4.
5.
6.
4,
5.
6.
Transient dat-abase errors
Unshmble Ehird party servnces
When Ehe operahon is idernpoEenl or safe EO rebry
When retry can cause duplicate slde effects
When Lhe error Ls perrnanenl
When overall refry Eime will exceed SLA
Strate
Fixed
How works
fixed
pros
Reduces load
Can increase load
Noi efflcierÆ
Slower recover
Use case
Low [raft", s' le cases
Srncll scale 5 sterns
Mod common a roach
Production s&ems
E x nenhal backoff random 'her Avoids IhLnder" herd S'
Ex onenåal wah Ju-er
What is a circuiE breaker ?
A clrcuLE breaker is a fauLb Eolerance pal-bern prevents a sysEem From repeaEedLy calllng a fading servü:e.
If failures exceed threshold, dops Fur-Iker requests far a certain Eime fads
Why do we use circuib breakers ?
Preveni cascading Failures
Glve for Ehe service Lo recover
2,
Reduce unecessary rebrLes and
3.
States Ln u circLLiE breaker ?
Closed
Open
Half O en
When does Ehe sEaEe chunse ?
Closed
Open fadures
Des
Service is
Service is
Tr {o recover
exceed EhresKold
4.
5,
6
4.
Irnprove sgsEern stability
Fail Fask_ and reharn error Irnrnediabelg
belier user experience
Allow re noniEor Failures
Fail Fad, reicb re
sis mmediaée
Allow llraEeå re LLesEs, successful Ehen close
Half Open -4 Open f falures conQnue

### Slide 18 (18.jpg)
PasEebln Desisn (Q241 —Q255)
Ions URL generaEes shorter, easier Eo share I.JRI_
0241.
Q242.
Q243.
Q244.
0245.
0246.
Q247.
Q248.
Q249.
0250.
Q251.
Q252.
Q253.
Q254.
URL ShorEener and
Ls URL shorEener ?
A URL shortener is servLce lakes
Ehab redlrecEs Eo Ehe original URL.
Why do we need a IJRL shorbener
Shori •and clean Links
Easy Eo share on rnecha
2.
Track clicks
3,
4.
5.
6,
Hide long and complex URLs
Useful for markehing campafns
cusLom expiry
Res
Hi level des n of URL shortener Q
API
URL Shortener Service
Daéabase
Cache
Analytics Servlce
RedirecE Service
Load Balancer
How Eo generaEe shorb code ?
Sends Io URL 10 L recelves
Handles auEheRåcaåon, rabe limitin and rouEins
Genera\es short code and sEores URL rna in
Stores shorh code, ori URL, anal hcs
redirechon by cachinwho[ URLs
Tracks clicks, referrer, locahon and device info
Looks
the orl URL and erforns 301/302 redirecb
Distributes Era? fic across mul le Inshances
Use auto Incrernenllng [D and convert Eo base62
Use and encode (base62)
Use a distribuled ID generator (e.g., Snowflake)
Base62 encoding for shorE uRLs ?
4.
6.
Ensure Lkniqueness and avoid
Can allow custom shorE codes
Check availa.bLåEy if cushorn utas is provLded
Converl a ue nurrterlc ID
F eature
Charachers
E xarnple
use case
Dc1Eabase schena for I-IRL
Field
shod—code
original—url
created—al
user _id
click—count
meladaEa
1.0 a shork. 62
shortener
SErin
TimesEa,'Y)
Tuneslagnp
Bi In
JSON
characters (0-9, A-Z, a-z).
DeEaiLs
0-9, A -Z, EoEal 62
125
Short and URI. safe
Convert database to short code
Description
Unique ID
ShorE cade
Cort LIRI-
When [he INL was creaEed
user who crealed the link
Number of bünes Ehe link was visted
Referrer ,
location, device info o
How
How
3.
does redirection work ?
User cltcks on shorE URL
Server extracls short code prorn requesE
Looks up Ehe original URL Fron cache or duEabuse
handle hL9h Eraff'Lc und scclubllLE5 ?
Use a Load balancer and rnulh Le sLaCeLess Instances
Cache URLs in Redls or C N
Use a read replica For queries
What is pasEebln ?
A is a service Ehab allows users Eo Qore
Why do We need ?
Share code snippels a_nd loss
Useful for debLL39üi9 and collaboration
3,
Car. sd expiry Lune and access conErol
How is pasEebin similar [o URL shorEener
Both generate a unique shorh. code
BOER store data irr cl database
2,
Both handle Larse read krafflc
What are addlhorual feaEures For pasEebin
Expiry 1 hour, 1
How Eo handle Larse conbenE pcsEebü-1
maximum slze (e_ff, I MB)
SEore cordenl in objecl skorase (e_s_, S3)
use compression For {ext conk-enb
Securibq considerahons for pcLSEebin ?
Validate and saniåze inpLLk_
Eexh
large Files
4.
5,
6,
4.
5,
6,
(code,
4.
5.
6.
4,
5.
6.
4.
5.
6.
4.
5,
4.
Reburns 301 or 302 redirect the or$inal IJRL
Incremenls click counL asynchronously
Tracks (referrer, device)
IJse shardlnq for large scale dak„u
Score antllyücs data in a separaie da[mbase
Use for everds
logs, noEes) and share vla a urüque URL.
I-13hbwei9hE and easy use
Sup Ods sgnlax hhng
Use u
I for Eernporary s arins
have and access
BOER use cachin an loud balancing
Both Focus on ash rebrleval and sünple sharing
Password rokecbion
Edt or detehe ophon
Large File support slze limiEs
For
SEream cordenb For large reads
use CDN for Fader access
Clean up pushes Co save
Set proper permissions and access
shorase
conlrol

### Slide 19 (19.jpg)
Q256.
0257.
0258.
0259.
0260.
0261.
0262.
0263.
0264.
0265.
0266.
Q267.
Q268.
0269.
WhatsApp, Chat and Nohftcahon Systems (Q256 —Q270)
cre chat sysEems ?
Chat sysEens are real hrne messaging sysEens Ehab allow users Eo send and receive EexE, media and other
messages Examples include WhaEsApp, Telegrarn, Slack and Discord.
Key requLrernenbs of a chat system ?
Real Eime nessa e dellvery
LOW
3. Supporl For one one and group chds
h level Of s
Corn onenE
rd Mobile/ Web
API Gak.ewa
Messa Service
WebSockel Server
Mess e Queue
Dabrlbuse
Cache E.
Redis
Nohficahon Servcce
How does real tine rnessagütq work ?
Client connects [o WebSockeI server
4.
5.
6,
Message orderLng consLsEency
Offline message
Supporl For medu Iles and read recei#s
Res rrslbil_iE
e an receive messages, nainG1in
Auiheniicuie users and roule re ues{s
Handle n essa e send, stora e and real årne liver
Maintain persis enb connections For real lime messa In
Handle as nc rocesslng, Fan OLLI. messageyßg_gyygyple users
G[ore messa es, meladalu und user Informahon
score onlcne users, recenc nessn "Aé_presence
Send sli n ohf'cahons for offline users
Sü)re and serve es, vdecs, documents
User sends a ness e which is åored in Elle database
3.
Message is pushed o online users via WebSockeE
WebSockeE vs HTTP for ?
Feature
Connecåon
LaLenc
Real Lime orl
Server Load
Use case
One to one vs Grou
Feature
Messrxgg
Scalabilit
use CCse
chaE
S
messages
HTTP Po
Short liv
Ker
N Ilin
More
le Chuk, noEifLcdlons
One Lo One Chat
Two users
Send one user
Simpler
lower
Personal ness
How store and retrleve
Use a du&lbuse like Cassandra, Mor130DB or PostgreSQL
2. ParhLior'. messages by user id or chai id
Store rneEadaéL (sender, iirneslmmp. message Egpe. status)
Messaqe delivery guarantees ?
once - message be
At least once - message be dellvered rnulhple Eirnes
Exactly once - delivered only once (hard achleve)
Read recelpEs LndlcaEors
Send everås for read recelpLs
Llpdule read sEnELLS dalcbase
T ypü19 Indicators are Cernporary evenG (noE sEored)
How does system work ?
Applicahon generates a notificahcn event
Everd via message
Servlce sends push nohFicahons (FCM, APNs)
3.
Types of nohficahoms
push nohflcaåons (rnobLLe apps)
1m app nohhcahons
Emt1Ll moliFicahons
How Eo handle offline users
Séore messages in For OFFhne users
Send push
Deliver messages when user cones
How Eo scale a chab and notiflcahort systen ?
use
Use shar&ng For database and messm9e slorage
use presence rneS519eS
Cornmon challenges Ln chat noELftcahon
que
6,
4,
6.
4.
4.
For offline users, messa e is slored for later delivery
Push noåftcaåorl is sen Eo offline users
When user cones online, pending rnessn9es are delivered
WebSocket
Persisted
Lower
Nuhve real Eine
Less requesls
Real Eine
resence, live u dules
Gr Chrzl.
Mullip!g users
Send ul!wrou nenvbers
Order. lar e
Fnellds, Eecms, cornrnunihes
use a inaEiort Por retrieving message hlsEor
PTWI_ for deleång old messages (opåona
Use for media (e.g.,
Use message IDs for deduplicahort
delivery delivered, read)
Handle retries and failures Brucefully
Use WebSockå for real upda[es
Throttle events Eo avoid spamming
Show Iasi seen and online sialus uslng presence service
Store nohficuåcm dahlbuse for luslory
Handle user preferences
Rebry faded nohFicahons exponenåal backoff
SMS notifications
Web push browser)
Real via WebSocket)
onllne user lisl in Redis
Use message queue for relülble delivery
Handle message ordering correctly
Ilse load balancers For WebSocket
Use message queues for async processing
IJse objecl medic Paes

### Slide 20 (20.jpg)
0271.
Q272.
Q273.
Q274.
0275.
Q276.
0277.
0278.
0279.
Q280.
0281.
Q282.
Q283.
0284.
YouTube, InsbCL9rcrn and Netflix Design (Q271 — Q285)
You T libe — vdeo upload, streaming, search, recommendations, conmenbs, likes, subscriphons
2. Instagram — photo short vdeo sharlng, reels, feed, likes, comnenEs, follow
3.
Neffllx — video sEreamLns, content caeaL09, personallzed waEch hisEory, nulbiple de'Äces
H' level architecture of YouTube, Instasrnrn and ?
Co onenE
API Galewa
Core Servnce
Stora e
Recommendation
CDN
YouTube
web, TV
REST/ RPC
Vdeo u load 8 strearnOs
e videos
users, conments
Video recornmendaåon
Global vldeo deliver
rrlrrt
Mobile main Web
REST/ RPC
Media upload & feed service
0b ecb stora e [ma es/videos
POSES, users, likes, comunerds
Feed rank(n
Global dellver
NeEflLx
Web, Mobile, Snarl TV
REST/ RPC
Sbret1mLn and codenk. service
0b ecb storaee (videos
Users, wabch
Personalized reconmendutions
Global s Ere cvnin deliver
How
How
How
does You T libe Randle vldeo upload processlns ?
uplocd video to object storage (e.9., 53, GCS)
use cl queue bc Ber thunbmad, me&ldde 2KEraåion)
Generate e versions (240p, 360p, 720p, 1080p, 4K)
does video sErea-min3 work in YouTube trnd NeEFlix ?
Videos are s lil Inbo chunks DASH or HLS
Chunks store in CDN for global deliver
Client reques{s chunks based on nebwor condition
does Instagrant handle Ehe feed und rankinq ?
Collec[ user tlcEIviEy (likes, conmerds, shares, warch Qrne)
Use ranking cGoriEKrn éo select relevunb posts
Personalized Feed based on user ÜnEeresEs
4.
4,
4.
Store processed files and meEadaEa
updde search Lndex [Irid make video
Use CDN for content delivery
Adapuve ( ABR)
CDN edge servers serve nearby users
Suppor[s mulb[ple devices resoluhorts
Consder recency, popularity and relahonship
Use for hok_
Continuously update ranking ML models
Recomrnendation s con ?
Feature
Goal
Dala used
Use case
YouTube
Increase watch lime
Walch history, search, likes
C. ollabor•algyf
Recornmended videos
Next vdeo su eSåOrt
Inslggrtxrn
Incrggse enga emenl
Likes, shares
nodel wilh MI.
Personalized G!ed and reels
Horne Feed, ex lore
Netflix
hours
Collaborahve corderd based
Personalized conleni calalc
Movie show recommendations
How
How
How
How
Eo handle lcrse scale dora e for videos Utd Lrnases ?
Use distribLded obJeci_ sEorage e.g., 53, GCS)
S[öre distributed
use for delivery
Lo design search systen for YouTube ?
Crawl and index vldeo me!adata (hEle, descripåor„ Eugs)
Use search engine like Elasticsearch or OpenSearch
SupporE suggesEions, fillers and ranking
does Netflix handle different devices shrearnins
Mulhple de•Åce supporE (mobile, web, TV, console)
Adaptaje streaming (ABR)
Device capability debecEion and codec support
5.
4.
5,
6,
4,
5.
Eo handle user interachons (likes, conunenbs, watch histor )
use write ophrüzed dahabase (e.g., Cassandra, DynamoDB)
Use cachins (Redis) for recenc
Use asynchroaous processlns for
5.
Use compressW1 and different Formals (HI-5, DASH)
Use lipecycle policies Old cordenL
Use replication
Handle mdlions of queries per second
Use caching for popular queries
Conunuousls update Index new videos
provide based on
Use DRM for content probection
experience across devices
scale ?
Use counbers and aggre9ahon for metrics
Score delailetl warehouse
w riEe read
What are ke differences s stern des• for YouTube, Inst ram Nd
As ecl
user inceracåan
Process[n
Recommendation
YouTube
Long vldeos
Like, comment, sLLbscrd)e
Heavy video branscodir„g
Wahcll blrne based
Main challe e
Lar e video stor e and stre
rarrt
Irid imaaes
Gke, comment, share, Follow
e and short vdeo process-
Engagernenb based
H' en ernenb and Ceed r
N e Eflix
Movies TV
Watch, rabe, add Lisl
ConEenE enco
and DRM
history based
Personalizahcn and lobal dreamin
How to handle live streamin (e.g., YouTube Live) ?
Inges[ uve video R MP or WebRTC
Transcode and converl. Eo HLS or DASH
Use CDN for low Latency delivery
How Eo prevent abuse and ensure conbenb safety ?
use conEerLE moderahort (ML models)
2.
Detect and block banned conkenE
3
use reporting hu
review
ure Eke artalyEics and processlns needs ?
Track user (waEch clicks,
4.
5.
6.
4.
6.
Handle large concurrent viewers
Support live
low latency and high reliab'lLhJ
Filler spam Fake accourds
Use rabe and CAPTCHA
1095 For safeEy co liance
Generate far recantmendalions

---


## 6. 100 Backend Concepts (Scalability, Availability, Fault Tolerance) {#6-delc_ore12r}

﻿# Instagram Carousel: Delc_ORE12r
Source: https://www.instagram.com/p/Delc_ORE12r/
Slides: 3

### Slide 01 (01.jpg)
Coeneone heedc to tell
vibe coders'
about
2.
3.
5.
6.
8.
IO.
11.
12.
13.
15.
16.
Scalability
Availability
Reliability
Fault Tolerance
Resilience
Latency
Throughput
Consistency
Durability
Partition Tolerance
CAP Theorem
PACELC Theorem
Load Balancing
Horizontal Scaling
Vertical Scaling
Auto Scaling
High Availability
18.
20.
21.
22.
23.
25.
26.
n.
28.
29.
30.
31.
32.
33.
Disaster Recovery
Redundancy
Failover
Database Indexing
Database Sharding
Database Replication
Partitioning
Denormalization
Normalization
ACID Properties
BASE Properties
Isolation Levels
Distributed Transactions
Eventual Consistency
Strong Consistency
Quorum
lamPradeepkumarSaini

### Slide 02 (02.jpg)
Leader Elecfion
31-1.
35.
Consensus
Disfribufed Locking
36.
Idempotency
Race Condifions
38.
Deadlocks
39.
Clock Synchronization
40.
Cachi ng
Li'l.
Cache Invalidation
Q.
Cache Eviction
93.
Cache Sfampede
45. CDN
Write-Through
96.
Write-Back
Cache-Aside
48.
Connection Pooling
Query Optimization
50.
51.
API Design
52. REST
GraphQL
53.
9RPC
API Gafeway
55.
Rafe Limiting
56.
ThroHli ng
Authentication
58.
Authorization
59.
60.
Service Discovery
61.
Microservices
Honolifhic Archifecfure
62.
Event-Driven Architecture
63.
Hessage Queues
Evenf Sfreaming
65.
Publish-Subscribe
66.
Apache Kafka
lamPradeepkumarSaini

### Slide 03 (03.jpg)
Refry Mechanism
68.
Exponential Backoff
69.
Circuit Breaker
Bulkhead Pattern
Backpressure
Dead-Leffer Queue
Evenf Sourci
CQRS
Saga Pattern
Distributed Tracing
Observability
Logging
Hefrics
80.
81. SLI
82. SLO
83. SLA
Error Budget
85.
86.
n.
88.
89.
90.
91.
92.
93.
96.
98.
100.
Health Checks
Blue-Green Deployment
Canary Deployment
Rolling Deployment
Containerization
Orchestration
Object Storage
Blob Storage
Search Indexing
Full-Text Search
Bloom Filters
Consistent Hashing
WebSockefs
Long Poling
Hulfi-Tenancy
Capacify Planning
lamPradeepkumarSaini

---


## 7. System Design Basics & Scalability Patterns Explained Visually {#7-demcjutkmo6}

﻿# Instagram Carousel: DemcjuTkmo6
Source: https://www.instagram.com/p/DemcjuTkmo6/
Slides: 17

### Slide 01 (01.jpg)
Client
40
Server
API
Backend
Cache / Queue
concepts
explained visually
like never before
SYSTEM
DESIGN BASICS
SCALABILITY
pATTERNS
REAL-WORLD
EXAMPLES
DIAGRAMS
& EXPLANATIONS
@darpan.decoded
Database
Cloud /
Deployment

### Slide 02 (02.jpg)
CACHING
(REDIS)
HOW IT WORKS
(7)
SPEED
Very Fast
'i
Caching stores frequently accessed
data in-memory so it can be
retrieved much faster than
querying the DB every time.
Redis is one of the most popular
in-memory caching solution. It is
fast and supports distributed
caching.
FLOW DIAGRAM
APPLICATION
USER
Cache Hit = Fast Response
@ Cache Miss = Slower (first time)
Next time = Fast (from cache)
COMMON USE CASES
oo
USER REQUEST
00
User makes
a request
CHECK CACHE
Check if data
exists in Redis
CACHE HIT
Return data
from Redis
CACHE MISS
YES
DATA IN
REDIS?
FETCH FROM DB
Fetch from DB,
Store in Redis
RETURN DATA
FROM REDIS
STORE IN REDIS
NOTIFICATIONS
Slower
FAST
API RESPONCE
CACHE
USER SESSIONS
KEY BENEFITS
ULTRA FAST
Data in memory
microsecond
access.
PAGE CACHE
SCALABLE
Handles large
volume of requests
with ease.
PRODUCT CATALOG
REDUCES DB LOAD
Less stress on DB,
better performance
and cost saving.
@ darpan.decoded
& 06
DISTRIBUTED
Supports distributed
caching across
multiple servers.
RELIABLE
Persistence options
and data structures
for every use case.

### Slide 03 (03.jpg)
CONSISTENT
HASHING
HOW IT WORKS
O / 232
Server A
(Node I)
It distributes requests across multiple
servers in circular fashion.
When a server is added or removed,
only a small portion of the requests
are redistributed.
In traditional hashing, adding or
removing a server required a lot
of redistribution.
EXAMPLE: MINIMAL REDISTRIBUTION
1. INITIAL SETUP
Server D
(Node 4)
2. ADD SERVER E
c
Key 1
Key 4
Server C
(Node 3)
Key 2
Key 3
Server B
(Node 2)
Each key is mapped to the
next server node in
clockwise direction.
B
Keys mapped
to servers
Keys
to servers
c
Only keys in E's range are moved
to the new server.
CONSISTENT HASHING vs TRADITIONAL HASHING
ASPECT
ADDING A SERVER
REMOVING A SERVER
DISTRIBUTION
SCALABILITY
COMPLEXITY
WHERE IT IS USED
Distributed Caches
TRADITIONAL HASHING
Most / All keys are remapped
Most / All keys are remapped
Can be uneven
Poor scalability
Simple but inefficient
Load Balancers
CONSISTENT HASHING
Only a small portion of keys
are remapped
Only a small portion of keys
are remapped
More uniform distribution
Excellent scalability
Slightly complex but efficient
CDNs
Databases
3. REMOVE SERVER B
C
Only keys that belonged to B
are moved to the next node.
KEY TAKEAWAYS
Minimizes data movement
when servers change.
Improves scalability
and performance.
Ideal for distributed systems
and in-memory caches.
Ensures high availability
and fault tolerance.
Peer-to-Peer Systems
@ darpan.decoded

### Slide 04 (04.jpg)
OPTIMISTIC
LOCKING
HOW IT WORKS
It is used to prevent Race Conditions.
Before updating a Record, it checks
whether another txn has modified it.
This can be done by maintaining a version.
If the version has changed, another txn
has already updated the record, and
current txn fails.
VERSION CHECK EXAMPLE
User A reads
record (Version 5)
User A updates balance to 6000
Checks version = 5 (matches)
UPDATE SUCCESS
Version becomes 6
O
READ
Read the record
along with its
version.
RECORD
O
MODIFY
Make changes
locally.
O
VALIDATE
Before update.
check if the
version is still
the same.
User B reads
O
UPDATE
If same. update
the record and
increment version.
Else, fail.
NAME
BALANCE
VERSION
DB
101
5000
5
same record (Version 5)
User B updates balance to 7000
Checks version = 5 (but current is 6)
UPDATE FAILS
Record was already updated
KEY BENEFITS
PREVENTS RACE CONDITIONS
Ensures two transactions
don't overwrite each
other's changes.
HIGH PERFORMANCE
No locks are held,
improves concurrency
and throughput.
REDUCES SERVER LOAD
Prevents unnecessary
overwrites and rollback
operations.
IDEAL FOR READ-HEAVY
SYSTEMS
Best when conflicts
are rare.
@ darpan.decoded

### Slide 05 (05.jpg)
It is used for Horizontal Scaling.
It splits a large DB into smaller,
independent DBs called Shards.
Each shard stores a subset of the
data, allowing the system to handle
larger datasets more efficiently.
EXAMPLE
LARGE DATABASE
Split based on
User ID ranges
DATABASE
SHARDING
User IO: 1 -1000000
- SHADING -
SHARD 1
SHARD 2
HOW IT WORKS
SHARD 3
COMBINE
o
Large database
is split based on
a Sharding Key
(e.g., User IO).
SHARD 1
SHARD 2
User IDV.
SHARD 3
User ID: 2000,001+
O
DISTRIBUTE
o
ROUTE
Application routes
requests to the
correct shard.
APPLICATION
o
Data is distributed
across multiple
shards.
Each shard handles
its own queries
independently.
Results (if needed)
are combined and
returned.
KEY ADVANTAGES
HORIZONTAL SCALING
Easily scale by adding
more shards as data
grows.
BETTER PERFORMANCE
Smaller datasets per shard
mean faster queries and
responses.
Routes queries to
the correct shard based
on the Sharding Key.
HIGH AVAILABILITY
If one shard fails, others
remain operational,
ensuring reliability
BENEFITS
Handles more data
and traffic
Improves performance
and scalability
Reduces load on
individual DBs
Enhances availability
and fault tolerance
EFFICIENT DATA MANAGEMENT
Distributes load and storage,
making large-scale data
management easier.
@ darpan.decoded

### Slide 06 (06.jpg)
DATABASE
REPLICATION
Replication creates a copy of your
database on multiple servers (replicas)
so data is available even if one server
Primary
(Write)
•
Replication (Asynchronous)
Handles write requests
Data is replicated to replicas
Acts as the source of truth
Replica I
(Read)
Replica 2
(Read)
fails.
It also helps in handling high read
traffic by distributing read queries
to replicas.
8
User makes
a write request
(INSERT/UPDATE/DELETE).
READ vs WRITE FLOW
Primary
Database
HOW IT WORKS
O
WRITE TO PRIMARY
Primary writes to
a replication log
(WAL / Binary Log).
REPLICATE CHANGES
Replicas read the log
and apply the changes
asynchronously.
• Handles read requests
• Keeps a copy of data
• Slightly behind primary
Replica 3 (replication lag)
(Read)
O
SERVE READ REQUESTS
88<3
Read queries are served
from replicas to reduce
load on primary.
Client
(Write Request)
Write Flow
Primary
(Write)
TYPES OF REPLICATIOW
Read Flow
Client
(Read Request)
FAILOVER SCENARIO
Failover
Replica 1
Replica 2
Replica 3
If primary fails,
a replica is
promoted to primary.
Applications
reconnect to new
primary.
Ensures high
availability.
SYNCHRONOUS
Replica is updated
before the write
is considered
successful.
e No data loss
Higher latency
KEY BENEFITS
HIGH AVAILABILITY
System stays online
even if one server fails.
ASYNCHRONOUS
Replica is updated
after the write
(usually within ms/sec).
Faster writes
Replication lag
SEMI-SYNCHRONOUS
Waits for at least one
replica to acknowledge
the write.
Balance of speed
and durability
Slightly higher latency
7
Primary
(Failed)
Replica
(Read)
Replica
(Promoted to Primary)
Replica
(Read)
BETTER READ
PERFORMANCE
Distribute read traffic
across replicas.
SCALABILITY
Easily add more
replicas as read load
grows.
DISASTER RECOVERY
Helps in data backup
and quick recovery.
CHALLENGES
Replication lag (stale data on replicas).
Handling failover and data consistency.
More infrastructure and operational complexity.
Not suitable for heavy write workloads.
Need to manage schema changes carefully.
@ darpan.decoded

### Slide 07 (07.jpg)
LOAD
BALANCING
888
Users / Clients
O
Load Balancer
Load balancing distributes
incoming requests across
multiple servers to ensure no
single server is overloaded.
It improves availability,
scalability and fault tolerance
of your application.
O
Server 1
(Healthy)
HOW IT WORKS
• Distributes incoming traffic •
• Performs health checks
. Routes requests using
: a specific algorithm
Server 4
(Unhealthy)
Server 2
(Healthy)
O
o
O
Server 3
(Healthy)
O
RECEIVE REQUEST
888
Client sends a
request to the load
balancer.
COMMON ALGORITHMS
CHOOSE SERVER
Load balancer selects
a server using an
algorithm.
FORWARD REQUEST
Request is forwarded
to the selected server.
O
RETURN RESPONSE
Server processes the request
and sends the response
back to the client.
ROUND ROBIN
Distributes requests
evenly in a circular order.
HEALTH CHECKS
LEAST CONNECTIONS
Sends request to the
server with the least
active connections.
WEIGHTED ROUND ROBIN
Distributes requests based
on server capacity (weights).
IP HASHING
Routes the same user (IP)
to the same server.
Useful for session stickiness.
Healthy
Receives
traffic
periodic
health check
(e.g., /health)
Unhealthy
Removed from
rotation
Recovered
Added back
after recovery
SCALING WITH LOAD BALANCER
High Traffic
Load Balancer
1000 users
10,000 requests/sec
CHALLENGES
RANDOM
Randomly selects
a server.
Auto Scale
Add/Rernove
servers based
on load
KEY BENEFITS
HIGH AVAILABILITY
Keeps application
running even if a
server fails.
BETTER PERFORMANCE
Distributes load and
reduces response time.
SCALABILITY
Easily add more servers
to handle increased
traffic.
FAULT TOLERANCE
Automatically removes
unhealthy servers from
rotation.
Adds an extra layer and cost.
Needs proper health check configuration,
Session handling can be tricky (use sticky sessions).
Can become a single point of failure
(use multiple load balancers).
@ darpan.decoded

### Slide 08 (08.jpg)
API RATE
LIMITING
Rate limiting controls how many requests
a client can make within a specific
time period.
It helps prevents abuse, protects the server
from excessive traffic, and ensures
fair usage for all users.
EXAMPLE
Limit: 100 requests / minute
eeeeeeeooo
HOW IT WORKS
O
CLIENT
Sends API
request
COMMON STRATEGIES
Fixed Window
Limits requests in
a fixed time window
(e.g., per minute).
WHERE IT'S USED
Public APIs
WHY IT MATTERS
PREVENTS ABUSE
Stops bots and malicious
users from overloading
your APL
o
ALLOW / BLOCK
Allow request
if within limit,
otherwise block it
Token Bucket
Allows bursts of requests
using tokens, refills
over time.
101st request
within a minute
429 Too Many
Requests
O
RESPONSE
Server sends
appropriate
response
RATE LIMIT CHECK
Server checks if
request is within
the allowed limit
Sliding Window
Considers requests in
a rolling time window
for smoother control.
Authentication
Endpoints
PROTECTS SERVER
Reduces server stress
and prevents crashes
due to high traffic.
Payment
Gateways
Search
APIs
FAIR USAGE
Ensures all users get
a fair share of
resources.
Leaky Bucket
Processes requests
at a constant rate,
queues the rest.
Email / SMS
Services
BETTER EXPERIENCE
Keeps the API fast,
reliable and available
for everyone.
@ darpan.decoded

### Slide 09 (09.jpg)
PESSIMISTIC
LOCKING
It locks a record as soon as a txn
begins, preventing other txns from
modifying it until the lock is released.
This also avoids Race Conditions.
But it might introduce latency if
many users try to access at
the same time.
HOW IT WORKS
WHAT IS HAPPENING?
Transaction
Txn wants
to access
a record
o
o
REQUEST
Transaction Tl
requests a record.
O
LOCK
DB places an exclusive
lock on the record.
EXAMPLE SCENARIO
User A (Tl)
Wants to update
account balance.
ADVANTAGES
Lock Acquired
2
Record is locked
by n.
BLOCK OTHERS
go
Other transactions
(T2, T3, ...) must wait
(are blocked).
User B (T2)
Tries to update
same record.
Lock Acquired
Lock is placed on
the record
O
PROCESS
Tl processes and
updates the record.
Waiting...
T2 must wait until
Tl releases the lock.
DISADVANTAGES
Record Protected
Other txns must
wait until the lock
is released
O
RELEASE
Tl commits / rolls back
and releases the lock.
Tl Complete
Tl commits and
releases the lock.
Lock Released
Lock is released
after txn
is complete
O
UNBLOCK
Waiting transactions
acquire the lock
one by one.
T2 Gets Lock
T2 now gets the lock
and can proceed.
Prevents race conditions effectively.
Ensures data consistency and integrity.
e Simple to understand and implement.
Best for write-heavy operations.
Can cause blocking and wait times.
Reduces concurrency and throughput.
May lead to deadlocks in complex scenarios.
Higher latency under heavy load.
@ darpan.decoded

### Slide 10 (10.jpg)
BATCH
PROCESSING
Batch processing executes database operations
in batches instead of one at a time.
It reduces the number of database calls and
improves overall performance.
HOW IT WORKS
COLLECT
Collect multiple
requests or data
into a batch.
EXAMPLE
Instead of inserting
1000 records
one by one...
COMMON USE CASES
Importing
CSV files
WHY IT MATTERS
FASTER
Fewer database calls
mean less overhead
and lower latency.
GROUP
Group similar
operations
together.
e e e eeeeoe
e
e
Bulk inserts
or updates
PROCESS
Execute all
operations in
one batch.
Insert all 1000
records in
one batch.
Data migration
& synchronization
COMPLETE
Return results
after the batch
is complete.
Generating reports
& analytics
Processing
logs & events
EFFICIENT
Better resource utilization
and higher throughput.
@ darpan.decoded
SCALABLE
Handles large volumes
of data more
effectively.

### Slide 11 (11.jpg)
DATABASE
INDEXING
INDEX
a-d
Data
Finds data
faster
Data is stored in a
An index is a data structure that
helps the database find rows
faster without scanning the entire
table.
It works like the index of a book —
instead of reading every page,
you directly jump to the relevant
page.
WITHOUT INDEX vs WITH INDEX
WITHOUT INDEX
HOW IT WORKS (B-TREE INDEX)
10
12
20
18
30
35
40
38
50
45
48
55
sorted structure (B-Tree).
Each node holds a range
of values.
Database quickly
navigates to the correct
block and fetches the
rows.
SELECT * FROM users
WHERE email = '
alice@example.com
WITH INDEX
SELECT * FROM
WHERE email =
users
' alice@example.com
Full Table
Scan
(Checks every
row)
1
2
3
4
SLOW
NAME
John
Alice
EMAIL
john@...
alice@...
aaron@...
alice@...
zack@...
2
o
Find the value
in index (fast)
FAST
NAME EMAIL
Alice alice@...
Fetch the exact
row from table
Reads all rows to find the match
TYPES OF INDEXES
Directly jumps to the relevant rows using index
B-TREE INDEX
Most common index
Sorted data structure
Good for equality &
range queries
KEY BENEFITS
HASH INDEX
Very fast for equality
lookups (2)
Not useful for range
queries
COMPOSITE INDEX
Index on multiple columns
Useful for queries with
multiple conditions
Order of columns matters
UNIQUE INDEX
Ensures all values are unique
Automatically created for
PRIMARY KEY
Speeds up lookups
FASTEE READS
Queries run much
faster
REDUCES 1/0
Less disk reads
needed
BETTER PERFORMANCE SUPPORTS SCALING
Handles large datasets Keeps queries fast as
efficiently
data grows
THINGS TO KEEP IN MIND
Slows down write operations
(INSERT/UPDATE/DELETE).
Consumes extra storage space.
Too many indexes can degrade performance.
Need to choose the right columns to index.
@ darpan.decoded

### Slide 12 (12.jpg)
IDEMPOTENCY
Even if the same request
is sent multiple times,
only one operation is executed.
Idempotency ensures that the same
request can be made multiple times
without changing the result beyond
the first successful execution.
It is crucial in distributed systems
where retries can happen due to
network timeouts, failures or
uncertain responses.
WITHOUT IDEMPOTENCY
Retries can create duplicate operations
(e.g., double payment).
o
Client
(may retry)
HOW IT WORKS
o
Retry
Retry
O
cuENT SENDS REQUEST
WITH IDEMPOTENCY KEY
POST /payment
Idempotency -Key:
abc-123
amount: 500
Client sends a unique
idempotency key with
CHECK IF KEY EXISTS
Server checks if this
idempotency key has
already been processed.
API
(Payment Service)
o
EXECUTE OR RETURN
PREVIOUS RESULT
If key is new execute
the operation and store
the result with the key.
If key exists -• return
the same result.
Database
O
SAME RESPONSE
EVERY TIME
200 0K
-status-: -success-.
•paymentld•: -pay_OOt•
All retries with the same
key get the same response
without creating duplicate
effects.
the request.
User charged
3 times
Payment Service
(checks key)
WITH IDEMPOTENCY
Same key ensures the operation is executed only once
and same response is returned for retries.
o
User clicks
"Pay *500"
Request I
(Payment API)
Request 2
(Retry - Timeout)
Request 3
(Retry - Timeout)
Charged
?500 Charged
eoo Charged
o
User clicks
"Pay *500"
(with key;
abc-123)
Key not found
(first request)
Key found
(retry request)
Request 1
(key: abc-123)
Request 2
(key: abc-123)
Request 3
(key: abc-123)
Process payment
Store result with key
Return same result
(do not charge again)
KEY BENEFITS
esoo Charged
(paymentld: pay_001)
Same Response
(paymentld: pay_001)
Same Response
(paymentld: pay_001)
200 0K
Only one
payment
REAL-WORLD EXAMPLE (PAYMENT API)
POST /payments
Idempotency-Key: order _ 789
amount: 500
User places order
and pays æ500
KEY COMPONENTS
{ ?paymenttd•:
200 0K
-paymentld-: -pay _OOI"
P
UNIQUE KEY
Client generates
a unique id for each
operation (UUID or
order ID).
SERVER STORAGE
Store the result of
the first request
(key + response).
O
TTL / EXPIRY
Keep keys for a
certain time (e.g„
24 hours) to avoid
unlimited storage.
SAME RESPONSE
Return the exact
same response for
all retries with
same key.
Prevents duplicate operations (payments, orders, emails).
Handles retries and network failures safely.
Ensures data consistency in distributed systems.
Improves user experience (no double charges).
Essential for APIs, message queues and event processing.
CHALLENGES / THINGS TO CONSIDER
Need to choose a good idempotency key strategy.
Handle key expiry and storage cleanup.
Ensure response is deterministic for same key.
O Not suitable for operations that must always run (e.g., logs).
@ darpan.decoded

### Slide 13 (13.jpg)
CIRCUIT
BREAKER
Your Service
(Client)
Service failing
(repeated timeouts/errors)
Circuit opens
(stop calling for a while)
STATES OF CIRCUIT BREAKER
Circuit Breaker prevents your
application from repeatedly
calling a failing service.
When a service fails multiple
times, it "opens the circuit" and
fails fast for some time. After a
cooldown period, it tries again
in a half-open state.
HOW IT WORKS (FLOW)
CLOSED
(Normal)
• Requests are allowed.
• Monitors failures.
If failures exceed
OPEN
(Fail Fast)
Immediately fails
all requests.
Does not call the
service.
Waits for a cooldown
period.
Service recovers
O
External Service
(e.g., Payment API)
HALF-OPEN
(Test)
• Allows a few test
requests.
• If successful close.
• If failed -+ open again.
O
SUCCESSFUL CALLS
Requests go through
normally.
O
FAILURES INCREASE
If failures exceed
threshold
(e.g., 5 failures).
threshold open.
O
CIRCUIT OPENS
All requests fail fast
(without calling
the service).
O
WAIT (COOLDOWN)
Stay open for a fixed
time (e.g., 30 seconds).
HALF-OPEN (TEST)
Allow a few test
requests.
EXAMPLE SCENARIO (Payment Service)
Multiple timeouts/errors
Payment API fails
5 times (threshold = 5).
Circuit OPEN
Next requests fail immediately
for 30 seconds (no external call).
Half-Open
After 30 seconds.
allow 1—3 test requests.
O
CLOSE OR REOPEN
If successful —i close.
If failed -+ open again.
Service Recovers
If successful.
close the circuit and
allow normal traffic.
Order Service
(calls Payment API)
KEY BENEFITS
IMPROVES
RESILIENCE
Prevents cascading
failures.
CHALLENGES / THINGS TO CONSIDER
REDUCES
LATENCY
Fails fast instead
of waiting for
timeouts.
PROTECTS
RESOURCES
Avoids unnecessary
load on failing
services.
BETTER USER
EXPERIENCE
Keeps your application
responsive.
O
O
o
Choosing the right failure threshold.
Setting an appropriate cooldown time.
Handling partial failures.
Deciding how many requests to allow in half-open state.
Not a silver bullet (need retries, timeouts, monitoring).
@ darpan.decoded

### Slide 14 (14.jpg)
DB CONNECTION
POOLING
Keep a pool of ready-to-use connections
so your app stays fast & efficient.
e WITHOUT POOLING
A new connection is created
for eyery request.
REQUEST 1
REQUEST 2
REQUEST 3
REQUEST
WITH CONNECTION POOLING
Connections are reused from a pool
of ready-to-use connections.
OPEN
1
USE
CLOSE
OPEN
USE
CLOSE
OPEN
1
1
USE
CLOSE
REQUEST 1
RETURN
REQUEST 2
CONNECTION POOL
RETURN
REQUEST 3
RETURN
CONNECTIONS
SLOW & EXPENSIVE
Too much time and resources
spent on opening/closing connections.
FAST & EFFICIENT
Reuses existing connections.
Saves time and server resources.
O REQUEST
App requests
a connection.
FASTER RESPONSE
No overhead of creating
connection every time.
HOW CONNECTION POOLING WORKS
O BORROW
O USE
Get an available
Use the connection
connection from
to execute queries.
the POOL
WHY IT MATTERS
BETTER PERFORMANCE
More efficient use of
database resources.
MORE STABLE
Prevents connection
spikes and failures.
O RETURN
Return the connection
back to the pod
REUSABLE
Same connection can be
used multiple times.

### Slide 15 (15.jpg)
EVENT-DRIVEN
ARCHITECTURE
HOW IT WORKS
EVENT BUS
CONSUMERS
CONSUME
EVENT
Services communicate by publishing
and consuming events instead of
direct API calls.
Failure in one service doesn't impact
others as events remain in the
message broker until consumers
are ready again.
Kafka and RabbitMQ are
common examples.
PUBLISHER
Order
Service
PUBLISH
EVENT
Service A
EVENT BROKER
Stores events until
consumed
EVENT-DRIVEN vs TRADITIONAL (SYNCHRONOUS)
TRADITIONAL (API CALL)
EVENT-DRIVEN (EVENT BUS)
PUBLISH
CONSUME
Service B
Service A
Service B
Service C
Tight coupling between services
Failure in one service can break the flow
Real-time calls can cause latency
COMMON EXAMPLES
kafka
WHY IT MATTERS
LOOSE COUPLING
Services are independent
and easier to scale.
Service C
Loose coupling between services
Other services continue even if one fails
Better scalability and fault tolerance
Message broker that
enables reliable messaging
RabbitMQ
Distributed event streaming
platform designed for high
throughput and scalability.
RESILIENCE
Failures don't cascade;
system stays stable.
SCALABILITY
Handles higher loads
with ease.
using queues and routing.
FLEXIBILITY
New consumers can be
added without changes.
@ darpan.decoded

### Slide 16 (16.jpg)
PAGINATION
& SORTING
Fetching thousands of records at once increases response time.
It also consumes more Heap Space on the Application Server.
Pagination returns data in smaller chunks, while sorting organizes the results
'l
based on a specific field.
PAGINATION
Breaks large results into
smaller pages.
Page Size = 10
SORTING
Arranges results based on
a specific field and order.
EXAMPLE API
HOW IT WORKS
O
CLIENT
Request a
specific page
(e.g., page=2,
size: IO)
data:
page: 2,
size: 10,
O
SERVER
Fetch only the
required records
(e.g., 11 to 20)
10 records .
O
RESPONSE
Return the data
with pagination
info
page current page number
O
CLIENT
Display the
current page
to the user
totalRecords: 129,
totalpages•. 125
UNSORTED (BY NAME)
size —Y number of records per page
totalRecords total number of records :
totalPages —i total pages available
SORTED (BY AGE ASC)
3
1
2
NAME
Charlie
Alice
Bob
AGE
28
24
30
SORT BY
AGE (ASC)
1
3
2
NAME
Alice
Charlie
Bob
AGE
24
28
30
GET /api/users?page=2&size=1Ø&sort=age& order-asc
records per page
sort by field
which page
WHY IT MATTERS
FASTER RESPONSE
Smaller data chunks =
faster processing
and delivery
LOWER SERVER LOAD
Consumes less memory
and reduces CPU
utilization
@ darpan.decoded
asc or desc
BETTER USER EXPERIENCE
Organized, easy to navigate
and view data in
manageable pages

### Slide 17 (17.jpg)
DON'T JUST SCROLL
SAVE THIS.
SAVE IT
So you can come back to it later.
SHARE IT
With your dev friends who'll thank you later.
APPLY IT
Build better systems. Write better code.
FOLLOW
@darpan.decoded for more such content
on Backend, System Design & Tech.
ONE CONCEPT AT A TIME,
YOU BECOME lox BETTER.
LET'S GROW TOGETHER
@darpan.decoded

---


## 8. 300 Backend Interview Questions & Answers (@abhi_techhub) {#8-demtomwk8sn}

﻿# Instagram Carousel: DeMTOmWk8Sn
Source: https://www.instagram.com/p/DeMTOmWk8Sn/
Slides: 20

### Slide 01 (01.jpg)
@abhi —techhub
[page 01 of 20]
300 BACKEND
INTERVIEW
QUESTIONS & ANSWERS
THE COMPLETE BACKEND INTERVIEW HANDBOOK
Beginner Advanced
WHAT YOU'LL MASTER
o
C]
Backend Fundamentals
HTTP & REST APIs
Authentication & Security
Node.js & Event Loop
Java & Spring Boot
SQL & Databases
MongoDB & NoSQL
Redis & Caching
Kafka & Message Queues
Microservices
Distributed Systems
Docker & Kubernetes
Scalability & Reliability
System Design
Client
Nginx
HTTP/HTTPS
Backend Server
Java
Node.js
Spring Boot
MySQL MongoDB Redis Kafka
AWS
Docker
Kubernetes Cloud
300 INTERVIEW QUESTIONS
With concise answers + interview tips
Designed for:

### Slide 02 (02.jpg)
@abhi-techhub
Page 02 of 20
Backend Fundamentals & Web Basics
( 15 Interview Questions & Answers )
QI.
Ans:
What is a backend ?
Backend is the server-side part
of an application that handles
business logic, database operations,
authentication and API endpoints.
Example: Node.js, Java, Python, Go, etc.
Q2. What is a frontend ?
Ans: Frontend is the client-side part of
an application that handles the Ul
and user interactions. It communicates
with the backend using APIs.
Example: React, Next.js, Angular, Vue, etc.
Q3.
Ans:
Q5.
Ans:
How does a web application work?
O) Client (browser/app) sends a request
to the server.
@ Server processes the request.
@ Server interacts with database.
@ Server sends a response back to
the client (usually JSON).
What is a server ?
A server is a computer or program
that provides resources or services
to other computers (clients) over
a network.
Ans:
Ans:
What happens when you enter a (IRL
in the browser?
DNS resolves the domain to an IP address.
@ Browser sends an HTTP/HTTPS request.
@ Request reaches the web server.
Server processes the request (may call
application server and database).
(5) Response is sent back and browser renders
the page.
What is a client ?
A client is a device or application
that sends requests to a server
and consumes the response.
Example: Web browser, mobile app, frontend
Example: Web server (Nginx), Application
server (Node.js, Tomcat).
Q7. Web server vs Application server?
Application Server
Ans:
Web Server
Handles HTTP requests Runs business logic
Executes application
Serves static files
code (e.g. Node.js, Java)
(HTML, CSS, JS, images)
Examples: N3inx, Apache Examples: Tomcat,
Node.js, Wildfly
monolithic vs Microservices ?
application.
Stateless vs Stateful ?
Q8.
Ans:
QIO.
Ans:
Stateless
No session stored
on server
e Each request is independent
o Easy to scale
, Example: REST APIs
Stateful
Session/state stored
on server
e Server remembers
client state
Harder to scale
• Example: Traditional
web apps, WebSocket
sessions
Synchronous vs Asynchronous ?
Ans:
Monolithic
Single codebase
• All features in one app
• Easier to develop initially
o Hard to scale & maintain
Business
Microservices
Split into small services
• Each service is independent
o Easier to scale and maintain
o Complex deployment
Order payment
User
Service Service
Service
Synchronous
Request waits for
response
Blocking
• Simpler to implement
Request
Client
Server
Asynchronous
• Does not wait for response
Non-blocking
e Better for high-concurrency
systems
Request
Client

### Slide 03 (03.jpg)
@abhi—techhub
C Page 03 of 20]
HTTP, HTTPS & Web Protocols
( 15 Interview Questions & Answers )
QI.
Ans:
What is HTTP ?
HTTP (Hyper Text Transfer Protocol)
is an application layer protocol used
to transfer data between client and
server. It works on a request-response
model and is stateless.
Q2. What is HTTPS and how is it different
from HTTP ?
Ans: HTTPS is a secure version of HTTP that
uses TLS/SSL encryption to protect data
in transit. It ensures confidentiality,
integrity and authentication.
HTTP Request
HTTP Response
Feature
Securit
Port
HTTP
NO encryption
80
Client
Server
Data Safety Not secure
HTTPS
Encrypted (TLS/SSL)
443
Secure
Use Case Internal/Non-sensitive Production/Sensitive
Q 3. What are the different HTTP methods ?
Common HTTP methods are:
Ans:
Retrieve data
GET
—G Create new resource
POST
— update entire resource
PUT
partially update resource
PATCH -
TÉ — Delete resource
Get only headers
HEAD
— Get supported methods
OPTIONS
Q 5. What are HTTP headers ? Give some examples.
HTTP headers contain metadata about the
Ans:
request or response.
Ans:
lxx
2xx
3xx
4xx
5xx
Ans:
Ans:
What are HTTP status codes ? Give some
important ones.
HTTP status codes indicate the result of a
request. They are grouped into 5 categories.
Informational 100 Continue
Success
Redirection
Client Error
Server Error
200 0K, 201 Created
301 Moved, 304 Not Modified
400 Bad Request, 401 Unauthorized
403 Forbidden, 404 Not Found
500 Internal Server Error
502 Bad Gateway, 503 Service Unavailable
Header
Content-T pe
Authorization
Acce t
User-Agent
Cache-Control
Set-Cookie
Pur se
Type of data (e.g. application/json)
Auth token (e.g. Bearer
Size of the re uest/res onse bod
Type of response expected
Client information (browser/ap )
Caching rules
Set cookie in browser
Q 7. What is CORS ? Why is it needed ?
CORS (Cross-Origin Resource Sharing) is a
Ans:
security mechanism that allows a server
to specify which domains can access its
resources. Browsers block cross-origin requests
by default to prevent malicious attacks.
Frontend
Backend
(https://app.com)
(https://api.com)
Q 9. What is the difference between
What are cookies and how do they work ?
Cookies are small pieces of data stored in
the browser. They are sent with every
request to the same domain and are often
used for session management, authentication
and tracking.
Set-Cookie Header
Set-Cookie: sessionId=abc123;
Http0nly; Secure; Path=/; Max-Age=3600
What is a WebSocket ?
WebSocket is a full-duplex communication
protocol that allows real-time, bidirectional
communication between client and server
over a single, persistent connection.
Persistent Connection
Server
Client
Bidirectional (Real-time)
xu server and a reverse proxy .

### Slide 04 (04.jpg)
@abhi—techhub
C Page 04 of 20
REST API & API Desi n
( 15 Interview Questions
& Answers )
What are the principles of REST ?
QI.
Ans:
Ans:
Q5.
What is a REST API ?
REST (Representational State Transfer)
is an architectural style for designing
networked applications. It uses standard
HTTP methods to perform CRUD operations
on resources and is stateless.
HTTP Request
REST API
Client
JSON Response
What are the HTTP methods used in REST APIs ?
\ , Ans:
Ans:
Ans:
(S)
(3)
(4)
(5)
(6)
(9)
Stateless communication
Client-server architecture
Uniform interface
Resource-based URLs
Use of standard HTTP methods
Representations (JSON/XML)
Cacheable responses
Layered system
What is the difference between PUT and PATCH ?
Method
GET
POST
PUT
PATCH
DELETE
Idempotent?
Purpose
Retrieve resource
Create resource
Update entire resource
Partially update resource
Delete resource
Yes
No
Yes
No
Yes
PUT
Re laces the entire resource
Requires full data
Idem tent
Used when you want to
overwrite the resource
Example: Update user
completel
PATCH
Partially u dates resource
Re uires only modified data
Not always idem otent
Used for partial updates
Example: U te only
user's emai
What are HTTP status codes ?
HTTP status codes indicate the result of a
Ans:
request. They are grouped into 5 categories.
What is the difference between 401 and 403 ?
0 401 Unauthorized: Client is not
authenticated. Needs to provide valid
credentials.
0 403 Forbidden: Client is authenticated
but does not have permission to access
Category
Informational
Success
Redirection
Client Error
Server Error
Range
lxx
2xx
3xx
4xx
5xx
Examples
100 Continue
200 0K, 201 Created
301 Moved, 304 Not Modified
400 Bad Request, 401 Unauthorized,
404 Not Found
500 Internal Server Error,
502 Bad Gateway
the resource.
401 Unauthorized
Not authenticated
Provide valid token/credentials
Example: Invalid or missing
token
403 Forbidden
e Authenticated
• NO permission to access
e Example: User does not
have admin rights
Q 7. How do you design a good REST API ?
Ans:
(5)
Use meaningful and resource-based URLs
Follow standard HTTP methods
Use proper status codes
Version your APIs (e.g. /vl)
Use pagination for large data
Implement filtering, sorting, searching
Follow consistent naming conventions
Use proper error handling and messages
Ans:
What is API versioning ? Why is it needed?
o API versioning allows you to maintain multiple
versions of an API (e.g. /vl/users, /v2/users).
It is needed to introduce breaking changes
without affecting existing clients.
Versioning Strategies
URL Versioning: /vl/users
Header Versioning: Accept: application/vnd.app.vl+json
Query Parameter:
Content Negotiation: Based on media type

### Slide 05 (05.jpg)
C Page 05 of 20]
Authentication & Authorization
( 15 Interview Questions
QI.
Ans:
User
Ans:
Ans:
8
User
Q7.
Ans:
What is authentication and authorization ?
Authentication verifies who you are
O
(identity), while authorization determines
what you are allowed to access (permissions).
i Q2.
Ans:
& Answers )
What is JWT and how does it work ?
O JWT (JSON Web Token) is a compact,
self-contained token used for authentication
and authorization.
O It contains user information in JSON format
and is digitally signed.
The server verifies the signature to ensure
the token is not tampered with.
Authentication
(Who are you?)
Authorization
(What can you do?)
Resource
JWT Structure
header. payload. signature
Client
sends JWT
in Authorization
header
Server
Verifies signature
and grants access
What are the advantages of JWT ?
O
O
Stateless (no session storage required)
Can be used across multiple services
Self-contained (contains user information)
Works well for microservices
Supports token expiration
Lightweight and compact
Ans:
Ans:
Ans:
What is the difference between
session-based authentication and JWT ?
Feature Session-based
Storage Server-side (session store) Client-side (token)
Scalability Harder (needs shared store) Easier (stateless)
Security More secure (server control) Needs proper handling
Performance Store lookup required No store lookup
Use Case Traditional web apps Modern web & mobile apps
What is the difference between access token
and refresh token ?
What is OAuth 2.0 and where is it used ?
O OAuth 2.0 is an authorization framework
that allows third-party applications to access ,
user resources without sharing credentials.
O It is commonly used for social login (Google,
GitHub, Facebook), and in APIs.
2. Get Access Token Auth Senjer
(Google, etc.)
Your App
(API)
Feature
Purpose
Lifetime
Usage
Security
Example
Access Token
Used to access protected
resources
Short (e.g. 15 min)
Sent with every request
Limited impact if leaked
JWT with short expiry
Refresh Token
Used to get a new
access token
Long (e.g. days/weeks)
Used only when access
token expires
More sensitive, should
be stored securely
Opaque token or JWT
with long expiry
How do you securely store passwords ?
O Passwords should never be stored in plain text.
Use strong hashing algorithms like bcrypt,
scrypt or Argon2.
Always use a unique salt for each password.
O Use a sufficient cost factor (e.g. bcrypt with
10-12 rounds).
What is bcrypt and why is it used ?
bcrypt is a password hashing algorithm designed
O
to be slow and computationally expensive.
O It uses a salt and multiple rounds of hashing,
making it resistant to brute-force attacks.
Example (Node.js - bcrypt):
const bcrypt = require('bcrypt');
const salt await bcrypt.genSalt(12);
const hash = await bcrypt.hash(password, salt);
Example:
const bcrypt require('bcrypt');
const hashedPassword = await bcrypt.hash('mypassword', 12);
const isMatch await bcrypt.compare('mypassword', hash);

### Slide 06 (06.jpg)
@abhi—techhub
[Page 06 of 20]
Node.js Fundamentals (1/2)
( 15 Interview Questions & Answers )
QI.
Ans:
What is Node.js ?
Node.js is a JavaScript runtime built on
Chrome's engine that allows us to run
JavaScript on the server-side. It is
event-driven, non-blocking and uses an
event loop for asynchronous operations.
What are the key features of Node.js ?
Ans:
Ans:
O
O
O
V8 Engine
JavaScript S
(Chrome)
Code
Event-driven and non-blocking 1/0
Built on V8 JavaScript engine
Single-threaded but highly scalable
Large ecosystem (npm)
Cross-platform
Suitable for real-time applications
(chats, streaming)
Same language for frontend and backend
(JavaScript)
Lightweight and fast
Ans:
Ans:
(Runtime)
How does Node.js work ?
Node.js runs JavaScript code using engine.
Uses an event loop to handle asynchronous
operations.
Offloads 1/0 operations (file system, network,
DB) to Iibuv (thread pool).
Once the operation is complete, the callback
is pushed to the event queue.
Event loop picks it from the queue and
executes It.
What is npm ?
npm (Node Package Manager) is the default
package manager for Node.js. It is used to
install, manage and share JavaScript packages
(libraries).
What is the V8 engine ?
V8 is a high-performance JavaScript engine
developed by Google. It compiles JavaScript
into machine code for faster execution and
is used in Chrome and Node.js.
V8 Engine
Execute
JavaScript (Compile to (Faster
Machine Code)
Performance)
Q6. What is a module in Node.js ?
A module is a reusable piece of code.
Ans:
Node.js uses the CommonJS module system
(by default) with require and module. exports,
Common Commands:
npm install <package>
DP!! install
npm uninstall
npm update
— Initialize a project
- Install a package
- Install all dependencies
- Remove a package
- Update a package
Example (CommonJS):
// math.js
function add(a, b) {
return a + b;
module.exports = { add } ;
// app.js
You can also
use ES Modules
(import/export)
in modern
Node.js
(with .mjs or
Q 7. What is the difference between require and import ?
Ans:
Ans:
Feature
Syntax
Module Type
Loading
File Extension
Use Case
require (CommonJS)
const x = require('x')
CommonJS
(default in Node.js)
Synchronous
import (ES Modules)
import x from 'x'
ES Modules
(modern)
Asynchronous
.js or .mjs
or "type": "module"
const { add }
= require(' ./math ' ) ;
type: "module")
console. 3)); // 5
Q8. What is a callback function ?
A callback is a function passed as an argument
Ans:
to another function, which is executed after
a certain operation is completed.
Example:
(err, data) {
fs.readFiLe('file.txt', lutf8' ,
if (err) {
console.lpg( ' Error:
err);
} else
Older Node.js projects Modern Node.js projects
What is the difference between synchronous
and asynchronous code in Node.js ?
QIO.
Ans:
console. log( 'Data:' ,
data) ;
What is the fs module and how is it used ?
The (file system) module is used to work
with files and directories in Node. is.

### Slide 07 (07.jpg)
@abhi—techhub
C Page 07 of 20
Node.js Advanced & Event Loo (2/2)
( 15 Interview Questions
Ans:
What is the Node.js event loop Q
The event loop is a mechanism in Node.js
that handles asynchronous operations
using a single thread. It offloads time-
consuming tasks to the Iibuv thread pool.
JavaScript
Code
(Single Thread)
Event Loop
(Handles
Callbacks)
Iibuv Thread Pool
(For 1/0, file system,
network, etc.)
Ans:
Ans:
Ans:
& Answers )
How does the event loop work ?
Executes synchronous code in the call stack.
Offloads async operations to Web APis
or Iibuv.
(3) When the operation is complete, its callback
is added to the appropriate queue.
(O Event loop checks the queues and pushes
the callback to the call stack.
(b) The callback is executed.
What is the difference between setTimeout,
setlmmediate and process. nextTick ?
Feature SetTimeout setlmmediate process. nextT1ck
Execution Runs in Timers Runs in Check Runs before
next event loop
Q3.
Ans:
(S)
Ans:
What are the phases of the Node.js event loop ?
The event loop has the following phases:
Executes setTlmeout() and setlnterval()
Timers
Executes 1/0 callbacks deferred
Pending Callbacks
to next loop iteration
( Idle, preparé — Internal use (rarely used)
Retrieves new 1/0 events, executes
Poll
1/0 callbacks
Executes setlmmediate() callbacks
Check
use CallbacG)Ä Executes close event callbacks
Explain the execution order of the following
console. Log( Start ' ) ;
console. log(' setTimeout'), O);
setlmmediate(() console. log(' setlmmediate
process . next console. log( 'next Tick'));
console. log('Promise'));
Promise. resolve() .
console. Log( End');
Order
phase
iteration
Output (most common) :
S) Start
@ End
@ nextTick
Promise
Minimum delay No minimum No delay
Delay
(higher priority)
Oms)
delay
Use Case Delay execution Execute after Execute before
other callbacks
1/0 events
What is the Iibuv thread pool ?
O Iibuv is a C library used by Node.js to handle
asynchronous 1/0 operations.
O It provides a thread pool (default size: 4) for
tasks like file system operations, DNS lookups,
crypto, compression, etc.
You can change the thread pool size using the
environment variable: IN-THREADPOOL_SIZE,
Iibuj Thread¯Pa
(default size: 4)
Note: The order of
setTimeout and
setlmmediate can vary
depending on the
environment (e.
Node.js
(Event Loop)
Thread 2
Thread 3
Thread 4
1/0 Operations
(file system,
DNS, crypto,
compression, etc.)
set Timeout (or setlmmediate)
main module vS O
(O setlmmediate (or setTimeout)
callback).
Q7. What is the difference between blocking
and non-blockin 1/0 ?
Ans:
Blocki 1/0
Blocks the execution
thread until the operation
completes
Slower and less efficient
Used in traditional programming
models
Example: Synchronous file read
Non-blockin 1/0
Does not block the execution
thread, uses callbacks or
romises
Faster and more efficient
Used in Node.js (event-driven)
Example: fs.readFile() in
Q8. What are streams in Node.js ?
Streams are used to read Or write data in chunks
Ans:
instead of loading the entire data into memory.
Useful for handling large files, network requests,
etc.
Types: Readable, Writable, Duplex, Transform.
Transform
Readable
pipe() Writable
pipe()
Stream
Stream
Stream
(e compression)
(e.g. destination)
(e.g. file)

### Slide 08 (08.jpg)
@abhi-techhub
C Page 08 of 20
Java & JVM Backend Conce ts
( 15 Interview Questions
Ans:
O
Ans:
What is Java and what are its keg features ?
Java is a high-level, object-oriented
programming language developed by Sun
Microsystems. It is platform-independent
and Widely used for backend development.
Ke Features
Ans:
Ans:
Ans:
Ans:
& Answers )
What is JVM, JRE and JDK ?
JVM (Java Virtual Machine): Executes
Java b tecode.
JRE (Yava Runtime Environment): JVM +
standard libraries (to run Java programs).
JDK (Java Development Kit): JRE +
development tools (javac, debugger, etc.)
(to develop and run Java programs).
Object-oriented
Platform independent
(Write Once Run Anywhere)
Robust and secure
Multithreading support
Rich standard library
High performance
(with WM)
O Backward compatibility
Wide community support
JDK (Development Tools)
JRE (Libraries + JVM)
JVM
(Executes Bytecode)
JDK JRE > JVM
Automatic memory management
(Garbage Collection)
What is the Java compilation and execution
process .
a) Write source code (.java file).
@ Compile using javac (converts to bytecode).
(S) Bytecode (,class) is executed by JVM.
A) JVM interprets/compiles bytecode to
machine code (using JIT compiler).
What are the different types of memory areas
in JVM ?
Memory Area
Method Area
Heap
Stack
PC Register
Used For
Stores class metadata, static variables,
method b tecode
Stores objects and instance variables
Stores method calls, local variables
Stores address of current instruction
.java file
.class file
JVM
javac
(Source Code) (Compiler) (Bytecode) (Execution)
Q 5. What is garbage collection in Java ?
Machine
Code
Native Method Stack Used for native (C/C++) method calls
Differentiate between Stack and Heap memory
Garbage collection is an automatic memory
Ans:
management process in JVM that removes
objects that are no longer referenced.
Popular GC Algorithms:
O
O
Ans:
Serial GC (for small applications)
Parallel GC (default, for throughput)
CMS (Concurrent Mark Sweep)
- old gen
GI GC (Garbage First) - default for large apps
ZGC (low latency, large hea
Shenandoah (low pause time
What is the difference between and equals() ?
in Java.
Stack M
Stores method calls and
local variables
Size is small
Managed automatically
(method call ends)
Faster
Thread-specific
Heap Memo
Stores Objects and instance
variables
Size is large
Mana ed by Garbage
Collec r
Slower than stack
Shared among all threads
(Equality Operator)
Compares memory reference
(for 0b•ecEs)
Used for primitive types
and objec€ references
Faster
Cannot be overridden
equals() Method
Compares content of objects
(usuall overridden)
Used for objects (String, custom
ob•ects, etc.)
Sli htl slower
Can be overridden
What is a constructor in Java ? What are its types ?
A constructor is a special method used to
o
initialize objects.
O It has the same name as the class and does
not have a return type.
Types: Default constructor, Parameterized
constructor, Copy constructor (custom).
Example:
String a new
String b = new
System.out.println(a b)
// false (different objects)
// true (sme content)
Example:
class User {
Strin name;
{ this.name = "Unknown" ; } // Default
User
User(String name) { this.name = name;
) // Parameterized

### Slide 09 (09.jpg)
Page 09 of 20
Databases & SQL for Backend
( 15 Interview Questions
& Answers )
What is the difference between SQL and NoSQL ?
Ans:
Ans:
Ans:
What is a database and what are its types
A database is an organized collection of
structured data stored and managed efficiently.
Types:
Relational Database (SQL) - MySQL, PostgreSQL,
Oracle
NoSQL Database — MongoDB, Cassandra,
DynamoDB
O In-Memory Database - Redis
Columnar Database — ClickHouse
What are the ACID properties ?
All or nothing. Either all operations
Atomicity
Ans:
Ans:
Ans:
I Ans:
QIO.
Feature
Data Model
Schema
Scalability
Transactions
Examples
SQL (Relational) NoSQL (Non-Relational)
Tables (Structured) Document, Key -Value,
Fixed schema
Vertical scaling
ACID compliant
Column, Graph (Unstructured)
Flexible schema
Horizontal scaling
Usually eventual consistency
MySQL, PostgreSQL, MongoDB, Cassandra,
Redis, DynamoDB
Oracle
Consistency
Isolation
Durability
succeed or none.
Database remains in a valid state
before and after the transaction,
Concurrent transactions do not
interfere with each other.
Once committed, the data is
permanently stored.
What is normalization ? Why is it used ?
Normalization is the process Of organizing data
in a database to reduce redundancy and improve
data integrity.
It divides large tables into smaller tables and
defines relationships between them.
Normal Forms:
Normal Form
INF
2NF
3NF
BCNF
Condition
Eliminate duplicate columns, atomic values
INF + NO partial dependency
2NF + No transitive dependency
Stronger version of 3NF
What is indexing ? How does it work ?
An index is a data structure that improves the
speed of data retrieval operations.
O It works similar to the index in a book, allowing
the database to quickly locate rows without
scanning the entire table,
What is the difference between INNER JOIN
and LEFT JOIN ?
LEFT JOIN
INNER JOIN
(Returns matching records) (Returns all from left table)
Query
SELECT *
FROM users
WHERE id = 10
Index
(B-tree / Hash)
Locate row
quickly
(without full
table scan)
Only common records
from both tables
All records from left table
and matching from right table
(null if no match)
What is the difference between DELETE, TRUNCATE
and DROP ?
Explain the different types of indexes ?
Ans:
Feature
Type
DELETE TRUNCATE
DML
DDL
Removes Selected rows
All rows
DROP
DDL
Entire table
No
WHERE clause
Rollback
Resets identity
Performance
Yes
Yes
No
Slower
No
No (in most DBs)
No
Yes
Faster
Fastest
Index T pe
Primary Index
Unique Index
Composite Index
Full-text Index
Hash Index
B-tree Index
Bitmap Index
Spatial Index
Use Case
Automatically created for PRIMARY KEY
Ensures all values are unique
Index on multiple columns
Used for text search (eg. in MySQL)
Used in memory databases (e.g. Redis)
Most common, used in MySQL, PostgreSQL
Used for low-cardinality columns
Used for geospatial data
Write a SQL query to find the second highest salary
Write a SQL query to find duplicate records based

### Slide 10 (10.jpg)
@abhi—techhub
Page IO of 20]
Ex ress. •s Fundamentals (1/2)
( 15 Interview Questions
Ans:
What is Express.js and why is it used ?
Express.js is a minimal and flexible web
application framework for Node.js.
O It provides a set of features to build
web servers, REST APIS and web applications
easily.
O It handles routing, middleware, request/response
Objects and many Other utilities.
O It is lightweight and unopinionated.
HTTP Request
Ans:
Ans:
(GET / POST
Client Express.js
(Browser / App) Server
HTTP Response
(JSON / HTML)
Q 3. What is middleware in Express.js ?
O Middleware functions are functions that have
Ans:
access to the request (req), response (res) and
the next function in the request-response cycle.
They can execute code, modify the request/response
objects, end the request-response cycle or call
& Answers )
What are the key features of Express.js ?
Minimal and lightweight
Routing for handling different endpoints
Middleware support
Easy integration with databases (MongoDB, MySQL, etc.)
Template engine support (EJS, Pug, etc.)
O Error handling
O Built-in methods for request and response
Large community and rich ecosystem (NPM packages)
What is routing in Express.js ? How do you define
routes ?
Routing is used to handle client requests (URLs)
and map them to specific functions.
O We can define routes using HTTP methods like
GET, POST, PUT, DELETE, etc.
Example:
const express require( 'express i);
const app = express();
(req, res)
app.get('/',
Home page');
app.post(' /user', (req, res)
res.send( ' Create User');
Common HTTP Methods:
GET - Read data
IO POST - create data
PUT - Update data
DELETE - Delete data
PATCH - Partial update
the next middleware.
Example:
const express = require( express'),
= express();
const app
// Simple middleware
res, next) {
Common Use Cases: I
Logging
, O Authentication
O Request parsing
Q6. How do you handle errors in Express.js ?
O Error handling
console. log(' Request URL: ' , req.url);
Errors can be handled using error-handling
next(); // Pass control to next middleware O CORS
Ans:
Static file serving
middleware with 4 arguments (err, req, res, next).
O It should be defined after all routes.
What is the difference between app.use() and a
route middleware ?
Ans:
Feature
Scope
Usage
Execution
Example
app.use()
Route Middleware I
Applies only to specific I
Applies to all routes
(global or path-specific) route
app. use (middleware)
app.9et(• ,
middleware, handler)
Runs for every matching Runs only for that
rticular route
request
Example:
req, res, next) {
console. error(err. stack) ;
res. status (500).
message: 'Something went wrong!'
error: err. message
D,
Key Points:
O Needs 4 parameters
Used for central
error handling
Can handle sync
and asgnc errors
Q 7. How do you parse JSON data m Express.js ?
Use built-in middleware to parse
Ans:
JSON request bodies.
O parses incoming requests with JSON payloads
and makes the data available in req.body.
Q 8. How do you serve static files in Express.js ?
O Use express .static() middleware to serve static
Ans:
files like HTML, CSS, images, etc.
Example.
const express = require( 'express');
const app = express();
// parse JSON body
(req, res) {
app. post(' /user' ,
console. Log(req.body);
Other Parsers:
express. urlencoded()
(for form data)
express.
(for text data)
Example:
app.use(express. static( public ) ) ;
// Access files like:
// http://localhost:3@00/index.html
// http://localhost;3€@Ø/style.css
Folder Structure :
/ proj ect
public/
index. html
style. CSS
Image. png
app.JS

### Slide 11 (11.jpg)
Ex ress.js Fundamentals (2/2)
( 15 Interview Questions & Answers )
QI. How do gou structure a typical Express.js application? I Q2. What is the purpose of app.js and server.js ?
@abhi—techhub
. env
Page 11 of 20]
A well-structured Express.js application usually
Ans: follows a modular structure with separate folders
for routes, controllers, models,
Project Structure:
/ project
h src
routes/
controllers/
- models/
middleware/
- utils/
app.Js
server.js
package .json
middleware, and utils.
Define routes
Business Logic
Database models
Custom middleware
Helper functions
Express app setup
Start the server
app.js is used to configure the Express application
Ans:
(middleware, routes, error handling, etc.).
O server. j; is used to start the HTTP server and
listen on a specific port,
app .js
= require( express
const express
const app express();
app. use(express. json());
app.use(' /api/users', userRoutes);
module. exports app;
server.js
const app require(' ./app');
const PORT process .env.PORT
11 3doe;
app.listen(PORT, ( )
console. log(
' Server runnin
on port ${POR})'
Q3. HOW do you connect Expressos With a database
(e.g. MongoDB) ?
Ans:
O We can use libraries like mongoose (for MongoDB)
to connect Express.js with a database.
Example (MongoDB):
const mongoose = require('mongoose•);
mongoose. connect(process.env.MONG0 URI)
Other Databases:
O MongoDB mongoose
O MySQL mgsq12
PostgreSQL pg
Q4. What are controllers in Express .js
Controllers contain the business logic for handling
Ans:
requests.
They keep routes clean and maintainable.
Example:
// controllers/userControlLer.js
= async (req, res) z
const getUser
try {
const users await user. find();
res. json(users) ;
} catch (err) {
res. status(500) error: err. message
module. exports = { getuser
. console.109('MongoDB conn;cted'))
.catch(err ccnsole.error('Cmrection error:' , a-r)); O Redis redis
Q5. What are models in Express.js (with MongoDB) ? I
Models define the structure of data in the database
Ans:
using a schema.
O In Mongoose, we create a schema and compile it
into a model.
Example:
require( 'mongoose' );
Const mongoose
const userSchema new mongoose .
name: String,
email: { type: String, unique: true } ,
age: Number
D,
module. exports = mongoose. model ('User' , userSchema);
Q 7. How do you implement error handling in Express.js ?
We can use a global error handling middleware
Ans:
with 4 parameters (err, req, res, next).
It should be defined after all routes.
Ans:
How do you validate request data in Express.js ?
We can validate request data using libraries like
express-validator or Joi.
O It helps {0 ensure that incoming data is correct
and prevents invalid data from reaching the business logic.
Example (express-validator):
const { body, validationResuLt } =
require( express-validator' ) ;
app. post(' /user',
body( 'email ' email'),
(req, res)
- validationResuLt(req);
const errors -
if (!errors. isEmpty()) {
return errors: errors. array() D;
) // proceed if valid
Q 8. What is the difference between synchronous and
asynchronous route handlers ?
Ans:
Feature
Execution
Performance
Use Case
Example
Synchronous
Asynchronous
Example:
// Global Error Handler
req, res, next)
console. error(err. stack) ;
res. status(530).
message: err. message I I
Blocks the event loop Non-blocking
'Internal Server Error' ,
Slower
Simple tasks
Simple calculations
Faster
1/0 operations
(Database, API calls, etc.)
Fetching data from DB

### Slide 12 (12.jpg)
@abhi—
techhub
C Page 12 of 20
Ex ress.js Advanced Conce ts (1/2)
( 15 Interview Questions & Answers )
Ans:
What is cookie and how do you use it in Express.js? I
A cookie is a small piece of data stored in the
user's browser
It is used to maintain session staEe, store user
Q2 What is session in Express.js and how is it different
from cookie ?
A session stores user data on the Server, while cookie
Ans:
stores data on the client.
Session is more secure as the actual data is stored on
server, and only a session ID is stored in the cookie.
We use express-session middleware to manage sessions.
preferences, etc.
We use the cookie-parser middleware
to read and set cookies.
const cookieParser re uire(' cookie-parser);
require 'express');
const express
cons± app express();
// Set a cookie
app.get(' /set', (req, res) {
res.cookie('token', 'abc123' { http0nly: true,
maxAge: 24 * 60 * 60 * 1600 1);
res.send('Cookie set');
// Read a cookie
app.get(t 'get', (req, res) {
console. log(req. cookies. token?}
in Express.js
Common Options:
O http0nlg
O secure
maxAge
O expires
O sameSite
Feature
Storage
Data Size
Securit
usage
1m lementation
Example (Session)
Cookie
Client (Browser
Limited (4KB
Less secure
Store small daca
cookie- rser
Session
Server
Larger
More secure
Manage user sessions
ex
const session require( 'express-session');
app. use(sess
secret: ,
resave: false,
saveUnhitialized: true
(req, res) {
req.session.user { id: l, name: l;
res.sendCUser logged in');
D;
ress-sesston
Session Data:
O Stored on server
Access using
req. session
Session ID stored L
in cookie
(connect.sid)
Ans:
What is CORS and how do gou enable it in Express.js ?
C CORS (Cross-Origin Resource Sharing) allows a web
application running on one origin to access resources
from another origin.
We use the cors middleware to enable CORS in Express.js.
Q 4. HOW do you handle file uploads in Express.js ?
O We use muller middleware to handle file uploads
Ans:
in Express.js.
It parses multipart/form-data and provides access
Example:
require('cors');
const cors
const app express();
// Allow all origins
app.
// Allow specific orlgin
app.
origin: 'http://localhost:3000' ,
methods: C' GET'
, 'POST'],
credentials: true
Common Options:
Origin - allowed Origin
methods - allowed HTTP
methods
O credentials - allow
cookies/auth headers
O allowedHeaders - custom
headers
to the uploaded files.
Example
= require( 'muller');
const multer
consE upload z
desi: •uploads/'
app.post(• /upload', upload. single( 'file'),
(req, res) {
console.
res. send('
ile uploaded');
D;
req.file Properties:
fieldname - name
of the field
O originalname -
original file name
O path - path on server
mimetope - file type
size - file size
Q 5. How do you use environment variables in Express.js ?
We use the dotenv package to load environment
Ans:
variables from a . env file.
It helps in keeping sensitive information like DB
credentials, API keys, etc., secure.
Q 6. How do you structure a large Express.js application ?
We can use the MVC pattern with separate folders
Ans:
for routes, controllers, models, middlewares, etc.
Example :
// . env file
PORTz3000
JM-SECRETzabcdef
require
const PORT -
rocess. env. PORT;
log(P0kT);
Benefits:
O Keep secrets out of code
Different configs for
different environments
Easy to manage
Wldelg used in production
Project Structure:
Ipro •ect
controllers/
- models/
- routes/
— middlewares/
- utils/
app.Js
— server. JS
package. j son
Benefits :
O Modular and scalable
Easier to maintain
O Separation of concems
Better for team development
Q 7. What is authentication and how do you implement
it in Express.js '7
Ans:
Authentication verifies the identity Of a user.
We can use JWT (JSON Web Token) for stateless
authentication in Express.js,
Example (JWT) :
const = require(' jsrmoktoken');
Common Use Cases:
User login
Q 8. How do you implement rate limiting in Express.js ?
Rate limiting restricts the number of requests from
Ans:
a client in a given time window.
We use express-rate-limit middleware.
Example
const Limiter
WindcmHs: 15 • 60 • 1000 , // 15 minutes
max: ICO,
// 100 requests per IP
message: 'Too many requests, try again Later:

### Slide 13 (13.jpg)
C Page 13 of 20
Express. •s Advanced Conce ts (2/2)
( 15 Interview Questions & Answers )
Ans:
How do you implement input validation in
Express.js ?
We can use express-validator middleware
to validate and sanitize input data.
It helps prevent invalid or malicious data
from entering the application.
Q2. How do you implement pagination in Express.js ?
We can use query parameters like page and limit
Ans:
to paginate results from database.
It improves performance and user experience.
Example:
Response Format:
app.get(• /praducts' , async (req, res)
const page = parselnt(req. query.page) 11 1;
Example (express-validator):
const body, )
require( express-validator'
app .post( /user' ,
body( 'name').isLen mina. 3 . withMessage( •Name
must be at leas? 3 characters') L,
body( . withMessage( ' Invalid email'),
(req, res)
validationResult(req);
const errors
return res.sta us 400) errors: errors . array() D;
res.send('Valid input');
Q 3. How do gou Implement file download in Express.js ?
We can use the res.download() method to send
Ans:
a file For download.
IE sets appropriate headers automatically.
Example :
app.get( , (req, res)
const filePath = path. 'files'
, 'notes .pdf');
res LePath, 'express_notes.pdf' , (err)
if (err) {
console. error(err) ;
res.status(5G0) . send( ' Error downloading file'
Q 5. How do you implement API versioning in Express.js ?
O We can use URL based versioning, header based
Ans:
versioning or query parameter based versioning.
URL based versioning is most common.
Example (URL Versioning).
Versioning Approaches •
app .use(' /api/vl' , require(• ./routes/vl' ));
app.use( '/api/v2' , require(• ./rouEes/v2' I O URL based
const limit parselnt(req. query.Limit) 11 10;
const skip • (page - l) * limit;
const products await Product. find()
. skip(skip)
res.json({ page, limit, products });
"page": 1,
"limit. n: IO,
" products" •
{ "id": 1, "name" .
" Laptop" l,
{ "id": 2, "name'.
"Phone" }
Q 4. How do you implement logging in Express.js ?
O We Can use middlemre like morgan, winston or Pino
Ans:
for logging HTTP requests and errors.
O It helps in debugging and monitoring the application.
Example (morgan) :
require(
const morgan
require( express' ) ;
const express
const app express();
// Log m dev format
app. ' dev '
// Log in combined format (production)
// app. ' combined • ) ) ;
app.get( '/' , (req, res) {
res.send( 'Logging enabled');
Morgan Log Output:
GET /api/user 200 12ms
POST /api/109in 201 34ms
GET /api/products 200 8ms
Q 6. How do you implement request timeout in Express.js ?
We can use middleware like connect-timeout Or
Ans:
implement custom timeout using set Timeout.
O helps in handling long running requests.
// routes/vl/user.js
router .get(' / user', (req, res)
res.send( 'User API VI');
( /api/vl )
Header based
I (Accept-Version )
Query parameter
11
Example (connect-timeout) :
require( connect-timeout v);
const timeout
const express require( express');
const app • express();
res. next) (
if (req.timedout)
Key Points:
Set appropriate
timeout duration
Handle timeout
errors gracefully
return 'Request Timeout'); O Useful for Iona
running DB/Apr calls
next();
Ans:
How do you implement compression in Express.Js ?
O We can use com ression middleware to compress
response bodies {zip).
reduces the size Of response and improves
performance.
Ans:
How do you implement security best practices ?
O We can use Helmet, CORS, input validation,
rate limiting, HTTPS, and environment variables.
It heed in protecting the application from common
vulnerabilities.
Example :
const comprssicn require( compression );
const express require( express
const app express();
app.
app.get('/', (req, res)
send( enabled i);
n;
O Reduces response size
Improves performance
O Saves bandwidth
O Works with JSON,
HTML, etc.
Example (Helmet):
const helmet require( 'helmet');
express();
const app
// Other security middleware
app.
Common Security Middleware
helmet - Secure headers
cors - CORS protection
rate-limit - Prevent abuse
express-validator - Input
validation
hpp - Prevent parameter
Q 9. How do you handle database transactions in Express.js ?
We can use transactions to ensure data consistency
app. windowMs: 15 • 60 • ICOO, max:IOC)) pollutiorL
O dotenv - Environment variables
Q IO. How do you deploy an Express.js application ?

### Slide 14 (14.jpg)
@abhi—techhub
C Page 14 of 20
Ex ress. •s Advanced Conce ts (3/3)
( 15 Interview Questions & Answers )
QI. How do gou implement caching in Express.js ?
We can use middleware like node-cache or Redis
Ans:
to cache responses and reduce database calls.
improves performance for frequently accessed data.
Q2. HOW do gou implement email Sending in Express.js ?
Ans:
We can use libraries like nodemailer to send emails
from our Ex ress application.
It's common used for OTP, notifications, password
reset, etc.
Example (node-cache) :
const NodeCache require('node-cache•);
cache = D;
app.get(• {products', (req. res)
const cachedData cache.get(• products');
if (cachedData) (
return res.json(cachedData);
const data asait Product. find();
cache. set( 'products', data);
res.json(dafa);
Caching Options:
O node-cache
(in-memory)
Redis (distributed)
Memcached
O Database caching
Example (Nodemailer):
const nodenailer
const transporter
service: •gmail•,
user; process. env.EhAlL,
pass: process.
app.post(' /send•email' ,
async (req,
const railOptions
from: process. env.
to: req.bodv.to,
subject: 'Test Email',
text: 'Hello from Express.js•
res)
await transporter. sendHail(nailOptions);
sent');
Use Cases:
OTP verification
Password reset
Notification emails
O Welcome emails
Other Services:
Gmail
SendGrid
Mailgun
e AWS SES
file load with Cloud storage
We use mutter handle file uploads and
Ans:
AWS SDK to upload files to S3.
It is commonly used to store images,
Example (AWS S3) :
const rulter
require(
const ( S3Client, PutObjectCocnand
require( 'Gaus-sdk(client-s3'
const upload z nultera storage;rulter.nenorystora
const s3 region: 'ap- south-I • ;
app.post(' iuplaad' , upload.singLeCfiIe' async(req,
const arams '
Buctet: process. env.AWS_BUCKET,
Key: Date.nos()
req. file.originalname,
Body: req.file.buffer,
ContentType: req.file.nimetype
s3. send(nee putObjectComand(aprans));
res.send('file uploaded to SY);
Q 4. HOW do you implement real-time communication
in Express. Js ?
Express. Js itself is not real-time, but we can use
Ans:
Socket_io with Express to enable real-time communication.
It is gsed in chat apps, notifications, live updates, etc.
documents, etc.
Benefits:
O Scalable storage
Secure access
O Can handle large files
used in prod
Example (Socket. io):
• require( 'evpress•),
const express
require( 'http•);
const http
const ( Serwer ) require( socket. io');
z express();
const app
const server http.createServer(app);
const iO neH Serwer(server);
' (socket) {
io.on(' connection ,
console. lop( user connected: • , socket.id);
socket.on( message
, (nsg)
emit( 'message', msg); // broadcast all
D;
server. listen(3000, ( )
console. log( 'Server running on port 3000');
Use Cases:
O Chat applications
Live notifications
Live tracking (food
delivery, ride sharing)
Collaborative tools
Key Points:
Uses WebSocket
Real-time & bi-directional
Works With Express server
Can scale With Redis
Q 5. How do you Implement a cron Job In Express. Js ?
We can use node-cron Or agenda to schedule
Ans:
background jobs.
It is used for sending reports, cleaning data, etc.
Q 6. How do you implement graceful error handling and
custom error classes ?
We can create custom error classes and use a global
Ans:
error handlina middleware.
O R helps in bätter error management and consistent
Example (node-cron):
require(
const cron
// Run every day at 12 AM
Cron. schedule('O O
console.log( 'Running daily _iob,
// Perform some task Like sending report
Common Use Cases:
O Send daily email reports
Clean Old data
Sync data with 3rd party
services
O Generate analytics report
error responses.
class
AppError extends Error
constructor(message, status ode) (
super (nessage);
this. statusCode
• statusCodei
req, reS, next)
const status - err. statusCode I I
res. status(status)
success: false,
message: err. message
soo;
Benefits:
Consistent error structure
Easier debugging
O Custom error messages
O Better error tracking
and logging
Q 7. How do you implement unit testing in Express.js ?
We can use Jest and SupertesE for testing Express APIs.
Ans:
It helps in maintaining code quality and preventing
Q 8. How do gou implement API documentation in Express.js ?
We can use Swagger (Swagger 1.11) to document our APIs.
Ans:
It helps developers understand and test APIs easily.
regressions.
Example (Jest + Supertest):
require( ' mysaLÉtest v);
const request
const app require('
. lapp
test( 'GET /api/health•, async ( ) =
Common Tools
Jest
Superfest
const res request(app) .get(' ) ; Mocha + Chai
expect(res. statusCode). toge( 200):
O Sinan (for mocks)
. tobe( '0K'
Example (Swagger):
const sxaggerjsdoc requiée(' swagger-jsdoc l);
require(
opt tons
defination:
openapi: • 3,0.0',
info: ( APE • , version:
apis: [ •
const specs swaggerJsdrc(Qttions)•
Benefits:
Interactive IJI
Easy to test APIs
Standard documentabon
used in

### Slide 15 (15.jpg)
@abhi—techhub
C Page 15 of 20]
Ex ress.js Best Practices & Real World Scenarios
( 15 Interview Questions
What are the best practices while building
& Answers
How do you structure a production ready
Express.Js application ?
Ans:
Ans:
an Express.js application ?
Use proper project structure (MVC) Common packages :
Validate and sanitize inputs
use environment variables
Handle errors properly
Use logging (morgan/winston)
Implement authentication &
authorization
Use rate limiting, security middleware
Write modular and reusable code
Use async/await and centralized error
handler
Add tests and API documentation
express
dotenv
morgan
helmet
Cors
express-validator
jsonmokbbken
winston
rate-limit
swagger -ui-express
s:
Ans:
Project Structure:
/ roject
- config/
controllers/
routes/
models/
- middleware/
- services/
- utils/
app.Js
server .js
package .json
# DB, env, etc
# Re uest handlers
# A} routes
# Database models
Custom middleware
# Business
Helper functions
# Express setup
# Start server
Benefits
Easy to maintain
Separation Of
Concerns
Industry standard
Better for team dev
How do you handle authentication in Express.js ?
We can use JWT (JSON Web Token) for stateless auth.
Token is sent in Authorization header and verified
using middleware.
How do gou secure an Express.js application ?
Use helmet for security
Use cors to control allowed origins.
Use rate limiting to prevent abuse.
Validate inputs {o prevent injection attacks.
Keep dependencies updated.
Example (JWT Middleware) :
const jwt • require('jsomokt.uken•);
const authMiddleware • (req, rest next) •
const token
• req.headers.authoritation;
if ('token) return token');
const decoded • process,env.JWT,
-SECRET) ,
req,user • decoded;
next());
) catch (err)
return token');
Token Flow :
User
get
Send token in
headers
Verify token
in middleware
Allow access
to protected
routes
Example :
const helmet •
• require('cors');
const cors
const ratel.imit • require(' express-rate-limit');
app.
origin: •https://exantple.com•
const limiter
wind0"Ms: 15 • 60 • 1000, // 15 minutes
// 100 requests per IP
max: 100,
message: ' TOO many requests'
app.use(limiter);
.json());
Security Headers :
X-DNS -Prefetch-Control
X-Content-Type-Options
Referrer-Policy
Content-Security-policy
Other Security Tips:
use HTTPS
Sanitize input (XSS/SQL)
use CORS properly
Hide sensitive error details
O use environmetrf_ variables
_ _æchages
Q5. How do you handle large data and pagination
in Express.js ?
Ans:
O Use limit and skip (or cursor insed pagination).
It improves performance and reduces memory usage.
Q 6 How do you implement centralized error handling
in Express.js ?
Ans:
Use a global error handling middleware with 4 parameters
(err, reg, res, next
It should be added a r all routes,
Example (Pagination with MongoDB)
= query. page) I I
const page
const limit e query. limit) I I IO;
const skip • (page
- 1) limit;
await Model. find()
const data
. skip(skip)
. limit(limit);
page, limit, data i);
Best Practices :
use reasonable limit
(e.g., 10-50)
Return total count
use indexed fields
Consider cursor
pagination For
very large data
Example :
re , res, next) {
console-error err. stack);
res. 500)
success; faise,
message: err. message 11 'Internal Server Error'.
Error Types:
, Validation errors (400)
errors (401 )
Not fourd errors ( 404)
Server errors (500)
Custom application errors
Q 7. How do you handle logging in Express.js ?
We can use morgan for HTTP request logging.
Ans:
For advanced logging, we can use winston or Pino.
Q8. How do you write and organize tests for Express.js ?
We can use Jest along with Super-test for Apr testing.
Ans:
We write unit tests for controllers, services and
Example (Morgan) :
Example (Winston) :
canst •linston =
const morgan = require('rargun');
canst logger •
app.
transports: (
neo winstm.transprts.Console(),
new filename; ' ap.Log')}
integration tests for routes.
Example (Supertest) :
const request
require(' ./src/app•);
const app
describe(' GET /api/user• ,
•should return 200', async ( )
const res • await
expect(res statusCode) . taBe(200) ;
Testing Types.
Unit tests
Integration tests
API tests
Mock external services

### Slide 16 (16.jpg)
C Page 16 of 20]
Ex ress. •s Real-World Scenarios (1/2)
¯( 15 Interview Questions & Answers )
QI. How do gou build a complete REST API for a application I Q2. How do you implement role-based access control
(RBAC) In Express.js ?
using Express.js ?
Ans:
Ans:
Create routes for CRUD operations (create, read, update, delete),
Use for authentication.
use controllers and models (with MongoDB or any 58),
Add validatim, error handling, and pagination.
Example (Blog Routes) :
• require('express');
const express
const router
const postController require(• ...'controllers/postController');
router.get('/", postControIIer.getAIIPosts):
, pastController.getPost?d);
postcontroller, createPost ,
stCort.'rotIer. updatePost)
router.delete(• / : id , postControIIer.deletePost);
rrodule exports
router
Endpoints.
GET /posts
GET
POST 'posts
PUT /posts/:id
Q How do you implement a file upload and store It on
Check user role using middleware.
Allow/deny access based role (e.g., admin, user).
Example (RBAC Middleware):
User Roles:
const checkRole (roles)
admi n — full access
return (req, rest next) {
if ( !rquser) return 1 editcr - crKite/u#te
if {
return res. 'Access Denied');
next();
// Usage
router.get(• , +ircmtroller.data);
Q4. How do you implement API rate limiting and
prevent abuse in Express.js ?
Ans:
express-rate-limit middleware.
Limit number of requests per IR
e Return 429 status code if limit exceeded.
AWS S3 in Express.js ?
Ans:
Use mutter for file
O Ehe file AWS S3 using AWS SDK
skore Ehe file URL in Ehe database.
Example (AWS S3 Upload) :
const nu:ter
upload • storage:
app.post( •file'), async (req. res) •3 (
s3 • nes region:
const parans "
Bucket • process.env.AWS.8tK.KET,
Key: Date.
• ' ' • req.file.originulnam,
ContntType: req. file.mimetype
C'uait s3.send(ncn•' PutObjectComund(pprams));
uploaded to 53');
Receive file via
mutter
Upload to 53
Get file URL
save URL in DB
Return response
Example (Rate Limiting):
const rateLinit
liniter •
15 • 60 // 15 minutes
// 100 requests per IP
message: 'Too nony requests. again later'
app.use(liniter);
Rate Limit Options:
— time window
ngx - max requests
message - custom message
skip - skip for certain users
keyGenerator - custM1 key
Q 5. How do you imglement search and filtering with pagination
in Express.js .
Ans:
Use query parameters for filter and pat;ation.
e Build und results.
How do you implement a Cron job for scheduled tasks
Q6.
in Express.js ?
Ans:
Use node-Cron or agenda.
Schedule tasks like sending emails, cleaning data, etc.
Example (MongoDB):
Query Parameters :
app.get(' /psts•, async (req, res)
- page number
const page l, • IO,search•
' • req.query; limit - items per page
I search - search k eyword
const filter
• search
? ( title: { Sregex; search, Soptions:'i'}
Response Format :
const posts await Post.find(filter)
. skip( page - l) •
limit)
. parselnt(lißit));
Example :
const cron require('rode-cron•);
// Run everu day at 2 AM
cron.schedufe('0 2 •
• • asgnc ( )
console. log(' Running scheduled task.
// e.g. clean old data
await Post. createdAE:
const total await Post.countDoaænts(fiLter);
page, limit, total, psts D;
"total SO
"posEs•:
Cron Expressions
Day Of week (0-6)
Month (l -12)
Day af matth (l•3L)
Hour
Minute (0-59)
Common Examples:
[hilg at
e 2 • • ' Daily at 2 AM
Every 5 minutes
Q 7. How do handle WebSockets in Express.js ?
Use socket. io with Express.js.
Ans:
useful for real-Eime features like chat, notifications, etc.
Q How do you use async/await and handle errors properly
in Express.js ?
Ans:
Use a wrapper function to catch async errors.
pass errors to global error handling middleware.
Example (socket.io):
const
const sockeEIO •
const app • express();
server
const io
io.on(• connection', (socket) (
console _ connected: • , socket.
socket. nessoqe•, (
io.enit('nessage', msg ; // broadcast
server-listen(3000, running'));
Use Cases:
Chat applications
Live notifications
Live fracking
Collaborative tools
Real - dashboard
Socket .io
Example (Async Handler):
const asgncHandler (fn) (req. res, next) (
Global Handler :
How do yw structure a scalable Express.js application
pronise. res, next)
req, res,rext) {
app.get(' /user/:id• , (req. res) •s
res.stGtus(err.status 11 5m)
const user awaii User.
if ('user) neg not fourd•);
res. json(user);
How do gou deploy an Express.js application in production ?

### Slide 17 (17.jpg)
C Page 17 of 20]
Ex ress. •s Real-World Scenarios (2/2)
( 15 Interview Questions & Answers )
How do gou implement soft delete in Express.js ?
QI.
Instead of permanently deletin data, we mark it as
Ans:
deleted (e.g., isDeleted z true .
useful for maintaining data, audit logs and recovery.
Q2. How do ou im%lement multi-file upload
(with vu?idation in Express.js ?
Ans:
Use muller with array/ fields and validate file type, size, etc.
Useful for profile uploads, documents, images,
Example :
m Saft delete user
async (req,
const id ) req.oparams;
await User. update ne(
( _id: id h,
{ isDeleted: true, deLetedAt:
res. send('User soft deleted'
res)
new Date() }
Benefits :
O Data recovery
possible
Maintain history
Useful for audit
Safer thun hard
delete
cons t
const storage
filenane: (req. file cb)
cb(null, Date.ncm'(i
• file.originalname);
const upload storage,
file5ize: S. 1024 • 1024 ) , // 5MB
= 'image/png',
return cb(nt•" Error('lnvolid false);
Validation Checks:
File type (mimetype)
File size limit
Max file count
Scan for malicious
files (in prod)
Q 3. HOW do gou implement search with filters, sorting
and pagination in Express.js ?
Ans:
Use query parameters (search, sort, filter, page, limit).
Build dynamic MongoDB or SQL queries.
Return paginated response With count.
Q4. How do qou implement email verification and
password reset in Express.js ?
Ans:
Generate a secure token, store it in DB or cache.
Send email with verificaEion/reseE Link.
C Verify token and update user status or password.
Example (MongoDB) :
, async (req, res)
'products'
const ( search
• ' category. page • l,
limit
10, sort • 'name'
• req.query;
..(categorg ( category } )
Query Params
search - keyword
category - filter
sort - field name
page - page number
limit - items pr
Example (Email Verification) :
token
User.updateDne(
"ken,
// Serul email (usc nodemailer)
const link
// (JM verify route
app.9et('/veriCg' , async (req, res) •i
const ( token
• req.query;
const user • await
ermilToken: token.
EokenExpiry: S9E: Date. now()
(!user) return res or expired token');
user =
aser.eraiIToken • null;
await
res. verified');
Use Cases:
New user email
verification
Password reset
Change email
verification
Two- factor
authentication (2FA)
const ski • (page - l) • limit;
const (data, total] • nwait
Product. find(query). sort( (sort : 1
Product.. countDocuments query
data, total, page: Number(page), limit: Number(limit) I) ;
Q 5. How do gou implement a blog or CMS system
Express.js ?
Ans:
O Use REST APIs for CRUD operations on posts, categories.
Implement categories, tags, search, pa9inaEion.
Add authentication for admi editor,
Q 6. How do gou inylement a notification system
in Express.js .
Ans:
Store notifications in DB and send in real-time using
Socket. io or WebSockets.
Can be used for chat, order updates, alerts, etc.
Key Endpoints.
POST /posts - create POSE
• GET "posts - list posts
GET /posts/;id - get post
PUT /posts/:id — update post
DELETE /posts/:id - delete post
GET / categories - list categories
Data Model (MongoDB) :
title: String,
content: String,
String,
author: Objectld,
ispublished: Boolean,
createdAE: Date.
updatedAt: Dale
Example (Using Socket.io):
const ia require( •socket.
iO .on( connection'
, (socket)
socket sendNoEification•, (data)
io. to(data.userld) etnit(' notification', data);
Use Cases :
New message alerts
Order status updates
Admin notifications
System alerts
Live activity feed
Q 7. How do you implement data validation and sanitization
n Express.js ?
Ans:
Use express-validator for validation.
Sanitize inputs to prevent XSS/SQL injection.
Q 8. HOW do you implement an analytics or logging
system in Express.js
Ans:
Use middleware like for New Relic.
Track usage, errors, response time, etc.
Return meaningful error messages.
cons: validaticnResuIt) •
app.post('/re ister',
erail'),
body 'poss*ord• mLn: O J),
body '
(req, res)
const Errers
res.send('Valid input');
Prevents malicious
input
Improves security
Cleaner data
Petter error hardlirg
Example (morgan)
const morgan require('morgan');
const fs
require('fs•);
const accessL09Stream fs. createWriteSEream(
'logs/access. log', { flags: 'a'
app. , { stream: accessLc9Stream
What to Log ?
API requests
Response time
Error logs
User activity
Important events

### Slide 18 (18.jpg)
C Page 18 of 20]
Express.js Real-World Scenarios (3/2)
( 15 Interview Questions & Answers )
QI.
Ans:
How do you implement an image upload with
validation in Express.js ?
Use mulier for file upload.
Validate file type and size.
Store file locally or on cloud (S3/Clcudinary)_ Validation Rules:
Q2. HOW do you implement real-time chat
application in Express.js ?
Use Socket. io with Express.js.
Ans:
Store chat history in DB (optional} and raoms.
Use Redis for scaling in production.
Return file IJRL in response.
Example (Muller):
cons± rmlter
multer {
const
(req, file, Cb) •uploads/ • ) ,
filename: (req. File. cb)
fiLe.originaInarte),
const fileFilter • (req, file, cb)
Check file type
(mi metype)
i • Check file size
I Use unique filetune
Scan for mlicious
files
Example (Socket.io) :
ress
cons: { Ser"er •
app • express();
server
Cons'. iO = Server(server. { cars;
(sacket)
console. connected: , socket. id);
( data) (
socket-am' •se
userid: data.
Features :
Real-Eime messaging
Joing/leave rooms
Online user list
Message persisEence
Use Redis for
multi- insEance
Use cloud storage
const allwedTypes • [ ' Ina
if cb(nuå, 'true);
const upload storage, fileFiIter, limits: fileSize:
load', uplood.t\ 'imge'). (req res) •
res.jsan(t
'uploads,' WI. File.filenar•zj•
Q 3. HOW do you implement a job queue for background
tasks in Express.js ?
Ans:
use Bull or BullMQ with Redis.
useful for sending emails, processin files, etc.
Keeps heavy tasks out of Ehe reques? cycle.
How do you implement localization (i18n) in
Express.js ?
Use i18n middleware.
Ans:
Store translation files (JSON) for each lanquage.
Detect language from headers, query or coNies.
Example (Bull Queue) :
Queue
cons'. emailQueue •
redis: { host'
port: 6319
Add job
app.posE( (req. res)
to: rely}. to , ject: • Hella)'
; : Process job
emailQueue (job)
const ( )
•
console. log( 'Sending enall to $1 to) • h
send here
Use Cases:
Send emails
Generate reports
Process uploaded
files
Clean up old data
Run scheduled
tasks
Return localized responses.
Example :
const. i18n • require('
iL8n.
locales:
__dirnane • locales' ,
directory:
defautl_ocale:
queryParameter :
app.use(iIHn. init);
app.get('/ reel ' ,
(req, res) •
message: J);
Translation Files:
locales/en .json
• welceme": * Welcome" ,
locales/hi .json
"ear•rd r,
"login":
How do gou implement API documentation using
Q5.
Swagger in Express.js ?
Ans:
Use swagger- jsdoc and swagger-ui-express.
How do you im lement health check and monitoring
Q6.
in Express.js
Ans:
Create a 'health endpoint,
Check DB, Redis and other services.
use tools Like Prometheus, Grafana for monitoring.
• Helps in documentinq and testing APIs.
useful for team colraboration.
const snugger]aDOc require(•
• require(• -express
canst ssaggerUi
definttion;
openapi: • 3.0.B'
info: ( title: 'My APE, version: • 1.0.8' }
apis: t' .
Specs
app.use( • vapi -docs' , swaggerUi serve,
Benefits :
Interactive UI
Test APIs directly
AuEo-generaEe
documentation
Easy onboarding
for new developers
Example :
upp.geE( , asyw (req, res)
try (
/ y' Check connection
db.query( 'SELECT I • ) :
// Check
redis.ping();
status; .
tinestLap; Date(),
services: { db: 'Oki, redis: •0K •
Monitoring Tools •
Prometheus
Grafana
New Relic
Datadog
O uptime checks
Cloud provider
monitoring (AWS
CloudWatch, etc.)
Q 7. How do you implement reyest logging with
Morgan and custom logs
Ans:
Use Morgen for HTTP request logs.
use Winston or Pino For advanced log inq
Store logs in files or external services Datadog).
Q 8. How do you implement graceful shutdown in
Express. F ?
Handle SIGINT and SIGTERM signals.
Ans:
Close D8 connections, server and other resources.
Ensure no loss,
Example (Morgan + Winston):
const morgan • require( 'morgan'):
Winston
•vingEcn');
Log Types:
Access logs
const logger = winston. createLog
transports; [nev filernne; Error logs
app. 'cmhined•
, res. next)
logger. in -
next();
Application logs
Store in files, DB
or external ta'ls
Example :
server • app.Iisten(3ØOO,
on port )
const. shutdoun • async C)
console. • ) ;
db. close()•
m •.t redis_quibt);
console. log( •Server closed');
process.on , shutdown ,
process On
Cleanup Tasks:
Close DB cmnecEions
Close Redis connections
Stop
new requests
Complete ongoing
requests
Release file handles

### Slide 19 (19.jpg)
C Page 19 of 20]
Express.js Additional Interview Questions (1/2)
( 15 Intervfew Questions •Answers )
Ans:
What is the difference between app.gse() and
app.get() in Expres.js ?
app.use() is a middleware, it can handle all HTTP
methods and routes.
app.get() is a route handler, it only handles GET
requests for a specific route.
Q 2. How do yu handle 404 Obt Found) errors in Express.js
Add a at the end of all routes.
Ans:
It will catch all routes and send 404 response
Example:
res, next) {
res. status(404). j
message: 'Route not found'
app.use( , someMiddleware);
// For all methods
app.get( ' /api/users', (req, res) {
res. send( ' Users');
// Only for GET /api/users
Q 3. HOW do structure a scalable Express.js project ?
use a rncxiular fuer structure.
Ans:
Separate rmates, cmtrolLers , services, mus and middlewares.
Keep configuratim and utilities in separate files.
Exarnple (Hder Structure):
Key Points:
Should be defined
after all routes.
useful for handlin
unknown routes.
Can also log the
request details.
Q4. How do you implement file download in Expres.Js ?
use res.download() or res.sendFile().
Ans:
O Set the correct file path and handle errors.
/project
config/
controllers/
routes/
middlewares/
models/
services/
utils/
app.js
server. JS
g C8, env, etc
Request handlers
Route definitions
g Auth, error handlers
DB models
Business logic
g Helper functions
g Express app setup
Start server
Better maintainability
Easy to scale
Separation of concerns
Cleaner code
Suitable for team
development
app.get('/download', (req, res, next) {
const filePath =
res.dcMload(filePath, report.pdf', (err) {
if (err) {
dMlmdirg file');
D;
res.download()
sends file as an
attachment (trigg
download).
res.sendFile()
Sends file as a
response (can
viewed in
Q 5. How do handle QS (Cross-Ori9in Resource Sharing) ?
use the cors middleware.
Ans:
Configure allo•wed origins, methods and headers.
Q6. How do you implement pagination in Expres.js ?
Use query parameters (page, limit).
Ans:
Calculate skip and limit, and apply them in the query.
Example:
const cors require('cors');
app. {
origin: 'https://example.com' ,
methods: ['GET', 'POST', 'PUT', 'DELETE'),
allowed-ieaders: [ , 'k'tm•-iznticn').
O origin
O methcds
allowedHeaders
exposedHeaders
O credentials
Example (%goDB) :
app.get(' /products', async (req, res) (
const page I | 1;
const limit = parselnt(req.pry.limit) I I IO;
const skip • (page - l) • limit;
const products await Product. find()
. skip(skip)
. limit(limit);
page, limit, products
Paginatim Params
page — page n
limit — items per pc
skip - iterns to ski
total — total
(optional)
Q7. How do implement rate limiting in Express. Js ?
O use express-rate-limit middleware.
Ans:
Limit number of requests per IP in a time window.
Q 8. HOW do implement legging in Expres.js ?
use morgan middleware for HTTP request logging.
Ans:
It logs methd, IA, status code, response time, etc.
const rateLimit
const Limiter •
windouMs: 15 • 60 • 1000, // 15 minutes
rnx: 100,
// ICO requests per IP
ræssage: 'Too many requests, try again later'
app. use( Limiter);
Use Cases:
O Prevent abuse
O Protect APIs
Avoid DDoS attacks
O Control traffic
Example (Morgan) :
const rmrgan = require( 'rorgan');
app. use (rnorgan( ' dev ' ;
Convnon Log Formats:
'dev' — concise ouEput
— detailed 101
- standard
•tiny' — minimal
Q 9. How do you hudle envirmment variables in Express.js ?
O use the dotenv package to load variables from a .env file.
QIO.
HOW do you implement gracefixl shutdown in Express.js
Listen for system sigmls (SIGINT, SIGTERM).

### Slide 20 (20.jpg)
C Page 20 of 20
capress.js Additional Interview Questions (2/2)
( 15 Interview Questions & Answers )
How do eu implement authentication using
QI.
JWT in Express.js ?
Use jsonwektobon to generate and verify tokens.
Ans:
Send token in Authorization header.
Create middleware to protect routes.
Example :
Middleware :
const jwt = require(' jscnnkEoken');
Q2. How do you im lement error handling
middleware in
Ans:
use a centralized error handling middleware.
Handle synchronous and asynchronous errors.
Send consistent error response format,
const SECRET_KEY =
// Generate token (Login)
const token jwt.sign(
{ userld: user._id, email: user-email
SECRET_KEY,
{ expiresln: • lh'
token
const authenticate (req. res, rut) {
const token = req.henders
if (!token) return res.
message: 'NO token'
jwt.verifg(token, SECRET—KEY,
(err, decoded)
if (err) return res.status(403)
message: 'Irrvulid token'));
req. user decoded;
next() ;
Example :
// Error handling middleware (must be Last)
const errorHandler (err, req, res, next) {
console. error(err. stack);
const statusCode err. statusCode 11 500;
const. message err. message I I
'Internal Server Error';
res. status(statusCode).
success: false,
message ,
(process.env. NODE_ENV 'development'
{ stack: err.stack l)
app. use(errorHandler) ;
Best Practices :
Keep it last
in middleware.
Log errors properly.
Hide stack trace
in production.
use custom error
classes.
Send consistent
error format.
Q 3. How do you implement unit and integration
testing In Express.js ?
Ans:
Use Jest + Supertest for API testing.
Write unit tests for individual functions.
Write integration tests for API endpoints.
Q4. How do you implement caching in Express.js ?
use Redis for distributed caching.
Ans:
O Use in-memor cache for small apps (node-cache).
Cache frequently accessed data (e.g., API responses).
Example (Jest + Super-test):
require( supertest');
const request
const app require( ../app');
describe('GET /api/users ,
should return users list', async {
const res amit request(app)
. /api/users')
, expect(2ØO) ;
expect(Arrag. isArrag(res. body)) toBe(true);
What to Test:
API endpoints
Status codes
Response data
Validation
AuEhenticntion
Error handling
Example (Redis):
const redis
• require('redis');
consi client redis. createClient();
await client, connect();
app.get( '/products' , async (req, res) =
const cacheKeg 'products: list';
const cachedData z cueuit client .get(cacheKeg);
if (cachedData) {
return
const data await getProductsFromDB();
await client.setEx(cacheKey,
res. json(data) ;
Key Takeaways
Caching Strategies:
Cache API responses
Set TTL (expiry)
Use Redis for
multi-inslance
Invalidate cache
when data changes
Use cache-aside
pattern
Ans:
do gou optimize the performance of an
Express.js application ?
Use clustering for mufti-core support
Implement caching (Redis, in-memory).
Optimize database queries and use indexing.
Use compression, pagination, and async operations.
Example (Clustering) :
const cluster = require('cluster');
const os require('os');
const numCPUs os.cpus(). length;
if (cluster. isMaster) {
for (Let i e; i < numCPUs; i") {
cluster. fork();
} else {
const app require('../app');
app. listen(3dee, ( )
Performance TIPS :
Use clustering / PM2
Enable Gzip compression
Use Redis caching
Optimize DB queries
Use pagination
Use async/awai€
and non-blocking code
Monitor with tools
4
Express.js is a minimal and flexible framework for
building scalable Node.js applications.
Understand core concepts: middleware, routing,
error handling, and request-response cycle.
e best practices for security, performance,
scalability, and maintainability.
Be comfortable with real-world scenarios like
authentication, file upload, caching, background jobs,
logging, and deployment.
Practice coding and system design questions along
with theory to clear interviews confidently.
O
Next Steps for You

---


## 9. Backend Production Engineering Concepts {#9-deoynlbmvv8}

﻿# Instagram Carousel: DeoYNLBmvv8
Source: https://www.instagram.com/p/DeoYNLBmvv8/
Slides: 7

### Slide 01 (01.jpg)
SLIDE 1 OF 7
BACKEND
production
ENGINEERING
Client
Load Balancer
CONCEPTS
EVERY DEVELOPER MUST KNOW
systems
Scalable
Reliable
Secure
@ APIs & Architecture (1 - 19)
Databases & Dafa
(20 - 41)
scaling & Performance (42 - 59)
Observability & Reliability (60-82)
O Cloud & DevOps
(83 - 101)
Advanced Topics (102 - 111)
G' What you'll "f:
All Ill concepts from The viral list
Organized info 7 easy-to-read slides
Clean explanations & real-world context
Perfect for interviews & real-world dev work
Save {his post
for your next
interview prep
Build
Scale
Learn
Repeat
API Servers
EEE
Message
Database
Queue
SYSTEM DESIGN
DEVOPS
1
Slide 2 Concepts 1 - 19

### Slide 02 (02.jpg)
SLIDE 2
BACKEND ENGINEERING
CONCEPTS I - 19
1
2
3
4
5
6
7
8
9
10
Rafe Limi+ing
Caching
Load Balancing
Reverse Proxies
API Gateways
CI/CD
Docker
Kubernetes
Service Discovery
Circuit Breakers
11
12
13
14
15
16
17
18
19
Timeouts
Refries
Exponential Backoff
Idempotency
Message Queues
Pub/ Sub
Event-Driven Archi+ecfure
Distributed Transactions
Saga Pattern

### Slide 03 (03.jpg)
SLIDE 3
BACKEND ENGINEERING
CONCEPTS 20 - 41
20
21
22
23
24
25
26
27
28
29
30
Dead Leffer Queues
Cron Jobs
WebSockefs
Long Polling
Server-Senf Events
Database Indexing
Query Optimization
N+l Queries
Connection Pooling
Read Replicas
Sharding
31
32
33
34
35
36
37
38
39
40
41
Partitioning
Replication
Leader Election
CAP Theorem
Eventual Consistency
Optimistic Locking
Pessimistic Locking
Distributed Locks
Race Conditions
Deadlocks
Memory Leaks

### Slide 04 (04.jpg)
SLIDE 4 OF 7
BACKEND ENGINEERING
CONCEPTS 42 - 59
42
43
44
45
46
47
48
49
50
Garbage Collec+ion
Thread Safety
Backpressure
Autoscaling
Horizontal Scaling
Vertical Scaling
CDN
Edge Caching
Cache Invalidafion
51
52
53
54
55
56
57
58
59
Feature Flags
Blue-Green Deployment
Canary Releases
Rolling Deploymenfs
Rollbacks
Health Checks
Liveness & Readiness Probes
Moni+oring
Loggins

### Slide 05 (05.jpg)
SLIDE 5 OF 7
BACKEND ENGINEERING
CONCEPTS 60 - 82
60
61
62
63
64
65
66
67
68
69
70
71
Distributed Tracing
Metrics
Alerts
SLOs
SLIs
Error Budgets
Observability
Secrets Management
LAM
OAuth
JWT Rotation
TLS
72
73
74
75
76
77
78
79
80
81
82
Encryption af Res+
Encryption in Transit
WAF
DDoS Protection
CORS
CSRF
SQL Injection
xss
SSRF
Database Migrations
Schema Versioning

### Slide 06 (06.jpg)
SLIDE 6 7
BACKEND ENGINEERING
CONCEPTS 83 - 101
83
84
85
86
87
88
89
90
91
92
Disaster Recovery
Backups
Failover
Mulfi-Region Deploymen+
Chaos Engineering
Cosf Optimization
Cold Sfarfs
Serverless Limits
Lafency
Throughput
93
94
95
96
97
98
99
100
101
P 99 La+ency
Tail Latency
Network Parfifions
Clock Skew
DNS
TCP vs UDP
HTTP/2 & HTTP/3
gRPC
Webhooks

### Slide 07 (07.jpg)
SLIDE 7 OF 7
BACKEND ENGINEERING
102
103
104
105
106
107
108
109
110
111
CONCEPTS 102 - Ill
API Versioning
Infrastructure as Code (IaC)
Configuration Management
Build Systems
Feature Toggles
Postmortems
Incident Management
On-Call Systems
Reliability Engineering
Scalable Backend Systems

---


## 10. Backend Interview Questions (@techyy_bandaa) {#10-dermrntimpj}

﻿# Instagram Carousel: DeRMrnTiMPj
Source: https://www.instagram.com/p/DeRMrnTiMPj/
Slides: 20

### Slide 01 (01.webp)
Insta ID: @techyy-bandaa
backend
know
Iwce
one ?
Backend
Concepts
Explanations
Red
focuse
Inierview
. ?ociico.l Insights
Interview Questions
concepts
System Design
& Answers
best practices
Rea-world
Scenarios
From Fundamentals to Real-World Systems
Interview
Questions
Servers
Answers
O
Services
API
users
Database
Deployment
Not just questions...
A com lete backend
uide or interviews
real-world skills."
( Learn
Scale
be Interview
Reay
Covers 15 Key Topics:
System Design
Databases
Cachinq
Netwming
Security
Scalability
Microservices
Message Queues
Docker & CI/CD
Testing
and more...

### Slide 02 (02.webp)
300 Backend Interview Questions & Answers - Pagg_c Insta IDI @techyy-bandaa
SUBTOPIC: Backend Develo ment Fundamentals
1. What is Backend Development ?
Backend development refers to building and maintaining
the server-side part Of a web application.
• It handles business logic, datgbase ppgrations, authenticatipn,
API$, server configur_qtipn and everything users don't
see directly.
• Backend communicates With the frpnfend throu3h APIS
(usually HTTP) and interacts with databases, caches,
message queeus, and other services.
* 2. Frontend vs Backend
Role Of Backend in a Web App_
HTTP Request Backend
Frontend
(Server)
(Client)
(Business Logic
(HTML, CSS, IS)
APIs, Auth)
HTTP Response
(JSON / HTML)
3. Client-Server Architecture
Database
( MySQL
PostgreSQL
MongoDB etc.)
Aspect
What it is
Languages
Runs on
Handles
Frontend
user interface (UI)
HTML, CSS, JavaScript
Browser
VI/ID(, user interaction
Backend
Server-side Io ic
Python, Java, Node.js,
Go, PHP, etc.
Server
Business logic, dafa processing,
authentication
Database, external services
Data (JSON, HTML, etc.)
A clieof (e.g., browser, mobile app) sends a request to a
server, and the server processes it and returns a response.
Multiple clients can communicate with a Single server.
Common in web applications, mobile apps, and microservices.
Communicates With Backend via APIS
Output
VI (web pays)
Client 1
(Browser)
Client 2
(Mobile App)
Client 3
(Another service)
Client
HTTP Request
HTTP Response Server
(Handles reguesfs,
runs business logic)
Request- Response Flow
Server
Database
Database
* 4. Lifecycle
Client sends an HTTP request (GET, POST, etc.) to a server.
Server receives the request and routes if fo the appropriate
handler [endpoint.
Middleware (if any) processes {he request (e.g., authentication,
logging, validation).
Busines logic is executed (e.g., dafa processing, database queries).
Response is generated (usually in JSON) and sent back {o the client.
Client receives the response and updates the IJI.
* 5. Monolithic vs Distributed Architecture
1. HTTP Repuest
6. HTTP Response
(JSON / HTML)
Monolithic
Layer
Business Logic
Database
Sin31e Application
3.
4.
5.
Routing
Middleware
Business L03ic
DB Query
Result
Distributed (Microservices)
Monolithic Architecture
• All components (ur, business 103ic,
database access) in a Single application.
• Easier {o develop, deploy and fest
initially.
• Tightly coupled.
Distributed Architecture (e. ., Microservices)
Application is divided into multiple
independent services.
• Each service handles a Specific functionality.
• Services Communicate via APIS (HTTP/3RPC).
• Easier fo scale and maintain.
user
Service
Order
Service
Product
Service
Payment
Service
• Suifable for small to medium applications. • More complex (requires service management,
monitoring, deployment, etc.)
Harder {o scale and maintain as if grows.
• Suitable for large, scalable applications.
Database
* 6. Backend Frameworks and Runtimes
A framework provides a structured way fo build backend applications.
• A runtime environment executes the backend code.
* 7. Stateless vs Stateful Applications
Lanpoe
JavaScri t
P hon
Java
C#
Popular Frameworks
Ex ress. •s, NesfJS
Djan o, Flask, FasfAPl
S rin Boot
Gin, Echo
Laravel
ASP.NET core
Runtime / Engine
Node.js (V8 en ine)
P hon Runtime (C hon)
JVM (Java Virtual Machine)
GO Runtime
PHP Runtime
.NET Runtime (CLR)
Stateless
• Server does not Sfore any client
Session data.
• Each request is independent.
• Easier fo Scale (Can use mulfiple
servers).
• Common in REST APIS.
• JWT-baSed authentication.
Stateful
Server Stores client session
dafa (e.g., in memory, dafabase).
• Requests depend on previous
staie.
• Harder fo scale.
• Example: Traditional session-
based authentication.
* 8. Middleware and Business L03ig
• Middleware: Functions that run before the request reaches the main handler.
• Used for aufhenticafion, logging, validation, error handling, etc.
• Business L03ic: Core application logic {hat processes data, applies rules,
interacts with databases and external serv•ces.
• Middleware helps keep business 103ic Clean and Separated.

### Slide 03 (03.webp)
300 Backend Interview Questions & Answers - Insta ID: @techgy- bandaa
SUBTOPIC: HTTP, HTTPS & web Protocols
* 1. What is HTTP ?
• HTTP (Hyper Text Transfer protocol) is an application layer protocol
used for communication between a client and a server.
• It follows a request- response model and is stateless.
• Used to transfer resources like HTML, JSON, images, etc.
• Works on top of TCP (usually port 80).
* 2. HTTP Request and Response
6. HTTPS and TLS
• HTTPS = HTTP + TLS (Transport Layer Security)
• Provides encryption, authentication and data integrity.
• Prevents eavesdropping, tampering and man-in-the-middle attacks.
• Works on port 443 (default).
How HTTPS works ? (TLS Handshake)
Client
(Browser)
(Web ser•ær)
HTTP Re uest (Client -Y server)
GET /api/users HTTP/I.I
Host: example.com
User-Agent: Mozilla/ 5.0
Accept: application/ json
Authorization: Bearer token123
(empty line)
Request Body (optional)
(for POST/PUT/PATCH)
* 3. HTTP Methods
(Server —+ Client)
HTTP/I.1 200 0K
Content -Type: application/json
Content -Length: 123
Set -Cookie: sessionId=abc123
t (empty line)
U name": n Abhinav"
l. Client Hello (Supprfed TLS cipher suites)
: provides:
2. Server Hello (selected cipher suite, certificate)
Request
3. Certificate Verification (by client)
4. Exckanqe Generate shared secret)
5. Encrypted Communicatim (usin3 Symmetric key)
HTTP/I.I vs HTTP/2 vs HTTP/3
Method
GET
POST
PUT
PATCH
Purpose Request Body
Fetch resource
Create resource
Replace entire
resource
Partial update
Yes
Yes
Yes
No
Idempotent
Yes
No
Yes
No
Yes
Safe
Yes
No
NO
Example
GET [users
POST /users
PIJT [users/ I
PATCH /users/l
DELETE /users/l
Feature
Year
Underl Protocol
Connection
Requests per
Header Compressim
Server Push
Performance
HTTP/I.I
1997
TCP
Keep -Alive
(multi requests)
Sequential
No
Good
HTTP/2
2015
TCP
Multiplexing
(multiple streams)
parallel
(multiplexed)
HPACK
Yes
Better
DELETE Delete resource
8. TCP vs UDP
* Ceramon HTTP Status Codes
• Encryption
• Authentication
(using certificates)
• Data integrity
HTTP/3
2022
QUIC (on UDP)
Multiplexing wer
QUIC
parallel
(multiplexed)
QPACK
Yes
Best (lower latency)
UDP
Code
Descri ion
meaning
200
201
400
401
403
404
500
0K
Created
Bad Request
Unauthorized
Forbidden
Not Found
Success
Resource created
Client error
Auth required
Access denied
Not found
Request succeeded (data returned)
New resource created successfull
Invalid request fax or data
Missi or invalid authentication
Autbenticatd but not allowed
Resource does rot exist
lhxpected error on server
Feature
Connection
Reliability
Orderi
Speed
use cases
TCP
Connection -oriented
Reliable (acknowledgement,
retransmission)
Guarantees order
Slower
HTTP, HTTPS, FTP, SMTP
Connectionless
Unreliable
No orderin3 3uarantee
Faster
DNS, VoIP, Streaming,
Gamin ,
Intemal Senar Errr Server error
Headers, Cookies and Sessions
Headers: Key-value pairs sent with request/response containing
metadata (e.g., Content-Type, Authorization, User -Agent).
Common headers:
Content-Type: application/json —+ type of data being sent
Authorization: Bearer authentication token
DNS (Domain Name System)
• DNS converts domain names (e.g., 30031e.com) to IP addresses
(e.g., 142 uo.190.78).
• Works in a hierarchical manner (root TLD —+ authoritative server).
• Vses UDP port 53 (usually).
Root Server
i. Qary
Client (30091e.com) DNS Server
3. Query TLD TLD Server
(•COM)
(Browser)
(Recursive Resokr)
Accept: application/json
Host: example.com
Content-L {h: 123
expected response type
domain name
size of body
4.
aufh•råafive
5. IP Address
(142250.190.78)
IO. COMMOVI ports
Cookies: Small pieces of data Stored in browser and sent with
every request to the same domain.
Set by server using Set-Cookie header.
• Used for session management, authentication, user preferences, etc.
Sessions: Server-side way to store user data.
• Client gets a session ID (stored in cookie).
• Server keeps session data in memory/DB (e.g. Redis) .
Port
80
443
53
21
Protocol
HTTP
HTTPS
DNS
FTP
Use Case
Web traffic (non-secure)
Web traffic (secure)
Domain name resolution
file transfer
Port
22
25
110
143
protocol
SSH
SMTP
POP3
IMAP
Authoritative DNS
(google.com)
Use Case
Remote I •n
Email sendi
Receive email
Email access

### Slide 04 (04.webp)
300 Backend Interview Questions & Answers — page 3
SUBTOPIC: REST APIs & API Desi n
Insta ID:
* 1. What are REST APIs ?
REST (Representational State Transfer) is an architectural
style for building web APIs using standard HTTP methods
and stateless communication.
• Resources are identified using URLs (endpoints) and
manipulated using HTTP methods (GET, POST, PUT, PATCH, DELETE).
• Data is usually transferred in JSON format.
• REST is Simple, scalable and widely used in web and
mobile applications.
2. REST Principles (Constraints)
* 5. Endpoint and Resource Design
• Use nouns to represent resources (not verbs).
• Use plural names for collections.
• Use hierarchical structure to show relationships.
• Use appropriate HTTP methods.
@ Client -Server
@ Stateless
@ Cacheable
Separation of client and server concerns.
Server does not store client state between requests.
Responses can be cached fo improve performance.
O {ion
Get all users
Get sin le user
Create user
Update user
Partial update
Delete user
Method
GET
GET
POST
PUT
PATCH
DELETE
Endpoint
/users
/users/{id}
/users
/users/{id}
/users/{id}
/users/{id}
Description
Fetch all users
Fetch a user id
Create a new user
Replace entire user
Update specific fields
Delete a user
(D Uniform Interface Standardized way of interacting via resources,
HTTP methods and representations (JSON).
Layered System Intermediate layers (proxies, load balancers) allowed.
C) Code on Demand Server can provide executable code (rarely used).
(optionel)
* 3. REST vs SOAP vs GraphQL
* 6. Parameters
• Path parameters identify a specific resource.
• • Query parameters are used fo filter, search, sort or paginate data.
Feature
Type
Dafa Format
Communication
Flexibili
Learning Curve
Use Case
Caching
Performance
Standard
* 4. JSON
REST
Architectural style
JSON (usually)
HTTP
High
Easy
Web & mobile APIs
Yes
Good
Widely adopted
SOAP
Protocol
XML (onl )
HTTP/SMTP
Low
Hard
Enterprise apps,
payment systems
Limited
Heavy (XML)
Strict standard
Gr QL
Query language
JSON
HTTP
Hi h
Moderate
APIs with flexible
data requirements
Yes (client-side)
Good (single query)
Growing adoption
path Parameter
/users/{id}
• Part of the URL path.
• Used fo identify a specific
resource.
• Example: /users/123
7. API Versioning
• Used to introduce changes without
• Common approaches:
Example
Approach
URL Versioning /vl/users
Header Versioning Accept: application/
vnd.myapi.v2 +json
Query Versioning 2
* 8. Pagination and Filtering
Parameter
Optional parameters after ?
Used for filtering, searching,
pagination etc.
Example:
breaking existing clients.
Pros
Cons
Simple, widely used Changes URL
Clean URL
Less common
Easy fo implement Less RESTful
Request and Response Format
Example: Create a new user (POST /users)
• Used fo handle large datasets and return limited results.
• Common query parameters: page, limit, sort, filter, search.
uest (HTTP)
POST /users HTTP/I.I
Host: example.com
Content-Type: application/json
Authorization: Bearer token123
"name": "Abhinav",
"email": "abhinav@example.øm",
"role". "student"
Common HTTP Status Codes for
se (HTTP)
HTTP/I.1 201 Created
Content-Type: application/json
"id": 123,
"name": "Abhinav",
"email": "abhinav@example.com",
"role": "student",
"createdAt":
APIs
Use Case
Successful GET, PUT, PATCH, DELETE
Successful POST
Invalid input, missing parameters
Missing or invalid token
Authenticated but no permission
Invalid endpoint or id
Unexpected error on server
Pagination response format'
"data": •
"limit": 10,
"total": 100,
"totalPages" :
10
* g. Idemptency
Common filtering parameters:
• rolezadmin (filter by role)
• status-active
• search: abhinav (keyword search)
• sort-creafedAf (field to sort)
• order-asc I desc
200
201
400
401
403
404
500
0K
Created
Bad Request
Unauthorized
Forbidden
Not Found
Internal Server
Error
Meani
Resource created
Client error
Authentication needed
Access denied
Resource not found
Server error
• An operation is idempotent if makin3 khe same request multiple times
has the same effect as making if once.
• GET, PUT and DELETE are idempotent.
POST is not idempotent (usually), unless handled with idempotency keys.
Used fo prevent duplicate operations (e.g., payments, order creation).
* 10. API Documentation with OpenAPI (Swagger)
Openhfl is a standard {o describe REST APIs in a machine-readable format
(YAML or JSON).
• Helps generate interactive documentation (Swa33er UI).
• Defines endpoints, request/response schemas, authentication, examples, etc.
• Tools: Swagger UI, ReDoc, Postman.

### Slide 05 (05.webp)
Insta ID:
300 Backend Interview Questions & Answers - Egge 4
SUBTOPIC: Backend Lan ua es, Frameworks & Middleware
* C. Node.js and its Event Loop
Node.js is a JavaScript runtime built on Chrome's V8 engine.
• If uses a single-threaded event loop to handle asynchronous
1/0 operations efficiently.
• Non-blocking 1/0 allows it fo handle many concurrent
* Z. Express.is Middleware
• Middleware functions have access to request, response and nexf().
They can perform tasks like logging, authentication, validation, etc.
• Executed in the order they are registered.
connections.
Event Loo Architecture
Call Stack
(execute code)
Middleware Flow
Middleware 1
Request (req, res, next)
Middleware 2
(req, res, next)
JavaScript Code
web APIs
Event
(timers, 1/0, etc.)
Loop
Callback Queue
(callbacks, promises)
Event Loop Phases (simplified)
Close
Pending Idle, prepare Poll
Timers
(setlmmediafe) Callbacks
Callbacks
• Executes callbacks from queue when call stack is empty.
• uses mn-blocking 1/0 (file system, network, database).
Handles async operations using callbacks, promises or async/awai±.
3. Spring Boot and Dependency Injection
Spring Boot is a Java framework to build production-ready
applications with minimal configuration.
• uses Dependency Injection (DI) for loose coupling and better testability.
Spring container manages object creation and dependencies.
Exam : Custom Middleware in Ex eSS. • s
const express = require( •express');
Const app express();
// Middleware
const 109?er (re , res, next)
consoe. (C Steg. method} $ {req.url}');
next(); / pass control {o next middleware
(req, res)
res.json({ message: 'users list' ));
Route Handler
(req, res) Response
Common Middleware Use Cases
• Logging requests
• Authentication (JWT)
Request validation
Error handling
Parsing request body
• CORS
Rate limiting
4. FastAPI and Asynchronous Endpoints
• Fast" I is a modern, high-performance Python framework.
• Built with async/await for asynchronous endpoints.
• Automatically generates API documentation (OpenAPl).
• Very fast, based on Starlette and Pgdantic.
De ndenc In•ection Flow
service
UserService
@Repository
User Repository
Spring
Container
(IOC)
@Controller
UserConfroller
Exam le: Constructor ln•ection
@Service
public class UserService {
private final UserReposifory repo;
@Autowired // or use constructor
public UserService (UserReposifory repo) {
this. repo = repo;
Typo bi
• Constructor In•eckion i
. (recommended}
• Setter Injection
: • Field Injection
Loose coupling
Exam le: As nc End int in FastAPI
from fastapi import FastAPl
app = FastAPl()
user—id} ' )
async def get-user(user-id: ink):
K Features
• Async endpoints
• Automatic docs (/docs)
Type hints & validation
High performance
Ad
• Easier testing
• Better maintainability
• Supports interface-based
design
# async database call using async SQLAlckemy) • Supports dependency
iryecfion
return { Bid": user_id, name": "Abhinav" }
WebSocket su
* 5. Routing and Controllers
Routing maps incoming HTTP requests to specific handler functions.
Controllers handle the request, call service layer and return response.
Keeps code organized and separated by responsibility.
E ess.•s Routi Exam
S in Boot Controller Exam Ie
const express require( 'express I); @RestController
* 6. Service and Repository Layers
Controller —+ handles HTTP request/response.
• Service —5 contains business logic.
• ggpgsi_tgrg —+ handles data access (database operations).
const router = express. Router();
router. get('/users', getUsers);
router. post('/users', createUser);
module.expor±s = router;
: 7. Request Validation
public class User Controller {
@GetMgppiog
public setlJsers() { .
.1
@PosfMapping
public User
user user
Client
Controller
Service Repository
Database
(HTTP Request) (validate, call service) (business logic) (dakabase access)
• Validates incoming request data {o ensure correctness and security.
Prevents invalid or malicious data from enterin the a lication.
Example (Java -
in Boot)
@Service
public class UserService {
private final UserReposifory repo;
public List < user > getAIIUsers() {
return repo. findAll();
8. Dependency Management
Benefits
Separation of concerns
• Easier testing
• Reusable business logic
• Cleaner and maintainable code
. •s (usi Joi)
Ex
const Joi = require( 'joi');
const schema =
name: Joi.stringd.required(),
age:
FastAP1 (usi P dantic)
from pydantic import BaseModel
class User(BaseModel):
name: Str
l) age:
• used fo manage project dependencies (libraries, packages).
• Automaticall downloads, u ates and resolves de ndencies.
consi { error ) = async def User):
refurn user
9. Environment Variables and Configuration
• used to store configuration values outside the code (e.g., API keys, DB uRLs).
• keeps sensitive data Secure and allows different configs for dev/staging/prod
Commonl Stored in .env file and accessed via libraries.
E stem
Node. •s
P thon
Java Maven
Java Gradle
Tool
Maven
Gradle
Confi File
ck . •son
re uirements.fxt
. xml
build. adle
Exam e De
ex ress, axios
asta i, uvicorn
i -boot-starter-web
S ri -boot-skarfer-web
Node. dotenv
require(•
const dburl = process. env.DB—URL;
const port = process. env.PORT 11 3000;
Boot ( lication. Hies
Spring.dafasource.urlz
Spring. datasource.username=
spring. .password:

### Slide 06 (06.webp)
300
* 1. SQL vs NoSQL
Backend Interview Questions & Answers - Page 5
SUBTOPIC: SQL &
Relational Databases
Normalization Forms
Insta ID: @techyy-bandaa
Descri ion
Feature
Data Model
Schema
Query Language
Relationships
Scalability
ACID
Use Case
SQL (Relational DB)
Structured (fables)
Fixed schema
SQL (standardized)
Supports (joins, foreign keys)
Vertical (scale -up)
Strong support
Transactional Systems ,
financial apps
NoSQL (Non-Relafional DB)
Unstructured / Semi-structured
(document, key-value, etc.)
Flexible schema
Varies (e.g., MongoDB query,
Cassandra CQL)
Limited / Not primary focus
Horizontal (scale-out)
Often eventual consistency
(BASE)
Large scale, real-time apps,
logs, caching
Form
INF
2NF
3NF
BCNF
Atomic values (no repeating groups)
INF + no partial dependency (nn-key attribute
depends on whole imary key)
2NF + no transitive dependency (non-key attribute
depends only on primary key)
Stronger version of 3NF
When to Denormalize?
•
Normalized (3NF)
Read-heavy applications
Users(id, name)
Complex joins are slow
Reporting and analytics
Orders(id, user_id,
Caching frequently accessed dafa:: product_id)
Producfs(id, name)
5. Constraints and Indexes
Constraints: Rules to maintain dafa integrity.
Denormalized (for read)
Orders(id, user_id,
user _ name ,
* 2. Primary and Foreign Keys
(?-K): Uniquely identifies each record in a fable.
Cannot be NIJLL and must be UNIQUE.
• Foreign Key (FK): Refers to the primary key of another fable.
Maintains referential integrity between tables.
Indexes: Special dafa structure to speed up query performance.
Common Constraints
Constraint
PRIMARY KEY Unique identification
Types of Indexes
Users Table
Orders Table
id (PK) user_id (FK) product
id (PK)
1
2
Ke points:
name
Abhinav
Rohit
email
a@x.com
r@x.com
101
102
103
1
2
1
FOREIGN KEY
UNIQUE
NOT NULL
CHECK
DEFAULT
Referential integrity
No duplicate values
Disallows NULL values
primary Index
Unique Index
Composite Index
Regular Index
Validates data using cmditim
Full-text Index
user_id refers fo Users(id)
Sets default value
Hash Index
Use Case
Created automatically
on PK
Ensures uniqueness
Multiple columns
Speeds up search
Text search (e.g., MySQL)
Fast equalit search
• PK ensures entity integrity (unique record).
• FK ensures referential integrity (valid reference).
• A fable can have multiple foreign keys.
• Foreign key can have ON DELETE and ON UPDATE actions
(CASCADE, SET NuLL, RESTRICT).
3. Joins and Relationshiæ
• Joins are used to combine rows from two or more fables based on
a related column.
• Types: INNER JOIN, LEFT JOIN, RIGHT JOIN, FULL JOIN, CROSS JOIN. :
6. Views and Stored Procedures
• Views: Virtual fables based on the result of a query. Do not store data.
Stored Procedures: Precompiled SQL statements stored in the database.
Can accept parameters and contain business logic
Join Type
INNER JOIN
LEFT JOIN
RIGHT JOIN
FULL JOIN
CROSS JOIN
Description
Only matching records
All from left, matching from right
All from right, matching from left
All records from both fables
Cartesian product
Exam : View
CREATE VIEW active_ysers AS
SELECT id, name, email
FROM users
WHERE is_active 1;
• Used for abstraction ad security.
• Ads like a read-only table
7. Transactions
Exam le: Stored Procedure
DELIMITER //
CREATE PROCEDURE gefUserOrders(1N uid INT)
BEGIN
SELECT • FROM orders WHERE user_id uid;
END //
DELIMITER ,
• Can contain complex logic.
• Reduces network overhead.
• Improves reusability.
Example Result (A, B)
B + (An B)
AUB
All combinations
INNER JOIN
A transaction is a sequence of SQL operations treated as a single unit.
• Ensures prgperties: Atomicity, Consistency, Isolation, Durability.
Example: Get user names and their orders
SELECT u. name, o. product
FROM users u
INNER JOIN orders 0
ON u.id = o.user_id;
4. Normalization and Denormalization
Exam le:
START TRANSACTION;
UPDATE SET : balance - too WHERE u : 1;
UPDATE accounts SET balance : balance 100 WÆRE id 2;
COMMIT; -- OR ROLLBACK on error
e:
ACID Properties
Atomicity All or
Cmsist Maintains dafa integrity
Isolation Transact*' infefere
Durability Changes are Frmar*ni
Sim Schema (E-commercJ
Normalization: Process of organizing data fo reduce redundancy
and improve dafa integrity.
Forms: INF, 2NF, 3NF, BCNF.
Denormalization: Intentionally adding redundancy fo improve
read performance (used in high traffic systems).
8. Database Schema Design
• Identify entities and relationships (ER
diagram)
• Define primary keys, foreign keys and
constraints.
• Choose appropate data types and irdexes.
Consider normalization, query patterns
scalability.
• Use naming Conventions and keep
extensible.
t N Orders
Users
(id, user_id, date)
Products
(u, name, price)
N
Orderltems

### Slide 07 (07.webp)
300 Backend Interview Questions & Answers - _&ge 6
SUBTOPIC: NOSQL, Mon DB & Data Modelin
Insta ID:
* l. What is NoSQL ?
• NoSQL (Not Only SQL) refers to a class of databases
that Store and manage data in non-relational formats.
• Designed for large scale, high availability, flexible schema
and horizontal scaling.
• Common types: Document, Key-Value, Graph, Wide-Column.
• Used in modern applications with big data, real-time
analytics, and highly scalable systems.
* 2. Types of NoSQL Databases
* 6. CAP Theorem Fundamentals
• Tn a distributed system, you can only achieve two out of three
properties at the same time.
All nodes see the Same
c
data at the same time.
Type
Document
Key-Value
Wide-Column
Graph
Description
Stores dafa in JSON-like
documents
Stores data as key-value
pairs
Stores data in columns
and column families
Stores data as nodes
and edges
Example
MongoDB ,
CouchDB
Redis ,
DynamoDB
Cassandra,
HBase
Ne04j,
JanusGraph
Use Cases
Content mgmt,
user ofiles
Caching, sessions,
real-time data
Large scale
analytics, time series
Social networks,
recommendations
Consistency
Availability
Every request receives
a response (no failures).
• * 7. Eventual Consistency
Partition
Tolerance
You can only choose
2 out of 3
System continues to work
even if there is a network
partition (nodes cannot
communicate).
• In distributed NoSQL databases, updates may not be immediately
visible to all nodes, but will eventually be consistent.
• Common in systems like DynamoDB, Cassandra, MongoDB (replica sets).
• Improves availability and partition tolerance.
* 3. MongoDB Documents and Collections
• MongoDB is a popular document-based NoSQL database.
• Data is stored in BSCN (Binary JSON) format.
• A collection is a group of related documents.
Example Document (BSON/JSON)
Write to Node A
Update: name "Abhinav •
Data replication
(asynchronous)
Node A
(name = "Abhinav")
Node B
name = "Abhinav
Node C
name = "Abhinav")
Collection
(users)
Database
(e.g., myapp)
Collection
(orders)
•name": "Abhinav",
"email": "abhinav@example.com•,
n age A : 20,
"address": {
"city": "Pune*,
"pincode": 411057
* 8. Data Modeling Trade-offs
Desiqning data model involves balancing performance, scalability,
consistency and flexibility.
* 4. Embedding vs Referencing
• Embedding: Store related data inside a single document.
• Referencing: Store related dafa in separate documents and use references.
Consideration
Data access
Data consist
Updates
Scalability
Use when
Embedded Model
Fewer queries, fast reads
H' her (si le document)
Complex if large document
Limited by document size
Data is closely related
and read together
Aspect
Hou it works
Best for
Read performance
Write performance
Document size
Use case
* 5. Schema
Embeddi
Related data Stored in same
document
One-to-few relationships
(frequently accessed together)
Faster (single query)
Slower (document grows)
Limited to 16 MB
User with addresses,
Product with reviews
Flexibility in NoSQL
Referencing
Use reference (Objectld) to
link documents
One-to-many or many-to-
man relationships
Slower (requires multiple
queries or $100ku )
Faster (separate documents)
No such limit
Orders and Users,
Posts and Comments
* 9. Choosing SQL or NoSQL
Criteria
Data structure
Schema
Scalabilit
Transactions
Relationships
Best for
Examples
SQL (Relational DB)
Structured (fables)
Fixed schema
Vertical scalin (scale- )
Strong ACID support
Joins, forei n ke s
Referenced Model
Multiple queries, slower reads
Need to handle manually
Easier (update separate docs)
More scalable
Data is large or frequently
updated independently
NoSQL (Non-Relafional DB)
Unstructured / semi-structured
Flexible schema
Horizontal scalin (scale-out)
Often eventual consistency
Limited / no joins (use embedding)
stency Large scale, high availability,
Complex queries, consi
flexible data
MySQL, PostgreSQL, SQL Server MongoDB, Cassandra, Redis, Ne04j
• NoSQL databases (like MongoDB) allow flexible schema.
• Different documents in the same collection can have different fields.
• Useful for evolving requirements and rapid development,
• But lack of strict schema can lead to inconsistent data.
Exam (e: Different documents in same collection
User 1
"name" : "Abhinav",
"email": "a@x.com"
User 2
"namea: "Rohit',
"age": 22,
"phone": "9876..."
User 3
"name": "Sneha",
"address" :
"City": "Pune"
* 10. Key Takeaways / Interview Points
Understand different NoSQL types and when to use each.
Know MongoDB document structure, collections, and Objectld.
•
• Be able to explain embedding vs referencin3 with real examples.
Understand theorem and eventual consistency.
• Discuss trade-offs in data modeling (read vs write, consistency vs scalability).
Know when to choose SQL vs NoSQL based on application requirements.
•
• Be aware of document size limit in MongoDB (16 MB) and common best practices.

### Slide 08 (08.webp)
Insta ID:
300 Backend Interview Questions & Answers — _?gge 7
SUBTOPIC: Database Indexin & Quer
imization
* 1. How Indexes Work ?
• An index is a special data structure that stores a sorted
copy of selected column(s) to speed up data retrieval.
• Instead of scanning the entire table, database uses the index
to quickly locate matching rows.
Index stores key + pointer (reference) to actual row.
Extra storage is required and indexes slow down write operations
(INSERT, UPDATE, DELETE).
* 6. Full Table Scans
• When no suitable index is used, database Scans the entire table.
Also called sequential scan.
Happens when:
No index on filtered columnS.
• Function used on column (e.g., WHERE LOWER(name) = 'abhii).
• Low selectivity (index not useful).
• Very small fables (DB may choose Full scan)
* 7. Query Execution Plans
How Index Looku Works
Index
WHERE id 5 / Hash)
Find matchi%
key (5)
Get pointer
to row
Fetch actual
row from fable
•
* 2. B-tree and Hash Indexes
B-tree Index (default in most RDBMS)
Balanced tree structure.
• Keeps keys sorted.
Supports range queries (y, c, BETWEEN).
• Time Complexify: O(logn) for search,
insert and delete.
B-tree (Simplified)
50
Hash Index
uses a hash function to map
key to a bucket.
Very fast for equality lookups
Does not support r queries.
for search.
Hash Index (Simplified)
Buckets
hash(id)
Execution plan shows how the database executes a query.
Helps identify if indexes are used, fable scans, joins, sorting, etc.
Different DBs have different fools:
MySQL: EXPLAIN
Ex le: EXPLAIN in M SQL
PostgreSQL: EXPLAIN ANALYZE
EXPLAIN SELECT • FROM users
SQL Server: Actual Execution Plan WHERE id 5;
oracle: EXPLAIN PLAN
id select- table type key rows
SIMPLE users PRIMARY 1
1
20
10
70
60
8. Query Optimization Techniques
use appropriate indexes.
•
Write selective queries (avoid SELECT *
• Filter early (in WHERE clause).
use proper data types.
•
Avoid functions on indexed columns.
•
use covering indexes (include required columns).
use query hints (if needed).
Analyze execution plan and identify bottlenecks.
9. N+i Query Problem
Coverin Index Example
CREATE INDEX idx-user
ON users(id, name, email);
Query can be answered
using only the index
(without reading table).
30
80
* 3. Clustered vs Nonclustered Indexes
Feature
Clustered Index
Nonclustered Index
Data Storage Actual data rous Stored in index Separate i ndex Structure
Occurs when an application runs I query to fetch main records,
then N additional queries to fetch related data.
Leads to high latency and poor performance.
Number per fable Only one
Ordering Physically orders data
Performance Faster for range queries
Example Primary key in most DBS
* 4. Composite Indexes
with pointer {o data rows
Multiple allowed
Logical ordering only
Slightly slower (extra lookup)
Secondary indexes
xam (problem)
1. SELECT • FROM users; 1 query
2. For each user, SELECT * FROM orders
WHERE user_id N queries
Total I + N queries
• * 10. Conmection Pooling
Solution
• use JOIN ko fetch data in a
Single query.
• use batch queries (IN Clause).
• use ORM features like eager
loading (e.g., fetch join).
Index on multiple columns (e.g., (user—id, created—at)).
Order of columns matters (leftmost prefix rule).
useful for queries that filter/sort on multiple columns.
Can use index?
• Maintains a pool of reusable database connections.
• Avoids overhead of creating a new connection for each request
Improves performance and resource utilization.
Commonly used in web applications to handle high concurrency.
Without Poolin
WHERE user—id = ?
UBERE user-id ? AND
created-at :
WHERE created—at ?
* 5. Index Selectivity
Yes
Yes
uses leftmost column
uses both columns
Leftmost column (user-id) missing
With Connection Poolin
Request I
Connection
I Pool
Request 2
• Selectivity measures how unique the values are in a column.
High selectivity (many unique values) Index is very effective.
• Lou selectivity (few unique values, e.g. gender) Index may not help.
(fixed size)
Request 3 Create Query Close
Request 3
Benefits and Considerations
Considerations
Configure optimal pool size
Close idle connections
• use libraries (e.g., HikariCP, P9Bouncer)
Monitor connection leaks
Benefits
Faster response time
•
• Reduced connection overhead
Better resource management
Handles high concurrency
•
•
Number of distinct values
Selectivity =
Total number of rows
Exam le:
, • user-id (high selectivity)
• gender (low selecfivify) :

### Slide 09 (09.webp)
300 Backend Interview Questions & Answers — 8
SUBTOPIC: Transactions, ACID & Concurrenc
Insta ID:
* 1. What is a Transaction ?
A transaction is a sequence of database operations that are
executed as a single logical unit.
• Either all operations are committed or none are (rollback).
• Used to maintain data consistency in concurrent environments.
Transaction Flow
* 5. Deadlocks
A deadlock occurs when two or more transactions are waiting for
each other's resources and none can proceed
• Example: Tl holds lock on A and waits for B, T2 holds lock on B
BEGIN
Operation I
Operation 2
Operation 3
* 2. ACID Properties
and waits for A.
Deadlock Scenario
Lock A Deadlock Lock B
Wait for B (circular wait) Wait for A
* 6. 0 imistic vs Pessimistic
Propert
Atomicity
Consistency
Isolation
Durability
All operations succeed or
all fail (no partial update).
Database moves from one
valid state to another.
Concurrent transactions do
not interfere with each other.
Once committed, changes
persist even if system fails.
COMMIT (if all succeed)
ROLLBACK (if
fail)
Example
Fund transfer: either debit
and credit both or none.
Constraints, rules and
invariants are maintained.
Two users updating same
record should not see
intermediate state.
Data remains after crash
(using logs, replication).
Approach
Mechanism
Performance
Use Case
Example
imistic Lock
Assumes low conflict
No lock, checks at commit
Version number / timestamp
Better for low contention
Read-heavy systems
UPDATE ... WHERE id ?
AND version ?
Prevention / Handli
Use lock ordering
• Timeout and ret
• Deadlock detection taik-for graph)
Use appropriate isolation level
Minimize transaction duration
Lockin
Pessimistic Lockin
Assumes high conflict
Locks resource before use
lock (e.g., SELECT FOR BE)
Better for high contention
Write-heavy or critical data
BEGIN,
SELECT . . FOR UPDATE;
UPDATE
COMMIT ;
* 3. Transaction Isolation Levels
• Isolation level controls how much one transaction is isolated
* 7. MVCC (Multi-Version Concurrency Control)
MVCC maintains multiple versions of data so that reads do not block writes.
Each transaction sees a consistent snapshot of the data (based on
its start time).
• Used in databases like PostgreSQL, MYSQL (InnoDB).
from the effects of others.
Level Dirty Read Non - repeatable Phantom
Performance
Read Read
Read Uncmmified
Read Committed
Repeatable Read
Serializable
Yes
Yes
Yes
Yes
Yes
Yes
No
High
High
Medium
Use Case
Rarel used
General use
(default in MySQL)
Low High
How MVCC Works (Sim ified)
Versions of a row
Transactim T2
v3 (updated) fx3 (read at fx2) Sees V2
v2 (updated) fx2
Transaction T3
VI (original) (read tx3) Sees V3
8. Race Conditions
Benefits
• Higher concurrency
• No read locks
Consistent reads
• Reduces blocking
•
•
•
•
•
Occurs when multiple transactions/ threads access shared data
concurrently and the final result depends on the timing.
Common in counters, inventory, bank balance updates, etc.
* 4. Dirty Reads, Non-repeatable Reads & Phantom Reads
• Dirty Read: Reading uncommitted data from another transaction.
• Non-repeatable Read: Reading same row twice gives different result
(because another¯cransaction updated it).
Phantom
( because
Di
(not tommitted)
x -50
Read: Re-running a query returns additional or fewer rows
another transaction inserted/ deleted rows).
Exam (e: Lost ate
T 1: Read balance = 100
T2: Read balance 100
T 1: Update balance = 150
T 2: Update balance = 200
Final balance = 200 (Tl update lost)
9. Distributed Transactions
How to Avoid
Use proper isolation level
Use locking (pessimistic/opfimistic)
Use atomic operations
Use transactions
Use versioning / timestamps
Read
Read x - 100
(Dirty Read)
Non- table Read
Phantom Read
SELECT
Read X 50 Update 100 FROM users
20
3 rows) age 25
Commit
Transactions that span multiple databases or services (e.g., microservices).
More complex due to network failures, partial commits, and distributed nodes.
Need a protocol to ensure atomicity across all participating systems
IO. Two-Phase Commit (2PC).
A protocol to ensure distributed
transactions are atomic.
Involves a Coordinator and multiple
Participants.
Two phases: Prepare (voting) and
Commit/ Rollback.
1.
2.
T2 read invalid data
Read x - too
(different result)
Same rou read twice,
different values
SELECT •
FR" users
20
(returns
I
New row (phantom) appears
in repeated query
•
2PC Flow
Prepare Phase:
- Cc«dinatr asks au påicipis fo Ftepare
- Eack participant YES or NO.
Commit Phase:
- If all vote YES Commit.
- If any vote NO Rollback.

### Slide 10 (10.webp)
300 Backend Interview Questions & Answers — 9
SUBTOPIC: Authentication & Authorization
Insta ID:
I. Authentication vs Authorization
Authentication —Y verifies who you are (identity).
Authorization —i determines what you can do (permissions).
• Authentication happens first, then authorization.
* 4. Access vs Refresh Tokens
Access token —i short-lived token used to access protected resources.
Refresh token —i long-lived token used to get a new access token
when the access token expires.
Aspect
Meani
Answer to
Examples
When
Result
Authentication
Verifies identit of user
Who are you?
Authorization
Checks access ri hts
What can you do?
As
Purpose
Lifetime
Stored in
Access Token
Access APIs
Short (e. 5-15 mins)
/ Secure Cookie
Password, OTP, JWT, OAuth Roles, Permissions, ACL
During login / each request After successful authentication
Authenticated user (identity) Allowed / Denied access
Sent with requests? Yes (Authorization header)
Limited rmissions
Scope
If compromised Smaller risk (short-lived)
Flow: Refresh Token
I. Send refresh token Auth Server
Client
Refresh Token
Get new access token
s/weeks)
nl cookie (recommended)
No ( used {o refresh)
Usuall on Io refresh token
Higher risk (long-lived)
2. New access token
(+ optional new
* 2. Session-based Authentication
• Server creates a session after successful login and stores user data
(e.g., in memory/ DB).
Client receives a session ID (usually in a cookie).
For each request, client sends the session ID and server validates
2. Set-Cookie:
I. Credentials Server
Client
(Login with
username / pass *Ord)
(Authenticate &
create session)
sessionId=abc123
Session Store
in-memory / Redis / DB)
{ sessionld -i user data)
(Validate refresh token) refresh token) Client
(access expired)
* 5. OAuth 2.0 and OpenID Connect
OAuth Authorization framework to allow third-party apps
to access resources on behalf of a user (without sharing password).
Connect (OIDC) Identity layer built on top of OAuth 2.0,
adds authentication using an ID token (JWT).
OAuth 2.0 flow Authorization Code
3. Subsequent reguesks with sessionld
Advanta es
• Simple to implement
Pigdvantages
• Not ideal for stateless systems
Client
(Your App)
1. L in & Authorize
Authorization
Resource
(e.g., Google) (Google APIs)
2. Authorization code
t•• 3. Exchange code for access token
(using client secret)
4. Access token -+ access resource
D Cgnned )
• Returns an ID token (JWT) with
user identify (name, email, etc.).
• uses C)Au01 2.0 flows (usually
authorization code flow).
Common providers: Google, Microsoft,
Auth0, Okta.
• Used for Single Sign-On (SSO).
• Secure (session Stored server)
• Requires server storage (scaling)
• Easy to invalidate (logout)
• Not suitable for mobile / cross-domain
APIs without extra configs
* 3. JWT (JSON web Token)
JWT is a self-contained token used for stateless authentication.
Consists of 3 parts: Header, Payload, Signature (base64url encoded).
• used widely in APIS, microservices and SPAS.
i * 6. Role-Based Access Control (RBAC)
• Users are assigned roles, and roles have permissions to access resources.
Commonly used in web applications and enterprise systems,
User assigned to Role has Permissions
on Resource
xxxxx.
. zzzzz
(e.g., read, write,
(e.g., Abhinav)
(e.g., Admin)
delete)
(e. ., Users,
{rders)
Exam le Roles and Permissions
Header
(alg, typ)
e JWJ (Åggoded)
"alg•: "HS256",
"JWT"
Header
JWT Validation Ste s
Payload
(claims)
:sub":
name": "Abhinav",
"role": "USER",
"up": 1710000000,
fiat": 1709996400
Pa load (claims)
Signature
(verify integrity)
HMACSHA256(
base64Url(header) +
base64Url(payload),
secret—key
Signature
Common JWT Claims
Admin
Mana er
User
Guest
Permissions
read, write, delete (all resources)
read, write (limited resources)
read ( un data)
read (public data)
Access Control
I. User authenticates.
2. System fetches user role(s).
3. Check if role has permission
for requested resource/acfion.
4. Allow or deny access.
•
8. Secure Logout and TÜenRevocation
For session-based auth: delete session from server and clear cookie.
For JWT: since it's stateless, use one of Ike following:
• Maintain a blacklist of revoked tokens (in DB/ Redis).
• Use short-lived access tokens + refresh token rotation.
Change Signing key (forces all tokens IO become invalid).
For OAuth/OlDC; revoke refresh token and logout from provider.
I.
2.
3.
4.
Decode header and check algorithm.
Verify signature using secret/public key,
Check claims (exp, iat, iss, aud, sub,
etc.).
If valid -i accept, else reject.
sub
•
exp
•
iss
•
• aud
role
•
—+ subject (user id)
expiration time
issued at
issuer
audience
user role (custom)
Token Revocation A hes
• Blacklist (store or token string)
Best Practices
• Use short-lived access tokens
• Store refresh tokens in Http0nly
Token versiming (increment user token ersion)
Short expiry + refresh token rotation
• Use centralized token store (Redis)
• For critical systems, rotate signing key
Secure cookies
Implement refresh token rokafion
• Invalidate tokens on logout
Monitor and log suspicious activity

### Slide 11 (11.webp)
300 Backend Interview Questions & Answers —
10
SUBTOPIC: Backend Securit & Vulnerabilities
Insta l):
1. Common Security Threats in Backend
Security in backend is important to protect data, prevent
unauthorized access and ensure system integrity.
Major threats: SQL Injection, XSS, CSRF, Broken Auth,
Sensitive Data Exposure, Insecure APIS, etc.
Follow secure coding practices and OWASP guidelines.
* 2. SQL Injection (SQLi)
Attacker injects malicious SQL code through user input
€0 manipulate database queries.
Can read, modify or delete data.
Prevent using parameterized queries (prepared statements).
* 6. Input Validation and Sanitization
• Always validate user input on server-side (even if validated on frontend).
• Check data type, length, format, allowed values, etc.
• Sanitize input to remove/ escape malicious characters.
Sirin
Number
Email
File upload
Validation / Sanitization Exam
Check allowed Characters (e. . , /A[a-zA-Z ]+$/)
Check ran e (e.
< 150)
use regex and proper library
Validate file type, size, scan for malware
Exam e (Vulnerable Qu _ )
String query = "SELECT • FROM users
WHERE email = + email +
Malicious
Qu (Parameterized)
SELECT • FROM users
WHERE email = ?
• use prepared statements.
• Validate and sanitize input.
SQL/HTML input use parameterized queries, escape special characters
* 7. Rate Limiting and Brute-Force Protection
• Rate limiting restricts the number of requests a user can make
in a time window.
Helps prevent brute-force attacks (e.g., login attempts),
Can be implemented using in-memory store (Redis), API Gateway,
or middleware.
• use ORM (e.g., JPA, Hibernate).
' OR 'I —Y returns all users
* 3. Cross-Site Scripting
• Attacker injects malicious JavaScript into a web page,
which gets executed in user's browser.
• Types: Stored XSS, Reflected XSS, DOM -based XSS.
Max 100 requests
per minute
Client
Techni ues
Rate Limiter
(e.g., Redis)
Backend
Server
le (Usi Redis)
• Can steal cookies, session tokens,
e (stored XSS)
If stored in DB and shown to users,
it will execute in their browser.
redirect users, etc.
Prevention
Escape/encoåe user input.
• use Content Security Policy (CSP).
Validate and sanitize input.
• use frameworks that auto-escape
(e.g., React, Angular).
• Fixed window, Sliding window, token bucket. INCR key
• Block IP after multiple failed login attempts. EXPIRE key 60
• use CAPTCHA for repeated failures.
if > limit: block request
• Implement exponential backoff.
• * 8. Secrets Management
• Never hardcode sensitive information (API keys, DB credentials, JWT secret).
• use environment variables or a secrets manager (e.g., AWS Secrets Manager,
* 4. Cross-Site Request Forgery (CSRF)
Tricks authenticated users into performing unwanted actions
on a trusted site (e.g., changing email, transferring money).
Vault, Azure Keg Vault).
• Rotate secrets periodically.
Best Practices
• use .env files only in development.
• use secret management fools in production.
• Limit access using IAM roles and permissions.
• Rotate and audit secrets resularly
• * 9. Enc lion vs Hashin
Attacker
I.
2.
user
makes user's browser send a request with valid coo«ies.
Visits malicious site
(attacker's link)
Sends forged request
(with cookies)
Malicious
Website
Trusted
Website
(e.g., bank)
Performs unwanted action _
Prevention
• use CSRF tokens
in state-changing
requests (POST, PIT,
DELETE).
• Check Origin/Referer
header.
• use SameSite coccies.
• Avoid using GET
for state changes
use case
rifhm
required
Output
Example
Enc ion
Cmverf data to ciphertext (reversible)
Sfore sensitive data (e.g., credit card)
AES, RSA
Yes (for
on
Ciphertext (variable {h)
—+ encrypted data
10. OWASP To 10 2021
- Ke
Exam of Secrets
Database credentials
• JWT secret key
• API keys (third-parg services)
TLS certificates
• Encryption keys
Czverf data fixed hask (irreversue)
Store passwords, verif integrity
bc f, 2, SHA-256
Fixed hash
bcrypt(npassword") -+ hash
Conce ts
* 5. Cross-Ori9in Resource Sharing (CORS)
• Browser security mechanism to allow/ restrict requests from
different origins (domain, protocol, port).
• Controlled by server using CORS headers.
l.
2.
3.
4.
5.
6.
7.
8.
9.
General Best Pradigs
Broken Access CMtrc,l - unauthorized access {o resources.
Exam e Res se Headers
Access-Control-Allow-Ori9in: https://example.com
Access-Cmtrd-All„-Heth0ds: GET, POST, PUT, DELETE
Access-Catrd-Allow-Headers: Content-Type, Au+orizaficn
Points {o Remember
use specific origin
instead of • in produci
ion.
Allow Onl required methods
and headers
CORS is a browser mechanism,
not a security mechanism
by ifsÖ
Cryptographic Failures — sensitive data exposed (weak encryption),
Injection — SQLi, NoSQLi, OS commad injectin
Insecure Design — desi" flaws, missing threat modeling
Security Misconfiguration - default configs, unnecessary services
Vulnerable and Outdated Components - usg old libraries
Ident;ficaiion and Aug.hen€cat;on Failures - weak autk, sessim issues.
Software and Data In!egrify Failures — untrusted updates, insecure
CI/CD.
Security Lcgging ard Yoniforins Failures - ro proper 1099irg/alertins.
Server-Side Request Forgery (SSRF) — server makes unintended
requests.
Follow principle of
least privilege
Valida\e and sanifize
all inputs.
use secure headers
(csp, HSTS, etc).
Keep dependencies
updated.
Enable logging and
monitoring.

### Slide 12 (12.webp)
300 Backend Interview Questions & Answers - 11
SUBTOPIC: Cachin & Redis
Insta ID:
* 1. What is Caching ?
Caching is Che process of storing frequently accessed data
in a fast storage (cache) so that future requests can be
served quickly.
• Helps reduce latency, database load and improves performance.
• used for read-heavy and frequently accessed data.
Can be implemented at different levels: application, database,
HTTP/Browser, CDN, etc.
How Cachi Works (Exam le)
l. first Request (Cache Miss)
5. TTL and Eviction Policies (Redis)
TTL (Time To Live): lime after which a key automatically expires.
• set TTL: EXPIRE key seconds or SET key value EX 60
Common Redis Eviction Policies
Polic
noeviction
allke s-lru
volatile-Iru
alike s-lfu
volatile-Cll
allke s-random
volatile-random
Descri fion
is full default).
Return error when me
Remove least
Remove CRU
used (from all s).
with TTL.
Request
Client
Miss
Cache
(Redis)
Store in cache
Return data
Database
(e.g., MySQL)
Remove least frequently used key (from all keys).
Remove k with shortest TTL.
Remove random ke (from all ke s).
Remove random key among ke s with TTL.
* 6. Cache Invalidation
Cache invalidation means removing or updating stale data from cache.
2. Subsequent Request (cache Hit)
Request Cache
Client
(Redis)
* 2. Redis vs Memcached
Hit
Common approaches :
l. TTL based expiration (automatic).
2. Manual invalidation on data update
(e.g., delete cache key).
3. Versioning (store version in
key) •
4. Event based invalidation (e.g., message
{ -€xamplö(karual Invalidaiicr;i
TupDATE users
SET name = Aman'
WHERE id 1;
Feature
Data structure
Persistence
Re licalion
Advanced features
Performance
use cases
Redis
Striny, Hashes, Lists,
Sets, Sorted Sets, etc.
Yes (RDB, AOF)
Yes (master-replica, cluster)
pub/Sub, Lua scripting,
Transactions, Streams
Very high
Caching, session store,
rate limiting, queues, etc.
Return data (fast)
Only key-value (String)
NO (in-memory only)
Basic (limited)
Minimal features
Very high (Simple)
Simple caching (key-value)
DEL user:l (in Redis)
queue for updates).
* 7. Cache Stampede (Thundering Herd Problem)
Occurs when a hot key expires and many requests hit the DB
simultaneously, causing high load.
[ •¯Without Protection
• Common solutions :
Many Requests
• Add random TTL (jitter).
• use locking (only one request rebuilds cache).
• use stale-while-revalidate (serve old data while Cache
refreshing).
• use background refresh.
* Distributed Caching
(expired)
* 3. Caching Strategies
I. Cache-Aside
(Laz Loadi )
Application checks cache
first, if miss fetch
from DB and store in
cache.
• Most commonly used.
1. Check caå*
2. Miss DB
3. Store cache
App
Database
2. Write-Throush
• Write to cache and DB
together (synchronously).
keeps cache always
consistent.
Higher write latency.
Write to
App Cache + DB
3. Write-behind
(Write-Back)
Write to cache only,
update DB later
(asynchronously).
• Lower write latency.
Risk of data loss
(if cache crashes
before writing {o DB).
App
Write Io Cache
(immediate)
Async
wriie la\er
Da {abase
Cache shared across multiple application servers.
• Commonly implemented using Redis Cluster or managed services
(AWS ElastiCache, Azure Cache, etc).
Helps maintain consistency and provides high availability.
Is re lication, shardi and failover.
Redis Distributed Architecture (Sim ified)
App Server App Server App Server
Redis Cluste;
Node 1
Node 2
(master)
(replica)
Node 3
(replica)
Benefits
Shared cacke for all servers
• High anilabilitg (replicas)
• Horizontal scalability
(Sharding)
• Automatic failover
Better performance
Cache
Database
* 4. Cache Hit vs Cache Miss
Cache Hit: requested data found in cache -9 served quickly.
Cache Miss: data not found in cache —+ fetch from DB, store in cache,
Shard / Parti& data across nodes
Provides high availabilify and scalability
* 9. HTTP Caching and ETags
• HTTP caching allows browsers and CDNs to cache responses.
ETag (Entity Tag) is a unique identifier For a resource (usually:n hash).
• used with conditional requests to check if the resource has c ged.
If resource unchanged, server returns 304 Not Modified (saves bandwidth).
then serve.
Com rison
As t
Res se time
Load on DB
Ste s
Common metric
Cache Hit
V fast (ms)
Read from cache
Hit ratio
Cache Miss
Slower (DB ue
Yes
Read from DB + store in cacke
= Hits / (Kits + Misses)
I-Inp cachi Flow with ETa
l. Client requests resource
2. Server responds with data + ETag: •abc123"
3. Next {ime client sends: •abd23"
4. If uncharged -+ 304 Nd Modified (ro data)
If 2000K.
charged —i new •new ETag
Ex
se: J
Tag: "abc123"
• Ca&-Contrd: public, max-gea3600
Next request:
• If-None-t•latch: •abc123"
Response (if unchanged):
• 304 Not Modified

### Slide 13 (13.webp)
300 Backend Interview Questions & Answers —
Page 12
Insta ID:
SUBTOPIC: Performance,
* I. Latency vs Throughput
• Latency: Time taken to process a single request (end-to-end).
Throughput: Number of requests processed per unit time.
Lower latency gives better user experience.
• Higher throughput means system can handle more load.
Both are important. Optimize based on use case.
Scalabilit & Load Balancin
* 6. Bottleneck Identification
• A bottleneck is a component that limits overall system performance.
Can be found using monitoring, profiling and metrics.
• Common bottlenecks: database, disk 1/0, CPU, network, slow code,
external APIs, locks, etc.
Bottleneck Area
Client
Response
Request
Server
(Process)
Client
Latency = time for I request (ms)
Exam le:
Throughput total requests / time (req/sec)
* 2. Vertical vs Horizontal Scaling
Latency: 120 ms
Throughput: 500 req/sec
CPU
Memory
Database
Disk 1/0
Network
High CPU usage
HG?h memory usage,
High query time
High disk latency
High response time
How to Identif
Monitoring (top,
Prometheus)
Heap dump, metrics
Slow query logs,
iostat, monitoring
Tracing, metrics
APM, logs
Possible Solution
Optimize code,
scale instances
Increase memory,
leaks
Add indxees,
read replicas, caching
Use SSD, optimize 1/0
Use CDN, reduce
payload size
Caching, retries,
async processing
What
How
Cost
Downtime
Limit
use case
Vertical Scali (scale U ) Horizontal Scali (scale Out)
Increase resources of single server Add more servers to distribute
(CPU, RAM, SSD)
Upgrade hardware
Expensive at high scale
May require downtime
Limited by hardware
Small/medium apps,
databases (initially)
load
Add multiple instances
Cost effective and flexible
Minimal / zero downtime
Can scale almost indefinitely
High traffic apps,
microservices, distributed systems
External API Slow third-party
responses
* 7. Connection Limits
* 3. Load Balancers
Distribute incoming traffic across multiple
servers.
• Improve availability, reliability and scalability.
Can be hardware based (F5, Citrix) or software based (Nginx, HAProxy,
Aws ALB/ELB).
T of Load Balancin
Descri lion
• Each server, database or service has a limit on the number of concurrent
connections can handle.
Too many connections can lead to high latency, timeouts or crashes.
• Use connection pooling to reuse connections.
Set appropriate limits and use queuing/rate limiting.
Exam e: Database Connection Gmits
PostgreSQL max-connections (default 100)
• use connection pool (e.g. HikariCP, P9Bouncer)
• Avoid creating new connection per request
* 8. Database Read Replicas
Read replicas are copies of the primary database used for read operations.
• Helps distribute read traffic and improve scalability.
i • Writes 90 to primary (master) and are replicated to replicas (asynchronously).
Round Robin Reques€s distributed sequentially.
Least Corrections Send to server with least active
IP Hask
Weighted
connections.
Same Client IP always goes {o
same server.
Assign different sewers.
Requests
Load Balancer
(Nginx / ALB)
Server 1 Server 2 Server 3
Application
write (INSERT,
uPDATE, DELETE)
Primary DB
Benefits
• Reduces load on primary DB
Improves read performance
Read (SELECT) • High availability
• Can scale read traffic
easily
Considerations
• Replication lag (eventual
* 4. Health Checks
• Load balancer periodically checks if server is healthy.
• If server Fails health check, it is removed from rotation.
• Types: HTTP health check, TCP health check, custom endpoint (e.g. /health).
Response 200 0K
Periodic request
Load Balancer (e.. /health)
Server
healthy
(else unhealthy)
* 5. Reverse Proxies
• Sits in front of application servers and forwards client requests.
Provides features like SSL termination, caching, compression,
routing, rate limiting, security (hides infernal servers).
(Master)
Read-after-write consiste
• I.Jse for read-heavy
* 9. CDN and Static Asset Delivery
• CDN (Content Delivery Network) stores static assets (images, CSS, JS, videos)
at edge locations closer to users.
Reduces latency, bandwidth usage and load on origin server.
Common CDNs: Cloudflare, AWS CloudFront, Akamai, Fastly.
User
(India)
User
(us)
Benefits
CDN
(edge servers)
• N9inx, Apache, Traefik, Envoy.
Client
Nginx
(Reverse proxy)
App Server 1
App Server 2
Benefits
• Hider iontenal
infrastructure
Load balancing
SSL terminatton
• Caching static files
Security and filteri
• Faster conient delivery
Reduces load on backend server
Improves global availability
• Handles high traffic and spikes
Origin Server
(stafic assets) CSS, JS, Images,
Fonts, Videos, etc.
Common Use Cases
• Stalic files imases, CSS, JS)
• Vldeo stream'
• Downloadable
Large public assets
used along with caching headers

### Slide 14 (14.webp)
300 Backend Interview Questions & Answers — & 13
SUBTOPIC: Microservices & API Gatewa
Insta l):
•
I. Monolith vs Microservices
Monolith: Single application, all modules (Ill, business logic, DB)
in one codebase, deployed as one unit.
Microservices: Application divided into small, independent
services, each responsible for a specific business capability.
* 5. Infer-service Communication
• Microservices communicate with each other using network calls
• Common protocols: REST (HTTP), gRPC, messaging (Kafka, RabbitMQ).
As ect
Architecture
Deployment
Scalability
Technology
Fault isdation
Development
Best for
Monolith
Single codebase
Deployed as one unit
Difficult (scale b.'hole app)
Single stack
Low (one bus can bring down
app)
Simple initially
Small/medium apps
Microservices
Multiple small services
Independent deployment
Scale individual service
Can use different stacks
High (service failures isolated)
Complex (needs DevOps)
Large, complex, rapidly
growing apps
(E-commerce
Protocol
REST
(HTTP)
• gRPC
Use Case
Descri •on
Text-based, Nely Simple services,
Simple, widely Hi3her latency,
more overhead
used
external APis supported
Binary, uses Infernal service High performance, Complex
Protocol Buffers communication strong typing set up
Message Queue Asynchronous Events, background Decoupled, resilient, Not real-lime
(more complex)
(KAPKa,/Rabbfh2) communication tasks
* 6. S nchronous vs As nchronous Communication
( uest-Re )
Client waits for response
us HTTP/gRPC
coupling
used for real-lime operations
agmple: Get user details
nchronous (Event-Driven)
Client does not wak
Message queues (Kafka, RabbitMQ, SNS/SQS)
Loose coupling
used for background jobs, events
Send order confirmation email
* 2. Service Boundaries
• A service boundary defines the scope and
responsibility of a microservice.
• Each service should have a single, well-
defined business capability.
• Guidelines to define boundaries:
l. Based on business domain (Domain
Driven Design — DDD).
2. High cohesion, low coupling.
3. Own data and logic.
User Service
(users, Profiles)
Produd Service
(Products, Inventory)
Order Service
(Orders, Payments)
Notification Service
(Emails, SMS)
• Sypgwronous: user login, Feick product, payment.
Asynchronous: Send notifications, process orders, analytics.
7. Database per Service
• Each microservice should have its own database
• Services should not share the same database (avoids coupling).
• Improves independence, scalability and fault isolation.
Independent scaling
user Service Product Service Order Service
4. Communicate via well-defined APIs/events.
* 3. API Gateway
API Gateway ads as a single entry point for all client requests.
Routes requests to appropriate microservices.
Can handle cross-cuffing concerns like authentication, rate limiting,
User DB
(MySQL)
Product DB
(PostgreSQL)
Order DB
(MongoDB)
• Technology flexibility
. Faull isolation
: • Clear ownership of data
! Challenges)
• Distributed transactions
Data consistency
• Data duplication
logging, etc.
Client
(Web / Mobile)
API Gateway
(Routing, Auth,
Rate Limiting, Logging)
user Service
Product Service
Order Service
8. Distributed Tracing
Helps track a request as it flows through multiple services.
useful for debugging latency issues and understanding service dependencies.
Common tools: Jaeger, Zipkin, OpenTelemetry, AWS X-Ray.
Common Features
Request routing
• Authentication & authorization
Rate limiting
* 4. Service Discovery
Request/response transformation
Caching
Monitoring & logging
Client Request
123)
anl
User Service
API Gateway
Order Service
• Service discovery helps services find Che network location (IP:port) of
other services dynamically.
Needed because service instances can scale and change frequently.
* 9. Microservices Trade-offs
• Types:
I. Client-side Discove
Client queries a service registry
to get list of instances,
Then load balances requests.
• Examples: Netflix Eureka,
Consul.
2. Server-side Di
Client sends request to a
load balancer (or API Gateway)
which queries service registry.
Examples: Kubernetes (DNS),
AWS Cloud Map.
Scalabilit
Technolo
Fault Isolation
De ment
Dey+pment
Data YanasertEnf
Overall
Advan
Scale individual service
Use different stacks
Failure in one service doesn't
bring down entire system
Fasfer
small teams
Database per service (Nnership)
Flexible, resilient, scalable
Benefits
! • Ed-to-end visibility
Payment Service • Identify services
• failures easily
(Fms)
Disad e.s
More infrastruckure and exi
Re uires lot team skills
More network caus and failure points
x and versionin
c
Re uires stron
and monitri
Distributed {ransac€ions and consistency
operaticnal complexity ard cost

### Slide 15 (15.webp)
300 Backend Interview Questions & Answers — & 14
SUBTOPIC: Messa e Queues & Event-Driven Architecture
bandaa
Insta ID: @techbd—
* 1. Message Queues vs Event Streaming
Message Queue: stores messages temporari , processes and
removes them after consumption. Usually or task processing
and asynchronous communication.
Event Streaming: stores a continuous, ordered stream of events
(often persisted for longer). Used for real-lime analytics, event
6. Retries and Dead-Letter Queues (DLQ)
Retries: used when message processing fails (temporarq error)
Use exponential backoff to avoid overwhelming the sysEem.
Dead-Leffer Queue (DLQ): stores messages that fail even after
multiple retries (permanent failure)
sourcing ,
As t
Pur ose
Retention
Consumption
Exam
Use cases
logs, etc.
Messa e Queue
Task ssi (work ueue)
Short-term (until consumed)
Usua once (removed)
RabbitMQ, ActiveMQ, sas
Background jobs, email,
file rocessi
Main Queue
(orders)
Consumer
(process order)
Success
(ACK)
Event Streami
Real-time event data (stream)
Lo -term (confi urable)
Multi consumers (r a
Katu Kinesis, Pulsar
aggregation, anal$ics,
event sourci , real-time ML
RabbitMQ
Messa e ueue (broker-based)
Broker with exchan es/ ueues
Per queue
Moderate (ihousands/sec)
(can ist)
In-me
(direct, topic,
Task queues, complex routing,
reliable messagin3
Farl (after N refries)
• Invalid data
Dead-Letter Queue
(orders. DLQ)
* Kafka vs RabbitMQ
As ct
Model
Architecture
Orderin
Thr h
Persistence
Routing
Best for
Kafka
Event streamin (
-based)
Distributed, Tioned
Per partition
Ve hi h (millions/sec)
Disk-based , confi arable
Topic-based (pub/sub)
Event streaming, lary scale
data pipelines
7. Delive Semantics
Semantic Definition
: At-most-once Messase delivered
(may be lost)
At-least-once Message delivered
one or more limes
(duplicates possible)
Exactly-once Me delivered
exact( once
Low latency,
no duplicates
No message
loss
NO loss,
no duplicates
* Eventual Consistency
In distributed, event-driven systems, u
so data may be temporari Inconsisten
• External service down
• Business rule violation
Use cases
Possible message data (l s,
analytic;
loss
Duplicates
Most common
need be in practice
handled
Complex and Critical financial
higher overhead events, idempotent
stems (Kaüa
ales propagate asynchronously,
across services,
* 3. Producers and Consumers
Producer: publishes messa3es to a topic/queue,
Consumer: reads and processes messages.
Can be multiple producers and multiple consumers (scales horizontally).
• Eventuall!, all services wi see the same data.
• Common m microservices and event-driven architectures.
Producer I
Producer 2
Producer 3
Consumer
Consumer 2
Consumer 3
Publish event
User updates UserUpda±ed
Other services
Data will be
profile service
Message Queue
(Topic / Queue)
consistent eventually I
(Email, Analytics, etc.)
(not immediately)
* 9. Event-Driven Architecture (EDA)
Services communicate via events instead of direct calls.
Each service reacts to events and performs its own logic.
Loose coupling, better scalability and resilience.
•
•
4. Topics, Partitions and Consumer Groupf (Kafka)
Topic: logical channel to which producers publish messages.
Partition: topic is divided into multiple partitions for parallelism.
Consumer Group: group of consumers Chat share partitions
(each partition consumed by only one consumer in a group).
order
Service
event
T •c: orders
Partition 0
Partition I
184]
Message Broker
(Kafka / RabbitMQ)
Partition 2
Points
• Maintains order
within a partition.
• Different partitions
can be consumed
in parallel.
Add more cmsumers
to increase
throughput
Payment Process
Service payment
Notification email/ShS
Service
Inventory Update sirk
IO. Ke Interview Points & Best Practices
Consumer Grou (order-service)
Consumer 3
Consumer I
Consumer 2
(partition O) (partition l) (partition 2)
* 5. Acknowled3ments (ACK)
After processing a message, consumer sends an acknowledgment
to the broker.
If noot acknowledged, message may be redelivered (at-least-once).
• Kafka: Offset commit. RabbitMQ: ack/nack.
Consumer reads
message
Process message
Send ACK
(offset commit)
t Points
• When use message queues vs evenf
• How Kafka ensures high throughput?
• Difference between topic and partition?
• Role of consumer groups
• How to handle duplicates (idempotency)?
• How Io design retry mechanism and DLQ?
• is exactly-once processing in Kafka?
• to ensure ordering ef messages?
• H" to achieve eventual consistency)?
• Real-world use cases of EDA?
Best Practices
Design idempotent consumers
• Use retries with exponential backoff
• Monitor queue lag ard consumer Health
Set appropriate partition count
• Use DI-Q for failed messages
• Keep messages small and self-contained
• use schema registry (Avro/ Protobuf)
Implement tracing and mmitoring
Choose right tool: Kafka for streams,
RabbitMQ for task queues
Handle versioning o/ events
•

### Slide 16 (16.webp)
300 Backend Interview Questions & Answers
15
Insta ID: @techdb-bandaa
SUBTOPIC: As nchronous Pr
•k 1. Synchronous vs Asynchronous Execution
Synchronous: tasks execute one after another, each waits for
previous to complete.
Asynchronous: tasks can start and continue without waking for
previous to finish.
Async helps improve performance for 1/0 bound tasks (network,
file, DB calls).
rammin & Concurrenc
Promises and async/await (JavaScript)
Promise: represents a value that be available now, later or never.
• states: Pending -+ Fulfilled / Rejected (error
async/await: syntactic sugar over promises, makes async code look
As
Execution
Thread usa e
Res se time
use cases
Synchronous
Asynchronous
S nchronous
Sequential
Blocked while waiti
Hi her (wails)
Simple logic, CPU bound
Task 1
Task 2
Task
Task 2
As nchronous
Non-blockin , concurrent
Can do other work
Lower (doesn't waif)
1/0 (APIs, DB, file)
Task 3
synchronous.
Promise Chain Exam
fetchDaEa()
.then(res process(res)
. then(data save(data)
. catch(err handle(err));
As nc/Await Exam le
async function getData() {
consi res = await fetchData();
const data = await process(res);
await save(data);
} catch (err) {
handle(err);
Time
Time
6. Blocking vs Non-Blocking 1/0
Blocking 1/0: thread waits until operation completes (idle).
Non-blocking 1/0: operation is initiated and control returns immediately.
Task 3
* 2. Concurrency vs Parallelism
Concurrency: multi le tasks make progress over Gme (not necessarily
at the same time
• Parallelism: multiple tasks run at the same {ime (truly simultaneous).
Concurrency can be achieved on single core using techniques like
event loop, context switching.
As ct
CPU usa e
Com (exit
Examples
Blockin 1/0
Waits (blocked)
Low (thread idle)
Sim
File read (traditional),
synchronous API call
Non-Blockin 1/0
Continues execution
Hi her (can do Other work)
More com lex (callbacks, event loop)
Node.js 1/0, NIO (Java),
async/await
Concurrenc
Parallelism
Meani
Re uires
Goal
Example
Handle multi le tasks (over ) Run multi {asks at the same {ime
i 7. Thread Pools
A thread pool maintains a pool of worker threads {o execute Easks.
• used {o avoid expensive thread creation and to limit concurrency.
• Common in backend servers (e.g., Java ExecutorService, Node.js worker pool).
Can work on sin le core
Better responsiveness
Event loop, multithreading
Mulli le cores/CPUs
Increase throughput
Mulli-core processing,
multiprocesstng
Task Queue
Task 2
Thread Pool
Worker I
Execute Tasks Bene Its
* 3. Threads vs Processes
Process: independent program own memory space.
Thread: lightweight unit of execution within a process, shares memory.
Task 1
Task 2
Task 3
• Reuse threads
• Conirol concurrency
Better resource usage
• Improves performance
As t
Process
Se {e memo s
Creation time Slower
Thread
Shared memo s
Faster
8. Race Conditions and Synchronization
Race condition: when multiple threads/tasks access and modify shared data
concurrently, leading Io incorrect results.
Communication IPC ( i s, sockets, etc.)
(eas )
Shared mem
Low (shares memory)
Isolation
Hi h
use cases Independent applications Concurrent tasks in same app
* 4. Event Loop (Single Threaded Concurrency)
• Event loop alloxts non-blocking 1/0 in single threaded environment
(e.g., Node.js).
• Handles callbacks, promises and async tasks using different queues.
•
Synchronization techniques:
Locks/MuEex
• Semaphores
Atomic operations
Synchronized blocks/methods
Exam (Race Condition)
let counter = O;
// threads incremen\ing
countert+ // can lead incorrecf value
fix usin Lock (Pseudo code)
lock-acquire();
• Immutability (avoid shared state)
counter";
lock.release();
9. Timeouts and Cancellation
Timeout: sei a maximum time to waif For an alion (e.g., API call, DB query).
Cancellation: abilify Io slop an ongoing operatn (e.g., user closed request).
in resource management and belter user experience.
Helps
seiTtmeout
1/0 (file, nekwork)
Promise. Eken()
Event Flou
l. Execute synchronous code.
Event
Loop
Callback Queue
Microtask Queue (Promises)
Task Queue (setTtmeuf, 1/0)
Ke Points
Single ihreaded Can handle
2. mck {asks From microtask queue (promises) A many cmcurreni VO operations.
• Microtasks (promises) have higher
3. Then pick tasks from callback/fask queue.
priority than matroiasks (selfimeouf).
4. Repeal coniinuously.
• Does not create new ihreads öor 1/0.
Exam le JavaScri - Fetch with Timeout
const controller = neu AborfConiroller();
{imeoui {
coniroller.abort(); // cancel request
l, 5000);
felch(url, { signal: controller. signal
.then(res
.caich(err console. cancelled"));
Best Practices
• Sei reasonable limeoufs.
• Handle cancelldicn properly.
• Release resources on
Use retry backoff if needed
Propa3ate cancellation in
microservices (e.g., request
timeouts API gateway).

### Slide 17 (17.webp)
300 Backend Interview Questions & Answers — & 16
SUBTOPIC: Docker, Depl ment & CI/CD
Insta ID:
l. Docker Images vs Containers
Docker ima3e: read-only template containing application code,
dependencies and configuration.
Container: runnable instance of an image (isolated environment).
Multiple containers can be created from the same image.
Cl (Continuous Integration)'. automatically build, test and integrate code changes
CD (Continuous Delivery/Deployment): automatically deliver or deploy to production.
Aspect Inigralicn (Cl) Conliruus Delivery (CD) Confinacus Dep!csment (CD)
Goal Integrate ccde frequently Prepare for release
As ct
Nature
State
Size
Lifespan
Example
Analogy
Docker Ima e
Read-only template
Immutable
Docker Container
Running instance
Mutable (has slate)
Larger (includes all dependencies) Lightweight (uses image layers)
Tri33ered by Code commil
; Steps
Build, lest, lint
Human
Not required
until deleted
node:18, myapp:vl
Class / Blueprint
Created, started, slopped, removed
Container ID (e.g., ab12cd)
Object / Instance
intervention
Benefit
bu detection
After successful CI
Buld, test, deploy
to s in
Manual approval
(optional)
Reliable releases
Automatically deploy
production
After successful lests
Build, test, deploy Io
action
Not required
Faster delive
* 6. Build and Deployment Pipelines
• Pipeline automates Che steps from code commit to deployment.
Common tools: GitHub Actions, GitLab Cl, Jenkins, CircleCl, etc.
* 2. Dockerfile and Multi-stage Builds
Dockerfile: text file with instructions Io build a Docker image.
Mulli-stage build: uses multiple stages to create smaller and secure
images (build deps only in build stage).
Code
Commit
Build
(Docker image)
Run
Tests
Push Image
(Docker Hub/ECR) (Staging/Prod)
Basic Dockerfile Exam le
FROM node: 18
WORKDIR /app
COPY package *.json 4/
RIJN npm install
COPY
EXPOSE 3000
CMD ["node", "server.js")
Mulli-sta e Build Exam le
Benefits
Build stage
• Smaller
FROM node:18 as builder
WORKDIR /app
COPY package*.json . /
RIIN npm insiall
COPY
RIJN npm run build
# Production stage
FROM node: 18 -slim
WORKDIR /app
image size
• Faster
deployment
• No
tools in
More secure
Exam le (GitHub Actions - si lified)
name: CI/CD
on: [push]
jobs:
build :
runs-on: ubuntu-latest
steps:
- uses: actions/checkout@v3
- run: docker build -t myapp
- run: docker push myrepo/myapp:latest
- run: kubectl
7. Kubernetes Fundamentals
Ke
I.
2.
3.
4.
5.
6.
7.
Ste
Checkout code
Build Docker image
Run tests (unit/inlegraiim)
Push image registry
Deploy Io staging/produciion!
(Optional) Run health checks
(Slack/Email)
COPY --from=builder /app/dist . /d;st
COPY package *.json . /
RIJN npm install --production
CMD ["node", "dist/server.
* 3. Container Networking
Docker provides multiple network modes for container communication.
Containers can communicate using service names in user-defined networks
le: use •defined reWork
Network Ty
Description
Kubernetes (as) a container orchestration platform for deploying, scaling
and managing containers.
Key components: Pods, Deployments, Services, Ingress, Confi9Maps, Secrets.
Kubernetes Cluster
Master Node (Control Plane)
Conlroller
API Server Scheduler
eicd
Mana er
bridge
host
none
overlay
macvlan
Default , conta;rers m same docker network create app- net
docker run -d --name db \
ugs network slack (no isdatim)
--network app-net mysql:8
Worker Node
Worker Node 2
No network access
docker run -d --name app \
--network app-nel myapp:vl
Common 0b' ds
• Pod: smallest depl+ble unit
• Deployment: manages replicas
• Service: exposes pods
• Ingress external access (HTTP)
• Confi3Map: configuralion
• • Secret: sensitive data
; • Horizontal Auloscaler
auto scales Eased cm CPU/æmory
used in multi-hos± ()ocker Swarm)
Containers can communicale
Assigns MAC address €0 container
using hostname:
(like physical device)
e.g., app db
i 8. Rolling Deployments and Rollbacks
• Rollin3 deployment: gradually replaces Old version with new version (zero downlime).
Rollback: revert to previous version F issues occur. Commands (K8s)
* 4. Environment-specific Configuration
• use environment variables, .env files, or config maps (in Kubernetes).
• Avoid hardcoding config values in image.
• Different configs for dev, staging, production.
usi .env file (docker.com
usi Environment Variables
version: '3'
docker run -e NODE_ENV-produciion \
services:
-e) myapp:vl
app:
image: myapp: VI
env_file:
Best Practices
. env
Keep secrets in secret managers (rot in code). ¯
• use different config for each environment.
• use Kubernetes Confi9Maps/Secrels for production.
vl (old) Rolli
Pod Pod Pod
v2 (new
) kubectl set ima3e deploymeni/app
pod pod pod kubeckl status :
kubecil depbymeni/app
* 9. Blue-Green vs Canary Deployments
Blue-Green: two identical environments, switch traffic to new version.
Canary: gradually Shift small % of traffic to new version.
As
• Traffic
Risk
Resource
use case
Blue-Green De ment
Two environments (blue & reen)
Switch 100% at once
Low (e rollback)
Hi her full env)
Critical releases, low risk switch
De ment
Si (e environmeni( al rollout)
Incremental (e.
., 107. 507.)
Lower ( radual, real user )
Lower
Test real fraffic, reduce risk

### Slide 18 (18.webp)
300 Backend Interview Questions & Answers — Egge 17
SUBTOPIC: Backend Testin & Code Qualit
Insta ID:
* 1. unit vs Integration vs End-to-End Testing
• unit test: tests a small piece Of code (function/class) in isolation.
Integration test: tests interaction between multiple components
(e.g., service + DB).
• End-to-end (E2E) test: tests complete user flow from frontend to
* 6. Database Testing
• Verify correct data is stored, updated and deleted.
• Test schema constraints, transactions, and data integrÆy.
• use a separate test database (never production).
Approaches: real DB (test container), in-memory DB (H2, SQLite).
backend (through real system).
Unit Test
Integration Test
Scope Single function/class Multiple components
Thin s to test
CRIdD operations
Exam e (Inte ration Test)
I. Insert test data
Dependencies Mocked
Speed
Reliabili
Examples
Fast
Low
Real or partially
mocked
Moderate
Medium
Medium
End-to-End Test
Complete applicatim
Real (DB, external
services, Ill)
Slu
Lower (flak )
Hi h
Test user signup flow
Data constraints (unique, not null, FK)
2. Call API/service
• Transactions and rollback
3. Verify data in DB
Complex queries and stored procedures
4. Cleanup after test
Data consistency and migrations
7. Load and Stress Testing
Load testing: check system behavior under expected load
Stress testing: check system behavior beyond normal capacity (find breaking Ft).
Test service meihod Tesl API with DB
Tools: JMeter, k6, Gatling, Locust.
* 2. API Testing
Validate API endpoints for correctness, performance and security.
Check status codes, response body, headers, schema, edge cases.
Tools: Postman, curl, REST Assured, pyles€, Supertesl, Newman.
What to test?
Exam le (curl)
• status code (200, 400, 401, 500)
curl -X POST \
As d
Goal
Load
Metrics
use case
Load Teslin
Measure rformance
Expected traffic
Response lime, throughput,
rate
Ensure system meets SLA
error
Stress Test;
Find system limits
Hi her than ex cled
Same + breaking point
Identify bottlenecks and
fa;lure behavior
Response schema and data
users
-H 'Content-Type: • Response lime (mean, p95, p99)
• Authentication and authorization :
limiting and error handling
* 3. Mocking and Stubbing
Mocking: replace real dependency with a mock object and verify interactions.
Stubbing: provide predefined responses without checking interactions.
used Io isolate the component under lest and avoid external dependencies.
I ! • Throughput (requests/sec)
users
• Error rate
CPJ, memory, DB connections users
8. Test Coverage
Measures how much code is executed
Load Testing
Tool
(JMeter/k6)
by tests.
Applicatim
(Backend)
As
Focus
use case
Example
Tools
Mocking
Verif interactions
I-Init test;
Mock DB call and check
if called
Mockito (Java), Jest JS),
unidest.mock (Python
Stubbin
Provide fixed response
unit/l ration Cesti
Slub external API response
Same tools (using stubs/fakes) !
High coverage he catch bugs, but 100% is not necessary
• Focus on meaning ul tests, not just coverage numbers.
i Covera e
Exam le (Java- Jacoco)
I. Line coverage: % of executed lines
mvn test
i 2. Branch coverage: % of executed branches i
mvn jacoco:report
3. Function coverage: % of executed functions generates coverage report
4. Statement Covera3e: % of executed Stalements i
! 9. Code Reviews
* 4. Test Fixtures
Test fixtures• pre-defined setup data and environment used for tests.
• Helps keep tesls consistent and reusable.
• Can include test DB data, mock objects, files, config, etc.
Exam le ( test)
Review code before merging to maintain quality and catch issues ear
Check for correctness, security, performance, readability and architec are.
What to look for?
Best Practices
Correctness and edge cases
• Keep PRs small and focused
Code readabilky and mainlainabiGty
Be constructive and respectful
Proper error handling
• use automated checks (lint, tests)
Security issues (input validation, auth)
• Ensure tests pass
1.
2.
3.
4.
Setup fixture: run before test (create data)
Teardown fixture: run after lest (cleanup)
I def user-data():
Shared fixture: reused across multiple tests
return {"name": "Alice",
Parameterized fixture: different data seis i
•age": 20}
Ensures that the API contract between services (provider and consumer)
does not change unexpectedly.
Validates request/response structure, not business logic.
Tools: Pad, Spring Cloud Contract.
Performance bottlenecks
• Tests added and Coverage
Follow coding standards
• Discuss design choices
i • Share knowledge with team
* 10. Clean Architecture & Testable Code
Write modular, loosely coupled and testable code.
from frameworks (DB, web, etc.).
Separate business
• use dependency in' aon and interfaces for easy testing
Consumer
(expects contract)
Contract
(request/response schema)
Provider
(verifies contract)
• Single Responsibility Principle (SRP)
Dependency Inversion Principle (DIP)
Keep bustness logic independent
I • use interfaces and abstractions
! I • Prefer composition over inheritance
Controllers (API la er)
Services (Business L ic)
Repositories (Data Access)
Write
tests for
each layer

### Slide 19 (19.webp)
300 Backend Interview Questions & Answers — Ygge 18
SUBTOPIC: Backend Testi & Code Qualit
bandaa
Insta ID: @techyy—
* 1. Unit vs Integration vs End-to-End Testing
Unit test: tests a small piece of code (function/class) in isolation.
Integration test: tests interaction between multiple components.
End-to-end (E2E) test: tests complete user flow from frontend to
backend (real environment).
As ect
Unit Test
Inte ration Test
End-to-End Test
Si le function/class Multiple com ents efe applicatim
Sco e
* 6. Database Testing
• Verify correct data is stored, updated and deleted.
Test schema constraints, transactions, and data integrity.
• Use a separate test database (test container / in-memory DB).
Tools: Testcontainers, H2, SQLite, pytest, Flyway (migration).
Exam le (In ration Test)
Thi s to test:
CRUD operations
def :
• Constraints (unique, nd null, FK)
Environment Mocked dependencies Real or partially Real environment
• Transactions and rollback
(DB, services, IJI)
real components
user = 20)
saved =
assert saved.name "John"
assert saved.age 20
Speed
Reliabili
Cost
Tools
Example
Fasi
Low
unit, pytest
Moderate
Medium
Medium
Spring Boot Test,
Testcontainers
Slow
Lower (flaky)
Cypress, Selenium,
Playwri hl
User Signup flow
• Data consistency
Migrations (schema changes)
* 7. Load and Stress Testing
Load testing: check system behavior under expected load.
• Stress testing: check system behavior beyond normal capacity.
Test calculateTotal() Test service + DB
• Tools: JMeter, k6, Gatling, Locust.
Metrics to monitor:
* 2. API Testing
• Validates API endpoints for correctness, performance and security.
Checks status codes, response body, headers, schema and edge cases
Types: functional, negative, security, load testing etc.
Tools: Postman, Curl, REST Assured, Newman.
Exam le (curl)
curl -X POST http://Iocalhost:8080/api/users W: • Status Cdes (200, 400, 401, 500)
• Response schema and dafa
-H "Content-Type: application/json" \
• Authentication authorization
-d {"name" : "John", "age" : 20}'
• Headers (content-type, cack etc.)
Rate limiting and error
3. Mockins and Stubbins
Mocking: replace real dependency with a mock object and verify interactions.
Stubbing: provide predefined responses without verifying interactions.
Virtual IJser
As ct
Pur se
Use case
Example
Tools
Mockin
Stubbin
Verif behavior (interactions) Provide fixed responses
unit testing
Verify DB call made
Unit/ Integration testing
Return mock user data
Response tirt* (avg, p95, p") Load Testing Virtual IJser 2 Backend
Throughput (requests/sec)
Tool
Application
• Error rate (70)
(JMeter / k6)
CPJ, memory, DB connections
Virtual User N
8. Test Coverage
Measures how much code is executed by tests.
•
High coverage helps catch bugs, but 100% is not necessary.
Focus on meaningful tests, not just coverage numbers.
Exam (Jacoco - Java)
of Covera e:
T
Line coverage: % of executed lines
mvn test
•
coverage: % of executed branches mvn jacoco:report
Function coverage: % of executed functions -5 generates coverage report
• Statement coverage: % of executed statements (HTML with % coverage)
9. Code Reviews
Review code before merging to maintain quality.
Check for correctness, security, performance, readability and design.
Mockito (Java), Jest (JS), Mockito, WireMock, Jest,
unittest.mock (p hon)
Sinon
4. Test Fixtures
• Test fixtures: pre-defined setup data and environment used for tests.
Helps keep tests consistent and reusable.
Types: setup fixture (before test), teardown fixture (after test), shared fixture.
Correctness and edge cases
Code readability and maintainability
Best Practices:
Keep PRs small and focused
Be constructive ard respectful
Exam le (p test fixture)
import pytest
def :
# setup code
client
yield client
# teardown code
* 5. Contract Testing
Common fixtures:
Test databag
Mock objects
• sample files/data
• Environment config
Test users
Proper errr handling
• Use automated checks (lint, fests)
Security issues (input validation, auth)
Discuss design choices
Performance bottlenecks
Share knowledge with team
Tests added and coverage
Avoid nitpicks, Focus in inporfant
issues
10. Clean Architecture (for Code Quality)
Write modular, loosely coupled and testable code.
Separate business logic from frameworks (DB, web, etc.).
use dependency injection, interfaces and well-defined ers.
• Ensures that the API contract between provider and consumer does not change
unexpectedly.
Validates request/response structure (schema), nd business logic.
Tools: Pact, S ins Cloud Coniract.
Contract Test
Consumer
(expects contract) Contract
(Pact)
(schema)
Provider
(verifies contract)
Princi les:
Single Responsibility Principle (SRP)
Dependency Inversion Principle (DIP)
Keep business logic indeperdent
Use interfaces and abstractions
Prefer c.osition over inheritance
Easy to test and maintain
La ed Architecture Ex le:
Cmfrollers (API la )
Write
Services (Business LY) tests
each layer
Repositories (Data kcess)
•

### Slide 20 (20.webp)
300 Backend Interview Questions & Answers
SUBTOPIC: Distributed S stems & Reliabilit Patterns
Insta 11):
1. CAP Theorem in Practice
CAP theorem: In a distributed system, you cannot achieve
6. Idempotency Kegs
• Idempotency: same request can be processed multiple times without
changing the result after the first successful execution.
Consistency, Availability and Partition Tolerance at Ehe same time.
• use idempotency keys to handle retries, duplicate requests (common
You can onl choose any two.
Partition t%ce (P) is mandatory in distributed systems (network
failures can happen), so we usually choose between C and A.
In practice, systems make trade-ofFs based on use case.
Model Cons• (C) Anilabl' (A) Partition Tolerance (P)
Exam
in payment APIs, webhooks, etc.).
How it works?
Exam le
CA
x
Traditional
RDBMS (single node)
HBase, MongoDB
I. Client generates a unique key for request. • POST /paymenls
Headers:
2. Server stores the key with response/resul€.
3. If same is again, 12345
instead of processing again.
If refried returns same
payment result.
v/
x
Real-world use cases
x
(in CP 7. Sagas and Compensating Transactions
Cassandra, DynamoDB, • Saga: pattern Io manage distributed transactions across mulliple services.
i • Each service performs a local transaction and publishes an event.
Redis (cluster), DNS
If any step fails, compensatin3 transactions are execu€ed {o undo
CP: banking systems (prefer consistency over availability)
• AP: social media, feed systems (prefer availabili€ )
Single server systems (no network partitions
2. Circuit Breakers
Prevent cascading failures when a dependent service is failins
Slops making requests a failing service temporarily.
Common states: Closed —Y Open Half-Open.
Failures > threshold After timeout
Benefits
4. Ship
Order
Cancel Order
Closed
(normal)
Open
(fail fast)
Open . Prevents overload
I previous steps.
I. Create Order
2. Process
3. update
(Reserve item)
Payment
Inventory
If step 3 fails
Com ti Transactions (undo)
Cancel Payment
Release Inventory
8. Outbox Pattern
(testing)
Faster faire resporseti
•
Success (reset)
Failure again
• Improves system
Stability
3. Retry Policies and Exponential Backoff
Retries help handle temporary failures (network issues, timeouts, 5xx errors). ;
Exponential backoff increases the wait time between retries to avoid
Ensures reliable event publishing along with database chan es.
Solves the problem of dual write (DB update + event publish
Write data and event to the same DB transaction (outbox table),
then a separate process publishes the event.
Database (single transaction)
overloading the system.
Backoff formula
delay = base • 2 An
• base = initial delay (e.g., 100ms)
• n = retry attempt number
• often add random jitter Io avoid {kunder;ns herd}
4. Timeouts and Bulkheads
Exam (max 3 retries)
• Attempt I 100ms
• Aftempi 2 200ms
• Adempt 3 400ms
Event Pdi+tr Messase Queue
Application
Business Data Outbox Table (worker) (Kafka/RabbiiMQ)
(orders, users, etc) (event data)
* 9. Leader Election
used elect a single leader among multiple nodes for coordinating tasks.
• Common in distribu(ed databases, schedulers, consumers.
Popular tools: Zookeeper, etcd, Consul (uses heartbeats and leases).
How works?
Ilse cases
Timeouts: set a maximum time to wail for a response from a service. i
Bulkheads: isolate resources (Ehreads, connections) so failure in one
componenl doesn't affect others.
Timeouts
Prevent requests from hanging forever
Sei different timeouts for conneci,
read and wriie
Return a fallback response on timeout
connectTimeout = IS
readümeoul = 2s
writeT•meoui = 2s
Bulkheads
• use separate thread pools /
connection pools per service
• Limits Ehe damage of a failing
service
Improves fault isolation and
system stability
• Distributed task scheduling
1. Each node tries to acquire a lock / lease
Managing cluster state
2. One node becomes Ehe leader
• primary node in databases
3. Leader sends periodic heartbeats.
I i 4 If leader fails, andher node is eleded.
Avoiding spli€-brain
* IO. Failure Recovery and Graceful Degradation
Failure recovery: deled failures, retry, restore service, recover state.
Graceful degradation: system continues with limited functionali€y
Thread Pool A Thread Pool B Thread Pool C
(Service l) (Service 2) (Service 3)
'i
instead of complete failure.
Techni ues
• Healik checks and auto-restar{
Fallback responses (cached data)
Feature t%3S (disable nan-critical features)
Queueing requests for later processing
• Read replicas and Failover
Exam (Graceful De radation
If recommendation service is down,
show popular items instead
If payrnent service is slow, allow
COD instead of online payment.
• Serve cached data DB is down.

---


## 11. System Design Interview Questions & Trade-offs {#11-detgzwbik_f}

﻿# Instagram Carousel: DeTgZWBiK_f
Source: https://www.instagram.com/p/DeTgZWBiK_f/
Slides: 20

### Slide 01 (01.webp)
Balancer
555
Client
Microservices
-9
e Cache :
300
-9
-9
-9
-9
Database
Arch'&edure
Trae-offs
Scabbility
pea Sys\.ems
SYSTEM DESIGN
INTERVIEW QUESTIONS
%ßics
Databases
(SQL / NoSQL)
Microservices
(Design & patterns)
System Design
Patterns
& ANSWERS
Scalability
(Horizontal / Vertical)
Messaging
(Kafka, Queue)
Security
& Reliability
Distributed
Systems
Load Balancing
& Traffic Mgmt
Consistency
& CAP Theorem
Ideal For:
Networking
(HTTP, DNS, TCP/IP) ,
Monitoring
& Loggins
Replication
& Sharding
300 Carefully Curated Questions
Detailed and Easy-to-Understand Answers
Diagrams and Architectures
Real-World Examples
Interview Focused
• Software Engineering Interviews
• Product Based Companies (SDE)
• System Design Preparation
• Colleqe Placements
Interview
Ready .
Caching
(Redis, CDN)
Cloud &
Deployments
(Aws / Azure / GCP)
Real- World
Designs
(Case Studies)
Think
Design
Build
Scale

### Slide 02 (02.webp)
300 System Design Interview Questions & Answers - Page I
SUBTOPIC: System Design Fundamentals (Questions I -15)
Insta ID:
What is system design?
System design is the process Of designing a
scalable, reliable, maintainable and efficient
software system to meet specific requirements.
• It involves making architectural decisions, choosing
, defining Components and data flow.
• Goal: Build a System that Sa±isfies functional
and non-functional requirements.
Difference between functional and non -functional
@ Difference between High-level design (HLD) and
Low-level design (LLD) ?
Aspect
Purpose
Focus
Level
Includes
Audience
Output
Hi h-Level Desi (HLD)
Overall S stem architecture
What the stem does
Macro level
Components, services, DB,
communication, architecture
Stakeholders, architects
Architecture diagrams
Low-Level Desi (LLD)
Detailed component desi n
How to im lement
Micro level
Classes, methods, schemas,
APIS, algorithms
Developers
Detailed design docs
requirements ?
Functional Requirements
Non-Functional Requirements
• Define what the system should do • Define how well the system should
work
• Feature specific
• Quality attributes
Examples: user login, search,
• Examples: scalability, performance
place order
availability, security
• Measured in terms of features
• Measured using metrics (e.g. latency,
uptime)
Difference between vertical and horizontal scaling ?
Vertical Scaling (Scale up)
Horizontal Scaling (Scale Out)
• Increase resources of a single
Add more machines/ instances
machine (CPU, RAM, storage) Highly scalable
• Limited by hardware
Handles large traffic
Easy to implement
Requires load balancing
• Single server
• Examples: add more application
• Examples: upgrade server to
higher CPU/RAM
servers behind a load balancer
O What is reliability in system design?
• Reliability is the ability of a system to perform its intended
function correctly and consistently over time.
• A reliable system has low failure rate and recovers gracefully
from failures.
• Related concepts: availability, fault tolerance, data consistency.
O What is maintainability, and Why is it important?
• Maintainability is the ease with which a system can be
modified, updated and fixed over time.
• Important because:
Reqt-üfemenfs change over time
- Easier to add new features
- Reduces long-term costs
— Improves development speed and code quality
What is scalability in system design?
Scalability is the ability Of a system to handle
increased load by efficiently adding resources.
• A scalable system can grow with user demand without
Significant performance degradation.
Types I) Vertical scaling 2) Horizontal scaling Scalable system
maintains good
performance as
load increases
Perforrrance
What is availability in a distributed system?
•
•
•
Availability is the ability of the system {o remain accessible
and operational for users when needed.
Measured as the percentage of time the system is up.
Uptime
Formula: Availability
x 1007.
Uptime + Downtime
Example: availability = &8.76 hours downtime per year.
What is fault tolerance?
Fault tolerance is the ability of a system to continue operating
properly even if some components fail.
Achieved through redundancy, replication, failover mechanisms
and graceful degradation.
Goal: Minimize service disruption during failures.
What is a Single point of failure (SPOF)?
A Single point of failure is a component whose failure can
bring down the entire system.
Examples: single database, single server,
Single load balancer.
How to avoid:
o Use redundancy
Replication
Failover mechanisms
Distributed architecture
Client
If *his Server (ails,
entire System
Single Server goes down
(SPOF)
Database
@ Difference between monolithic and distributed architecture?
C) What is a distributed system?
A distributed system is a collection of independent computers
that work together to appear as a Single system to users.
Components Communicate over a network and coordinate
to achieve a Common goal
Examples: microservices, distributed databases, cloud systems.
As
Monolithic Architecture
S i le Codebase , Si le depl
Harder to Scale
Faulk Isolatim Low (one failure aged S all
Deve
Sim ler initially
use Cases
Small to medium a lications
Distributed Architecture
Multiple Services, independent
Easier fo scale
Hi h (isolated services)
More com lex
Lar e scale a licafions
What is a system design trade-off?
How do you approach a System interview?
• A {rode-Æ is a between two or more conflicting
factors due to Cmstraints.
• Examples :
Consistency vs Availability
Performance vS Cost
— Simplicity vs Scalability
Strong Consistency vS High throughput
Goal: Choose fhe best balance based on requirements.
2
3
7
Understand requirerents (Functional • rat-functional)
Clarify assumptions and tmstraints
Design high-level architecture (draw diayram)
Deep dive into corpnents (DB. cac&, Scaling etc.)
Consider Glure Cases and edge Cases
Summarize and cmclude
toc±ors determire architecture a Soft.are System?
Scale OF applicat;m (users. data. fra#ic)
• Functional and non-functional requirements
Latency and Frfcrmance requirements
Availab'lity and reliability needs
Budget / Cosk constraints
Team Size and expertise
Technology ecosystem and integra*ions
Regulatory and securi? requirements
Expected growth and uture needs

### Slide 03 (03.webp)
300 System Design Interview Questions & Answers - Page 2
Insta ID:
SUBTOPIC: Requirements, Estimation and Capacit Plannin (Questions 16 - 30)
How do you gather functional requirements for a system? How do you identify non-functional requirements ?
Understand the problem domain and business goals.
Identify the key users and their use cases.
Conduct stakeholder interviews and discussions.
List core features and user stories.
Define inputs, outputs, data to be stored and main workflows.
Validate with real-world examples and edge cases.
Example: For a ride-hailing app: user Signup, search ride ,
book ride, track ride, make payment, view history.
What is back-of-the-envelope estimation?
A quick, rough estimation technique to get an order-of-magnitude
number using assumptions and simple calculations.
Used in interviews to show problem- solving abilify.
• Focuses on clarity of assumptions, not exact numbers.
• Example: Estimating RPS for a social media app.
How do you estimate daily active users (DAU)?
• Use product requirements, market research and benchmarks.
Consider total registered users (MAU) and active user ratio.
DAU = MAU x DAU/MAU ratio
• Example: If MAU = 10M and are daily active
DAU = 10M x 0.2 -2M
@ How do you estimate bandwidth requirements ?
Bandwidth = Data transferred per second
(Average response size x RPS)
• Consider both ingress (uploads) and egress (downloads).
• Example: If avg response size = 100 KB and RPS = 3500
Bandwidth
= 100 KB x 3500 = 350,000 kb/s
z 341 MB/s 2.7 Gbps
•
Discuss with stakeholders about expected scale, performance,
availability and security needs.
Consider business and user expectations.
Identify constraints like cost, regulatory, compliance
Use industry benchmarks and past experience.
Common NFRs: scalability, performance (latency), availability ,
reliability, security, maintainability , observability.
Example: System should handle 1M users with < 200ms
response time and availabilit
How do you estimate requests per second (RPS)?
Step 1 : Estimate total requests per day. Example.
Step 2: Convert to per second.
• 100M requests per day
Step 3: Cmsider read/write ratio and peak fa&.
100M
Total Requests per day
RPS =
86400 (seconds)
• RPS =
1157
86400
• Consider pak RPS
How do you calculate storage requirernents for a system ?
Storage = (Total data per user) x (Total users) x (Replication factor)
+ Overhead (indexes, metadata, backups)
Example (social Media) :
• Avg 5 MB data per user (photos, metadata)
100M users, replication factor 3
1500M MB 1.5 PB
Storage 5 MB x 100M x 3 =
• Add overhead & 2 PB
What is peak traffic, and how do you estimate it?
Peak traffic is the highest expected load in a given time
(e.g. during launches,
• Estimate using historical data , business knowledge and
safety factor.
Peak RPS = Average RPS x Peak factor
• Common peak factors: 2x to IOX (depending on use case).
Example: If average RPS = 1000, peak factor = 5
Peak RPS 5000
@ What is read-to-write ratio?
@ What is capacity planning ?
• It is the ratio of read operations to write operations
in a system.
Helps in choosing database, caching strategy and scaling.
Read heavy Systems: Social media feeds, content platforms.
Write heavy systems: Chat apps, real-time gaming.
• If 8000 reads and 1000 writes per minute
Read-to-Write ratio = q: I
Capacity planning is the process of
estimating and provisioning the required
resources (servers, storage, network)
to meet Current and future demand.
• Helps ensure performance, reliability
and cost efficiency.
• Involves monitoring, forecasting and
regular scaling.
Capaci Planni Process
Estimate workload
project future
Calculate resource needs
Provision & monitor
Adjust and scale
How do you estimate the number of servers required ?
Step l: Calculate total RPS and rescurce usage per request
(CPU, Memory).
• Total RPS 5000
Step 2: Find capacity of me Server.
• server can handle 500 RPS
• Step 3: Number OF servers : Required capacity per sener . Servers needed 10
• Step 4: Add buffer for redundancy and peak load.
• With buffer —s 13 servers
What is a service-level agreement (SLA)?
SLA is a formal contract between service provi&r and Customer
that defines the expected level of service.
It specifies measurable metrics like uptime, response time,
and penalites for not meeting them
Example: 99.9% uptime (max 43 miruteS downtime per month)"
@ What is a service-level objective (SLO)? What is a service-level indicator (SLI)?
• SLO is a target value for a specific service metric,
• defines desired level reliability or perfrmance
• Example: successful requests, 200ms p95 latency
• SLO is usually used internally by engineerirg teams
SLI is actual measured value Of a service metric.
It tracks real-time performance,
• Examples: request Success rate, latency ,
error rate, throughput.
• SLI is used to determine if SLO is being met.
HOW do you prioritize when a
MOSCoW PrWitizbon
Start with Core (Mvp).
Prioritize based bus.ness value and user impact.
• mast-haves vS
• Consider non-functioral ( Scale , Security , availability).
Use frameoorks like MoSCoW ( Must, Should , Could, Won't have).
Iterate ard refire based
Mus! Have
couli HAQ
initial
bat can
Not in current
Rela!ionship Eefween SLI, SLO and SLA
SLA (amtract with custon•er)
S LO (Target lewl)
SLI (Measured metric)
Factrs to Consider
and impact
User
and pain points
Techn;cat $easbilify
Dependencies and con%raints
Cost resource
Tme to market

### Slide 04 (04.webp)
300 System Design Interview Questions & Answers - Page 3
Insta ID: @techyy _ bandaa
SUBTOPIC: Networkin and Communication Protocols (Questions 31 - 45)
What happens when you enter a URL in a browser?
@ Difference between TCP and UDP?
URL is parsed (protocol, domain, path, etc).
DNS query to IP address of domain.
TCP connection is established (3-way handshake).
HTTPS, TLS handshake happens
HTTP request is sent to the server.
Server processes the request and sends response.
Browser receives response, parses HTML, requests
additional resources (CSS, JS, images).
Browser renders the page.
User enters URL
DNS Resolution
TCP Connection
TLS (iF HTTPS)
send HTTP R
Receive Re nse
Render Pa e
As t
Connection
Reliabili
Orderi
Flow cmtrol
Header size
Speed
Use cases
TCP
Connection-oriented
Reliable (ACK, retransmission)
Maintains order
Yes
20 bytes larger)
Slower
HTTP, HTTPS, FTP, email,
file transfer
UDP
Connectionless
Unreliable (no uarantee)
No orderi uarantee
No
8 bytes (smaller
Faster
Video streaming, gaming,
VoIP, DNS, real-time apps
What is the difference between HTTP and HTTPS ?
Meani
Port number
Data
Performance
Use cases
HTTP
H perText Transfer Protocol
HTTPS
HTTP over SSL/TLS
Not secure (data in
80
text) Encrypted usi SSL/TLS
What is DNS, and how does it work?
DNS (Domain Name system) converts human readable
domain names (e.g., www.google.com) fo IP addresses.
• It uses a hierarchical and distributed system of DNS servers.
Process :
(D Browser checks local cache.
@ If not found, query to recursive DNS server.
Browser
Recursive DNS
Server
Root Server
TLD Server
Can be read/modified
Faster (no encryption)
Internal/trusted networks
443
Data is encrypted
Sli htl slower
Most modern web applications
@ Difference between HTTP/I.I, HTTP/2 and HTTP/3?
Recu rsive server queries root TL D authoritative server. Authoritative
DNS Server
Geis IP address and returns to client.
C) IP is cached for future requests (based on TTL).
IP Address (coded)
@ What is a REST API?
t
Connection
Head-of-line
blockin
Com ion
Transport
Performance
Use cases
HTTP/I.I
Text - based
HTTP/2
One request at a time Multiplexed streams
Yes
No
TCP
Slower
Yes (at TCP level)
Yes (HPACK)
TCP
Faster
HTTP/3
Uses QUIC (over UDP)
Multiplexed over UDP
No (QUIC fixes it)
Yes (QPACK)
UDP (QUIC)
Faster (less la )
High performance apps
•
REST (Representational State Transfer) is an architectural
Style for building web services.
Uses standard HTTP methods and stateless communication.
Works with resources represented in JSON/XML.
Follows principles: stateless, client-server, cacheable
uniform interface, layered system
Basic web browsing Modern web apps
GET /users/123 HTTP/I.I
Host: api.example.com
Accept: application/json
"id": 123,
•name" : "John%
"email • :
Difference between REST and SOAP ?
As t
Data at
Stake
Securit
Use cases
REST
Architectural le
JSON, XML, etc.
Faster, l; htwei t
More flexible
Stateless
Uses HTTPS, JWT, etc.
Web mobile apps
SOAP
Protocol
onl XML
Slower, hea
Strict standards
Can be stateful
Built-in WS-Securit
Enterprise Systems (banking, etc
What is GraphQL, and When should it be used?
GraphQL is a query language for APIs developed by Facebook
• A (lows clients to request only the specific data need query {
user(id: l) {
• Uses a single endpoint and a schema.
Reduces over- fetching and under-fetching problems.
Should be used when:
- Multiple clients with different data needs
- Com lex data relationships.
— Want reduce multiple API calls.
• Examplg query :
Difference between polling, long polling and WebSockets?
name
posts {
title
What are WebSockets ?
WebSockets provide a full -duplex , persistent connection
between Client and server.
Allows real-time, bidirectional communication.
Once established, both sides Can send messages independently.
Use cases: chat apps, live notifications, online gaming,
real-time updates.
Persistent
Client
Server
WebSocket Connection
What is gRPC?
RPC is a high-performance, open-source RPC framework
*eveloped bg Google.
Uses HTTP/2 for transport and Protocol Buffers (protobuf)
for serialization.
Supports multiple languages, bi-directional streaming,
and efficient communication.
Use cases: microservices Communication, infernal services.
What is a CDN, and how does it work?
As t
Mechanism
Server load
Real-time
Use cases
Pollin
Client requests at
lar intervals
Hi h
Not real-time
Si
Sim
uests
Lon Polli
Client keeps request
until data
Medium
Lower
Near real-time
Moderate
Notifications
Persistent full-duplex
connection
Low
Lower
Real -time
Hi her
Chat,
, live
42 Difference between S nchrooous and nchroncus communication?
As
Blocking
Example
Use cases
s
Waits
3 locki
T' htt
HTTP request response
RPC
Simple requests
As
Does not waft
Non- i
Message queues,
(K9fka
Hi K Qiöug%pu ,
essi
45 Difference forward
What is a reserse proxy?
icc.at,c.a)
• moas latency. awlabålty
Jscr åquests a reswrce.
CEN serves from revest d'e server (f cached).
cached, vigin sen« and it.
user
CDN
Cached Cmtent
A reverse in
or mere backcnd servers
receives requests
SSL
termination.
Ci:cnis
Purpose
x and reverse ?
Lee ,
We d;eni IP
Fee"

### Slide 05 (05.webp)
300 System Design Interview Questions & Answers - Page 4
Insta ID: @techyy _ bandaa
SUBTOPIC: Load Balancing and Traffic Man ement (Questions 46 - 60)
What is load balancing ?
Load balancing is the process Of distributing incoming
network traFlC across multiple servers to ensure
efficient resource utilization, high availability and
better performance.
kelps avoid overloading a single server and ensures
reliable and scalable applications.
Goal
Distribute traffic evenl
Improve availabilit fault tolerance
Scale application orizontally
- Provide better response times
Server 1
Load Balancer
Server 2
Server 3
Difference between Layer 4 and Layer 7 load balancing ?
Aspect
OSI
Routi based on
Content • dion
Use cases
Examples
Layer 4 Load Balancer
Trans la (TCP/UDP)
IP address, Port number
TCP UDP
No (onl kef info)
Faster, lower late
General traffic, non-HTTP
apps (DB, game servers)
Aws NIB, HAProxy (14)
Layer 7 Load Balancer
A er (HTTP/HTTPS)
URL, headers, cookies, content
HTTP, HTTPS( •cation )
Yes (full uest/ se)
Sli hkl slower (more
Web applications, microservices,
API routing, content-based routing
AWS ALB, Nginx, Envoy, HAPrOXy
Why is a load balancer required in distributed systems?
• Distributes traffic among multiple servers.
• Prevents a single server from being overwhelmed.
Improves availability and fault tolerance (works with healthy servers).
Helps in horizontal scaling.
• Enables zero-downtime deployments.
Handles traffic spikes efficiently.
Provides features like health checks, SSL termination,
rate limiting, and session persistence.
What is round-robin load balancing ?
Requests are distributed to servers in a fixed cyclic order.
• Each new request goes to the next server in sequence,
• Simple and easy to implement.
• Works well when all servers have similar capacity.
Does not consider server load or health (unless combined
with health checks).
Example :
What is least-connections load balancing ?
• New request is sent to the server the least number
of active connections.
Connection count on servers
Helps in better load distribution when servers have
Server I
varying processing times.
Suitable for applications long - lived connections Server 2
(e.g., WebSocket, database connections).
Considers real-time server load.
Server 3
What is session persistence or sticky sessions ?
Ensures that a user's requests are always routed to the same
server (or a given session.
• Useful when server stores session data in memory.
• Can be implemented :
— IP hashing
— Cookies
— Session It) request
Drawback : Can lead €0 uneven load distribution
if not handled properly.
0) What is active-passive load balancing ?
• One server (active) handles all traffic.
• Another server (passive/standby) remains idle ad fakes
over when the active server Fails.
• used for availability.
Drawback: standby server is not utilizd (wasted resumes)
Load
5
2 New request
here
8
Client
(Session I))
Load Balancer
(sticky session)
Server 2
(same server
for all requests)
Balancer
Failover
Passive
(Standby)
Difference between load balancer and API gateway ?
Pri rde
La r
Main function
Works with
Features
Examples
Load Balancer
Distribute rktwork traffic
Layer 4 / La er 7
Rute requests IO heakhy sen.rers
All TCP/UDP/HTTP
Health checks, traGc disfribution,
SSL termination (sometimes)
General traqc
, AWS ALB,'NLB
API Ga
e aru API uesfs
icat;on er 7)
Rcuting, authorization,
rde miti , request/ transformat;on
Maini HTTP/HTTPS APIs
Authentication , rate limit' , caching,
translation
ement For microservices
API
e, AWS Ga
What is consistent hashing in load balancing ?
• A hashing technique used to distribute traffic (or data) Server 1
(user123)
across multiple Servers while minimizing redistribution
when servers are added or removed
• Eack server and key (e.g., userld/IP) is mapped to a
Hash
Server 2
hash ring.
4
Request is sent to the nearest server in clockwise direction.
• Com used in caching systems (e.g., distributed caches)
Server 3
and balancing.
(9 What is health checking in a load balancer?
Load balancer periodically checks the health of backend servers
using health Check endpoints (e.g., / health).
• If a server is unhealth , it is re moved fro m the pool. Load Balancer
• Helps in high availability and automatic failure recovery.
• Health Checks can be:
— HTTP/HTTPS healih check (e.g., GET / health)
Healthy
- TCP health check (checks f port is open) (Include in pool) (Etu Fd)
— Custom application-level checks
What is active-active load balancing?
Load Balancer
Multiple seners are active ard share the Ind simultarously.
• Provides K3her and better rescurte utilizatim.
• If one server Fails , others continue to handle traffic. Saw 2 3
• Common in lage-scale distributed systems
W is rate ? @What is throttli does differ
from rate limibng?
Rate limiting restricts number o;
• Throttling reduces the rate requests
requests a client can make in a given
when the system is under high load.
time window.
• slows down excess rather
• Hel pre•.enf abuse, ensures fair "Say
anrproiects backend systems.
completely blocking it.
• Rate limiting sets a fixed limii and usually
Allow 100 req•ests per minute
rejects requests beyor.d limit.
per user.
As E
Behavior
Rate Limitin
Prevent abuse
Handle stem overload
What are token-bucket and leaky-bucket algorithms ?
Token Bucket Algorithm
Tokens aued
• Tokens are added fo a backet at a fixed rate. at rate
Each request consumes a token.
. • tokens are available request allowed ,
. no tokens
• Allows bursts of
(caecity N)
Leaky Bucket Algorithm
• ReFsts are processed at a fixed rate
reeded).
• backet is full requests are dropped.
• Smxtks traffic and prevents barsts.
Output rate is constanf.
Queue
Re' excess uesis Slows down excess uests
is urder stress
How you prevent a traffic spike from
overwhelming your backend ?
Use a bad
• add more dynamically.
Use CDN (or content.
• Apply rate limiting and throttling.
use cachins (e.g., Rds. CDN) to reduce Load backera.
Use queue-based architecture (e.g., Kafka, Sas)
spikes asynchronously.
Implement circuit breakers and backpressure
Serve degraded response if Graceful
Monitor traffic and set up alerts For urus,ual spikes.

### Slide 06 (06.webp)
300 System Design Interview Questions & Answers - Page 5
SUBTOPIC: Database Fundamentals (Questions 61 - 75)
Insta It):
What is the difference between SQL and NoSQL databases ?
As ct
SQL (Relational)
Data—del Structured tables (rows , columns)
Fixed schema
Schema
Qgery languase SQL
NoSQL (Non-Relational)
Document, -value, wide column ,
Flexible schema
@ When would you choose a relational database ?
When data is structured and has clear relationships.
• When strong consistency and ACID transactions are required
When complex queries wilh joins are needed
is critical (e.g. financial systems).
• When data integrity
Varies (e.g. MongoDB query , Cassandra CQL) • When schema Changes are less Frequent.
$gglgbility
Use gases
ugmples
Strong ACID compliance
Verkical (can scale horizontal with
Sha )
Transactional Systems
Banking, ERP, e-commerce
MySQL, PostgreSQL, oracle,
SQL Server
Often eventual cmsiste (BASE)
Designed for horizontal scaling
Large scale, unstructured data
Social media, logs, IOT, apps
MongoDB, Cassandra, Redis,
DynamoDB, HBase, Ne04j
Examples: banking SysEems, inventory manasement, ERP, e-commerce.
When wuld you choose a NoSQL database?
When dealing large scale and high write/read throughput
When data is unstructured or semi-structured (JON, loss, user data).
When horizontal scalability is needed
When schema needs to be flexible and evolve frequently,
When eventual consistency is acceptable
Examples: social media,
real-time analytics, content Shores, IOT, caching
What is database normalization ?
• Normalization is the process of organizing data to reduce
redundancy and improve data integrity.
It splits large fables into smaller relafed fables and deqnes
relafionships between them.
• Helps avoid update, insert and delete anomalies
Normal forms: INF, 2NF, 3NF, BCNF.
@ What is database denormalization ?
Denormalization is the process of intentionally adding
redundancy to improve read performance.
It reduces the need for joins and complex queries.
• Used in read-heavy systems (e.g. analytics, reporting).
• Trade-off: higher Storage cost and possible dafa inconsistency
• Example: storing user name order details to avoid join.
What is an index in a database?
An index is a data structure that ds up data retrieval
operations (search, filtering, sorting
• It works like an index in a book (maps values to row locations).
• Improves read performance but increases storage and
Slows down write operations (insert/update/delete).
Types: B-free, Hash, BiEmap, Full-text, etc.
Difference between clustered and
non-clustered indexes ?
Example (Normalization to 3NF)
UserOrders (not normalized)
UserlD UserName OrderlD Product
Alice 101 Book
102 Pen
Alice
UserlD
Orders
OrderlD UserlD Product
UserName
Alice
101
102
What are primary keys and Foreign keys ?
Primary Key •
— Uniquely identifies each record in a table.
— Cannot be NULL.
- Ensures entity integrity.
• Foreign key •
— A Geld in one fable references the primary key
of another table
— Ensures referential integrity .
How does a B-tree index work?
B-lree is a balanced tree data structure used
in most relational databases
• Stores data in sorted order and keeps all
leaf nodes at the same level.
• Each node can have multiple keys and children.
• Provides 0(103 n) search, insert and delete.
• Example (order = 3) :
[20 | 40)
[50 | 60)
(25 | 30)
Users
user_id (PK)
name
email
1 Book
Pen
order-id (PK)
user-id (FK)
product
user_id
amount
references
primary keg
in Users
What is a composite index?
An index on multiple columns in a table
Improves performance for queries khat
filler (sort on those columns ether.
Order of columns in index ma rs
(leftmost prefix rule).
Exampge
CREATE INDEX
ON orders (user_id, order_date) ;
Useful when queries use user_id and
order_date together.
Aspect
Data Storage
table
Performance
Use case
NM-Clustered Index
Clustered Index
Data is Stored in index Separate struct ure
(order of rows)
Onl one
with pointers to data
Multi allowed
What is database partitioning ?
Partitioning is the process of dividing
a large fable info smaller partitions
based on a key (e.g. range, list, hash).
• Each partition is stored separately
but within the same database server.
Helps improve query performance ,
ease of management and maintenance.
Types: Range partitioning ,
List partitioning, Hash partifioning.
• Partition user table by year.
What is database replication ?
What is database shading ?
Shading is the process of splitting data
across multiple database servers (nodes).
Each shard holds a subset of the data.
Used For horizontal Scalin3 {0 handle
very large datasets and high traffic.
Requires a Sharding key (e.g. user—id).
Application
Faster For ran queries Slower (needs Icoku )
Smaller (no pointers) Lar r (stores pointers)
Usually primary key Used for additioral search
Shard I
Shard 2
(user-id 1-1000) (1001-2000)
Shard 3
(2001-3000)
Difference between partitioning and sharding?
As ct
Sco
Partitioni
Wilkin a da$.abase server
Data bcatim Partitims in same server
Use case
Exam
Lower
Large fable, Fervormance
Parfitim orders fable by date
Across multi servers
Scale horizontally
Shards in different servers
Hi r (needs )
kry large datasets, traffic
Shard users by user—id
Replication is the process of maintaining
copies of {he same data across multiple
servers.
• Helps in high availability, fault tolerance
and read scaling.
Types:
Synchronous replicatim (Strong cmsistency)
Asynchronous replication (better performance)
Pnmary (•«ites) -+ Replicas (reads)
How do you choose a database
For a new application?
Understand data requirements
(Qructured vS unstructured).
2 cmsistency, availabilky needs
5 Cmsider ecosystem, ad' team exFrtise
6 Evaluate cost and complex g.
Prototype and benchmark f needed
Re Iransacfimal , structured data.
NoSQL D?. large scak, aerible sckma.
• NewSQL: SQL with horizontal Scaling

### Slide 07 (07.webp)
300 System Design Interview Questions & Answers - Page 6
Insta ID.•
SUBTOPIC: Database Scaling and Transactions (Questions 76 - 90)
What is read replication ?
Read replication means maintaining multiple copies
of a primary database (leader) to handle read traffic.
Difference between synchronous and asynchronous replication ?
Aspect
Write commit
consi
Latenc
Availabilit
Use cases
Synchronous Replication
Asynchronous Replication
Waits for replicas fo acknowled Does not for repl
All write operations qo to the primary, and changes
are replicated to read replicas
Helps in scaling read-heavy workloads and improves
availability.
Replication
(Inert/lJFdate[Wefe) primary DB (Async/%nch)
(Leader)
Client
What is replication lag?
Replication lag is the delay between a write
on the primary database and when the change
appears on a replica.
Caused by network latency, high write load,
large transactions, or replica being slow.
Measured in time (seconds) or in number of
pending transactions.
Can lead to stale reads on replicas.
What is a database transaction ?
A transaction is a sequence of one or more database
operations executed as a single logical unit of work.
• Either all opera€ions Succeed (commit) or all fail
(rollback).
• Ensures data consistency.
• Transfer mmey from Account A to Account B.
BEGIN;
UPDATE accounts SET balance balarce - 100 WHERE id A;
UPDATE accounts SET • balance 100 WÆRE id • B;
Read Replica I
Read Replica 2
Read Replica 3
Strong consistenc
Hi her (more round trips)
Lower (if replica is slow)
Eventual consistency
Lower
Hi her
financial systems, critical data Read scaling, high performance
systems
PostgreSQL synchronous rep
MySQL async replication
What is database failover ?
Failover is the process of automatically
switching to a standby database when
the primary database fails.
• Ensures high availability and minimal
downtime.
Can be manual or automatic.
• Usually implemented using replication
with a standby/secondary.
Primary DB Failover Standby DB
(fails)
(takes over)
@ What are ACID properties?
What is connection pooling ?
Connection pooling maintains a pool of pre-
established database connections that can be
reused by multiple clients.
Reduces overhead OF creating and closing
connections.
• Helps in handling high traffic and improves
performance.
• Commonly used in web ap lications, microservices
Connection Pool
Client Request
Database
Difference between optimistic and
pessimistic lockin ?
Propert
Atomicity
Consistency
Isolation
Durability
Description
All operations in a transaction
succeed or all Fail.
Database remains in a valid
state after transaction.
Transactions do not interfere
with each other
Once committed, changes
persist even after Failures.
Approach
it works
Performance
Block •
Use cases
ågmple
Optimistic Locki
Assumes low conflict
Checks for conflict
at commit time
( version/firesfamp)
Better in low contention
No blocki
Read -heavy Stems
Version column
( •mistic Lock)
Pessimistic
Assumes ' h conflict
Locks the data
before update
Better in high
contention
Blocks other transactins
Wrike-hea stems
SELECT FOR UPDATE
(Pessimistic Lock)
COMMIT; -- or ROLLBACK on failure
What is transaction isolation ?
• Isolation defines how transaction operations
are visible to other concurrent transactions.
Controlled using isolation levels.
Higher isolation more consistency,
but lower perfor
mance.
What are dirty reads, non-repeatable reads,
and phantom reads ?
Dirtq Read. Reading uncommitted data from
anothr transaction.
• Nott -Repeatable Read Same query returns
different result in a transaction.
Phantom Read. New rows appear in result set
when the same query is run again.
What is a deadlock in a database?
A deadlock occurs when two or more transactions
are waiting for each other to release locks,
causin none of them to proceed
Isolatin Level
Read Uncommitted
Read Committed
table Read
Serializable
Descri ion
Occurs in
Examp e •
locks RN A
waits fcr Row B
Handlins deadlocks :
locks Row B
waits for Row A
Ma see uncommitted es
Dirt Read
Read uncommitted data Red Uncommitted
Sees onl committed es
Read RN charges betseen reads Red I-hcommiåd,
Read Cmmtted
Same data on ted reads
Red Uncommitted,
Full isolation (no anomalies) PnanbmRead New rows appear
Read Committed,
e Read
• Deadlock detection (build waif-for graph)
• Timeout and rollback one transaction
• Use proper locking order
What is eventual consistency ? What is strong consistency?
• In eventual consistency, updates are propagated to • In strong consistency, mce a write is commiåed ,
all replicas over ime, and ti•e system *'iu eventually all subsequent reads ( from any node) will see
the latest data.
reach a consistent state.
• Used in distributed systems ard NoSQL databases. • Ensures no stale reads
• Usually comes at the cost of higher latency
• Offers high availability ard low latency.
• Example: DynamoDB, Cassandra, many NoSQL stores. and lower availabiliEq.
• @ample: Traditional relational databases,
Spanner, etc.
How would you scale a database handling millions of requests?
• Use read replicas to handle read traffic.
• use / application-Ql pssible
Implement Sharåin3/parfitiOning for scaling. • Optimize schema ard avrid expensive joins.
89 Difference between offset and cursor-based pagination?
Performance
Cmsistency
Use case
Example
Offset ination
Uses OFFSET and LIMIT
Slower for large offsets
Can miss or duplicate data
(F data changes)
Small datasets, use cases
SELECT FROM users
LIMIT 20 OFFSET 40
Hi Level Architecture
Client
• use proper indexing and query optimization.
• Use connection pooling
Cache frequently accessed data (e.g. Redis).
• use a-synch.rm'us process"3 for nm-critical writes.
• Monitor ad auto-scale metrics (CPU, 1/0, QPS).
• use distributed databases (e.g. CockroachDB, DynamoDB)
if needed
Cursor P ination
Uses a cursr seen value)
Faster for lar datasets
More consistent
Lar dafasets, real -time data
SELECT • FROM users
WHERE id LIMIT 20
Sharded D8
(Qde •at)
(Reads

### Slide 08 (08.webp)
300 System Design Interview Questions & Answers - Page 7
Insta It): @techyy _ bandaa
SUBTOPIC: Cachin and Content Delive (Questions 91 - 105)
What is caching in system design? Why is caching used in large-scale applications? Difference between client-side
Caching is process of Storing frequenily
accessed data in a faster storage layer to
reduce latency and avoid repeated computation
or database Bueries.
If keeps a copy of data closer to the user
for quick access.
Can be applied at diÆerent levels (client,
server, CDN, database).
Example: Storing user profile in Redis instead
of querying database every time.
• Reduces response time and latency
Decreases load on backend services and databases.
• Improves throughput and scalability.
Handles high traffic and burst loads
Reduces infrastructure cost.
Enhances user experience.
Helps in fault tolerance (serve stale data).
Benefits
Low Lakerty Throughput Scalability Lmeer Cost
and server-side caching?
As
Location
Examples
IJse cases
Client-side
User's device
(broÅser/app)
Static files, API
responses
Managed
or app
Broaser Qal
Static assets, IJI data
Server-side Cachi
Server (app/cache server)
Application data,
query results, sessions
Managed by applicate'
Redis , ,
in- memory cache
Dynamic dafa, daEabase
queries, sessions
What is an in-memory cache? What is Redis, and when would you use it?
What is Memcached ?
• A cache that stores data in RAM for extremely
fast access (microsecond latency).
• used to store Frequently accessed data like
cacheable 4uery results, sessions, counters, etc.
• Volatile (data lost on restart, unless persistence
enabled).
• Examples: Redis, Memcached, Hazelcast, Caffeine.
Redis is an open-source, in-memory data store
that supports multiple data structures.
Features: strings, hashes, lists, sets, sorted sets,
•
bitmaps, streams, TTL, persistence, replication.
• Very fast (in-memory), supports high availability,
Use cases:
•
Caching, session store
— Leaderboards, real-time analytics
— Rate limiting, pub/sub, distributed locks
- user presence, queues (via streams/lists)
• Memcached is a high-performance, distributed
in-memory key-value store
Primarily supports simple key-value data.
•
Does not support complex data structures.
Designed for caching only (not persistence).
Mulli-threaded and lightweight.
Use cases :
•
— Simple caching of database queries
Session storage
— Caching static/dynamic content
Difference between Redis and Memcached?
What are cache hit ratio and cache miss ratio? What is cache-aside caching?
Redis
Data structures Strings, hashes, lists,
sets, sorted sets, etc.
Persistence Yes (RDB/AOF)
Cvnplex features TTL, replication , pub/sub ,
transactions, Lua scripting
Performance Slightly slower (more
Only key-value
NO (in-
Basic caching
Very fast (simple)
Simple caching,
session store
Cache hit ratio: percentage of requests
served from cache
Number of cache hits
Hit Ratio =
x 100
Total Sts
Cache miss ratio: percentage of requests
that are not found in cache
Number cache misses
Miss Ratio =
x 100
Total uesfs
Higher hit ratio -9 better performance,
• Also called lazy caching.
• Application first checks cache. If data rot
found, felches From database, stores in
cache, ard returns to client.
Most commonly used pattern.
l. Read (ryn cache
Data Yes Return
found?
dQa
Use cases
features)
Caching, real-lime Features,
%ueues, counters
What is read-throush caching ?
Cache handles data loading automatically.
• Application always reads from cache, cache
Infernally fetches from database on miss.
Simplifies application code.
Read
lower backend load
What is write-through caching?
Data is written to cache and database
simultaneously
Ensures cache is always consistent with DB.
Higher write latency
Client (key) (read_thrcush) Fetch from DB Database
Write
Client
data
4
Refurn data
Write to
Database
2. Read from DB
3. Store in
What is write-back caching?
Data is written to cache first
• Cache is updated immediatelq and later
asynchronous written to äatabase
Lower write fency but risk of data loss
if cache fails before writing to DB
Client
data (updafe immediately)
Async write
Database
What is cache invalidation?
04 What are cache stampedes and cache penetration?
• Process of removing or updating stale data
from cache
• Required when underlying data Changes
— Time-based expiration (TTL)
— Explicit invalidation (on write/update)
— Event-based invalidation (using æb/sub)
- Versioning (store version in key).
Cache Stam
Thunde • rd
Occ urs a e number
OF requests miss cache
at the same time (e.g. key
expires) ard all hit database
• Can overload the database.
• Use TTL random jitter
• Use distributed locks
• Use stale-while-revalidate
Pre-warming cache
Cache Penetration
Occurs when requests for
rm-exis±ent keys repeatedl%
• Can be exploited attackers
random keys.
Mitigation
• Use Bloom filters
• Cache null/emptq values
• Validate input
• Rate limiting
2
3
4
S
6
7
8
9
10
How would you design a caching strategy
for a high-traffic application?
Identify cacheable data (read-heavy, frequently
accessed, less volatile).
Choose ri3ht cache layer (in-memory, CDN, client).
Decide caching paåern (cache-aside / read-through).
TTL and evictim Folicy (LRU, LFU).
Handle cache invalidation (on updates, events).
Prevent stampede & penetration.
- TTL with jitter, distributed locks, Bloom filter
Use multi-level cachirg (Client —9 CDN -i app —i DB)
Monitor metrics (hit ratio, latency, memory usage)
Plan For high availabilitg (replica€ion, clustering)
Test with realistic tra#.c and optimize.

### Slide 09 (09.webp)
300 System Design Interview Questions & Answers - Page 8
Insta _
SUBTOPIC: Distributed S stems and the CAP Theorem (Questions 106-120)
bandaa
and
What is a distributed system?
A distributed system is a collection of
independent computers (nodes) that
work together over a network to achieve
a common goal, appearing as a single
system to users.
Nodes communicate via message passing
over a network (no shared memory).
Designed for scalability, fault tolerance
and high availability
• Qgmples: Google Search, Amazon,
Kubernetes, distributed databases.
What is the CAP theorem?
What do consistency, availabili
CAP theorem states that in a distributed
system, it is impossible to guarantee
all three properties simultaneously
during a network partition
• A system can only choose any two of:
stencg (C)
• Consi
Consistency
c
(same data)
• Availability (A)
• Partition Tolerance (p)
Choose
any Ewo
partition tolerance mean in C
Availability
(always respond)
p
Partition Tolerance
(work duri network
fai lure;
Consistency
Availabilitg
Partition
Tolerance
• All Odes se same dafa at tire.
• A red always returns latest write.
• Also called strong
• Evers request receives a response
(success or failure)
System remains responsive.
• No request is left hangi
• System continues to operate even if
there is a network partition (messages
between nodes are lost or delayed)
• system not crash or stop mrking
Why can't a distributed system guarantee @ What is the PACELC theorem? @ What is consensus in distributed systems?
all three CAP properties during a network partition?
During a network partition, some nodes cannot
communicate with others.
• To remain Available. (respond to reques€s), a sysEem
may have to return stale data -4 violates Consistency.
• To maintain Cgtsistency, a system may have to reject
Some requests violates AvailabiliEw
• Since partition tolerance is a must in real-world
distributed systems, we can only choose between
Consistency and Availabilikb when a partition occurs.
@ What is the Raft consensus algorithm?
Raft is consensus 1130rithm designed €0 be
simpler and easier to understand than Paxos.
Elects a leader and replicates a 109 of commands
across follower nodes.
Main :
Leader: handles client requests, replicates log.
• Follower: responds to leader.
Candidate: searis election if leader fails.
• Uses a term-based election mechanism.
• Ensures strong consistency and fault tolerance.
replicate
write/read Leader
Client
(term t)
FolQr 2
replicate log
PACELC extends CAP by considering both • Consensus is the process of ensuring that all nodes
scenarios: when there is a partition (p)
and when there is no partition
• states:
If there is a Partition
choose Availability (A) or Consistency
Else (E, no partition), choose Lgkency (L)
or Consiste
Helps understand trade-offs even when
the network is healthy.
• Most real systems prefer low latency
during normal operation.
@ What is the Paxos algorithm?
Paxos is a consensus algorithm used to
achieve agreement in distributed systems
• More complex Raft but Widely used
in real systems.
Consists of three main roles:
Proposer: suggests a value.
Acceptor: accepts a value.
Learner: learns the chosen value.
Uses a series Of vepare and gcce# phases
Can tolerate node failures as lore as a majori%
of nodes are available
in a distributed system agree on a single value
(e.g., *ich node is leader, or a committed value).
• Needed for tasks like leader election, state replication,
configuration Changes, etc.
Properties
Sgfgfy: all non-faulfy nodes agree on the same value.
• Liveness: the system eventually reaches a decision.
• Faull tolerance: works even if some nodes fail.
• Raft, Paxos, ZAB (used in zooKeeper).
What is leader election?
Leader election is the process of selecting one
node as the leader among multiple nodes in a
distributed system
The leader is responsible for coordinating tasks
(e.g., handli writes, managing state).
Common algorWhms: Raft, Paxos, Bully algorithm,
ZooKeeper
Requirements :
one leader at a lime.
au t tolerani (handle leader failure),
• Eventually elect a new leader
Node
(Follower)
Node 2
(Leader)
Node 3
(Follower)
@ What is split-brain in a distributed system? @ What is quorum-based replication? What is distributed locking?
Split-brain occurs when a network partition causes
multiple nodes to think they are the leader at
the same time
Leads to inconsistent data and conflicting writes,
Common in distributed databases and clusters.
Miti ation
uorum-based votin
?enci tokens or istributed locks.
Quorum-based replication ensures ikat a majority
of nodes agree on a value for read and write
operaEions
Typical setup: W + R > N
N • total number of replicas
W = number of nodes to acknowledge write
R number of nodes to read from
leaders
• ügmple: N • 3, W 2, R •2 (2 • > 3)
ZooKeeper, )
Ensures consistency even with Some node failures.
Distributed locki is a mechanism to ensure
that one n%/process can access a shared
resource at a time in a distributed system
Used to prevent race conditions (e.g., while
processing a job or updating a resource).
Common proaches :
• Redis SET NX with expiry)
• Zookeeper (ephemeral nodes)
etcd
Da€abase-based locking
@ What is clock skew, and does matter? What is idempotency in distributed systems? How do distributed systems handle partial failures?
Clock skew is the afference in time between
clocks of different machines in a distributed system
Occurs due to hardware differences, network delays,
or lack of synchronization.
Matters because :
• Affects orderinq of events, log timestamps,
TTL/expiry, anä distributed locks
Can lead to incorrect behavior in time-based
mechanisms.
Mitig#ign: use NTP (Network Time protocol)
for Clock Synchronization.
Idempotency means khat %forming same
operation multiple limes the sarne eöfect
as performing it once.
Important because in distributed systems,
requests can be retried due failures.
Ogmpte: PUT (resource/ I with Same data
should not create duplicate records.
• Used in APIs, messate processing, ard payment syskems
Kandle retries sately
Technique: use unique request IDs, conditioral writes,
upsert operations, etc.
Distributed systems are designed handle partial
failures gracefully Without complete downtime.
Techniques :
Replication (mulkiple nodes)
Refry mechanisms exponential backoff
• Ttn•eoats ard circuit breakers ( cascading failures)
• Use o/ consensus algorithms Paxos)
• Graceful degradaiim (serve limited' functionality)
Monitoring and aler€ing
Design for fault tolerance and resilienc
(e.g., stateless services, idempotent AÆs).

### Slide 10 (10.webp)
300 System Design Interview Questions & Answers - Page 9
SUBTOPIC: Microservices Architecture (Questions 121-135)
and
Insta It): @Eechyy _ bandaa
microservices architecture ?
@ What is microservices architecture ?
• Microservices architecture is an architectural
Style where a large application is broken into
small, independent services, each responsible
For a specific business capability.
• Each service can be developed, deployed ad scaled
independently
• Services communicate over a network (usually
HTTP/gRPC) and are loosely coupled
Amazon, Netflix, Uber, Flipkart
: Microservices Architecture :
Client
API Gafeway
122 Difference between monolithic
Aspect
Structure
De ment
Scalabilit
Tec
User
Service
DB
Order Payment
Service
DB
Service
Faull isolatipo Ore can dc•.napp
Development (large codebase)
Communication ln-
calls
Use case
Monolithic
Microservices
Multi i
Si le codebase
nt services
Each service
as a
Harder (scale entire )
Scale irdividual services
Usuall le Stack
Different stacks allowed
Isolated Failures per service
Faster (small leams, independent)
N&rk (HTTP/3RPC)
Large, complex, high-scale apps
• . E-commerce Service Boundaries
Small Io medium apps
@ What are the advantages and disadvantages
of microservices
Advanta es
Disadvan s
Independent development & deployment • Increased complexity
Better scalability
• Technology flexibility
Fault isolation
• Faster lime to market
Supports larse teams
• Easier to maintain (small codebase)
• Netaork latency
• Complex deployrnent & monitoring
• Distributed transactions are hard
More infrastructure cost
Requires DevOps and automafion
h33ing and tracing is difficult
How do you identify service boundaries ?
Use business capabilities and domain boundanes
Apply Domain Driven Design (DDD) principles.
Each service Should own a specific business function.
Look for bounded contexts, not technical layers
• Consider data ownership and coupling
Avoid creating too many small services.
• Eygmplg: In an e-commerce system -i user service,
product service, order service, payment service.
What is bounded context in DDD ?
User
Service
Order
Service
G) What is domain-driven design (DDD) ?
• DDD is an approach to software design that focuses
on Ihe business domain and domain logic.
Helps in managing complex domains by using
ubiquitous language, bounded contexts and
domain models
It aligns technical design with business requirements.
Used Io identify clear service boundaries in microservices.
A kwanded context is a clearly defined boundary Order Service
within which a specific domain mdel is applicable. (3w-ded Cmtext)
ach bounded context has its own daEa, rules
ard language (ubiquitous language) ,
Different bounded contexts may use different (id, status)
models for same concept
Example: In an e-commerce
system, "Order" in
Order Service may be different from "Order" in
Inventory Service.
Same concept,
Product
Service
Payment
Service
(Bounåccnfext) :
Order
different model
in different contexts.
What is service discovery ?
• Service discovery is the process of automatically
finding network location (IP/port) Of a service
instance in a dynamic environment.
• Services register themselves with a service registry
and lookup other services at runtime.
Service Registry
Lookup
Service B
What is an API gateway
in microservices .
• An API gateway is a sgle entry point all Client
requesls Io multiple microservices.
• It routes requests to appropriate service.
Handles cross-tufting concerns like auihenticat;on,
raie limiting, logging, monitoring, request/response
transformation, etc.
Client
API Gateway
Client -side discovery , Server -side discovery. Service A
Qgmp!gs: Eureka (Netflix), Consul, etcd, Kubernates
Service Discovery (DNS).
How do microservices communicate with one another?
HTTP,'gRPC
Synchronous communication: HTTP/REST, 3RPC
Hides internal service structure from clients
User Product Order
• : Nginx , Kong, AWS API Gateway , Apigee. Service Service Service
What ithe database-per-service pattern ?
• Each microservice owns its own database
: User Service
— Used for requests
Service B
Service A
— Simple, easy to implement.
• communication: Messase queues (Kafka,
SQS)
— Used for event-driven systems.
s services, more resilient.
Message Queue
Asyrxhrom•s)
131 Difference between orchestration and choreography ?
Services do not share same database
• Provides data isola\ion and loose coupling
Allows services 10 best reds:
Requires using APIs/events daka instead
of direct DB access.
132 What is a circuit breaker pattern ?
User DB
Closed
(mrmal)
Orchestration
Control
Central coordinator
Communication Coordinator sends commands
Hi ær (
on
Easier to
Failure kandli Centralized
, AWS Step
What is the bu&ad pattern ?
Decerkralized, event-driven
Services react to events
Louer (self-contained)
Harder track
Disfribuied
Kama, RabbiiMQ (evenl-driven)
Prevents a service From repeatedly
calling a Failing service.
failure rake exceeds a threshold,
the circuit "opens" and further
requests are blocked for a cooldown
riod.
fier a half-open
state to test
• Example. Netfliäsærix, Resilience4j
do undle distributed transactions
use
M&esirakim).
Kith compensating actions
• Ensure eventual cmsistency
pattern,
In 'cozel
€he order using a compensat7rg transaction.
failures
exceed
Open
(block requesls)
Order ±rvice
Order DB
Half-Open
(test request)
reScarceS connectims, pools) different services
so a Failure in service does aged others
• Like balki•eads in a ship, it Fevents cascading Failures
Can ke implemented using separate iHead pools, cmredion pols.
Requesis
or limits
Service A
Egnp(e. Separate Oread ervice ard (t}vead pool) @hread )
10-en sbulÅ microservices?
is small
When 'seam small
• do need independent scaling.
• atimal complexity and cost
benefits
strong across services
is critical.
• For earukase startups MVPs
a monoli architecture is Often

### Slide 11 (11.webp)
300 System Design Interview Questions & Answers - Page IO
Insta ID:
SUBTOPIC: Messa in Queues and Event- Driven Architecture (Questions 136 - 150)
136. What is a message queue
• A message queue is a communication mechanism
that allows services to send and receive messages
asynchronously.
• Stores messages in a queue until they are processed
by a consumer.
• Decouples producer and consumer, increasing
scalability and reliability.
• Common examples: Kafka, RabbitMQ, SQS, Azure Service Bus.
141. What is a consumer group in Kafka ?
• A consumer group is a set of consumers that work tooether
to consume messages from a topic.
• Each partition is consumed by only one consumer in the group
(at a time).
• Allows horizontal scalinq and parallel processing.
• If a consumer fails, ano(her consumer in the group takes over,
Topic (P partitions) ; co;sumer Group
• Each partition -+ I consumer
Producer
messase
(Service A)
Message Queue
Consume
Consumer
(Service B)
Consumer 1
Consumer 2
Consumer 3
Consumer 4
142. Kafka vs RabbitMQ ?
137. Messaae Queue vs Pub/Sub System ?
Feature
Delivery model
Messa retention
Consumers
use case
Examples
Messa e Queue
Point-to-point
(l consumer)
until consumed
Single consumer
(typically)
Task processing,
work queues
RabbitMQ, SQS
Pub/Sub
Broadcast to multiple
subscribers
Depends on s stem
Multiple subscribers
Event streaming,
notifications
Kafka, Google Pub/Sub
Feature
Type
Architecture
Throu h ut
Orderin
use case
Examples
Kafka
Distributed event streaming
latform
based , riifioned
Ver hi h
Per rtition
Event Streaming, real-time
data i elines
LinkedIn, uber
in the group
• Multiple groups can read
the same topic independently
• Different groups = different
offsets
RabbitMQ
Traditional message queue
(broker)
Queue based (AMQP)
Moderate
Per ueue
Task queues, work distribution
Traditional apps, microservices
138. What is event-driven architecture ?
A design pattern where services communicate through
events rather than direct synchronous calls.
• Services produce events when something happens, and
other services react to those events.
• Decouples services, enables scalability and real-time processing.
• Common in microservices.
Event
(e.g. OrderCreated)
Service A
Event Bus
(Event Producer)
(Kafka, pub/Sub)
139. What is Apache Kafka ?
Service B
(Email)
Service C
(Inventory)
Service D
(Analytics)
143. At-most-once message delivery
• Message is delivered at most once.
• May result in message loss if a failure happens.
• No retries.
• use Case: non-critical dafa (e.g. analytics, logging).
144. At-least-once message delivery ?
• messa e is guaranteed to be delivered at least once.
• Possibe duplicate delivery.
• Consumers should be idempotent (handle duplicates).
• use case: most real-world applications.
145. Exactly-once processin3 and its limitations ?
• Ensures a message is processed exactly once (no loss, no duplicate).
• Achieved using idempotent producers, transactions, or deduplication.
• Limitations: higher latency, increased complexity, not always possible
across all systems (e.g. external databases, side effects).
146. Dead- letter queue (DLQ) ?
• A distributed event streaming platform for high-throughput,
low-latency, fault-tolerant real-time data.
Originally developed at LinkedIn.
• used for real-time data pipelines, log aggregation,
stream processing, event-driven systems.
• Key features: high throughput, horizontal scalability,
partitioning, reprication, fault tolerance.
140. Topics, partitions and offsets in Kafka ?
• Topic: logical channel/ca±egory for messages (e.g. "orders").
• Partition: a topic is divided into multiple partitions for scalability
and parallelism. Each partition is an ordered, immutable log.
• Offset: a unique, sequential ID for each message within a partition.
147.
148.
149.
150.
•
Topic
(orders)
Offset
(increasing)
A separate queue where failed or unprocessable messages are sent.
Helps in debugging and reprocessing.
Messages can 30 to DLQ due to: invalid data, processing errors,
max retries exceeded.
Message ordering
Ensures messaoes are processed in a specific sequence.
In Kafka, order.ng is guaranteed within a partition (not across partitions).
For global ordering, use single partition (but reduces scalability).
Backpressure in message processing
Occurs when the consumer cannot process messages as fast as
they are produced.
Leads to increasinq queue size and higher latency.
Handled using: f6w control, rate limiting, scaling consumers,
pausing consumption, or using buffering mechanisms.
Transactional outbox pattern ?
used to ensure reliable event publishing with database transactions.
Events are first stored in an "outbox" table in {he same DB transaction.
A separate process reads the outbox and publishes events to the
message queue.
Ensures consistency between DB state and published events.
Design a reliable event-driven notification system ?
Components: event producer, message queue (Kafka/RabbitMQ),
notification service, worker/consumers, DLQ, monitoring.
Flow :
Send Notifications
Notification
Publish Event messa9e Queue
Service (Cmsurers) (Email/SMS/Push)
(OrderPlaced)
• Keq considerations: scalability, fault tolerance, retries, idempotency,
DI-Q, at-least-once/exactly-once, monitoring & alerting.

### Slide 12 (12.webp)
300 System Desiqn Interview Questions & Answers - Paqe 11
SUBTOPIC: API Desi n and Securit (Questions 151 - 165)
Insta ID: @techyy-bandaa
151. What makes a good API design .
•
•
Simple and intuitive -+ easy to understand and use.
Follows consistent naming conventions and standards.
Uses proper HTTP methods and status codes.
Well defined request/ response structure (e.g. JON).
Proper error handlin with meaningful error messages.
Versioning strategy o avoid breakinq changes.
Security (authentication, authorization, rate limiting).
Well documented (e.g. OpenAPI/Swagger).
Scalable, reliable and backward compatible.
Example of good endpoint design:
Resource (users)
GET /api /vl /users/{userld}
157. What is authentication
• Authentication is the process Of verifying the identity
Of a user or client.
• Common methods: API Key, Basic Auth, OAuth 2.0, JWT,
SSO, etc.
• Example: user provides credentials (e.g. token) to prove who
the are.
Return
Login
Client
(e. . JWT) Auth Server access token
Client
(credentials)
(authenticated)
(validate)
158. What is authorization
• Authorization determines what an authenticated user is allowed
to do (permissions).
• It happens after authentication.
• Based on roles, permissions or attributes.
• Example: a user may be allowed to read data but not delete it.
HTTP method Versioning
152. What APEversioning_ ?
path parameter
Request resource
Authorization
Authenticated (e.g. DELETE /users/l)
(Check permissions)
User
Allow /
Deny
• API versioning is the practice of maintaining multiple
versions of an API so that changes do not break existing clients.
Common approaches:
159. Difference between OAuth 2.0 and OpenID Connect ?
As t
OAuth 2.0
Purpose Authorization framework
O n1D Connect (OIDC)
Authentication la er on
Of OAuth 2.}
Approach
URL versioning
Header versioning
Query parameter
Cmtent
153. What is
Example
/api/vl/users
Version: VI
/api?version I
Simple, widely used
Clean URLs
Easy to implement
Cons
Changes in URL
Less common
Not RESTful
More complex
Provides Access token for resource access Provides user identi (ID token)
Main use case Access to APIS (e.g. Google Drive) Single Sign-On (SSO) and
Accept: application/ Flexible
vnd.
idempotency in API design
Tokens
Access token
Based on
OAuth 2.0
Example
Allow app to read files
user authentication
Access token + ID token
Built on OAuth 2.0
Login with Google
• An API operation is idempotent if multiple identical requests
have the same effect as a single request.
• Examples: GET, PUT, DELETE are idempotent.
• Use case: handling retries safely (e.g. due to network failures).
• Non-idempotent: POST (creates new resource each time).
154. Difference between PUT and PATCH ?
160. What is a JSON web Token (JWT) ?
• JWT is a compact, self-contained token used to securely
transmit information between parties.
• Consists of three parts: header, payload, signature.
header
pa load
Si nature
eyJhbGciOiJlUz11NiJ9 . eylzdWliOi1xMjMiLCJyb2x11j0iYWRtaW4ifQ.
Aspect
Meanin
Request body
Idem tent
Use case
• Header: al orithm and token type.
payload: c aims (e.g. user id, role, expiry).
•
Signature: verifies token integrity.
Access tokens and refresh tokens ?
Access token: short-lived token used to access protected resources.
• Refresh token: lory-lived token used to obtain a new access token
Replace entire resource
Complete resource
Yes
Full update
PUT /users/l
PATCH
Partiall
te resource
On fields to update
Not necessaril
Partial update
PATCH / users/ I
161.
•
162.
•
163.
•
•
164.
165.
when it expires.
Flow:
Client
l. Login
(credentials)
2. Access token
(short-lived)
Auth Server
3. Refresh token
(l -lived)
Example
{ "name": T, •age": 20 } { "age": 21 }
155. Pagination, filtering and sortinq in APIS ?
• Used to efficiently fetch large datasets.
Pagination: splits data into paqes.
• Filtering: return onl data mming conditions.
• Sortinq: order result by a field (asc/desc).
• Example API.
GET /api/vl /products? cateqorq:
pagination
size
filtering
(page number) Ptmit)
(category) (sort order)
156. What is API rate limiting ?
• Rate limiting restricts the number Of API requests a client
can make in a qiven time window.
Helps prevent Ouse, ensures fair usage and maintains stability.
• Common alqorithms: Fixed Window, Sliding Window, Token Bucket.
• Example: 100 requests per minute per user.
What is role-based access control (RBAC) ?
Access control model based on user roles.
• Permissions are assigned to roles, and users are assigned to roles.
Example: Admin (read, write, delete), User (read only).
What is attribute-based access control (ABAC) ?
Access control based on attributes (user, resource, environment).
Uses flexible policies and conditions.
Example: access if user.department = 'sales" and resource.* = "report"
How do you protect an API against abuse and attacks ?
Use authentication and authorization.
Rate limiting and throttling.
Input validation and sanitization (prevent injection attacks).
Use HTTPS (TLS) and encrypt sensitive data.
use WAF, API Gateway, monitoring and anomalg detection.
Prevent common attacks: DDoS, SQL injection, XSS, CSRF, etc.
Design secure authentication for a multi-device application ?
Use OAuth 2.0 + OpenID Connect for user autb•entication.
Each device its own refresh token (token binding).
Short-lived access token and long- lived refresh tokens.
Support token revocation (i090ut from a device).
Use secure storage (e.g. keychain on mobile, secure enclave).
1m lement multi- factor authentication (MFA) for Sensitive actions •

### Slide 13 (13.webp)
300 System Design Interview Questions & Answers - Page 12
Insta ID:
SUBTOPIC: Reliabilit , Fault Tolerance and Resilience (Questions 166 - 180)
166. What is fault tolerance ?
• Fault tolerance is the ability of a system to continue
operatinq correctly even when some components fail.
• Achieved through redundancy, replication, failover and
proper error handlinß.
Does not mean no failures, but ability to handle and
recover from them.
• Example: if one server fails, traffic is automatically
routed to another server.
167. Difference between reliability and availability ?
172.
Why can uncontrolled retries make an outage worse .
If many clients retry ag3ressively, it can overload an already
failing service (retry storm).
Consumes more resources and increases latency.
Can cascade the failure to Other dependent services.
Solution: use exponential backoff, jitter, rate limiting
and circuit breakers.
Client I
Client 2
Client 3
_ auressive retries
Failing
Service
More load
complete
Aspect
Reliabili
Probability System
Meaning works correctly without
failures.
Correctness and
consistency over time.
MTBF (Mean Time
Measured by Between Failures)
System handles failures
Availabili
Probability that system
is access.%le and usable
at a iven time.
Uptime and accessibility.
Uptime percentage
(e.g. 99.9%)
System is reachable by
Example and produces correct results. users when needed.
168. What is redundancy in system design ?
• Redundancy means having multiple copies of components
so that if one fails, others can take over.
• Types: hardware redundancy, server redundancy, data replication,
network redundancq, multi-ÅZ/region.
• Improves availabiliEy and fault tolerance.
• Used in load balancers, databases (replication),
What is a timeout, and how should it be configured ?
173.
A timeout is the maximum time to wait for a response
from a service.
If the response is not received within this time, the request
is failed and can be retried or handled.
Should be configured based on: expected latency, SLA,
and user experience requirements.
Different timeouts: connection timeout, read timeout, write timeout.
• Should be slightly higher than p99 latency of the service.
What is bulkheading in a distributed system ?
174.
Bulkheadinq isolates resources so that failure in one component
does not a}fect others.
Inspired by ship design (compartments).
•
Implemented using separate thread pools, connection pools,
queues or even separate services/instances.
Example: separate thread pool for payment service so it
doesnt affect user service.
DNS, storage etc.
Server I
(active)
Incoming
Requests
Thread pool A
(user service)
Thread pool B
(pa ment service)
Thread pool C
(Recommendation)
Isolated failure
does not affect
other services
Load Balancer
Server 2
(active)
Server 3
(standby)
169. What is graceful degradation ?
• Graceful degradation means system continues to work with
reduced functionality when some components fail.
• Instead of complete failure, non-critical features are disabled.
• Example: if recommendation service is down, Show basic
content without recommendations.
170. What is a circuit breaker pattern ?
• A circuit breaker prevents a system from repeatedly calling
a failing service.
If failures exceed a threshold, the circuit opens and requests
are blocked for some time.
• After a cooldown period, it goes to half-open state to test
175.
•
176.
177.
What is failover E and how does it work ?
Failover is the rocess of automatically switching to a backup
resource when the primar resource fads.
Can be active-passive (s?andby) or active-active.
Example: database failover to a replica, or traffic Shifting to
another region.
What is disaster recovery ?
• Disaster recovery (DR) is the ability to recover the entire system
after a major failure or disaster (e.g. region outage, data loss).
Involves backups, replication, multi—region deployment and
a well-defined recovery plan.
Focuses on business continuity.
What are RTO and RPO ?
Term
Descri •on
if service has recovered.
Failures > threshold
Maximum acceptable time restore
RTO (Recovery Time Objective)
the system after a failure.
RPO (Recovery Point Objective) Maximum acceptable amount Of data
Closed
(normal)
Open
(block requests)
Success
After timeout
Half-Open
(test requests)
Failure again
171. What are retries and exponential backoff ?
•
•
178.
179.
•
•
180.
Retry: send the request again when it fails (usually for
transtent failures).
Exponential backoff: increase waiting time between retries
exponentially to reduce load on the failing service.
Formula: wait—time = base * (often with jitter).
(with random jitter).
Example: Is, 2s, 4s, 8s
loss (time since last successful backup).
What is chaos engineering ?
Chaos engineering is the practice Of intentionally injecting
failures into the system to find weaknesses.
Helps improve reliability and resilience.
Tools: Chaos Monkey, Gremlin, AWS Fault Injection Simulator
How to desi n a s stem to survive failure of an entire AZ ?
Deploy services across multiple Availabilit Zones AZS
Use siateless services and replicated data sires (multi-AZ or multi-region).
Use global load balancer to route traffic to healthy AZS.
Ensure automatic failover, health checks and no single AZ dependencq.
How to eliminate sin le ints of failure in a critical service
Identify all critical components servers, databases, load balancers, network).
Add reaundancy for each component multi-AZ/region, replication).
Use auto-scaling, health checks and ailover mechanisms.
Ensure no single database, no single network path, no single DNS, etc.
Regularly test with failover drills and chaos engineering.

### Slide 14 (14.webp)
300 System Design Interview Questions & Answers - Page 13
Insta ID:
stems and File Processin (Questions 181
- 195)
SUBTOPIC: stora e
181. What is the difference between block. file. and object
stora e ?
As ct Block Stor e
Data unit Blocks (fixed size)
Access method Block level
(e.g. via volume)
Use case Databases, VMS
high performance
Examples Amazon EBS,
Azure Disk
File Stora
0b •ect Stor e
Files (hierarchical) Objects (data + metadata)
HTTP/REST API
File stem
Shared files Large unstructured
(team collaboration) data (images, Videos,
backups)
Amazon S3,
NFS, 91B,
Amazon EFS Google Cloud Storage,
Azure Blob Storage
188. How would gou design a file upload service for large files ?
• Use multipart upload to upload large files in chunks.
• Generate a unique file ID and pres•qned URLs for each part.
• Upload parts in parallel from clien€.
• Track progress in DB (uploaded parts).
• After all parts uploaded -+ complete the upload (combine parts).
• Use Object storage (e.q. S3) for storing the file.
• Handle failures With reffies and checksum validation.
Client Get uploadld)
Upload Service
(lar9e file)
2. Generate
presigned URLs
Object Storage
3. Upload parts (parallel) .
4. Compleke upload
What is multipart upload ?
182. What is object storage, and when should it be used ?
• Object storage stores data as objects along with metadata
in a flat names ce (no hierarchy).
• Accessed via HT%/REST APIs.
• Highly scalable, durable and cost-effective.
• Used for unstructured data like images, videos, backups,
logs, ML datasets, static files, etc.
183. What is Amazon S3 ?
• Amazon Simple Storage Service (S3) is a managed object
stora e serv•ce by Aids
• Provi es high durability (11 q scalability and availability.
• Features: buckets, obJecEs, versioning, lifecycle policies,
access control (IAM), encryption, presigned WRLs, multipart
upload, etc.
• Common use cases: static website hosting, backups, media
storage, data lake.
184. What is a distributed file system ?
• A distributed file system stores files across multiple machines
and provides a single unified namespace to users.
• Handles replication, fault tolerance, consistency and scalability.
• Examples: HDFS, Google File System (GFS), Amazon EFS,
189.
•
•
190.
•
•
Ceph, GlusterFS.
Client
• Multipart upload splits a large file into smaller parts and
uploads them independently.
Each part is uploaded with a part number.
• After all parts are uploaded, they are combined to form
the final file.
Helps in faster, reliable and resumable uploads
How would you design a secure file download service ?
Use authentication and authorization (e.g. via user token).
Generate a time-limited presigned URL for the file.
Check user permissions before generating the URL.
Use HTTPS and short expirg time.
For sensitive files, stream Ehrough backend instead of
direct URL (if needed).
Generate
Client
Auth Service
Client
(request file) (check permission) (download from S3)
How do gou store and serve images efficiently ?
• Store ima es in object storage (e. . S3).
Use CDN e.g. CloudFront) for low-qatencg delivery.
Store multiple resized versions (thumbnaffs, medium, large).
Use proper image formats (WebP, JPEG).
Use caching and cache headers.
Node I
Distributed
Node 2
File System
Node 3
191.
•
192.
193.
194.
195.
•
•
Example flow:
CDN
Client
(cache)
Original imaie
Image Server
+ resized versions
(S3)
(thumbtua, medium, large):
185. What is data replication in storage systems ?
• Replication means storing multiple copies of data on different
nodes or regions.
• Helps in high availabilitq, fault tolerance and low latency.
Types: synchronous repTcation, asynchronous replication.
• Used in Object storage, file systems and databases.
186. What is erasure coding ?
• Erasure codin splits data into multiple data and parity
fragments an? stores them across different nodes.
• Provides same durability as replication with lower storage cost.
• Example: split into 4 data blocks + 2 parity blocks (can recover
if 2 nodes fail).
DI
D2
Data blocks
Parity blocks
187. What is a presigned URL ?
A presiqned URL is a time-limited URL that allows temporary
access a file in object storage (e.g. S3) without sharing
credentials.
• Used for secure file upload/download.
• You can specify expiry time and allowed operations (GET/ PUT).
How do you design a video storage and streaming platform ?
Store videos in object storage.
Use multipart upload for large videos.
Transcode videos into multiple resolutions (240p, 480p, 720p, 1080p).
Store metadata (title, codec, duration) in DB.
Use CDN and HLS/DASH for adaptive streamin
Use a video player that switches quality base} on bandwidth.
What is metadata storage in a file-processing system ?
• Metadata contains information about the file (name, size, type,
owner, creation time, permissions, tags, location, etc.).
• Stored in a database (e.g. SQL/NoSQL) Instead of object storage.
Helps in search, indexing, access control and file management.
How do you handle duplicate file uploads ?
• Compute a hash (e.q. MD5/SHA-256) of the file.
• Check if the hash already exists in metadata DB.
• If exists -+ return existing file instead of uploading again.
Can also use content-defined chunking for large files.
How would gou design a storage system for billions of files ?
Use distributed object storage with horizontal scaling.
Use consistent hashing or partitioning for metadata stora e.
Cassandra) •
Store metadata in a scalable DB (e.g. DynamoDB,
Use CDN and caching for frequently accessed files.
Use erasure coding or re licaåon for durability.
Support lifecycle policies move old files to cheaper storage).
Ensure high availability, monitoring and automatic healing.

### Slide 15 (15.webp)
300 System Design Interview Questions & Answers - Page 14
Insta ID.'
SUBTOPIC: Search Indexin and Data Processin (Questions 196 — 210)
196. How does a search engine work at a high level ?
• Crawling: fetches web pages usinq bots.
• Indexing: parses content and builäs an index.
• Query processing: user query is analyzed (tokenization, spelling
correction, ranking).
• Ranking: relevant results are ranked using algorithms (e.g. TF-IDF,
PageRank, ML models).
• Serving: top results are returned with low latency.
What is a recommendation engine
203.
• A recommendation engine suggests relevant items (products,
videos, content) to a user based on their behavior, preferences
and other signals.
Used in e-commerce, YouTube, Netflix, etc.
Types: collaborative filtering, content-based filtering, hybrid.
User
(behavior, history)
Items
(metadata, features)
Recommendation
Engine
Top N
recommended
items
(fet%es)
Indexer
(parse & index)
Search Engine
(query + ranking)
Results
(top K)
What is collaborative filtering ?
197. What is an inverted index ?
• An inverted index is a data structure that maps terms (words)
to a list of documents containing that term.
• Used for fast full-text search.
• Each term points to a postings list of document IDs (and positions).
Collaborative filtering recommends items based on behavior of
similar users.
• If users A and B have similar preferences, items liked by B
may be recommended to A.
User-Item Matrix (ratinys)
Types: user-based and item-based.
• Exam le:
Term
system
desi n
scalabili
search
Item2 Item3 Item4
Postings List (doclD)
Each entry can also store
additional info:
— term frequency
— position in document
- metadata (e.g. title, score)
204.
205.
•
Example: users who watched X
also watched Y.
What is content-based filtering ?
User A 5
3
User B q
User C I
4
5
4
Recommends items similar to what the user has liked before.
Uses item features/metadata (e.s. genre, category, kegwords).
: if a user watches scj-ti movies, recommend dher
Exam
sci- I movies.
198. What is Elasticsearch ?
• Elasticsearch is a distributed, open source search and analytics
engine built on Apache Lucene.
• Provides full-text search, indexing, real-time search, aggregation
and analytics.
• Features: distributed, REST API, horizontal scalability, rich query
DSL, schema-less (JSON documents).
109 search, product search, application search, analytics.
• Use cases:
199. Difference between database search and full-text search ?
As t
Data t
Matchi
Index
Query
Use case
Example
Database Search
Structured data
Exact match
B-tree, hash index
SQL (WHERE, LIKE)
Full-text Search
Unstructured text
Relevance based (partial, fuzzy)
Inverted index
Full-text query (BM25, TF-IDF)
206. What is a data pipeline ?
A data pipeline is a set of processes to collect, process, transform
and move data from source to destination.
Involves data ingestion, transformation, storaqe and serving.
• Used for analytics, ML, reporting, real-time dashboards, eEc.
Serving
Storage
Data Sources
Ingestion Processing
( (Kafka, Kitwis) (batch/stream)
Aft, events)'
207. Difference between batch and stream processing
User records, transactions Documents, articles, product search
MySQL, PostgreSQL
Elasticsearch, Solr
Batch Processi
Data pe Lar e, static data
Processi time Scheduled (e.. hou , dail )
200. What is autocomplete, and how would you implement it ?
• Autocomplete suggests possible completions as user types.
Implementation approaches:
1) Trie (in-memory) for prefix search.
2) Search engine (e.g. Elasticsearch) with prefix queries.
3) Use popularity/ frequency to rank suggestions.
Use case
Tools
Latency
, anal 'cs, ML traini
Hadoop, (batch)
Higher (minutes to hours)
Stream Processin
Real-time, continuous data
Real-time (low late )
Real-time anal ics, monitori
, Kafka Streams
Flink,
S
Lower (milliseconds to seconds)
User types " sss"
Autocomplete
Service
Suggestions:
- system design
- system
- systematic
- system call
208.
•
209.
210.
201. What is prefix search ?
Prefix search find; all terms that start with a given prefix.
• Commonlu implemented using a Trie or inverted index
with preTix matching.
• Used In autocomplete and search suggestions.
• Example: prefix app" [apple, application, appointment]
202. What is fuzzy search ?
• Fuzzy search finds results even if the query has typos or
is approximately similar.
• Uses algorithms like Levenshtein Edit Distance, n-grams,
phonetic matching.
• Example: query "systm" "system", "systems".
What is Apgche Spark ?
Apache Spark is a distributed data processing engine for large-scale
data anal tics.
Supports {tch processing, stream processing, ML and graph processing.
Feakures: in-memorq computation, high speed, APIs for multiple
languages (Scala, fython, Java).
Used (or ETL, data analytics, ML pipelines.
What is Apache Flink ?
Apache Flink is a distributed stream processing engine designed
for stateful, real-time data processing.
exactly-once processing, event-time processing, low latency.
Sup
Fea ures: state management, windowing, fault tolerance.
Used for real-time analytics, event-driven applications.
How would ou desi n a real-time anal tics i line ?
Ingest data from multi e sources (a
Use a message queue e.g. Kafka)
Process data using stream processing (Flin
Store processed in a fast anal tical store (e. . Cassandra, tlickHmase).
Serve data to dashboards (e.g. Gra%na, (or) cusgm UI) with low latency.
Analytics DB Dashboard
Kafka
Flink
Clients
(events/logs) (event queue) (Stream processing) (ClickHouse) (real-time)

### Slide 16 (16.webp)
Insta ID:
300 System Design Interview Questions & Answers - Page 15
SUBTOPIC: Concurrenc and Performance O timization (Questions 211 - 225
211. What is concurrency in system design ?
218. Difference between synchronous and asynchronous processing
• Concurrency means multiple tasks make progress within overlapping
As ct
nchronous
As nchronous
time periods (not necessarily at the same time).
• Helps im rove requests and background tasks
efficiently.
• Examples: multi-threading, async IO, event-driven systems.
Execution
Response time
Use case
Example
Request wails for response Request does not wait
Lower (non-blocki )
Higher (blockin )
Simple operations, immediate Lon running tasks, improve
Task A
Task B
A3
results
REST API request
sca?ability
Message queue, async job,
event-driven stems
83
Time
212. Difference between concurrency and pgrallelism ?
As ct
Meaning
Execution
Goal
Example
Concurrenc
Multiple tasks makeejrog
ress
May run on Single Core
(time-slicin
Better responsiveness and
resource utilization
Asqnc programming,
multi-threading
Parallelism
Multiple tasks run at the
same time
Runs on multiple cores/CPUs
Hi9her throughput and
faster exec'ftion
Multi-threading on mufti-core,
distributed Systems
21 q. What is an asynchronous job queue ?
A job queue is a system that stores tasks (jobs) to be processed
asynchronousq by worker(S).
• AlGws decoupling of request and task processing.
• Used for time-consuming tasks like sending emalls, generatit13 reports,
video processin etc.
• Examples: Kaft RabbitMQ, AWS SQS, Celery, Sidekiq.
Client
(request)
Job Queue
(e.g. SQS/Kafka) Worker(s)
(process jobs)
• Send email
• Generate report
• Process video
213. What is a race condition ?
• A race condition occurs when multiple threads/processes access
and modify shared data concurrently, leading to inconsistent results.
• Happens due to improper synchronization.
• Example: two threads updaGng the same counter at the same time.
220.
221.
222.
223.
•
224.
What is connection pooli!19, and how does it improve performance ?
Connection pooling maintains a pool of open connections to a database
or external service so that connections can be reused instead of
creating a new one ever time.
Reduces connection crea ion overhead (handshake, authentication).
Improves performance, reduces latency and handles higher load.
Thread I
read counter = 5
Thread 2
read counter = 5
Final counter = 6
Both increment
(instead of 7)
Application
Connection Pool
Connection I
Connection 2
Connection N
Database
214. What is a mutex ?
• is a synchronization primitive that
allows only one thread to access a shared resource at a time.
• Used to prevent race conditions.
• Example: lock a variable while updating it.
acquire lock (mutex)
// critical section
update shared data
release lock
Key Points:
• Only one thread can hold the lock.
" • Others wait (blocked) until it is
released.
• Used for shared memory access.
215. What is a semaphore ?
• A semaphore controls access to a resource by maintaining a count
Of available permits.
Can allow multiple threads (unlike mutex which allows only one)
• Two types: counting semaphore (allows N), binary semaphore (0 or I).
Semaphore (count = 3)
Thread I
(a uire)
Thread 2
(ac uire)
Thread 3
uire)
Thread 4
(wait)
216. What is thread safety ?
• A iece of code is thread-safe if it can be safely executed by
mu tiple threads without causing inconsistent results.
• Achieved using synchronization (locks, immutable data, atomic ops).
• Example: thread-safe counter using atomic increments.
217. What is a deadlock ?
• A deadlock occurs when two or more threads/processes are waiting
for each other to release resources, and none can proceed.
• Conditions (Coffman): mutual exclusion, hold and wait, no
preemption, circular wait.
• Example: Thread A holds Lockl and waifs for Lock2, Thread B holds
Lock2 and waits for Lockl.
What is batching, and when is it useful ?
Batchin3 means eroupin3 multiple operations/ requests together and
{Ocess•ng them a Single request.
educes per-request overhead and improves throughput.
Useful when there are many small operations (e.g. DB writes, API calls).
Example: insert 100 records in one DB query instead Of 100 individual queries.
What is the N+l query problem ?
Occurs when an application performs I query to fetch a list of items,
and then N additional queries to fetch related data for each item.
Leads to high number of queries and poor performance.
Example: fetching 100 users and then making I query per user to fetch
their orders (total 101 queries).
Solution: use JOIN, eager loading, batch query or caching.
How do gou identify performance bottlenecks in a backend service ?
• Use monitoring and profilinq Cools metrics, logs, tracing).
Check CPU, memory, disk It), network, åafabase aery latency.
Anal ze slow queries and API response times (pd
Use Yload testing to reproduce issues.
• Profile code (e. . flame eraphs) to find Slow functions.
• Check external {ependenctes (DB, third-party APIs).
How do you optimize a system with high CPU utilization ?
• Identify CPU intensive components (profiling).
Optimize algorithms and data structures.
Use caching to avoid repeated computations.
Reduce unnecessary serialization/deserialization.
Use asynchronous
ssing or batch processinq.
• Scale horizontally tdtemore instances) or use multi-threading/parallelism.
How do you improve response times without compromising reliability ?
225.
(in-memory, C2 to reduce latency.
Use cachl%tabase queries
use indexing.
Use async processing and background jobs for non-critical tasks.
Use connection pooling and batching.
Use load balancing and horizontal scali
Use proper timeout, refries (with back}) and circuit breakers.
Monitor witk SLAs and ensure redundancy to maintain reliability.

### Slide 17 (17.webp)
300 System Desiqn Interview Questions & Answers - Page 16
Insta ID:
SUBTOPIC: Observabili Monitorin and De I ment (Questions 226 - 240)
226. What is observability in system design ?
• Observability is the abilify to understand the internal state
of a system by looking at" its external outputs (logs, metrics, traces).
• Helps debug issues, understand performance and behaviour.
More powerful than just monitortng (allows root cause analysis).
Built using 3 pillars: logs, metrics and traces.
227. Difference between monitoring and observability ?
233. What is Prometheus ?
• Prometheus is an open-source monitoring and alerting tool
• Collects and stores time-series metrics.
• Uses pull-based model (scrapes metrics from targets).
• Supports PromQL for querying metrics.
• Commonly used with Grafana for visualization.
Scrape Prometheus (Prom QI)
Application
Grafana
(exposes /metrics)
(time-series DB)
(Visualization)
Targets
As ct
Definition
Scope
Approach
Example
Monitori
Tracks known metrics
and alerts on thresholds.
Predefined metrics (CPU,
mem , latenc ).
Reactive (detects issues).
Know if system is healthy.
CPU > 80% alert.
Observabilit
Helps understand unknown
issues and root cause.
Logs, metrics, traces with
dee r anal sis.
Proactive + investigative.
Understand why an issue
h ned.
Trace a slow request
across services.
234.
235.
What is Grafana ?
Grafana is an open-source visualization tool
Used to create dashboards for metrics, logs and traces.
Supports multiple data sources (Prometheus, Elasticsearch,
Jaeger, etc.).
Helps in monitoring, alerting and visualization.
228. What are logs, metrics, and traces ?
• Logs: detailed, timestamped records of events (text).
• Metrics: numerical measurements over time (e.g. request count,
latency, CPU usage).
• Traces: track a request as it flows through multiple services.
Promet
metrics
Elasticsearch
Io s
Jaeger
traces
Difference between blue-green
Aspect Blue-Green Depl ment
Logs
(what happened (how is the system
Traces
(hu did request
Traffic
Risk
Switches 100% traffic to version
at once.
Lower risk, easy rollback.
• numeric time series
• end-to-end request
• event details
• unstructured text • used • latency breakdown
• shows calls across
and alerting
services
22 q. What is distributed tracing ?
• Distributed tracing tracks a request as it flows through
multiple microservices.
• Shows the sequence of calls, latencies and depende
ncies.
Helps identify slow services and bottlenecks.
• Tools: Jaeger, Zipkin, AWS X-Ray, Open Telemetry.
Resozce usge Requires duplicate environment
(blue and reen).
Rollback Quick (switch back to old).
When fast and simple rollback
Use case
is needed.
Blue-Green Deployment
Load Balancer
Grafana
(dashboards & alerts)
and canary deployment ?
Can
Gradually shifts small % of traffic
to rew version.
Lower risk, validates with real users.
Only small % traffc on new version.
Stop rollout and redirect traffic.
When you want gradual validation
with real traffic
Canary Deployment
Load Balancer
Blue
(old version)
Old version
(90%)
New version
(10%)
Client
(request)
Service A
Service B
Service C
(20 ms)
(50 ms)
(30 ms)
DB
(40 ms)
(new version)
Graduallé ¯inaase traffic
Trace It): abc123
Total latency = 140 ms
230. What is correlation ID propagation ?
• A unique ID added to each request and propagated across
all services in the request flow.
• Helps correlate logs, metrics and traces for the same request.
• Usually passed in headers (e.g. X-Request-lD, Trace-ID).
X-Request-1D: 123
X-Request-lD: 123
Service B
Client
Service A
231. What is the RED method for monitoring services ?
• RED : Rate, Errors, Duration (latency).
• Used for monitoring request-based services (e.g. HTTP APIs).
236. What is a rollin de Io ment ?
Gradually replaces o d instances with new ones.
• No downtime, maintains availabilitg.
• Commonly used in Kubernetes and other orchestration platforms
Old vl
(instance l)
Old
(instance 2)
New v2
(instance I)
New v2
(instance 2)
What is containerization ?
Metric
Rate
Errors
Duration
Number of requests per second
Rate of failed re uests
Exam
Re uesls/sec, throu hput
4xx/5xx count
Request latency (e.g. Response time
232. What is the USE method for resource monitoring ?
USE = Utilization, Saturation, Errors.
• Used for monitoring system resources (CPU, memory, disk, network).
237.
238.
239.
240.
Metric
Utilization
Saturation
Errors
Meani
How much of the resource is used
Demand on the resource
Failures related to the resource
Exam
% , memor
th
, disk
CPU run
Disk 1/0 errors, packet drops
Containerization packa es an application and its dependencies
into a lightweight, portable container.
Ensures consistent environment across dev, test and production.
Common tool: Docker.
What is Kubernetes, and why is it used ?
• Kubernetes (K8s) is an open-source container orchestration platform.
Used to deplO$, manage and scale containerized applications.
• Handles container schedulinq, scaling, self-healing and load balancing.
What is autoscalin (
Autoscaling automatical increases or decreases the number of
instances based ondemanå (CPU, memory
decrease resources .
• Used in cloud platforms and Kubernetes (HPA).
How would you monitor and deploy a critical production service safely ?
• Add comprehensive monitorinq (RED/USE metrics, logs, traces, alerts
• Use or with
Set up au%mated rollback on errors.
Monitor key metrics (lafency error rate resource usage) after deployment.
Use feature flags and gradual traffic roltou±.
•
Have an response and alerting system in place.

### Slide 18 (18.webp)
Insta ID:
300 System Design Interview Questions & Answers - Page 17
SUBTOPIC: S stem Desi n Patterns and Architecture Trade-offs (Questions 241 - 255)
241. What is the re sito ttern ?
• Repository pattern stracts the data access ic and ides
a clean Interface to the underlying data source DB, APIXc).
data layer.
• Example: same code can work with different DB (MySQL, MongoDB)
without changing business logic.
(business
Database
(MySQL / MongoDB)
242. What is the CQRS pattern ?
CQRS (Command Query Responsibilitq Segreqation) separates
read and write operations into differeät moders.
• Write model handles commands (create/update/delete).
• Read model handles queries (optimized for reads).
• Helps in scalability, performance and complex read requirements.
249.
250.
251.
AS
What is the API composition pattern ?
Combines data from multiple services through an aggregation layer
to provide a single API to clients.
Reduces multiple client calls and simplifies the client-side logic.
Can be implemented using API Gateway or a dedicated BFF (Backend
for Frontend).
Service A
(user)
Service B
(order )
API Composition Layer
(a re ation)
Service C
ment)
Write
(command
Client
Read
(query)
Write Model
(optimised for writes)
Read Model
(optimised for reads)
Primary DB
Read DB
(denormalized)
Client (single API response)
What is materialized view maintenance ?
• A materialized view is a precomputed and stored result Of a query.
Maintenance means keeping the view updated when underlying
data changes.
Can be done using batch updates, triggers, or real-time stream
*rtes read performance but adds storage and update overhead.
Difference between CQRS and event sourcing ?
243. What is event sourcin ?
Instead Of storing the curren state, we store a sequence Of
events that describe all changes to the state.
• Current state is rebuilt by replaying the events.
• Useful for audit, history, debugging and complex domains.
• Example: bank transactions, order status, collaborative apps.
cus
Idea Separate read and write models
Data storage Different models (read DB, write DB)
Focus
Performance and scalability
Generate
Command
Event
Event Store
(immutable events)
Rebuild
State
244. What is the Sa a ttern ?
• Used to manage distribu transactions across multiple services.
• Breaks a large transaction into smaller local transactions
with compensating actions.
• Two t pes: choreography (events) and orchestration (central coordinator).
Examp e: e-commerce order —+ payment inventory shipping.
245. What is the strangler fig pgttern ?
Used for gradual migration from a monolithic system to microservices.
• New funcGonality is built in new services anCtraffic is gradually
routed from the old system to new services.
• Helps reduce risk and allows incremental migration.
Can be used Yes (CQRS can use event sourcing
ether ? for write model)
Example Read from ElasticSearch, write
to MySQL
252. Difference between choreography
Client
New Service
(new feature)
Router/' API Gateway
Monolith
(legacy system)
As ct
Control
Communication
Coupling
Complexity
Example
Cho ra
No central controller,
services react to events
Event-driven (pub/sub)
Loosely coupled
Harder to manage for
com lex flows
Order service publishes
OrderCreated event
Event Sourci
Store all changes as events
Event store (append-only)
Audit, history and state
reconstruction
Yes (Event sourcing is often
used with CQRS)
Store order events instead
of current order state
and orchestration
Orchestration
Central orchestrator
mana the flow
Direct commands from
orchestrator
More tightly coupled
Easier to manage and
monitor
Orchestrator calls Payment
Inventory —i Shipping
communication instead of
246. What is the sidecar pattern ?
A sidecar is a separate helper container/service that runs
alongside the main application container.
• Handles cross-cutting concerns like logging, monitoring, security,
service discovery, etc.
• Example: service mesh (Envoy sidecar), 109 collector sidecar.
Pod/ VM
253.
254.
255.
When should you use synchronous
asynchronous messaging ?
Main App
Container
Sidecar Container
(logging/monitoring)
247. What is the ambassador pattern ?
• An ambassador is a separate proxy container that handles
outgoing communication from gpplication.
• Acts as a local proxgafss%doserrvre breaking•
• Example: Envoy am
App
Container
(proxy)
External Service
(another microservice)
248.
What is the adapter pgttern in software architecture ?
Adaptretattern acts as a 'bridge between two incompatible
Coaverts the interface of a class/service into another interface
that the client gpects.
Exam le:
Adapter
Client
(converts interface
Third API
(different inlerface)
When low latencu and immediate response is required.
• When the operagon is simple and quick (e.g. read data).
• When need stronq consisten
• When caller needs the proceed.
Examples: user login, fetch user profile, real-time validation.
How do you decide between consistency and latency ?
Strong consistency -+ higher latency (requires coordination).
Eventual consistency lower latency and higher availability.
Consider business requirements (e.g. paymen€s need strong consistency,
social feed can be eventual).
Use techniques like caching, read replicas, async processing to reduce
latency while maintaining acceptable consistency.
How do you evaluate architectural trade-offs in a system design
interview ?
Understand requirements (scale, latency, consistency, cost, team skills).
Identify multiple possible approaches.
Compare trade-offs: performance, scalability, consistency, complexity,
cost, maintainability.
Mention ande reasoning•
*ral ts
Show awareness of real-world cons •n (time, team, infra, reliability).

### Slide 19 (19.webp)
300 System Design Interview Questions & Answers - Page 18
Insta ID:
SUBTOPIC: Po ular S stem Desi n Problems — Part I Questions 256 - 270
264. How would u desi n a chat lication ?
256. How would gou design a IRL shortener like Billy ?
• Generate short unique ID for a long IJRL.
• Store mapping in DB (shortURL lonal.JRL).
• Redirect users with Iow latency and h.qh availability.
• use base62 encoding, caching and anarytics for popular links.
one-to-one group chats.
-time messa3e delivery using WebSockets.
• Store messages In DB (NoSQL) with proper indexing.
• Handle offline messages, read receipts, presence, and typing indicators.
Client
(short URL)
WebSocket
Load Balancer
URL Shortener
Service
DB
Redirect
(301/302)
Cache
(Redis)
Client
Service
Presence Service
(Redis)
DB
(messages)
Push Notification
(offline)
257. How would gou design a rate limiter ?
• Limit number of requests per user/ IP/API key in a time window.
• Algorithms: Token Bucket, Leak} Bucket, Fixed Window, Sliding Window.
• Store counters in Redis for distributed systems.
• Return 429 Too Many Requests when limit exceeded.
Rate Limiter
Client
(Redis)
258. How would you design a notification service ?
Support multiple channels: email, SMS, push notification, in-app.
265. How would you design a real-time messaging service like WhatsApp ?
• Global scale, low latencu, high availability.
• use persistent WebSockeæ connections.
• Message delivery guarantees (ack, ret
• Store messaqes end-to-end encryßion.
• use a distributed architecture with sharding and multiple regions.
Client
Gateway
(WebSocket)
Message
Messa Store
(Sharted DB)
Push Notification
Presence Service
• Handle high throughput, retries, delivery tracking.
• use message queue for async processing.
• Store notification templates and user preferences.
Mess Queue
Worker Services
(KafkatRabbitMQ) (email/SMS/push)
Application
259. How would gou design a distributed cache ?
• Use in-memory key-rue store (e.g. Redis, Memcached).
• Support high avai ilitq with replication and shading.
• use consistent hashinq *for distribution.
3rd Party
Providers
266. How would you design a video streaming platform like YouTube ?
• Support video upload, processing, transcoding.
• Store videos in object storage with CDN.
• Use adaptive bitrate streamng (HLS/DASH).
• Build recommendation and search systems.
• Handle large-scale traffic and global distribution.
Transcoding
upload
Object Storage
(videos)
Client
CDN
(stream)
• Set TTL, eviction polices (LRIJ), and cache invalidation strategies.
260. How would u desi n a astebin service ?
• Allow users IO paste and s text/code.
• Generate a unique short ID and optional expiry time.
• Store content in distributed storage (DB [Object storage).
Support public/private pastes and syntax highlighting.
Client
Paste Service
returns short URL
DB /
Object Storage
267. How would gou design a music streaming service like Spotify ?
CALS).
• Store and stream audio files
• Build recommendation system collaborative/content-based).
• Manage aylists, likes, user preferences.
• use CD for low-latencq streaming.
• Handle large music catalog and user data.
268. How would gou design a search autocomplete service ?
Provide real-time suggestions as user
• use Trie, Prefix Tree or search engine Üticsearch).
• Store popular queries and use ranking.
• Handle high QPS with caching and precomputed suggestions.
261. How would you design a file-sharing service like Google Drive?
• Support large file uploads, versionin , access control.
• Store files m object storage (e.g. S3 with metadata in DB.
• Generate shareable links and permissions.
• use multipart upload, CDN and background processing.
262. How would you design a photo-sharing platform like Instagram ?
Support image upload, storage, feed, likes, comments.
• Store images in object storage with CDN.
• use a feed generation s stem (fanout or pull).
User Input Autocomplete
Service
Trie /
Search Index
Suggestions
269. How would you design a web crawler ?
• Fetch and index web pages at large scale.
• IJse a distributed architecture with crawlers, scheduler and storage.
• Handle politeness (rate limiting), robots. txt, duplicate content.
• Store fetched pages and metadata for further processing.
• Handle media processing resize, thumbnails).
• use caching and shardmg for scalability.
263. How would gou design a news feed ?
• Collect posts from followed users/pages.
• use push-based (fanout) or pull-based model.
Rank posts using engagement score, recency,
• Store feed in cache for fast retrieval.
URL Frontier
(Queue)
(distributed)
Content
Indexer
Storage
ML.
Top N posts
270. How would gou design a distributed job scheduler ?
Schedule and execute background jobs at a specific time or interval.
• Ensure fault tolerance and hi h availabilitg.
• use persistent storage (DB) Por job metadata.
• Support retry, failure handling and monitoring.
• Examples: cron jobs, email sending, data processi
Feed Service
(ranking)
Feed Cache
(Redis)
Client
Scheduler Service Job Queue
(create )
DB (job metadata)
Workers (execute job)
Mmitor & Retry

### Slide 20 (20.webp)
271.
300 System Design Interview Questions & Answers - Page 19
Insta ID:
SUBTOPIC: Po lar stem Desi n Problems — Part 2 (Questions 271 -285)
HOW would you design an e-comnerce platform like Amazon ? 279. How would you design a logging and monitoring service
Key user, search, cart, order, paytznt, inventory, delivery.
Use microservices and event-driven archkecture.
Scale reads Voduct searchh with , scale write (ours) with LIB.
Sharding.
Example: dmges, ElasticSearch for search.
Client
(web/a )
API
Gate
Microservices
(user, order, etc.)
DB
(sharded)
• Collect 103s from multiple services (agents).
• Store, index and query logs at scale.
• Provide alerting and dashkbards.
Log Agent 1-09 Pipeline
App
( Kafka)
(logs) (Fluentd/Beat)
Visualization
( Kibana/Grafana)
Storage
(ElasGcsear6h)
Alerting
272. HOW would you design an online payment system ?
• Handle payment initiation, validation, routing (PG/bahks).
Ensure securit!, idempotency, and retries.
• Store transaction state and support reconciliation.
Client
280. How would design a netrics collection system ?
• Collect time- series metrics from services.
• vse pull (Prometheus) or push (Stats)D) model.
payment
Service
DB
(transactions)
payment
Gatew
(Processor)
Mess* Queue
(events)
• Store and Visualize wiEh Grafana, set aleris.
Ting Series DB
Prometheus
(expose /
(TSDB)
(scrape)
Grafana
(dashboard)
273.
275.
HOW would you design a digital booellet ?
Maintain user balance and transactions.
Support top-up, send, receive, and withdraw.
Use hansase ußates Andas detection
User
(users ,
281. How would you design a social network like LinkedIn ?
Manage profiles, connections, posts, jobs.
• Use graph database / adjacency liste for comections.
• Feed generation wilh ranking and caching.
Wallet Service
(balance, txn)
Fraud/ Rules E
txn)
DB
(update)
Vser
API Gateway
profile Service
DB
Conæction Service (graph +
relational)
Feed Service
How would you design a ticket booking system ?
Handle high cmcurrent requests for limited seats.
DB locking / optimistic Concurrency.
Queue + Short reservation Window 5 ) .
User
Booking
Service
Seat Lock
(Redis)
282. How would you design a recommnendation system ?
• Collect user interoations (Clicks , views, likes).
• Use collaborative filtering + content—based + hybrid
How would 'u design a ride-heilin3 service like Uber ?
Heal-time driver matching based on location.
Maintain live location using fro-hash/ Spatial index.
• Sompet + a-time
Data Pipeline
User
(events)
(Kafka + Spark) (offlire/online)
Feature Store
Recommendation
Service
Handle Surge Ga
Rider
(app)
Matching
Service
and and trip trackiny
Trip Service
(ride lifecycle)
DB
(trips)
283. HOW would you design an online collaborative service .
• Manage suggestions.
• IJse Use Operational Transformation (OT) / c ROT).
• Sync Via WebSocket and store in DB.
Map Sa-vice
(geo index)
276. HOW would you design a file-sharing service like Goo* Driw
• Support large file uploads, versioning. access cmtrol.
• Yante file5 in Olpkct S3) metadata in •DB.
• Gemeaite snccki" foiad and pervtéiaöors
User A
(editor)
User B
(editor)
WebSocket
Server
OT / CRDT
(rnerge changes)
DB
(dots state)
User
Order
Service
Service
Delivery
Service
284. would you design an online collaborative service ?
• Manat game sessions, matchnåaaking, and state sync.
• Use me-latency Server (UDP/WebSocket)
• Scale With region-based Servers and load balancers.
Notificatim
DB
Service
277. HOW would qou design a hota kservation system ?
• Search hotels with filers (location, price, dates).
• Handle availability and booking.
Support cealkcaiion and inventory update.
Client
(pl er)
Matchmaking
Service
Gang Server
(authoritative)
(player data)
Client
s
Service
Booking
Service
Inventory
(DB)
Region / Load Bahncer
(edge)
285. HOW would you design a live Streaming plaiform ?
• Ingest Video from Streatters , tiantsoding to pultiple bitrates .
278. HOW would design a Stock trading platform?
• Low latencq order placement and market data.
• Use real-time streaming (WebSocket / Kafka).
• Maech orurs using order matchi en ine.
• Distribute nia CDN for low latency
• Handle live commemenEs, likes and View counting.
Transcoding
Ingest
CDN
(dist&te)
(app) (RTMP/WebRTC) (HLS/DASH)
(app)
API
Client
Market Data
(stream)
Order
WebSocket
(server)
Matching
DB
(orders)
Client (live price)
Chat Service
(comments)
Analytics
(view count)

---


## 12. 30 System Design Trade-Offs (@darpan.decoded) {#12-deunms4eg86}

﻿# Instagram Carousel: DeUnms4Eg86
Source: https://www.instagram.com/p/DeUnms4Eg86/
Slides: 9

### Slide 01 (01.jpg)
@darpan.decoded
30
SYSTEM DESIGN SE ES
SYSTEM DESIGN
TRADE-OFFS 'f
that confuse every engineer
with detailed handbook
peal-world
example
Scalability.
Consistency.
Latency.
cost?
Availability?
one
choose.
• I-ckenv.l
• Cosi

### Slide 02 (02.jpg)
02
03
04
05
06
07
08
09
10
Monolith vs Microservices
SQL vs NoSQL
REST vs GraphQL
Synchronous
vs
Asynchronous Processing
Direct API Calls
vs
Message Queues
Stateless vs Stateful Services
JWT Tokens
vs
Server-Side Sessions
Polling
vs
WebSockets / Server-Sent Events
Strong vs Eventual Consistency
Consistency vs Availability
During a Network Partition
@DARPAN.DECODED
/api
API

### Slide 03 (03.jpg)
11
12
13
14
15
16
17
18
19
20
Normalization
vs
Denormalization
Single Primary Database
vs
Read Replicas
One Database vs Sharding
Offset vs Cursor Pagination
Caching vs Direct
Database Reads
Cache-Aside vs Write-Through g
Object Storage
vs
Database File Storage
Optimistic vs Pessimistic Locking
Database Transaction vs Saga
11
egg
At-Most-Once
vs
At-Least-Once Delivery
@ DARPAN. DECODED
2

### Slide 04 (04.jpg)
21
22
23
24
25
26
27
28
29
30
Idempotency
vs
Naive Retries
Retry
vs
Circuit Breaker
FIFO
vs
Priority Queues
Fail Fast
vs
Graceful Degradation
Vertical
vs
Horizontal Scaling
Latency
vs
Throughput
Batch Processing
vs
Real-Time Processing
Rate Limiting
vs
Concurrency Limiting
Origin Server Delivery
Active-Active
vs
Active-Passive Multi-Region
@DARPAN.DECODED
3
x

### Slide 05 (05.jpg)
Idempotency vs Naive Retries
21
The question: What happens when a client retries a request after a timeout?
ENGINEERING LENS
Retries are only safe when repeating the operation does not accidentally repeat the business effect.
Idempotency turns an uncertain network outcome into a predictable application behavior by allowing the
same request or event to be recognized and safely replayed.
• Identify the business operation before adding
automatic retries.
• use an idempotency key or durable operation
identifier where duplicate effects would be harmful.
• Keep the idempotency record long enough to cover
realistic retry and replay windows.
@ DARPAN. DECODED •
PAGE 22
DARPAN. DECODED •
OPTION A
Naive Retry
The client sends the operation again without
checking whether the first attempt already
succeeded.
Risk: One user action can create duplicate
orders, charges, or LLM requests.
PREMIUM FIELD NOTES
OPTION B
Idempotent Processing
The system associates retries with the same
operation identifier and recognizes requests
that have already been processed.
Choose it when: A repeated request must not
repeat the business effect, especially for
payments, order creation, and costly API calls.
EXAMPLE If an order request times out, the client retries with the same idempotency key. The
server returns the stored result instead of creating another order.
WATCH OUT The server must store and check the key safely, define its retention period, and reject
incompatible reuse of the same key.
WHAT CHAN
At scale, retri
system a safe
another irrev
HTTP request.
Get full pdf into your DM
repeating
t just the
Interview framing: Interview lens: describe the duplicate scenario that would hurt the business and how
the key prevents it.

### Slide 06 (06.jpg)
JWT Tokens vs Server-Side Sessions
07
The question: Where should login session information live?
ENGINEERING LENS
Authentication state is not simply a choice between 'old' and 'modern' technology. Server-side sessions
make revocation and centralized control straightforward, while JWTs can reduce repeated session lookups
but make lifecycle, expiry, and revocation more nuanced.
• Treat token contents as readable claims unless
encryption is explicitly provided.
• Short lifetimes and refresh strategies matter when
tokens must be revoked quickly.
• Choose around client types, threat model,
operational controls, and authorization needs.
@ DARPAN. DECODED •
DARPAN. DECODED •
OPTION A
Server-Side Sessions
The server stores session data and gives the
browser a session identifier.
Choose it when: You want straightforward
session revocation and server-controlled login
state.
PREMIUM FIELD NOTES
OPTION B
JWT Tokens
A signed token carries claims that a server can
verify without looking up a session for every
request.
Choose it when: Token-based authentication fits
your services, clients, and authorization
architecture.
EXAMPLE A traditional web application may use secure session cookies. A service API may accept
short-lived access tokens.
WATCH OUT JWTs aren't automatically more secure or more scalable. Revoking them before expiry
can require extra infrastructure, and sensitive information should not be placed in
readable token claims.
Get full pdf into your DM
WHAT CHANGES AT
At scale, token-based
policy and
revocation still need a reliable strategy. Server-side sessions centralize control but require shared session
storage when multiple application instances are involved. Security, expiry, refresh, logout, and key rotation
matter more than the token format itself.
Interview framing: Interview lens: discuss lifecycle and revocation, not just token size or statelessness.

### Slide 07 (07.jpg)
DARPAN. DECODED •
SITUATION
Work can finish later
Traffic arrives in bursts
Requests should work on any server
Session revocation must be straightforward
Frequent live, two-way updates
Old data is unacceptable
Read traffic outgrows the primary
One database has reached practical limits
Large, changing feed
Repeated, cacheable reads
Conflicts are uncommon
A workflow spans multiple services
Retries might repeat a business action
A dependency keeps failing
Some tasks matter more than others
Partial functionality remains safe
One machine is no longer enough
Huge workloads can wait
Requests consume substantial resources
PREMIUM FIELD NOTES
CONSIDER
Asynchronous processing
Message queue
Stateless services
Server-side sessions
WebSockets
Strong consistency
Read replicas
Sharding
Cursor pagination
Caching
Optimistic locking
Saga
Idempotency
Circuit breaker
Priority queue
Graceful degradation
Horizontal scaling
Batch processing
Concurrency limiting
Static assets
Regional fai
Get full pdf into your DM
INTERVIEW FRAMEWORK
Before You Choose a Technology
ure
5 Key Questions

### Slide 08 (08.jpg)
You Must Know
Stop memorizing definitions. Learn when to choose what.
A practical handbook for backend developers, software engineers, and system
design interview preparation.
30
6
WHAT'S INSIDE
Architecture &
Communication
Concurrency &
Reliability
Quick Decision Cheat
Sheet
Darpan Sharma
25
Data &
Consistency
Scaling &
Performance
5
Databases, Caching &
Storage
High Availability &
Operations
5 Interview Framework
Questions
@darpan.decoded — Backend 8. System Design Educatlon

### Slide 09 (09.jpg)
COMMENT
'PDF'
for complete
HANDBOOK PDF
in DM
DARPAN.DECODED
SYtTEM
DESIGN
TRADE-OFFS
PDF
darpan.decoded
for more such content
30 detailed
trade-offs
Clear
explanations
Real-world
examples
Interview-ready
insights

---


## 13. Database & Backend Engineering Concepts (Indexes, N+1, Pooling) {#13-dfe6e08djfv}

﻿# Instagram Carousel: DfE6E08DjFV
Source: https://www.instagram.com/p/DfE6E08DjFV/
Slides: 6

### Slide 01 (01.jpg)
Who's gonna tell
vibe coders about:
1.
2.
3.
4.
5.
6.
7.
8.
9.
10.
11.
12.
13.
14.
Indexes
N+l queries
Connection pooling
Migrations
Migration rollbacks
Backups
Testing a restore
Transactions
Race conditions
Row locking
Unique constraints
Foreign keys
Soft deletes
Pagination
Attin
@CodeWithAltin

### Slide 02 (02.jpg)
Timezones
15.
Caching
16.
Cache invalidation
17.
Load testing
18.
Cold starts
19.
Timeouts
20.
Retries with backoff
21.
Idempotency
22.
23.
Queues
Background jobs
24.
Dead letter queues
25.
Cron jobs
26.
Webhooks
27.
Webhook retries
28.
Debouncing
29.
Autoscaling
30.
31. CDN
Image optimization
32.
Bundle size
33.
Error tracking
34.
Structured logs
35.
Uptime monitoring
36.
Attin
@CodeWithAltin

### Slide 03 (03.jpg)
Alerts
37.
Health checks
38.
Error boundaries
39.
Friendly error pages
40.
Status page
41.
Rollbacks
42.
Feature flags
43.
Kill switches
44.
Circuit breakers
45.
Fallbacks
46.
47.
Postmortems
Input validation
48.
SQL injection
49.
50. xss
51. CSRF
52. CORS
53. SSRF
Password hashing
54.
Session expiry
55.
Token rotation
56.
OAuth scopes
57.
58. 2FA
Attin
@CodeWithAltin

### Slide 04 (04.jpg)
Webhook signatures
59.
Upload limits
60.
Dependency updates
61.
Least privilege
62.
Git branches
63.
Code review
64.
65. Tests
66. CI/CD
Staging
Dev vs prod
68.
Preview deploys
69.
Seed data
70.
Versioning
71.
Changelogs
72.
Infra as code
73.
DNS
74.
SSL renewal
75.
76. Email SPF + DKIM
Stripe webhooks
77.
Failed payments
78.
79.
Refunds
Proration
80.
Attin
@CodeWithAltin

### Slide 05 (05.jpg)
Sales tax and VAT
81.
Invoices
82.
Usage limits
83.
Account deletion
84.
85.
Data export
Privacy policy
86.
Cookie consent
Analytics
88.
Accessibility
89.
90. SEO basics
Prompt injection
91.
Token costs
92.
Spend caps
93.
Context limits
94.
Model fallbacks
95.
Streaming
96.
Provider rate limits
97.
Evals
98.
Hallucination checks
99.
Embeddings
100.
Vector search
101.
Caching AI answers
102.
Attin
@CodeWithAltin

### Slide 06 (06.jpg)
Comment BACIWND
for all 102, explained.
What each one means, and the prompt
that makes Claude Code check it.
Claude Code
Which of these 102 is my app missing,
1
and which one wilt hurt first?
2
or jus't paste thic one.
Attin
@CodeWithAltin

---


## 14. High-Level System Design (HLD) Interview Questions {#14-dfmn5k5kyxx}

﻿# Instagram Carousel: DfmN5k5kyXx
Source: https://www.instagram.com/p/DfmN5k5kyXx/
Slides: 5

### Slide 01 (01.jpg)
TONS-HIGH-LEVEL
1 11
SYSTEM DESIGN
Interview Questions

### Slide 02 (02.jpg)
SDE-I (Beginner)
1. Design a URL Shortener
01
2. Design a Read-heavy News Feed
3. Design a Notification System: push,
email, in-app
4. Design Autocomplete / Typeahead for
Search
5. Design a Rate Limiter for Public APIs
6. Design a CDN at a high level
7. Design a Basic 1:1 Messaging Service
8. Design an Image Hosting/Serving
System with thumbnails
9. Design a File Storage & Sync Service
10. Design a Ride-Hailing Dispatch
System
@PradeepKumar

### Slide 03 (03.jpg)
SDE-2 (intermediate)
02
11. Design Video-on-Demand Streaming
12. Design an E-commerce Core:
product, cart, orders
13. Design a Recommender System for
home feed ranking
14. Design a Global Distributed Cache
Service
15. Design a Payment Processing Service
with ledger & idempotency
16. Design a Multi-tenant Feature
Flag/Config Service
17. Design Real-time Analytics Counters
18. Design a Real-time Event Ingestion
& Streaming Pipeline
@PradeepKumar

### Slide 04 (04.jpg)
SDE-3 (Senior/Architect) 03
19. Design a Collaborative Docs Platform
with OT/CRDT
20. Design an Ads Serving System:
targeting, pacing, auction
21. Design a Global Secondary Search
/lndex
22. Design a Data Lake with Batch
/Stream ETL
23. Design a Multi-region Active-
Architecture
24. Design a Privacy-aware Data
Platform: PII, RBAC, lineage
25. Design a Large-scale Observability
Stack: logs, metrics, traces
@PradeepKumar

### Slide 05 (05.jpg)
cohorts
https://livecohortbypradeep.com/
Sys Titans
by Pradeep Kumar
Weekend Batch
LLD&HLD
Enrolments Closing On
14th Nov
nlY3 Days Left)
LLD
(Low Level Design)
V OOPs, SOLID & Design Patterns
15+ Live Coded problems
Concurrency & Multithreading
SDE-2 Level Interview Prep
No Further Enrolments
Will Be Allowed After 14th Nov
HLD
V' (High Level Design)
V 19+ Real-World Case Studies
Scalable & Reliable Architectures
Caching, Kafka, Redis, Sharding
v•• SDE-2 / Senior Level Design

---


## 15. 300+ AI Engineering, Backend & System Design Interview Traps (@darpan.decoded) {#15-dfsy-w2kjp5}

﻿# Instagram Carousel: DfSY-w2kjp5
Source: https://www.instagram.com/p/DfSY-w2kjp5/
Slides: 19

### Slide 01 (01.jpg)
I @darpan.decoded
INTERVIEW SERIES
Part - 1
300+
AI Engineering, Backend &
System Design
Interview Traps
that rejects ' developers
What's Inside?
oo
oo
•Ill
300+ QUESTIONS
20 SECTIONS
FORMATS
4 LEVELS
5 PLAYBOOK PAGES

### Slide 02 (02.jpg)
01
02
03
04
05
06
07
08
09
10
11
12
13
14
15
16
17
18
19
20
DARPAN. DECODED •
INTERVIEW TRAPS
Contents
Q046-Q060
— QO 76 -QO 90
Q256-Q270
Q 271-Q28 5
How to Use This Book
PARTI
• BACKEND ENGINEERING
The Backend Execution Traps
API Design, HTTP & Network Edge Cases
Database Concurrency & Transaction Traps
Caching, Redis & Performance Illusions
Security, Authentication & API Abuse
• DISTRIBUTED SYSTEMS
PART 11
Distributed Systems & Consistency Traps
Message Queues, Kafka & Event Processing
Microservices & Distributed Transactions
Load Balancing, Scaling & Traffic Spikes
Reliability, Observability & Production Incidents
PART Ill • A1 ENGINEERING
LLM Fundamentals & Reasoning Traps
Embeddings, Vector Search & Retrieval
RAG Architecture & Hallucination Traps
Al Agents, Tool Calling & Workflow Failures
LLM Inference, Latency & Cost Engineering
Al Safety, Evaluation & Model Reliability
PART 1 V • REAL-WORLD CHALLENGES
System Design Under Changing Constraints
AI System Design Case Studies
Production Incident Simulations
PART V • FINAL GAUNTLET
Senior-Level Judgment & Hidden Follow-Ups
CLOSING
The Engineer's Interview Playbook
2
QUESTIONS
75
Q001-Q015
Q016-Q030
Q031-Q045
Q061-Q075
75
90
• Q166-Q180
0211-0225
- Q226-Q240
45
Q241-Q255
15
- Q286-Q300
6
9
12
15
18
QUESTIONS
Q091-Q105
Q106-Q120
Q121-Q135
Q136-Q150
22
25
28
31
34
QUESTIONS
Q151-Q165
Q181-Q195
Q196-Q210
38
41
44
47
50
53
QUESTIONS
57
60
63
QUESTIONS
67
5 PAGES
70

### Slide 03 (03.jpg)
DARPAN. DECODED • INTERVIEW TRAPS
EDITORIAL PROMISE
How This Book Is Built
Five rules shaped every question in this handbook.
01
02
03
04
05
No definition—only questions
Every question requires reasoning, application, diagnosis, or a meaningful trade-off.
No artificial difficulty
Complex vocabulary does not make a question challenging. A short, realistic scenario can be far more
revealing.
No repetitive traps
Each question introduces a distinct failure mode, constraint, or engineering decision.
No answers in the question bank
You can test yourself without seeing solutions. The closing playbook teaches how to reason, not what to
memorize.
No unsupported claims
The questions reflect realistic engineering interview patterns. They are not presented as verified questions
from any particular company.
WHERE THE 300 QUESTIONS SIT
Backend Engineering
Distributed Systems & Scalability
n
Al Engineering & LLM Systems
111
Real-World Engineering Challenges
Senior-Level Gauntlet
v
SUGGESTED READING
0)
BACKEND I SDE
sections 01-10, 17, 19, 20
TRACKS
Al ENGINEER
Sections 11-16, 18, 19, 20
75
75
90
45
15
SYSTEM DESIGN
Sections 06—10, 17—20
Total: 300 questions across 20 s
Comment for full pdf in DM
30.

### Slide 04 (04.jpg)
PART ONE
Backend Engineering:
Beyond CRUD
Backend fundamentals, examined through production behavior
rather than textbook definitions.
01
02
03
04
05
The Backend Execution Traps
API Design, HTTP & Network Edge Cases
Database Concurrency & Transaction Traps
Caching, Redis & Performance Illusions
Security, Authentication & API Abuse
QOOI -
Q016
0031
0046
QOö1
0015
Q030
Q045
0060
Q075
75
QUESTIONS
5 SECTIONS

### Slide 05 (05.jpg)
SECTION 01
DARPAN. DECODED • INTERVIEW TRAPS
PART i
• BACKEND ENGINEERING
The Backend Execution Traps
Why correct code fails under real workloads.
Asynclawait misconceptions
Event loop blocking and thread starvation
CPU—bound vs. 1/0—bound workloads
Race conditions in seemingly sequential code
Connection pool exhaustion
Memory leaks and garbage collection
Hidden bottlenecks in asynchronous APIs
15 QUESTIONS
QOOI
- Q015
Thread safety and shared mutable state
TRAP
THE FROZEN EVENT LOOP
Q.OOI
L2 PRODUCTION TRAP
BACKEND RUNTIME
Your Node.js API uses async/await everywhere, yet one request freezes the entire server. How is
that possible?
ONE HOT CORE
Q.002
L2 - PRODUCTION TRAP • BACKEND RUNTIME
DEBUG
Your backend has 16 CPU cores, but one core remains at 100% while the others are mostly idle.
What could explain this?
COLLAPSE AT 500 USERS
0.003
12 • PRODUCTION TRAP • BACKEND RUNTIME
SCENARIO
A service works perfectly with 10 concurrent users but collapses at 500, even though CPU and
memory utilization remain below 40%. What would you investigate?
ASYNC IS NOT PARALLEL
0.004
LI • FOUNDATION TRAP
• BACKEND RUNTIME
TRAP
A teammate says that marking a function async makes it run on another thread. Your CPU-
heavy function is now async, and latency has not improved. Why?
THE
Q.005
12.}
Comment for full pdf in DM
DEBUG
Your service intermittently hangs with every database connection marked in use, yet the
database itself reports almost no active queries. Where are the connections going?

### Slide 06 (06.jpg)
DARPAN. DECODED •
INTERVIEW TRAPS
SECTION 05
BACKEND ENGINEERING
Security, Authentication & API Abuse
Security failures that hide behind apparently valid authentication.
JWT revocation
OAuth and OIDC misuse
Authentication vs. authorization
IDOR/BOLA vulnerabilities
Refresh-token rotation
CSRF and CORS misconceptions
SSRF
Distributed rate limiting
Replay attacks
15 QUESTIONS
Mufti-tenant data isolation
secrets management
Q061
- Q075
VALID TOKEN, WRONG DATA
Q.061
12 • PRODUCTION TRAP • SECURITY
Your API validates JWT signatures correctly. How can an authenticated user still access
TRAP
another customer's private records?
REVOKING A STATELESS TOKEN
Q.062
L 3 ARCHITECTURE TRAP
SECURITY
SCENARIO
A user changes their password, but an attacker continues using an old access token. How
would you design revocation?
Q.063 300 REQUESTS THROUGH A 100 LIMIT
L 3 ARCHITECTURE TRAP
SECURITY
Your rate limiter allows 100 requests per minute, yet some users successfully send 300
requests. What distributed-system behavior could cause this?
THE FORGOTTEN TENANT FILTER
Q.064
L 3 ARCHITECTURE TRAP
SECURITY
DEBUG
TRAP
Your multi-tenant SaaS filters by tenant ID in every query that developers write by hand.
How
could a single forgotten filter expose one customer to another, and how do you make the
mistake structurally harder?
THE S
Comment for full pdf in DM
0.065
SCENARIO
A refresh token is stolen and used from another country while the real user is still logged in.
How can rotation help you detect this, and what does your server do?

### Slide 07 (07.jpg)
PART T WO
Distributed Systems &
Scalability
Where backend development becomes the engineering of systems
that survive failure.
06
07
08
09
10
Distributed Systems & Consistency Traps
Message Queues, Kafka & Event Processing
Microservices & Distributed Transactions
Load Balancing, Scaling & Traffic Spikes
Reliability, Observability & Production Incidents
Q076
Q091
QI 36
0090
- QI 20
- QI 35
- QI 50
75
QUESTIONS
5 SECTIONS

### Slide 08 (08.jpg)
DARPAN.DECOOED • INTERVIEW TRAPS
SECTION 06 • PART 11
• DISTRIBUTED SYSTEMS
Distributed Systems & Consistency Traps
Why independently correct services produce globally incorrect behavior.
CAP and PACELC misunderstandings
Network partitions
Split-brain
Linearizability vs. serializability
Clock skew
Consensus and leader election
Quorum limitations
Distributed locks
Fencing tokens
Eventual consistency
15 QUESTIONS
Q076
- Q090
DISTRIBUTED LOCK FAILURE
Q.076
L 3 ARCHITECTURE TRAP
DISTRIBUTED SYSTEMS
TRAP
You acquire a distributed lock with a 30-second TTL. Your process pauses for 40 seconds and
Can it safely continue writing?
then resumes.
TWO PRIMARIES
Q.077
L 3 ARCHITECTURE TRAP
DISTRIBUTED SYSTEMS
SCENARIO
Two database replicas both believe they are the primary after a network partition.
How would
you prevent conflicting writes?
QUORUM IS NOT A GUARANTEE
Q.078
L 4 SENIOR CHALLENGE • DISTRIBUTED SYSTEMS
TRADE-OFF
A system uses quorum reads and writes where R + W > N. Does that guarantee strongly
consistent reads under every failure condition?
CAP, MISUNDERSTOOD
Q.079
LI FOUNDATION TRAP
DISTRIBUTED SYSTEMS
TRAP
Someone says we chose CP, so we have no availability. Why is this an oversimplification, and
what does a CP system do during normal operation?
Q.080
TIME
Comment for full pdf in DM
DEBUG
Two servers use their local clocks to decide which write is newer, and users report that old
What went wrong, and what are your alternatives?
values overwrite new ones.

### Slide 09 (09.jpg)
DARPAN. DECODED •
INTERVIEW TRAPS
STICKY SESSIONS, UNEVEN LOAD
0.126
L 3 ARCHITECTURE TRAP
SCALING
SCENARIO
Session affinity keeps users on the same server, and one server is overloaded while others sit
idle. Why does this happen, and how do you fix it without logging users out?
Q.127 TAIL LATENCY AT FAN-OUT
L 3 • ARCHITECTURE TRAP • SCALING
TRAP
A request calls 100 backend services in parallel, and each has a 1% chance of being slow.
How
often is the overall request slow?
Q.128 COLD INSTANCES, FULL TRAFFIC
L 3 • ARCHITECTURE TRAP
SCALING
SCENARIO
New instances receive full traffic the moment they pass health checks, then respond slowly for
What is missing from the rollout?
two minutes.
SHED OR QUEUE
0.129
L 3 • ARCHITECTURE TRAP
SCALING
TRADE-OFF
Your system is overloaded. When is rejecting requests better than queuing them, and which
requests do you reject first?
0.130 ESTIMATING CAPACITY
L 3 • ARCHITECTURE TRAP
SCALING
SCENARIO
A product expects 2 million daily active users, each making 30 requests per day. How do you
estimate peak load, and what do you check before trusting the number?
AUTOSCALING ON THE WRONG SIGNAL
Q.131
L 3 , ARCHITECTURE TRAP • SCALING
TRAp
Your autoscaler uses CPU utilization, but your service is bound by waiting on a downstream API.
What happens during a traffic spike?
0.132 THE
After a short
Comment for full pdf in DM
DEBUG
s all clients
How do you prevent the second failure?
reconnect at once.

### Slide 10 (10.jpg)
PART THREE
A1 Engineering & LLM
Production Traps
Model behavior, retrieval failures, evaluation, serving, safety and Al
production architecture.
11
12
13
14
15
16
LLM Fundamentals & Reasoning Traps
Embeddings, Vector Search & Retrieval
RAG Architecture & Hallucination Traps
Al Agents, Tool Calling & Workflow Failures
LLM Inference, Latency & Cost Engineering
AI Safety, Evaluation & Model Reliability
0151
Q166
0181
0196
0211 -
0226 -
0165
0195
Q210
0225
Q240
QUESTIONS
90
6 SECTIONS

### Slide 11 (11.jpg)
DARPAN. DECODED •
INTERVIEW TRAPS
SECTION 11
A1 ENGINEERING
LLM Fundamentals & Reasoning Traps
Understanding what language models actually do.
Tokenization edge cases
Temperature and sampling
Long-context degradation
Context-window limitations
Attention complexity
Hallucinations
Prompt sensitivity Quantization
Structured output reliability
- 0165
Model calibration
1
15 QUESTIONS
0151
TEMPERATURE ZERO, DIFFERENT OUTPUT
0.151
12 PRODUCTION TRAP
LLM FUNDAMENTALS
TRAP
You set temperature to zero. Why can the model still produce different outputs for identical
prompts?
THE LONG-CONTEXT DECLINE
Q.152
LI - PRODUCTION TRAP
LLM FUNDAMENTALS
SCENARIO
Your model performs well with 8,000 tokens of context but becomes less accurate when given
100,000 tokens. Why?
BIGGER MODEL, WORSE PRODUCT
Q.153
L3 ARCHITECTURE TRAP
LLM FUNDAMENTALS
TRADE-OFF
A larger model achieves higher benchmark accuracy but performs worse in your production
application. What could explain the difference?
TOKENS ARE NOT WORDS
Q.154
TRAP
LI - FOUNDATION TRAP
LLM FUNDAMENTALS
Your cost estimates were based on word counts, and your bill is 2.5 times higher than expected
for users writing in Hindi. Why?
Q. 155 THE INVENTED CITATION
Your assistant co
in your system d
Comment for full pdf in DM
DEBUG
model's training and
add?

### Slide 12 (12.jpg)
SECTION 12 • PART
A1 ENGINEERING
Embeddings, Vector Search & Retrieval
Why semantic similarity doesn't necessarily mean relevance.
Embedding model selection
Cosine similarity limitations
Approximate nearest neighbors
HNSW indexing
Embedding drift
15 QUESTIONS
Vector quantization
Multi—tenant retrieval
0166
Hybrid search
BM25
Metadata filtering
Reranking
HIGH SIMILARITY, WRONG ANSWER
Q.166
12 PRODUCTION TRAP
VECTOR SEARCH
TRAP
Your vector database returns results with similarity scores above 0.95, but the answers are still
irrelevant. Why?
Q.167 FILTERING KILLS RECALL
L 3 • ARCHITECTURE TRAP
VECTOR SEARCH
Dtøuo
You add metadata filters to vector search, and recall drops sharply. What could be happening
inside the retrieval system?
MIXED EMBEDDING SPACES
Q.168
13 • ARCHITECTURE TRAP
VECTOR SEARCH
SCENARIO
You change your embedding model. Why might re—embedding only newly uploaded
documents break search quality?
0.169 SIMILAR IS NOT RELEVANT
• FOUNDATION TRAP
VECTOR SEARCH
TRAP
A query for cheap flights ranks pages about expensive flights very high. Why can embeddings
place opposites close together?
0.170 APPROXIMATE IS NOT EXACT
L 3 • ARCHittCTURE TRAP • VECTOR SEARCH
TRADE-OFF
Your HNSW index returns results ten times faster than brute force but misses some true nearest
neighbors. How
ooatpanoecoded •
Comment for full pdf in DM
INTERVIEW TRAPS MASTERFILE
PAGE 41

### Slide 13 (13.jpg)
PAR T F OUR
Real-World Engineering
Challenges
The second half of a demanding interview, where the interviewer
keeps changing the constraints.
17
18
19
System Design Under Changing Constraints
Al System Design Case Studies
Production Incident Simulations
- 0255
Q241
Q256 -
Q270
0271
- Q285
45
QUESTIONS
3 SECTIONS

### Slide 14 (14.jpg)
SECTION 17
PART 1 V
REAL-WORLD CHALLENGES
System Design Under Changing
Constraints
Designing systems while requirements evolve.
URL shorteners
Notification systems
News feeds
Search autocomplete
Chat systems
File storage
Ticket booking
Payment processing
Multi-region deployments
Disaster recovery
15 QUESTIONS
Q241
- Q255
0.241 NOTIFICATIONS, THEN STRICT ORDERING
13 • ARCHITECTURE TRAP
SYSTEM DESIGN
DESIGN
Design a notification system handling IO million notifications per hour. Halfway through, the
interviewer adds strict per-user ordering and a 99.99% delivery target. What changes?
Q .242 CHAT AT EVERY SCALE
13 • ARCHITECTURE TRAP
SYSTEM DESIGN
SCENARIO
Your chat application works for one million users. The interviewer now requires message
history across devices, offline delivery, and per-conversation ordering. How would your
architecture evolve?
0.243 THE GLOBAL URL SHORTENER
TRADE-OFF
LA SENIOR CHALLENGE • SYSTEM DESIGN
You designed a global URL shortener. Now users demand that newly created links work
immediately in every region during network partitions. Which guarantees can you realistically
provide?
THE FEED AND THE CELEBRITIES
L 3 • ARCHITECTURE TRAP • SYSTEM DESIGN
DESIGN
Design a news feed for 50 million users. Halfway through, the interviewer points out that a few
accounts have 20 million followers.
What changes in your approach to fan—out?
@darpan.decoded •
Comment for full pdf in DM
INTERVIEW TRAPS MASTERFILE
PAGE 57

### Slide 15 (15.jpg)
SECTION '8
REAL-WORLD CHALLENOES
PART i v
AI System Design Case Studies
Designing end-to-end AI systems with real operational constraints.
Enterprise RAG
At coding assistants
Document intelligence
Customer—support agents
Real-time voice AI
AI observability
QUESTIONS
AI search
Recommendation systems
Multimodal retrieval
Model gateways
0256
- 0270
0.256 ENTERPRISE RAG, INSTANT REVOCATION
14 • SENIOR CHALLENGE
A1 SYSTEM DESIGN
DEMON
Design an enterprise RAG assistant serving 100.000 employees. Documents have different
access permissions, and revoked access must take effect immediately. How would you
enforce this?
0.257 VOICE A1 IN 500MS
13 ARCHITECTURE TRAP
A' SYSTEM DESIGN
SCENARIO
Your voice AI assistant must respond within 500ms while supporting interruptions and tool
Which parts of the pipeline would you optimize first?
calls.
A CODING ASSISTANT WITH WRITE ACCESS
TRADE-OFF
L 4 • SENIOR CHALLENGE
A1 SYSTEM DESIGN
Design an Al coding assistant that can modify repositories. How would you prevent it from
executing unsafe commands or leaking private source code?
DOCUMENT INTELLIGENCE
0.259
13 ARCHITECTURE TRAP
A' SYSTEM DESIGN
DESIGN
Design a system that extracts fields from millions of scanned invoices in varying formats.
do you handle Iow—confidence extractions and measure accuracy over time?
THE SUPPORT AGENT WITH A REFUND LIMIT
0.260
13 ARCHITECTURE TRAP
At SYSTEM DESIGN
DESIGN
Design an Al support agent that can look up orders and issue refunds up to a limit How do you
handle escalation and prevent abuse?
@darponoecoøed •
INTERVIEW' TRAPS MASTERFILE
PAGE 60

### Slide 16 (16.jpg)
The Final Interview
Gauntlet
Questions with no universally correct answer, built to test judgment
under ambiguity.
20
Senior-Level Judgment & Hidden Follow-Ups
Q286
- 0300
15
QUESTIONS
SECTION

### Slide 17 (17.jpg)
DARPAN. DECODED
INTERVIEW TRAPS
SECTION 20 • • FINAL GAUNTLET
Senior-Level Judgment & Hidden Follow-
Ups
Questions with no universally correct answer.
Ambiguous requirements
Organizational constraints
Simplicity Cost versus correctness
Difficult engineering trade-offs
15 QUESTIONS
0286
- 0300
Failure analysis
TRAp
Q.286 OVERENGINEERED?
L 4 • SENIOR CHALLENGE
SENIOR JUDGMENT
Your architecture meets every performance requirement, but the interviewer says it is
overengineered. How would you determine what to remove?
Q.287 FROM 99.9% TO 99.99%
14 • SENIOR CHALLENGE • SENIOR JLIDGMENT
TRADE-OFF
you can improve system availability from 99.9% to 99.99%, but infrastructure costs will triple.
How would you decide whether the investment is justified?
AGENT OR WORKFLOW?
0.288
14 • SENIOR CHALLENGE • SENIOR JUDGMENT
SCENARIO
Your team wants to replace a deterministic backend workflow with an AI agent
What
evidence would convince you that this is the right engineering decision?
0.289 NO SINGLE POINT OF FAILURE
L 4 • SENIOR CHALLENGE
SENIOR JUDGMENT
FOLLOW-UP
You designed a system with no single point of failure. What shared dependencies could still
cause a complete outage?
SIX WEEKS, A SMALL TEAM
Q.290
14 SENIOR CHALLENGE
SENIOR JUDGMENT
DESIGN
You must launch an Al-powered financial assistant in six weeks with a small engineering team.
Which features would you deliberately refuse to build in version one?
@darpan.decoded •
tNTERViEW TRAPS MASTERFILE
PAGE 67

### Slide 18 (18.jpg)
DARPAN. DECODED •
PAGED
INTERVIEW TRAPS
The Self-Assessment Scorecard
A practical rubric for evaluating your own answers. Circle one score per dimension.
DIMENSION
Requirement clarification
Technical correctness
Failure-mode reasoning
Trade-off awareness
Production readiness
Communication clarity
TOTAL
INTERPRETING YOUR TOTAL
SCORE
0-12
13-20
21-26
27-30
Revisit foundational concepts and practice structured explanations.
Improve production reasoning and failure analysis.
Practice changing constraints and defending trade-offs.
Strong practice performance. Validate it through timed mock interviews.
This is a practice rubric, not a validated predictor of hiring outcomes.
@darpan.decoded •
INTERVIEW TRAPS MASTERFILE
RANGE
0-5
0-5
0-5
0-5
0-5
0-5
PAGE 73

### Slide 19 (19.jpg)
@darpan.decoded
INTERVIEW SERIES
Get the
Full Ebook
COMPLETE INTERVIEW TRAPS GUIDE
Comment " "
for full ebook
in your DM O
Repost it
Follow
@darpan.decoded
for next part
Save it
for your next
interview
9

---


## 16. Common Production Issues Every Developer Should Know {#16-dfxbmdsd_ol}

﻿# Instagram Carousel: DfXBMdsD_Ol
Source: https://www.instagram.com/p/DfXBMdsD_Ol/
Slides: 8

### Slide 01 (01.jpg)
Common Production Issues
Every developer should know

### Slide 02 (02.jpg)
Production Issues
Memory Leaks
1 0+7
Everg developer should know
RuhC fihe after deploy, tkeh crackec every few days'.
In simple words: Memory The app no longer needs buf never frees, so if slowly
fl.Ls up unfil the server crashes.
GC runs, buffhe {oor
keeps rising
time
LÖbg it happens
o Caches fhaf only grow
O Listeners never removed
O Unclosed streams / connections
How to fx it
I Memory limit
Crash!
(ChatOff1emory)
restart
In other words
Like *lever
takih9 out tke
track.
How to spot it
O Hemory climbs, never drops affer GC
O Longer and longer GC pauses
O A restart fixes if, for a while
•./ Take a heap dump; find whaf holds references
Hax size + TTL on every cache
•e/ Close streams, remove listeners
•e/ Soak-fest; alert af —80% memory
Sag this in the interview: "Mehtory that keeps r;cih9 after hteamc a
leak would take a heap duhtp and what 110/dc the referehcec.
echhavi_maheshwari_
Save + follow for more

### Slide 03 (03.jpg)
Production Issues #2 of 7
Connection Pool Exhaustion
Everg developer should know
Cite craw/s'.• "timeout waitih9 far C0hhecti0h froem pool".
In simple words: The app reuses a smaL sef of DB connections. When all are
busy, new requests waif in line, then fail.
Waiting requests
9 waiting...
LÖbg it happens
Pool: S connections
bus
bus
bus
bus
bus
Database
In other words
Like IO tab/ec:
doterc never
leave, 'letu
guectc wait
outcue.
O Connections never released
O Slow queries hold them foo long
O Remote cats inside transactions
How to fx it
How to spot it
O "Timeout waiting for connection"
O Threads stuck waiting for a
connection
O DB looks healthy, requests hang
•./ Always release (fry-with-resources / fnaLy)
•./ Turn on leak defection (e.g. HikariCP)
•e/ Short transactions, no remote calls inside
•e/ Size the pool: instances x pool under DB max
Sag this in the interview: "Connections are held /Üh9er they are
requeeted. I would fix leak' and clow queries f;rct, tkeh reche tke pool."
@ echhavi_maheshwari_
Save + follow for more

### Slide 04 (04.jpg)
Production Issues #3 of 7
Slow Database Queries
Everg developer should know
Jetctaht witk 1,000 rows'. 30 cecohdc witk IO hti//i0h.
In simple words: A query fhaf reads far more dafa than if needs, so if gets
slower as the dafa grows.
No index: reads every row
rows checked = 30 sec
LÖbg it happens
O Hissing index: fuL fable scan
O N+l queries
O SELECT * and deep OFFSET paging
How to fx it
•./ Run EXPLAIN on the slow query
Dith index: jumps to it
3 steps = '0 ms
In other words
Like readih9
tke WAO/e
pk0he book to
fihd Ohe hame.
How to spot it
O p95 latency grows with the dafa
O High DB CPU / disk 1/0
O Same queries in the slow log
Add the right index (mind column order)
•e/ Fix N+l wifhjoins or batching
•e/ Keyset pagination; cache hof reads
Sag this in the interview: 'T would check the claw query /09, run EXPLAIN
to spot a fu// ccam, amd fix tke ihdex before reackih9 for cachih9.
echhavi_maheshwari_
Save + follow for more

### Slide 05 (05.jpg)
Production Issues
Timeouts
Everg developer should know
Ohe clow ca// and tke wko/e cervice kah9C.
In simple words: A timeout is the longest you will waif for another system.
Without one, you can waif forever.
'Dithout a timeout
waiting... waiting... forever
LOitb a 2-second timeout
gives at 2s
"Sorry, try again": a fast answer
LÖhg it happens
O No timeout sef (default can be infinite)
O Connect timeout, buf no read timeout
O Inner fimeouf longer than the outer
one
How to fx it
•./ Connect + read timeouts on every call
•./ Shrink them down the chain: 5s, 3s, Is
•e/ Refurn a fatback or a clear error
•e/ Circuit breaker; alert on timeout rate
In other words
Like Ch
Ao/d forever
btctead of
AAh9ih9 up and
retry;h9.
How to spot it
O Requests hang instead of failing fast
O Threads pile up on one dependency
O Users see spinners, not errors
Sag this in the interview: "Every metwork cat/ heeds' a tihteout, amd
tbneoutc ckrihk as you 90 deeper, co h0body watc (Oh9er thah their
caller. "
@ echhavi_maheshwari_
Save + follow for more

### Slide 06 (06.jpg)
Production Issues #S of 7
Cascading Failures
Everg developer should know
Ohe Chta// service c/owc dowel, tkeh tke whole site ic down.
In simple words: A failure spreads like falling dominoes, because services keep
waiting on each other.
DB slow
Orders
Website
Users
In other words
Like one
brokeh ci9ha/
jammih9 tke
whole City.
One slow service drags down everything that waits on it
LÖbg it happens
O Synchronous calls between services
O No timeouts or circuit breakers
O Shared thread / connection pools
How to fx it
•./ Timeouts + circuit breakers
How to spot it
O One dependency slows, many alert
O Errors spread upstream in minutes
O Healthy services run out of threads
Bulkheads: separate pools per dependency
•e/ Fatbacks: cached or partial dafa
•e/ Load shedding and rate limiting
Sag this in the interview: 'T would ;co/ate fai/vrec tmeovtc, circuit
breakers and bulkheadc, plus fallback' co Ohe clow cervice cahh0t take
down the rect."
echhavi_maheshwari_
Save + follow for more

### Slide 07 (07.jpg)
Production Issues #6 of 7
Thread Pool Exhaustion
Everg developer should know
CPU iC at 10%, yet tke app 'topped recp0hdih9.
In simple words: The server has a fixed number of threads. When all are stuck
waiting, new requests just queue up.
Request queue
revest
revest
revest
revest
revest
revest
Thread pool: 200 threads
API
In other words
Like 5 bahk
c/erkc a//
wait;h9 Oh tke
cahte phÜhe
S, 000 waiting CPV only 10%: threads are waiting, not working
LÖbg it happens
O Threads blocked on a slow downstream
O No timeouts on 1/0
O Unbounded queue hides the problem
How to fx it
How to spot it
O Low CPU buf high latency
O Thread dump: many threads waiting
O Growing queue, 503 / rejected tasks
•./ Thread dump (jsfack): find whaf they waif on
Timeouts on every blocking call
•e/ Bulkhead: separate pool per dependency
•e/ Bound the queue; threads = rate x latency
Sag this in the interview: "Low CPU witk latency threadc are
blocked, hot buy. would take a thread dump, add tihteouts• and isolate
with a bulkhead."
echhavi_maheshwari_
Save + follow for more

### Slide 08 (08.jpg)
Production Issues
Retry Storms
Everg developer should know
A tihl/ blip becohtec an outage: everyoete retried at Ohce.
In simple words: Clients refry failed caus. If au refry together, the extra Trafic
keeps the struggling service down.
Everg lager retries 3 times
3
Client
LÖbg it happens
O Instant refries, no backoff or jitter
O Refries af every layer (3x3x3 = n)
O Ref ing errors fhaf never succeed
How to fx it
•./ Exponential backof + jiffer
9
1 user request
= 27 cans to the DB
27
Database
In other words
Like everyone
redia/ih9 a
bucy ke/p/ihe
at once.
How to spot it
O Traffic spikes right affer a failure
O The downstream never recovers
O Duplicate actions from refries
•./ Hax 2-3 refries, transient errors only
•e/ Refry af one layer only
v/ Refry budget + circuit breaker; idempotency keys
Sag this in the interview: "Capped retr;ec WMA exponential backof and
jitter, at one layer Oh/y, plus a circuit breaker go retriec cahhüt overload a
recoverih9 cerv;ce.
echhavi_maheshwari_
Save + follow for more

---


## 17. Backend Engineering Topics (@iamsaumyaawasthi) {#17-dghg-2-sr02}

﻿# Instagram Carousel: DgHG-2-sR02
Source: https://www.instagram.com/p/DgHG-2-sR02/
Slides: 1

### Slide 01 (01.jpg)
Saumya Awasthi
@iamsaumyaawasthi
If you're a backend engineer,
Please learn .
- SOLID design principles
X.com
- Design patterns: factory, decorator, singleton,
observer
- Databases: SQL, indexing, transactions
- API design: REST, pagination, rate limiting
- Caching
- Idempotency
- Multithreading and concurrency
- Messaging and streaming: Kafka, RabbitMQ
- Security: JWT, OAuth, SSL/TLS
- Scalability: load balancing, replication, sharding

---
