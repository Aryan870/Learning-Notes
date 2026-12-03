# Apache Kafka – Lecture 4: Produce and Consume Messages with Keys

> **Practical Notes** · Course progress: **4 of 12** · Course commands + Modern Kafka 4.4 commands

---

## 📑 Table of Contents

1. [Anatomy of a Kafka Record](#1-anatomy-of-a-kafka-record)
2. [Producing Without a Key](#2-producing-without-a-key)
3. [Producing With a Key](#3-producing-with-a-key)
4. [Real Partition Numbers for Example Keys](#4-real-partition-numbers-for-example-keys)
5. [Console Producer: Sending Keys](#5-console-producer-sending-keys)
6. [Console Consumer: Showing Keys](#6-console-consumer-showing-keys)
7. [Command Changes in Kafka 4.2+](#7-command-changes-in-kafka-42)
8. [With Key vs Without Key](#8-with-key-vs-without-key)
9. [Real-World Example: Banking](#9-real-world-example-banking)
10. [Choosing a Good Key](#10-choosing-a-good-key)
11. [Troubleshooting](#11-troubleshooting)
12. [Interview Questions & Answers](#12-interview-questions--answers)
13. [Hands-on Practice](#13-hands-on-practice)
14. [Quick Revision](#14-quick-revision)

---

## 🎯 Learning Objectives

- [ ] Name the parts of a Kafka record: **key, value**, plus headers and timestamp
- [ ] Explain why the **key is optional**
- [ ] Describe how records **without a key** are distributed
- [ ] Explain how a **key decides the partition** (hashing)
- [ ] Produce and consume **keyed** messages from the CLI
- [ ] Explain why the **same key → same partition → preserved order**

**Prerequisite:** a running broker and a topic with **4 partitions** (Lecture 3).

---

## 1. Anatomy of a Kafka Record

```
┌──────────────── Kafka Record ────────────────┐
│ Key        optional   → chooses the partition │
│ Value      the data   → the actual message    │
│ Headers    optional   → metadata (key/value)  │
│ Timestamp  automatic  → when it was created   │
└───────────────────────────────────────────────┘
```

| Part | Required? | Purpose | Example |
|---|---|---|---|
| **Key** | ❌ Optional (can be `null`) | Partition selection; groups related records | `customer-101` |
| **Value** | ✅ The payload (see note) | The actual message data | `Money deposited: 5000` |
| Headers | ❌ Optional | Extra metadata (trace IDs, content type…) | `source=mobile-app` |
| Timestamp | Set automatically | Creation or append time | `1764744600000` |

**Example: two records with the same key**

```
Key: customer-101   Value: Money deposited: 5000
Key: customer-101   Value: Money withdrawn: 1000
```

Same key → **same partition** → Kafka keeps them **in order**.

> 📝 **Precision note:** the lecture says the value is *mandatory*. In practice every useful record carries a value, but Kafka technically allows a `null` value. It's used as a **"tombstone"** to mark a key as deleted in *compacted* topics. You'll meet this later; for now, think of the value as the message itself.

---

## 2. Producing Without a Key

Topic `test` has **4 partitions**. Produce, with no key:

```
Apple
Adam
Alpha
Angel
```

### The lecture's model: round-robin

```
Partition 0: Apple
Partition 1: Adam
Partition 2: Alpha
Partition 3: Angel
```

Records spread across partitions → the consumer may show them **out of order**.

### What modern Kafka actually does

| Kafka version | Keyless records are… |
|---|---|
| Before 2.4 | Spread **round-robin**, one record per partition in turn |
| 2.4 – 3.2 | **Sticky**: a whole batch goes to one partition, then it switches |
| 3.3+ (incl. 4.4) | **Uniform sticky**: sticks to one partition until about `batch.size` bytes have been sent, then moves on, avoiding slow brokers |

So if you type four short lines by hand on Kafka 4.4, they will **very likely all land in the same partition**. The round-robin picture is a useful mental model, not what you'll see.

> 🔑 Either way, the rule is the same: **no key = no control over which partition, and no ordering guarantee across partitions.**

---

## 3. Producing With a Key

When a key is present, the default partitioner **hashes the key**:

$$
\text{partition} = \big(\text{murmur2}(\text{keyBytes})\ \&\ \texttt{0x7fffffff}\big)\ \bmod\ \text{numPartitions}
$$

In plain words:

```mermaid
flowchart LR
    K["Key: 'A'"] --> B["Serialize to bytes"]
    B --> H["murmur2 hash"]
    H --> P["make positive"]
    P --> M["mod number of partitions"]
    M --> R["Partition 2"]
```

- The hash is **deterministic**: same bytes in → same number out.
- So **same key + same partition count → same partition, every time.**
- The hash is applied by the **producer**, not the broker.

**Lecture example (illustrative):** all four records with key `A` go to one partition.

```
Partition ?: A-Apple → A-Adam → A-Alpha → A-Angel   (order preserved)
```

> ⚠️ **Important limitation:** if the partition count changes (say 4 → 6), `mod numPartitions` changes, so a key can **move to a different partition**. Old records stay where they were and new ones go elsewhere, which breaks per-key ordering across the change.

---

## 4. Real Partition Numbers for Example Keys

The lecture uses made-up partition numbers. These are the **actual** partitions Kafka's default partitioner picks, computed with the same murmur2 algorithm Kafka uses (verified against Kafka's own test value). Try them yourself and compare.

| Key | Partition (4 partitions) | Partition (6 partitions) | Moved? |
|---|:---:|:---:|:---:|
| `A` | **2** | 4 | ⚠️ yes |
| `B` | **0** | 4 | ⚠️ yes |
| `C` | **0** | 4 | ⚠️ yes |
| `D` | **1** | 3 | ⚠️ yes |
| `customer-101` | **3** | 3 | no |
| `customer-102` | **1** | 1 | no |
| `Customer-101` | **1** | 1 | no |
| `Customer-102` | **0** | 4 | ⚠️ yes |

What this table teaches:

1. **Keys are case-sensitive bytes.** `customer-101` → P3, but `Customer-101` → P1.
2. **Different keys can share a partition.** `B` and `C` both go to P0. A partition holds **many keys**; a key maps to **one partition**.
3. **Changing the partition count remaps keys**, here 6 of 8 keys. This is why you pick a generous partition count up front.

> 🧪 With a 4-partition topic, produce `A-Apple` and `B-Banana`, then consume with `print.partition=true`. You should see `A` in partition 2 and `B` in partition 0.

---

## 5. Console Producer: Sending Keys

By default, the console producer treats **each whole line as the value** (key = `null`). Two settings tell it to split each line into a key and a value:

| Setting | Purpose |
|---|---|
| `parse.key=true` | Read a key from each input line |
| `key.separator=-` | Character(s) between key and value (lecture uses `-`) |

### 📼 Course version (ZooKeeper-era Kafka)

```bash
./kafka-console-producer.sh \
  --broker-list localhost:1992 \
  --topic test \
  --property "parse.key=true" \
  --property "key.separator=-"
```

### ✅ Modern version (Kafka 4.4)

```bash
bin/kafka-console-producer.sh \
  --bootstrap-server localhost:9092 \
  --topic test \
  --reader-property parse.key=true \
  --reader-property key.separator=-
```

Type:

```
>A-Apple
>A-Adam
>A-Alpha
>A-Angel
>B-Banana
>B-Blueberry
```

| Input | Key | Value |
|---|:---:|---|
| `A-Apple` | `A` | `Apple` |
| `A-Adam` | `A` | `Adam` |
| `A-Alpha` | `A` | `Alpha` |
| `A-Angel` | `A` | `Angel` |
| `B-Banana` | `B` | `Banana` |
| `B-Blueberry` | `B` | `Blueberry` |

> ⚠️ **Separator gotcha:** the line is split at the **first** separator. With `-`, the line `Customer-101-Deposit` becomes key `Customer`, value `101-Deposit`, which is wrong. If your keys contain `-`, pick a separator that never appears in a key, such as `:`.
>
> ```bash
> --reader-property key.separator=:
> >Customer-101:Deposit 5000
> ```

> ⚠️ With `parse.key=true`, a line **without** the separator is an error, and the producer stops.

---

## 6. Console Consumer: Showing Keys

By default the console consumer prints **only the value**. Turn on keys with `print.key=true`.

### 📼 Course version

```bash
./kafka-console-consumer.sh \
  --bootstrap-server localhost:1992 \
  --topic test \
  --from-beginning \
  --property "key.separator=-" \
  --property "print.key=true"
```

### ✅ Modern version (Kafka 4.4)

```bash
bin/kafka-console-consumer.sh \
  --bootstrap-server localhost:9092 \
  --topic test \
  --from-beginning \
  --formatter-property print.key=true \
  --formatter-property key.separator=-
```

Output:

```
A-Apple
A-Adam
A-Alpha
A-Angel
B-Banana
B-Blueberry
```

*(You'll also see older records already in the topic. Keyless ones show as `null-…`.)*

### Why set the separator twice?

The producer and consumer are **separate programs** with separate settings:

| Program | What `key.separator` does |
|---|---|
| Producer | **Parses** input: where to split key from value |
| Consumer | **Formats** output: what to print between key and value (default is a tab) |

They don't need to match. The consumer could print `A:Apple` or `A<TAB>Apple`; it's purely display.

### 🔍 See the partition too

```bash
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic test \
  --from-beginning \
  --formatter-property print.key=true \
  --formatter-property print.partition=true \
  --formatter-property print.offset=true
```

Illustrative output (4-partition topic, real partitions from §4):

```
Partition:2   Offset:0   A   Apple
Partition:2   Offset:1   A   Adam
Partition:2   Offset:2   A   Alpha
Partition:2   Offset:3   A   Angel
Partition:0   Offset:0   B   Banana
Partition:0   Offset:1   B   Blueberry
```

Every `A` sits in one partition with increasing offsets, so its order is preserved.

> ℹ️ The order **between** the A group and the B group in your output can vary, because they're in different partitions.

---

## 7. Command Changes in Kafka 4.2+

Kafka 4.2 gave the console tools clearer option names (through a change proposal called KIP-1147). The old names still work in 4.x with a **deprecation warning**, and are scheduled for removal in the next major version (5.0).

| What you're configuring | Old option (course) | New option (4.2+) | Tool |
|---|---|---|---|
| How input lines are parsed (`parse.key`, `key.separator`) | `--property` | **`--reader-property`** | producer |
| How output is printed (`print.key`, `print.partition`…) | `--property` | **`--formatter-property`** | consumer |
| Kafka client settings (`acks`, `group.id`…) | `--producer-property` / `--consumer-property` | **`--command-property`** | both |
| Broker address | `--broker-list` | **`--bootstrap-server`** | producer |

> 💡 **Memory trick:** the producer **reads** your typing → *reader*. The consumer **formats** records for display → *formatter*.

> 📝 The Lecture 3 note uses `--property print.partition=true`. That still works on 4.4 but prints a warning; the 4.4 form is `--formatter-property print.partition=true`.

---

## 8. With Key vs Without Key

```mermaid
flowchart TB
    subgraph NK["Without key (key = null)"]
      direction LR
      a1[Apple] & a2[Adam] & a3[Alpha] & a4[Angel] --> SP{Sticky / round-robin}
      SP --> X0[P0] & X1[P1] & X2[P2] & X3[P3]
    end
    subgraph WK["With key A"]
      direction LR
      b1[A-Apple] & b2[A-Adam] & b3[A-Alpha] & b4[A-Angel] --> HP{"hash('A') % 4"}
      HP --> Y2["P2: Apple → Adam → Alpha → Angel"]
    end
```

| | Without key | With same key |
|---|---|---|
| Partition chosen by | Producer's keyless strategy | `hash(key) % partitions` |
| Predictable partition? | ❌ No | ✅ Yes |
| Order of related records | ❌ Not guaranteed | ✅ Guaranteed (within the partition) |
| Load spread | Even across partitions | Depends on how keys are distributed |
| Use when | Order doesn't matter (logs, metrics) | Order per entity matters (account, order, user) |

---

## 9. Real-World Example: Banking

| Key | Value |
|---|---|
| `Customer-101` | Account Created |
| `Customer-101` | Money Deposited: 5000 |
| `Customer-101` | Money Withdrawn: 1000 |
| `Customer-102` | Account Created |
| `Customer-102` | Money Deposited: 3000 |

With 4 partitions (real values from §4):

```
Partition 1: [Customer-101] Account Created → Deposited 5000 → Withdrawn 1000
Partition 0: [Customer-102] Account Created → Deposited 3000
```

- Each customer's events stay **in sequence**, so a withdrawal is never processed before the deposit.
- Different customers can be processed **in parallel** by different consumers.

**Try it** (note the `:` separator, because the keys contain `-`):

```bash
bin/kafka-topics.sh --bootstrap-server localhost:9092 --create \
  --topic bank-transactions --partitions 4 --replication-factor 1

bin/kafka-console-producer.sh --bootstrap-server localhost:9092 --topic bank-transactions \
  --reader-property parse.key=true --reader-property key.separator=:
>Customer-101:Account Created
>Customer-101:Money Deposited: 5000
>Customer-102:Account Created
>Customer-101:Money Withdrawn: 1000
>Customer-102:Money Deposited: 3000
```

> ℹ️ `Money Deposited: 5000` contains a `:` too, but that's fine. Only the **first** `:` splits, so the rest stays in the value.

> ⚠️ **Limitations:**
> 1. Increasing partitions later can move a customer to a new partition (see §4).
> 2. Ordering is **per partition**, not global across all customers.

---

## 10. Choosing a Good Key

| ✅ Good key | Why |
|---|---|
| `accountId`, `customerId`, `orderId` | Groups events that must stay in order |
| An ID with **many distinct values** | Spreads load evenly across partitions |

| ❌ Poor key | Problem |
|---|---|
| `country`, `status`, `true/false` | Few distinct values → some partitions overloaded ("hot partitions"), others idle |
| One very busy key (e.g. a single huge customer) | All its traffic hits one partition and one consumer |
| Timestamp or random UUID per message | Every record gets a unique key → no grouping benefit |
| Keys with inconsistent formatting (`Customer-101` vs `customer-101`) | Treated as **different keys** → may split across partitions |

> 💡 **Rule:** key by the entity whose events **must stay in order**.

---

## 11. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Producer stops with *"No key separator found on line…"* | `parse.key=true` but the line has no separator | Include the separator on every line |
| Key looks truncated (`Customer` instead of `Customer-101`) | Separator `-` also appears inside the key | Use `:` or another unused character |
| Consumer shows only values | `print.key` not enabled | Add `--formatter-property print.key=true` |
| Keys shown as `null` | Records were produced without `parse.key=true` | Re-produce with keys |
| Warning: *`--property` is deprecated* | Kafka 4.2+ | Use `--reader-property` / `--formatter-property` |
| Same key landed in a **different** partition than before | Partition count was increased | Expected; avoid changing partition count on keyed topics |
| `--reader-property` not recognized | Kafka older than 4.2 (e.g. course 3.x setup) | Use `--property` on older versions |

---

## 12. Interview Questions & Answers

<details><summary><b>Q1. Is a message key mandatory?</b></summary>

No, it's optional. Without a key, the producer's keyless strategy picks the partition.
</details>

<details><summary><b>Q2. Is the value mandatory?</b></summary>

Every normal message has a value. Technically a value can be <code>null</code>; a null value is a "tombstone" used to delete a key in compacted topics.
</details>

<details><summary><b>Q3. How does Kafka choose a partition for a keyed record?</b></summary>

The default partitioner computes <code>murmur2(keyBytes)</code>, makes it positive, and takes it modulo the number of partitions. This happens in the producer.
</details>

<details><summary><b>Q4. Do identical keys always go to the same partition?</b></summary>

Yes, as long as the partitioner and the number of partitions stay the same. Changing the partition count can remap keys.
</details>

<details><summary><b>Q5. Can two different keys end up in the same partition?</b></summary>

Yes. There are usually far more keys than partitions, so many keys share each partition. In a 4-partition topic, keys <code>B</code> and <code>C</code> both go to partition 0.
</details>

<details><summary><b>Q6. What happens to records with no key?</b></summary>

They're spread across partitions. Older Kafka used round-robin; Kafka 3.3+ uses a "uniform sticky" partitioner that fills one partition with a batch before moving on.
</details>

<details><summary><b>Q7. What do <code>parse.key</code>, <code>key.separator</code> and <code>print.key</code> do?</b></summary>

<code>parse.key=true</code> makes the console producer read a key from each line. <code>key.separator</code> sets the character that splits key from value (producer) or is printed between them (consumer). <code>print.key=true</code> makes the console consumer show keys.
</details>

<details><summary><b>Q8. Does Kafka guarantee ordering across partitions?</b></summary>

No. Ordering is guaranteed only within a partition, which is why related records share a key.
</details>

### 🧩 Bonus questions

<details><summary><b>B1. What is a "hot partition" and how do keys cause it?</b></summary>

A partition receiving far more traffic than the others. It happens when a key has few distinct values or one key is very busy, because all records for a key go to one partition and so to one consumer.
</details>

<details><summary><b>B2. You need to grow a keyed topic from 4 to 12 partitions without breaking per-key order. What are the options?</b></summary>

Create a new topic with 12 partitions and migrate (pause producers, drain consumers, switch over), or accept a brief ordering break at the cutover point. Best practice: choose enough partitions at creation time.
</details>

<details><summary><b>B3. Can you send a record to a specific partition without a key?</b></summary>

Yes. In code, <code>new ProducerRecord&lt;&gt;(topic, partition, key, value)</code> with an explicit partition number overrides the partitioner. You can also plug in a custom <code>Partitioner</code>.
</details>

<details><summary><b>B4. Why does the producer, not the broker, decide the partition?</b></summary>

The producer sends each record directly to the broker that leads the target partition, so it must know the partition before sending. This keeps routing fast and lets the producer batch records per partition.
</details>

---

## 13. Hands-on Practice

- [ ] Create topic `customer-events` with **4 partitions**
- [ ] Produce **4** records with key `A`
- [ ] Produce **3** records with key `B`
- [ ] Consume with `print.key=true`
- [ ] Add `print.partition=true` and confirm: `A` → partition **2**, `B` → partition **0**
- [ ] Produce more `A` records and confirm their offsets keep increasing in order
- [ ] Produce records **without** keys and compare where they land
- [ ] **Bonus:** produce `Customer-101:…` with separator `-` and see the key get cut to `Customer`
- [ ] **Bonus:** create a 6-partition topic and confirm key `A` now lands in partition **4**

**Commands (Kafka 4.4):**

```bash
# Create
bin/kafka-topics.sh --bootstrap-server localhost:9092 --create \
  --topic customer-events --partitions 4 --replication-factor 1

# Produce keyed
bin/kafka-console-producer.sh --bootstrap-server localhost:9092 --topic customer-events \
  --reader-property parse.key=true --reader-property key.separator=-

# Consume with key + partition + offset
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic customer-events \
  --from-beginning \
  --formatter-property print.key=true \
  --formatter-property print.partition=true \
  --formatter-property print.offset=true
```

*(On the course's Kafka 3.x setup, use `--property` instead of `--reader-property` / `--formatter-property`, and port `1992`.)*

---

## 14. Quick Revision

1. A record = **key** (optional) + **value** (the data) + headers + timestamp.
2. **No key** → spread by the producer's keyless strategy (round-robin in theory, uniform sticky on modern Kafka).
3. **Key present** → `murmur2(key) % partitions` picks the partition.
4. **Same key + same partition count → same partition** → ordered.
5. Ordering is **per partition**, never global.
6. Changing the partition count can **remap keys**.
7. Console producer: `parse.key=true` + `key.separator`; console consumer: `print.key=true`.
8. On Kafka 4.2+: `--reader-property` (producer) and `--formatter-property` (consumer) replace `--property`.
9. Choose keys with **many distinct values** that represent the entity needing order.

📚 **References:** [KIP-1147: Improve consistency of command-line arguments](https://cwiki.apache.org/confluence/display/KAFKA/KIP-1147:+Improve+consistency+of+command-line+arguments) · [Kafka 4.4 Documentation](https://kafka.apache.org/44/)
