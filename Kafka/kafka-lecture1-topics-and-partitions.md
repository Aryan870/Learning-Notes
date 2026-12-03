# Apache Kafka – Lecture 1: Topics and Partitions

> **Study Notes** · Theory · Architecture · Examples · Interview Preparation

---

## 📑 Table of Contents

1. [What Is a Kafka Topic?](#1-what-is-a-kafka-topic)
2. [What Is a Kafka Partition?](#2-what-is-a-kafka-partition)
3. [Characteristics of Partitions](#3-characteristics-of-partitions)
4. [How Records Are Stored on Disk](#4-how-records-are-stored-on-disk)
5. [How a Producer Publishes to Partitions](#5-how-a-producer-publishes-to-partitions)
6. [Concepts to Remember](#6-concepts-to-remember)
7. [Common Misconceptions](#7-common-misconceptions)
8. [Interview Questions & Answers](#8-interview-questions--answers)
9. [Think Like a Developer: Banking Scenario](#9-think-like-a-developer-banking-scenario)
10. [Try It Yourself: CLI Commands](#10-try-it-yourself-cli-commands)
11. [One-Minute Summary](#11-one-minute-summary)

---

## 🎯 Learning Objectives

- [ ] Explain what a **topic** is and how it organizes records
- [ ] Explain what a **partition** is and why topics have several
- [ ] Define an **offset** and explain why it is only unique **per partition**
- [ ] State Kafka's **ordering guarantee** precisely
- [ ] Describe how records are **stored on disk** as append-only logs
- [ ] Trace how a producer's record lands in a partition and gets an offset

---

## 🗺️ The Big Picture

```mermaid
flowchart LR
    P[Producer] -->|publish to topic| T
    subgraph T["Topic: orders"]
      direction TB
      P0["Partition 0<br/>[0][1][2][3] →"]
      P1["Partition 1<br/>[0][1][2][3][4][5] →"]
    end
    T -->|poll| C[Consumer]
```

![Producers write to topics/partitions on brokers; consumers read from them](images/01-cluster-overview.jpg)

**Hierarchy:** Cluster → Broker → **Topic** → **Partition** → **Record** (identified by **Offset**)

---

## 1. What Is a Kafka Topic?

> A **topic** is a **logical entity** that organizes and stores records (messages). Every topic has a **unique name** within a cluster.

### 🗄️ Database analogy

| Relational Database | Apache Kafka |
|---|---|
| Database | Kafka Cluster |
| Table | **Topic** |
| Row | Record / Message |
| Row identifier (conceptually) | **Offset** |
| Database client | Producer / Consumer |

> ⚠️ The analogy has limits: unlike a table, you **can't update or delete individual rows** in a topic, and you **can't query** it by column. A topic is an append-only stream.

### Example topics in an e-commerce app

| Topic | Purpose |
|---|---|
| `orders` | Order-related events |
| `payments` | Payment events |
| `users` | User-related events |
| `notifications` | Notification events |
| `inventory` | Inventory events |

### How a topic works

```mermaid
sequenceDiagram
    participant P as Producer (Order Service)
    participant K as Kafka (topic: orders)
    participant C as Consumer (Payment Service)
    P->>K: 1–3. Create record, name topic, Kafka stores it
    C->>K: 4. Subscribe to "orders"
    loop 5. Continuous polling
        C->>K: poll()
        K-->>C: 6. New records (if any)
    end
    C->>C: Process records
```

**Example record** published to `orders`:

```json
{
  "orderId": 101,
  "customerId": 501,
  "amount": 2500,
  "status": "CREATED"
}
```

The **Payment Service** consumes it and starts payment processing.

### ❓ Does Kafka delete a message after it's consumed?

> **No.** Records stay until the **retention policy** removes them (by time, e.g. 7 days by default, or by size).

This allows:
- ✅ Multiple consumers to read the **same** event
- ✅ Consumers to read **independently**
- ✅ **Replay** of previously published records
- ✅ **New** consumers to process **historical** records (if still retained)

---

## 2. What Is a Kafka Partition?

> A **partition** is the **actual unit a topic is divided into**. Records are physically stored **inside partitions**.

A topic can have **one** or **many** partitions. Multiple partitions are common because they enable **scalability** and **parallel consumption**.

![Topic with 3 partitions, each with its own offsets](images/02-topic-partitions.jpg)

**Example – topic `orders` with 2 partitions**

```
Topic: orders
┌──────────────────────────────────────────┐
│ Partition 0 │ [0] [1] [2] [3]  → append  │
│ Partition 1 │ [0] [1] [2] [3]  → append  │
└──────────────────────────────────────────┘
   Each partition has its OWN offset sequence
```

### Why multiple partitions?

**Scalability and parallel processing.**

Within one **consumer group**, a partition is read by **only one consumer at a time**. More partitions → more consumers in the group can work in parallel.

| Partitions | Max parallel consumers in one group |
|:---:|:---:|
| 1 | 1 |
| 2 | 2 |
| 3 | 3 |
| 5 | 5 |

```mermaid
flowchart LR
    subgraph Topic["Topic: orders (3 partitions)"]
      P0[Partition 0]
      P1[Partition 1]
      P2[Partition 2]
    end
    subgraph G["Consumer Group: payment-service"]
      C1[Consumer 1]
      C2[Consumer 2]
      C3[Consumer 3]
    end
    P0 --> C1
    P1 --> C2
    P2 --> C3
```

> 💡 If a group has **more consumers than partitions**, the extra consumers sit **idle**. Partition count caps your parallelism. *(Consumer groups are covered in detail in a later lecture.)*

> 💡 Partitions are also **spread across brokers**, so a topic's data and load aren't limited to one machine.

---

## 3. Characteristics of Partitions

### 3.1 An ordered, immutable sequence of records

- Records are **appended** to the end
- Each record has a **fixed position**
- Existing records **cannot be modified** in place
- **Order is preserved** within the partition

```
Partition 0 – orders
 Offset 0 → Order Created
 Offset 1 → Payment Initiated
 Offset 2 → Payment Completed
 Offset 3 → Order Shipped
 ───────────────────────────► order preserved, consumer reads in this order
```

### 3.2 What is an offset?

> An **offset** is a **position identifier** for a record **within a specific partition**. Kafka assigns it when the record is written.

| Partition | Offset | Record |
|:---:|:---:|---|
| 0 | 0 | Order Created |
| 0 | 1 | Payment Initiated |
| 0 | 2 | Payment Completed |
| 0 | 3 | Order Shipped |
| 1 | 0 | User Registered |
| 1 | 1 | User Updated |
| 1 | 2 | User Deleted |

🔍 **Notice:** both partitions start at **0**, because each partition keeps its **own independent** offset sequence.

> 🔑 An offset is **not** unique across a topic. A record's position is uniquely identified by **(topic, partition, offset)**, e.g. `orders-0 @ 3`.

### 3.3 Offsets only increase

Each new record gets the **next** offset.

| Before | | After publishing D | |
|:---:|---|:---:|---|
| **Offset** | **Record** | **Offset** | **Record** |
| 0 | A | 0 | A |
| 1 | B | 1 | B |
| 2 | C | 2 | C |
| | | **3** | **D** ← new |

> Offsets are **never reused**. Even after old records are deleted by retention, new records keep counting upward.

### 3.4 Ordering guarantee ⭐

> **Kafka guarantees ordering within a partition, NOT across partitions of a topic.**

```
Partition 0:  A → B → C     ✅ ordered
Partition 1:  D → E → F     ✅ ordered
Across both:  A, D, B, E…?  ❌ no guaranteed global order
```

**Need records processed in order?** Make sure they go to the **same partition**, by giving them the **same record key**.

```mermaid
flowchart LR
    R1["txn (key=ACC-101)"] --> H{"hash(key) % partitions"}
    R2["txn (key=ACC-101)"] --> H
    R3["txn (key=ACC-202)"] --> H
    H -->|ACC-101| P1[Partition 1]
    H -->|ACC-202| P2[Partition 2]
```

*Example:* bank transactions keyed by **accountId** → all transactions for one account land in one partition → their order is preserved.

> ⚠️ This only holds while the **partition count stays the same**. Adding partitions later changes `hash(key) % partitions`, so a key may start going to a different partition.

---

## 4. How Records Are Stored on Disk

Kafka stores records in **log files** on the broker's filesystem. **Each partition has its own log**, similar to a database transaction log where operations are recorded sequentially.

```
/kafka-logs/
├── orders-0/                         ← Partition 0
│   ├── 00000000000000000000.log      ← records (segment)
│   ├── 00000000000000000000.index    ← offset → file position
│   └── 00000000000000000000.timeindex← timestamp → offset
└── orders-1/                         ← Partition 1
    ├── 00000000000000000000.log
    ├── 00000000000000000000.index
    └── 00000000000000000000.timeindex
```

- Folder name = `<topic>-<partition>`
- A partition's log is split into **segments** (separate files)
- The segment file name is the **first (base) offset** stored in it, padded to 20 digits
- Only the **last (active) segment** receives new writes; older segments are closed and eventually deleted by retention

![Log segments: inactive segments and one active segment receiving the next write](images/03-log-segments.jpg)

> 💡 This is why Kafka is called a **distributed, log-based** system. Sequential appends to disk are very fast, which is a key reason for Kafka's high throughput. *(Commit-log internals are covered in a later lecture.)*

---

## 5. How a Producer Publishes to Partitions

A producer publishes to a **topic**; each record is then assigned to **one partition** of that topic.

### How is the partition chosen?

| Situation | Partition chosen by |
|---|---|
| Partition specified explicitly | That partition |
| **Key** provided | `hash(key) % numPartitions` → same key, same partition |
| **No key** | Default partitioner spreads records across partitions (modern Kafka batches them "stickily" to one partition at a time rather than strict round-robin) |
| Custom partitioner | Your own logic |

> ℹ️ The 3-partition diagram above shows a simple round-robin spread (msg0 → P0, msg1 → P1 …). That's a useful mental model, but the real default for keyless records is the **sticky** behaviour described in the table.

### Worked example – topic `orders`, 2 partitions

**Initial state**

```
Partition 0: [0][1][2][3]
Partition 1: [0][1][2][3][4][5]
```

**Step 1** – Producer sends **Record A** → Partition 0. Last offset is 3 → A gets **offset 4**.

```
Partition 0: [0][1][2][3][4:A]   ← new
```

**Step 2** – Producer sends **Record B** → Partition 1. Last offset is 5 → B gets **offset 6**.

```
Partition 1: [0][1][2][3][4][5][6:B]   ← new
```

**Step 3** – Every new record follows the same loop:

```mermaid
flowchart LR
    A[Producer sends record] --> B[Choose partition]
    B --> C[Append to partition log]
    C --> D[Assign next offset]
    D --> A
```

> 🔑 Note that A and B got **different** offsets (4 and 6) only because their partitions were at different lengths. Offsets say nothing about order **between** partitions.

---

## 6. Concepts to Remember

| Concept | Explanation |
|---|---|
| **Topic** | Logical container for records |
| **Partition** | Physical subdivision of a topic |
| **Record** | Individual message (key, value, timestamp, headers) |
| **Offset** | Position of a record within a partition |
| **Producer** | Publishes records |
| **Consumer** | Polls and retrieves records |
| **Retention** | How long records are kept |
| **Ordering** | Guaranteed **within** a partition only |
| **Immutability** | Records can't be modified in place |
| **Scalability** | More partitions → more parallel consumption |

---

## 7. Common Misconceptions

| ❌ Myth | ✅ Reality |
|---|---|
| Offsets are unique across the topic | Unique only **within a partition** |
| Kafka orders all messages in a topic | Only **within each partition** |
| Consuming a record deletes it | It stays until **retention** expires |
| More consumers always = more speed | Capped by **partition count**; extras sit idle |
| You can update a record | Records are **immutable**; append a new event |
| Adding partitions later is harmless | It can **remap keys** and break per-key ordering |

---

## 8. Interview Questions & Answers

Try answering first, then expand.

<details><summary><b>Q1. What is a Kafka topic?</b></summary>

A logical entity used to organize and store records. Producers publish to topics; consumers subscribe to topics to read them.
</details>

<details><summary><b>Q2. What is a Kafka partition?</b></summary>

A subdivision of a topic where records are stored as an ordered, immutable, append-only sequence.
</details>

<details><summary><b>Q3. Why does Kafka use partitions?</b></summary>

- Horizontal scalability
- Parallel processing
- Higher consumer throughput
- Data distributed across brokers
</details>

<details><summary><b>Q4. What is an offset?</b></summary>

A position identifier assigned to each record within a partition. Consumers use offsets to track their reading progress.
</details>

<details><summary><b>Q5. Are offsets unique across a topic?</b></summary>

No. Each partition has its own sequence. Partition 0 and Partition 1 can both have offset 5. A record is uniquely located by (topic, partition, offset).
</details>

<details><summary><b>Q6. Does Kafka guarantee message ordering?</b></summary>

Within a partition, yes. Across partitions of a topic, no.
</details>

<details><summary><b>Q7. What happens when a consumer reads a message?</b></summary>

Nothing happens to the message. It isn't deleted; it remains available until the retention policy removes it.
</details>

<details><summary><b>Q8. Can you modify an existing Kafka message?</b></summary>

No. Records are immutable. Changes are represented by appending new records.
</details>

<details><summary><b>Q9. Can a topic have multiple partitions?</b></summary>

Yes, one or many. Multiple partitions enable parallel consumption and scalability.
</details>

<details><summary><b>Q10. How do you keep ordering for one customer's records?</b></summary>

Use the customer ID as the record key. Records with the same key go to the same partition (while the partition count is unchanged), so their order is preserved.
</details>

### 🧩 Bonus questions

<details><summary><b>B1. A topic has 4 partitions and a consumer group has 6 consumers. What happens?</b></summary>

4 consumers each get one partition; 2 sit idle (useful only as standbys).
</details>

<details><summary><b>B2. Why can adding partitions break ordering?</b></summary>

The key-to-partition mapping is `hash(key) % numPartitions`. Changing the partition count sends some keys to new partitions, so newer records for a key may be in a different partition from older ones.
</details>

<details><summary><b>B3. Why is writing to Kafka fast even though it writes to disk?</b></summary>

Writes are sequential appends to the end of a log segment, which disks and the OS page cache handle very efficiently, unlike random writes.
</details>

<details><summary><b>B4. What does the file name <code>00000000000000200000.log</code> tell you?</b></summary>

It's a log segment whose first (base) offset is 200000.
</details>

---

## 9. Think Like a Developer: Banking Scenario

A customer makes three transactions:

```
Transaction 1: Deposit  ₹5,000
Transaction 2: Withdraw ₹2,000
Transaction 3: Deposit  ₹3,000
```

**Questions**
1. What should the topic be called?
2. How many partitions?
3. What should the message key be?
4. Why must one account's transactions go to the same partition?
5. What happens to offsets as new transactions arrive?

<details><summary><b>Suggested answers</b></summary>

1. **`bank-transactions`** — a clear name for the event type.
2. **Several** (e.g. 3–6 to start), sized to the parallelism you expect, since partition count caps how many consumers in a group can work at once. Choose generously up front, because adding partitions later remaps keys.
3. **`accountId`** — so every transaction for an account hashes to the same partition.
4. **Ordering matters.** If the withdrawal were processed before the first deposit, the balance check could fail wrongly. Same partition → strict order.
5. Each new transaction is **appended** and gets the **next offset** in its partition; offsets keep increasing and are never reused.

```
Partition 2 (accountId = ACC-101):
  offset 7 → Deposit  ₹5,000
  offset 8 → Withdraw ₹2,000
  offset 9 → Deposit  ₹3,000
```
</details>

---

## 10. Try It Yourself: CLI Commands

Run these against a local broker (`localhost:9092`) to see topics, partitions and offsets in action.

```bash
# Create a topic with 3 partitions
kafka-topics.sh --bootstrap-server localhost:9092 \
  --create --topic orders --partitions 3 --replication-factor 1

# Describe it: see partitions, leaders, replicas
kafka-topics.sh --bootstrap-server localhost:9092 --describe --topic orders

# Produce keyed messages (format key:value)
kafka-console-producer.sh --bootstrap-server localhost:9092 --topic orders \
  --property parse.key=true --property key.separator=:
# > ACC-101:deposit 5000
# > ACC-101:withdraw 2000
# > ACC-202:deposit 700

# Consume from the beginning, printing partition, offset and key
kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic orders \
  --from-beginning \
  --property print.partition=true --property print.offset=true --property print.key=true
```

**What to look for:** all `ACC-101` records share one partition, in order; offsets restart from 0 in each partition.

---

## 11. One-Minute Summary

| | |
|---|---|
| **Topic** | Logical container for messages |
| **Partition** | Actual subdivision where records are stored |
| **Record** | Individual message |
| **Offset** | Position of a record within a partition |
| **Producer** | Writes records |
| **Consumer** | Reads records (by polling) |
| **More partitions** | Better parallelism and scalability |
| **Ordering** | Guaranteed within a partition only |
| **Records** | Immutable; kept per retention policy |
| **Storage** | Append-only partition logs, split into segments |

---

### ⏭️ Next Lecture

**Lecture 2 – Setting Up a ZooKeeper and Kafka Broker Locally:** moving from theory to a running local environment.

> ℹ️ The course uses ZooKeeper, but Kafka 4.x runs only in **KRaft** mode with no ZooKeeper. If you install a current Kafka release, follow the KRaft quickstart in the [Apache Kafka docs](https://kafka.apache.org/documentation/#quickstart), or use a Kafka 3.x release to follow the course exactly.
