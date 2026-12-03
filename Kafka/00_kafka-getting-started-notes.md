# Apache Kafka – Getting Started & Core Concepts

> **Study Notes** · Lectures 1 & 2 · Introduction to Kafka, Event Streaming Architecture, Kafka Components and Client APIs

---

## 📑 Table of Contents

1. [Evolution of Software Architecture](#1-evolution-of-software-architecture)
2. [Why Do We Need Kafka?](#2-why-do-we-need-kafka)
3. [What Is an Event Streaming Platform?](#3-what-is-an-event-streaming-platform)
4. [Kafka vs Traditional Messaging Systems](#4-kafka-vs-traditional-messaging-systems)
5. [Real-World Use Cases](#5-real-world-use-cases)
6. [Kafka Architecture: Cluster, Broker, ZooKeeper/KRaft](#6-kafka-architecture)
7. [The Four Kafka Client APIs](#7-the-four-kafka-client-apis)
8. [Complete Conceptual Architecture](#8-complete-conceptual-architecture)
9. [Terminology – Quick Revision](#9-terminology--quick-revision)
10. [Common Misconceptions](#10-common-misconceptions)
11. [Knowledge Check (with answers)](#11-knowledge-check)
12. [Hands-on Practice: Spring Boot](#12-hands-on-practice-spring-boot)
13. [Recommended Learning Path](#13-recommended-learning-path)

---

## 🎯 Learning Objectives

By the end of these notes you should be able to:

- [ ] Explain why architectures moved from **monoliths → microservices → event-driven microservices**
- [ ] Define an **event streaming platform** and its three core principles
- [ ] Contrast Kafka with a **traditional message queue** (persistence, offsets, replay)
- [ ] Describe the roles of **cluster, broker, ZooKeeper and KRaft**
- [ ] Name the **four client APIs** and pick the right one for a scenario

---

# Part 1 · Introduction to Apache Kafka

## 1. Evolution of Software Architecture

To understand *why* Kafka exists, start with how application architecture evolved.

### 1.1 Monolithic Architecture

A **monolith** packages all business functionality into a **single application**.

![Monolithic architecture – modules share one runtime and one database](images/01-monolith.jpg)

**Example – an e-commerce app** containing:

| Module | Responsibility |
|---|---|
| Order | Manages customer orders |
| Payment | Handles payments |
| Inventory | Manages product stock |
| Notification | Sends notifications to customers |

All modules:
- live inside **one application**
- share **the same database**
- are **deployed together**

#### ⚠️ Limitations

| # | Problem | What it means |
|---|---|---|
| 1 | **Scalability** | To scale one feature, you scale the whole app |
| 2 | **Tight coupling** | A change in one module can break another |
| 3 | **Deployment complexity** | A one-line fix means redeploying everything |
| 4 | **Maintenance** | Codebase becomes hard to manage as it grows |
| 5 | **Performance bottlenecks** | One heavy workload slows the entire app |

### 1.2 Microservices Architecture

The application is split into **small, independent services**, each owning one business capability.

![Microservices – each service owns its own database](images/02-microservices.jpg)

**Characteristics**
- Independent business functionality per service
- Developed and **deployed independently**
- Each service can have **its own database**
- Services talk via **APIs or messaging**
- Each service **scales independently**

### 1.3 The Problem: Direct Service-to-Service Communication

When services call each other directly, connections multiply as services grow:

```mermaid
flowchart LR
    Order <--> Payment
    Payment <--> Inventory
    Order <--> Notification
    Inventory <--> Notification
    Order <--> Inventory
    Payment <--> Notification
```

With *n* services, there can be up to *n(n−1)/2* point-to-point links. This tangled web is often called **"spaghetti architecture"** — every service must know about (and wait on) others.

---

## 2. Why Do We Need Kafka?

Modern applications need more than synchronous request–response:

| Need | Example |
|---|---|
| ⚡ Real-time notifications | "Your order has shipped" |
| 🔄 Real-time event processing | Fraud detection on each transaction |
| 📨 Asynchronous communication | Order service doesn't wait for email to send |
| 🧩 Loose coupling | Services don't know each other's internals |
| 💾 Reliable event storage | Events kept and re-readable |
| 🚀 High throughput | Millions of events per second |

**Solution:** put an **Event Streaming Platform** in the middle. Services stop talking to each other directly; they talk *through* the platform.

Each microservice can have three parts:

1. **API** – handles incoming requests
2. **Event Producer** – publishes events
3. **Event Consumer** – reads events and acts on them

### Example flow: Online order

```mermaid
sequenceDiagram
    participant C as Customer
    participant O as Order Service
    participant K as Kafka (orders topic)
    participant P as Payment Service
    participant I as Inventory Service
    participant N as Notification Service

    C->>O: Place order (API call)
    O->>K: Publish OrderCreated
    K-->>P: OrderCreated
    K-->>I: OrderCreated
    K-->>N: OrderCreated
    P->>P: Process payment
    I->>I: Update stock
    N->>N: Send confirmation
```

The services **don't need to know each other's implementation**. This style is called **Event-Driven Microservices Architecture**.

![Event-driven architecture with Kafka as the event bus](images/03-event-driven.jpg)

---

## 3. What Is an Event Streaming Platform?

An event streaming platform lets applications:

- **Produce** streams of records (events)
- **Consume** streams of records
- **Store** streams of events durably
- **Process** events in real time

> 💡 Think of it as an **advanced messaging system + persistent log + stream processing**.

### The Three Fundamental Principles

#### ① Publish / Subscribe (Pub/Sub)
- Producers **publish** events; consumers **subscribe** and read them.
- The producer **does not know** who will consume the event.
- *Example:* Order Service publishes `OrderCreated` → Payment, Inventory and Notification each consume it independently.

#### ② Persistent Event Storage
- Events are **stored for a configurable retention period**, not deleted on read.
- Events can be **read again** when needed.
- Events are **replicated across servers** for fault tolerance and availability.

#### ③ Real-Time Event Processing
- Events are processed **as they happen**, not in periodic batches.
- *Example:* A bank flags a suspicious transaction and raises an alert immediately.

### Apache Kafka

> **Apache Kafka** is an **open-source, distributed event streaming platform** built on these three principles.
> Official site: <https://kafka.apache.org>

Kafka acts as **middleware** between microservices so they can exchange events **without direct dependencies**.

---

# Part 2 · Kafka vs Traditional Messaging Systems

## 4. Kafka vs Traditional Messaging Systems

**Is Kafka just another message queue?** → **No.** It goes well beyond one.

### 4.0 Comparison at a Glance

| Feature | Traditional Messaging (e.g. queue) | Apache Kafka |
|---|---|---|
| Persistence | Often transient | **Persistent** log storage |
| Deletion | Removed after ack/consumption | Kept per **retention policy** |
| Modification | System-dependent | Events are **immutable** |
| Consumer tracking | Broker-managed | **Consumer tracks offsets** |
| Consumer access | Can target specific consumers | Any authorized consumer can read the topic |
| Architecture | Varies | **Distributed** by design |
| Replay | Limited / system-dependent | **Replay** any retained event |

### 4.1 Message Persistence

```mermaid
flowchart LR
    subgraph Q["Traditional Queue"]
      direction LR
      P1[Producer] --> B1[(Broker)] --> C1[Consumer]
      C1 -- ack --> B1
      B1 -. deletes message .-> X1[🗑️]
    end
    subgraph K["Kafka"]
      direction LR
      P2[Producer] --> L[(Append-only Log)] --> C2[Consumer]
      L -. kept until retention expires .-> R[⏳]
    end
```

| Traditional queue | Kafka |
|---|---|
| 1. Producer sends message | 1. Producer publishes event |
| 2. Consumer reads it | 2. Kafka appends it to its log |
| 3. Consumer acknowledges | 3. Consumers read it |
| 4. Broker **deletes** it | 4. Event **stays** per retention policy |

> ❗ **Key point:** Kafka does **not** delete an event just because a consumer read it.

### 4.2 Immutable Events

Once written, an event **cannot be changed in place**.
- Existing records stay unchanged
- New information is **appended** as a new event
- Consumers can always re-read the original

> 💡 To "update" an order, you publish a new event (e.g. `OrderUpdated`) — you don't edit `OrderCreated`.

### 4.3 Consumer Offset Management ⭐

One of the most important differences.

- **Traditional:** the broker manages acknowledgment and deletion.
- **Kafka:** each consumer tracks **where it is** using an **offset**.

> **Offset** = the position of a record within a **partition**.

| Offset | Event |
|:---:|---|
| 0 | Order Created |
| 1 | Payment Initiated |
| 2 | Payment Completed ← *last processed* |
| 3 | Order Shipped ← *next to read* |
| 4 | Order Delivered |

- Processed offset 2 → continue from **offset 3**.
- Can also **seek back** to an earlier offset and **replay** — as long as those records are still retained.

```
Partition 0:  [0][1][2][3][4][5] ...
                     ▲     ▲
         Consumer A ─┘     └─ Consumer B   (each has its own position)
```

### 4.4 Consumer Independence

Reading doesn't remove the event, so **many consumers can read the same event**, each at its own pace. An `OrderCreated` event can feed:

- Payment Service
- Inventory Service
- Notification Service
- Analytics Service

Each keeps **its own consumption position**.

### 4.5 Distributed System Architecture

Kafka is designed to run across many machines and supports:
**multiple brokers · partitioning · replication · fault tolerance · horizontal scalability · distributed processing**

> 🔑 **Key takeaway:** Kafka is **not just a messaging system**. It is a **distributed event streaming platform** offering **persistent storage, replayability, and real-time processing**.

---

# Part 3 · Real-World Use Cases

## 5. Real-World Use Cases

| Industry | Example uses |
|---|---|
| 🚕 **Transportation** | Live driver location · ride status notifications · driver/passenger updates · trip analytics |
| 🍔 **Food Delivery** | Live order tracking · delivery partner location · order status alerts · restaurant order processing |
| 🛒 **Retail & E-commerce** | Real-time sales notifications · personalized recommendations · order tracking · inventory updates |
| 🏦 **Banking & Finance** | Real-time fraud detection · suspicious transaction alerts · transaction monitoring · product notifications |

> 💡 Common thread: **many independent systems reacting to the same stream of events, in real time.**

---

# Part 4 · Kafka Architecture & Terminology

## 6. Kafka Architecture

![Kafka cluster with brokers, partitions, leader/follower replicas and consumer groups](images/04-kafka-cluster.jpg)

### 6.1 Kafka Cluster

A **cluster** is a **group of Kafka brokers** working together as one distributed system.

**Benefits:** high availability · fault tolerance · scalability · distributed storage · load distribution

### 6.2 Kafka Broker

A **broker** is a **Kafka server** that stores data and serves client requests.

**Responsibilities**
- Receives records from **producers**
- Stores them in **topics** and **partitions**
- Serves records to **consumers**
- Participates in **replication**
- Handles client requests

```mermaid
flowchart TB
    subgraph Cluster["Kafka Cluster"]
      B1["Broker 1<br/>(Kafka Server)"]
      B2["Broker 2<br/>(Kafka Server)"]
      B3["Broker 3<br/>(Kafka Server)"]
    end
    Prod[Producers] --> Cluster
    Cluster --> Cons[Consumers]
```

### 6.3 ZooKeeper → KRaft

| | ZooKeeper (traditional) | KRaft (modern) |
|---|---|---|
| What | External coordination service | Kafka's **built-in** metadata mode (Kafka Raft) |
| Tracks | Broker health, cluster metadata, membership, coordination | Same, managed inside Kafka itself |
| Extra system to run? | ✅ Yes | ❌ No |

> ⚠️ **Modern Kafka note:** The lecture describes the ZooKeeper-based setup. Modern Kafka uses **KRaft**, so **ZooKeeper is no longer required** (and Kafka 4.x removes ZooKeeper support entirely). Learn ZooKeeper for context; use KRaft in new projects.

---

## 7. The Four Kafka Client APIs

| API | Purpose | One-liner | Example |
|---|---|---|---|
| **Producer** | Write | Sends data **into** Kafka | Publish order event |
| **Consumer** | Read | Reads data **from** Kafka | Process order event |
| **Connect** | Integrate | Moves data **between** Kafka and external systems | MySQL → Kafka |
| **Streams** | Process | **Transforms** data inside Kafka | Calculate transaction totals |

> 🎓 This course focuses mainly on **Producer** and **Consumer** APIs.

### 7.1 Producer API

A **producer publishes records to Kafka topics.**

![Kafka producer: serializer → partitioner → broker](images/05-producer.jpg)

**Responsibilities**
- Creates records
- Sends them to brokers
- Specifies the **target topic**
- Can set a **record key** (records with the same key go to the same partition → ordering per key)
- Handles **acknowledgments and retries** per configuration

**Example event** published by Order Service to topic `orders`:

```json
{
  "eventType": "ORDER_CREATED",
  "orderId": 101,
  "customerId": 501,
  "amount": 2500
}
```

```java
// Plain Java producer (illustrative)
ProducerRecord<String, String> record =
    new ProducerRecord<>("orders", "101", orderJson); // topic, key, value
producer.send(record);
```

### 7.2 Consumer API

A **consumer reads records from Kafka topics.**

![Consumer groups reading from topics and partitions](images/06-consumer-groups.jpg)

**Responsibilities**
- **Subscribes** to topics
- **Reads** records
- **Processes** them
- **Tracks its position** using offsets

**Example:** Payment Service consumes `orders`:

```java
consumer.subscribe(List.of("orders"));
while (true) {
    ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(100));
    for (ConsumerRecord<String, String> r : records) {
        System.out.printf("offset=%d key=%s value=%s%n", r.offset(), r.key(), r.value());
    }
}
```

> A consumer reads **independently** of other consumers. (Consumer *groups* — shown in the diagram — are covered in upcoming lectures.)

### 7.3 Connect API

**Kafka Connect** moves data between Kafka and external systems **without writing custom producer/consumer code** for every integration.

![Kafka Connect: source connectors in, sink connectors out](images/07-kafka-connect.jpg)

| Connector | Direction | Examples |
|---|---|---|
| **Source** | External system → **Kafka** | Database → Kafka · File system → Kafka · MySQL customer table → topic |
| **Sink** | **Kafka** → External system | Kafka → Database · Kafka → File system · Kafka → Elasticsearch |

> 🧠 **Memory trick:** **So**urce = data comes **So**urced *into* Kafka. **Si**nk = data **si**nks *out* of Kafka (like water down a sink).

### 7.4 Streams API

**Kafka Streams** is a library to **process and transform** data in Kafka topics.

Supported operations: **filter · map · aggregate · join · windowed operations · complex event processing**

![Kafka Streams topology: source topics → processors with state stores → output topics](images/08-streams-topology.jpg)

**Example – total per account**

Input topic `transactions`:
```json
{"accountId": 101, "amount": 500}
{"accountId": 101, "amount": 1000}
{"accountId": 102, "amount": 700}
```

Pipeline:
```mermaid
flowchart LR
    A[Read transactions] --> B[Group by accountId] --> C[Sum amount] --> D[Publish to output topic]
```

Output topic:
```json
{"accountId": 101, "totalAmount": 1500}
{"accountId": 102, "totalAmount": 700}
```

```java
// Kafka Streams sketch (illustrative)
builder.stream("transactions", Consumed.with(Serdes.String(), txnSerde))
       .groupBy((k, txn) -> txn.getAccountId())
       .aggregate(() -> 0L, (acct, txn, total) -> total + txn.getAmount(), ...)
       .toStream()
       .to("account-totals");
```

---

# Part 5 · Putting It All Together

## 8. Complete Conceptual Architecture

![Kafka ecosystem: producers, Connect source/sink, Streams, Schema Registry](images/09-ecosystem.jpg)

**End-to-end data flow**

1. **Producer** applications generate events
2. Events are published to **brokers**
3. Kafka stores them in **topics**
4. **Consumer** applications read them
5. **Kafka Connect** brings data in from sources and out to sinks
6. **Kafka Streams** processes and transforms event streams

```mermaid
flowchart LR
    DS[(Data Sources)] --> SC[Connect<br/>Source]
    PA[Producer App] --> KC
    SC --> KC{{Kafka Cluster<br/>topics · partitions}}
    KC <--> KS[Kafka Streams App]
    KC --> CA[Consumer App]
    KC --> SK[Connect<br/>Sink]
    SK --> DT[(Data Sinks)]
```

> ℹ️ The ecosystem diagram also shows a **Schema Registry** — a companion service (not part of core Apache Kafka) that stores message schemas (Avro/JSON/Protobuf) so producers and consumers agree on data format.

---

## 9. Terminology – Quick Revision

| Term | Meaning |
|---|---|
| **Apache Kafka** | Distributed event streaming platform |
| **Event / Record** | Something that happened (key, value, timestamp, headers) |
| **Producer** | App that publishes events |
| **Consumer** | App that reads events |
| **Broker** | A Kafka server |
| **Cluster** | Group of brokers |
| **Topic** | Named category/stream of records |
| **Partition** | Ordered, distributed subdivision of a topic |
| **Offset** | Position of a record within a partition |
| **Retention** | How long Kafka keeps events (time- or size-based) |
| **Replication** | Copies of partitions across brokers for fault tolerance |
| **ZooKeeper** | Traditional cluster coordination service |
| **KRaft** | Kafka's built-in metadata management mode |
| **Kafka Connect** | Data integration framework |
| **Source Connector** | Imports external data **into** Kafka |
| **Sink Connector** | Exports Kafka data **to** external systems |
| **Kafka Streams** | Library for processing event streams |

> 📌 **Topics, partitions and consumer groups** are foundational — they're covered in depth in upcoming lectures.

---

## 10. Common Misconceptions

| ❌ Myth | ✅ Reality |
|---|---|
| Kafka deletes a message once it's consumed | Events stay until **retention** expires |
| Kafka is just a message queue | It's a **distributed, persistent, replayable** event log |
| The broker tracks what each consumer read | **Consumers track offsets** (committed back to Kafka) |
| You can edit an event in Kafka | Events are **immutable**; append a new one instead |
| Kafka always needs ZooKeeper | Modern Kafka runs in **KRaft** mode without it |
| Kafka replaces your database | It complements databases; it's a streaming log, not a query engine |

---

## 11. Knowledge Check

Try each question first, then expand the answer.

**1. What is the primary purpose of Apache Kafka?**
- A) Replace relational databases
- B) Provide distributed event streaming
- C) Develop frontend applications
- D) Manage application authentication

<details><summary>Answer</summary>

**B** — Kafka is a distributed event streaming platform.
</details>

**2. Which architecture separates an application into independent services?**
- A) Monolithic  B) Layered  C) Microservices  D) Client-server only

<details><summary>Answer</summary>

**C** — Microservices.
</details>

**3. What happens to a Kafka event after a consumer reads it?**
- A) Always deleted  B) Modified  C) Remains according to retention policy  D) Moved to another broker

<details><summary>Answer</summary>

**C** — Reading doesn't delete; retention policy decides.
</details>

**4. Who tracks the consumption position in Kafka?**
- A) Producer  B) Consumer  C) ZooKeeper only  D) Database

<details><summary>Answer</summary>

**B** — The consumer, via offsets.
</details>

**5. Which connector imports data from MySQL into Kafka?**
- A) Sink Connector  B) Source Connector  C) Streams API  D) Consumer API

<details><summary>Answer</summary>

**B** — Source connector (external → Kafka).
</details>

**6. Which API is used for transforming Kafka streams?**
- A) Producer API  B) Consumer API  C) Connect API  D) Streams API

<details><summary>Answer</summary>

**D** — Streams API.
</details>

**7. What is a Kafka broker?**
- A) Client library  B) A Kafka server  C) Database table  D) Message format

<details><summary>Answer</summary>

**B** — A Kafka server.
</details>

**8. What is KRaft?**
- A) Producer protocol  B) Database engine  C) Kafka's built-in metadata management mode  D) Consumer offset

<details><summary>Answer</summary>

**C** — Kafka Raft metadata mode, replacing ZooKeeper.
</details>

### 🧩 Bonus: scenario questions

<details><summary>A new Analytics service needs <b>all orders from the past 3 days</b>. Possible in Kafka?</summary>

Yes, if retention ≥ 3 days. The new consumer starts from an earlier offset (e.g. `earliest`) and replays the retained events — other consumers are unaffected.
</details>

<details><summary>You need to copy every event in <code>orders</code> into Elasticsearch with no custom code. Which API?</summary>

Kafka Connect with a **sink** connector (Elasticsearch sink).
</details>

<details><summary>You need to flag accounts with more than 5 transactions per minute. Which API?</summary>

Kafka **Streams** — a windowed aggregation (count per account per 1-minute window), then filter count > 5.
</details>

---

## 12. Hands-on Practice: Spring Boot

Build a tiny **Order Producer → Payment Consumer** to connect the theory to real code.

```mermaid
flowchart LR
    U[POST /orders] --> OS[order-service<br/>KafkaTemplate]
    OS -- OrderCreated --> T[(topic: orders)]
    T --> PS[payment-service<br/>@KafkaListener]
```

**Step 1 – Run Kafka locally (KRaft, no ZooKeeper)**

```bash
docker run -d --name kafka -p 9092:9092 apache/kafka:latest
```

**Step 2 – Dependency (both services)**

```xml
<dependency>
  <groupId>org.springframework.kafka</groupId>
  <artifactId>spring-kafka</artifactId>
</dependency>
```

**Step 3 – `application.yml`**

```yaml
spring:
  kafka:
    bootstrap-servers: localhost:9092
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
    consumer:
      group-id: payment-service
      auto-offset-reset: earliest
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.JsonDeserializer
      properties:
        spring.json.trusted.packages: "*"
```

**Step 4 – Producer (order-service)**

```java
public record OrderCreated(String eventType, long orderId, long customerId, long amount) {}

@RestController
@RequiredArgsConstructor
public class OrderController {
    private final KafkaTemplate<String, OrderCreated> kafkaTemplate;

    @PostMapping("/orders")
    public String create(@RequestBody OrderCreated order) {
        kafkaTemplate.send("orders", String.valueOf(order.orderId()), order);
        return "Order published";
    }
}
```

**Step 5 – Consumer (payment-service)**

```java
@Component
public class PaymentListener {
    @KafkaListener(topics = "orders", groupId = "payment-service")
    public void onOrder(OrderCreated event) {
        System.out.println("Processing payment for order " + event.orderId());
    }
}
```

**Experiments to try**
1. Send a few orders, stop the consumer, send more, restart it → it **resumes from its committed offset**.
2. Start a second app with a **different `group-id`** → it reads **all** events independently.
3. Use a new group with `auto-offset-reset: earliest` → watch it **replay** history.

---

## 13. Recommended Learning Path

| Step | Topic |
|:---:|---|
| 1 | Topics and Partitions |
| 2 | Producer internals & configuration (acks, retries, batching, keys) |
| 3 | Consumers and Consumer Groups |
| 4 | Offset management & acknowledgment |
| 5 | Replication, Leaders and Followers |
| 6 | Delivery semantics: at-most-once, at-least-once, exactly-once |
| 7 | Kafka Connect and Kafka Streams |
| 8 | Architecture, performance and fault tolerance |

📚 **Official resource:** [Apache Kafka Documentation](https://kafka.apache.org/documentation/)

---

## 📝 One-Page Summary

- Monoliths are hard to scale and deploy → **microservices** split them up.
- Direct service calls create **spaghetti** → route communication through an **event streaming platform**.
- Event streaming = **Pub/Sub + persistent storage + real-time processing**.
- **Kafka** keeps events by **retention**, not by consumption; events are **immutable**; consumers track **offsets** and can **replay**.
- A **cluster** is a set of **brokers**; metadata is managed by **KRaft** (formerly ZooKeeper).
- **4 APIs:** **Producer** (write), **Consumer** (read), **Connect** (integrate), **Streams** (process).
