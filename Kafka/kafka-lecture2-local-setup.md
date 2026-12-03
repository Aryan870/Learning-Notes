# Apache Kafka – Lecture 2: Setting Up ZooKeeper and a Kafka Broker Locally

> **Practical Notes** · Local Environment Setup · Configuration · Commands · Troubleshooting

---

## 📑 Table of Contents

1. [What Are We Building?](#1-what-are-we-building)
2. [Prerequisites](#2-prerequisites)
3. [Step 1 – Start ZooKeeper](#3-step-1--start-zookeeper)
4. [Step 2 – Configure the Kafka Broker](#4-step-2--configure-the-kafka-broker)
5. [Step 3 – Start the Kafka Broker](#5-step-3--start-the-kafka-broker)
6. [How the Broker Registers with ZooKeeper](#6-how-the-broker-registers-with-zookeeper)
7. [Step 4 – Verify Everything Works](#7-step-4--verify-everything-works)
8. [Stopping and Restarting](#8-stopping-and-restarting)
9. [Quick Reference: All Commands](#9-quick-reference-all-commands)
10. [Windows Setup](#10-windows-setup)
11. [Troubleshooting](#11-troubleshooting)
12. [Modern Alternative: KRaft Mode (No ZooKeeper)](#12-modern-alternative-kraft-mode-no-zookeeper)
13. [Interview Questions & Answers](#13-interview-questions--answers)
14. [Hands-on Checklist](#14-hands-on-checklist)
15. [Quick Revision](#15-quick-revision)

---

## 🎯 Learning Objectives

- [ ] Understand the layout of the Kafka distribution
- [ ] Start a **ZooKeeper** instance
- [ ] Configure a broker: **`broker.id`**, **`listeners`**, **`auto.create.topics.enable`**
- [ ] Start a **Kafka broker** and confirm it is running
- [ ] Explain how the broker **registers with ZooKeeper**
- [ ] Know the modern **KRaft** equivalent

> ⚠️ **Version note before you start:** This lecture uses the traditional **ZooKeeper-based** setup, which works only with **Kafka 3.x or older**. Kafka **4.x has removed ZooKeeper** entirely. To follow the course exactly, download a **3.x** release (e.g. 3.9.x). If you're on 4.x, use [Section 12](#12-modern-alternative-kraft-mode-no-zookeeper) instead.

---

## 1. What Are We Building?

Two components on one machine:

| Component | Role | Port (lecture) |
|---|---|:---:|
| **ZooKeeper** | Manages and monitors the broker (traditional architecture) | `2181` |
| **Kafka Broker** | Stores records; serves producers and consumers | `1992` |

![Kafka + ZooKeeper architecture](images/01-kafka-zookeeper-architecture.jpg)

### Target architecture

```mermaid
flowchart TB
    subgraph M["Local Machine"]
      ZK["ZooKeeper<br/>port 2181"]
      B["Kafka Broker<br/>broker.id = 0<br/>port 1992"]
      B -- "registers itself" --> ZK
      ZK -. "monitors health" .-> B
    end
    PC["Producer / Consumer"] <--> B
```

![Single node, single broker](images/02-single-broker.jpg)

### Startup sequence

```mermaid
sequenceDiagram
    participant T1 as Terminal 1
    participant ZK as ZooKeeper :2181
    participant T2 as Terminal 2
    participant B as Broker 0 :1992
    T1->>ZK: 1. Start ZooKeeper
    T2->>B: 2. Start broker
    B->>ZK: 3. Register (broker.id=0)
    ZK-->>B: 4. Monitor health / coordinate
```

> 📌 This lecture uses **one broker**. Multi-broker clusters come in a later lecture.

---

## 2. Prerequisites

- ✅ Kafka distribution **downloaded and extracted** ([kafka.apache.org/downloads](https://kafka.apache.org/downloads))
- ✅ **Java** installed (Java 11 or 17 recommended)
- ✅ A terminal
- ✅ A text editor (`nano`, `vim`, VS Code…)

```bash
java -version   # confirm Java is available
```

### Kafka distribution layout

```
kafka/
├── bin/          ← shell scripts (start ZooKeeper, broker, CLI tools)
│   └── windows/  ← .bat equivalents for Windows
├── config/       ← configuration files
├── libs/         ← Kafka JAR libraries
├── logs/         ← application logs (created at runtime)
└── site-docs/    ← documentation
```

| Directory | Purpose |
|---|---|
| `bin/` | Kafka shell scripts |
| `config/` | Configuration files (`zookeeper.properties`, `server.properties`, …) |
| `libs/` | Kafka libraries |
| `logs/` | Runtime log files |
| `site-docs/` | Documentation |

> 💡 `kafka/logs/` holds **application logs** (what the server prints). The actual **topic data** lives in the folder set by `log.dirs` in `server.properties` (see 4.4). Don't confuse the two.

---

## 3. Step 1 – Start ZooKeeper

ZooKeeper must start **before** the broker in this setup.

### 3.1 Go to the `bin` directory

```bash
cd kafka/bin
```

### 3.2 Start ZooKeeper with its config file

```bash
./zookeeper-server-start.sh ../config/zookeeper.properties
```

| Part | Meaning |
|---|---|
| `zookeeper-server-start.sh` | Startup script |
| `../config/zookeeper.properties` | Config file (required argument) |

Key defaults in `zookeeper.properties`:

```properties
dataDir=/tmp/zookeeper   # where ZooKeeper stores its data
clientPort=2181          # port Kafka connects to
```

### 3.3 Verify startup

Look for lines like *(exact text varies by version)*:

```
INFO ... binding to port 0.0.0.0/0.0.0.0:2181
INFO ... Started AdminServer ...
```

> 🟢 **ZooKeeper is running on port 2181.**
> **Keep this terminal open.** Open a new terminal for the broker.

---

## 4. Step 2 – Configure the Kafka Broker

Edit `config/server.properties`:

```bash
cd kafka/config
nano server.properties
```

### 4.1 `listeners`: where the broker accepts connections

```properties
listeners=PLAINTEXT://localhost:1992
```

| Part | Meaning |
|---|---|
| `listeners` | Network endpoint(s) the broker listens on |
| `PLAINTEXT` | Protocol: no TLS encryption, no authentication (fine for local dev) |
| `localhost` | Only accept connections from this machine |
| `1992` | Broker port |

> 💡 Related: **`advertised.listeners`** is the address the broker tells clients to use. For a purely local setup it defaults to `listeners`, so you can ignore it for now. It matters with Docker or remote clients.

### 4.2 `broker.id`: the broker's identity

```properties
broker.id=0
```

- Uniquely identifies a broker in the cluster
- **Must be unique** per broker
- One broker → ID `0`

### 4.3 `auto.create.topics.enable`: explicit topic control

```properties
auto.create.topics.enable=false
```

| `true` (Kafka's default) | `false` (lecture's choice) |
|---|---|
| Producing/consuming a missing topic **auto-creates** it with default settings | Missing topic → **error**; topic is **not** created |
| A typo like `oders` silently creates a junk topic | Typos fail fast |
| Partition count/retention left to defaults | Admin/app explicitly chooses partitions, replication, retention |

> ✅ Production best practice is `false`: topics are created deliberately, with the right partition count (which matters for ordering and parallelism, per Lecture 1).

### 4.4 Settings already in the file (check them)

| Property | Default | Why it matters |
|---|---|---|
| `zookeeper.connect` | `localhost:2181` | Where the broker finds ZooKeeper. Must match `clientPort` |
| `log.dirs` | `/tmp/kafka-logs` | Where **topic data** (partition logs) is stored |
| `num.partitions` | `1` | Default partitions for auto-created topics |

> ⚠️ `/tmp` is often **wiped on reboot**, so your topics and data disappear. For anything you want to keep, point `log.dirs` (and ZooKeeper's `dataDir`) somewhere permanent.

### ✅ Configuration summary

```properties
broker.id=0
listeners=PLAINTEXT://localhost:1992
auto.create.topics.enable=false
zookeeper.connect=localhost:2181   # already present by default
```

Save the file.

---

## 5. Step 3 – Start the Kafka Broker

Open a **new terminal** (leave ZooKeeper running):

```bash
cd kafka/bin
./kafka-server-start.sh ../config/server.properties
```

| Part | Meaning |
|---|---|
| `kafka-server-start.sh` | Broker startup script |
| `../config/server.properties` | Broker config file |

### Verify startup

Look for *(text varies by version)*:

```
INFO [KafkaServer id=0] started (kafka.server.KafkaServer)
```

- `id=0` confirms your `broker.id`
- The **ZooKeeper terminal** should also log a new session/connection, which is the broker registering

> 🟢 **Broker 0 is running on port 1992.**

---

## 6. How the Broker Registers with ZooKeeper

```mermaid
sequenceDiagram
    participant B as Broker 0
    participant ZK as ZooKeeper
    B->>ZK: 1. Connect (zookeeper.connect=localhost:2181)
    B->>ZK: 2. Create ephemeral node /brokers/ids/0 (host, port)
    Note over ZK: 3. Stores broker metadata
    loop 4. Heartbeats
        B-->>ZK: session alive
    end
    Note over B,ZK: Broker crashes → session expires → /brokers/ids/0 removed → cluster knows broker 0 is gone
```

**Why register?** ZooKeeper keeps the list of **live brokers**. The registration is an **ephemeral** node: it exists only while the broker's session is alive. If the broker stops, the node vanishes and the cluster detects it is unavailable.

**What ZooKeeper does in the traditional architecture**
- Maintains the **broker list** (membership)
- **Elects the controller** (the broker that manages partition leadership)
- Stores **topic/partition configs, ACLs and quotas**

> ⚠️ **About the architecture diagram:** it shows producers getting broker IDs from ZooKeeper and ZooKeeper updating consumer offsets. That was true of very old Kafka (before ~0.9/0.10). Modern clients talk **only to brokers** via `bootstrap.servers`, and consumer offsets are stored in Kafka's internal **`__consumer_offsets`** topic. ZooKeeper is a **broker-side** dependency only.

---

## 7. Step 4 – Verify Everything Works

Run these in a **third terminal** from `kafka/bin`.

**① Confirm the broker registered in ZooKeeper**

```bash
./zookeeper-shell.sh localhost:2181 ls /brokers/ids
# Expected output ends with: [0]
```

**② Confirm both ports are listening**

```bash
ss -lntp | grep -E '2181|1992'      # Linux (add sudo to see process names)
lsof -iTCP -sTCP:LISTEN | grep -E '2181|1992'   # macOS
```

**③ Talk to the broker: create and list a topic**

Since auto-creation is off, create the topic explicitly. Note the port is **1992**, not the usual 9092.

```bash
./kafka-topics.sh --bootstrap-server localhost:1992 \
  --create --topic test-topic --partitions 3 --replication-factor 1

./kafka-topics.sh --bootstrap-server localhost:1992 --list
```

**④ (Optional) Prove auto-create is disabled**

```bash
./kafka-console-producer.sh --bootstrap-server localhost:1992 --topic does-not-exist
# Sending a message gives warnings like UNKNOWN_TOPIC_OR_PARTITION, and the topic is NOT created
```

---

## 8. Stopping and Restarting

Stop in **reverse order**: broker first, then ZooKeeper.

```bash
./kafka-server-stop.sh        # or Ctrl+C in the broker terminal
./zookeeper-server-stop.sh    # or Ctrl+C in the ZooKeeper terminal
```

> ⚠️ Stopping ZooKeeper first leaves the broker unable to reach it, causing errors and a slow, messy shutdown.

Restart in the normal order: **ZooKeeper → broker**.

---

## 9. Quick Reference: All Commands

```bash
# ── Terminal 1: ZooKeeper ─────────────────────────────
cd kafka/bin
./zookeeper-server-start.sh ../config/zookeeper.properties

# ── Edit broker config (once) ─────────────────────────
nano ../config/server.properties
#   broker.id=0
#   listeners=PLAINTEXT://localhost:1992
#   auto.create.topics.enable=false

# ── Terminal 2: Kafka broker ──────────────────────────
cd kafka/bin
./kafka-server-start.sh ../config/server.properties

# ── Terminal 3: verify ────────────────────────────────
./zookeeper-shell.sh localhost:2181 ls /brokers/ids
./kafka-topics.sh --bootstrap-server localhost:1992 --list
```

| Terminal | Runs | Keep open? |
|:---:|---|:---:|
| 1 | ZooKeeper | ✅ |
| 2 | Kafka broker | ✅ |
| 3 | CLI commands | as needed |

### 🔌 Port note: lecture vs GitHub guide

| Component | Lecture transcript | Course GitHub guide (`SetUpKafka.md`) |
|---|:---:|:---:|
| ZooKeeper | 2181 | 2181 |
| Kafka broker | **1992** | **9092** (Kafka's standard default) |

Either works. **What matters is consistency**: every client (`--bootstrap-server`, Spring Boot `bootstrap-servers`, etc.) must use the same port as `listeners`. These notes use **1992** to match the lecture. If later lectures or code samples use 9092, change one side so they match.

---

## 10. Windows Setup

Use the `.bat` scripts in `bin\windows`:

```bat
cd kafka\bin\windows

:: Terminal 1 – ZooKeeper
zookeeper-server-start.bat ..\..\config\zookeeper.properties

:: Terminal 2 – Kafka broker
kafka-server-start.bat ..\..\config\server.properties
```

- `server.properties` changes are **identical**.
- Note the path is `..\..\config` (two levels up from `bin\windows`).

> 💡 **Windows tips**
> - Extract Kafka to a **short path without spaces**, e.g. `C:\kafka`. Long paths cause *"The input line is too long"* errors.
> - Change `log.dirs` and `dataDir` to Windows paths such as `C:/kafka/data/kafka-logs` and `C:/kafka/data/zookeeper`.
> - Alternatively, run Kafka inside **WSL2** and use the Linux commands.

---

## 11. Troubleshooting

| Problem | Likely cause | Fix / check |
|---|---|---|
| ZooKeeper won't start | Port **2181** in use | `sudo lsof -i :2181`; stop the other process |
| Broker won't start | Typo in `server.properties` | Re-check each changed line; read the first `ERROR` in the log |
| Broker can't connect to ZooKeeper | ZooKeeper not running, or `zookeeper.connect` wrong | Start ZooKeeper first; confirm `localhost:2181` |
| `Address already in use` | Port **1992** taken (or an old Kafka still running) | `sudo lsof -i :1992`; `ps -ef \| grep kafka` |
| Client: `Connection refused` | Broker down or **wrong port** | Use `localhost:1992`, not 9092 |
| `UNKNOWN_TOPIC_OR_PARTITION` | Topic doesn't exist and auto-create is off | Create it with `kafka-topics.sh --create` |
| `InconsistentClusterIdException` after restart | ZooKeeper data (`/tmp/zookeeper`) wiped but Kafka data kept, or vice versa | Dev only: delete both `log.dirs` and `dataDir`, then restart |
| Java errors / `UnsupportedClassVersionError` | Java missing or too old | `java -version`; install Java 11 or 17 |
| Windows: *input line is too long* | Kafka extracted to a long path | Move to `C:\kafka` |

**Useful commands**

```bash
java -version                       # Java installed?
ss -lntp | grep -E '2181|1992'      # Ports listening?
sudo lsof -i :1992                  # Who is using the port?
ps -ef | grep kafka                 # Kafka/ZooKeeper processes running?
```

---

## 12. Modern Alternative: KRaft Mode (No ZooKeeper)

In **KRaft** mode, Kafka manages its own metadata using the Raft protocol. There's **one process** instead of two, and no ZooKeeper.

| | ZooKeeper mode (this lecture) | KRaft mode |
|---|---|---|
| Processes | ZooKeeper + broker | Broker only (acts as its own controller) |
| Metadata stored in | ZooKeeper | Kafka's internal metadata log |
| Kafka versions | ≤ 3.x | 3.3+ production-ready; **only option in 4.x** |
| Extra step | — | Format storage once with a cluster ID |

**KRaft quick start (Kafka 4.x)** from the Kafka folder:

```bash
# 1. Generate a cluster ID
KAFKA_CLUSTER_ID="$(bin/kafka-storage.sh random-uuid)"

# 2. Format the storage directory (once)
bin/kafka-storage.sh format --standalone -t "$KAFKA_CLUSTER_ID" -c config/server.properties

# 3. Start the broker
bin/kafka-server-start.sh config/server.properties
```

> On Kafka 3.x the KRaft config is at `config/kraft/server.properties`. Commands differ slightly between versions, so follow the [official quickstart](https://kafka.apache.org/quickstart) for the exact release you downloaded.

**Docker one-liner (KRaft, port 9092):**

```bash
docker run -d --name kafka -p 9092:9092 apache/kafka:latest
```

---

## 13. Interview Questions & Answers

<details><summary><b>Q1. What is ZooKeeper's role in Kafka?</b></summary>

In the traditional architecture it maintains the list of live brokers, elects the controller, stores cluster metadata (topic configs, ACLs, quotas) and detects broker failures.
</details>

<details><summary><b>Q2. Which port does ZooKeeper use here?</b></summary>

2181 (its standard client port).
</details>

<details><summary><b>Q3. What is a Kafka broker?</b></summary>

A Kafka server that stores records and handles requests from producers and consumers.
</details>

<details><summary><b>Q4. What is <code>broker.id</code> for?</b></summary>

It uniquely identifies a broker within the cluster. Two brokers with the same ID cannot both register.
</details>

<details><summary><b>Q5. Why configure <code>listeners</code>?</b></summary>

To define the protocol, host and port on which the broker accepts client connections.
</details>

<details><summary><b>Q6. What does <code>auto.create.topics.enable=false</code> do, and why use it?</b></summary>

It stops Kafka from creating a topic automatically when a client uses a non-existent topic. It prevents typo topics and forces deliberate choices for partitions, replication and retention.
</details>

<details><summary><b>Q7. Why start ZooKeeper before Kafka?</b></summary>

The broker must connect to ZooKeeper at startup to register itself and take part in cluster coordination. Without it, the broker can't start.
</details>

<details><summary><b>Q8. Is ZooKeeper mandatory in modern Kafka?</b></summary>

No. KRaft mode manages metadata inside Kafka, and Kafka 4.x supports only KRaft.
</details>

<details><summary><b>Q9. Can several brokers run on one machine?</b></summary>

Yes, if each has a unique <code>broker.id</code>, its own listener port and its own <code>log.dirs</code>.
</details>

<details><summary><b>Q10. What happens when a broker starts?</b></summary>

It reads its config, loads its log directories, connects to ZooKeeper, registers itself under <code>/brokers/ids/&lt;id&gt;</code> and begins accepting client connections on its listener.
</details>

### 🧩 Bonus questions

<details><summary><b>B1. How does ZooKeeper detect that a broker has died?</b></summary>

The broker's registration is an ephemeral node tied to its session. When heartbeats stop and the session times out, ZooKeeper deletes the node, and the controller reacts (e.g. moves partition leadership).
</details>

<details><summary><b>B2. What's the difference between <code>listeners</code> and <code>advertised.listeners</code>?</b></summary>

<code>listeners</code> is where the broker binds and listens. <code>advertised.listeners</code> is the address it gives clients to connect back to. They differ in Docker/cloud setups, where the internal bind address isn't reachable from outside.
</details>

<details><summary><b>B3. Do Kafka clients connect to ZooKeeper?</b></summary>

Not in modern Kafka. Producers, consumers and admin tools connect only to brokers via <code>bootstrap.servers</code>; offsets are stored in the <code>__consumer_offsets</code> topic.
</details>

<details><summary><b>B4. Your topics vanished after rebooting your laptop. Why?</b></summary>

<code>log.dirs</code> (and ZooKeeper's <code>dataDir</code>) default to <code>/tmp</code>, which many systems clear on reboot.
</details>

---

## 14. Hands-on Checklist

- [ ] Verify Java with `java -version`
- [ ] Locate the extracted Kafka **3.x** distribution
- [ ] `cd` into `kafka/bin`
- [ ] Start ZooKeeper on port **2181**
- [ ] Check ZooKeeper's startup logs
- [ ] Set `broker.id=0`
- [ ] Set `listeners=PLAINTEXT://localhost:1992`
- [ ] Set `auto.create.topics.enable=false`
- [ ] Start the broker in a **second** terminal
- [ ] Confirm registration: `zookeeper-shell.sh localhost:2181 ls /brokers/ids` → `[0]`
- [ ] Create `test-topic` on `localhost:1992` and list it
- [ ] Stop the broker, then ZooKeeper, in that order

---

## 15. Quick Revision

| Concept | Key point |
|---|---|
| **ZooKeeper** | Manages and monitors brokers (traditional architecture); port **2181** |
| **Broker** | Server that stores and serves records; port **1992** here (9092 is the norm) |
| **`broker.id`** | Unique broker identifier (`0`) |
| **`listeners`** | Network endpoint the broker accepts connections on |
| **`auto.create.topics.enable=false`** | Topics must be created explicitly |
| **`zookeeper.connect`** | Tells the broker where ZooKeeper is |
| **`log.dirs`** | Where topic data lives (default `/tmp`, so not permanent) |
| **Registration** | Broker creates an ephemeral node `/brokers/ids/0` in ZooKeeper |
| **Start order** | ZooKeeper → broker; **stop** in reverse |
| **KRaft** | Modern mode without ZooKeeper; required in Kafka 4.x |

📚 Reference: [Apache Kafka Documentation](https://kafka.apache.org/documentation/) · Course GitHub – `SetUpKafka.md`
