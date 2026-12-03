# Apache Kafka – Lecture 6: Consumer Groups

> **Study Notes** · Course progress: **6 of 12** · Concepts · CLI practice · Modern Kafka 4.x · Interview prep

---

## 📑 Table of Contents

1. [What Is a Consumer Group?](#1-what-is-a-consumer-group)
2. [Scaling Consumption: 1 → 2 → 4 Consumers](#2-scaling-consumption-1--2--4-consumers)
3. [When Consumers Outnumber Partitions](#3-when-consumers-outnumber-partitions)
4. [Multiple Applications on the Same Topic](#4-multiple-applications-on-the-same-topic)
5. [Group Coordinator: Who Manages Groups](#5-group-coordinator-who-manages-groups)
6. [Rebalancing](#6-rebalancing)
7. [How Partitions Get Assigned](#7-how-partitions-get-assigned)
8. [CLI: Working with Consumer Groups](#8-cli-working-with-consumer-groups)
9. [Hands-on: Complete Practical](#9-hands-on-complete-practical)
10. [Modern Kafka: The New Group Protocol and Share Groups](#10-modern-kafka-the-new-group-protocol-and-share-groups)
11. [Course vs Modern Commands](#11-course-vs-modern-commands)
12. [Troubleshooting](#12-troubleshooting)
13. [Interview Questions & Answers](#13-interview-questions--answers)
14. [Hands-on Checklist](#14-hands-on-checklist)
15. [Quick Revision](#15-quick-revision)

---

## 🎯 Learning Objectives

- [ ] Define a **consumer group**
- [ ] Explain how a group **splits partitions** among its members
- [ ] Explain why **partition count caps** useful consumers in a group
- [ ] Use **different Group IDs** so several applications each get every message
- [ ] Describe the **Group Coordinator** and **rebalancing**
- [ ] List and describe groups, and start consumers with a chosen Group ID

---

## 1. What Is a Consumer Group?

> A **consumer group** is a set of consumer instances that **share the work** of reading a topic. Consumers with the **same Group ID** belong together.

Two rules define everything in this lecture:

| Rule | Meaning |
|---|---|
| **Within a group: share** | Each partition goes to **exactly one** consumer in the group. Each record is processed **once per group**. |
| **Across groups: copy** | Every group gets **all** records, independently, with its own offsets (Lecture 5). |

```mermaid
flowchart LR
    subgraph T["Topic: test-topic"]
      P0[P0]
      P1[P1]
      P2[P2]
      P3[P3]
    end
    subgraph G1["Group: group-1 (shares the work)"]
      C1[Consumer 1]
      C2[Consumer 2]
    end
    subgraph G2["Group: group-2 (gets its own copy)"]
      D1[Consumer 1]
    end
    P0 --> C1
    P1 --> C1
    P2 --> C2
    P3 --> C2
    P0 & P1 & P2 & P3 --> D1
```

> 💡 **Analogy:** a topic is a pile of mail sorted into 4 bags (partitions). A **team** (group) splits the bags between its members, and no bag is handled by two members. A **second team** gets photocopies of all 4 bags and splits them its own way.

---

## 2. Scaling Consumption: 1 → 2 → 4 Consumers

**The problem:** one consumer polls and processes records one batch at a time. If producers write faster than it can process, **lag** grows (Lecture 5).

**The fix:** add more consumers with the **same Group ID**. Kafka spreads the partitions across them.

### Scenario 1: one consumer

```
group-1
└── Consumer 1 ← P0, P1, P2, P3      (does all the work)
```

### Scenario 2: two consumers

```
group-1
├── Consumer 1 ← P0, P1
└── Consumer 2 ← P2, P3              (2× parallelism)
```

### Scenario 3: four consumers

```
group-1
├── Consumer 1 ← P0
├── Consumer 2 ← P1
├── Consumer 3 ← P2
└── Consumer 4 ← P3                  (max parallelism for 4 partitions)
```

> 🔑 **Key takeaway:** add consumers to scale, **as long as there are enough partitions**.

---

## 3. When Consumers Outnumber Partitions

4 partitions, 5 consumers in one group:

```
group-1
├── Consumer 1 ← P0
├── Consumer 2 ← P1
├── Consumer 3 ← P2
├── Consumer 4 ← P3
└── Consumer 5 ← (idle 💤)
```

A partition can't be split between two members of the same group, so **consumer 5 has nothing to do**.

$$
\text{Active consumers} = \min(P, C) \qquad \text{Idle consumers} = \max(0,\ C - P)
$$

| Partitions (P) | Consumers (C) | Active | Idle |
|:---:|:---:|:---:|:---:|
| 4 | 1 | 1 | 0 |
| 4 | 2 | 2 | 0 |
| 4 | 3 | 3 | 0 *(one consumer gets 2 partitions)* |
| 4 | 4 | 4 | 0 |
| 4 | 5 | 4 | 1 |
| 4 | 8 | 4 | 4 |

> 💡 An idle consumer isn't completely useless: it's a **hot standby**. If an active consumer dies, the idle one takes over its partitions in the next rebalance.

> 📐 **Design tip:** choose the partition count based on the **maximum parallelism you'll ever need**. Partitions can be added later, but that remaps keys (Lecture 4).

---

## 4. Multiple Applications on the Same Topic

Two applications both need **every** order event:

- **Application A:** updates the order database (4 instances)
- **Application B:** generates analytics (2 instances)

**Solution:** give each application its **own Group ID**.

```mermaid
flowchart TB
    subgraph T["Topic: orders (4 partitions)"]
      P0[P0]
      P1[P1]
      P2[P2]
      P3[P3]
    end
    subgraph A["App A · group-1 · 4 instances"]
      A1[A1]
      A2[A2]
      A3[A3]
      A4[A4]
    end
    subgraph B["App B · group-2 · 2 instances"]
      B1[B1]
      B2[B2]
    end
    P0 --> A1
    P1 --> A2
    P2 --> A3
    P3 --> A4
    P0 --> B1
    P1 --> B1
    P2 --> B2
    P3 --> B2
```

- Each group receives **all** records
- Each group splits partitions **among its own members**
- Each group has **its own offsets** and **its own lag**
- Each application scales **independently** (4 vs 2 instances)

> ⚠️ **Common mistake:** if App A and App B accidentally share a Group ID, Kafka treats all 6 instances as **one** group. Each record then reaches **only one** of the two apps, so analytics silently misses about half the orders.

> 💡 **Naming convention:** name groups after the **application**, e.g. `order-service`, `analytics-service`. Every instance of one app uses the same ID.

---

## 5. Group Coordinator: Who Manages Groups

The **broker** manages consumer groups. For each group, one broker acts as its **Group Coordinator**.

**Which broker?** The leader of the `__consumer_offsets` partition that stores that group's offsets (`hash(group.id) % 50`, Lecture 5). Different groups usually get **different** coordinators, which spreads the load across brokers.

| The coordinator… | Details |
|---|---|
| Tracks **membership** | Who joined, who left, who stopped responding |
| Receives **heartbeats** | Consumers send regular "I'm alive" signals |
| Triggers **rebalances** | When membership or subscriptions change |
| Stores **committed offsets** | Writes them to `__consumer_offsets` |

```mermaid
sequenceDiagram
    participant C as Consumer (group-1)
    participant B as Any broker
    participant GC as Group Coordinator
    C->>B: Which broker coordinates group-1?
    B-->>C: Broker X
    C->>GC: Join group-1
    GC-->>C: You get partitions P0, P1
    loop While running
        C->>GC: Heartbeat
        C->>GC: Commit offsets
    end
```

> ℹ️ The coordinator is a **broker role**, not a separate server. With one local broker, that broker coordinates every group. In the course's ZooKeeper era, ZooKeeper managed **brokers**, while groups were already coordinated by brokers.

---

## 6. Rebalancing

> A **rebalance** redistributes partitions among a group's members.

### What triggers one

| Trigger | Example |
|---|---|
| A consumer **joins** | You start a 3rd instance |
| A consumer **leaves cleanly** | Ctrl+C / app shutdown → immediate |
| A consumer is **considered dead** | No heartbeat within `session.timeout.ms` (45 s default) |
| A consumer is **too slow** | Doesn't call `poll()` within `max.poll.interval.ms` (5 min default) |
| Topic **partition count changes** | `kafka-topics.sh --alter --partitions 6` |
| Subscription changes | Consumer subscribes to a new topic |

### Example: adding a 3rd consumer

```
Before (2 consumers)          After (3 consumers)
Consumer 1 ← P0, P1           Consumer 1 ← P0, P1
Consumer 2 ← P2, P3    ──►    Consumer 2 ← P2
                              Consumer 3 ← P3
```

### Why rebalances matter

- In the **classic "eager" protocol**, every member **stops consuming** until reassignment finishes ("stop-the-world").
- Records processed but **not yet committed** before the rebalance may be **re-delivered** to the new owner, which is another reason for idempotent processing (Lecture 5).
- Newer protocols reduce this disruption (see §10).

> 💡 **Kill vs Ctrl+C:** Ctrl+C sends a "leave group" message, so the rebalance happens right away. Force-killing (`kill -9`) means the coordinator waits up to `session.timeout.ms` before reassigning that consumer's partitions, and those partitions **aren't consumed** in the meantime.

---

## 7. How Partitions Get Assigned

The lecture shows C1 ← P0, P1 and C2 ← P2, P3. That comes from the **Range** strategy, one of several:

| Strategy | How it splits | 4 partitions, 3 consumers |
|---|---|---|
| **Range** | Consecutive blocks per topic | C1: P0, P1 · C2: P2 · C3: P3 |
| **RoundRobin** | Deals partitions one by one | C1: P0, P3 · C2: P1 · C3: P2 |
| **Sticky** | Balanced, and keeps previous assignments where possible | Minimizes partitions moving |
| **CooperativeSticky** | Sticky + **incremental** rebalances (no stop-the-world) | Only moved partitions pause |

- Set in the client with `partition.assignment.strategy` (classic protocol).
- The Java consumer's default list is `[RangeAssignor, CooperativeStickyAssignor]`, so Range is used unless every member supports cooperative.
- **Exact assignments can vary**: who joined first, the strategy and timing all affect it. What's guaranteed is that **no partition is shared within a group**.

---

## 8. CLI: Working with Consumer Groups

### 8.1 List groups

```bash
# 📼 Course
./kafka-consumer-groups.sh --bootstrap-server localhost:1992 --list
# ✅ Modern
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --list
```

```
console-consumer-72239
console-consumer-19595
group-1
```

### 8.2 Consumer without `--group` → random group

```bash
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic test-topic
```

- Each run gets a **new** generated ID, e.g. `console-consumer-72239`
- Two such consumers are in **different groups**, so **both** see **every** message
- Offsets aren't reused across runs

> ⚠️ Generated groups are fine for quick tests. Use an explicit `--group` whenever you want **shared work** or **resumable offsets**.

### 8.3 Consumer with a fixed Group ID

```bash
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 \
  --topic test-topic --group group-1
```

Run the **same command** in a second terminal → both are members of `group-1` and **split** the partitions.

### 8.4 Describe a group (offsets, assignments, members)

```bash
# Offsets and lag per partition, plus which consumer owns it
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group group-1

# Members and how many partitions each has
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group group-1 --members

# Members with their exact partitions
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group group-1 --members --verbose

# Group state (Stable, PreparingRebalance, Empty, …) and coordinator
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group group-1 --state
```

Illustrative `--describe` output (2 members):

```
GROUP    TOPIC       PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG  CONSUMER-ID          HOST        CLIENT-ID
group-1  test-topic  0          2               2               0    console-consumer-a1  /127.0.0.1  console-consumer
group-1  test-topic  1          2               2               0    console-consumer-a1  /127.0.0.1  console-consumer
group-1  test-topic  2          2               2               0    console-consumer-b7  /127.0.0.1  console-consumer
group-1  test-topic  3          2               2               0    console-consumer-b7  /127.0.0.1  console-consumer
```

Two distinct `CONSUMER-ID`s, each owning two partitions.

| State | Meaning |
|---|---|
| `Stable` | Members have assignments and are consuming |
| `PreparingRebalance` / `CompletingRebalance` | Rebalance in progress |
| `Empty` | Group exists (offsets saved) but has no active members |
| `Dead` | Group has no members and no offsets |

### 8.5 Delete a group (must be empty)

```bash
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --delete --group group-1
```

---

## 9. Hands-on: Complete Practical

*Kafka 4.4 in KRaft mode on `localhost:9092`. On the course setup, use port `1992` and `--property` instead of `--reader-property` / `--formatter-property`.*

### ⚠️ Why the lecture's demo might not work as shown

The lecture sends 4 **keyless** messages and each consumer prints two. On modern Kafka, keyless messages typed by hand usually **all land in one partition** (the sticky partitioner, Lectures 3–4). Then **only one consumer prints anything**, and the group looks broken even though it's working.

**Fix:** send messages **with keys** chosen to cover every partition. With 4 partitions, Kafka's default hash sends these keys to:

| Key | A | B | C | D | E | F | G | H |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Partition** | 2 | 0 | 0 | 1 | 1 | 2 | 3 | 3 |

*(Computed with Kafka's murmur2 partitioner. Exactly 2 keys per partition.)*

### Step 1 – Create the topic

```bash
bin/kafka-topics.sh --create --topic consumer-group-demo \
  --bootstrap-server localhost:9092 --partitions 4 --replication-factor 1
```

### Step 2 – Start two consumers in the same group (Terminals 1 and 2)

```bash
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 \
  --topic consumer-group-demo --group demo-group \
  --formatter-property print.key=true \
  --formatter-property print.partition=true
```

### Step 3 – Produce keyed messages (Terminal 3)

```bash
bin/kafka-console-producer.sh --bootstrap-server localhost:9092 \
  --topic consumer-group-demo \
  --reader-property parse.key=true --reader-property key.separator=:
>A:Message 1
>B:Message 2
>C:Message 3
>D:Message 4
>E:Message 5
>F:Message 6
>G:Message 7
>H:Message 8
```

**Expected** (with Range assignment C1 ← P0, P1 and C2 ← P2, P3; which terminal gets which half may swap):

| Consumer | Partitions | Prints |
|---|---|---|
| Terminal 1 | P0, P1 | B, C, D, E (Messages 2–5) |
| Terminal 2 | P2, P3 | A, F, G, H (Messages 1, 6, 7, 8) |

✅ **8 messages, each printed exactly once** across the group.

### Step 4 – Inspect the group (Terminal 4)

```bash
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --describe --group demo-group --members --verbose
```

### Step 5 – Add a third consumer → rebalance

Start the Step 2 command in another terminal, then describe again: partitions are now split **2-1-1**. Produce `A`–`H` again and see three consumers sharing them.

### Step 6 – Remove a consumer

Ctrl+C one consumer and describe again: its partitions move to the survivors almost immediately.

### Step 7 – Add a second group

```bash
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 \
  --topic consumer-group-demo --group analytics-group --from-beginning
```

This single consumer prints **all** messages, while `demo-group` keeps sharing its copy.

### Step 8 – Five consumers, four partitions

Run five consumers in `demo-group`, then `--describe --members`. One member shows **`#PARTITIONS 0`**: that's the idle consumer.

---

## 10. Modern Kafka: The New Group Protocol and Share Groups

### The new consumer group protocol (KIP-848)

Kafka 4.0 made a **next-generation rebalance protocol** generally available:

| | Classic protocol | New protocol (`consumer`) |
|---|---|---|
| Who computes the assignment | One consumer (the "group leader") | The **broker** (group coordinator) |
| Rebalance style | Eager stop-the-world, or cooperative with extra round trips | **Incremental**: only affected partitions move, others keep consuming |
| Config | `partition.assignment.strategy` (client) | `group.remote.assignor` (e.g. `uniform`, `range`) |
| Enable | Default for clients | Set `group.protocol=consumer` on the consumer |

```bash
# Try it with the console consumer (Kafka 4.2+ option name)
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 \
  --topic consumer-group-demo --group new-protocol-group \
  --command-property group.protocol=consumer
```

*(On older 4.x releases the option is `--consumer-property` instead of `--command-property`.)*

> 💡 The concepts in this lecture (one partition per member, min(P, C), separate groups get separate copies) are the **same** under both protocols. Only the rebalance mechanics change.

### Share groups ("queues for Kafka")

Newer Kafka 4.x releases add **share groups**: a different kind of group where **several consumers can read from the same partition**, with each record acknowledged individually, like a traditional queue.

| | Consumer group | Share group |
|---|---|---|
| Consumers per partition | Max **1** per group | **Many** |
| Max useful consumers | Limited by partition count | Not limited by partition count |
| Ordering | Preserved per partition | **Not** guaranteed |
| Tracking | Offsets | Per-record acknowledgment |
| CLI | `kafka-console-consumer.sh` | `kafka-console-share-consumer.sh` |

Use them when you need to scale workers beyond the partition count and don't need ordering. *(Outside this course's scope; check your Kafka version's docs before using.)*

---

## 11. Course vs Modern Commands

| Operation | Course version | Modern Kafka 4.x |
|---|---|---|
| List groups | `--bootstrap-server localhost:1992 --list` | `--bootstrap-server localhost:9092 --list` |
| Join a group | `--group group-1` | `--group group-1` |
| Describe group | `--describe --group group-1` | same, plus `--members`, `--verbose`, `--state` |
| Consumer settings | `--consumer-property` | `--command-property` (4.2+) |
| Display options | `--property print.key=true` | `--formatter-property print.key=true` (4.2+) |
| Rebalance protocol | Classic | Classic (default) or new `consumer` protocol |
| Coordination | Broker as coordinator; ZooKeeper for brokers | Broker as coordinator; KRaft for metadata |

> ✅ Consumer group commands barely changed. The main differences are the **port** and the newer **option names**.

---

## 12. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Only **one** consumer in the group prints anything | Keyless messages all landed in one partition (sticky partitioner) | Send keyed messages (A–H table in §9) |
| **Both** consumers print **every** message | They're in different groups (no `--group`, or a typo) | Use the exact same `--group` value |
| A new consumer gets **nothing** | More consumers than partitions → it's idle | Expected; check `--members` |
| Long pause after killing a consumer | Waiting for `session.timeout.ms` (45 s) | Stop with Ctrl+C for a clean leave |
| Repeated rebalances / *"CommitFailedException"* | Processing slower than `max.poll.interval.ms` | Process faster, lower `max.poll.records`, or raise the interval |
| `--delete` fails: group not empty | Members still running | Stop all members first |
| `--command-property` not recognized | Kafka older than 4.2 | Use `--consumer-property` |

---

## 13. Interview Questions & Answers

<details><summary><b>Q1. What is a consumer group?</b></summary>

A set of consumers sharing one Group ID that together consume a topic, with each partition assigned to exactly one member.
</details>

<details><summary><b>Q2. Why use consumer groups?</b></summary>

To scale consumption horizontally (more members = more parallelism, up to the partition count), to get automatic failover, and to let different applications consume the same data independently.
</details>

<details><summary><b>Q3. Two consumers, same Group ID?</b></summary>

They're in the same group and split the partitions, so each record goes to only one of them.
</details>

<details><summary><b>Q4. Two consumers, different Group IDs?</b></summary>

Each group independently receives every record, with its own offsets.
</details>

<details><summary><b>Q5. Can two consumers in the same group read the same partition at once?</b></summary>

Not in a normal consumer group: a partition has at most one owner per group. (Share groups are the exception.)
</details>

<details><summary><b>Q6. What if consumers outnumber partitions?</b></summary>

The extra consumers sit idle as standbys. Active consumers = min(partitions, consumers).
</details>

<details><summary><b>Q7. Can one consumer read several partitions?</b></summary>

Yes. With fewer consumers than partitions, some consumers own multiple partitions.
</details>

<details><summary><b>Q8. What is the Group Coordinator?</b></summary>

The broker responsible for a group: it tracks membership via heartbeats, triggers rebalances and stores committed offsets. It's the leader of the group's <code>__consumer_offsets</code> partition.
</details>

<details><summary><b>Q9. What is a rebalance, and what triggers it?</b></summary>

Redistribution of partitions among group members. Triggers: a member joins or leaves, a member misses heartbeats or exceeds <code>max.poll.interval.ms</code>, partition count changes, or subscriptions change.
</details>

<details><summary><b>Q10. How do you list groups and set a Group ID?</b></summary>

<code>kafka-consumer-groups.sh --bootstrap-server … --list</code>, and <code>--group name</code> on the console consumer (<code>group.id</code> in code).
</details>

### 🧩 Bonus questions

<details><summary><b>B1. Why can't you just add 20 consumers to speed up a 4-partition topic?</b></summary>

Only 4 can be active; 16 sit idle. To scale further, increase partitions (accepting key remapping), make processing faster, or use a share group if ordering doesn't matter.
</details>

<details><summary><b>B2. Difference between <code>session.timeout.ms</code> and <code>max.poll.interval.ms</code>?</b></summary>

<code>session.timeout.ms</code> detects a dead consumer process (no heartbeats, sent by a background thread). <code>max.poll.interval.ms</code> detects a live but stuck consumer (not calling <code>poll()</code> often enough). Either removes the member and triggers a rebalance.
</details>

<details><summary><b>B3. Eager vs cooperative rebalancing?</b></summary>

Eager: all members give up all partitions, then get new ones, so everyone pauses. Cooperative/incremental: only partitions that actually move are revoked, so the rest keep processing. The KIP-848 protocol in Kafka 4.x makes incremental rebalancing broker-driven.
</details>

<details><summary><b>B4. A team's analytics dashboard shows exactly half of all orders. What's a likely cause?</b></summary>

The analytics service shares a Group ID with another service, so the two split the partitions instead of each receiving everything.
</details>

<details><summary><b>B5. Can duplicates happen during a rebalance?</b></summary>

Yes. If a consumer processed records but hadn't committed before losing the partition, the new owner resumes from the last committed offset and processes those records again. Commit regularly and keep processing idempotent.
</details>

---

## 14. Hands-on Checklist

- [ ] Create a topic with **4** partitions
- [ ] Start consumer 1 with `--group demo-group`
- [ ] Start consumer 2 with the **same** group
- [ ] Produce keyed messages **A–H** and see each printed **once**, split between the two
- [ ] List groups with `kafka-consumer-groups.sh --list`
- [ ] Describe `demo-group` with `--members --verbose` and identify each member's partitions
- [ ] Start a **third** consumer and observe the rebalance (2-1-1)
- [ ] Ctrl+C one consumer and watch its partitions move
- [ ] Start a consumer in a **different** group and see it get **all** messages
- [ ] Run **five** consumers on four partitions and find the idle one (`#PARTITIONS 0`)
- [ ] **Bonus:** run a consumer with `group.protocol=consumer` and compare rebalance speed

---

## 15. Quick Revision

1. A **consumer group** = consumers sharing a Group ID that **split** a topic's partitions.
2. **Same Group ID → share the work** (each record once per group).
3. **Different Group IDs → each gets everything** (independent offsets).
4. One partition → **at most one** consumer per group; one consumer → **many** partitions allowed.
5. **Active consumers = min(partitions, consumers)**; extras are idle standbys.
6. The **Group Coordinator** (a broker) tracks members, heartbeats and offsets.
7. A **rebalance** reassigns partitions when members join, leave or fail.
8. `kafka-consumer-groups.sh` → `--list`, `--describe`, `--members`, `--state`, `--delete`.
9. Use explicit `--group` for shared work and resumable offsets; omit it for throwaway tests.
10. Kafka 4.x adds a **broker-driven incremental rebalance protocol** and **share groups**.

📚 **References:** [Apache Kafka – Consumer Groups (Basic Operations)](https://kafka.apache.org/documentation/#basic_ops_consumer_group) · [KIP-848: The Next Generation of the Consumer Rebalance Protocol](https://cwiki.apache.org/confluence/display/KAFKA/KIP-848%3A+The+Next+Generation+of+the+Consumer+Rebalance+Protocol) · [Kafka 4.4 Documentation](https://kafka.apache.org/44/)
