# Apache Kafka – Lecture 5: Consumer Offsets

> **Study Notes** · Course progress: **5 of 12** · Concepts · CLI practice · Java preview · Interview prep

---

## 📑 Table of Contents

1. [What Is an Offset?](#1-what-is-an-offset)
2. [Three Ways to Choose a Starting Point](#2-three-ways-to-choose-a-starting-point)
3. [Group ID: Who Owns the Bookmark](#3-group-id-who-owns-the-bookmark)
4. [Position vs Committed Offset](#4-position-vs-committed-offset)
5. [How Offset Tracking Works (Crash & Recovery)](#5-how-offset-tracking-works-crash--recovery)
6. [The `__consumer_offsets` Topic](#6-the-__consumer_offsets-topic)
7. [Hands-on: Experiment with Offsets](#7-hands-on-experiment-with-offsets)
8. [Inspecting Groups and Lag](#8-inspecting-groups-and-lag)
9. [Resetting Offsets from the CLI](#9-resetting-offsets-from-the-cli)
10. [Automatic vs Manual Commits](#10-automatic-vs-manual-commits)
11. [Edge Cases Worth Knowing](#11-edge-cases-worth-knowing)
12. [Troubleshooting](#12-troubleshooting)
13. [Interview Questions & Answers](#13-interview-questions--answers)
14. [Hands-on Checklist](#14-hands-on-checklist)
15. [Quick Revision](#15-quick-revision)

---

## 🎯 Learning Objectives

- [ ] Define an **offset**
- [ ] Name the **three starting options**: earliest, latest, specific offset
- [ ] Explain how a consumer **tracks progress** with **committed offsets**
- [ ] Describe what happens when a consumer **crashes and restarts**
- [ ] Explain the **`__consumer_offsets`** internal topic
- [ ] Explain why a **Group ID** is required for offset tracking
- [ ] Read **consumer lag** from the CLI

---

## 1. What Is an Offset?

> An **offset** is the **position of a record within a partition**. Kafka assigns it when the record is written.

```
Topic: orders – Partition 0
┌────┬──────────────────┐
│  0 │ Order Created    │
│  1 │ Payment Received │
│  2 │ Order Confirmed  │
│  3 │ Order Shipped    │
│  4 │ Order Delivered  │
└────┴──────────────────┘
```

- Starts at **0** for a partition's first record
- **Per partition**: each partition has its own sequence (Lecture 1)
- **Not** globally unique: identify a record by **(topic, partition, offset)**
- Consumers use offsets to know **where to continue**

> 🔁 **Two meanings of "offset":** a **record offset** is a record's address in the log. A **consumer offset** is a group's bookmark: which record it should read next. This lecture is about the second, built on the first.

---

## 2. Three Ways to Choose a Starting Point

These are three **starting positions**, not three kinds of messages.

```
Offsets:   0   1   2   3   4   5   6   │ (new records arrive here)
           ▲           ▲               ▲
       ① earliest   ③ specific      ② latest
```

| # | Option | Starts at | Typical use | How (CLI) | How (code) |
|:---:|---|---|---|---|---|
| ① | **Earliest** | Oldest retained record | Replay, rebuild state, new service catching up | `--from-beginning` | `auto.offset.reset=earliest` or `seekToBeginning()` |
| ② | **Latest** | End of the log: only new records | Live monitoring, notifications | *(default, no flag)* | `auto.offset.reset=latest` (default) or `seekToEnd()` |
| ③ | **Specific offset** | An exact offset you choose | Reprocess from a known point, skip bad data | `--partition 0 --offset 3`, or reset a group (§9) | `seek(partition, 3)` |

### ① From the beginning

```bash
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 \
  --topic orders --from-beginning
```

### ② Latest only

```bash
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic orders
```

### ③ From a specific offset

The lecture says this is done **in code**. That's the usual way, but the console consumer can do it too:

```bash
# Read partition 0 starting at offset 3 (no --group: this is a one-off read)
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 \
  --topic orders --partition 0 --offset 3
```

`--offset` also accepts `earliest` or `latest`, and **requires** `--partition`.

In Java (preview):

```java
TopicPartition p0 = new TopicPartition("orders", 0);
consumer.assign(List.of(p0));
consumer.seek(p0, 3);           // next poll() starts at offset 3
```

### ⚠️ The starting option only applies when there's no bookmark

```mermaid
flowchart TD
    S[Consumer starts with a group.id] --> Q{Committed offset exists<br/>for this group + partition?}
    Q -->|Yes, and still valid| R[Resume from committed offset]
    Q -->|No, or out of range| A{auto.offset.reset}
    A -->|earliest| E[Start at oldest record]
    A -->|latest| L[Start at end, new records only]
    A -->|none| X[Throw an error]
```

> 🔑 `--from-beginning` = `auto.offset.reset=earliest`. Like that setting, it's **ignored** once the group has a committed offset. An explicit `seek()` (or `--partition … --offset …`) always wins.

---

## 3. Group ID: Who Owns the Bookmark

> A **Group ID** (`group.id`) names the **consumer group** a consumer belongs to. Kafka stores committed offsets **per group**.

```
Topic: orders   Partition: 0
  ├── group "order-service"     → committed offset 3
  ├── group "analytics-service" → committed offset 5
  └── group "audit-service"     → committed offset 0
```

- Same Group ID after restart → **resume** from the group's committed offset
- Different Group IDs → **independent** reading positions on the same data
- Without a Group ID there's nowhere to save progress. *(The console consumer invents a random `console-consumer-XXXXX` group if you omit `--group`.)*

> 💡 **Analogy:** the topic is a book. Each **group** has its own **bookmark**. Three people (groups) can read the same book at different pages without affecting each other.

*(Several consumers sharing one group, and splitting partitions between them, is the next lecture's topic.)*

---

## 4. Position vs Committed Offset

| | **Position** | **Committed offset** |
|---|---|---|
| What | Offset of the **next** record this consumer will fetch | Offset **saved** to Kafka for the group |
| Where | In the consumer's memory | In `__consumer_offsets` on the broker |
| Updated | Every `poll()` | When a commit happens (auto or manual) |
| Survives a crash? | ❌ No | ✅ Yes |

> 🔑 **The committed offset is the *next record to read*, not the last one processed.** Processed 0, 1, 2 → commit **3**.

```
Offsets:   0   1   2   3   4   5   6   7
           ✔   ✔   ✔   ✔   ✔
                       ▲           ▲
             committed = 3     position = 5
          (saved bookmark)   (fetched in memory, not yet committed)
```

If the consumer crashes now, it restarts at **3**, so records 3 and 4 are **read again**. This gap is the source of **duplicates** (see §10).

---

## 5. How Offset Tracking Works (Crash & Recovery)

### The lecture's scenario

| Offset | Message |
|:---:|---|
| 0 | Order 101 |
| 1 | Order 102 |
| 2 | Order 103 |
| 3 | Order 104 |
| 4 | Order 105 |

```mermaid
sequenceDiagram
    participant C as Consumer (group: order-service)
    participant K as orders (P0)
    participant O as __consumer_offsets
    participant P as Producer

    C->>K: poll()
    K-->>C: offsets 0, 1, 2
    C->>C: process Order 101–103
    C->>O: commit offset 3
    Note over C: 💥 crash
    P->>K: Order 106 (offset 5), Order 107 (offset 6)
    Note over C: restart, same group.id
    C->>O: what's my committed offset?
    O-->>C: 3
    C->>K: poll() from 3
    K-->>C: offsets 3, 4, 5, 6
```

**Step by step**

1. Consumer reads offsets **0–2** via `poll()` and processes them
2. Commits its **next** position: **3**
3. 💥 Consumer crashes
4. Producer keeps writing: Order 106 (offset 5), Order 107 (offset 6). **Kafka doesn't wait for consumers.**
5. Consumer restarts with the **same Group ID**
6. Kafka returns the committed offset: **3**
7. Consumer resumes at **3** and reads 104, 105, 106, 107

> 💡 Producers and consumers are **decoupled**: a crashed consumer loses nothing, because records stay in the log (per retention) until it catches up.

---

## 6. The `__consumer_offsets` Topic

> Kafka stores committed offsets in an **internal topic** called **`__consumer_offsets`**.

| Property | Detail |
|---|---|
| Created | Automatically, the first time a consumer group uses offsets |
| Key | `(group.id, topic, partition)` |
| Value | Committed offset (+ optional metadata, timestamp) |
| Partitions | **50** by default (`offsets.topic.num.partitions`) |
| Which partition holds a group | `hash(group.id) % 50` |
| Cleanup | **Compacted**: keeps only the latest offset per key |
| Replication | `offsets.topic.replication.factor`, which must be 1 on a single-broker setup |

```
__consumer_offsets (compacted)
  key: (order-service, orders, 0)      → 3
  key: (analytics-service, orders, 0)  → 5
  key: (order-service, orders, 0)      → 7   ← newer value replaces 3 after compaction
```

> 💡 Before Kafka 0.9, offsets were stored in **ZooKeeper**. Moving them into a Kafka topic made commits faster and more scalable, and it's why modern clients never talk to ZooKeeper.

### Find it

```bash
# 📼 Course version (no longer works: --zookeeper was removed in Kafka 3.0)
./kafka-topics.sh --list --zookeeper localhost:2181

# ✅ Modern
bin/kafka-topics.sh --list --bootstrap-server localhost:9092
```

```
__consumer_offsets
offset-demo
test
```

Describe it (you'll see 50 partitions):

```bash
bin/kafka-topics.sh --describe --topic __consumer_offsets --bootstrap-server localhost:9092
```

To list **only your** topics:

```bash
bin/kafka-topics.sh --list --exclude-internal --bootstrap-server localhost:9092
```

> ⛔ **Never write to or delete `__consumer_offsets` manually.** Use `kafka-consumer-groups.sh` to inspect or change offsets (§8–9).

---

## 7. Hands-on: Experiment with Offsets

*Assumes Kafka 4.4 in KRaft mode on `localhost:9092`. On the course setup, use port `1992` and `--property` instead of `--formatter-property`.*

### Step 1 – Topic with one partition (keeps offsets easy to follow)

```bash
bin/kafka-topics.sh --create --topic offset-demo \
  --bootstrap-server localhost:9092 --partitions 1 --replication-factor 1
```

### Step 2 – Produce 5 messages

```bash
bin/kafka-console-producer.sh --bootstrap-server localhost:9092 --topic offset-demo
>Message 1
>Message 2
>Message 3
>Message 4
>Message 5
```

### Step 3 – Consume with a named group

```bash
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 \
  --topic offset-demo --group offset-demo-group --from-beginning \
  --formatter-property print.offset=true
```

```
Offset:0   Message 1
Offset:1   Message 2
Offset:2   Message 3
Offset:3   Message 4
Offset:4   Message 5
```

Wait a few seconds (auto-commit runs every 5 s by default), then **Ctrl+C**. The group's committed offset is now **5**.

### Step 4 – Check the bookmark

```bash
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --describe --group offset-demo-group
```

```
GROUP              TOPIC        PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG
offset-demo-group  offset-demo  0          5               5               0
```

### Step 5 – Produce 3 more (while the group is offline)

```
>Message 6
>Message 7
>Message 8
```

Describe again: **LAG = 3** (LOG-END-OFFSET 8 − CURRENT-OFFSET 5).

### Step 6 – Restart the same group (same command, `--from-beginning` included)

Expected output, **only the new messages**:

```
Offset:5   Message 6
Offset:6   Message 7
Offset:7   Message 8
```

✅ `--from-beginning` was **ignored**, because the group already had a committed offset.

### Step 7 – A different group

```bash
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 \
  --topic offset-demo --group offset-demo-group-2 --from-beginning
```

Reads **all 8** messages: a new group, a new bookmark.

> 🧪 **Result:** two groups consume the same topic **independently**, each with its own committed offset.

---

## 8. Inspecting Groups and Lag

```bash
# List groups
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --list

# Describe one group
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group offset-demo-group

# Describe every group
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --all-groups
```

| Column | Meaning |
|---|---|
| `TOPIC` / `PARTITION` | What's being consumed |
| `CURRENT-OFFSET` | The group's **committed** offset |
| `LOG-END-OFFSET` | Offset the **next produced** record will get |
| `LAG` | `LOG-END-OFFSET − CURRENT-OFFSET` |
| `CONSUMER-ID` / `HOST` / `CLIENT-ID` | Active member reading this partition (`-` if none) |

> ℹ️ If no consumer in the group is running, you'll see *"Consumer group '…' has no active members"*, but the offsets and lag are still shown.

### Consumer lag

$$
\text{Lag} = \text{Log-End Offset} - \text{Committed Offset}
$$

| Log-end offset | Committed offset | Lag |
|:---:|:---:|:---:|
| 100 | 80 | **20** |

| Lag pattern | Meaning |
|---|---|
| Near 0 and stable | ✅ Keeping up |
| Growing steadily | ⚠️ Consumers too slow: scale out or optimize |
| Sudden spike then recovery | Burst of traffic or a restart, usually fine |
| Huge and frozen | ❌ Consumer is down or stuck |

> 💡 Lag is one of the **most important production metrics** for Kafka consumers.

---

## 9. Resetting Offsets from the CLI

Move a group's bookmark: **option ③ without writing code**.

```bash
# Preview (default is a dry run: shows the new offsets without applying)
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --group offset-demo-group --topic offset-demo \
  --reset-offsets --to-offset 3 --dry-run

# Apply
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --group offset-demo-group --topic offset-demo \
  --reset-offsets --to-offset 3 --execute
```

| Reset option | Moves bookmark to |
|---|---|
| `--to-earliest` | Oldest retained record (full replay) |
| `--to-latest` | End of log (skip everything unread) |
| `--to-offset N` | Exact offset N |
| `--shift-by N` | Current ± N (e.g. `-2` to re-read the last 2) |
| `--to-datetime 2026-12-03T09:00:00.000` | First record at or after that time |
| `--by-duration PT1H` | Records from the last hour |

> ⚠️ The group must be **inactive** (all its consumers stopped) to reset. Otherwise the command refuses.

After resetting to 3 and restarting the consumer, it re-reads Messages 4–8.

---

## 10. Automatic vs Manual Commits

| | **Automatic** (default) | **Manual** |
|---|---|---|
| Setting | `enable.auto.commit=true` | `enable.auto.commit=false` |
| When | Every `auto.commit.interval.ms` (5 s default), during `poll()` | When **your code** calls `commitSync()` / `commitAsync()` |
| Control | Low | Full |
| Risk | May commit before processing finishes, or re-deliver after a crash | You must remember to commit |

### Where the commit sits decides what can go wrong

```mermaid
flowchart LR
    subgraph A["Commit AFTER processing"]
      direction LR
      a1[poll] --> a2[process] --> a3[commit]
    end
    subgraph B["Commit BEFORE processing"]
      direction LR
      b1[poll] --> b2[commit] --> b3[process]
    end
```

| Crash happens… | Commit after processing | Commit before processing |
|---|---|---|
| …between process and commit | Record **re-delivered** → **duplicate** | — |
| …between commit and process | — | Record **skipped** → **lost** |
| Delivery guarantee | **At-least-once** | **At-most-once** |

> 🔑 Most systems choose **at-least-once** and make processing **idempotent** (safe to repeat). For example, store the payment ID and ignore it if it was already handled.

### Java preview: manual commit (at-least-once)

```java
props.put("group.id", "payment-service");
props.put("enable.auto.commit", "false");
props.put("auto.offset.reset", "earliest");

try (KafkaConsumer<String, String> consumer = new KafkaConsumer<>(props)) {
    consumer.subscribe(List.of("orders"));
    while (true) {
        ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(500));
        for (ConsumerRecord<String, String> r : records) {
            processPayment(r.value());      // must be idempotent
        }
        consumer.commitSync();              // commit only after the whole batch succeeded
    }
}
```

### Spring Boot preview

```yaml
spring:
  kafka:
    consumer:
      group-id: payment-service
      auto-offset-reset: earliest
      enable-auto-commit: false
    listener:
      ack-mode: record   # commit after each record is processed (other options: batch, manual…)
```

*(Delivery semantics, including exactly-once, get a full lecture later.)*

---

## 11. Edge Cases Worth Knowing

| Situation | What happens |
|---|---|
| Committed offset points to data **already deleted** by retention | Offset is "out of range" → `auto.offset.reset` decides (earliest / latest / error) |
| Group **inactive for longer than `offsets.retention.minutes`** (7 days default) | Kafka **forgets** the group's offsets → next start behaves like a new group |
| Two groups read the same topic | Fully independent; neither affects the other's offsets |
| Consumer uses `assign()` + `seek()` without committing | Reads fine, but leaves no bookmark behind |
| `auto.offset.reset=none` and no committed offset | Consumer throws `NoOffsetForPartitionException`, which is useful when silently starting anywhere would be dangerous |

---

## 12. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `--from-beginning` doesn't replay | Group already has committed offsets | Use a new `--group`, or `--reset-offsets --to-earliest` |
| Consumer re-reads old messages after restart | Crashed or stopped before auto-commit ran | Expected with at-least-once; make processing idempotent |
| `CURRENT-OFFSET` shows `-` | Group has never committed for that partition | Consume with a `--group` and wait for a commit |
| Reset fails: *"…group is not inactive"* | A consumer in the group is still running | Stop all consumers in the group first |
| `__consumer_offsets` missing from `--list` | No group has committed yet | Run a consumer with `--group` |
| `--zookeeper is not a recognized option` | Removed in Kafka 3.0 | Use `--bootstrap-server` |
| `--offset` rejected | Missing `--partition` | Add `--partition 0` |

---

## 13. Interview Questions & Answers

<details><summary><b>Q1. What is a Kafka offset?</b></summary>

A sequential position identifier for a record within a partition, starting at 0.
</details>

<details><summary><b>Q2. Where are consumer offsets stored?</b></summary>

In the internal, compacted topic <code>__consumer_offsets</code>, keyed by (group, topic, partition). Very old Kafka stored them in ZooKeeper.
</details>

<details><summary><b>Q3. What is a Group ID and why is it needed?</b></summary>

It names the consumer group. Kafka saves committed offsets per group, so without a group ID there's no place to store progress, and a restarted consumer can't resume.
</details>

<details><summary><b>Q4. Why does Kafka keep committed offsets?</b></summary>

To remember each group's progress so consumers can recover after a crash, restart or rebalance without starting over.
</details>

<details><summary><b>Q5. What happens when a consumer restarts?</b></summary>

It looks up its group's committed offset and resumes there. If there's none (or it's out of range), <code>auto.offset.reset</code> decides.
</details>

<details><summary><b>Q6. Can two consumer groups read the same topic?</b></summary>

Yes. Each keeps its own offsets and they don't affect each other.
</details>

<details><summary><b>Q7. What is consumer lag?</b></summary>

Log-end offset minus committed offset: how many records the group still has to consume in a partition.
</details>

<details><summary><b>Q8. Position vs committed offset?</b></summary>

Position is the next offset the consumer will fetch (in memory). The committed offset is the saved bookmark in Kafka that survives crashes. Position is usually ahead of the committed offset.
</details>

<details><summary><b>Q9. What is <code>auto.offset.reset</code>?</b></summary>

It decides where to start when there's no valid committed offset: <code>earliest</code>, <code>latest</code> (default) or <code>none</code> (throw an error).
</details>

### 🧩 Bonus questions

<details><summary><b>B1. A consumer processed offsets 0–9. What offset does it commit?</b></summary>

10, the next record to read.
</details>

<details><summary><b>B2. Commit before or after processing? What's the trade-off?</b></summary>

After processing gives at-least-once delivery (possible duplicates, no loss). Before processing gives at-most-once (no duplicates, possible loss). Most systems commit after and make processing idempotent.
</details>

<details><summary><b>B3. A group was offline for 10 days and now starts from the latest offset, skipping data. Why?</b></summary>

Its committed offsets expired (<code>offsets.retention.minutes</code>, 7 days by default), so it behaved like a new group and <code>auto.offset.reset=latest</code> sent it to the end.
</details>

<details><summary><b>B4. How do you replay the last hour of data for an existing group?</b></summary>

Stop the group's consumers, then run <code>kafka-consumer-groups.sh --reset-offsets --by-duration PT1H --execute</code> for that group and topic.
</details>

<details><summary><b>B5. Why is <code>__consumer_offsets</code> a compacted topic?</b></summary>

Only the latest committed offset per (group, topic, partition) matters. Compaction drops older values for the same key, keeping the topic small.
</details>

---

## 14. Hands-on Checklist

- [ ] Create a topic with **one** partition
- [ ] Publish **five** messages
- [ ] Consume with a named `--group` and `print.offset=true`
- [ ] Stop the consumer after processing
- [ ] `--describe` the group: CURRENT-OFFSET **5**, LAG **0**
- [ ] Publish **three** more messages; describe again: LAG **3**
- [ ] Restart with the same group and see **only** messages 6–8
- [ ] Use a **second** group and see all 8
- [ ] List groups with `kafka-consumer-groups.sh --list`
- [ ] Locate `__consumer_offsets` with `kafka-topics.sh --list` and describe it (50 partitions)
- [ ] **Bonus:** reset the first group to offset 3 (`--dry-run`, then `--execute`) and re-consume
- [ ] **Bonus:** read from a specific offset with `--partition 0 --offset 2`

---

## 15. Quick Revision

- An **offset** is a record's position in a **partition**.
- Three **starting options**: **earliest**, **latest** (default) and a **specific offset**.
- Starting options apply **only when no committed offset exists**; `seek()` overrides everything.
- A **Group ID** owns the bookmark; different groups have **independent** offsets.
- **Committed offset = next record to read** (processed 0–2 → commit 3).
- Offsets are stored in the compacted internal topic **`__consumer_offsets`**.
- After a crash, the consumer **resumes from the committed offset**, and may re-read some records.
- **Lag = log-end offset − committed offset**: the key health metric.
- Commit **after** processing → at-least-once → make processing **idempotent**.
- Use `kafka-consumer-groups.sh` to **describe** groups and **reset** offsets, never by editing `__consumer_offsets`.

📚 **References:** [Apache Kafka – Basic Operations](https://kafka.apache.org/documentation/#basic_ops) · [Kafka 4.4 Documentation](https://kafka.apache.org/44/)

### ⏭️ Next Lecture

**Consumer groups**: how several consumers in one group split a topic's partitions, and what happens during a rebalance.
