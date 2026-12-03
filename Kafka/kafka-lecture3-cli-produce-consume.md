# Apache Kafka – Lecture 3: Create a Topic, Produce and Consume Messages Using the CLI

> **Practical Notes** · Course progress: **3 of 12** · Course commands + Modern Kafka 4.x commands

---

## 📑 Table of Contents

1. [Before You Start: Which Commands to Use](#0-before-you-start-which-commands-to-use)
2. [Overall Workflow](#1-overall-workflow)
3. [Create a Topic](#2-create-a-topic)
4. [Start a Console Producer](#3-start-a-console-producer)
5. [Start a Console Consumer](#4-start-a-console-consumer)
6. [Understanding `--from-beginning`](#5-understanding---from-beginning)
7. [Why Messages Appear Out of Order](#6-why-messages-appear-out-of-order)
8. [Complete Practical Workflow](#7-complete-practical-workflow)
9. [Course vs Modern Command Mapping](#8-course-vs-modern-command-mapping)
10. [More Useful CLI Commands](#9-more-useful-cli-commands)
11. [Troubleshooting](#10-troubleshooting)
12. [Concepts to Remember](#11-concepts-to-remember)
13. [Interview Questions & Answers](#12-interview-questions--answers)
14. [Hands-on Checklist](#13-hands-on-checklist)
15. [Quick Revision](#14-quick-revision)

---

## 🎯 Learning Objectives

- [ ] Create a topic with `kafka-topics.sh`
- [ ] Publish messages with `kafka-console-producer.sh`
- [ ] Read messages with `kafka-console-consumer.sh`
- [ ] Explain what `--from-beginning` does, and when it has no effect
- [ ] Explain why messages can arrive **out of order** with multiple partitions, and how **keys** fix it

**Prerequisite:** a running broker, either ZooKeeper + broker from Lecture 2 (port `1992`), or a KRaft broker (port `9092`).

---

## 0. Before You Start: Which Commands to Use

The lecture's commands come from an **older Kafka**. Two of them no longer work as written:

| Lecture uses | Status | Use instead |
|---|---|---|
| `kafka-topics.sh --zookeeper localhost:2181` | ❌ **Removed in Kafka 3.0.** Fails even on 3.x | `--bootstrap-server localhost:<broker-port>` |
| `kafka-console-producer.sh --broker-list …` | ⚠️ Deprecated since Kafka 2.5 | `--bootstrap-server …` |
| `kafka-console-consumer.sh --bootstrap-server …` | ✅ Still correct | — |

> 💡 **Rule of thumb:** every CLI tool today connects to the **broker** with `--bootstrap-server`. Tools no longer talk to ZooKeeper directly.

**Pick your setup and stick with it:**

| | Course setup | Modern setup (recommended) |
|---|---|---|
| Kafka version | 3.x (e.g. 3.9.x) | **4.4.0** (latest, released 22 Oct 2026) |
| Coordination | ZooKeeper (port 2181) | KRaft (built in) |
| Broker port | `1992` (lecture's config) | `9092` (default) |
| Java | 11 or 17 | **17+** |

The rest of these notes show **the concept as the lecture teaches it**, then **commands that work today**. Examples use `localhost:9092`; if you're on the course setup, swap in `localhost:1992`.

---

## 1. Overall Workflow

```mermaid
flowchart LR
    A["① Create topic<br/><code>kafka-topics.sh</code>"] --> B["② Publish messages<br/><code>kafka-console-producer.sh</code>"]
    B --> C["③ Read messages<br/><code>kafka-console-consumer.sh</code>"]
```

```mermaid
flowchart LR
    P["Terminal: Producer<br/>(you type lines)"] -->|each line = 1 record| T
    subgraph T["Topic: test (4 partitions)"]
      P0[P0]
      P1[P1]
      P2[P2]
      P3[P3]
    end
    T --> C["Terminal: Consumer<br/>(prints records)"]
```

---

## 2. Create a Topic

`kafka-topics.sh` creates and manages topics. The lecture creates topic **`test`** with **4 partitions** and **replication factor 1**.

### 📼 Lecture version (ZooKeeper, no longer works)

```bash
./kafka-topics.sh \
  --create \
  --topic test \
  --zookeeper localhost:2181 \
  --replication-factor 1 \
  --partitions 4
```

### ✅ Working version

```bash
# Modern (Kafka 4.x, KRaft) – run from the Kafka folder
bin/kafka-topics.sh \
  --create \
  --topic test \
  --bootstrap-server localhost:9092 \
  --replication-factor 1 \
  --partitions 4

# Course setup (Kafka 3.x + ZooKeeper) – run from kafka/bin
./kafka-topics.sh --create --topic test \
  --bootstrap-server localhost:1992 \
  --replication-factor 1 --partitions 4
```

Expected output: `Created topic test.`

| Option | Meaning |
|---|---|
| `--create` | Create a new topic |
| `--topic test` | Topic name |
| `--bootstrap-server host:port` | Broker to connect to *(replaces `--zookeeper`)* |
| `--replication-factor 1` | Copies of each partition (1 = no backup copy) |
| `--partitions 4` | Number of partitions |

### Why replication factor 1?

There's **only one broker**, and each replica of a partition must live on a **different** broker. So the replication factor **can't exceed the number of brokers**. Asking for 2 or more with one broker fails with an `InvalidReplicationFactorException`. *(Replication is covered in a later lecture.)*

> ⚠️ Lecture 2 set `auto.create.topics.enable=false`, so this explicit create step is **required**. Producing to a missing topic won't create it.

### Verify the topic

```bash
bin/kafka-topics.sh --list --bootstrap-server localhost:9092

bin/kafka-topics.sh --describe --topic test --bootstrap-server localhost:9092
```

Illustrative `--describe` output:

```
Topic: test  TopicId: x1Y2...  PartitionCount: 4  ReplicationFactor: 1  Configs:
    Topic: test  Partition: 0  Leader: 1  Replicas: 1  Isr: 1
    Topic: test  Partition: 1  Leader: 1  Replicas: 1  Isr: 1
    Topic: test  Partition: 2  Leader: 1  Replicas: 1  Isr: 1
    Topic: test  Partition: 3  Leader: 1  Replicas: 1  Isr: 1
```

| Column | Meaning |
|---|---|
| **Leader** | Broker ID that handles reads/writes for this partition |
| **Replicas** | Brokers holding a copy |
| **Isr** | *In-sync replicas*: copies fully caught up with the leader |

*(With one broker, all three show the same ID: `0` in the course setup, `1` in the default KRaft setup.)*

---

## 3. Start a Console Producer

A **producer** publishes messages. `kafka-console-producer.sh` turns **each line you type into one record**.

```bash
# Lecture version (deprecated flag)
./kafka-console-producer.sh --broker-list localhost:1992 --topic test

# ✅ Use this
bin/kafka-console-producer.sh --bootstrap-server localhost:9092 --topic test
```

| Option | Meaning |
|---|---|
| `--bootstrap-server` | Broker address *(replaces `--broker-list`)* |
| `--topic` | Topic to publish to |

You get a `>` prompt. Type messages, pressing **Enter** after each:

```
>Hi
>Hello
>Hello Kafka
>Kafka rocks
```

- Each line = **one record** (with **no key**)
- **Keep this terminal open** to send more messages later
- Exit with **Ctrl+C** (or **Ctrl+D**)

---

## 4. Start a Console Consumer

A **consumer** reads messages. Open a **separate terminal**:

```bash
bin/kafka-console-consumer.sh \
  --bootstrap-server localhost:9092 \
  --topic test \
  --from-beginning
```

| Option | Meaning |
|---|---|
| `--bootstrap-server` | Broker address to connect to |
| `--topic` | Topic to read from |
| `--from-beginning` | Start from the **earliest available** record instead of only new ones |

The consumer prints existing messages, then **keeps waiting** and prints new ones as the producer sends them. Exit with **Ctrl+C**; it prints `Processed a total of N messages`.

### 🔍 Tip: see *where* each message lives

```bash
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic test \
  --from-beginning \
  --property print.partition=true \
  --property print.offset=true \
  --property print.key=true
```

Illustrative output:

```
Partition:2   Offset:0   null   Hi
Partition:2   Offset:1   null   Hello
Partition:0   Offset:0   null   Hello Kafka
```

This makes Lecture 1's ideas visible: **partition**, **per-partition offset** and **key** (`null` = no key).

---

## 5. Understanding `--from-beginning`

### The lecture's demonstration

```mermaid
sequenceDiagram
    participant P as Producer
    participant K as Topic "test"
    participant A as Consumer A (--from-beginning)
    participant B as Consumer B (no flag)
    P->>K: Hi, Hello, Hello Kafka
    A->>K: start
    K-->>A: Hi, Hello, Hello Kafka (old records)
    B->>K: start
    Note over B: sees nothing yet
    P->>K: New message
    K-->>A: New message
    K-->>B: New message
```

| With `--from-beginning` | Without |
|---|---|
| Reads **existing** records from the earliest retained offset | Skips existing records |
| Then receives **new** records | Receives **new** records only |
| Useful to **replay** / inspect a topic | Useful to **watch live** traffic |

### What's really going on (offsets + consumer groups)

Every consumer belongs to a **consumer group**, and Kafka stores a **committed offset** per group per partition. When a consumer starts, it picks its starting point like this:

```mermaid
flowchart TD
    S[Consumer starts] --> Q{Does its group have a<br/>committed offset?}
    Q -->|Yes| R[Resume from committed offset<br/><i>--from-beginning is ignored</i>]
    Q -->|No| F{--from-beginning?}
    F -->|Yes| E[Start at earliest offset]
    F -->|No| L[Start at latest offset<br/>= only new messages]
```

- If you **don't** pass `--group`, the console consumer creates a **brand-new random group** (e.g. `console-consumer-48213`) every run. A new group has no committed offsets, so the flag **always** decides. That's why the lecture demo behaves so cleanly.
- If you **do** pass `--group my-app`, the second run **resumes where the first left off**, and `--from-beginning` has no effect once offsets are committed.

> 🧪 Try it: run the consumer with `--group demo --from-beginning`, stop it, send 2 more messages, rerun the same command. You'll see **only** the 2 new messages. *(Consumer groups get their own lecture later.)*

> 💡 In application code, the equivalent setting is `auto.offset.reset=earliest` (≈ `--from-beginning`) or `latest` (the default).

---

## 6. Why Messages Appear Out of Order

### What the lecture shows

Producer sends:

```
1
2
3
4
```

Consumer prints, for example:

```
1
4
2
3
```

### Why

The topic has **4 partitions**. Keyless messages are spread across partitions, and the consumer reads from several partitions, interleaving them in whatever order it fetches them.

```
Partition 0:  [1] [4]     ← order kept inside
Partition 1:  [2]
Partition 2:  [3]
Partition 3:  (empty)
Consumer may print: 1, 4, 2, 3   ← no global order
```

*(Illustrative distribution; the real assignment depends on the producer's partitioner.)*

> 🔑 **Kafka guarantees order within a partition, not across partitions** (Lecture 1, §3.4).

### ⚠️ You might *not* see reordering on modern Kafka

Since Kafka 3.3, the default partitioner for **keyless** records is "sticky": it keeps sending to **one partition** until a batch fills up, then switches. When you type a few short lines by hand, they often all land in the **same partition**, so they come out in order.

That doesn't mean ordering is guaranteed. It's just how the records happened to be distributed. Use `--property print.partition=true` on the consumer to see where each record went.

### How to keep related messages in order: use a key

Messages with the **same key** go to the **same partition** (`hash(key) % partitions`), so their order is preserved.

```
Customer-101 → Account Created   ┐
Customer-101 → Money Deposited   ├─ same key → same partition → in order
Customer-101 → Money Withdrawn   ┘
```

**Sneak preview of the next lecture:** send keyed messages from the CLI.

```bash
bin/kafka-console-producer.sh --bootstrap-server localhost:9092 --topic test \
  --property parse.key=true --property key.separator=:
>Customer-101:Account Created
>Customer-101:Money Deposited
>Customer-202:Account Created
>Customer-101:Money Withdrawn
```

Consume with `print.partition=true` and `print.key=true`: every `Customer-101` record shares one partition, in order.

---

## 7. Complete Practical Workflow

### ✅ Option A – Modern Kafka 4.4 (KRaft, port 9092)

Run from the extracted folder, e.g. `kafka_2.13-4.4.0/`.

```bash
# ── Terminal 1: start Kafka (one-time format, then start) ───────
KAFKA_CLUSTER_ID="$(bin/kafka-storage.sh random-uuid)"
bin/kafka-storage.sh format --standalone -t "$KAFKA_CLUSTER_ID" -c config/server.properties
bin/kafka-server-start.sh config/server.properties

# ── Terminal 2: create + verify topic ───────────────────────────
bin/kafka-topics.sh --create --topic test-topic \
  --bootstrap-server localhost:9092 --partitions 4 --replication-factor 1
bin/kafka-topics.sh --describe --topic test-topic --bootstrap-server localhost:9092

# ── Terminal 3: producer ────────────────────────────────────────
bin/kafka-console-producer.sh --bootstrap-server localhost:9092 --topic test-topic
>Hello Kafka
>Learning Kafka
>Kafka Producer
>Kafka Consumer

# ── Terminal 4: consumer ────────────────────────────────────────
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 \
  --topic test-topic --from-beginning --property print.partition=true
```

> 💡 Run the **format** step only **once**. Re-formatting an existing data directory fails; delete the data directory first if you want a clean start (dev only).

### 📼 Option B – Course setup (Kafka 3.x + ZooKeeper, port 1992)

Run from `kafka/bin`.

```bash
# Terminal 1 – ZooKeeper
./zookeeper-server-start.sh ../config/zookeeper.properties

# Terminal 2 – Broker
./kafka-server-start.sh ../config/server.properties

# Terminal 3 – Create topic (note: --bootstrap-server, NOT --zookeeper)
./kafka-topics.sh --create --topic test-topic \
  --bootstrap-server localhost:1992 --replication-factor 1 --partitions 4

# Terminal 4 – Producer
./kafka-console-producer.sh --bootstrap-server localhost:1992 --topic test-topic

# Terminal 5 – Consumer
./kafka-console-consumer.sh --bootstrap-server localhost:1992 \
  --topic test-topic --from-beginning
```

### 🐳 Option C – Docker (quickest)

```bash
docker run -d --name kafka -p 9092:9092 apache/kafka:latest
docker exec -it kafka /opt/kafka/bin/kafka-topics.sh \
  --create --topic test-topic --bootstrap-server localhost:9092 --partitions 4
```

### 🪟 Windows

Use the `.bat` scripts in `bin\windows` with the same arguments, e.g.:

```bat
kafka-topics.bat --create --topic test-topic --bootstrap-server localhost:9092 --partitions 4 --replication-factor 1
kafka-console-producer.bat --bootstrap-server localhost:9092 --topic test-topic
kafka-console-consumer.bat --bootstrap-server localhost:9092 --topic test-topic --from-beginning
```

---

## 8. Course vs Modern Command Mapping

| Operation | Course version (ZooKeeper era) | Modern version (KRaft, 4.x) |
|---|---|---|
| Start coordination | `zookeeper-server-start.sh` | ❌ Not needed |
| One-time setup | — | `kafka-storage.sh format` |
| Start broker | `kafka-server-start.sh` | `kafka-server-start.sh` |
| Create topic | `--zookeeper localhost:2181` | `--bootstrap-server localhost:9092` |
| Produce | `--broker-list` | `--bootstrap-server` |
| Consume | `--bootstrap-server` | `--bootstrap-server` |
| Replay | `--from-beginning` | `--from-beginning` |
| Default broker port | 1992 (lecture) / 9092 | 9092 |

### Architecture difference

```mermaid
flowchart LR
    subgraph Old["ZooKeeper-based (course)"]
      ZK[ZooKeeper] --- B1[Kafka Broker]
    end
    subgraph New["KRaft-based (modern)"]
      S["Kafka Server<br/>Broker + KRaft Controller"]
    end
```

In the standalone local setup, a single Kafka process acts as **both broker and controller**. Production clusters usually run **separate controller nodes** and **broker nodes**.

---

## 9. More Useful CLI Commands

```bash
# Read from ONE specific partition, starting at a specific offset
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic test \
  --partition 0 --offset earliest

# Read just N messages, then exit
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic test \
  --from-beginning --max-messages 3

# List consumer groups (you'll see the random console-consumer-XXXXX groups)
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --list

# See a group's committed offsets and lag
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group demo

# Increase partitions (can't decrease; can remap keys – see Lecture 1)
bin/kafka-topics.sh --bootstrap-server localhost:9092 --alter --topic test --partitions 6

# Delete a topic
bin/kafka-topics.sh --bootstrap-server localhost:9092 --delete --topic test
```

`kafka-consumer-groups.sh --describe` columns worth knowing:

| Column | Meaning |
|---|---|
| `CURRENT-OFFSET` | Last committed position of the group |
| `LOG-END-OFFSET` | Offset the next new record will get |
| `LAG` | `LOG-END-OFFSET − CURRENT-OFFSET` = messages not yet consumed |

---

## 10. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Exception in thread "main" joptsimple.UnrecognizedOptionException: zookeeper is not a recognized option` | `--zookeeper` removed (Kafka 3.0+) | Use `--bootstrap-server localhost:<port>` |
| `Connection to node -1 could not be established` | Broker not running or **wrong port** | Check broker terminal; use `1992` vs `9092` consistently |
| `InvalidReplicationFactorException` | Replication factor > number of brokers | Use `--replication-factor 1` with one broker |
| `TopicExistsException` | Topic already created | Use another name, or `--if-not-exists` |
| Producer warns `UNKNOWN_TOPIC_OR_PARTITION` | Topic missing and auto-create is off | Create the topic first |
| Consumer shows nothing | Started without `--from-beginning` and no new messages sent, **or** `--group` already has committed offsets | Send new messages, add `--from-beginning`, or use a new group |
| Messages appear in order even with 4 partitions | Sticky partitioner put them in one partition | Expected; check with `print.partition=true` |
| `kafka-storage.sh format` fails: already formatted | Data directory already formatted | Skip formatting; just start the server |

---

## 11. Concepts to Remember

| Concept | Key takeaway |
|---|---|
| **Topic** | Logical category where messages are stored |
| **Producer** | Publishes messages; console producer = 1 line → 1 record |
| **Consumer** | Reads messages; keeps polling for new ones |
| **Partition** | Subdivision of a topic; unit of ordering and parallelism |
| **Replication factor** | Copies per partition; ≤ number of brokers |
| **Bootstrap server** | Broker address every client/tool connects to |
| **`--from-beginning`** | Start at earliest offset **when the group has no committed offset** |
| **Consumer group** | Tracks committed offsets; console consumer makes a random one by default |
| **Message key** | Routes related messages to the same partition |
| **Ordering** | Guaranteed within a partition, not across partitions |

---

## 12. Interview Questions & Answers

<details><summary><b>Q1. What is the purpose of a Kafka topic?</b></summary>

A logical category used to organize and store messages. Producers write to it and consumers read from it.
</details>

<details><summary><b>Q2. Producer vs consumer?</b></summary>

A producer publishes messages to Kafka; a consumer reads them from Kafka.
</details>

<details><summary><b>Q3. What does <code>--from-beginning</code> do?</b></summary>

Tells the console consumer to start at the earliest available offset instead of the latest. It only applies when the consumer's group has no committed offset; otherwise the consumer resumes from the committed offset.
</details>

<details><summary><b>Q4. Why can messages be consumed in a different order than produced?</b></summary>

They're spread across multiple partitions, and Kafka has no ordering guarantee across partitions. The consumer interleaves records from different partitions.
</details>

<details><summary><b>Q5. How do you keep related messages in order?</b></summary>

Send them to the same partition, usually by giving them the same key (e.g. customer ID).
</details>

<details><summary><b>Q6. Why does the lecture use replication factor 1?</b></summary>

Only one broker is running, and each replica must be on a different broker. Replication factor can't exceed the number of brokers.
</details>

### 🧩 Bonus questions

<details><summary><b>B1. Why doesn't <code>--zookeeper</code> work with <code>kafka-topics.sh</code> anymore?</b></summary>

It was removed in Kafka 3.0. All admin tools now connect to brokers using <code>--bootstrap-server</code>, and brokers handle metadata (via ZooKeeper in 3.x or KRaft in 4.x).
</details>

<details><summary><b>B2. You run a consumer with <code>--group billing --from-beginning</code> twice. What happens the second time?</b></summary>

It resumes from the group's committed offset, so it does not replay old messages. <code>--from-beginning</code> is ignored once the group has committed offsets.
</details>

<details><summary><b>B3. You produced 1, 2, 3, 4 to a 4-partition topic and they came out in order. Does Kafka guarantee that?</b></summary>

No. They likely landed in the same partition because of the sticky partitioner. Without a common key there's no ordering guarantee across partitions.
</details>

<details><summary><b>B4. What is consumer lag?</b></summary>

The number of records a group hasn't consumed yet in a partition: log-end offset minus committed offset. Check it with <code>kafka-consumer-groups.sh --describe</code>.
</details>

---

## 13. Hands-on Checklist

- [ ] Start Kafka (KRaft 4.x **or** ZooKeeper + broker 3.x)
- [ ] Create a topic with **4 partitions** using `--bootstrap-server`
- [ ] Run `--describe` and identify Leader / Replicas / Isr
- [ ] Start a console producer
- [ ] Publish at least **five** messages
- [ ] Start a consumer **with** `--from-beginning`
- [ ] Start another consumer **without** it and compare
- [ ] Publish more messages while both consumers run
- [ ] Consume with `print.partition=true` and `print.offset=true`, and observe distribution
- [ ] Send **keyed** messages and confirm the same key stays in one partition
- [ ] Run a consumer with `--group demo` twice and see it resume
- [ ] Check `kafka-consumer-groups.sh --describe --group demo`

---

## 14. Quick Revision

- `kafka-topics.sh` → create / list / describe / alter / delete topics
- `kafka-console-producer.sh` → each typed line becomes a record
- `kafka-console-consumer.sh` → prints records and keeps listening
- **Always** connect with `--bootstrap-server` (`--zookeeper` and `--broker-list` are outdated)
- `--from-beginning` → earliest offset, **only** if the group has no committed offset
- Replication factor ≤ number of brokers
- Multiple partitions = parallelism, **not** global ordering
- Same key → same partition → ordered

> 🔌 **Port reminder:** lecture uses `1992`, the course GitHub and modern Kafka default use `9092`. Use whatever your `listeners` setting says, consistently.

📚 **References:** [Apache Kafka Quickstart](https://kafka.apache.org/quickstart) · [Kafka 4.4 Documentation](https://kafka.apache.org/44/)

### ⏭️ Next Lecture

**Producing and consuming messages with keys**: how keys pick partitions and preserve per-key ordering.
