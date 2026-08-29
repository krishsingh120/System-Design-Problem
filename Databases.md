# Database + Distributed Systems Roadmap (Backend/System Design Focused)

> Goal: Strong fundamentals + failure-handling knowledge for backend/system design interviews (fresher/junior level, 2026 standards).

---

## Week 1-2: Core Fundamentals

| Topic | Kya seekhna hai |
|---|---|
| Indexing | B-Tree, Clustered vs Non-clustered, Composite index |
| Normalization | 1NF, 2NF, 3NF, BCNF + Denormalization kab karte hain |
| Query Optimization | EXPLAIN ANALYZE, N+1 problem |
| Keys & Constraints | Primary, Foreign, Unique, Composite key |

## Week 2-3: Transactions (Sabse important for interviews)

| Topic | Kya seekhna hai |
|---|---|
| ACID | Real example ke saath (bank transfer) |
| Isolation Levels | Read Uncommitted, Read Committed, Repeatable Read, Serializable |
| Anomalies | Dirty read, Non-repeatable read, Phantom read, Lost update, Write skew |
| MVCC | Postgres kaise version control karta hai |
| Locking | Pessimistic vs Optimistic locking |
| Deadlocks | Kaise hote hain, kaise prevent karte hain |

## Week 3-4: Replication & Sharding

| Topic | Kya seekhna hai |
|---|---|
| Replication | Leader-Follower, Sync vs Async, Multi-leader |
| Replication Lag | Stale reads problem, solutions |
| Sharding | Hash-based, Range-based, Consistent Hashing |
| Hotspot Problem | Ek shard overload ho jaye to kya karein |

## Week 4-5: Distributed Systems Core

| Topic | Kya seekhna hai |
|---|---|
| CAP Theorem | CP vs AP with real DB examples |
| Consistency Models | Strong, Eventual, Causal consistency |
| Quorum | R + W > N concept (Dynamo-style) |

## Week 5-6: Failure Handling (Yahi differentiator hai)

| Topic | Kya seekhna hai |
|---|---|
| Idempotency | Idempotency keys, payment system example |
| 2PC | Two-Phase Commit, coordinator failure problem |
| Saga Pattern | Choreography vs Orchestration |
| Outbox Pattern | Dual-write problem solve karna |
| Retry + Circuit Breaker | Exponential backoff, jitter |
| Consensus | Raft basics (leader election) |

---

## YouTube Search Terms (Copy-Paste Ready)

**Fundamentals**
- `database indexing explained gaurav sen`
- `B-tree index explained`
- `database normalization 1NF 2NF 3NF explained`
- `SQL query optimization explained interview`

**Transactions (Most Important)**
- `ACID properties database explained`
- `database isolation levels explained interview`
- `dirty read non-repeatable read phantom read explained`
- `MVCC postgres explained`
- `optimistic vs pessimistic locking database`
- `deadlock in database explained`
- `write skew anomaly database`

**Replication & Sharding**
- `database replication explained system design`
- `database sharding explained system design interview`
- `consistent hashing explained system design`
- `replication lag database problem`

**Distributed Systems**
- `CAP theorem explained simply`
- `gaurav sen CAP theorem`
- `eventual consistency vs strong consistency`
- `quorum consensus database explained`

**Failure Handling (Interview Differentiator)**
- `idempotency in system design explained`
- `two phase commit explained`
- `saga pattern microservices explained`
- `outbox pattern explained`
- `circuit breaker pattern system design`
- `raft consensus algorithm explained simply`

**Recommended Channels**
- Gaurav Sen (system design + DB concepts, Hindi-English mix)
- ByteByteGo (animated explanations, English)
- Hussein Nasser (deep DB internals, thoda advanced but bahut acha)
- Success in Tech / Exponent (interview-focused)

---

## Extra Failure-Case Topics (Fresher interviews now ask these too)

1. **Split-brain problem** — jab replication me do nodes khud ko leader samajh lein
2. **Thundering herd problem** — cache expire hote hi sab requests DB pe jaayein
3. **Cache stampede vs Cache-aside vs Write-through** — cache invalidation strategies
4. **Connection pool exhaustion** — jab DB connections khatam ho jaayein high load me
5. **N+1 query problem** — ORM ka common mistake, real interview favorite
6. **Race condition in concurrent updates** — example: 2 users same seat book kar rahe
7. **Distributed lock (Redis Redlock)** — concurrent access prevent karne ka tarika
8. **Database connection timeout vs query timeout** — difference clearly pata hona chahiye

YouTube search: `thundering herd problem explained`, `cache stampede explained`, `distributed lock redis explained`

---

## Final Study Tip

Har topic padhne ke baad khud se ye 2 questions poochho:
1. **Ye problem kyu hoti hai?**
2. **Iska real-world solution kya hai?**

Agar in dono ka answer de pao, to interview me confidently discuss kar paoge — bas yahi expectation hai fresher se ab.