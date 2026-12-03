# 📘 Software & Software Engineering: Study Notes

> **Unit:** Introduction to Software Engineering
> **Covers:** What software is · Roles of software · Functions · Categories/Applications · Program vs. Software · What software engineering is

---

## 📑 Table of Contents

1. [What is Software?](#1-what-is-software)
2. [Roles of Software](#2-roles-of-software-evolutionary-role)
3. [Functions Provided by Software](#3-functions-provided-by-software)
4. [Categories / Applications of Software](#4-categories--applications-of-computer-software)
5. [Layers of Software](#5-layers-of-software-how-software-works)
6. [Program vs. Software](#6-program-vs-software)
7. [What is Software Engineering?](#7-what-is-software-engineering)
8. [Coding vs. Software Engineering](#8-coding-vs-software-engineering)
9. [Quick Revision Sheet](#9-quick-revision-sheet)
10. [Self-Test Questions](#10-self-test-questions)

---

## 1. What is Software?

### 📝 Exam Definition

Software is made up of three parts:

1. **Instructions (computer programs)** that, when executed, provide the desired features, function and performance.
2. **Data structures** that enable the programs to adequately manipulate information.
3. **Documents** that describe the operation and use of the programs.

> 💡 **Memory trick: "P-D-D"** → **P**rograms + **D**ata structures + **D**ocuments

### 🧠 Simple Explanation

Software is a collection of **instructions, data and programs** that tell a computer **what to do and how to do it**.

| Hardware                                  | Software                                   |
| ----------------------------------------- | ------------------------------------------ |
| The physical **body** of the computer     | The **mind** of the computer               |
| Screen, keyboard, processor, memory chips | Invisible rules and logic                  |
| Tangible (you can touch it)               | Intangible (you cannot touch it)           |
| Wears out over time                       | Does not wear out, but can become outdated |

Without software, a laptop or phone is just an expensive block of metal, glass and silicon.

### ❓ Why Does Software Exist?

- Hardware understands only electrical signals: **on (`1`)** and **off (`0`)**.
- Humans do not think in billions of 1s and 0s.
- **Software bridges this gap.** It turns human goals (sending a message, editing a photo, making a bank transfer) into step-by-step instructions the processor can run millions of times per second.

### ⭐ Key Characteristics of Software

- **Intangible:** it has no physical form.
- **Copyable:** it can be copied endlessly at almost no cost.
- **Updatable:** it can be changed over the internet to give existing hardware new abilities.
- **Stored intelligence:** it captures human logic in a form a machine can run.

---

## 2. Roles of Software (Evolutionary Role)

Software plays **two roles**:

### 🅰️ Role 1: Software as a **Product**

- It **delivers the computing potential** of computer hardware.
- More broadly, it delivers the potential of a **network of computers** that can be reached from local hardware.
- _Example:_ MS Word, a mobile game or a banking app delivered to a user.

### 🅱️ Role 2: Software as a **Vehicle / Platform**

Software is the **vehicle used to deliver the product**. It acts as the basis for:

| Purpose                                    | Example                                           |
| ------------------------------------------ | ------------------------------------------------- |
| **Control of the computer**                | Operating systems (Windows, Linux)                |
| **Communication of information**           | Networking software                               |
| **Creation and control of other programs** | Software tools and environments (compilers, IDEs) |

> 💡 **Memory trick:** Software is both the **parcel** (product) and the **delivery truck** (vehicle).

---

## 3. Functions Provided by Software

1. **Delivers information/data:** information is the most important product of software.
2. **Gateway to worldwide information:** gives access to information across the world (e.g., the internet, browsers).
3. **Means of exchanging information:** email, messaging, file sharing.
4. **Manages business information:** helps businesses store, process and use their data.

> 💡 **Memory trick: "D-G-E-M"** → **D**elivers · **G**ateway · **E**xchange · **M**anages

---

## 4. Categories / Applications of Computer Software

> 📌 This question may be asked as **"Explain various applications of software"** or **"Explain the categories of computer software"**. The answer is the same.

There are **8 categories**:

### 1️⃣ System Software

- A collection of programs written **to service other programs**.
- **Examples:** compilers, editors, file management utilities, operating systems.

### 2️⃣ Real-Time Software

- Software that **monitors, analyzes or controls real-world events as they happen**.
- **Example:** real-time manufacturing process control.

### 3️⃣ Business Software

- **Business information processing** is the **largest single software application area**.
- Accesses one or more **large databases** containing business information.
- **Examples:** payroll, inventory, accounts.

### 4️⃣ Engineering & Scientific Software

- Used for **engineering and scientific development**.
- Includes **CASE tools** and **system simulations**.
- **Examples:** LEX, YACC, CAD, CAM.

### 5️⃣ Embedded Software

- Resides in **read-only memory (ROM)**.
- Controls **products and systems** for consumer and industrial markets.
- **Examples:** digital functions in a car, such as fuel control, dashboard displays and braking systems; also washing machines and microwaves.

### 6️⃣ Personal Computer Software

- Improves personal computers and gives the user **more control**.
- **Examples:** computer graphics, multimedia, text editors.

### 7️⃣ Web-Based Software

- Web pages retrieved by a browser are software that contain **executable instructions** (e.g., CGI, HTML, Perl, Java) **and data**.
- **Examples:** online shopping sites, web email.

### 8️⃣ Artificial Intelligence (AI) Software

- Uses **non-numerical algorithms** to solve **complex problems** that cannot be solved by simple calculation or straightforward analysis.
- **Examples:** expert systems, pattern recognition.

### 📊 Summary Table

| #   | Category                 | Key Idea                         | Example             |
| --- | ------------------------ | -------------------------------- | ------------------- |
| 1   | System                   | Serves other programs            | Compiler, OS        |
| 2   | Real-time                | Reacts to events as they occur   | Process control     |
| 3   | Business                 | Largest area; uses big databases | Payroll             |
| 4   | Engineering & Scientific | CASE tools, simulations          | CAD, CAM, LEX, YACC |
| 5   | Embedded                 | Lives in ROM, controls devices   | Car braking system  |
| 6   | Personal Computer        | Gives users control on a PC      | Text editor         |
| 7   | Web-based                | Browser pages with code and data | HTML/Java pages     |
| 8   | AI                       | Non-numerical algorithms         | Expert systems      |

> 💡 **Memory trick: "Some Real Businesses Engineer Every Personal Web AI"**
> **S**ystem · **R**eal-time · **B**usiness · **E**ngineering · **E**mbedded · **P**ersonal · **W**eb · **AI**

---

## 5. Layers of Software (How Software Works)

Software is organized in layers, from closest to the hardware up to what the user sees:

```
┌─────────────────────────────────────────┐
│  3. APPLICATION SOFTWARE  (user sees)   │  Chrome, WhatsApp, banking apps
├─────────────────────────────────────────┤
│  2. MIDDLEWARE & DEVELOPMENT SOFTWARE   │  Databases, compilers, interpreters
├─────────────────────────────────────────┤
│  1. SYSTEM SOFTWARE  (foundation)       │  OS, device drivers
├─────────────────────────────────────────┤
│           HARDWARE                      │  CPU, memory, screen
└─────────────────────────────────────────┘
```

### Layer 1: System Software (The Foundation)

Talks directly to the hardware and manages the computer's resources.

- **Operating systems:** Windows, macOS, Linux, Android, iOS. They manage memory, files, battery and display.
- **Device drivers:** small programs that let the OS talk to hardware such as printers, keyboards and graphics cards.

### Layer 2: Middleware & Development Software (The Plumbing & Tools)

Helps developers build software and lets programs talk to each other.

- **Databases:** MySQL, PostgreSQL. They store and retrieve data reliably.
- **Compilers & interpreters:** translate human-readable code (Python, Java, C++) into machine code.

### Layer 3: Application Software (What Users Touch)

Programs built to solve specific everyday problems.

- **Consumer apps:** browsers, messaging apps, media players, games.
- **Enterprise software:** banking backends, hospital systems, airline booking engines.

### 🍔 Example: Ordering Food on Your Phone

When you tap **"Place Order"**:

1. **Application software:** the delivery app records your tap, checks your cart and sends a request over the internet.
2. **System software:** Android/iOS uses the Wi-Fi chip to send the signal and shows a loading spinner on screen.
3. **Backend software:** distant servers use database software to save your order and notify the restaurant.

---

## 6. Program vs. Software

### 📝 Definitions

- **Program:** a single set of instructions written to perform **one specific task**.
- **Software:** a complete, structured collection of **multiple programs**, along with **data, configuration files and documentation**, bundled together into a full product or system.

> ⭐ Every piece of software contains programs, but a single standalone program is usually **not** complete software.

### 📊 Comparison Table

| Feature             | Program                                                            | Software                                                                   |
| ------------------- | ------------------------------------------------------------------ | -------------------------------------------------------------------------- |
| **Scope**           | Small; does one specific job                                       | Broad; handles a full workflow or system                                   |
| **Components**      | Mostly executable code                                             | Many programs, libraries, databases, UI and documentation                  |
| **User experience** | Often runs in a terminal or background with little or no interface | Built for end users with a polished interface, settings and error handling |
| **Documentation**   | Usually little or none                                             | Includes user manuals and technical documents                              |
| **Developed by**    | Often one person                                                   | Usually a team                                                             |
| **Lifespan**        | Often written for a quick task                                     | Maintained, updated and supported for months or years                      |
| **Example**         | A script that calculates tax on a number                           | A full accounting suite like Tally or QuickBooks                           |

### 🏠 Analogy: Building a House

- **Program** = one electrical circuit that powers one light switch.
- **Software** = the whole house: wiring, plumbing, walls, doors, locks and the user manual, all working together so someone can live in it safely.

### 🔁 From Program to Software

A 50-line script that renames files is a **program**. To make it **software**, a developer adds:

- a visual window and buttons
- undo support
- installers for Windows and Mac
- crash logging
- automatic updates

### 🧮 Example: Calculator vs. Banking App

- **Program:** a small C or Python script that adds two numbers and prints the result.
- **Software:** a mobile banking app made of many programs working together:
  - one handles fingerprint login
  - one encrypts network traffic
  - one fetches your balance from a database
  - one draws the buttons on screen

> ✅ **Summary:** A program is a single **building block** of logic. Software is the **finished building** made from many blocks, interfaces and supporting files working as one reliable system.

---

## 7. What is Software Engineering?

### 📝 Definition

**Software engineering** is the disciplined practice of **designing, building, testing, deploying and maintaining** software systems so that they work **reliably, at scale, over time and under real-world constraints**.

> If **programming** is writing instructions for a computer, **software engineering** is everything needed to turn those instructions into a **dependable product** used by real people, often built by a **team** over **months or years**.

### ❓ Why Does Software Engineering Exist?

Anyone can write a quick script that works once. Problems start when:

| Problem                 | What goes wrong                                                          |
| ----------------------- | ------------------------------------------------------------------------ |
| **Scale increases**     | 10 users become 10 million and the system crashes under load             |
| **Requirements change** | Adding one new feature accidentally breaks three old ones                |
| **Teams grow**          | 20 developers edit the same code at once and overwrite each other's work |
| **Time passes**         | Code written two years ago needs a fix and nobody remembers how it works |

Software engineering solves these problems using **repeatable processes, architecture and teamwork**.

### 🏛️ The 6 Core Pillars of Software Engineering

```
Requirements → Design → Coding → Testing → Deployment → Maintenance
     ↑                                                        │
     └────────────────────── feedback ────────────────────────┘
```

| #   | Pillar                               | What happens                                                                                                                                        |
| --- | ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | **Problem Analysis & Requirements**  | Decide **what** to build and **why**. Clarify edge cases, performance targets (e.g., "respond in under 200 ms") and trade-offs before writing code. |
| 2   | **System Design & Architecture**     | Decide **how** the pieces fit: choose databases, define APIs, separate services and plan data flow so the system stays fast and adaptable.          |
| 3   | **Implementation (Coding)**          | Write clean, readable, modular code. Use **version control (Git)** so changes are tracked, peer-reviewed and safely merged.                         |
| 4   | **Testing & Quality Assurance**      | Check that the software works using **unit tests, integration tests and load tests**, catching bugs before users do.                                |
| 5   | **Deployment & Operations (DevOps)** | Release code safely with **automated pipelines**, monitor system health, track logs and fix outages.                                                |
| 6   | **Maintenance & Evolution**          | Software is never truly "finished": refactor messy code, patch security holes, improve performance and add features.                                |

> 💡 **Memory trick: "Really Determined Coders Test, Deploy, Maintain"**

---

## 8. Coding vs. Software Engineering

### 🛵 Example: Building a Food Delivery App

**Pure coding:**

> Write a function that takes a restaurant ID and food item, saves the order in a database and prints `"Order placed!"`.

**Software engineering** also handles:

| Concern                 | Real-world problem solved                                            |
| ----------------------- | -------------------------------------------------------------------- |
| **Concurrency**         | Two people must not grab the last item at the exact same millisecond |
| **Idempotency**         | A payment gateway timeout must not charge the customer twice         |
| **Scalability**         | Servers scale up automatically during the Friday dinner rush         |
| **Automated testing**   | Updating coupon logic must not break live GPS tracking               |
| **Monitoring & alerts** | The team learns within 30 seconds if orders start failing            |

### 📊 Comparison

| Aspect        | Coding / Programming                   | Software Engineering                                       |
| ------------- | -------------------------------------- | ---------------------------------------------------------- |
| **Focus**     | Making the machine run logic **today** | Making the system reliable **for years**                   |
| **Scope**     | Writing code                           | Requirements, design, code, tests, deployment, maintenance |
| **Team size** | Often individual                       | Usually teams                                              |
| **Concerns**  | Does it work?                          | Is it reliable, maintainable, scalable and valuable?       |

> ✅ **Key takeaway:** Software engineering is **programming integrated over time and across teams**.

---

## 9. Quick Revision Sheet

| Topic                          | One-line answer                                                                                              |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| **Software**                   | Programs + data structures + documents                                                                       |
| **Two roles**                  | Product (delivers computing power) and vehicle (controls the computer, communicates, builds other programs)  |
| **Four functions**             | Delivers information · gateway to world information · exchange of information · manages business information |
| **Eight categories**           | System, real-time, business, engineering/scientific, embedded, personal computer, web-based, AI              |
| **Largest application area**   | Business software                                                                                            |
| **Embedded software lives in** | Read-only memory (ROM)                                                                                       |
| **AI software uses**           | Non-numerical algorithms                                                                                     |
| **Three layers**               | System → middleware/development → application                                                                |
| **Program**                    | One set of instructions for one task                                                                         |
| **Software**                   | Many programs + data + configuration + documentation                                                         |
| **Software engineering**       | Disciplined design, building, testing, deployment and maintenance of reliable software                       |
| **Six pillars**                | Requirements, design, coding, testing, deployment, maintenance                                               |

---

## 10. Self-Test Questions

### Short Answer

1. Define software. What are its three components?
2. What are the two roles of software?
3. List four functions provided by software.
4. Which is the largest single software application area?
5. Where does embedded software reside?
6. Give two examples of engineering and scientific software.
7. What kind of algorithms does AI software use?
8. Name the three layers of software.

### Long Answer

1. Explain the evolutionary role of software with examples.
2. Explain the various categories (applications) of computer software.
3. Differentiate between a program and software.
4. What is software engineering? Why is it needed?
5. Explain the core pillars of software engineering.
6. Using an example, explain how software engineering differs from plain coding.

<details>
<summary>✅ Answers to Short-Answer Questions (click to expand)</summary>

1. Software is instructions (programs), data structures and documents.
2. Product and vehicle/platform.
3. Delivers information; gateway to worldwide information; means of exchanging information; manages business information.
4. Business software.
5. In read-only memory (ROM).
6. Any two of: LEX, YACC, CAD, CAM.
7. Non-numerical algorithms.
8. System software, middleware/development software, application software.

</details>

---

## 1. Basics

<details><summary><b>1. What is software?</b></summary>
It's a set of programs, data structures and documentation that tells a computer what to do. Programs give the features, data structures let the programs handle information, and documents explain how to use and maintain it.
</details>

<details><summary><b>2. What's the difference between hardware and software?</b></summary>
Hardware is the physical part of a computer and wears out over time. Software is the logic that runs on it. You can't touch software, and it doesn't wear out, but it does become outdated and needs updates.
</details>

<details><summary><b>3. What's the difference between a program and software?</b></summary>
A program is one set of instructions for one task. Software is a full product: many programs plus data, configuration, documentation and a user interface, maintained over time. For example, a tax-calculating script is a program, while Tally is software.
</details>

<details><summary><b>4. What are the two roles of software?</b></summary>
As a product, it delivers what the hardware can do. As a vehicle, it controls the computer (an operating system), communicates information (networking software) and builds other programs (tools like compilers).
</details>

<details><summary><b>5. Name the categories of software, with examples.</b></summary>
System (OS, compiler), real-time (process control), business (payroll), engineering/scientific (CAD), embedded (car braking system), personal computer (text editor), web-based (web apps) and AI (expert systems).
</details>

<details><summary><b>6. What is embedded software? Give an everyday example.</b></summary>
It's software stored in read-only memory that controls a device, such as a washing machine, microwave or car fuel system.
</details>

<details><summary><b>7. What's the difference between system software and application software?</b></summary>
System software manages the hardware and serves other programs (an OS, drivers). Application software solves user problems (a browser, WhatsApp).
</details>

## 2. Software Engineering

<details><summary><b>8. What is software engineering?</b></summary>
It's the disciplined practice of designing, building, testing, deploying and maintaining software so it works reliably, at scale, over time.
</details>

<details><summary><b>9. How is software engineering different from programming?</b></summary>
Programming makes code work today. Software engineering makes a system reliable, maintainable and scalable for years, built by a team. It covers requirements, design, testing, deployment and maintenance, not just coding.
</details>

<details><summary><b>10. Why do we need software engineering?</b></summary>
It solves the problems that come with scale (more users), changing requirements, growing teams and ageing code. Without a process, projects run over budget, ship late and break easily.
</details>

<details><summary><b>11. What are the main phases of software development?</b></summary>
Requirements, design, implementation (coding), testing, deployment and maintenance.
</details>

<details><summary><b>12. Why is the requirements phase important?</b></summary>
A mistake in requirements is the most expensive kind to fix later. If you build the wrong thing, every phase after it is wasted effort.
</details>

<details><summary><b>13. Why does software need maintenance if it doesn't wear out?</b></summary>
Requirements change, bugs show up, security holes are found, and platforms such as operating systems and browsers keep updating. Maintenance is often the largest share of software cost.
</details>

<details><summary><b>14. What is version control, and why is it used?</b></summary>
It's a system such as Git that tracks changes to code. It lets many developers work at the same time, review each other's changes, and roll back mistakes.
</details>

<details><summary><b>15. What kinds of testing do you know?</b></summary>
Unit testing checks single functions, integration testing checks that modules work together, system testing checks the whole product, acceptance testing checks it with the user, and load testing checks performance under heavy use.
</details>

## 3. Scenario-Based (common for freshers)

<details><summary><b>16. You wrote a script that works on your laptop. What would it take to turn it into software?</b></summary>
Add a user interface, error handling, input validation, tests, documentation, an installer, logging and an update mechanism.
</details>

<details><summary><b>17. In a food delivery app, what problems go beyond plain coding?</b></summary>

Two users ordering the last item at the same moment (concurrency)
Not charging a customer twice when a payment times out (idempotency)
Handling rush-hour traffic (scalability)
Making sure new features don't break old ones (automated testing)
Finding out quickly when orders fail (monitoring)

</details>

<details><summary><b>18. A feature you added broke an existing one. How do you prevent that in future?</b></summary>
Write automated tests (unit and regression tests), have code reviews, and run the tests through a CI pipeline before merging.
</details>

<details><summary><b>19. What makes code maintainable?</b></summary>
Clear names, small single-purpose modules, consistent style, comments where the logic isn't obvious, documentation and good test coverage.
</details>

<details><summary><b>20. Give an example of software around you that's both real-time and embedded.</b></summary>
A car's airbag or anti-lock braking system. It lives in the car's hardware and has to react to sensor data within milliseconds.
</details>

Interview Tips
Give the definition first, then an example. Interviewers value a real-world example.
For "difference between" questions, use 2–3 clear points of contrast, such as scope, lifespan and components.
If you don't know something, explain how you'd reason it out instead of guessing.

Big tech companies (FAANG/MANGO) rarely ask textbook questions like "What is software?" Instead they test the same ideas through coding, system design, and engineering-practice questions. Below are questions in their style that build on the topics in your notes, with short pointers for answering each.

## 1. Software Engineering Fundamentals (asked as discussion)

<details><summary><b>1. What's the difference between writing code and engineering software? Give an example from your own work?</b></summary>
   → Talk about tests, code reviews, monitoring and maintainability. Back it with a real project of yours, not a definition.
</details>

<details><summary><b>2. How do you make sure a change you ship doesn't break production?</b></summary>
   → Unit and integration tests, code review, a CI/CD pipeline, feature flags, canary or staged rollouts, monitoring, and a rollback plan.</details>

<details><summary><b>3. What makes code maintainable? How would you review a pull request?</b></summary>
   → Readability, small functions, clear naming, test coverage, no hidden side effects, consistent style. In a review, check correctness first, then design, then style.</details>

<details><summary><b>4. Monolith vs. microservices: when would you choose each?</b></summary>
   → A monolith is simpler and fine for small teams or early products. Microservices make sense when you need independent scaling or deployment and have many teams. Mention the trade-offs: network latency, data consistency, and harder debugging.</details>

<details><summary><b>5. How do you deal with technical debt?</b></summary>
   → Make it visible by tracking it as work items, refactor step by step while building features, and prioritise it by risk and cost. Avoid big-bang rewrites.</details>

## 2. Reliability & Scale (from the food-delivery example)

<details><summary><b>6. Two users try to buy the last item at the same moment. How do you prevent overselling?</b></summary>
   → Database transactions with row-level locking, optimistic locking with a version number, or an atomic decrement such as UPDATE ... WHERE stock > 0.</details>

<details><summary><b>7. A payment request times out. How do you avoid charging the customer twice?</b></summary>
   → Use idempotency keys: the client sends a unique ID with each payment, and the server stores it and returns the earlier result if the same ID arrives again.</details>

<details><summary><b>8. Your service goes from 10,000 to 10 million users. What breaks first, and how do you scale?</b></summary>
   → Usually the database breaks first. Fixes include caching (Redis), read replicas, sharding, stateless servers behind a load balancer, CDNs, and queues for async work.</details>

<details><summary><b>9. How do you find out within 30 seconds that orders are failing?</b></summary>
   → Track metrics like error rate and latency, set alerts on SLO thresholds, and use structured logs, distributed tracing and dashboards. Mention the SLI, SLO and SLA terms.</details>

<details><summary><b>10. What is the difference between availability and consistency? Explain the CAP theorem with an example.</b></summary>
    → During a network partition, a system must choose between consistency and availability. Banking usually picks consistency, while a social media feed usually picks availability.</details>

## 3. System Design (the most important round for SDE-2 and above)

11. Design a food delivery system like Swiggy or Zomato.
12. Design a URL shortener like bit.ly.
13. Design WhatsApp or another chat system.
14. Design a rate limiter.
15. Design a notification system that sends push, SMS and email.
16. Design YouTube or Netflix video streaming.

A framework for answering any design question:

Clarify requirements, both functional and non-functional (scale, latency).
Estimate scale: users, QPS (queries per second) and storage.
Define the API.
Draw the high-level architecture.
Design the data model and choose a database.
Deep-dive into bottlenecks: caching, sharding, queues.
Discuss trade-offs and failure handling.

These steps follow the same pillars in your notes: requirements, then design, then reliability.

## 4. Testing & Quality

<details><summary><b>17. How would you test a function that depends on a database or an external API?</b></summary>
    → Use mocks, stubs or fakes, and dependency injection. Keep unit tests isolated and use integration tests for the real connections.</details>

<details><summary><b>18. Unit vs. integration vs. end-to-end tests: how would you balance them?</b></summary>
    → The test pyramid: many unit tests, fewer integration tests, very few end-to-end tests.</details>

<details><summary><b>19. A bug appears only in production and you can't reproduce it locally. What do you do?</b></summary>
    → Check logs, traces and metrics. Compare the environments (config, data, traffic). Add more logging, and use feature flags to narrow it down.</details>

## 5. Behavioral Questions (asked in every round at Amazon and Meta)

Answer these with the STAR method: Situation, Task, Action, Result.

20. Tell me about a time you shipped a bug to production. What did you learn?
21. Tell me about a time you disagreed with a teammate's technical decision.
22. Describe a project where requirements changed midway.
23. Tell me about a time you improved performance or reliability. Use numbers in your answer.
24. What's the most complex system you've worked on? Walk me through its architecture.

How These Companies Actually Interview
Round What they test
Online assessment 2–3 DSA (data structures and algorithms) coding problems
Coding rounds (2–3) DSA: arrays, trees, graphs, dynamic programming
System design Covered in Section 3; mainly for experienced roles
Low-level design Object-oriented design, e.g. a parking lot or elevator system
Behavioral / leadership Covered in Section 5; Amazon focuses on its Leadership Principles

For freshers, most of the weight is on DSA coding. The concepts in your notes come up mainly in discussion, low-level design and behavioral rounds.

_End of notes._ 📚
