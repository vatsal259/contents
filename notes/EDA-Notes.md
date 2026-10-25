<a id="index"></a>

# Event Driven Architecture (with Kafka) — Study Notes (YouTube links only)

Notes for Concept && Coding (Shrayansh)'s EDA / Kafka playlist, in teaching order.

**Interview extras (beyond these videos):** [Interview-Pointers.md](Interview-Pointers.md)

**External links:** YouTube only. **In this file:** index / part / lecture jump links below.

Playlist: https://www.youtube.com/playlist?list=PL6W8uoQQ2c62YCR2kkE-0tg3-y1QwaIWk

Lectures covered: **27**

<a id="parts"></a>

## Parts (quick jump)

| Part | Lectures | Jump |
|------|----------|------|
| **A** | 01–06 | [Part A — EDA Intro & Kafka Architecture](#part-a) |
| **B** | 07–10 | [Part B — Cluster Setup & Producer](#part-b) |
| **C** | 11–14 | [Part C — Consumer](#part-c) |
| **D** | 15–19 | [Part D — Transactions, Schema Registry & Outbox](#part-d) |
| **E** | 20–23 | [Part E — Kafka Streams Foundations](#part-e) |
| **F** | 24–27 | [Part F — Streams SerDes, Processors & Windowing](#part-f) |

## Full index

### [Part A — EDA Intro & Kafka Architecture](#part-a)

1. [Event Driven Architecture (EDA) Introduction](#lec-01) · [▶ Watch](https://www.youtube.com/watch?v=QNfIUIZQ9Vo)
2. [Kafka Architecture - Part1 | Event Driven Architecture](#lec-02) · [▶ Watch](https://www.youtube.com/watch?v=fsmhYmzU-2M)
3. [Kafka Architecture - Part2 | Event Driven Architecture](#lec-03) · [▶ Watch](https://www.youtube.com/watch?v=75iKJ0sISKU)
4. [Kafka Architecture - Part3 | Event Driven Architecture](#lec-04) · [▶ Watch](https://www.youtube.com/watch?v=TQLGDfJdXrQ)
5. [Kafka Architecture - Part4 | Event Driven Architecture](#lec-05) · [▶ Watch](https://www.youtube.com/watch?v=5phy_mbrOBw)
6. [Kafka Architecture - Part5 | Event Driven Architecture](#lec-06) · [▶ Watch](https://www.youtube.com/watch?v=OaBkjyqS7jU)

### [Part B — Cluster Setup & Producer](#part-b)

7. [Kafka Cluster Setup | 2 Broker and 2 Controller with KRaft Setup](#lec-07) · [▶ Watch](https://www.youtube.com/watch?v=IUWvzjvqkXw)
8. [How Kafka Producer Works Internally | Complete Architecture Explained](#lec-08) · [▶ Watch](https://www.youtube.com/watch?v=eR_BYV-8WOQ)
9. [Kafka Producer Setup](#lec-09) · [▶ Watch](https://www.youtube.com/watch?v=yLMCnIpgllM)
10. [Kafka Producer Idempotency Internals | PID, Sequence Numbers & Duplicate Prevention](#lec-10) · [▶ Watch](https://www.youtube.com/watch?v=oNlds6FQym0)

### [Part C — Consumer](#part-c)

11. [Kafka Consumer Setup - Part1 | Basic Setup and Internal working of Kafka Consumer with Demo](#lec-11) · [▶ Watch](https://www.youtube.com/watch?v=f8lYPOvNGrU)
12. [Kafka Consumers (Part-2): Multi-Topic & Multi-Consumer Patterns Made Easy (Full Guide)](#lec-12) · [▶ Watch](https://www.youtube.com/watch?v=b8MI-P_GClc)
13. [Kafka Consumer Exception Handling & Dead Letter Topic (DLT) | Complete Guide with Retries](#lec-13) · [▶ Watch](https://www.youtube.com/watch?v=b61vljmLVLY)
14. [Kafka Consumer Advanced Configurations and Properties (Edge Cases) | Part-3](#lec-14) · [▶ Watch](https://www.youtube.com/watch?v=Jwgh9h44h7s)

### [Part D — Transactions, Schema Registry & Outbox](#part-d)

15. [Kafka Producer Transaction Handling | Coordinator, Epoch, PID, Zombie Fencing & 2PC](#lec-15) · [▶ Watch](https://www.youtube.com/watch?v=3IR7JSag5JY)
16. [Kafka Consumer Transaction Handling | EOS, LSO, Read Committed & Abort Handling](#lec-16) · [▶ Watch](https://www.youtube.com/watch?v=QqKzDe5NB5E)
17. [Kafka Schema Registry with Avro | Complete Guide with Demo](#lec-17) · [▶ Watch](https://www.youtube.com/watch?v=Sdcpne8833U)
18. [Kafka: Outbox Pattern (Part1) - Polling Strategy](#lec-18) · [▶ Watch](https://www.youtube.com/watch?v=sgWmFGzHpdU)
19. [Kafka: Outbox Pattern (Part2) - CDC(Debezium) Strategy](#lec-19) · [▶ Watch](https://www.youtube.com/watch?v=OQRv228F9Dc)

### [Part E — Kafka Streams Foundations](#part-e)

20. [Kafka Streams Introduction: Problems It Solves in Real Systems](#lec-20) · [▶ Watch](https://www.youtube.com/watch?v=vFXn0RBmxsQ)
21. [Kafka Streams Architecture Explained | Topology, Sub-Topology, Tasks etc](#lec-21) · [▶ Watch](https://www.youtube.com/watch?v=es1tHLQhgTE)
22. [Kafka Streams Setup](#lec-22) · [▶ Watch](https://www.youtube.com/watch?v=PBeE2k5LEBs)
23. [Kafka Streams | KStream vs KTable vs GlobalKTable](#lec-23) · [▶ Watch](https://www.youtube.com/watch?v=rWGwCu7P4-g)

### [Part F — Streams SerDes, Processors & Windowing](#part-f)

24. [Kafka Streams SerDes Deep Dive | Serialization, Deserialization & Error Handling](#lec-24) · [▶ Watch](https://www.youtube.com/watch?v=8I7O6oFWy9g)
25. [Kafka Streams STATELESS Processing Nodes](#lec-25) · [▶ Watch](https://www.youtube.com/watch?v=sxZvrhQfJ5w)
26. [Kafka Streams STATEFUL Processing Nodes](#lec-26) · [▶ Watch](https://www.youtube.com/watch?v=T7jbYISbGk4)
27. [Kafka Streams Windowing Explained (Tumbling, Hopping & Session Windows)](#lec-27) · [▶ Watch](https://www.youtube.com/watch?v=SbDUUX0s_zk)

---
<a id="part-a"></a>

# Part A — EDA Intro & Kafka Architecture

[↑ Index](#index) · [Parts](#parts)

---

<a id="lec-01"></a>

## 01. Event Driven Architecture (EDA) Introduction


[↑ Index](#index) · [Parts](#parts)


> **Video:** [Event Driven Architecture (EDA) Introduction](https://www.youtube.com/watch?v=QNfIUIZQ9Vo)

### What this lecture covers
- Shift from synchronous microservice calls to asynchronous, event-based communication
- Definition of an **event** vs command vs query; event properties (immutable, past tense, self-contained)
- Problems of a synchronous REST chain (availability, latency, cascading failure, coupling, scaling)
- Same order-flow redesigned with an **event router / broker** (critical path sync + async parallel work)
- Advantages of EDA; high-level components (producer, broker, consumer)
- How events move: **push** vs **pull**
- EDA models: **Pub/Sub** vs **Streaming** (RabbitMQ vs Kafka)
- Challenges of EDA (consistency, duplicates, ordering, schema, debugging, poison messages, ops)
- When to choose EDA (1→N consumers, long workflows, eventual consistency OK, realtime analytics)

---

### Agenda and context `[0:00]`

This lecture sits in the **distributed microservices** track. So far, services talking to each other have mostly been **synchronous**. The missing piece for real microservice systems is **asynchronous** communication — **Event-Driven Architecture (EDA)**.

Scope of *this* video:
- Introduction to EDA only
- Does **not** deep-dive into a specific event router (Kafka, RabbitMQ, etc.)
- Specific router internals come in later lectures (playlist continues with Kafka)

Timestamp: [[0:00](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=0s)]

---

### What is EDA? `[1:03]`

**Event-Driven Architecture** is a system design style where:

1. Services **do not call each other directly**
2. Instead, services **emit events**, and other services **react** to those events

Mental model: many services, **no direct service-to-service calls** for the async part of the flow. One side publishes “something happened”; interested parties consume that fact and decide what to do.

```mermaid
flowchart LR
  S1[Service A] -->|emit event| ER[Event Router / Broker]
  ER --> S2[Service B]
  ER --> S3[Service C]
  ER --> S4[Service D]
```

Timestamp: [[1:03](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=63s)]

---

### What is an event? Event vs command vs query `[1:33]`

**Event** = a **fact that something happened in the past**.

Three related but different ideas:

| Concept | Meaning | Example |
|---|---|---|
| **Event** | Something that already happened | `OrderCreated` |
| **Command** | Instruction to do something | `PlaceOrder` / “place an order” |
| **Query** | Request to fetch data | “Get order details for this id” |

Naming tip from the lecture: events are typically **past tense** (`OrderCreated`), not imperative commands (`PlaceOrder`).

Timestamp: [[1:33](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=93s)] · [[2:05](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=125s)]

---

### Properties of an event `[2:37]`

| Property | Description | Example |
|---|---|---|
| **Immutable** | Cannot be changed once created (past cannot be rewritten) | `OrderCreated` at 10:30 PM stays that fact |
| **Past tense** | Describes what happened, not what to do | `OrderCreated`, not `PlaceOrder` |
| **Self-contained** | Carries enough info for consumers to understand/react without calling the producer back | `orderId`, `amount`, `timestamp`, … |

Important nuance he stresses:
- You cannot “undo” the fact that an order was created by mutating the event
- Consumers **listen** and **decide** their own reactions; they do not rewrite history
- Undo / compensation (if needed later in the course) is a **new** fact/event, not editing the old one

Timestamp: [[2:37](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=157s)] · [[3:08](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=188s)] · [[3:40](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=220s)]

---

### Synchronous REST chain — order example `[4:10]`

Example services: **User → Order → Payment → Inventory → Notification**.

Typical synchronous “place order” chain:

1. User places order
2. Order service **checks inventory** (realtime call)
3. Order service **processes payment**
4. Order service **reserves inventory**
5. Order service **sends notification**
6. Only then returns “order placed successfully” to the user

```text
User
  └─► OrderService
        ├─► InventoryService   (check inventory)
        ├─► PaymentService     (process payment)
        ├─► InventoryService   (reserve inventory)
        └─► NotificationService (notify)
      ◄── "Order Placed"
```

Order service is the **orchestrator** that talks to everyone and waits for the whole chain.

Timestamp: [[4:10](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=250s)] · [[4:41](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=281s)]

---

### Problems with the synchronous chain `[5:13]`

He lists five top problems for **long-running, multi-service** flows:

#### 1. Availability `[5:13]`
- **All** services in the chain must be up at the same time
- If inventory (or any hop) is down → whole place-order request fails

#### 2. Latency accumulation `[5:45]`
- User-facing latency ≈ **sum** of every hop: `t1 + t2 + t3 + t4 + …`
- Slow hops stack up end-to-end

#### 3. Cascading failure `[6:16]`
- One slow/overloaded service can stall or fail the entire flow
- Example: inventory can only handle 5 of 10 requests → failures ripple back through payment → order
- Threads/timeouts/retries on callers amplify the blast radius

#### 4. Tight coupling `[6:47]`
- Order knows payment, inventory, and notification: endpoints, how to invoke, response shapes
- Changing any downstream API forces order-service changes

#### 5. Scaling issues `[7:17]`
- You cannot usefully scale **one** service in isolation for a sync chain
- Scale payment to 1000 req/min while inventory still handles 100 → the extra 900 still fail / cascade

These problems show up especially on **long-running flows** (many services in one request path). That is why industry often moves those flows to EDA.

> Note: He repeatedly says this order flow is a **teaching example**, not a claim that every ecommerce system must look exactly like this.

Timestamp: [[5:13](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=313s)] · [[5:45](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=345s)] · [[6:16](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=376s)] · [[6:47](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=407s)] · [[7:17](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=437s)] · [[7:47](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=467s)] · [[8:20](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=500s)]

---

### Same flow in EDA (with an event router) `[8:51]`

Same services, plus a generic **event router** (Kafka, RabbitMQ, or similar — treated as a black box here).

#### Phase 1 — realtime / critical path `[9:53]`
Still done **synchronously** on the place-order request:

1. User places order
2. Order service **checks realtime inventory**
3. Save order with status **`PENDING`**
4. **Publish** `OrderCreated` to the event router
5. Return **“Order Accepted”** to the user **early**

User gets a fast response; payment/inventory/notification are **not** on the critical path.

#### Phase 2 — async & parallel `[10:55]`
- Router delivers `OrderCreated` to **interested** consumers (e.g. payment + inventory)
- Router does **not** tell them *what* to do — only that the order was created
- Payment processes payment → publishes `PaymentSuccess`
- Inventory reserves stock → publishes `ReservationSuccess`

#### Phase 3 — further async reactions `[11:57]`
- Whoever cares about `PaymentSuccess` gets it (e.g. notification → email/SMS; order service → status `COMPLETED`)

```mermaid
sequenceDiagram
  participant U as User
  participant O as OrderService
  participant ER as EventRouter
  participant P as PaymentService
  participant I as InventoryService
  participant N as NotificationService

  U->>O: Place order
  O->>I: Check realtime inventory
  O->>O: Save order PENDING
  O->>ER: Publish OrderCreated
  O-->>U: Order Accepted

  ER-->>P: OrderCreated
  ER-->>I: OrderCreated
  P->>ER: Publish PaymentSuccess
  I->>ER: Publish ReservationSuccess
  ER-->>N: PaymentSuccess
  ER-->>O: PaymentSuccess
  O->>O: status = COMPLETED
  N->>N: email / SMS
```

**Role of the event router:** mediator/broker — accepts published events and **passes them to interested consumers**. Services talk via events, not via each other’s REST APIs for these steps.

Timestamp: [[8:51](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=531s)] · [[9:22](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=562s)] · [[9:53](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=593s)] · [[10:24](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=624s)] · [[10:55](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=655s)] · [[11:27](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=687s)] · [[11:57](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=717s)] · [[12:27](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=747s)] · [[12:57](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=777s)] · [[13:29](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=809s)]

---

### Advantages of EDA `[13:29]`

Mostly the inverse of the sync-chain problems:

| Advantage | Meaning in the order example |
|---|---|
| **Loose coupling** | No direct REST dependency between order ↔ payment ↔ inventory ↔ notification for the async path |
| **Independent scalability** | Scale payment (or any consumer) based on its event load alone |
| **Better resilience** | Temporary inventory failure does not stop accepting orders; pending events can be processed when it recovers |
| **Replay** | Stored events (in streaming systems) can be reprocessed |
| **Improved latency (user-facing)** | User waits only for the critical path (~1s example), not the full multi-second chain; remaining work runs in parallel |

Timestamp: [[13:29](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=809s)] · [[14:00](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=840s)] · [[14:31](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=871s)] · [[15:01](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=901s)]

---

### Key EDA components `[15:33]`

At a high level:

| Component | Role |
|---|---|
| **Producer** | Service that **publishes** an event |
| **Broker / Event router** | Accepts events and **routes** them to interested consumers |
| **Consumer** | Service that **consumes / acts on** events |

```text
Producer ──publish──► Broker / Event Router ──deliver──► Consumer(s)
```

Same service can be producer for some events and consumer for others (order publishes `OrderCreated`, later consumes `PaymentSuccess`).

Timestamp: [[15:33](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=933s)] · [[16:05](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=965s)]

---

### How events move: Push vs Pull `[16:35]`

#### Push model `[16:35]`
1. Producer publishes to broker
2. Broker **immediately pushes** to interested consumers
3. Consumer must keep up with the broker’s send rate
4. Risk: consumer can get **overwhelmed**

#### Pull model `[17:08]`
1. Producer publishes to broker
2. Broker **stores** messages
3. Consumer asks: “give me N messages”
4. Consumer processes at **its own pace**, then asks for more

| | Push | Pull |
|---|---|---|
| Who paces delivery? | Broker | Consumer |
| Overwhelm risk | Higher for consumer | Lower (consumer-controlled) |
| Storage emphasis | Delivery-focused | Store then fetch |

Many brokers support push, pull, or both. Exact behaviour is product-specific (Kafka later in the playlist; RabbitMQ if chosen separately). Goal of this lecture: **know the terms**.

> Note: Apache Kafka consumers are fundamentally **pull**-based (poll the broker). Some other brokers / protocols are push-oriented (or offer both).

Timestamp: [[16:35](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=995s)] · [[17:08](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=1028s)] · [[17:39](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=1059s)] · [[18:09](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=1089s)]

---

### EDA models: Pub/Sub vs Streaming `[18:09]`

He calls these **EDA models** (auto-captions sometimes say “EDM”).

#### Pub/Sub `[18:40]`
- Events go to **active** consumers, then are effectively **forgotten**
- New consumer joining tomorrow does **not** get yesterday’s messages (no durable history / replay in the classic model)
- Used when you care about **delivery now**, not history
- Example given: **RabbitMQ exchange**

#### Streaming `[19:10]`
- Events are **appended to logs**, kept forever or for a **retention** window (e.g. 3 / 7 days, or never delete)
- Supports **replay**
- New consumer can read from **latest offset** or from **day 1** (if retention allows)
- Example: **Kafka**

| | Pub/Sub | Streaming |
|---|---|---|
| History | Not retained (typical) | Retained (forever or retention-based) |
| Late joiners | Miss past events | Can read from earliest / chosen offset |
| Replay | Generally no | Yes |
| Example | RabbitMQ exchange | Kafka |

Timestamp: [[18:09](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=1089s)] · [[18:40](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=1120s)] · [[19:10](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=1150s)] · [[19:41](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=1181s)] · [[20:13](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=1213s)]

---

### Challenges of EDA `[20:13]`

EDA is powerful but **not free**. In HLD interviews, challenges around EDA come up often. He lists ~7 (and notes there are more; each will be solved later, especially with Kafka).

#### 1. Eventual consistency `[20:43]`
- Processing is async → a quick `GET` may return **stale** data
- A later call may show the updated state
- System converges **eventually**, not instantly after the write path

#### 2. Duplicate events `[21:14]`
- Most routers guarantee **at-least-once** delivery
- Duplicates are **normal**; consumers must handle them (idempotency — later lectures)

#### 3. Ordering problems `[21:44]`
- Publisher may emit event1 then event2; consumer might see event2 first
- Critical for correctness; must be designed for (Kafka partitions address this later)

#### 4. Schema evolution `[22:45]`
- Events have a schema consumers depend on
- Breaking changes (remove/rename fields badly) → consumers **crash**
- Need versioning / compatibility discipline (Schema Registry later in playlist)

#### 5. Debugging complexity `[23:16]`
- Work spans async hops and parallel paths
- Distributed tracing across async hops is harder than a single sync request chain

#### 6. Poison messages `[23:47]`
- One **bad** message that cannot be consumed can block progress (high-level: poison / stuck message)
- He deliberately avoids deep framework detail here; DLT / retries come later

#### 7. Operational overhead `[24:19]`
Must monitor things like:
- **Consumer lag** (e.g. produce 5/min, consume 1/min → growing backlog)
- Queue / topic capacity and throughput
- Partitions, sizes, etc.

Mis-handling these (especially ordering / duplicates) can **corrupt DB state**. EDA needs solid understanding — not “drop in a broker and forget.”

Timestamp: [[20:13](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=1213s)] · [[20:43](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=1243s)] · [[21:14](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=1274s)] · [[21:44](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=1304s)] · [[22:14](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=1334s)] · [[22:45](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=1365s)] · [[23:16](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=1396s)] · [[23:47](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=1427s)] · [[24:19](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=1459s)] · [[24:49](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=1489s)] · [[25:20](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=1520s)]

---

### When to use EDA — use cases `[25:51]`

Mindset: when REST sync vs when EDA?

#### 1. One event → N consumers `[25:51]`
One action must trigger many independent reactions.

Example — `OrderPlaced` / `OrderCreated` then:
- Inventory reserves
- Payment charges
- Email sent
- Loyalty points added
- Analytics updated

Order should not call all of them synchronously.

#### 2. Long-running business workflow `[26:21]`
Example: order → payment → shipment → delivery.

- Takes time; failure-prone mid-way
- If **not** on the user-critical path, break into multi-step async flow

**Critical vs non-critical** (design heuristic he stresses) `[27:24]`:
- **Critical path** → keep realtime (e.g. check inventory, persist `PENDING`, publish, return accept)
- **Non-critical** → EDA (payment, reservation follow-ups, notifications) — a few extra seconds is OK

#### 3. Eventual consistency is acceptable `[28:25]`
If stale reads for a short window are OK → strong hint EDA may fit.

#### 4. Realtime analytics `[28:56]`
Continuous stream of events; consumers process continuously for analytics / dashboards.

There are more use cases; these four are the high-level starters before jumping into a specific router (he plans **Kafka** next).

Timestamp: [[25:51](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=1551s)] · [[26:21](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=1581s)] · [[26:53](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=1613s)] · [[27:24](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=1644s)] · [[27:55](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=1675s)] · [[28:25](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=1705s)] · [[28:56](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=1736s)] · [[29:27](https://www.youtube.com/watch?v=QNfIUIZQ9Vo&t=1767s)]

---

### Interview questions / gotchas he highlights
- Explain EDA in one line: services emit events; others react — **no direct calls** for that path
- Distinguish **event** vs **command** vs **query** (past fact vs “do this” vs “fetch that”)
- Why sync microservice chains hurt: availability, summed latency, cascading failure, coupling, uneven scaling
- How to still keep a **critical path** sync while offloading non-critical work to events
- Push vs pull: who controls pace; risk of overwhelming consumers
- Pub/Sub vs Streaming: history, replay, late joiners (RabbitMQ vs Kafka as examples)
- EDA challenges interviewers love: **eventual consistency**, **duplicates (at-least-once)**, **ordering**, schema, poison messages, consumer lag
- EDA is not magic — bad ordering/idempotency handling can corrupt the DB

---

### Quick revision
- EDA = emit events + react; avoid direct service-to-service orchestration for async work
- Event = immutable past fact; self-contained; past-tense naming
- Sync chain problems: all-up availability, latency sum, cascade, tight coupling, hard independent scale
- EDA order flow: critical sync accept → publish → async parallel consumers → further events
- Components: producer, broker/router, consumer
- Push = broker drives rate; Pull = consumer fetches at own pace
- Pub/Sub forgets; Streaming retains/replays (Kafka)
- Challenges: eventual consistency, duplicates, ordering, schema, debug, poison msgs, ops (lag)
- Use when: 1→N fans-out, long workflows, eventual consistency OK, continuous analytics
- Next: pick Kafka as the streaming event router and go deep



---

<a id="lec-02"></a>

## 02. Kafka Architecture - Part1 | Event Driven Architecture


[↑ Index](#index) · [Parts](#parts)


> **Video:** [Kafka Architecture - Part1 | Event Driven Architecture](https://www.youtube.com/watch?v=fsmhYmzU-2M)

### What this lecture covers
- Why Kafka architecture comes before “how to produce/consume” in code
- Interview definition: Kafka as a **distributed event streaming platform**
- Core building blocks: **Producer**, **Topic**, **Partition** (physical / ordered / append-only)
- **Offsets** per partition; order guaranteed **within** a partition, not globally across partitions
- Partition storage depth: **segments** + sparse **index** files (lookup efficiency)
- How a producer chooses a partition: **key-based**, **round-robin** (no key), **custom**
- What a **Broker** is; one broker holds only **some** partitions of **some** topics
- Explicit deferral: **Consumer / Consumer Groups** → Part 2

---

### Context and how to watch `[0:00]`

Recap from EDA intro: Pub/Sub vs Streaming, advantages of EDA. This series picks the most popular **streaming** model: **Kafka**.

Expectations he sets:
- Not a 15–20 minute surface overview — going **in depth**, in parts
- If it feels complex: **pause**, clarify terms, then continue
- Architecture first; publishing/consuming APIs come after you understand how Kafka works

Timestamp: [[0:00](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=0s)] · [[0:30](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=30s)] · [[1:02](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=62s)]

---

### What is Kafka? (interview question) `[1:32]`

**Kafka is a distributed event streaming platform** that lets you:

1. **Publish** events
2. **Store** events
3. **Subscribe** / **consume** events

“Streaming” (from the prior lecture) means events can be **stored** and **replayed** later — not fire-and-forget like classic pub/sub.

> Note: Confluent/Apache often phrase Kafka as a *distributed event streaming platform*; older marketing said “distributed commit log” / “messaging system.” His interview-facing definition matches the modern one.

Timestamp: [[1:32](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=92s)] · [[2:05](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=125s)]

---

### Producer `[2:05]`

- A **producer** is an application that **publishes events to Kafka**
- Producer does **not** care who will consume the event (loose coupling)

```text
Producer ──publish──► Kafka
```

He builds concepts simple → complex; more producer internals come in later videos.

Timestamp: [[2:05](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=125s)] · [[2:37](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=157s)]

---

### Topic `[2:37]`

- Treat a **topic** as a **category** or **folder** to which events are published
- Logical grouping of related events (example: `order-events`)
- **Many producers** can write to the **same** topic
- Topic is a **logical** concept — the physical storage story is partitions

```text
Producer1 ─┐
           ├──► Topic: order-events
Producer2 ─┘
```

Naming in his slides/demo: `order-events` as the running example topic.

Timestamp: [[2:37](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=157s)] · [[3:08](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=188s)] · [[3:41](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=221s)]

---

### Partition — definition `[4:11]`

**Partition** = a **physical, ordered, append-only log** that is part of a topic.

- A topic can have **many** partitions (e.g. P0, P1, P2)
- Why multiple partitions exist (scale, parallelism) is deferred — goal now is naming clarity

```text
Topic: order-events
├── Partition 0  (P0)
├── Partition 1  (P1)
└── Partition 2  (P2)
```

On disk naming pattern he uses:

```text
order-events/          ← topic as folder (logical)
  order-events-0       ← partition 0 log
  order-events-1
  order-events-2
```

Timestamp: [[4:11](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=251s)] · [[4:42](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=282s)] · [[5:13](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=313s)]

---

### Partition property 1: Physical `[4:42]`

**Physical** = events are **actually stored on disk** inside the partition.

- Topic alone is logical grouping
- Partitions are where bytes live (log files)

Timestamp: [[4:42](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=282s)] · [[5:13](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=313s)]

---

### Partition property 2: Ordered (offsets) `[5:44]`

**Ordered** = events are written **sequentially** and get **incrementing offsets**.

Mechanics:

1. Event arrives at a partition
2. Partition assigns the **next** offset from its own counter
3. Event is **appended** with that offset
4. Consumers read in **offset order** (sequential ranges, e.g. 100→200 as 100, 101, 102… — not random jumps like “give me 32 then 42 then 52” as the read model)

**Each partition maintains its own offset counter independently.**

Example (as he walks through):

| Event | Lands on | Assigned offset (illustrative) |
|---|---|---|
| E0 | P0 | 1 |
| E1 | P1 | 1 |
| E2 | P2 | 1 |
| E3 | P0 | 2 |

P0 can have offsets 1, 2, 3… while P1 also has 1, 2, 3… — **no global single offset space**.

```text
P0:  [E0@1] [E3@2] ...
P1:  [E1@1] [E4@2] ...
P2:  [E2@1] ...
```

> Note: In real Kafka, offsets are typically **0-based** and monotonically increasing per partition. His diagrams sometimes start illustration at Offset1 — focus on the **per-partition independent counters** idea, not the starting number.

Timestamp: [[5:44](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=344s)] · [[6:16](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=376s)] · [[6:48](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=408s)] · [[7:19](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=439s)] · [[7:51](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=471s)] · [[8:23](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=503s)] · [[8:54](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=534s)]

---

### Order guarantee: within partition only `[9:26]`

**Within a single partition — order is guaranteed.**

Meaning:
- Events written sequentially
- Read in **increasing offset** order
- Kafka does **not** re-order events already in a partition
- Higher offset in the same partition ⇒ that event was appended **after** the lower-offset one

Example: in P0, E3 at offset 2 happened after E0 at offset 1.

**Kafka does not guarantee order globally across partitions of a topic.**

You cannot compare “E4 at offset 2 in P1” with “E0 at offset 1 in P0” using offsets alone — counters are independent.

Interview line he hammers:
> Order is guaranteed **within a partition**, not across the whole topic.

Implication (preview of later design): if you need order for related events (same `orderId`), you must send them to the **same partition** (usually via the same key).

Timestamp: [[9:26](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=566s)] · [[9:57](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=597s)] · [[10:27](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=627s)] · [[11:00](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=660s)] · [[11:32](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=692s)]

---

### Partition property 3: Append-only `[11:32]`

**Append-only** = new events are always **appended** to the end of the partition log; no in-place rewrite of history in the middle of the log.

Example: new event **E5** arrives for **P2**:
1. P2 computes next offset (e.g. after existing offset 1 → offset 2)
2. Appends `offset2 → E5` to `order-events-2` log file

```text
Before P2:  [E2@1]
After  P2:  [E2@1] [E5@2]   ← only append
```

File grows by appending; offset increases monotonically.

Timestamp: [[11:32](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=692s)] · [[12:03](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=723s)] · [[12:34](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=754s)] · [[13:04](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=784s)] · [[13:35](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=815s)]

---

### One level deeper: Segments `[13:35]`

A partition is **not** one endless monolithic file forever. The partition log is split into **segments**.

Hierarchy:

```text
Topic (folder)
  └── Partition (e.g. order-events-0)
        ├── Segment 000000.log   ← offsets starting at 0
        ├── Segment 000500.log   ← offsets starting at 500
        └── Segment 001000.log   ← offsets starting at 1000
```

#### Segment naming `[14:37]`
Filename encodes the **base offset** of events in that segment:

| Segment file | Meaning (his example) |
|---|---|
| `000000.log` | Events with offsets starting from **0** (through 499 if next base is 500) |
| `000500.log` | Events with offsets starting from **500** (through 999 if next is 1000) |
| `001000.log` | Events with offsets starting from **1000** (active / ongoing) |

#### Why segments? `[16:10]`
Consumer asks: “read partition 0, offsets **550–800**.”

- One giant sequential file → expensive to load/search
- With segments, Kafka can **jump** straight to `000500.log` (the segment whose range covers 550–800)

#### Segment size is configurable `[17:11]`
e.g. keep each segment ≈ **1 GB**. Even then, scanning a 1 GB segment linearly can be slow → next optimization: **index files**.

Timestamp: [[13:35](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=815s)] · [[14:06](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=846s)] · [[14:37](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=877s)] · [[15:07](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=907s)] · [[15:39](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=939s)] · [[16:10](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=970s)] · [[16:41](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=1001s)] · [[17:11](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=1031s)] · [[17:43](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=1063s)]

---

### Index file per segment (sparse index) `[18:13]`

Each segment has a companion **index** mapping selected offsets → **byte position** in the `.log` file.

Example for `000000.log` + `000000.index`:

| offset (indexed) | physical position in log (bytes) |
|---|---|
| 0 | 0 |
| 150 | 4200 |
| 300 | 8900 |
| 450 | 13200 |

#### Sparse indexing `[19:45]` · `[21:22]`
- **Not every offset** is indexed (index would explode in size)
- Index an entry roughly every **N bytes** written to the log (`index.interval.bytes` style config — he demonstrates with **4096**)
- Saves memory; enables faster approximate seek

#### Two-level lookup efficiency `[20:18]`
1. Pick the right **segment** by base offset / range
2. Use the **index** to jump near the byte offset inside that segment, then scan forward

If consumer wants offset 550 and the nearest index point is 450 → start near that physical position and scan.

```text
Topic → Partition → Segment(.log) + Index(.index)
                         ↑                ↑
                    event bytes     sparse offset→position
```

> Note: Modern Kafka also maintains time indexes (`.timeindex`) for timestamp-based seeks; this lecture focuses on the offset→position index.

Timestamp: [[18:13](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=1093s)] · [[18:45](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=1125s)] · [[19:15](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=1155s)] · [[19:45](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=1185s)] · [[20:18](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=1218s)] · [[20:50](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=1250s)] · [[21:22](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=1282s)]

---

### Worked example: building index entries `[21:52]`

Config in the example:
- Segment size: 1 GB (conceptually)
- **Index interval bytes = 4096**

Events written into `000000.log` (partition 0):

| Offset | Event size | File position (start) |
|---|---|---|
| 0 | 300 B | 0 |
| 1 | 500 B | 300 |
| 2 | 1000 B | 800 |
| 3 | 2000 B | 1800 |
| 4 | 500 B | 3800 |

Total bytes written: `300+500+1000+2000+500 = 4300`

`4300 > 4096` → create **one** index record for the latest write:

```text
000000.index
  offset 4  →  physical position 3800
```

Mental model: after enough bytes accumulate past the interval threshold, Kafka adds a sparse row so later seeks can binary-search / jump near the right place.

Timestamp: [[21:52](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=1312s)] · [[22:23](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=1343s)] · [[22:53](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=1373s)] · [[23:25](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=1405s)] · [[23:56](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=1436s)] · [[24:28](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=1468s)]

---

### How does the producer choose a partition? `[24:59]`

Producer publishes events E0, E1, E2… — which partition gets each message?

Three strategies he covers:

#### 1. Key-based partitioning `[25:29]`

- Message includes a **key** (e.g. `orderId`)
- All events with the **same key** go to the **same partition** → **ordering for that key is guaranteed**

Formula:

```text
partition = hash(key) % numPartitions
```

Publish shape (conceptual):

```text
publish(topic = "order-events", key = orderId, value = orderJson)
```

Illustrative examples (3 partitions):

| Event | Key | `hash(key) % 3` | Partition |
|---|---|---|---|
| E0 | `"123"` | → 1 | P1 |
| E1 | `"456"` | → 2 | P2 |
| E2 | `"789"` | → 0 | P0 |

```java
// Conceptual — DefaultPartitioner uses key hash when key != null
ProducerRecord<String, String> record =
    new ProducerRecord<>("order-events", orderId, orderJson);
producer.send(record);
```

Timestamp: [[24:59](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=1499s)] · [[25:29](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=1529s)] · [[26:00](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=1560s)] · [[26:31](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=1591s)]

#### 2. Round-robin (no key) `[26:31]`

- Publish with **no key** (`null`)
- Kafka spreads events across partitions in round-robin fashion for even load

```text
E0 → P0
E1 → P1
E2 → P2
E3 → P0   // wraps
...
```

Trade-off:
- **Even distribution** ✓
- **Ordering not guaranteed** for related events (they may land on different partitions) ✗

> Note: Modern Kafka default partitioner for null keys uses a **sticky** batching strategy (linger on one partition then rotate) rather than classic per-record round-robin — still “no key ⇒ no key-based order.” His mental model of even spread without key-order is the interview takeaway.

Timestamp: [[26:31](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=1591s)] · [[27:01](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=1621s)]

#### 3. Custom partitioning `[27:01]`

You write your own logic, e.g.:
- `country == "India"` → partition 0
- `country == "US"` → partition 1

He will show implementation when coding producers later (`Partitioner` interface / Spring config).

```java
// Conceptual custom partitioner sketch
public class CountryPartitioner implements Partitioner {
  @Override
  public int partition(String topic, Object key, byte[] keyBytes,
                       Object value, byte[] valueBytes, Cluster cluster) {
    String country = extractCountry(value);
    int n = cluster.partitionCountForTopic(topic);
    if ("India".equals(country)) return 0 % n;
    if ("US".equals(country)) return 1 % n;
    return Math.abs(country.hashCode()) % n;
  }
  // close / configure omitted
}
```

| Strategy | Key? | Ordering for related events | Distribution |
|---|---|---|---|
| Key-based | Yes | Same key → same partition → ordered | Depends on key cardinality |
| Round-robin / null key | No | Not guaranteed | Even |
| Custom | Optional | Whatever your logic ensures | Whatever you design |

Timestamp: [[27:01](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=1621s)] · [[27:33](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=1653s)]

---

### Broker `[28:03]`

**Broker** = a **single Kafka server instance**.

- Actually **stores data** and **serves clients** (producers and consumers)
- Think: the Kafka **server** process where partitions live

```text
Producer1 ──► [ Kafka Broker ]
                  Topic: order-events
                    P0 ████████
                    P1 ████████
                    P2 ████████
```

#### Critical line `[28:33]` · `[29:03]`

> A broker stores **some partitions** of **some topics**.

Meaning:
- One broker does **not** hold every topic in the system
- Even for a topic it hosts, it may **not** hold **all** partitions of that topic

Example mental picture with multiple topics:

```text
Topics: order-events (3 partitions), sales-events (2), product-events (3)
Broker-1 might hold: order-events P0, sales-events P1, product-events P0
(Other partitions live on other brokers — cluster lecture later)
```

#### Important note (slide) `[31:07]`
**Topics and partitions are distributed across multiple brokers.** That is why “one broker = some partitions of some topics.” Multi-broker / cluster details come later in the architecture series.

Timestamp: [[28:03](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=1683s)] · [[28:33](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=1713s)] · [[29:03](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=1743s)] · [[29:35](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=1775s)] · [[30:07](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=1807s)] · [[30:37](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=1837s)] · [[31:07](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=1867s)]

---

### What’s next (end of Part 1) `[31:07]`

Covered in Part 1:
- Producer, Topic, Partition (physical / ordered / append-only)
- Offsets, segments, indexes
- Partitioning strategies
- Broker

**Deferred to Part 2:** Consumer and Consumer Groups (gets more complicated; he deliberately stops here).

Timestamp: [[31:07](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=1867s)] · [[31:37](https://www.youtube.com/watch?v=fsmhYmzU-2M&t=1897s)]

---

### End-to-end mental model (Part 1)

```mermaid
flowchart TB
  PR[Producer]
  BR[Broker - Kafka server]
  T[Topic: order-events]
  P0[Partition 0]
  P1[Partition 1]
  P2[Partition 2]
  S0[Segments + .index]
  S1[Segments + .index]
  S2[Segments + .index]

  PR -->|key hash / RR / custom| BR
  BR --> T
  T --> P0
  T --> P1
  T --> P2
  P0 --> S0
  P1 --> S1
  P2 --> S2
```

---

### Interview questions / gotchas he highlights
- “What is Kafka?” → distributed event streaming platform: publish, store, subscribe
- Producer does not know/care about consumers
- Topic = logical category; partition = physical ordered append-only log
- Offsets are **per partition**, not global
- Order guaranteed **inside one partition only** — classic interview trap
- Same key → same partition (via hash) if you need per-entity order
- Null key → even distribution, lose related-event order
- Partition log is segmented; segment name ≈ base offset; sparse index every N bytes for fast seek
- Broker = one Kafka server; holds **some** partitions of **some** topics (data is distributed)

---

### Quick revision
- Kafka = distributed event streaming platform (publish + store + consume/replay)
- Producer publishes; ignores who consumes
- Topic = logical folder/category; many producers can share one topic
- Partition = physical ordered append-only log on disk
- Each partition has its own increasing offset counter
- Order guaranteed per partition; not across partitions
- New records only append; never rewrite mid-log
- Partition → many segments (`000000.log`, `000500.log`, …) for faster range reads
- Sparse `.index` maps some offsets → byte positions (`index.interval.bytes`)
- Partition pick: `hash(key)%n`, round-robin if no key, or custom logic
- Broker = Kafka server instance storing a subset of topic partitions
- Consumers / consumer groups → next lecture (Part 2)



---

<a id="lec-03"></a>

## 03. Kafka Architecture - Part2 | Event Driven Architecture


[↑ Index](#index) · [Parts](#parts)


> **Video:** [Kafka Architecture - Part2 | Event Driven Architecture](https://www.youtube.com/watch?v=75iKJ0sISKU)

### What this lecture covers
- Recap of Part 1: producer, topic, partition, segments/index, broker
- **Consumer** vs **Consumer Group** — two distinct ideas
- Two hard rules for partition assignment within/across groups
- Three sizing scenarios: consumers = / < / > partitions
- Independent **group-level** offsets (not per-consumer member)
- Internal topic **`__consumer_offsets`** (default 50 partitions) and hash routing
- **Auto-commit vs manual commit** (at-most-once vs at-least-once)
- Intro to **Kafka Cluster**: scalability, fault tolerance, high availability
- **Leader–Follower** replicas per partition; leader/follower duties
- Cliffhanger: who decides placement/leadership → **Controller** (Part 3)

---

### Recap and agenda `[0:00]`

Part 1 already covered: **producer**, **topic**, **partition**, **segments + index**, **broker**.

Part 2 starts the next building blocks: **consumer** and **consumer groups**, then moves into multi-broker **cluster** and **leader–follower** replicas.

Timestamp: [[0:00](https://www.youtube.com/watch?v=75iKJ0sISKU&t=0s)] · [[0:32](https://www.youtube.com/watch?v=75iKJ0sISKU&t=32s)]

---

### Consumer vs Consumer Group `[0:32]`

Diagram mental model from slides:

```text
Producer ──► Kafka Broker (topics/partitions)
                    │
        ┌───────────┴───────────┐
        ▼                       ▼
 Consumer Group:            Consumer Group:
 notification               analytics
  C1 … CN                    C1 … CN
```

- You can have **many groups** (e.g. `notification`, `analytics`)
- An application instance **joins one group** (via `group.id`)
- Same event stream can feed many independent services → each service = its own group

Timestamp: [[0:32](https://www.youtube.com/watch?v=75iKJ0sISKU&t=32s)] · [[1:02](https://www.youtube.com/watch?v=75iKJ0sISKU&t=62s)]

---

### Two rules for consumers and partitions `[1:02]`

#### Rule 1 — Within one group `[1:02]` · `[1:35]`

> In **one consumer group**, the **same partition is not read by multiple consumers**.

Multiple members of the **same** group **cannot** share one partition. Partition is the unit of parallelism **inside** a group.

#### Rule 2 — Across groups `[1:35]` · `[2:06]`

> Consumers in **different groups** **can** read the **same** partition.

Example: notification’s consumer and analytics’ consumer both read `order-events` P0 — that is fine and expected (fan-out / multi-subscriber streaming).

Timestamp: [[1:02](https://www.youtube.com/watch?v=75iKJ0sISKU&t=62s)] · [[1:35](https://www.youtube.com/watch?v=75iKJ0sISKU&t=95s)] · [[2:06](https://www.youtube.com/watch?v=75iKJ0sISKU&t=126s)]

---

### Assignment scenarios inside one group `[2:06]`

#### Scenario 1: Consumers = partitions `[2:06]`

| Topic | Group | Assignment |
|---|---|---|
| `order-events` (3 partitions) | `notification-service` (3 consumers) | C1→P0, C2→P1, C3→P2 |

Clean 1:1 mapping.

#### Scenario 2: Consumers < partitions `[2:06]` · `[2:39]`

| Topic | Group | Assignment |
|---|---|---|
| `order-events` (6 partitions) | `notification-service` (3 consumers) | C1→P0+P3, C2→P1+P4, C3→P2+P5 |

One consumer can own **multiple** partitions. Still: no two consumers in the group share the same partition.

#### Scenario 3: Consumers > partitions `[2:39]`

| Topic | Group | Assignment |
|---|---|---|
| `order-events` (3 partitions) | `notification-service` (5 consumers) | C1→P0, C2→P1, C3→P2, **C4 IDLE**, **C5 IDLE** |

Extra members sit idle. Scaling consumers past partition count does **not** increase parallelism for that topic.

> Note: In practice you usually set `partitions ≥ expected max group size` for that topic (or use more partitions later — partition count is hard to shrink).

Timestamp: [[2:06](https://www.youtube.com/watch?v=75iKJ0sISKU&t=126s)] · [[2:39](https://www.youtube.com/watch?v=75iKJ0sISKU&t=159s)] · [[3:11](https://www.youtube.com/watch?v=75iKJ0sISKU&t=191s)]

---

### Offsets are per (group, topic, partition) `[3:11]`

Each consumer group tracks progress **independently**:

```text
(Consumer group, topic, partition) → committed offset
```

Slide-style table:

| Consumer Group | Topic | Partition | Committed Offset |
|---|---|---|---|
| notification | order-events | 0 | 105 |
| notification | order-events | 1 | 98 |
| analytics | order-events | 0 | 60 |
| analytics | order-events | 1 | 45 |

Same topic+partition, different groups → **different** committed offsets (each service progresses at its own pace).

#### Stored at **group** level, not member level `[4:15]` · `[4:45]`

He stresses: Kafka does **not** store “Consumer-1 of notification is at 500.” It stores “**group notification** / topic / partition → offset.”

**Why:** if Consumer-1 dies and Consumer-2 takes over that partition after rebalance, the new member asks: “I’m in group `notification`; for `order-events` P0, how far did we get?” → start at committed+1.

Timestamp: [[3:11](https://www.youtube.com/watch?v=75iKJ0sISKU&t=191s)] · [[3:43](https://www.youtube.com/watch?v=75iKJ0sISKU&t=223s)] · [[4:15](https://www.youtube.com/watch?v=75iKJ0sISKU&t=255s)] · [[4:45](https://www.youtube.com/watch?v=75iKJ0sISKU&t=285s)] · [[5:15](https://www.youtube.com/watch?v=75iKJ0sISKU&t=315s)]

---

### Where offsets live: `__consumer_offsets` `[5:45]`

Kafka’s core storage model is **topic + partition**. Offset commits are themselves **Kafka messages** in an **internal** topic.

- Topic name: **`__consumer_offsets`**
- Created by Kafka (not by you)
- Default partitions: **50**
- UI often marks it as internal (`IN`)

```text
Kafka Broker
├── order-events     P0 P1 P2        ← your data
└── __consumer_offsets  P0 … P23 … P49  ← offset metadata
```

Timestamp: [[5:45](https://www.youtube.com/watch?v=75iKJ0sISKU&t=345s)] · [[6:18](https://www.youtube.com/watch?v=75iKJ0sISKU&t=378s)] · [[6:50](https://www.youtube.com/watch?v=75iKJ0sISKU&t=410s)] · [[7:21](https://www.youtube.com/watch?v=75iKJ0sISKU&t=441s)]

---

### How a commit is written `[7:52]` · `[8:23]`

Example: notification group finished processing `order-events` P0 through offset 500.

Logical publish into `__consumer_offsets`:

```text
Publish:
{
  topic: "__consumer_offsets",
  key:   notification_group_id,
  value: (group_id, topic, partition, committed_offset)
}
```

#### Which of the 50 partitions? `[9:24]` · `[9:54]`

```text
partition = hash(group_id) % 50
# e.g. hash("notification") % 50 = 23
```

**All** offset updates for that group go to the **same** `__consumer_offsets` partition (sticky routing by group id).

#### Why compute the partition? `[10:24]` · `[10:54]` · `[11:26]`

Recall Part 1: a broker stores only **some** partitions of **some** topics. In a multi-broker cluster, `__consumer_offsets` partitions are **spread** across brokers.

Knowing “group → partition 23” lets the client (or coordinator path) target the broker that **hosts the leader** of that partition.

```text
Broker1: __consumer_offsets P0–P20
Broker2: …
Broker3: __consumer_offsets P21–P49  ← includes P23
```

He defers “how do we know Broker3 hosts P23?” to the **cluster / metadata** story — but the **why hash** is: stable partition → find correct broker.

Timestamp: [[7:52](https://www.youtube.com/watch?v=75iKJ0sISKU&t=472s)] · [[8:23](https://www.youtube.com/watch?v=75iKJ0sISKU&t=503s)] · [[8:54](https://www.youtube.com/watch?v=75iKJ0sISKU&t=534s)] · [[9:24](https://www.youtube.com/watch?v=75iKJ0sISKU&t=564s)] · [[9:54](https://www.youtube.com/watch?v=75iKJ0sISKU&t=594s)] · [[10:24](https://www.youtube.com/watch?v=75iKJ0sISKU&t=624s)] · [[11:26](https://www.youtube.com/watch?v=75iKJ0sISKU&t=686s)] · [[11:58](https://www.youtube.com/watch?v=75iKJ0sISKU&t=718s)] · [[12:33](https://www.youtube.com/watch?v=75iKJ0sISKU&t=753s)] · [[13:03](https://www.youtube.com/watch?v=75iKJ0sISKU&t=783s)]

---

### Crash recovery using committed offsets `[13:34]` · `[14:04]`

1. Consumer-1 (group notification) owned `order-events` P0; crashes
2. After rebalance, Consumer-2 owns P0
3. Consumer-2 computes `hash(group_id) % 50` → e.g. 23
4. Finds broker hosting `__consumer_offsets` P23 **leader**
5. Asks: for `(notification, order-events, 0)`, what is committed offset?
6. Broker returns e.g. 500 → resume from **501**

Broker side (conceptual): maintains a map from the `__consumer_offsets` log:

| Key | Value |
|---|---|
| topic, partition (for that group) | committed offset |

> Note: Exact on-disk / in-memory structures are more involved (compacted topic + coordinator caches). His mental model — **key = group+topic+partition, value = offset** — is the interview-friendly version.

Timestamp: [[13:34](https://www.youtube.com/watch?v=75iKJ0sISKU&t=814s)] · [[14:04](https://www.youtube.com/watch?v=75iKJ0sISKU&t=844s)] · [[14:36](https://www.youtube.com/watch?v=75iKJ0sISKU&t=876s)] · [[15:06](https://www.youtube.com/watch?v=75iKJ0sISKU&t=906s)] · [[15:37](https://www.youtube.com/watch?v=75iKJ0sISKU&t=937s)]

---

### Offset commit strategies `[16:07]`

#### Strategy 1: Auto-commit (risky) `[16:39]` · `[17:10]`

Config idea: `auto.commit.interval.ms=5000` → commit every 5 seconds.

Failure timeline:

| Time | What happens |
|---|---|
| 0s | Poll events 0–99 |
| 1s | Still processing… |
| 5s | Auto-commit fires → commits offset **99** into `__consumer_offsets` |
| 6s | Crash after only processing through ~50 |
| 7s | Restart; last commit says 99 → resume at **100** |

**Result:** events 51–99 never processed → **lost** → classic **at-most-once** risk.

His takeaway: **auto-commit is risky**; prefer manual control for correctness-sensitive apps.

#### Strategy 2: Manual commit (batch) `[18:11]` · `[18:41]`

Recommended pattern:

1. Poll batch (e.g. 0–99)
2. Process **all** records
3. Commit offset 99 (wait for confirmation)
4. Continue next batch

| Crash timing | Outcome |
|---|---|
| Before commit | Reprocess from last commit → **duplicates** → **at-least-once** |
| After commit | No reprocess of that batch |

#### Per-record commit? `[19:12]` · `[19:43]`

Committing after **every** event is possible but **not recommended** under high volume — each commit is another write to the broker / `__consumer_offsets`. Choose a **batch size** that fits your business latency vs duplicate window.

```java
// Conceptual Spring / consumer loop (illustrative)
ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(500));
for (ConsumerRecord<String, String> r : records) {
    process(r); // your business logic
}
consumer.commitSync(); // after full batch — manual commit
```

Timestamp: [[16:07](https://www.youtube.com/watch?v=75iKJ0sISKU&t=967s)] · [[16:39](https://www.youtube.com/watch?v=75iKJ0sISKU&t=999s)] · [[17:10](https://www.youtube.com/watch?v=75iKJ0sISKU&t=1030s)] · [[17:40](https://www.youtube.com/watch?v=75iKJ0sISKU&t=1060s)] · [[18:11](https://www.youtube.com/watch?v=75iKJ0sISKU&t=1091s)] · [[18:41](https://www.youtube.com/watch?v=75iKJ0sISKU&t=1121s)] · [[19:12](https://www.youtube.com/watch?v=75iKJ0sISKU&t=1152s)] · [[19:43](https://www.youtube.com/watch?v=75iKJ0sISKU&t=1183s)]

---

### Checkpoint: definitions should be clear `[20:14]`

By now you should be solid on: **producer, topic, partition, broker, consumer, consumer group** (+ offsets / `__consumer_offsets` / commit strategies).

Next: “real” multi-broker Kafka — the **cluster**.

Timestamp: [[20:14](https://www.youtube.com/watch?v=75iKJ0sISKU&t=1214s)] · [[20:45](https://www.youtube.com/watch?v=75iKJ0sISKU&t=1245s)]

---

### Kafka Cluster `[20:45]`

**Kafka cluster** = group of brokers working together to provide:

| Goal | Meaning |
|---|---|
| **Scalability** | Distribute load across multiple servers |
| **Fault tolerance** | Keep operating if brokers fail |
| **High availability** | No single point of failure |

Each broker still holds only **some** topics’ **some** partitions. The cluster is many such brokers coordinated together.

He claims: even if a broker / partition / “topic” has issues, the system can keep running — **how** is the next topic (leader–follower + later controller/ISR).

Timestamp: [[20:45](https://www.youtube.com/watch?v=75iKJ0sISKU&t=1245s)] · [[21:15](https://www.youtube.com/watch?v=75iKJ0sISKU&t=1275s)] · [[21:45](https://www.youtube.com/watch?v=75iKJ0sISKU&t=1305s)] · [[22:16](https://www.youtube.com/watch?v=75iKJ0sISKU&t=1336s)]

---

### Leader–Follower partitions `[22:16]` · `[22:46]`

For **each partition**: **one** broker holds the **leader** replica; other brokers hold **followers** (replicas).

Example setup:

- Topic: `order-events`
- Partitions: 3 (P0, P1, P2)
- **Replication factor (RF) = 2** → each partition has **2 copies** (1 leader + 1 follower)

```text
P0: leader + follower
P1: leader + follower
P2: leader + follower
→ 6 replica instances total, distributed across brokers
```

#### Concrete distribution (his slide) `[23:47]` · `[24:19]` · `[24:50]` · `[25:20]`

Example cluster with 3 brokers:

| Broker | Holds |
|---|---|
| Broker-1 | P0 **Leader**, P1 Follower |
| Broker-2 | P1 **Leader**, P2 Follower |
| Broker-3 | P2 **Leader**, P0 Follower |

No single broker holds all leaders for the topic — load and risk are spread.

#### Who serves clients? `[26:22]` · `[26:53]`

- **Leader** handles **writes and reads** for that partition
- **Followers** are standby: replicate and stay ready to become leader
- Until failover, followers **do not** serve producer/consumer requests (in the model he teaches)

> Note: Modern Kafka can optionally allow **follower fetches** (e.g. rack-aware / `replica.selector.class`) so consumers read from a nearby replica. Classic interview default (and this course’s model): **leader-only** I/O.

#### Tie-back to partitioning `[27:25]` · `[27:56]`

Producer still does `hash(key) % numPartitions` → e.g. P1. Then it must send to the broker that hosts **P1’s leader** — same reason `__consumer_offsets` commits need the leader of the hashed partition.

Timestamp: [[22:16](https://www.youtube.com/watch?v=75iKJ0sISKU&t=1336s)] · [[22:46](https://www.youtube.com/watch?v=75iKJ0sISKU&t=1366s)] · [[23:16](https://www.youtube.com/watch?v=75iKJ0sISKU&t=1396s)] · [[23:47](https://www.youtube.com/watch?v=75iKJ0sISKU&t=1427s)] · [[24:19](https://www.youtube.com/watch?v=75iKJ0sISKU&t=1459s)] · [[25:20](https://www.youtube.com/watch?v=75iKJ0sISKU&t=1520s)] · [[26:22](https://www.youtube.com/watch?v=75iKJ0sISKU&t=1582s)] · [[27:25](https://www.youtube.com/watch?v=75iKJ0sISKU&t=1645s)] · [[28:26](https://www.youtube.com/watch?v=75iKJ0sISKU&t=1706s)]

---

### Leader vs Follower responsibilities `[28:26]` · `[28:57]`

**Leader:**
- Handle all producer **writes**
- Handle all consumer **reads**
- Maintain partition logs
- Coordinate with followers

**Follower:**
- Replicate data from leader
- Stay in sync with leader
- Ready to become leader if current leader fails
- **Do not** serve client (producer/consumer) requests

```mermaid
flowchart LR
  P[Producer] -->|write| L[Leader replica]
  C[Consumer] -->|read| L
  L -->|replicate| F1[Follower]
  L -->|replicate| F2[Follower]
```

Timestamp: [[28:26](https://www.youtube.com/watch?v=75iKJ0sISKU&t=1706s)] · [[28:57](https://www.youtube.com/watch?v=75iKJ0sISKU&t=1737s)]

---

### Who decides placement? → Controller (next) `[29:29]` · `[30:00]`

Open questions he leaves for Part 3:

- Which broker hosts which partition **replica**?
- Which replica becomes **leader** vs **follower**?

**Answer preview:** the **Controller**.

He stops once leader–follower is clear; asks viewers to comment with doubts.

Timestamp: [[29:29](https://www.youtube.com/watch?v=75iKJ0sISKU&t=1769s)] · [[30:00](https://www.youtube.com/watch?v=75iKJ0sISKU&t=1800s)]

---

### Interview questions / gotchas he highlights
- Same partition: **one consumer per group**; **many groups** OK
- Extra consumers beyond partition count → **idle** (wasted resources)
- Offsets are **(group, topic, partition)** — not per member id
- Offsets live in internal topic **`__consumer_offsets`** (default **50** partitions)
- Route: `hash(group.id) % 50` → sticky partition for that group’s offset data
- Auto-commit after N ms can **lose** unprocessed records (at-most-once)
- Manual batch commit → at-least-once / duplicates on crash before commit
- Cluster goals: scale + fault tolerance + HA
- RF creates leader + follower copies; only **leader** serves clients (classic model)
- Next interview piece: **Controller** decides replica placement and leadership

---

### Quick revision
- Consumer group = set of members sharing work on topic partitions
- Rule: one partition → at most one member **per group**
- Multiple groups independently read the same partitions (fan-out)
- Committed offsets tracked per group, not per consumer instance
- `__consumer_offsets` stores commits; default 50 partitions
- `hash(groupId) % 50` picks the offsets partition (and thus which broker to talk to)
- Auto-commit interval can skip unprocessed data on crash
- Prefer manual commit after successful batch processing
- Cluster = many brokers for scale / FT / HA
- Each partition has one leader + followers (RF); leader does R/W
- Followers replicate and standby for failover
- Controller (Part 3) elects leaders and places replicas



---

<a id="lec-04"></a>

## 04. Kafka Architecture - Part3 | Event Driven Architecture


[↑ Index](#index) · [Parts](#parts)


> **Video:** [Kafka Architecture - Part3 | Event Driven Architecture](https://www.youtube.com/watch?v=TQLGDfJdXrQ)

### What this lecture covers
- Picking up from Part 2: who places replicas and elects leaders → **Controller**
- Controller duties; dual-role vs dedicated controller
- Topic-create path: Admin/Producer → any broker → active controller → brokers
- Single controller = brain / SPOF → need **multiple controllers** without a “controller of controllers”
- **KRaft** (modern) vs **ZooKeeper** (legacy); Zab vs Raft
- **Quorum** = majority; active vs standby controllers
- KRaft metadata commit flow (local log → replicate → quorum commit → heartbeats carry last committed offset)
- **ISR** (In-Sync Replicas): definition, lag, `replica.lag.time.max.ms`
- Producer **acks**: `0` / `1` / `all` and ISR
- **`min.insync.replicas`** — partition unavailable when ISR too small
- Teaser: end-to-end produce/consume flows in Part 4

---

### Continuity from Part 2 `[0:00]`

Part 2 ended with leader–follower layout across brokers and the open question:

> Who decides which broker hosts which replica, and which replica is leader vs follower?

Answer: the **Controller**.

Timestamp: [[0:00](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=0s)] · [[0:30](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=30s)]

---

### What is the Controller? `[0:30]` · `[1:01]`

Controller is still a **broker** (Kafka process), but with a **special role**:

- **Create** topics (and related partition setup)
- **Elect** partition leaders and followers
- **Detect broker failures** via heartbeats
- **Notify** all brokers about metadata changes

In short: manages **cluster metadata** (topics, partitions, brokers, leadership, …). Brokers send heartbeats so the controller knows who is up/down and can reassign leadership.

#### Dual role vs dedicated `[2:06]` · `[2:36]`

A controller node can:

| Mode | Meaning |
|---|---|
| Dual | Normal broker (produce/consume I/O) **+** controller role |
| Dedicated | Controller-only (simpler diagrams; what he uses) |

For teaching he draws a **dedicated** controller so produce/consume traffic and control-plane duties stay visually separate.

```text
Kafka Cluster
├── Broker-1 (data)
├── Broker-2 (data)
└── Controller  →  _cluster_metadata.log
```

Timestamp: [[0:30](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=30s)] · [[1:01](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=61s)] · [[1:34](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=94s)] · [[2:06](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=126s)] · [[2:36](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=156s)] · [[3:06](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=186s)] · [[3:36](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=216s)]

---

### Topic create flow (pre-KRaft detail) `[3:36]` · `[4:09]` · `[4:40]`

Request: create `order-events` with **3 partitions**, **RF=2** → 6 replica slots to place.

In his simplified dedicated-controller world:

1. Producer / **Admin CLI** talks to **any data broker** (not the controller directly for this path)
2. That broker **forwards** the create-topic request to the **active controller**
3. Controller:
   - Creates topic/partitions
   - Decides leaders and followers per partition
   - Writes/updates **cluster metadata log** (`__cluster_metadata` / `_cluster_metadata.log` in his slides)
4. Controller **pushes metadata updates** to all brokers so everyone knows the layout

```mermaid
flowchart LR
  A[Admin / Producer] --> B[Any Broker]
  B --> C[Active Controller]
  C -->|update metadata| C
  C --> B1[Broker1]
  C --> B2[Broker2]
  C --> BN[Broker N]
```

Timestamp: [[3:36](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=216s)] · [[4:09](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=249s)] · [[4:40](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=280s)] · [[5:11](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=311s)] · [[5:42](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=342s)] · [[6:12](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=372s)]

---

### The “controller of controllers” loop `[6:12]` · `[6:43]`

If one controller is the **brain**, what if it fails?

Naive answer: run **multiple** controllers. Then: who coordinates **those**? Another controller? → infinite loop / new bottleneck.

Solutions historically:

| Approach | Era |
|---|---|
| **ZooKeeper** | Legacy |
| **KRaft** (Kafka Raft) | Modern |

He **does not** deep-dive ZooKeeper — deprecated in Kafka **≥ 3.x**, replaced by KRaft.

> Note: ZooKeeper mode is removed in **Kafka 4.0**. KRaft has been the recommended path for some time; treat ZooKeeper as historical context only.

Timestamp: [[6:12](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=372s)] · [[6:43](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=403s)] · [[7:15](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=435s)]

---

### Why ZooKeeper was replaced `[7:46]` · `[8:17]` · `[8:48]`

Both ZooKeeper and KRaft help manage **cluster metadata** (topics, partitions, brokers, controller election).

| | ZooKeeper | KRaft |
|---|---|---|
| Nature | **External** distributed system | **Built into** Kafka |
| Ops | Deploy / monitor / maintain **separately** | No external metadata dependency |
| Consensus | **Zab** | **Raft** (hence “Kafka Raft”) |

Single controller without consensus = **SPOF**: can’t create topics; can’t react to broker death; metadata lost with that node.

KRaft logic lives **with the controller processes** — not a separate product you operate beside Kafka.

Timestamp: [[7:46](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=466s)] · [[8:17](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=497s)] · [[8:48](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=528s)] · [[9:18](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=558s)]

---

### Why consensus? One controller is a bottleneck `[9:18]` · `[9:48]` · `[10:20]`

Controller responsibilities (why losing it hurts):

- Store cluster metadata
- Create / delete topics
- Decide partition leaders & followers
- Track broker heartbeats; detect failures
- Redistribute partition responsibility when a broker dies
- Keep brokers updated with cluster info

If that single controller dies → cluster control plane **unavailable**; metadata can be lost.

**Need:** multiple controllers + a way for them to agree **without** a meta-controller → **Raft consensus (KRaft)**.

Timestamp: [[9:18](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=558s)] · [[9:48](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=588s)] · [[10:20](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=620s)]

---

### Multiple controllers: active + standby `[10:50]` · `[11:23]`

```text
Controller 1 — Active (Leader)
Controller 2 — Standby (Follower)
Controller 3 — Standby (Follower)
         ↕ heartbeats / Raft
```

- **One** active controller per cluster
- Others are **standby**
- They coordinate via **Raft**, not via another Kafka “super-controller”

Internal Raft election mechanics are **out of scope** for this lecture; he focuses on **quorum** intuition.

Timestamp: [[10:50](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=650s)] · [[11:23](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=683s)] · [[11:56](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=716s)]

---

### Quorum = majority `[11:56]` · `[12:27]` · `[12:58]`

**Quorum** = majority of nodes.

Formula he uses: \(\lfloor N/2 \rfloor + 1\) (spoken as “(N/2)+1”).

Example: **3** controllers → quorum **2**. At least 2 controllers must agree before a decision is final.

Quorum applies to:

1. Which controller becomes **active**
2. Any **cluster metadata** change

Timestamp: [[11:56](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=716s)] · [[12:27](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=747s)] · [[12:58](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=778s)] · [[13:28](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=808s)]

---

### Create-topic flow with KRaft `[13:28]` · `[13:59]` · `[14:32]`

1. Admin/Producer: create `order-events`, 3 partitions, RF=2
2. Request hits **any broker**
3. Broker forwards to **active controller only**
4. Active controller:
   - Creates topic; decides leader/follower placement
   - Appends a **new metadata record** (e.g. offset **100**) to its local cluster metadata log
5. Record is **written locally but not committed** yet
   - Prior committed offset e.g. **99** (“everyone already agreed through 99”)
6. Active controller’s **KRaft layer** starts quorum replication to standby controllers
7. Standbys append offset 100 locally (**uncommitted**); last committed still 99; ACK back
8. On **majority** success → active **commits** offset 100; last committed = 100
9. Committed metadata is **propagated to data brokers**
10. Active sends **heartbeats** to standbys including **last committed offset = 100**
11. Standbys mark their local offset 100 as **committed** (they already had the bytes; commit is the agreement signal)

Mental model he wants:

| Layer | Job |
|---|---|
| Controller “business” logic | Create topic, pick leaders/followers |
| KRaft layer | Storage + consensus (quorum commit of metadata) |

KRaft is **part of** the controller process — not a separate box you talk to over the network like ZooKeeper.

He equates **last committed offset** on the metadata log with the idea of a **high watermark** (HWM) for that log — “buzzword” for interview familiarity.

> Note: On **data** partitions, high watermark / LEO / LSO have precise replica meanings used later with transactions/EOS. Here he only means: **committed metadata offset that the quorum has agreed on**.

Timestamp: [[13:28](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=808s)] · [[13:59](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=839s)] · [[14:32](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=872s)] · [[15:04](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=904s)] · [[15:34](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=934s)] · [[16:05](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=965s)] · [[16:36](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=996s)] · [[17:09](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=1029s)] · [[17:40](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=1060s)] · [[18:11](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=1091s)] · [[18:41](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=1121s)] · [[19:11](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=1151s)] · [[19:43](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=1183s)] · [[20:13](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=1213s)] · [[20:44](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=1244s)] · [[21:17](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=1277s)] · [[21:47](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=1307s)]

---

### ISR — In-Sync Replicas `[21:47]` · `[22:18]` · `[22:50]`

Controller also tracks **ISR** as important cluster metadata.

**ISR (per partition):** list of replicas that are **fully caught up** (in sync) with the leader.

Example:

- Topic `order-events`, partition 1, **RF=3**
- Leader: Broker1; Followers: Broker2, Broker3
- Healthy: `ISR = {B1, B2, B3}`

#### Lagging follower removed `[23:55]` · `[24:25]` · `[24:56]`

```text
B1 Leader:   [0][1][2][3][4][5][6][7][8][9]  LEO≈9
B2 Follower: [0][1][2][3][4][5][6][7][8][9]  in sync
B3 Follower: [0][1][2][3][4][5][6]           out of sync
→ ISR = {B1, B2}   (B3 temporarily removed)
```

Followers **pull** (fetch) from the leader to catch up — Kafka remains pull-oriented for replica sync too.

#### When is a follower “in sync”? `[25:28]` · `[26:01]` · `[26:33]`

A follower stays in ISR if:

1. Its offset is close enough to the leader’s log end
2. It stays within **`replica.lag.time.max.ms`** (he uses ~30s as the mental default)

Removed from ISR if it **stops fetching** or is **too slow**.

Leader detects lag → updates ISR → asks **controller** to alter cluster metadata ISR for that partition.

> Note: Default `replica.lag.time.max.ms` is **30000** (30 seconds). Older Kafka also had `replica.lag.max.messages` (removed); time-based lag is the modern criterion.

Timestamp: [[21:47](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=1307s)] · [[22:50](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=1370s)] · [[23:22](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=1402s)] · [[23:55](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=1435s)] · [[24:56](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=1496s)] · [[25:28](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=1528s)] · [[26:33](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=1593s)] · [[27:04](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=1624s)]

---

### Why ISR matters: producer `acks` `[27:04]` · `[27:34]` · `[28:04]`

Produce goes to the **leader** of the chosen partition. Leader appends to its partition log (segment file).

If producer uses **`acks=all`** (he says “acknowledge / ack”):

> Leader waits until **all replicas currently in the ISR** have the record, **then** ACKs the producer.

#### Possible ack values `[29:38]` · `[30:08]` · `[30:38]`

| Value | Behavior |
|---|---|
| **0** | Fire-and-forget: send to leader; **do not wait** for any response; treat as success immediately |
| **1** | Wait until **leader** has written to its local log; then ACK — **do not** wait for followers |
| **all** (`-1`) | Wait until **all ISR members** have the record |

```java
props.put("acks", "all"); // strongest durability among classic acks
```

Timestamp: [[27:04](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=1624s)] · [[28:04](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=1684s)] · [[28:37](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=1717s)] · [[29:07](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=1747s)] · [[29:38](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=1778s)] · [[30:08](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=1808s)] · [[30:38](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=1838s)]

---

### Can ISR become empty? `min.insync.replicas` `[30:38]` · `[31:08]` · `[31:38]`

He argues ISR **won’t be empty** in the trivial sense: the **leader** remains in the set even if all followers lag out.

Separately, cluster config **`min.insync.replicas`** (example **2**) means: for `acks=all` produces to succeed, ISR size must be **≥** this minimum.

Example:

- RF=3; both followers removed → `ISR = {leader only}` size 1
- `min.insync.replicas=2`
- Producer with `acks=all` → **fail** / partition effectively **unavailable** for durable writes meeting that policy

```text
If |ISR| < min.insync.replicas  →  durable (acks=all) writes rejected
```

> Note: Exact exception is typically `NotEnoughReplicasException` / `NotEnoughReplicasAfterAppendException` depending on timing. Pair `acks=all` with `min.insync.replicas ≥ 2` (and RF ≥ that) for meaningful durability.

Timestamp: [[30:38](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=1838s)] · [[31:08](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=1868s)] · [[31:38](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=1898s)] · [[32:09](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=1929s)] · [[32:41](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=1961s)] · [[33:14](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=1994s)]

---

### What’s next `[33:14]`

Part 4 stitches everything into:

- End-to-end **producer write** flow
- End-to-end **consumer read** flow

(after topics exist and metadata is already on brokers)

Timestamp: [[33:14](https://www.youtube.com/watch?v=TQLGDfJdXrQ&t=1994s)]

---

### Interview questions / gotchas he highlights
- Controller = special broker managing cluster metadata + leader election + failure detection
- Clients hit **brokers**; brokers talk to **active controller** for metadata mutations
- One controller without quorum = SPOF / “brain”
- Don’t invent a controller-of-controllers — use **Raft/KRaft quorum**
- ZooKeeper external + Zab; KRaft in-process + Raft; ZK deprecated in 3.x+
- Quorum = majority; with 3 controllers need 2 votes
- Metadata append → replicate → **commit on majority** → heartbeats carry last committed offset to standbys
- ISR = replicas caught up with leader; lag/time → removed; leader asks controller to update metadata
- `acks=all` means **all current ISR**, not necessarily all RF slots if some are out of sync
- `min.insync.replicas` floors how small ISR may be for durable writes

---

### Quick revision
- Controller elects leaders, places replicas, tracks broker health, pushes metadata
- Active controller + standbys coordinated by **KRaft (Raft)**
- Quorum (N/2+1) decides leader and metadata commits
- ZooKeeper was external; KRaft is built-in — prefer KRaft
- Create topic: any broker → active controller → quorum commit → brokers updated
- ISR lists in-sync replicas per partition; slow followers drop out
- `replica.lag.time.max.ms` bounds how long lag is tolerated
- Producer acks: 0 / 1 / all (all waits for ISR)
- `min.insync.replicas` + `acks=all` = durability gate
- Next: full produce + consume flows (Part 4)



---

<a id="lec-05"></a>

## 05. Kafka Architecture - Part4 | Event Driven Architecture


[↑ Index](#index) · [Parts](#parts)


> **Video:** [Kafka Architecture - Part4 | Event Driven Architecture](https://www.youtube.com/watch?v=5phy_mbrOBw)

### What this lecture covers
- Stitching Parts 1–3 into **complete producer write flow**
- **Complete consumer read flow**: join group, group coordinator, offset fetch, poll, commit
- Why the broker holding `__consumer_offsets` leader for a group is the **Group Coordinator**
- Consumer metadata vs **cluster** metadata (controller not involved in group membership)
- Consumer commits default to waiting like **acks=all** on the offsets partition
- Kafka consumers are **pull**, not push
- **Log cleanup**: `delete` (time/size retention) vs `compact` (latest value per key)
- Why Kafka is fast on disk: **page cache** (writes) + **zero-copy / `sendfile()`** (reads)
- Teaser: failure scenarios in Part 5

---

### Agenda / stitch-together `[0:00]`

Already covered: producer, topic, partition, segments, broker, cluster, controller, KRaft, ISR.

Assumption for the flows: topics exist; leader/follower decided; brokers have cluster metadata.

He asks you to **pause** on each step and map it to earlier lectures.

Timestamp: [[0:00](https://www.youtube.com/watch?v=5phy_mbrOBw&t=0s)] · [[0:32](https://www.youtube.com/watch?v=5phy_mbrOBw&t=32s)]

---

### Complete producer write flow `[0:32]`

#### Step 1 — Create the event `[1:02]`

Producer builds a record, e.g.:

```text
topic: order-events
key:   order-123
value: <order JSON>
acks:  all
```

`acks=all` later drives waiting on **ISR**.

#### Step 2 — Fetch cluster metadata `[1:33]` · `[2:03]` · `[2:34]` · `[3:05]`

Producer must know: for each partition of the topic, **which broker is leader**.

- Asks **any broker** for metadata
- Brokers usually already have a copy (controller previously pushed updates)
- If stale/missing, broker asks **active controller**, then returns metadata to the producer

Example metadata the producer caches:

| Partition | Leader |
|---|---|
| 0 | Broker1 |
| 1 | Broker2 |
| 2 | Broker3 |

#### Step 3 — Choose partition `[3:35]`

```text
partition = hash(key) % numPartitions
# hash("order-123") % 3 = 1  →  Partition 1
```

#### Step 4–5 — Send to the leader `[4:06]`

From metadata: P1 leader = **Broker2** → produce **directly** to Broker2 (not to a random broker for the write).

#### Step 6 — Leader appends `[4:38]`

Broker2 writes into `order-events` partition 1 log (appropriate **segment**), e.g. new event at **offset 101**.

#### Step 7–8 — ISR wait if `acks=all` `[4:38]` · `[5:09]` · `[5:40]`

Leader checks ISR (e.g. `{B1, B2, B3}`). B2 already has the record. Followers B1 and B3 **fetch/poll** the new data, append, ACK the leader.

When **all ISR** members have it → leader responds **success** to the producer.

```mermaid
sequenceDiagram
  participant P as Producer
  participant Any as Any Broker
  participant C as Active Controller
  participant L as Leader Broker2
  participant F as Followers ISR

  P->>Any: metadata request
  Any-->>P: leaders map (or via Controller)
  P->>P: hash(key)%N → P1
  P->>L: Produce (acks=all)
  L->>L: append offset 101
  F->>L: fetch / replicate
  F-->>L: ISR ACKs
  L-->>P: success
```

Timestamp: [[1:02](https://www.youtube.com/watch?v=5phy_mbrOBw&t=62s)] · [[1:33](https://www.youtube.com/watch?v=5phy_mbrOBw&t=93s)] · [[2:34](https://www.youtube.com/watch?v=5phy_mbrOBw&t=154s)] · [[3:35](https://www.youtube.com/watch?v=5phy_mbrOBw&t=215s)] · [[4:06](https://www.youtube.com/watch?v=5phy_mbrOBw&t=246s)] · [[4:38](https://www.youtube.com/watch?v=5phy_mbrOBw&t=278s)] · [[5:09](https://www.youtube.com/watch?v=5phy_mbrOBw&t=309s)] · [[5:40](https://www.youtube.com/watch?v=5phy_mbrOBw&t=340s)]

---

### Complete consumer read flow `[5:40]` · `[6:12]`

#### Step 1 — Start / join group `[6:12]`

Consumer wants `group.id = "notification-service"`.

Producers/consumers are **clients**; brokers are **servers** that admit members to groups.

#### Step 2 — Find `__consumer_offsets` partition for this group `[6:44]` · `[7:14]`

Same formula as Part 2:

```text
hash("notification-service") % 50 = 23
```

Partition **23** of `__consumer_offsets` owns this group’s offset / group-related data path.

Why compute it? Multi-broker cluster — only one broker hosts the **leader** of P23.

#### Step 3 — Metadata for offsets topic `[8:16]` · `[8:47]` · `[9:18]` · `[9:48]`

Consumer asks any broker for metadata (who leads which `__consumer_offsets` partition). If needed, broker consults controller — this **is** cluster metadata (topics/partitions/brokers).

Example: P23 leader = **Broker3**.

#### Step 4 — Talk to Group Coordinator `[10:21]` · `[10:52]` · `[11:23]`

Consumer must contact the **leader** of `__consumer_offsets` P23 (followers cannot take the join/write path).

That leader broker is called the **Group Coordinator** for this group because:

- `hash(groupId) % 50` is stable → same offsets partition forever for that group
- That partition’s leader broker always receives this group’s coordinator traffic

Partitioning `__consumer_offsets` is how Kafka **shards** many groups across brokers.

#### Step 5 — Join + assign partitions `[11:53]` · `[12:25]` · `[12:58]`

Broker3 (coordinator):

- Updates **consumer** metadata (membership, assignment)
- Assigns work, e.g. new Consumer3 → `order-events` **P2**

Critical distinction he draws:

| Kind of info | Where | Controller? |
|---|---|---|
| Cluster: topics, partition leaders, brokers | Cluster metadata / controller path | Yes |
| Consumer: group membership, who owns which data partition, committed offsets | **`__consumer_offsets`** | **No** |

Consumer group state is **not** cluster metadata in his model.

#### Durability of join/assignment updates `[13:30]` · `[14:02]` · `[14:33]`

Producer passes `acks`. Consumer join/commit path does **not** pass an ack knob the same way — he says it effectively behaves like **wait for all replicas** of that `__consumer_offsets` partition (leader + followers in ISR sync the membership/offset state).

#### Step 6 — Fetch last committed offset `[14:33]` · `[15:03]` · `[15:34]` · `[16:04]`

New assignee may be replacing a crashed member → must know resume point.

Again goes to **same group coordinator** (same hash → P23 → Broker3).

Coordinator looks up key `(group, topic, partition)` in `__consumer_offsets` → e.g. last committed **100** → start at **101**.

#### Step 7–9 — Fetch data from the **data** partition leader `[16:35]` · `[17:06]` · `[17:37]`

Consumer is assigned `order-events` P2. Metadata says P2 leader = Broker2.

```text
Fetch from Broker2: start offset 101, max bytes e.g. 200
Broker returns sequential offsets until byte budget filled (e.g. 101…501)
```

`max.poll.records` / fetch byte configs control batch size (he uses “200 bytes” as a teaching knob).

#### Steps 10–13 — Process, commit, loop `[17:37]` · `[18:08]` · `[18:39]` · `[19:09]`

Manual batch pattern:

1. Process all fetched events
2. Commit to group coordinator (Broker3 / `__consumer_offsets` P23): processed through e.g. **501**
3. Continuously **poll** again — next fetch from 502, another batch, …

```mermaid
flowchart TB
  S1[Join group via Group Coordinator] --> S2[Get committed offset]
  S2 --> S3[Fetch from data partition leader]
  S3 --> S4[Process batch]
  S4 --> S5[Commit offset to coordinator]
  S5 --> S3
```

Timestamp: [[6:12](https://www.youtube.com/watch?v=5phy_mbrOBw&t=372s)] · [[6:44](https://www.youtube.com/watch?v=5phy_mbrOBw&t=404s)] · [[7:45](https://www.youtube.com/watch?v=5phy_mbrOBw&t=465s)] · [[8:47](https://www.youtube.com/watch?v=5phy_mbrOBw&t=527s)] · [[10:21](https://www.youtube.com/watch?v=5phy_mbrOBw&t=621s)] · [[11:53](https://www.youtube.com/watch?v=5phy_mbrOBw&t=713s)] · [[12:58](https://www.youtube.com/watch?v=5phy_mbrOBw&t=778s)] · [[14:33](https://www.youtube.com/watch?v=5phy_mbrOBw&t=873s)] · [[16:35](https://www.youtube.com/watch?v=5phy_mbrOBw&t=995s)] · [[17:37](https://www.youtube.com/watch?v=5phy_mbrOBw&t=1057s)] · [[18:39](https://www.youtube.com/watch?v=5phy_mbrOBw&t=1119s)] · [[19:09](https://www.youtube.com/watch?v=5phy_mbrOBw&t=1149s)]

---

### Pull model (not push) `[19:39]`

Big takeaway from the end-to-end consumer flow:

> Consumers **pull** (poll). Kafka does **not** push events to consumers.

Consumers control pace by how often / how much they fetch.

Timestamp: [[19:39](https://www.youtube.com/watch?v=5phy_mbrOBw&t=1179s)] · [[20:11](https://www.youtube.com/watch?v=5phy_mbrOBw&t=1211s)]

---

### Log compaction strategies / cleanup policies `[20:11]` · `[20:42]`

Kafka keeps appending. How do old segments go away?

Two policies (he groups under “log compaction strategies”; precise Kafka name is **`cleanup.policy`**):

| Policy | Idea |
|---|---|
| **delete** (default) | Drop old segments by **time** and/or **size** |
| **compact** | Keep **latest value per key** |

Cleanup is an **async** background job — not on the write path.

#### Policy 1: delete `[20:42]` · `[21:12]` · `[21:42]`

```properties
cleanup.policy=delete
retention.ms=604800000
retention.bytes=1073741824
```

(7 days; 1 GiB examples from slides)

**Time-based (segment granularity):**

| Segment | Age | Action |
|---|---|---|
| Segment1 | 8 days | **DELETED** (past 7-day retention) |
| Segment2 | 6 days | **KEPT** |

**Size-based:** if partition total > `retention.bytes` (e.g. 1GB + 200MB = 1.2GB), delete **oldest** segment(s) until under limit.

Always think **segment level**, not “delete one random offset in the middle of an active segment.”

#### Policy 2: compact `[22:14]` · `[22:46]` · `[23:19]` · `[23:50]`

```properties
cleanup.policy=compact
```

Keeps only the **latest** record for each **key** (keys required for this to make sense).

Before:

| offset | key | record |
|---|---|---|
| 100 | user1 | v1 |
| 101 | user2 | v1 |
| 102 | user1 | v2 |
| 103 | user3 | v1 |
| 104 | user2 | v2 |

After compaction:

| offset | key | record |
|---|---|---|
| 102 | user1 | v2 |
| 104 | user2 | v2 |
| 103 | user3 | v1 |

Properties he lists:

- Happens at **segment** level
- **Asynchronous**
- Does **not** block writes
- Does **not** guarantee **immediate** cleanup

> Note: Topics can also use `cleanup.policy=compact,delete` (both). Compacted topics are the foundation for changelog / KTable-style state later in the Streams part of the playlist.

Timestamp: [[20:42](https://www.youtube.com/watch?v=5phy_mbrOBw&t=1242s)] · [[21:12](https://www.youtube.com/watch?v=5phy_mbrOBw&t=1272s)] · [[21:42](https://www.youtube.com/watch?v=5phy_mbrOBw&t=1302s)] · [[22:14](https://www.youtube.com/watch?v=5phy_mbrOBw&t=1334s)] · [[23:19](https://www.youtube.com/watch?v=5phy_mbrOBw&t=1399s)] · [[24:23](https://www.youtube.com/watch?v=5phy_mbrOBw&t=1463s)]

---

### Why is Kafka fast on disk? `[24:23]` · `[24:53]`

Common doubt: disk I/O is “slow” — how is Kafka high throughput?

Two answers: **write path** and **read path**.

#### Write path: OS page cache + sequential append `[24:53]` · `[25:27]` · `[25:57]` · `[26:27]`

- Kafka trusts the **OS page cache** to buffer log files
- Write hits **RAM (page cache)** first; disk flush is **asynchronous** → no blocking wait for every durable flush in the simplistic teaching model
- Writes are **sequential** (append-only): no mid-file insert, no in-place update, only “next offset at the end”
- Sequential append is the **best case** for disks

```text
Leader "write"
    → RAM / OS Page Cache
    → async flush to Disk
```

#### Read path: zero-copy (`sendfile`) `[26:27]` · `[26:58]` · `[27:29]` · `[28:00]`

Naive path:

```text
Disk → OS Page Cache → User space (JVM) → Network
```

Kafka optimized path:

```text
Disk → OS Page Cache → Network
```

Uses **`sendfile()`** (or equivalent): data is **not** copied into the Kafka JVM / user space for the hot path.

Advantages:

- Less data-copy time and memory
- Fewer CPU cycles
- Higher throughput

Timestamp: [[24:23](https://www.youtube.com/watch?v=5phy_mbrOBw&t=1463s)] · [[24:53](https://www.youtube.com/watch?v=5phy_mbrOBw&t=1493s)] · [[25:27](https://www.youtube.com/watch?v=5phy_mbrOBw&t=1527s)] · [[26:27](https://www.youtube.com/watch?v=5phy_mbrOBw&t=1587s)] · [[27:29](https://www.youtube.com/watch?v=5phy_mbrOBw&t=1649s)] · [[28:00](https://www.youtube.com/watch?v=5phy_mbrOBw&t=1680s)]

---

### Close `[28:00]` · `[28:30]`

Part 5 will cover **failure / edge-case** interview scenarios. He encourages pausing and replaying the produce/consume diagrams until the picture sticks.

Timestamp: [[28:00](https://www.youtube.com/watch?v=5phy_mbrOBw&t=1680s)] · [[28:30](https://www.youtube.com/watch?v=5phy_mbrOBw&t=1710s)]

---

### Interview questions / gotchas he highlights
- Produce path: metadata → hash partition → **leader only** → append → ISR wait if `acks=all`
- Group Coordinator = broker that leads this group’s `__consumer_offsets` partition
- Group membership / offsets ≠ controller cluster metadata
- Consumer is **pull-based**
- `delete` retention is **segment**-scoped (time and/or size)
- `compact` keeps latest per **key**; async; not instant
- Speed: page cache + sequential append; zero-copy `sendfile` on reads

---

### Quick revision
- Producer caches leader map; writes only to partition leader
- `acks=all` → wait for current ISR replicas
- `hash(groupId)%50` → offsets partition → Group Coordinator broker
- Join/assign/commit go to coordinator; fetch data from **data** partition leader
- Process batch then manual commit; loop with poll
- Kafka does not push to consumers
- `cleanup.policy=delete|compact` (async, segment-level)
- Compaction needs keys; retains latest value per key
- Writes: page cache + append-only sequential I/O
- Reads: zero-copy path Disk→PageCache→Network via `sendfile()`
- Next: failure scenarios (Part 5)



---

<a id="lec-06"></a>

## 06. Kafka Architecture - Part5 | Event Driven Architecture


[↑ Index](#index) · [Parts](#parts)


> **Video:** [Kafka Architecture - Part5 | Event Driven Architecture](https://www.youtube.com/watch?v=OaBkjyqS7jU)

### What this lecture covers
- Last architecture video: **edge cases / failure scenarios** as interview Q&A
- Active **controller** failure → Raft election among standbys
- **Leader** partition/replica failure → controller elects new leader from **ISR**
- **Follower** failure → remove from ISR; catch up and rejoin later
- “What if the **topic** fails?” → topics don’t fail (logical); **partitions** do
- **Consumer** crash before commit → at-least-once duplicates
- Consumer **heartbeat / `max.poll.interval.ms`** timeout → rebalance, rejected commit, wasted work
- Mitigations for slow processing
- Whole **broker** failure → leader elections + ISR shrinks for follower roles
- Bridge to implementation: architecture makes APIs / logs / segments make sense

---

### Framing `[0:00]`

If Parts 1–4 clicked, these scenarios should feel like applying the same building blocks — classic interviewer favorites.

He often says: **pause and think** before he walks the answer.

Timestamp: [[0:00](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=0s)]

---

### 1. What happens when the active controller fails? `[0:00]` · `[0:32]`

**Initial state:**

| Controller | Role |
|---|---|
| Controller1 | Active (leader) |
| Controller2 | Standby (follower) |
| Controller3 | Standby (follower) |

Active controller had been sending **heartbeats** (with Raft/commit info) to standbys.

**Failure:**

1. Controller1 crashes
2. Controller2 & 3 notice **no heartbeat**
3. **Election** starts (Raft)
4. Controller2 requests votes; Controller3 votes for Controller2
5. Controller2 wins with **2/3 majority** (Controller1 is down)
6. Controller2 becomes new **active**; Controller3 remains standby

**Impact:** new active controller elected; **cluster continues**. Control plane recovers via quorum — this is why multiple controllers + KRaft exist.

```text
C1 (Active) ✕
C2 ──election──► Active
C3 remains Standby
```

Timestamp: [[0:00](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=0s)] · [[0:32](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=32s)] · [[1:04](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=64s)] · [[1:35](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=95s)]

---

### 2. What happens when a partition **leader** fails? `[1:35]` · `[2:05]` · `[2:35]`

**Setup:** Partition 0, **RF=3**

| Role | Broker |
|---|---|
| Leader | Broker1 |
| Follower | Broker2 |
| Follower | Broker3 |

ISR initially `{B1, B2, B3}`.

**Steps:**

1. Broker1 (leader) crashes
2. **Controller** detects failure — no broker heartbeat from B1
3. Controller triggers **leader election** among remaining **ISR** candidates (B2, B3)
4. New leader chosen (example: **Broker2**) once quorum/agreement path completes
5. Controller updates metadata: Leader B1→B2; ISR → `{B2, B3}`
6. Metadata published to all brokers
7. Producers/consumers refresh metadata and **reconnect to Broker2** for P0

**Impact:**

- **No data loss** for committed data (new leader was in ISR → had committed records)
- **Automatic** recovery

```mermaid
flowchart TB
  B1[Broker1 Leader] -->|crashes| X[Down]
  Ctrl[Controller] -->|elect from ISR| B2[Broker2 New Leader]
  B2 --- B3[Broker3 Follower]
  Clients[Producers / Consumers] -->|metadata refresh| B2
```

Timestamp: [[1:35](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=95s)] · [[2:05](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=125s)] · [[2:35](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=155s)] · [[3:08](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=188s)] · [[3:38](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=218s)] · [[4:08](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=248s)] · [[4:41](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=281s)]

---

### 3. What happens when a **follower** fails? `[4:41]` · `[5:11]`

Same RF=3 setup; leader healthy.

**Steps:**

1. Broker3 (follower) crashes
2. **Leader (Broker1)** notices: no timely **fetch** calls from B3 (followers pull to stay in sync)
3. Leader removes B3 from ISR and notifies **controller**
4. Controller updates cluster metadata: `ISR {B1,B2,B3} → {B1,B2}`
5. System continues: producers still write (`acks=all` now waits for **2** ISR members); consumers still read; **no downtime**
6. When B3 recovers, it **catches up** via fetches
7. Once caught up, B3 rejoins ISR: `{B1,B2} → {B1,B2,B3}`; controller metadata updated again

**Impact:** no data loss; no downtime (assuming remaining ISR still satisfies `min.insync.replicas` for your produce policy).

> Note: If ISR shrinks below `min.insync.replicas` while producers use `acks=all`, durable writes can fail even though the leader is up — tie this to Part 3.

Timestamp: [[4:41](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=281s)] · [[5:11](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=311s)] · [[5:44](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=344s)] · [[6:15](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=375s)] · [[6:45](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=405s)] · [[7:16](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=436s)]

---

### 4. What happens when a **topic** fails? `[7:16]` · `[7:48]`

Interview trap.

**His answer:** a topic **never fails** — it is only a **logical category / folder**. What fails are **partitions** (leader/follower replicas), covered above.

Timestamp: [[7:16](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=436s)] · [[7:48](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=468s)]

---

### 5. What happens when a **consumer** fails?

#### Scenario A: Crash before committing offset `[7:48]` · `[8:18]` · `[8:48]`

Manual batch commit context:

| Step | Event |
|---|---|
| 1 | Poll offsets 100–199 |
| 2 | Process 100–150 |
| 3 | **Crash** before commit |
| 4 | Restart |
| 5–6 | Ask **Group Coordinator**: last committed? → **99** |
| 7 | Reprocess 100–150 → **duplicates** |

**Result:** **at-least-once** delivery (duplicates possible). Same lesson as Part 2 manual commit.

“Ask Kafka” in consumer terms = ask the **group coordinator** broker for that `group.id`.

Timestamp: [[7:48](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=468s)] · [[8:18](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=498s)] · [[8:48](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=528s)]

#### Scenario B: Heartbeat / max poll interval timeout `[8:48]` · `[9:18]` · `[9:49]`

Consumer may not be “dead” in the process sense — it can be **alive but stuck processing** too long.

Timeline he walks:

1. Consumer polls a batch
2. Processing takes **6 minutes**
3. `max.poll.interval.ms` = **5 minutes** exceeded
4. Group coordinator treats consumer as **DEAD** (no timely poll/heartbeat activity from the member’s perspective)
5. **Rebalance** triggered
6. Partitions reassigned to other members
7. Original consumer eventually finishes processing
8. Tries to **commit**
9. Coordinator **rejects** commit — member no longer in the group

**Result:** **wasted processing**; another consumer will redo from last committed offset.

#### Group coordinator reminder `[10:20]` · `[10:51]` · `[11:22]`

For group `notification`, `hash(groupId) % 50` always maps to the same `__consumer_offsets` partition; that partition’s **leader broker** is the group coordinator. Membership heartbeats and commits for that group go there.

Concrete picture:

- C1 owned `order-events` P0; silent too long
- Coordinator assumes C1 dead; gives P0 to C3
- C1’s late commit for P0 is rejected
- C3 reads last committed offset and starts (possibly redoing work C1 already did in memory)

Timestamp: [[8:48](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=528s)] · [[9:18](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=558s)] · [[9:49](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=589s)] · [[10:20](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=620s)] · [[11:52](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=712s)] · [[12:22](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=742s)] · [[12:54](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=774s)]

#### Solutions he lists `[12:54]` (slide / end of scenario)

1. Increase **`max.poll.interval.ms`**
2. Reduce **`max.poll.records`** (smaller batches → finish sooner)
3. **Optimize** processing (faster business logic)
4. Use a **separate thread pool** for processing (decouple poll loop from slow work — carefully, with correct commit semantics)

> Note: He loosely says “heartbeat” for the poll-interval case. In modern clients:
> - **`session.timeout.ms` / `heartbeat.interval.ms`** — liveness heartbeats to the coordinator
> - **`max.poll.interval.ms`** — max time between `poll()` calls
> Long processing without calling `poll()` trips **`max.poll.interval.ms`** and causes rebalance even if heartbeats were OK in older/newer client variants. Treat his story as: **coordinator kicks slow members → rebalance → commit rejected**.

Timestamp: [[12:54](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=774s)] · [[13:27](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=807s)]

---

### 6. What happens when a **broker** fails? `[13:27]` · `[13:59]`

**Setup example:** 3 brokers; topic `order-events` with **6 partitions**, **RF=3**.

**Steps:**

1. Broker1 crashes
2. **Controller** detects missing heartbeats
3. For every partition where B1 was **leader**: elect new leader from **ISR**; update metadata
4. For every partition where B1 was **follower**: remove B1 from that partition’s **ISR**; continue with remaining replicas
5. Clients get metadata updates; reconnect to new leaders
6. System continues normally

**Impact:** no data loss (for data that was in ISR / committed under your ack policy); **automatic** recovery.

This is the “union” of leader-fail and follower-fail cases applied to **all** partitions hosted on that broker.

Timestamp: [[13:27](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=807s)] · [[13:59](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=839s)] · [[14:30](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=870s)] · [[15:02](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=902s)] · [[15:32](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=932s)]

---

### Architecture series wrap-up `[15:32]` · `[16:02]`

Failure scenarios mostly **reuse** earlier subtopics (controller, ISR, coordinator, offsets) — compiled here for interviews.

**Next in the playlist:** implement / use Kafka (cluster setup, producers, consumers). With architecture internalized, configs, logs, segments, and indexes become “connecting the dots” instead of magic.

Timestamp: [[15:32](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=932s)] · [[16:02](https://www.youtube.com/watch?v=OaBkjyqS7jU&t=962s)]

---

### Failure matrix (quick map)

| Failure | Who detects | What happens | Client impact |
|---|---|---|---|
| Active controller down | Standbys (no heartbeat) | Raft elect new active | Brief control-plane blip; cluster continues |
| Partition leader down | Controller (broker heartbeat) | New leader from ISR; metadata update | Clients refresh → new leader |
| Follower down | Leader (no fetch) | Drop from ISR; later rejoin | Usually transparent if `min.insync` still met |
| Topic “down” | — | N/A — topic is logical | Ask about **partitions** instead |
| Consumer crash pre-commit | — | Restart from last commit | Duplicates (at-least-once) |
| Slow consumer / poll timeout | Group coordinator | Rebalance; commit rejected | Wasted work; another member redoes |
| Whole broker down | Controller | Leader elections + ISR shrinks | Metadata refresh; continue |

---

### Interview questions / gotchas he highlights
- Controller failure ≠ cluster death if KRaft quorum elects a new active
- New partition leaders come from **ISR** → committed data preserved
- Follower death is ISR maintenance, often zero downtime
- “Topic failed” is a bad question — partitions/replicas fail
- Crash before commit ⇒ duplicates; auto-commit path (Part 2) ⇒ possible loss
- Slow processing can look like death to the coordinator → rebalance hell
- Broker death = many partition-level leader/follower failures at once

---

### Quick revision
- Active controller dies → standbys Raft-elect a new active (majority)
- Leader dies → controller elects ISR member; clients metadata-refresh
- Follower dies → leader drops it from ISR; rejoin after catch-up
- Topics don’t fail; partitions/replicas do
- Consumer crash before commit → reprocess → at-least-once duplicates
- Exceed `max.poll.interval.ms` → kicked from group → commit rejected
- Mitigate: larger poll interval, smaller batches, faster code, careful async processing
- Broker crash: new leaders where needed + ISR updates everywhere it was a replica
- Architecture series complete → move to cluster setup / producer-consumer implementation



<a id="part-b"></a>

# Part B — Cluster Setup & Producer

[↑ Index](#index) · [Parts](#parts)

---

<a id="lec-07"></a>

## 07. Kafka Cluster Setup | 2 Broker and 2 Controller with KRaft Setup


[↑ Index](#index) · [Parts](#parts)


> **Video:** [Kafka Cluster Setup | 2 Broker and 2 Controller with KRaft Setup](https://www.youtube.com/watch?v=IUWvzjvqkXw)

### What this lecture covers
- Hands-on **KRaft** cluster: **2 dedicated controllers** + **2 dedicated brokers** (no combined roles)
- Download Kafka binary, walk `bin/` / `config/` / `libs/` / `logs/`
- Write `controller1/2.properties` and `broker1/2.properties` (listeners, quorum voters, advertised listeners, retention)
- Format storage with one shared **cluster ID**, start controllers then brokers
- Verify quorum status; create topic via CLI; console producer/consumer smoke test
- Why architecture lectures are a prerequisite before this lab

---

### Agenda and prerequisite `[0:00]`

Goal today: stand up a real local Kafka cluster matching the architecture diagrams — **two brokers**, **two controllers**, then create a topic with partitions and smoke-test produce/consume via scripts (not Spring apps yet).

Strong advice: watch the **Kafka Architecture** parts first; this video assumes those terms (leader/follower controller, ISR, advertised listeners, metadata flow).

Timestamp: [[0:00](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=0s)] · [[0:33](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=33s)]

---

### Step 1 — Download latest Kafka binary `[0:33]`

Two options:
| Approach | When |
|---|---|
| **Kafka Docker image** | Fine once you know the pieces; he has not covered Docker yet |
| **Official binary `.tgz`** | Preferred first — you see folders, configs, scripts clearly |

He downloads **Kafka 4.2.0** (`kafka_2.13-4.2.0.tgz` — Scala 2.13 build) from the Apache Downloads page (slide notes: released ~17 Feb 2026).

After extract you get the usual tree: `bin/`, `config/`, `libs/`, `logs/`, etc.

> Note: Exact “latest” version changes over time; use whatever current Apache Kafka release you prefer. Process (KRaft format + `kafka-server-start.sh`) is the same.

Timestamp: [[0:33](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=33s)] · [[1:04](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=64s)] · [[1:35](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=95s)]

---

### Step 2 — Understand each sub-folder `[2:06]`

#### `bin/` — CLI wrappers `[2:06]`

Executable shell scripts that wrap Kafka’s Java APIs so you can manage Kafka from the CLI without a Spring Boot app:

- Start controller / broker (`kafka-server-start.sh`)
- Create / delete / describe topics (`kafka-topics.sh`)
- Console produce / consume
- Storage format / random UUID (`kafka-storage.sh`)
- Metadata quorum status (`kafka-metadata-quorum.sh`)
- etc.

Timestamp: [[2:06](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=126s)] · [[2:36](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=156s)] · [[3:06](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=186s)]

#### `config/` — templates for nodes `[3:37]`

Default property templates (treat as **examples**, always write your own for a real cluster):

| File | Role |
|---|---|
| `broker.properties` | Broker-only template |
| `controller.properties` | Controller-only template |
| `server.properties` | Combined **broker + controller** on one process |
| `consumer.properties` / producer-related samples | Client-side samples |

This folder is where **your** `controller1.properties`, `broker1.properties`, etc. will live.

Timestamp: [[3:37](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=217s)] · [[4:08](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=248s)] · [[4:38](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=278s)]

#### Other folders `[4:38]`

| Folder | Purpose |
|---|---|
| `libs/` | Kafka JARs + dependencies; `bin/` scripts use these |
| `logs/` | Runtime application logs (INFO / WARN / ERROR) when servers run |

Important pair for the lab: **`bin/`** + **`config/`**.

Timestamp: [[4:38](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=278s)] · [[5:08](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=308s)]

---

### Topology we are building `[5:08]`

Production-style **dedicated roles** (not combined broker+controller on one node):

```mermaid
flowchart TB
  subgraph controllers [Controllers]
    C1[Controller1 node.id=1 :9093]
    C2[Controller2 node.id=2 :9193]
  end
  subgraph brokers [Brokers]
    B1[Broker1 node.id=3 :9092]
    B2[Broker2 node.id=4 :9192]
  end
  C1 <-->|quorum / metadata| C2
  B1 --> C1
  B1 --> C2
  B2 --> C1
  B2 --> C2
  Prod[Producer / Consumer / CLI] --> B1
  Prod --> B2
```

| Node | `node.id` | Role | Client / controller port (his lab) |
|---|---|---|---|
| Controller 1 | 1 | controller | `CONTROLLER://:9093` |
| Controller 2 | 2 | controller | `CONTROLLER://:9193` |
| Broker 1 | 3 | broker | `BROKER://:9092` |
| Broker 2 | 4 | broker | `BROKER://:9192` |

Configs go under the Kafka install’s **`config/`** directory.

Timestamp: [[5:08](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=308s)] · [[5:38](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=338s)]

---

### Step 3 — Controller configuration `[5:38]`

#### `controller1.properties` (essence) `[6:08]`

```properties
process.roles=controller
node.id=1
listeners=CONTROLLER://:9093
controller.listener.names=CONTROLLER
controller.quorum.voters=1@localhost:9093,2@localhost:9193
listener.security.protocol.map=CONTROLLER:PLAINTEXT
log.dirs=/tmp/controller1-logs
num.partitions=3
default.replication.factor=2
```

`controller2.properties`: same pattern with `node.id=2`, `listeners=CONTROLLER://:9193`, `log.dirs=/tmp/controller2-logs`, **same** `controller.quorum.voters` and **same** listener logical name `CONTROLLER`.

Timestamp: [[6:08](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=368s)] · [[6:39](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=399s)]

#### `process.roles` `[6:39]`

| Value | Meaning |
|---|---|
| `controller` | Controller tasks only |
| `broker` | Broker tasks only |
| `broker,controller` | Combined (dev single-node style) |

Lab uses **dedicated** controllers → `process.roles=controller`.

Timestamp: [[6:39](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=399s)]

#### `node.id` `[6:39]`

Unique integer **per node in the whole cluster** (controllers and brokers share one ID space). Controllers get 1 and 2; brokers later get 3 and 4.

Timestamp: [[6:39](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=399s)] · [[7:10](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=430s)]

#### `listeners` — open sockets with logical names `[7:10]`

Internally like opening a `ServerSocket` on a port and waiting for TCP connections.

Format: `LOGICAL_NAME://host:port`

- Omit host → listen on **all** interfaces (`CONTROLLER://:9093`)
- Pin an IP: `CONTROLLER://192.168.1.10:9093`
- Multiple listeners on one process: `CONTROLLER://:9093,BROKER://:9092`

The **logical name** (`CONTROLLER`, `BROKER`, …) matters — other configs refer to it by name.

Timestamp: [[7:10](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=430s)] · [[7:40](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=460s)] · [[8:11](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=491s)] · [[8:41](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=521s)]

#### `controller.listener.names` `[8:41]`

Among all listeners on this node, which name(s) are used for **controller ↔ controller** (quorum / metadata) traffic.

Example: if you also had `INTERNAL` and `EXTERNAL` listeners, you still declare `controller.listener.names=CONTROLLER` so peer controllers use the CONTROLLER socket.

Timestamp: [[8:41](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=521s)] · [[9:12](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=552s)] · [[9:43](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=583s)]

#### `controller.quorum.voters` `[9:43]`

Static list of controller voters (from architecture: each controller keeps a fixed list of controllers):

```
controller.quorum.voters=1@localhost:9093,2@localhost:9193
```

Form: `nodeId@host:port` for each voter. **Both** controllers list the same set.

> Note: Production KRaft quorums are usually **odd** (3 or 5) for majority. A 2-voter lab works for learning but is fragile for HA (lose one → lose majority).

Timestamp: [[9:43](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=583s)] · [[10:13](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=613s)] · [[10:44](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=644s)]

#### `listener.security.protocol.map` `[10:44]`

Maps listener name → security protocol:

| Protocol | Use |
|---|---|
| `PLAINTEXT` | No encryption / auth — local / lab |
| `SSL` | TLS — production |

Example: `CONTROLLER:PLAINTEXT`. With multiple listeners: comma-separated (`CONTROLLER:PLAINTEXT,BROKER:SSL`). Peer controllers must agree on protocol for the shared listener name.

Timestamp: [[10:44](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=644s)] · [[11:16](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=676s)] · [[11:49](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=709s)] · [[12:20](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=740s)]

#### `log.dirs`, `num.partitions`, `default.replication.factor` `[12:20]`

| Property | Meaning |
|---|---|
| `log.dirs` | Where **this node** persists its data (controllers: metadata / quorum state; brokers: topic logs) |
| `num.partitions` | Default partition count if create-topic omits partitions |
| `default.replication.factor` | Default RF if create-topic omits RF |

Controller decides leaders / replicas when topics are created; if you omit partition/RF on create, the **active** controller’s defaults apply. Defaults on controller1 vs controller2 can differ — whoever is active wins for that create.

Clarification he makes: **`offsets.topic.replication.factor` belongs on brokers**, not controllers — `__consumer_offsets` is broker-side consumer offset storage (architecture reminder).

Timestamp: [[12:20](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=740s)] · [[12:50](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=770s)] · [[13:20](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=800s)] · [[13:50](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=830s)] · [[14:23](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=863s)] · [[14:54](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=894s)] · [[15:25](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=925s)]

---

### Step 4 — Broker configuration `[15:25]`

#### `broker1.properties` (essence) `[15:57]`

```properties
process.roles=broker
node.id=3
controller.quorum.voters=1@localhost:9093,2@localhost:9193
listeners=BROKER://:9092
advertised.listeners=BROKER://localhost:9092
inter.broker.listener.name=BROKER
controller.listener.names=CONTROLLER
listener.security.protocol.map=CONTROLLER:PLAINTEXT,BROKER:PLAINTEXT
log.dirs=/tmp/broker1-logs
log.retention.hours=168
log.segment.bytes=1073741824
offsets.topic.replication.factor=2
```

`broker2.properties`: `node.id=4`, ports **9192**, `log.dirs=/tmp/broker2-logs`, same voters / listener names / retention / RF.

Timestamp: [[15:25](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=925s)] · [[15:57](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=957s)] · [[16:27](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=987s)]

#### Broker also lists `controller.quorum.voters` `[15:57]`

Brokers need the static controller list to find who to talk to for metadata (same list as controllers). Covered in architecture: brokers reach the active controller via this knowledge.

Timestamp: [[15:57](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=957s)] · [[16:27](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=987s)]

#### `listeners` vs `advertised.listeners` `[16:27]`

- **`listeners`**: sockets the broker **opens** locally (e.g. `BROKER://:9092`) — where Spring apps / console clients connect in this lab.
- **`advertised.listeners`**: address the broker **registers** with the controller into **cluster metadata** (e.g. `BROKER://localhost:9092`).

Flow he walks:

1. Producer asks any bootstrap broker for metadata for `topic-A` / partition 0
2. Broker may fetch from **active controller**
3. Metadata includes: which broker is **leader** for that TP, and the **advertised** host:port
4. Producer then talks **directly** to that leader

So advertised listeners are how clients learn “how to reach me.”

Timestamp: [[16:57](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1017s)] · [[17:29](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1049s)] · [[18:01](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1081s)] · [[18:32](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1112s)] · [[19:03](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1143s)]

#### `inter.broker.listener.name` `[19:03]`

Which listener followers use when **fetching from leaders** (inter-broker replication).

In the lab he opens **one** `BROKER` listener used for:
- Clients (producer / consumer)
- Inter-broker fetch

You *can* split: e.g. `EXTERNAL` for clients + `INTERNAL` for broker-broker, then set `inter.broker.listener.name=INTERNAL`.

Timestamp: [[19:03](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1143s)] · [[19:34](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1174s)] · [[20:05](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1205s)] · [[20:36](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1236s)] · [[21:09](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1269s)]

#### Why all controllers share the same listener **name** `[21:09]`

Brokers set `controller.listener.names=CONTROLLER`. Cluster metadata for a controller may list **many** endpoints (`CONTROLLER`, `INTERNAL`, …). Broker looks up **active controller id**, then picks the endpoint whose **name** matches `controller.listener.names`.

If controller1 used name `C1` and controller2 used `C2`, the broker could not pick one shared name for “whichever controller is active.” So keep the controller listener name **identical** across controllers (value can be anything — `CONTROLLER`, `C`, … — just consistent).

Security map must cover both: broker talks to controllers **and** other brokers → e.g. `CONTROLLER:PLAINTEXT,BROKER:PLAINTEXT`.

Timestamp: [[21:09](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1269s)] · [[21:43](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1303s)] · [[22:13](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1333s)] · [[22:44](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1364s)] · [[23:14](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1394s)] · [[23:44](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1424s)] · [[24:16](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1456s)]

#### Retention, segments, `__consumer_offsets` RF `[24:16]`

| Property | Lab value | Meaning |
|---|---|---|
| `log.retention.hours` | `168` (7 days) | Segment eligible for delete when oldest event age exceeds retention; **whole segment** deleted, not single records |
| `log.segment.bytes` | `1073741824` (1 GiB) | Max size of one segment file |
| `offsets.topic.replication.factor` | `2` | RF for internal `__consumer_offsets` (default partition count for that topic is large — he recalls ~50; RF is what you set here) |

Timestamp: [[24:16](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1456s)] · [[24:47](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1487s)] · [[25:18](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1518s)] · [[25:49](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1549s)]

---

### Step 5 — One cluster ID for all four nodes `[25:49]`

Configs alone do not join nodes; you **format** each `log.dirs` with the **same cluster id**.

Generate UUID:

```bash
bin/kafka-storage.sh random-uuid
# e.g. zJVVVZAkS9aIBfjY0BlYJA
```

Format each node (example id):

```bash
bin/kafka-storage.sh format -t zJVVVZAkS9aIBfjY0BlYJA -c config/controller1.properties
bin/kafka-storage.sh format -t zJVVVZAkS9aIBfjY0BlYJA -c config/controller2.properties
bin/kafka-storage.sh format -t zJVVVZAkS9aIBfjY0BlYJA -c config/broker1.properties
bin/kafka-storage.sh format -t zJVVVZAkS9aIBfjY0BlYJA -c config/broker2.properties
```

This writes `meta.properties` under each `log.dirs` with `cluster.id`, `node.id`, `directory.id`, `version`.

Demo hygiene: if restarting from scratch, stop servers and `rm -rf` the four `/tmp/*-logs` dirs so old metadata does not conflict.

Timestamp: [[25:49](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1549s)] · [[26:21](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1581s)] · [[26:52](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1612s)] · [[27:23](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1643s)] · [[27:54](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1674s)] · [[28:24](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1704s)] · [[28:54](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1734s)] · [[29:32](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1772s)] · [[30:02](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1802s)] · [[30:32](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1832s)] · [[31:04](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1864s)]

---

### Step 6 — Start servers (order matters) `[31:04]`

**Controllers first, then brokers** — brokers load cluster metadata from controllers on startup.

```bash
bin/kafka-server-start.sh config/controller1.properties
bin/kafka-server-start.sh config/controller2.properties
bin/kafka-server-start.sh config/broker1.properties
bin/kafka-server-start.sh config/broker2.properties
```

After controllers are up, inspect quorum state under a controller’s `log.dirs` (e.g. quorum state file) — with multiple controllers, one is **leader**, others **followers**. He shows leader id = 1 in the demo.

Check cluster / quorum status:

```bash
bin/kafka-metadata-quorum.sh --bootstrap-controller localhost:9093 describe --status
```

Expect: controller voters (ids 1, 2), observers/brokers (ids 3, 4), shared cluster id. (Exact CLI flags evolve slightly by version; look up current `kafka-metadata-quorum.sh` help — the idea is “describe quorum.”)

Reminder from architecture: clients/CLIs typically bootstrap via **brokers**, not by inventing a private controller protocol for normal produce/consume. Admin paths in KRaft may use `--bootstrap-controller` for quorum tooling.

Timestamp: [[31:04](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1864s)] · [[31:36](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1896s)] · [[32:06](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1926s)] · [[32:37](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1957s)] · [[33:08](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=1988s)] · [[33:38](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=2018s)] · [[34:11](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=2051s)] · [[34:41](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=2081s)] · [[35:15](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=2115s)] · [[35:47](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=2147s)]

---

### Step 7 — Create and describe a topic `[36:18]`

No Spring producer/consumer today — use scripts.

Create (omit partitions/RF → active controller defaults: 3 partitions, RF 2):

```bash
bin/kafka-topics.sh --bootstrap-server localhost:9092 \
  --create --topic order-events-topic
```

`--bootstrap-server` must hit a **broker**; that broker forwards create to the **active controller**.

Describe:

```bash
bin/kafka-topics.sh --bootstrap-server localhost:9092 \
  --describe --topic order-events-topic
```

Expect three partitions, RF 2, leaders spread across brokers 3 and 4, ISR listed per partition.

Timestamp: [[36:18](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=2178s)] · [[36:48](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=2208s)] · [[37:19](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=2239s)] · [[37:52](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=2272s)] · [[38:22](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=2302s)]

---

### Steps 8–9 — Console producer and consumer `[38:22]`

```bash
bin/kafka-console-producer.sh --bootstrap-server localhost:9092 \
  --topic order-events-topic

bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 \
  --topic order-events-topic --from-beginning
```

Producer bootstraps any broker, fetches metadata, publishes to the correct **partition leader**. Without a key, sticky/round-robin partitioner logic from later lectures applies — here he just types messages (“hello…”) and confirms the consumer reads them.

Agenda check: **cluster up** is today’s win; Spring producer/consumer apps come next and will attach to this same cluster.

Timestamp: [[38:22](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=2302s)] · [[38:55](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=2335s)] · [[39:26](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=2366s)] · [[39:56](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=2396s)] · [[40:27](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=2427s)] · [[40:58](https://www.youtube.com/watch?v=IUWvzjvqkXw&t=2458s)]

---

### Interview questions / gotchas he highlights
- Why **dedicated** controller vs `broker,controller` combined nodes in production-style labs?
- What is the difference between **`listeners`** and **`advertised.listeners`**?
- Why must **`controller.listener.names`** match across all controllers?
- Why format every node with the **same** `cluster.id` before start?
- Why start **controllers before brokers**?
- Why does topic create use `--bootstrap-server` (broker) instead of talking to the controller directly?
- Where do default **partitions / RF** come from if omitted on create?
- Why is **`offsets.topic.replication.factor`** a broker setting, not a controller setting?
- Retention deletes **segments**, not individual events one-by-one

---

### Quick revision
- Lab topology: KRaft, 2 controllers (`node.id` 1–2) + 2 brokers (`node.id` 3–4), PLAINTEXT local
- `bin/` = CLI wrappers; put custom `*.properties` under `config/`
- Controllers: `process.roles=controller`, shared `controller.quorum.voters`, shared CONTROLLER listener name
- Brokers: `advertised.listeners` written into metadata; clients reach partition leaders via that address
- `inter.broker.listener.name` selects the socket for follower → leader fetch
- One `kafka-storage.sh random-uuid` + `format -t …` per node → `meta.properties`
- Start controllers → brokers → verify quorum → `kafka-topics.sh` → console produce/consume
- Omitting partitions/RF on create uses **active controller** defaults (`num.partitions`, `default.replication.factor`)
- Next videos: Spring Kafka producer internals + setup against this cluster



---

<a id="lec-08"></a>

## 08. How Kafka Producer Works Internally | Complete Architecture Explained


[↑ Index](#index) · [Parts](#parts)


> **Video:** [How Kafka Producer Works Internally | Complete Architecture Explained](https://www.youtube.com/watch?v=eR_BYV-8WOQ)

### What this lecture covers
- Why `KafkaTemplate.send(...)` looks like “one line” but hides a deep pipeline
- Producer stages before any network I/O: **Serializer → Partitioner → Record Accumulator → Compression → Sender thread**
- Built-in vs custom serializers; key + value both serialized
- Partition choice: explicit partition, key hash, no-key **round-robin (pre-2.4)** vs **sticky (2.4+)**
- Batching (`batch.size`, `linger.ms`); why sticky partitioning fills batches better
- Sender thread: group ready batches by **leader broker**, one ProduceRequest per connection burst
- `max.in.flight.requests.per.connection` + retries → **reordering risk**; teaser for idempotency
- Setup code deferred to lecture 09

---

### Context — “one line” is not the whole story `[0:00]`

Cluster is already up (lecture 07). Publishing with Spring Kafka looks trivial:

```java
@Autowired KafkaTemplate<String, Order> kafkaTemplate;

kafkaTemplate.send("order-events", key, order);
```

Minimum config often cited: **`spring.kafka.bootstrap-servers`**. Everything else has defaults. He refuses to stop at that surface — this lecture is **what happens inside `send()`**.

Timestamp: [[0:00](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=0s)] · [[0:30](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=30s)] · [[1:02](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=62s)] · [[1:32](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=92s)]

---

### Producer does not hit the broker immediately `[1:32]`

When you send a message, it **does not** go straight to a broker. It passes **multiple internal stages inside the producer client** before any network call.

Cluster reminder (from slides): brokers hold partition leaders/followers; active controller + standby; producer/consumer talk to brokers.

```mermaid
flowchart LR
  App[Application thread<br/>KafkaTemplate.send] --> S[Serializer]
  S --> P[Partitioner]
  P --> RA[Record Accumulator<br/>batches per TP]
  RA --> C[Compression]
  C --> ST[Sender thread]
  ST -->|ProduceRequest| B[Broker leaders]
```

Timestamp: [[1:32](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=92s)] · [[2:02](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=122s)] · [[2:33](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=153s)]

---

### Stage 1 — Serializer `[2:33]`

Kafka stores **bytes**. Your app usually has Java objects (String, Integer, POJO, JSON-shaped types). The producer must **serialize key and value** (both end up in the log).

If serialization fails → message **does not** advance to the next stage.

Every serializer implements:

```java
public interface Serializer<T> {
    byte[] serialize(String topic, T data);
}
```

#### Built-in serializers (table from slides)

| Serializer | Java type |
|---|---|
| `StringSerializer` | `String` |
| `IntegerSerializer` | `Integer` |
| `LongSerializer` | `Long` |
| `DoubleSerializer` | `Double` |
| `FloatSerializer` | `Float` |
| `ShortSerializer` | `Short` |
| `JsonSerializer` (Spring Kafka) | Any POJO → JSON bytes |
| Custom `Serializer<T>` | Full control |

#### When to write a custom serializer `[4:37]`
- Strip **sensitive fields** before leaving the process
- **Encrypt** before byte conversion
- Any non-standard wire format

Config wiring is shown in lecture 09; here the point is **why** the stage exists. You can also breakpoint `KafkaProducer.doSend` and watch serialize → partition → accumulator.

Timestamp: [[2:33](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=153s)] · [[3:04](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=184s)] · [[3:35](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=215s)] · [[4:06](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=246s)] · [[4:37](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=277s)] · [[5:08](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=308s)]

---

### Stage 2 — Partitioner `[5:08]`

After key/value are bytes, the partitioner decides **which partition** of the topic gets the record.

API shape (conceptually): `partitioner.partition(topic, key, keyBytes, value, valueBytes, cluster)` → `int partition`.

Three cases via overloaded `send` / `ProducerRecord`:

#### Case 1 — Partition explicitly provided `[7:10]`

```java
kafkaTemplate.send(topic, partition, key, data);
// ProducerRecord<>(topic, partition, key, data)
```

Partitioner essentially **does nothing** — you already chose the partition.

Timestamp: [[5:08](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=308s)] · [[5:39](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=339s)] · [[6:10](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=370s)] · [[6:40](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=400s)] · [[7:10](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=430s)]

#### Case 2 — Key provided `[7:41]`

Same key → same partition (ordering / affinity for that key):

```text
partition = hash(keyBytes) % numberOfPartitions
```

```java
kafkaTemplate.send(topic, key, data);
```

Timestamp: [[7:41](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=461s)] · [[8:11](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=491s)]

#### Case 3 — No key `[8:11]`

```java
kafkaTemplate.send(topic, data); // no key, no explicit partition
```

| Kafka version | Strategy |
|---|---|
| **Pre 2.4** | Round-robin across partitions |
| **≥ 2.4** | **Sticky** partitioning |

He postpones the full sticky vs round-robin comparison until after the **Record Accumulator** stage — batching is the reason sticky exists.

Timestamp: [[8:11](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=491s)] · [[8:42](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=522s)] · [[9:13](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=553s)] · [[9:43](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=583s)]

---

### Stage 3 — Record Accumulator `[10:14]`

In-memory buffer inside the producer that:
1. Collects records **per topic-partition**
2. Groups them into **batches**
3. Enables high **throughput** (many records per network call)

Producer sends **batches**, not one network call per event.

Why per topic-partition? Different partitions of the same topic can live on **different brokers** (different leaders). Mixing TPs in one batch would break “send this batch to one leader.”

```text
order-events / P0  →  batch [E…]
order-events / P1  →  batch [E…]
order-events / P2  →  batch [E…]
```

Application thread: serialize → partition → **append into accumulator**, then typically returns a **Future** / `CompletableFuture` and is free.

Timestamp: [[10:14](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=614s)] · [[10:46](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=646s)] · [[11:17](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=677s)] · [[11:48](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=708s)] · [[12:19](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=739s)] · [[12:49](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=769s)] · [[13:19](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=799s)]

---

### Round-robin vs sticky (no key) — why batching matters `[13:19]`

Example: topic `order-events`, partitions `[P0, P1, P2]`, five records with **null key**: E1…E5.

#### Pre-2.4 round-robin `[14:21]`

Assignment: E1→P0, E2→P1, E3→P2, E4→P0, E5→P1.

Accumulator ends with **three small batches**:
- P0: E1, E4
- P1: E2, E5
- P2: E3

**Problem:** many tiny batches → **more network calls** even though batch capacity might be large (e.g. could hold 100 records but holds 1–2).

Timestamp: [[13:19](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=799s)] · [[13:50](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=830s)] · [[14:21](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=861s)] · [[14:53](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=893s)] · [[15:25](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=925s)]

#### ≥ 2.4 sticky partitioning `[15:55]`

1. First null-key record for a topic: partitioner **randomly picks** a partition (say P1) and **remembers** it (sticky map in memory).
2. Subsequent null-key records for that topic keep going to **the same partition** → one fat batch → fewer network calls.
3. When that batch is **full/closed** and accumulator opens a **new** batch for that TP, partitioner is notified and may **re-pick** a sticky partition (could be same or different).

So sticky is “stick until batch closes,” not forever forever — then re-randomize for the next open batch.

```mermaid
flowchart TD
  E1[E1 null key] --> Pick[Random pick P1 stick]
  E2[E2] --> Stick[Still P1]
  E3[E3] --> Stick
  E4[E4] --> Stick
  E5[E5] --> Stick
  Stick --> Batch[One batch order-events/P1]
  Batch -->|batch full| New[New batch opened]
  New --> Repick[Partitioner may re-pick sticky partition]
```

Timestamp: [[15:55](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=955s)] · [[16:27](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=987s)] · [[16:58](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=1018s)] · [[17:28](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=1048s)] · [[17:58](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=1078s)] · [[18:29](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=1109s)] · [[18:59](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=1139s)] · [[19:30](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=1170s)] · [[20:01](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=1201s)] · [[20:31](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=1231s)] · [[21:03](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=1263s)] · [[21:33](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=1293s)]

---

### Controlling batches — `batch.size` and `linger.ms` `[21:33]`

Two knobs (defaults exist if unset):

| Config | Default he cites | Role |
|---|---|---|
| `batch.size` | `16384` (16 KiB) | Max bytes **per partition batch**; when full → batch closed / ready |
| `linger.ms` | example `10` | Max time to wait for more records before closing a batch |

Example: event ≈ 1 KiB, `batch.size=16KiB` → ~16 messages capacity. If only 5 arrived and traffic is low, without linger the batch could wait forever; with `linger.ms=10`, after 10 ms it closes and becomes ready to send.

Trade-off intuition: larger linger / batch → better throughput, more latency; smaller → lower latency, more RPCs.

Timestamp: [[21:33](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=1293s)] · [[22:03](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=1323s)] · [[22:35](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=1355s)] · [[23:07](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=1387s)] · [[23:38](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=1418s)] · [[24:08](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=1448s)]

---

### Stage 4 — Compression `[24:08]`

Ready batches are **compressed** before send (codecs: gzip, snappy, lz4, zstd, or none).

Benefits he stresses:
1. **Less network** payload (e.g. 64 KiB → 18 KiB) → better throughput
2. Kafka **stores compressed batches** → less **disk**

He strongly prefers enabling compression over leaving uncompressed. Exact property wiring → lecture 09 (`compression.type`).

Compression sits with the accumulator / ready-batch path; sender then ships compressed batches.

Timestamp: [[24:08](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=1448s)] · [[24:38](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=1478s)] · [[25:09](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=1509s)] · [[25:40](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=1540s)] · [[26:10](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=1570s)] · [[26:41](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=1601s)] · [[27:11](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=1631s)]

---

### Stage 5 — Sender thread `[27:11]`

**Application thread never talks to brokers for the actual ProduceRequest.** After append to the accumulator, it returns a Future and can do other work.

#### Sender responsibilities `[29:15]`
1. Find **ready** batches in the Record Accumulator
2. Group batches by **partition leader broker**
3. Wrap multiple batches destined for the **same** broker into **one** ProduceRequest / network call
4. Send via `NetworkClient`
5. Process acks, handle **retries**, complete futures / callbacks

Example: Broker1 leads TopicA-P0 and TopicA-P2; Broker2 leads TopicA-P1. Ready batches for P0 and P2 → **one** call to Broker1; P1 → Broker2.

```mermaid
flowchart LR
  RA[Ready batches] --> G[Group by leader]
  G --> B1[Broker1: TP0 + TP2 batches]
  G --> B2[Broker2: TP1 batch]
```

Timestamp: [[27:11](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=1631s)] · [[27:42](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=1662s)] · [[28:14](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=1694s)] · [[28:44](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=1724s)] · [[29:15](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=1755s)] · [[29:46](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=1786s)] · [[30:16](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=1816s)] · [[30:48](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=1848s)] · [[31:18](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=1878s)] · [[31:49](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=1909s)] · [[32:20](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=1940s)] · [[32:50](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=1970s)] · [[33:20](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=2000s)]

#### Callbacks / `CompletableFuture` `[33:50]`

App gets a future (Spring: `CompletableFuture<SendResult<…>>`). On success/failure, sender completes it; you use `whenComplete` to log partition/offset or handle errors (Java futures material covered in his Java series).

Timestamp: [[33:50](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=2030s)] · [[34:21](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=2061s)] · [[34:52](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=2092s)]

#### Can you tune sender thread count? `[34:52]`

**No** — Kafka manages the sender internally. What you *can* tune: connections and in-flight behaviour.

Timestamp: [[34:52](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=2092s)] · [[35:22](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=2122s)]

---

### `max.in.flight.requests.per.connection` `[35:22]`

Sender opens **one TCP connection per broker** it talks to. While a ProduceRequest is outstanding (broker still processing / no ack yet), that request is **in flight**.

| Config | Default | Meaning |
|---|---|---|
| `max.in.flight.requests.per.connection` | **5** | Max unacked requests on **one** TCP connection before client blocks more sends on that connection |

With 3 brokers → up to **15** in-flight ProduceRequests cluster-wide (5 × 3). Each request may itself hold **multiple batches** and many events — hence high throughput.

Timestamp: [[35:22](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=2122s)] · [[35:53](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=2153s)] · [[36:24](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=2184s)] · [[36:56](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=2216s)] · [[37:26](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=2246s)] · [[37:58](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=2278s)] · [[38:29](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=2309s)] · [[38:59](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=2339s)] · [[39:30](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=2370s)] · [[40:01](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=2401s)] · [[40:31](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=2431s)] · [[41:03](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=2463s)]

---

### Interview hotspot — reordering when in-flight > 1 and retries > 0 `[41:03]`

Both knobs are desirable:
- In-flight > 1 → throughput
- Retries > 0 → survive transient errors (network blip, leader election, …)

But together they risk **message reordering** on a partition:

1. Request A and Request B both in flight
2. A fails transiently; B succeeds and is written
3. A retries and succeeds **after** B

Log order becomes B then A — not the intended A then B.

Setting `max.in.flight.requests.per.connection=1` fixes ordering but **hurts throughput**. Real fix he teases: **`enable.idempotence=true`** (dedicated lecture 10).

Setup of serializers, batching, compression, retries in Spring → **next video (09)**.

Timestamp: [[41:03](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=2463s)] · [[41:35](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=2495s)] · [[42:07](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=2527s)] · [[42:37](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=2557s)] · [[43:09](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=2589s)] · [[43:39](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=2619s)] · [[44:09](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=2649s)] · [[44:39](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=2679s)] · [[45:10](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=2710s)] · [[45:40](https://www.youtube.com/watch?v=eR_BYV-8WOQ&t=2740s)]

---

### Interview questions / gotchas he highlights
- Why doesn’t `send()` immediately talk to the broker?
- Why both **key and value** serializers?
- When does the partitioner **not** run meaningfully? (explicit partition)
- Why sticky partitioning after Kafka 2.4 for null keys?
- Difference between `batch.size` and `linger.ms`
- Why batches are per **topic-partition**, then re-grouped by **broker leader**?
- Application thread vs **sender** thread responsibilities
- Why you cannot configure “number of sender threads”
- What `max.in.flight.requests.per.connection` means for throughput
- Reordering scenario when in-flight > 1 **and** retries > 0 — and why idempotency is the intended fix

---

### Quick revision
- Pipeline: Serializer → Partitioner → Record Accumulator → Compression → Sender
- Kafka only understands bytes; failure in serialize stops the record
- Partition: explicit / `hash(key)%n` / sticky (no key, ≥2.4) vs old round-robin
- Accumulator batches per TP for throughput; sticky keeps one TP filling longer
- Close batch when size full **or** linger expires
- Compress ready batches (network + disk)
- Sender groups by leader broker; app only gets Future/callback
- One TCP connection per broker; default 5 in-flight requests each
- In-flight>1 + retries>0 ⇒ reorder risk → enable idempotence (lecture 10)
- Spring property wiring for all of this → lecture 09



---

<a id="lec-09"></a>

## 09. Kafka Producer Setup


[↑ Index](#index) · [Parts](#parts)


> **Video:** [Kafka Producer Setup](https://www.youtube.com/watch?v=yLMCnIpgllM)

### What this lecture covers
- Spring Boot producer from scratch: dependency, bootstrap servers, metadata refresh
- Declarative topic creation with `NewTopic` / `TopicBuilder` (defaults vs overrides)
- Use case 1: String key + JSON value, send **with key**, tune accumulator / compression / sender
- Use case 2: **custom serializer**, send **without key** (sticky partitioning)
- Multiple `KafkaTemplate` beans when serializers differ (`@Qualifier` + override props)
- Demo against the 2-broker / 2-controller cluster; cliffhanger → idempotency for reorder risk
- Aligns with demo code under `code/EventDrivenArchitecture/kafka-producer-service/`

---

### From internals to setup `[0:00]`

Lecture 08 explained the pipeline. Today: wire a real Spring Kafka producer. Recap: knowing the stages makes `application.properties` meaningful instead of cargo-cult.

Timestamp: [[0:00](https://www.youtube.com/watch?v=yLMCnIpgllM&t=0s)]

---

### Step 1 — Dependency `[0:00]`

```xml
<dependency>
  <groupId>org.springframework.kafka</groupId>
  <artifactId>spring-kafka</artifactId>
</dependency>
```

What this pulls:
| Layer | Examples |
|---|---|
| Spring wrapper | `KafkaTemplate` (send), `KafkaAdmin` / topic beans (manage topics) |
| Apache Kafka client | Real producer implementation underneath |

Developers mostly touch the Spring abstractions; they delegate to the client library.

Timestamp: [[0:00](https://www.youtube.com/watch?v=yLMCnIpgllM&t=0s)] · [[0:30](https://www.youtube.com/watch?v=yLMCnIpgllM&t=30s)] · [[1:03](https://www.youtube.com/watch?v=yLMCnIpgllM&t=63s)]

---

### Step 2 — Bootstrap brokers + metadata age `[1:34]`

Minimal mental model: `kafkaTemplate.send(topic, key, value)` + one required property — bootstrap servers.

```properties
server.port=8081
spring.application.name=kafka-producer-service
spring.kafka.bootstrap-servers=localhost:9092,localhost:9192
spring.kafka.producer.properties.metadata.max.age.ms=300000
```

List **both** brokers from cluster setup (9092 and 9192) so if one is down the client can still bootstrap.

#### Why “bootstrap”? `[2:04]`

At first start the producer does **not** know leaders for each topic-partition. It contacts **any** bootstrap broker and asks for **cluster metadata**. Broker may serve from cache or fetch from the **active controller**, then return metadata. Producer **caches** it; later produce calls go **directly** to partition leaders using advertised addresses — bootstrap is mainly the entry point (and for refresh / recovery).

#### Metadata refresh `[4:08]`

`metadata.max.age.ms` (default **5 minutes** / `300000`) — how often the producer re-fetches metadata. Also refreshes on certain connection failures to leaders. Writing the property explicitly is optional; he sets it for clarity.

Timestamp: [[1:34](https://www.youtube.com/watch?v=yLMCnIpgllM&t=94s)] · [[2:04](https://www.youtube.com/watch?v=yLMCnIpgllM&t=124s)] · [[2:34](https://www.youtube.com/watch?v=yLMCnIpgllM&t=154s)] · [[3:06](https://www.youtube.com/watch?v=yLMCnIpgllM&t=186s)] · [[3:36](https://www.youtube.com/watch?v=yLMCnIpgllM&t=216s)] · [[4:08](https://www.youtube.com/watch?v=yLMCnIpgllM&t=248s)] · [[4:39](https://www.youtube.com/watch?v=yLMCnIpgllM&t=279s)] · [[5:11](https://www.youtube.com/watch?v=yLMCnIpgllM&t=311s)]

---

### Step 3 — Topic creation via Spring `[5:11]`

Cluster lecture used `kafka-topics.sh`. Producer app can create topics at startup via a `@Bean` of type `NewTopic` (backed by `KafkaAdmin`).

Minimal:

```java
@Configuration
public class KafkaProducerConfig {

    @Bean
    public NewTopic orderEventsTopic() {
        return TopicBuilder.name("order-events").build();
    }
}
```

On startup: if topic missing → create request. If only name is set, defaults come from cluster configs:
- Partitions / RF → **controller** defaults (`num.partitions`, `default.replication.factor`)
- Retention, cleanup, segment size, etc. → **broker** defaults unless overridden

#### Override with `TopicBuilder` `[7:48]`

```java
@Bean
public NewTopic orderEventsTopic() {
    return TopicBuilder.name("order-events")
            .partitions(3)   // else controller default
            .replicas(2)     // else controller default
            .config(TopicConfig.RETENTION_MS_CONFIG, "604800000")      // 7d
            .config(TopicConfig.CLEANUP_POLICY_CONFIG, "delete")
            .config(TopicConfig.MIN_IN_SYNC_REPLICAS_CONFIG, "2")
            .config(TopicConfig.SEGMENT_BYTES_CONFIG, "1073741824")    // 1GiB
            .build();
}
```

| Config | If omitted |
|---|---|
| partitions / replicas | Controller properties |
| retention / cleanup / min ISR / segment bytes | Broker properties |

Demo in video: wipe `/tmp/*-logs`, re-format with new cluster id, start controllers then brokers, start Spring app with `.partitions(4).replicas(2)` → `describe` shows 4 partitions × RF 2.

> Note: demo repo’s `KafkaProducerConfig` currently uses 3 partitions; lecture demo used 4 — same pattern either way.

Timestamp: [[5:11](https://www.youtube.com/watch?v=yLMCnIpgllM&t=311s)] · [[5:42](https://www.youtube.com/watch?v=yLMCnIpgllM&t=342s)] · [[6:13](https://www.youtube.com/watch?v=yLMCnIpgllM&t=373s)] · [[6:45](https://www.youtube.com/watch?v=yLMCnIpgllM&t=405s)] · [[7:17](https://www.youtube.com/watch?v=yLMCnIpgllM&t=437s)] · [[7:48](https://www.youtube.com/watch?v=yLMCnIpgllM&t=468s)] · [[8:18](https://www.youtube.com/watch?v=yLMCnIpgllM&t=498s)] · [[8:50](https://www.youtube.com/watch?v=yLMCnIpgllM&t=530s)] · [[9:20](https://www.youtube.com/watch?v=yLMCnIpgllM&t=560s)] · [[9:50](https://www.youtube.com/watch?v=yLMCnIpgllM&t=590s)] · [[10:20](https://www.youtube.com/watch?v=yLMCnIpgllM&t=620s)] · [[10:51](https://www.youtube.com/watch?v=yLMCnIpgllM&t=651s)] · [[11:22](https://www.youtube.com/watch?v=yLMCnIpgllM&t=682s)] · [[11:53](https://www.youtube.com/watch?v=yLMCnIpgllM&t=713s)] · [[12:25](https://www.youtube.com/watch?v=yLMCnIpgllM&t=745s)] · [[12:57](https://www.youtube.com/watch?v=yLMCnIpgllM&t=777s)] · [[13:28](https://www.youtube.com/watch?v=yLMCnIpgllM&t=808s)] · [[13:58](https://www.youtube.com/watch?v=yLMCnIpgllM&t=838s)]

---

### Step 4 — Send events: map configs to pipeline stages `[13:58]`

Stages again: Serializer → Partitioner → Record Accumulator → Compression → Sender. You *can* run with only bootstrap servers (all defaults). Because internals are known, he configures each stage deliberately.

---

### Use case 1 — JSON + key + tuned producer `[14:59]`

#### Requirements he sets

| Stage | Choice |
|---|---|
| Serializer | Key: `StringSerializer`; Value: `JsonSerializer` (POJO → JSON) |
| Partitioner | Send **with key** (same `orderId` → same partition) |
| Accumulator | `linger.ms=20`, `batch.size=32768` (32 KiB), `buffer.memory=32MiB`, `max.block.ms=60s` |
| Compression | e.g. **snappy** (not uncompressed) |
| Sender | `retries=3`, `max.in.flight.requests.per.connection=5` |
| Acks | `acks=all` (all ISR must have the record before ack — architecture recap) |

#### Controller + service `[17:31]`

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {

    @Autowired OrderProducerService orderProducerService;

    @PostMapping("/with-key")
    public ResponseEntity<String> sendWithKey(@RequestBody Order order) {
        orderProducerService.sendWithKey(order);
        return ResponseEntity.accepted().body("Order created and event published!");
    }
}
```

```java
@Service
public class OrderProducerService {

    @Autowired
    private KafkaTemplate<String, Order> kafkaTemplate;

    public void sendWithKey(Order order) {
        String key = order.getOrderId();
        CompletableFuture<SendResult<String, Order>> future =
                kafkaTemplate.send("order-events", key, order);

        future.whenComplete((result, ex) -> {
            if (ex == null) {
                System.out.println("Partition: " + result.getRecordMetadata().partition());
                System.out.println("Offset: " + result.getRecordMetadata().offset());
            } else {
                System.out.println("Failed: " + ex.getMessage());
            }
        });
    }
}
```

`Order` POJO: `orderId`, `customerId`, `productId`, `quantity`, `totalAmount`, `status` (+ getters/setters).

App thread work ends at accumulator; `send` returns immediately with a future; sender completes callback later.

#### `application.properties` (use case 1) `[22:35]`

```properties
server.port=8081
spring.application.name=kafka-producer-service
spring.kafka.bootstrap-servers=localhost:9092,localhost:9192
spring.kafka.producer.properties.metadata.max.age.ms=300000
spring.kafka.producer.acks=all

# Serializer
spring.kafka.producer.key-serializer=org.apache.kafka.common.serialization.StringSerializer
spring.kafka.producer.value-serializer=org.springframework.kafka.support.serializer.JsonSerializer

# Record accumulator
spring.kafka.producer.properties.linger.ms=20
spring.kafka.producer.properties.batch.size=32768
spring.kafka.producer.properties.buffer.memory=33554432
spring.kafka.producer.properties.max.block.ms=60000

# Compression
spring.kafka.producer.properties.compression.type=snappy

# Sender
spring.kafka.producer.retries=3
spring.kafka.producer.properties.max.in.flight.requests.per.connection=5
```

#### Acks recap `[23:06]`

| `acks` | Meaning |
|---|---|
| `0` | Fire-and-forget; don’t wait |
| `1` | Leader wrote locally |
| `all` / `-1` | All **ISR** replicas have the record |

#### Buffer full behaviour `[16:00]`

`buffer.memory` = total memory for **all** batches. When full, further `send()` **blocks** up to `max.block.ms`, then fails if still no space.

#### Why learn internals before properties `[26:40]`

Without internals, properties feel like memorization. With them, each line maps to a stage and to reliability/throughput trade-offs. Out-of-the-box with only bootstrap servers “works” because **defaults** fill every stage.

Timestamp: [[13:58](https://www.youtube.com/watch?v=yLMCnIpgllM&t=838s)] · [[14:28](https://www.youtube.com/watch?v=yLMCnIpgllM&t=868s)] · [[14:59](https://www.youtube.com/watch?v=yLMCnIpgllM&t=899s)] · [[15:29](https://www.youtube.com/watch?v=yLMCnIpgllM&t=929s)] · [[16:00](https://www.youtube.com/watch?v=yLMCnIpgllM&t=960s)] · [[16:31](https://www.youtube.com/watch?v=yLMCnIpgllM&t=991s)] · [[17:01](https://www.youtube.com/watch?v=yLMCnIpgllM&t=1021s)] · [[17:31](https://www.youtube.com/watch?v=yLMCnIpgllM&t=1051s)] · [[18:01](https://www.youtube.com/watch?v=yLMCnIpgllM&t=1081s)] · [[18:31](https://www.youtube.com/watch?v=yLMCnIpgllM&t=1111s)] · [[19:02](https://www.youtube.com/watch?v=yLMCnIpgllM&t=1142s)] · [[19:32](https://www.youtube.com/watch?v=yLMCnIpgllM&t=1172s)] · [[20:03](https://www.youtube.com/watch?v=yLMCnIpgllM&t=1203s)] · [[20:33](https://www.youtube.com/watch?v=yLMCnIpgllM&t=1233s)] · [[21:03](https://www.youtube.com/watch?v=yLMCnIpgllM&t=1263s)] · [[21:33](https://www.youtube.com/watch?v=yLMCnIpgllM&t=1293s)] · [[22:04](https://www.youtube.com/watch?v=yLMCnIpgllM&t=1324s)] · [[22:35](https://www.youtube.com/watch?v=yLMCnIpgllM&t=1355s)] · [[23:06](https://www.youtube.com/watch?v=yLMCnIpgllM&t=1386s)] · [[23:36](https://www.youtube.com/watch?v=yLMCnIpgllM&t=1416s)] · [[24:06](https://www.youtube.com/watch?v=yLMCnIpgllM&t=1446s)] · [[24:38](https://www.youtube.com/watch?v=yLMCnIpgllM&t=1478s)] · [[25:08](https://www.youtube.com/watch?v=yLMCnIpgllM&t=1508s)] · [[25:39](https://www.youtube.com/watch?v=yLMCnIpgllM&t=1539s)] · [[26:09](https://www.youtube.com/watch?v=yLMCnIpgllM&t=1569s)] · [[26:40](https://www.youtube.com/watch?v=yLMCnIpgllM&t=1600s)] · [[27:10](https://www.youtube.com/watch?v=yLMCnIpgllM&t=1630s)] · [[27:40](https://www.youtube.com/watch?v=yLMCnIpgllM&t=1660s)]

---

### Use case 2 — Custom serializer + no key `[27:40]`

| Stage | Choice |
|---|---|
| Serializer | Key still String; Value = **custom** `OrderSummarySerializer` |
| Partitioner | Send **without** key → sticky partitioning |
| Rest | Same as use case 1 |

#### Custom serializer `[29:13]`

Implement `Serializer<Order>`; expose only safe fields (drop customerId, amount, status, …):

```java
public class OrderSummarySerializer implements Serializer<Order> {

    private final ObjectMapper objectMapper = new ObjectMapper();

    @Override
    public byte[] serialize(String topic, Order order) {
        if (order == null) return null;
        try {
            Map<String, Object> summary = new LinkedHashMap<>();
            summary.put("orderId", order.getOrderId());
            summary.put("productId", order.getProductId());
            return objectMapper.writeValueAsBytes(summary);
        } catch (JsonProcessingException e) {
            throw new RuntimeException("Failed to serialize Order summary", e);
        }
    }
}
```

Point `spring.kafka.producer.value-serializer` at this class FQCN — then `KafkaProducer` value-serialize path invokes it.

```java
kafkaTemplate.send("order-events", order); // no key overload
```

Timestamp: [[27:40](https://www.youtube.com/watch?v=yLMCnIpgllM&t=1660s)] · [[28:11](https://www.youtube.com/watch?v=yLMCnIpgllM&t=1691s)] · [[28:41](https://www.youtube.com/watch?v=yLMCnIpgllM&t=1721s)] · [[29:13](https://www.youtube.com/watch?v=yLMCnIpgllM&t=1753s)] · [[29:43](https://www.youtube.com/watch?v=yLMCnIpgllM&t=1783s)] · [[30:13](https://www.youtube.com/watch?v=yLMCnIpgllM&t=1813s)] · [[30:43](https://www.youtube.com/watch?v=yLMCnIpgllM&t=1843s)] · [[31:15](https://www.youtube.com/watch?v=yLMCnIpgllM&t=1875s)] · [[31:48](https://www.youtube.com/watch?v=yLMCnIpgllM&t=1908s)]

---

### Multiple serializers in one app `[32:18]`

`application.properties` can declare only **one** default value serializer. If Order vs Sales (etc.) need different serializers, add a second `KafkaTemplate` bean:

```java
@Bean
public KafkaTemplate<String, Order> customSerializerKafkaTemplate(
        KafkaProperties kafkaProperties) {

    Map<String, Object> props =
            new HashMap<>(kafkaProperties.buildProducerProperties(null));

    props.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG,
              OrderSummarySerializer.class);

    return new KafkaTemplate<>(new DefaultKafkaProducerFactory<>(props));
}
```

Pattern:
1. Copy all producer props from `application.properties` via `KafkaProperties.buildProducerProperties`
2. Override **only** what differs (here value serializer)
3. Inject with `@Qualifier("customSerializerKafkaTemplate")` where needed
4. Keep default `JsonSerializer` in properties for the primary template

Debug demo: hit `/with-no-key` → breakpoint lands in custom serializer via `KafkaProducer` value serialize; broker log for that partition shows only `orderId` + `productId` (other fields stripped).

Timestamp: [[32:18](https://www.youtube.com/watch?v=yLMCnIpgllM&t=1938s)] · [[32:48](https://www.youtube.com/watch?v=yLMCnIpgllM&t=1968s)] · [[33:18](https://www.youtube.com/watch?v=yLMCnIpgllM&t=1998s)] · [[33:48](https://www.youtube.com/watch?v=yLMCnIpgllM&t=2028s)] · [[34:18](https://www.youtube.com/watch?v=yLMCnIpgllM&t=2058s)] · [[34:48](https://www.youtube.com/watch?v=yLMCnIpgllM&t=2088s)] · [[35:18](https://www.youtube.com/watch?v=yLMCnIpgllM&t=2118s)] · [[35:48](https://www.youtube.com/watch?v=yLMCnIpgllM&t=2148s)] · [[36:18](https://www.youtube.com/watch?v=yLMCnIpgllM&t=2178s)] · [[36:50](https://www.youtube.com/watch?v=yLMCnIpgllM&t=2210s)] · [[37:22](https://www.youtube.com/watch?v=yLMCnIpgllM&t=2242s)] · [[37:52](https://www.youtube.com/watch?v=yLMCnIpgllM&t=2272s)] · [[38:24](https://www.youtube.com/watch?v=yLMCnIpgllM&t=2304s)] · [[38:58](https://www.youtube.com/watch?v=yLMCnIpgllM&t=2338s)] · [[39:30](https://www.youtube.com/watch?v=yLMCnIpgllM&t=2370s)] · [[40:01](https://www.youtube.com/watch?v=yLMCnIpgllM&t=2401s)] · [[40:33](https://www.youtube.com/watch?v=yLMCnIpgllM&t=2433s)]

---

### Cliffhanger — reordering still possible `[40:33]`

His tuned config still has:
- `max.in.flight.requests.per.connection=5` (> 1)
- `retries=3` (> 0)

→ **message reordering risk** from lecture 08. Fix = idempotency → **lecture 10**.

Timestamp: [[40:33](https://www.youtube.com/watch?v=yLMCnIpgllM&t=2433s)] · [[41:05](https://www.youtube.com/watch?v=yLMCnIpgllM&t=2465s)]

---

### Interview questions / gotchas he highlights
- What does `spring-kafka` actually bring (wrapper vs client)?
- Why list **multiple** bootstrap brokers?
- What is metadata cache / `metadata.max.age.ms`?
- Topic create: name-only vs overriding partitions/RF/retention/`min.insync.replicas`
- Where do defaults come from if TopicBuilder omits a setting?
- Meaning of `buffer.memory` vs `batch.size` vs `max.block.ms`
- `acks=0|1|all` and ISR
- When to write a custom serializer (PII / encryption / shape control)
- How to run **two** serializers in one Spring app without fighting one properties key
- Why “only bootstrap servers” still works (defaults), and why that’s dangerous for production tuning

---

### Quick revision
- One dependency: `spring-kafka` → `KafkaTemplate` + Kafka client
- Required: `bootstrap-servers` (list all brokers); optional metadata max age (default 5m)
- `NewTopic` bean creates topic at startup; TopicBuilder overrides controller/broker defaults
- Map every property to a producer stage (don’t memorize blindly)
- Use case 1: String+JSON, send with key, snappy, linger/batch/buffer, retries=3, in-flight=5, acks=all
- Use case 2: custom `Serializer` + send without key (sticky)
- Multiple templates: clone props, override `VALUE_SERIALIZER_CLASS_CONFIG`, `@Qualifier`
- Full buffer → `send` blocks until `max.block.ms` then fails
- Next: `enable.idempotence` to fix reorder/duplicate risks with retries + in-flight > 1



---

<a id="lec-10"></a>

## 10. Kafka Producer Idempotency Internals | PID, Sequence Numbers & Duplicate Prevention


[↑ Index](#index) · [Parts](#parts)


> **Video:** [Kafka Producer Idempotency Internals | PID, Sequence Numbers & Duplicate Prevention](https://www.youtube.com/watch?v=oNlds6FQym0)

### What this lecture covers
- Two failure modes when `max.in.flight.requests.per.connection > 1` **and** `retries > 0`: **duplicates** and **reordering**
- Fix: `enable.idempotence=true` (defaults differ by Kafka major version)
- Internals: **PID** at startup; per-(topic, partition) **sequence numbers**; batch headers `baseSequence` / `lastSequence`
- Broker in-memory map keyed by **PID + topic + partition**; accept only expected next base sequence
- Demo: dump partition log headers after produce; restart gets a **new PID**
- Loophole: PID not durable across producer restart → teaser for **transactions**
- Required companion settings: `acks=all`, retries ≈ `MAX_INT`, `max.in.flight… ≤ 5`

---

### Problem setup from producer setup `[0:00]`

Lecture 09 ended with: in-flight > 1 + retries > 0 can reorder messages. Today he goes deeper and adds the **duplicate** case, then shows how idempotency fixes both (with one important loophole).

Timestamp: [[0:00](https://www.youtube.com/watch?v=oNlds6FQym0&t=0s)]

---

### Problem 1 — Duplicate messages `[0:00]`

Assume a batch with a single event for simplicity:

```mermaid
sequenceDiagram
  participant P as Producer
  participant B as Broker log
  P->>B: Produce Event1
  B-->>B: write Event1 @ offset1
  B--xP: Ack lost (network)
  Note over P: retry because retries > 0
  P->>B: Produce Event1 again
  B-->>B: write Event1 @ offset2
  Note over B: Duplicate in log
```

Without idempotency the broker has **no way** to know the retry is the same produce. Same event appears twice at different offsets.

Timestamp: [[0:00](https://www.youtube.com/watch?v=oNlds6FQym0&t=0s)] · [[0:32](https://www.youtube.com/watch?v=oNlds6FQym0&t=32s)] · [[1:04](https://www.youtube.com/watch?v=oNlds6FQym0&t=64s)] · [[1:37](https://www.youtube.com/watch?v=oNlds6FQym0&t=97s)]

---

### Problem 2 — Message reordering `[1:37]`

With multiple in-flight ProduceRequests:

1. Producer sends Batch1 (Event1 / e.g. OrderCreated) and Batch2 (Event2 / e.g. PaymentMade)
2. Batch1 **never reaches** broker (network); Batch2 arrives first → Event2 @ offset1, ack for Batch2
3. Producer times out on Batch1, **retries** Batch1 → Event1 @ offset2

Log order: payment **before** order created — business-invalid order. Broker cannot tell whether batches arrived in the intended sequence.

Timestamp: [[1:37](https://www.youtube.com/watch?v=oNlds6FQym0&t=97s)] · [[2:08](https://www.youtube.com/watch?v=oNlds6FQym0&t=128s)] · [[2:39](https://www.youtube.com/watch?v=oNlds6FQym0&t=159s)] · [[3:10](https://www.youtube.com/watch?v=oNlds6FQym0&t=190s)] · [[3:41](https://www.youtube.com/watch?v=oNlds6FQym0&t=221s)]

---

### Solution — enable idempotence `[3:41]`

```properties
spring.kafka.producer.properties.enable.idempotence=true
```

| Kafka version | Default `enable.idempotence` |
|---|---|
| **&lt; 3.0** | `false` — you must turn it on |
| **≥ 3.0** | `true` — on by default |

> Note: Enabling idempotence also forces related producer settings (acks, retries, in-flight bounds) — he covers the required values at the end. Modern clients will reject incompatible combinations.

Timestamp: [[3:41](https://www.youtube.com/watch?v=oNlds6FQym0&t=221s)] · [[4:12](https://www.youtube.com/watch?v=oNlds6FQym0&t=252s)] · [[4:42](https://www.youtube.com/watch?v=oNlds6FQym0&t=282s)]

---

### How it works — Step 1: Producer startup / PID `[4:42]`

```mermaid
sequenceDiagram
  participant Prod as Producer
  participant Bro as Broker
  participant Ctrl as Controller
  Prod->>Bro: Give me a unique ID
  Bro->>Ctrl: Forward InitProducerId
  Ctrl->>Ctrl: Allocate next PID (e.g. 1000 used → 1001)
  Ctrl-->>Bro: PID = 1001
  Bro-->>Prod: PID = 1001
```

- Producer asks any bootstrap broker for a unique id
- Broker asks **controller**; controller allocates next **PID (Producer ID)** from a counter
- At this stage (plain idempotence, no transactional.id) controller **does not persist** “this app ↔ this PID” mapping in cluster metadata — it just mints and returns
- Producer keeps PID **1001** for this process lifetime

Timestamp: [[4:42](https://www.youtube.com/watch?v=oNlds6FQym0&t=282s)] · [[5:15](https://www.youtube.com/watch?v=oNlds6FQym0&t=315s)] · [[5:45](https://www.youtube.com/watch?v=oNlds6FQym0&t=345s)]

---

### Step 2 — Produce path adds sequences to batches `[5:45]`

Normal stages still run: Serializer → Partitioner → Record Accumulator (batches per topic-partition) → Compression → Sender.

With idempotence, each batch carries extra header metadata:

| Field | Meaning |
|---|---|
| **PID** | Producer ID from Step 1 (same for all batches of this producer instance) |
| **Base sequence** | Sequence number of the **first** record in the batch |
| **Last sequence** | Sequence number of the **last** record in the batch |

Sequences are maintained **independently per (topic, partition)** (not one global counter for the whole producer).

Slide-style example (PID 1001 everywhere):

| Batch | TP | Events + seq | Base | Last |
|---|---|---|---|---|
| 1 | Topic-A / P0 | E1(0), E2(1), E3(2) | 0 | 2 |
| 2 | Topic-A / P1 | E8(0), E9(1) | 0 | 1 |
| 3 | Topic-B / P0 | E1(0)…E4(3) | 0 | 3 |

When Topic-A/P0’s next batch opens after last seq 2, sequences continue at **3**, 4, … (red note on slides).

```mermaid
flowchart LR
  send[send] --> ser[Serializer]
  ser --> part[Partitioner]
  part --> acc[Accumulator + PID + seq per TP]
  acc --> comp[Compression]
  comp --> snd[Sender]
```

Timestamp: [[5:45](https://www.youtube.com/watch?v=oNlds6FQym0&t=345s)] · [[6:16](https://www.youtube.com/watch?v=oNlds6FQym0&t=376s)] · [[6:49](https://www.youtube.com/watch?v=oNlds6FQym0&t=409s)] · [[7:19](https://www.youtube.com/watch?v=oNlds6FQym0&t=439s)] · [[7:50](https://www.youtube.com/watch?v=oNlds6FQym0&t=470s)] · [[8:22](https://www.youtube.com/watch?v=oNlds6FQym0&t=502s)] · [[8:53](https://www.youtube.com/watch?v=oNlds6FQym0&t=533s)] · [[9:23](https://www.youtube.com/watch?v=oNlds6FQym0&t=563s)]

---

### Step 3 — Broker validates sequence `[9:23]`

Broker keeps an **in-memory map**:

`(PID, topic, partition) → lastSequence written`

#### First request for that key `[10:23]`

1. Lookup map for PID 1001 / Topic-A / P0 → **no entry** (first time)
2. Expect **baseSequence == 0**
3. If yes → accept batch, create map entry with `lastSequence = batch.lastSequence` (e.g. 2)
4. If base ≠ 0 → **reject**

#### Second request `[11:56]`

Batch2: Topic-A/P0, PID 1001, baseSequence **3**, lastSequence **5** (events seq 3,4,5).

1. Map found: lastSequence = 2
2. Next expected base = `2 + 1 = 3`
3. Incoming base `3 == 3` → accept; update lastSequence → **5**
4. Mismatch → **reject** (producer must retry with correct sequencing)

Later batches must start at `lastSequence + 1` (e.g. next base 6).

```mermaid
flowchart TD
  In[Incoming batch PID+TP+base+last] --> Map{Map entry?}
  Map -->|No| Z{base == 0?}
  Z -->|Yes| Acc1[Accept create lastSeq]
  Z -->|No| Rej1[Reject]
  Map -->|Yes| Exp{base == lastSeq+1?}
  Exp -->|Yes| Acc2[Accept update lastSeq]
  Exp -->|No| Rej2[Reject / force retry]
```

This is how **duplicates** are dropped (same PID+TP+already-seen sequences) and **out-of-order** batches are refused until the expected sequence arrives.

Timestamp: [[9:23](https://www.youtube.com/watch?v=oNlds6FQym0&t=563s)] · [[9:53](https://www.youtube.com/watch?v=oNlds6FQym0&t=593s)] · [[10:23](https://www.youtube.com/watch?v=oNlds6FQym0&t=623s)] · [[10:54](https://www.youtube.com/watch?v=oNlds6FQym0&t=654s)] · [[11:24](https://www.youtube.com/watch?v=oNlds6FQym0&t=684s)] · [[11:56](https://www.youtube.com/watch?v=oNlds6FQym0&t=716s)] · [[12:26](https://www.youtube.com/watch?v=oNlds6FQym0&t=746s)] · [[12:57](https://www.youtube.com/watch?v=oNlds6FQym0&t=777s)] · [[13:27](https://www.youtube.com/watch?v=oNlds6FQym0&t=807s)] · [[13:57](https://www.youtube.com/watch?v=oNlds6FQym0&t=837s)] · [[14:30](https://www.youtube.com/watch?v=oNlds6FQym0&t=870s)]

---

### Live demo — sequences in the log `[14:30]`

He resets controller/broker data dirs, formats a new cluster id, starts 2 controllers + 2 brokers, starts producer with:

```properties
spring.kafka.producer.properties.enable.idempotence=true
```

Topic `order-events` (4 partitions, RF 2 via config). Test API loops **10** sends with the **same key** so all hit one partition.

First dump of leader’s partition log (partition 2 → broker id 3 in his numbering):
- Batch header: `baseSequence=0`, `lastSequence=9`, `PID=0` (first producer in this fresh cluster)
- Ten events with seq 0…9

Second hit of the API:
- New batch: `baseSequence=10`, `lastSequence=19`, same PID
- Broker expected `9+1=10` → accepted; next expected base becomes 20

Timestamp: [[14:30](https://www.youtube.com/watch?v=oNlds6FQym0&t=870s)] · [[15:02](https://www.youtube.com/watch?v=oNlds6FQym0&t=902s)] · [[15:34](https://www.youtube.com/watch?v=oNlds6FQym0&t=934s)] · [[16:04](https://www.youtube.com/watch?v=oNlds6FQym0&t=964s)] · [[16:36](https://www.youtube.com/watch?v=oNlds6FQym0&t=996s)] · [[17:06](https://www.youtube.com/watch?v=oNlds6FQym0&t=1026s)] · [[17:38](https://www.youtube.com/watch?v=oNlds6FQym0&t=1058s)] · [[18:08](https://www.youtube.com/watch?v=oNlds6FQym0&t=1088s)] · [[18:39](https://www.youtube.com/watch?v=oNlds6FQym0&t=1119s)] · [[19:09](https://www.youtube.com/watch?v=oNlds6FQym0&t=1149s)] · [[19:40](https://www.youtube.com/watch?v=oNlds6FQym0&t=1180s)] · [[20:10](https://www.youtube.com/watch?v=oNlds6FQym0&t=1210s)] · [[20:42](https://www.youtube.com/watch?v=oNlds6FQym0&t=1242s)] · [[21:13](https://www.youtube.com/watch?v=oNlds6FQym0&t=1273s)] · [[21:43](https://www.youtube.com/watch?v=oNlds6FQym0&t=1303s)] · [[22:14](https://www.youtube.com/watch?v=oNlds6FQym0&t=1334s)]

---

### Loophole — producer restart gets a new PID `[22:14]`

Revisit Step 1: controller allocates PID but (for plain idempotence) **does not store** durable producer↔PID mapping.

If producer **crashes and restarts**:
1. Asks again for PID → gets **new** PID (e.g. 2001 instead of 1001)
2. Upstream business retry may resend the “same” batch (e.g. still base 3…5) but under PID 2001
3. Broker map is keyed by PID → no row for 2001/A/P0 → treated as **new** producer → may **accept again** → **duplicates** across sessions

Demo: after two batches under PID 0 (0–9 and 10–19), restart app → next produce shows **PID 1** in the log.

```mermaid
sequenceDiagram
  participant P as Producer
  participant B as Broker
  P->>B: PID 1001 batch base 3..5
  B-->>B: map 1001/A/P0 last=5
  Note over P: crash / restart
  P->>B: new PID 2001 same payload base 3..5
  B-->>B: no map for 2001 → accept again
  Note over B: DUPLICATE in log
```

**Transactions** (later lectures, after consumer/consumer-group setup) address this: with a transactional identity, controller can return a **stable** PID across restarts, fencing zombies, etc. Idempotence alone = strong **within a producer session**; not full EOS across crash+retry of the application.

Timestamp: [[22:14](https://www.youtube.com/watch?v=oNlds6FQym0&t=1334s)] · [[22:45](https://www.youtube.com/watch?v=oNlds6FQym0&t=1365s)] · [[23:16](https://www.youtube.com/watch?v=oNlds6FQym0&t=1396s)] · [[23:46](https://www.youtube.com/watch?v=oNlds6FQym0&t=1426s)] · [[24:16](https://www.youtube.com/watch?v=oNlds6FQym0&t=1456s)] · [[24:47](https://www.youtube.com/watch?v=oNlds6FQym0&t=1487s)] · [[25:18](https://www.youtube.com/watch?v=oNlds6FQym0&t=1518s)] · [[25:48](https://www.youtube.com/watch?v=oNlds6FQym0&t=1548s)] · [[26:20](https://www.youtube.com/watch?v=oNlds6FQym0&t=1580s)] · [[26:51](https://www.youtube.com/watch?v=oNlds6FQym0&t=1611s)] · [[27:22](https://www.youtube.com/watch?v=oNlds6FQym0&t=1642s)] · [[27:53](https://www.youtube.com/watch?v=oNlds6FQym0&t=1673s)] · [[28:23](https://www.youtube.com/watch?v=oNlds6FQym0&t=1703s)] · [[28:54](https://www.youtube.com/watch?v=oNlds6FQym0&t=1734s)]

---

### Required settings when using idempotency `[28:54]`

#### 1. `acks=all` `[28:54]`

```properties
spring.kafka.producer.acks=all
```

Why not `acks=1`?
- Leader writes seq 1, acks, then **crashes** before followers fetch
- New leader elected from a follower that **never saw** seq 1
- Producer retries to the new leader → that leader’s map has no seq 1 → **writes again** → duplicate / inconsistency

`acks=all` waits until all **ISR** have the data (or none effectively durable under the ISR contract) before ack — required for idempotent safety under leader failover.

Timestamp: [[28:54](https://www.youtube.com/watch?v=oNlds6FQym0&t=1734s)] · [[29:25](https://www.youtube.com/watch?v=oNlds6FQym0&t=1765s)] · [[29:56](https://www.youtube.com/watch?v=oNlds6FQym0&t=1796s)] · [[30:27](https://www.youtube.com/watch?v=oNlds6FQym0&t=1827s)]

#### 2. Retries → effectively unbounded `[30:27]`

```properties
# conceptual — Kafka sets retries to Integer.MAX_VALUE when idempotence is on
spring.kafka.producer.retries=2147483647
```

With idempotence, retries are **safe** (duplicates/out-of-order rejected). Default becomes **MAX_INT**; no need to artificially cap at 3 for correctness (though ops may still think about `delivery.timeout.ms` separately).

> Note: Prefer relying on the client’s forced defaults when `enable.idempotence=true` rather than fighting them. Also watch `delivery.timeout.ms` / `request.timeout.ms` as the practical “how long we keep trying” knobs in modern clients.

Timestamp: [[30:27](https://www.youtube.com/watch?v=oNlds6FQym0&t=1827s)] · [[30:57](https://www.youtube.com/watch?v=oNlds6FQym0&t=1857s)]

#### 3. `max.in.flight.requests.per.connection ≤ 5` `[30:57]`

```properties
spring.kafka.producer.properties.max.in.flight.requests.per.connection=5
```

Kafka’s idempotent ordering guarantee tracks a **bounded** window — docs / broker buffer for about **5** in-flight sequence windows per (topic, partition, PID). Values **> 5** are rejected when idempotence is enabled (client/config validation). He frames it as: buffer of five sequences; more would complicate broker state.

Timestamp: [[30:57](https://www.youtube.com/watch?v=oNlds6FQym0&t=1857s)] · [[31:27](https://www.youtube.com/watch?v=oNlds6FQym0&t=1887s)] · [[31:57](https://www.youtube.com/watch?v=oNlds6FQym0&t=1917s)] · [[32:29](https://www.youtube.com/watch?v=oNlds6FQym0&t=1949s)] · [[32:59](https://www.youtube.com/watch?v=oNlds6FQym0&t=1979s)] · [[33:29](https://www.youtube.com/watch?v=oNlds6FQym0&t=2009s)]

---

### Summary table — what idempotence does / does not

| Covered | Not covered yet (transactions) |
|---|---|
| Duplicates from lost ack + retry (same PID) | Duplicates after **producer process restart** (new PID) |
| Reordering with in-flight > 1 + retries | Full EOS with consumer side / read-committed |
| Session-scoped PID + per-TP sequences | Stable PID via transactional.id + fencing |

Demo repo already sets `enable.idempotence=true` with `acks=all` in `kafka-producer-service` `application.properties`.

---

### Interview questions / gotchas he highlights
- Draw duplicate vs reorder failure with in-flight + retries
- Default of `enable.idempotence` before vs after Kafka 3.0
- What is a **PID** and who allocates it?
- Why sequences are per **(topic, partition)** not global
- What broker stores in memory and when it rejects a batch
- Why first batch for a PID/TP must start at sequence **0**
- Why producer **restart** breaks plain idempotence (new PID)
- Why `acks=all` is mandatory with idempotence
- Why retries become MAX_INT and in-flight must be ≤ 5
- How transactions (later) close the restart loophole

---

### Quick revision
- Idempotence fixes duplicate + reorder for a **single producer session**
- Enable: `enable.idempotence=true` (default true on Kafka ≥ 3.0)
- Startup: broker→controller assigns **PID**; batches carry PID + base/last sequence
- Sequences advance per topic-partition; broker expects `base == last+1` (or 0 first time)
- Restart → new PID → broker cannot dedupe old batches → need **transactions** later
- Always pair with `acks=all`, unbounded retries, `max.in.flight… ≤ 5`
- Inspect partition logs to see PID / baseSequence / lastSequence / per-record seq in demos



<a id="part-c"></a>

# Part C — Consumer

[↑ Index](#index) · [Parts](#parts)

---

<a id="lec-11"></a>

## 11. Kafka Consumer Setup - Part1 | Basic Setup and Internal working of Kafka Consumer with Demo


[↑ Index](#index) · [Parts](#parts)


> **Video:** [Kafka Consumer Setup - Part1 | Basic Setup and Internal working of Kafka Consumer with Demo](https://www.youtube.com/watch?v=f8lYPOvNGrU)

### What this lecture covers
- Quick recap of the **complete consumer read flow** (group coordinator, `__consumer_offsets`, JoinGroup, Fetch, commit)
- Minimal Spring Boot consumer setup: dependency → `application.properties` → `@KafkaListener`
- Why `bootstrap-servers`, `group-id`, key/value deserializers, and `spring.json.value.default.type` are required
- Demo: cluster + producer + consumer; why **`auto.offset.reset=latest`** skips already-produced events
- Conceptual plain-Java `KafkaConsumer` loop vs what Spring Kafka abstracts
- Spring Boot startup beans: `ConsumerFactory` → `ConcurrentKafkaListenerContainerFactory` → one `KafkaMessageListenerContainer` **per** `@KafkaListener` → one `KafkaConsumer` each
- Preview of Part 2 use cases (concurrency, multi-topic) and open doubts (assignors, poll wait, stuck consumer)

---

### Agenda and why “setup” is deeper than it looks `[0:00]`

Consumer setup looks tiny (“add a listener and properties”), but it fans out into many subtopics. He anchors everything on the **13-step consumer read flow** already taught in Kafka Architecture — this lecture is a fast recap, then setup + Spring internals.

If any step in the flow is unclear, go back to the architecture videos; configs only make sense once you know *why* they exist.

Timestamp: [[0:00](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=0s)] · [[0:32](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=32s)]

---

### Consumer read flow recap — Steps 1–2: join group & find `__consumer_offsets` partition `[0:32]`

**Step 1:** Consumer starts with a `group.id` (e.g. `notification-service`) and the topic(s) it wants to read.

**Step 2:** Kafka stores group offset state in the internal topic **`__consumer_offsets`** (classically **50 partitions**). Which partition holds *this* group’s data:

```text
hash(groupId) % 50  →  e.g. 23
```

The **leader broker of that `__consumer_offsets` partition** is the **group coordinator** for that consumer group. Example: partitions 1–25 led by Broker-1 → those groups’ coordinators live on Broker-1; 26–50 on Broker-2, etc.

Timestamp: [[0:32](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=32s)] · [[1:03](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=63s)] · [[1:33](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=93s)] · [[2:03](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=123s)]

---

### Steps 3–4: metadata, then JoinGroup + rebalance `[2:34]`

**Step 3:** Consumer contacts **any broker** (bootstrap) and fetches **cluster metadata**: leaders for `__consumer_offsets` partitions *and* for data topics (e.g. `order-events` P0/P1/…).

**Step 4:** From metadata it knows “my group’s offset partition is 23 → leader Broker-1 → **that broker is my group coordinator**.” It asks the coordinator: *add me to this group; I’m interested in topic X*.

Coordinator:
1. Adds the consumer to the group
2. **Rebalances** — redistributes topic partitions among members

Example: group already had C1 (P0,P1) and C2 (P2); new C3 joins → reassignment to one partition each (P0→C1, P1→C2, P2→C3).

```mermaid
sequenceDiagram
  participant C as Consumer
  participant B as Any broker
  participant GC as Group coordinator
  C->>B: Fetch metadata
  B-->>C: Leaders for offsets + topics
  C->>GC: JoinGroup + subscribed topics
  GC-->>C: Partition assignment
```

Timestamp: [[2:34](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=154s)] · [[3:05](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=185s)] · [[3:36](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=216s)] · [[4:07](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=247s)] · [[4:39](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=279s)] · [[5:09](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=309s)]

---

### Steps 5–11: committed offset → Fetch → process → commit → poll again `[5:39]`

After assignment (e.g. `order-events` **P2**):

1. Consumer asks coordinator: *what’s the last committed offset for this group/topic/partition?*
2. Coordinator reads `__consumer_offsets` and returns the next offset to read (e.g. last done = 100 → start at **101**).
3. Consumer looks up **partition leader** for that data partition in metadata and sends a **FetchRequest** (“from offset 101, this many bytes”).
4. Processes records, then **commits** offsets back via the coordinator (update `__consumer_offsets`).
5. Continues polling (next batch: 151–200, …).

This is the loop you must keep in mind when reading Spring configs later.

Timestamp: [[5:39](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=339s)] · [[6:10](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=370s)] · [[6:40](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=400s)] · [[7:10](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=430s)] · [[7:41](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=461s)] · [[8:11](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=491s)]

---

### Step 1 of setup: Maven dependency `[8:11]`

Same artifact as the producer:

```xml
<dependency>
  <groupId>org.springframework.kafka</groupId>
  <artifactId>spring-kafka</artifactId>
</dependency>
```

Pulls in consumer (and producer) client + Spring Kafka abstractions.

Timestamp: [[8:11](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=491s)] · [[8:41](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=521s)]

---

### Step 2: Minimal `application.properties` `[8:41]`

“Top of the iceberg” — five Kafka-related settings (+ port / app name for the service itself).

```properties
server.port=8082
spring.application.name=kafka-consumer-service

spring.kafka.bootstrap-servers=localhost:9092,localhost:9192
spring.kafka.consumer.group-id=order-consumer-group
spring.kafka.consumer.key-deserializer=org.apache.kafka.common.serialization.StringDeserializer
spring.kafka.consumer.value-deserializer=org.springframework.kafka.support.serializer.JsonDeserializer
spring.kafka.consumer.properties.spring.json.value.default.type=com.eda.consumer.model.Order
```

| Property | Why |
|---|---|
| `bootstrap-servers` | First contact to fetch metadata when the client has none yet; after that, cached metadata is used |
| `group-id` | Which consumer group this consumer joins |
| Key / value deserializers | Must **match** producer serializers (e.g. String + JSON) |
| `spring.json.value.default.type` | When value is JSON: which Java type to deserialize into (mandatory fallback for the client) |

**POJO** (getters/setters omitted):

```java
public class Order {
    private String orderId;
    private String customerId;
    private String productId;
    private Integer quantity;
    private Double totalAmount;
    private String status;
}
```

He stresses: default type is a **fallback** — later lectures show type headers / mapping as other paths; the client still wants at least one default when using `JsonDeserializer`.

Timestamp: [[8:41](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=521s)] · [[9:12](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=552s)] · [[9:44](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=584s)] · [[10:14](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=614s)] · [[10:44](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=644s)] · [[11:14](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=674s)] · [[11:44](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=704s)] · [[12:16](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=736s)] · [[12:47](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=767s)] · [[13:17](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=797s)] · [[13:47](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=827s)]

---

### Step 3: `@KafkaListener` + business method `[14:18]`

```java
@Component
public class OrderEventListener {

    @KafkaListener(topics = "order-events")
    public void consume(Order order) {
        // runs once per record
        System.out.println("Received order event: " + order.getOrderId());
    }
}
```

- Topic subscription comes from `@KafkaListener(topics=...)`.
- Method parameter type (`Order`) is what the JSON deserializer targets for that invocation path.
- Default type in properties remains the client-level fallback when type can’t be inferred otherwise.

Three steps → consumer “setup done.”

Timestamp: [[14:18](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=858s)] · [[14:48](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=888s)] · [[15:20](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=920s)] · [[15:50](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=950s)] · [[16:21](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=981s)] · [[16:51](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=1011s)] · [[17:22](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=1042s)] · [[17:53](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=1073s)]

---

### Demo: fresh KRaft cluster, produce, then consume `[17:53]`

He wipes controller/broker logs, regenerates **cluster ID**, formats/starts controllers + brokers, starts **kafka-producer-service** (creates `order-events` with 4 partitions / 2 replicas), publishes order `32700` → lands on **partition 3** (leader broker id 3 in his numbering).

Consumer is **not** up yet → event sits in the log. Starts consumer with the five minimal properties + listener → **does not** consume the already-published event.

**Why:** no committed offset for this group yet → **`auto.offset.reset` default = `latest`** → only new records after join are read. Publishes `701` while consumer is running → consumer prints it. Same for subsequent events.

To replay from the beginning: set `spring.kafka.consumer.auto-offset-reset=earliest` (he mentions switching latest → earliest).

> Note: Property name in Spring Boot is typically `spring.kafka.consumer.auto-offset-reset` (maps to Kafka `auto.offset.reset`).

Timestamp: [[17:53](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=1073s)] · [[18:24](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=1104s)] · [[18:54](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=1134s)] · [[19:24](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=1164s)] · [[19:58](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=1198s)] · [[20:30](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=1230s)] · [[21:00](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=1260s)] · [[21:32](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=1292s)] · [[22:04](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=1324s)] · [[22:34](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=1354s)] · [[23:05](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=1385s)] · [[23:35](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=1415s)] · [[24:07](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=1447s)] · [[24:37](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=1477s)]

---

### Conceptual plain-Java consumer (what Spring hides) `[25:08]`

Without Spring Boot, you’d roughly:

```java
Properties props = new Properties();
props.put("bootstrap.servers", "localhost:9092,localhost:9192");
props.put("group.id", "order-consumer-group");
props.put("key.deserializer", StringDeserializer.class.getName());
props.put("value.deserializer", JsonDeserializer.class.getName());
props.put("auto.offset.reset", "latest");
props.put("enable.auto.commit", "true");

KafkaConsumer<String, Order> consumer = new KafkaConsumer<>(props);
consumer.subscribe(Arrays.asList("order-events"));
// connect + fetch metadata via bootstrap...

try {
    while (true) {
        ConsumerRecords<String, Order> records = consumer.poll(Duration.ofMillis(...));
        // first poll(): JoinGroup → assignment → fetch committed offsets → FetchRequest to leaders
        // later polls(): FetchRequests for new data

        if (autoCommitEnabled && commitIntervalPassed) {
            // e.g. every 5s — commits even if business processing not done yet
            commitOffsets();
        }

        for (ConsumerRecord<String, Order> record : records) {
            // business logic
        }

        if (!autoCommitEnabled) {
            consumer.commitSync();   // blocks until broker confirms
            // or consumer.commitAsync(); // fire-and-forget
        }
    }
} finally {
    consumer.close(); // leave group; heartbeats stop → coordinator marks dead → rebalance
}
```

**First `poll()`** does JoinGroup, receives assignment, asks for last committed offsets from `__consumer_offsets`, then Fetch. **Subsequent `poll()`s** mostly just Fetch.

**Auto-commit pitfall:** fetch offsets 100–150, auto-commit says “done through 150,” crash before processing → restart starts at 151 → **data loss**. His production stance: **don’t rely on auto-commit**.

**Heartbeat:** background thread signals liveness to the group coordinator; if the process dies / closes, heartbeats stop → rebalance.

Timestamp: [[25:08](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=1508s)] · [[25:38](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=1538s)] · [[26:09](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=1569s)] · [[26:39](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=1599s)] · [[27:10](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=1630s)] · [[27:40](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=1660s)] · [[28:10](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=1690s)] · [[28:41](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=1721s)] · [[29:13](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=1753s)] · [[29:43](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=1783s)] · [[30:13](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=1813s)] · [[30:43](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=1843s)] · [[31:14](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=1874s)] · [[31:46](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=1906s)] · [[32:16](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=1936s)] · [[32:46](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=1966s)] · [[33:16](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=1996s)]

---

### Mapping conceptual code → Spring classes `[33:47]`

| Manual / conceptual | Spring Kafka |
|---|---|
| `Properties` map | `application.properties` / `spring.kafka.consumer.*` |
| `new KafkaConsumer(props)` | `ConsumerFactory` / `DefaultKafkaConsumerFactory` |
| `subscribe(...)` | `@KafkaListener(topics=...)` |
| `while` + `poll` + commit + iterate | `KafkaMessageListenerContainer` (via container factory) |
| Per-record business logic | Method body under `@KafkaListener` |

You mainly write: **properties + `@KafkaListener`**. Rest is framework-provided.

Timestamp: [[33:47](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=2027s)] · [[34:17](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=2057s)] · [[34:47](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=2087s)] · [[35:19](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=2119s)] · [[35:49](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=2149s)] · [[36:19](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=2179s)] · [[36:49](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=2209s)] · [[37:20](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=2240s)]

---

### Spring Boot startup flow (connect the dots) `[37:50]`

```text
Spring Boot starts
  → spring-kafka on classpath → KafkaAutoConfiguration
      → bean: ConsumerFactory (holds consumer props map)
      → bean: ConcurrentKafkaListenerContainerFactory
            (wraps / references ConsumerFactory; no KafkaConsumer yet)
  → @EnableKafka (Spring Boot adds automatically)
      → KafkaListenerAnnotationBeanPostProcessor
          → scans @KafkaListener methods
          → for EACH listener: ConcurrentKafkaListenerContainerFactory
                creates KafkaMessageListenerContainer
                  → creates ONE KafkaConsumer via ConsumerFactory
                  → starts poll loop; invokes listener method per record
```

**Critical rule he hammers:**

> In Spring Kafka: **N `@KafkaListener`s ⇒ N listener containers ⇒ N `KafkaConsumer` instances** (same `group-id` unless overridden).

They share the group; each may subscribe to different topics depending on its annotation. Concurrency / multi-topic patterns are Part 2.

`@EnableKafka` is required for `@KafkaListener` processing; with Spring Boot + `spring-kafka` you usually don’t add it yourself.

Timestamp: [[37:50](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=2270s)] · [[38:21](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=2301s)] · [[38:51](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=2331s)] · [[39:22](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=2362s)] · [[39:52](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=2392s)] · [[40:26](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=2426s)] · [[40:57](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=2457s)] · [[41:28](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=2488s)] · [[41:58](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=2518s)] · [[42:29](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=2549s)] · [[43:00](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=2580s)] · [[43:31](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=2611s)] · [[44:03](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=2643s)] · [[44:34](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=2674s)] · [[45:05](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=2705s)] · [[45:37](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=2737s)] · [[46:08](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=2768s)]

---

### Open doubts / Part 2+ teaser `[46:41]`

Slides and closing already flag next topics:

| Doubt | Where answered |
|---|---|
| Partition assignors (range, round-robin, sticky, cooperative-sticky) | Part 3 / advanced configs (`partition.assignment.strategy`) |
| Multiple consumers same topic | Part 2: `spring.kafka.listener.concurrency` or multiple apps |
| One consumer / multiple topics; multiple consumers / different topics | Part 2 |
| No events — how long does poll wait? | Advanced configs (`poll-timeout`, fetch waits) |
| Stuck while processing? | `max.poll.interval.ms` + heartbeats |
| Auto vs manual commit / ack modes | Advanced configs |

With 4 partitions and **one** consumer in the group → **all 4 partitions** go to that one consumer.

Timestamp: [[46:41](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=2801s)] · [[47:11](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=2831s)] · [[47:42](https://www.youtube.com/watch?v=f8lYPOvNGrU&t=2862s)]

---

### Interview questions / gotchas he highlights
- Explain end-to-end: bootstrap → metadata → group coordinator via `__consumer_offsets` hash → JoinGroup/rebalance → committed offset → Fetch → commit.
- **Group coordinator** = leader of the `__consumer_offsets` partition for `hash(groupId) % N`.
- Minimal Spring consumer: dependency, bootstrap, group-id, deserializers matching producer, default JSON type, `@KafkaListener`.
- Default **`auto.offset.reset=latest`**: first join with no committed offset skips historical data (demo).
- Auto-commit can commit **before** processing finishes → loss on crash; prefer manual / container-managed commit in production (his experience).
- **One `@KafkaListener` = one `KafkaConsumer`** in Spring’s model; two listeners ⇒ two consumers in the same group.
- Closing the consumer stops heartbeats → coordinator marks dead → **rebalance**.

---

### Quick revision
- Consumer setup looks small; internals are the architecture read-flow.
- `__consumer_offsets` + `hash(groupId)%50` picks the group coordinator.
- Five must-have props: bootstrap, group-id, key/value deserializer, JSON default type.
- `@KafkaListener(topics=...)` = subscribe + business method per record.
- Demo: latest offset reset skips pre-existing messages.
- Conceptual loop: subscribe → while poll → (auto)commit → process → (manual)commit → close.
- Spring: `ConsumerFactory` + `ConcurrentKafkaListenerContainerFactory` + container per listener.
- N listeners ⇒ N consumers; concurrency / multi-topic covered next.
- Auto-commit interval (~5s) is unsafe if processing lags the commit.
- Production: understand rebalance, offset reset, and commit strategy — not just “it works locally.”



---

<a id="lec-12"></a>

## 12. Kafka Consumers (Part-2): Multi-Topic & Multi-Consumer Patterns Made Easy (Full Guide)


[↑ Index](#index) · [Parts](#parts)


> **Video:** [Kafka Consumers (Part-2): Multi-Topic & Multi-Consumer Patterns Made Easy (Full Guide)](https://www.youtube.com/watch?v=b8MI-P_GClc)

### What this lecture covers
- Three core patterns: **1 consumer → many topics**, **many consumers → different topics**, **many consumers → same topic**
- How a single consumer’s `poll()` issues **one FetchRequest per broker** (not per partition) and merges into `ConsumerRecords`
- **Manual** JSON→object mapping via `StringDeserializer` + `ObjectMapper` + `ConsumerRecord`
- Critical **JSON SerDes flow**: producer `_TypeId_` headers, `use.type.headers`, default type, **type.mapping**, **trusted.packages**
- **Auto** mapping with type headers + mapping
- Multi-listener same app: type mapping (recommended) vs `use.type.headers=false` + **per-type ConsumerFactory / containerFactory**
- Same topic parallelism via `spring.kafka.listener.concurrency` (subscribe model vs assign)
- Teaser: Part 3 edge configs; Part 4 exception handling / DLT

---

### Why Part 2 matters `[0:00]`

Part 1 got one consumer reading one topic. Real systems need combinations:

1. One consumer joining **more than one** topic
2. Multiple consumers in a group joining **different** topics
3. Multiple consumers in a group joining the **same** topic

Consumer-side work (and interview questions) cluster here; exception handling comes after.

Timestamp: [[0:00](https://www.youtube.com/watch?v=b8MI-P_GClc&t=0s)] · [[0:32](https://www.youtube.com/watch?v=b8MI-P_GClc&t=32s)] · [[1:02](https://www.youtube.com/watch?v=b8MI-P_GClc&t=62s)] · [[1:34](https://www.youtube.com/watch?v=b8MI-P_GClc&t=94s)] · [[2:05](https://www.youtube.com/watch?v=b8MI-P_GClc&t=125s)]

---

### Recap: basic setup + Spring bean flow `[2:05]`

Basic Part 1 shape:

```java
@KafkaListener(topics = "order-events")
public void consume(Order order) { ... }
```

```properties
spring.kafka.bootstrap-servers=...
spring.kafka.consumer.group-id=order-consumer-group
spring.kafka.consumer.key-deserializer=...StringDeserializer
spring.kafka.consumer.value-deserializer=...JsonDeserializer
spring.kafka.consumer.properties.spring.json.value.default.type=...Order
```

Startup (same as Part 1):

```text
ConsumerFactory (props) → wrapped by ConcurrentKafkaListenerContainerFactory
@EnableKafka → scan @KafkaListener
each listener → KafkaMessageListenerContainer → one KafkaConsumer → poll loop
```

**Rule:** each `@KafkaListener` ⇒ one `KafkaConsumer` continuously polling.

With topic `order-events` (P0,P1,P2) and **one** consumer in `order-consumer-group` → **all three partitions** assigned to that consumer.

Timestamp: [[2:05](https://www.youtube.com/watch?v=b8MI-P_GClc&t=125s)] · [[2:37](https://www.youtube.com/watch?v=b8MI-P_GClc&t=157s)] · [[3:09](https://www.youtube.com/watch?v=b8MI-P_GClc&t=189s)] · [[3:40](https://www.youtube.com/watch?v=b8MI-P_GClc&t=220s)] · [[4:10](https://www.youtube.com/watch?v=b8MI-P_GClc&t=250s)] · [[4:43](https://www.youtube.com/watch?v=b8MI-P_GClc&t=283s)] · [[5:14](https://www.youtube.com/watch?v=b8MI-P_GClc&t=314s)] · [[5:44](https://www.youtube.com/watch?v=b8MI-P_GClc&t=344s)]

---

### How poll fetches across partitions (not “one partition at a time”) `[6:15]`

Misconception: poll walks P0, then P1, then P2 sequentially with separate requests.

Reality: for each **broker** that leads any assigned partition, the consumer opens **one connection** and sends **one FetchRequest** listing all topic-partitions that broker leads, each with its offset.

Example: C owns P0 (leader B1), P1 (leader B2), P2 (leader B1):

```text
→ Broker1: Fetch [order-events-P0 @ offX, order-events-P2 @ offY]   // one request
→ Broker2: Fetch [order-events-P1 @ offZ]                        // one request
← merge responses into ConsumerRecords
← iterate records one-by-one into business logic
```

So **2 requests**, not 3. `ConsumerRecords` holds individual `ConsumerRecord`s (topic, partition, offset, key, value, headers).

This model still holds when one consumer owns partitions from **multiple topics**.

Timestamp: [[6:15](https://www.youtube.com/watch?v=b8MI-P_GClc&t=375s)] · [[6:47](https://www.youtube.com/watch?v=b8MI-P_GClc&t=407s)] · [[7:17](https://www.youtube.com/watch?v=b8MI-P_GClc&t=437s)] · [[7:48](https://www.youtube.com/watch?v=b8MI-P_GClc&t=468s)] · [[8:19](https://www.youtube.com/watch?v=b8MI-P_GClc&t=499s)] · [[8:51](https://www.youtube.com/watch?v=b8MI-P_GClc&t=531s)] · [[9:24](https://www.youtube.com/watch?v=b8MI-P_GClc&t=564s)] · [[9:55](https://www.youtube.com/watch?v=b8MI-P_GClc&t=595s)]

---

### Pattern A: One consumer, multiple topics — Approach 1: manual mapping `[10:27]`

Consumer says “I’m interested in these topics”; **which partitions** it gets is still the assignor’s decision.

Simplified diagram: `order-events` P0 + `payment-events` P0 → same C1.

**Approach 1 — take control of JSON→POJO:**

```properties
# value as String so we map ourselves
spring.kafka.consumer.key-deserializer=...StringDeserializer
spring.kafka.consumer.value-deserializer=...StringDeserializer
# no spring.json.value.default.type needed (not JsonDeserializer)
```

```java
@Component
public class OrderEventListener {
    @Autowired ObjectMapper objectMapper;

    @KafkaListener(topics = {"order-events", "payment-events"})
    public void consume(ConsumerRecord<String, String> record) throws Exception {
        if ("order-events".equals(record.topic())) {
            Order order = objectMapper.readValue(record.value(), Order.class);
            // order business logic
        } else if ("payment-events".equals(record.topic())) {
            Payment payment = objectMapper.readValue(record.value(), Payment.class);
            // payment business logic
        }
    }
}
```

- One `@KafkaListener` with a **list** of topics ⇒ one consumer subscribed to both.
- Method takes full `ConsumerRecord` (topic, partition, key, value, headers available).
- Default type only matters for **JsonDeserializer**, not String.

**Demo:** create cluster; producer creates both topics (e.g. 3 partitions, 2 replicas); only manual-mapping listener active; publish order-1 and payment P-1 → both printed.

Timestamp: [[10:27](https://www.youtube.com/watch?v=b8MI-P_GClc&t=627s)] · [[10:57](https://www.youtube.com/watch?v=b8MI-P_GClc&t=657s)] · [[11:29](https://www.youtube.com/watch?v=b8MI-P_GClc&t=689s)] · [[12:00](https://www.youtube.com/watch?v=b8MI-P_GClc&t=720s)] · [[12:30](https://www.youtube.com/watch?v=b8MI-P_GClc&t=750s)] · [[13:01](https://www.youtube.com/watch?v=b8MI-P_GClc&t=781s)] · [[13:31](https://www.youtube.com/watch?v=b8MI-P_GClc&t=811s)] · [[14:01](https://www.youtube.com/watch?v=b8MI-P_GClc&t=841s)] · [[14:32](https://www.youtube.com/watch?v=b8MI-P_GClc&t=872s)] · [[15:02](https://www.youtube.com/watch?v=b8MI-P_GClc&t=902s)] · [[15:35](https://www.youtube.com/watch?v=b8MI-P_GClc&t=935s)] · [[16:05](https://www.youtube.com/watch?v=b8MI-P_GClc&t=965s)] · [[16:36](https://www.youtube.com/watch?v=b8MI-P_GClc&t=996s)] · [[17:06](https://www.youtube.com/watch?v=b8MI-P_GClc&t=1026s)] · [[17:38](https://www.youtube.com/watch?v=b8MI-P_GClc&t=1058s)] · [[18:08](https://www.youtube.com/watch?v=b8MI-P_GClc&t=1088s)] · [[18:41](https://www.youtube.com/watch?v=b8MI-P_GClc&t=1121s)] · [[19:11](https://www.youtube.com/watch?v=b8MI-P_GClc&t=1151s)] · [[19:41](https://www.youtube.com/watch?v=b8MI-P_GClc&t=1181s)] · [[20:14](https://www.youtube.com/watch?v=b8MI-P_GClc&t=1214s)]

---

### Why auto-mapping needs the JSON SerDes story `[20:45]`

Auto mapping only matters when producer uses **JsonSerializer** and consumer **JsonDeserializer** (most real services). String end-to-end skips this maze.

He walks producer → headers → consumer decision tree — “where many engineers get confused.”

Timestamp: [[20:45](https://www.youtube.com/watch?v=b8MI-P_GClc&t=1245s)] · [[21:15](https://www.youtube.com/watch?v=b8MI-P_GClc&t=1275s)] · [[21:45](https://www.youtube.com/watch?v=b8MI-P_GClc&t=1305s)]

---

### Producer side: `spring.json.add.type.headers` and `_TypeId_` `[22:16]`

```java
@Autowired
private KafkaTemplate<String, Order> kafkaTemplate; // or <String, Object>

public void sendWithKey(Order order) {
    kafkaTemplate.send("order-events", order.getOrderId(), order);
}
```

```properties
spring.kafka.producer.key-serializer=...StringSerializer
spring.kafka.producer.value-serializer=...JsonSerializer
# default true — shown explicitly for teaching
spring.kafka.producer.properties.spring.json.add.type.headers=true
```

When type headers are on, producer **can** add header **`__TypeId__`** (spoken as “type id”) with the FQCN, e.g. `com.eda.producer.model.Order`.

**Gotcha he demos:** with `KafkaTemplate<String, Order>` (specific type), headers often stayed **empty** in earlier demos even though the property default is `true`. With `KafkaTemplate<String, Object>`, `__TypeId__` **does** appear. Treat “default true ⇒ always present” as **not 100%** — **verify** headers in the log / dump.

```text
KafkaTemplate<String, Order>  → often no __TypeId__ (his observed case)
KafkaTemplate<String, Object> → __TypeId__ = com.eda.producer.model.Order (and Payment similarly)
```

Demo: after publishing with `Object` template, broker log for P0 shows TypeId for both order and payment events.

Timestamp: [[22:16](https://www.youtube.com/watch?v=b8MI-P_GClc&t=1336s)] · [[22:47](https://www.youtube.com/watch?v=b8MI-P_GClc&t=1367s)] · [[23:19](https://www.youtube.com/watch?v=b8MI-P_GClc&t=1399s)] · [[23:51](https://www.youtube.com/watch?v=b8MI-P_GClc&t=1431s)] · [[24:21](https://www.youtube.com/watch?v=b8MI-P_GClc&t=1461s)] · [[24:55](https://www.youtube.com/watch?v=b8MI-P_GClc&t=1495s)] · [[25:29](https://www.youtube.com/watch?v=b8MI-P_GClc&t=1529s)] · [[26:01](https://www.youtube.com/watch?v=b8MI-P_GClc&t=1561s)] · [[26:31](https://www.youtube.com/watch?v=b8MI-P_GClc&t=1591s)] · [[27:01](https://www.youtube.com/watch?v=b8MI-P_GClc&t=1621s)] · [[27:32](https://www.youtube.com/watch?v=b8MI-P_GClc&t=1652s)] · [[28:03](https://www.youtube.com/watch?v=b8MI-P_GClc&t=1683s)] · [[28:33](https://www.youtube.com/watch?v=b8MI-P_GClc&t=1713s)] · [[29:05](https://www.youtube.com/watch?v=b8MI-P_GClc&t=1745s)]

---

### Consumer JSON deserialization decision tree `[29:37]`

Only applies when value deserializer is **JsonDeserializer**.

```mermaid
flowchart TD
  A[Record: bytes + headers] --> B{JsonDeserializer?}
  B -->|No| Z[Other path / end]
  B -->|Yes| C{use.type.headers?}
  C -->|false| D[default.type]
  D --> E[Deserialize JSON → Object]
  E --> F["@KafkaListener"]
  C -->|true default| G{__TypeId__ present?}
  G -->|No| D
  G -->|Yes| H{type.mapping has entry?}
  H -->|Yes| I[Map from → to class]
  I --> E
  H -->|No| J{class in trusted.packages?}
  J -->|No| K[IllegalArgumentException]
  J -->|Yes| L{class on consumer classpath?}
  L -->|No| M[ClassNotFoundException]
  L -->|Yes| E
```

| Config | Role |
|---|---|
| `spring.json.use.type.headers` | Default **true**. If **false** → always use `spring.json.value.default.type` |
| `spring.json.value.default.type` | Fallback / mandatory default when using JsonDeserializer |
| `spring.json.type.mapping` | `producer.FQCN:consumer.FQCN,...` — preferred when packages differ |
| `spring.json.trusted.packages` | Security gate if mapping doesn’t cover the TypeId (`*` trusts all — risky) |

**Why trusted packages:** without mapping, deserializer may `Class.forName` whatever is in `__TypeId__` — a malicious/fake FQCN is a deserialization risk. Mapping present ⇒ you typically **don’t need** trusted packages for those types.

Timestamp: [[29:37](https://www.youtube.com/watch?v=b8MI-P_GClc&t=1777s)] · [[30:07](https://www.youtube.com/watch?v=b8MI-P_GClc&t=1807s)] · [[30:38](https://www.youtube.com/watch?v=b8MI-P_GClc&t=1838s)] · [[31:09](https://www.youtube.com/watch?v=b8MI-P_GClc&t=1869s)] · [[31:39](https://www.youtube.com/watch?v=b8MI-P_GClc&t=1899s)] · [[32:10](https://www.youtube.com/watch?v=b8MI-P_GClc&t=1930s)] · [[32:40](https://www.youtube.com/watch?v=b8MI-P_GClc&t=1960s)] · [[33:11](https://www.youtube.com/watch?v=b8MI-P_GClc&t=1991s)] · [[33:42](https://www.youtube.com/watch?v=b8MI-P_GClc&t=2022s)] · [[34:12](https://www.youtube.com/watch?v=b8MI-P_GClc&t=2052s)] · [[34:42](https://www.youtube.com/watch?v=b8MI-P_GClc&t=2082s)] · [[35:12](https://www.youtube.com/watch?v=b8MI-P_GClc&t=2112s)] · [[35:43](https://www.youtube.com/watch?v=b8MI-P_GClc&t=2143s)] · [[36:15](https://www.youtube.com/watch?v=b8MI-P_GClc&t=2175s)] · [[36:47](https://www.youtube.com/watch?v=b8MI-P_GClc&t=2207s)] · [[37:18](https://www.youtube.com/watch?v=b8MI-P_GClc&t=2238s)] · [[37:48](https://www.youtube.com/watch?v=b8MI-P_GClc&t=2268s)]

---

### Pattern A — Approach 2: auto mapping `[38:18]`

Producer uses `KafkaTemplate<String, Object>` so TypeIds are present for Order and Payment.

```properties
spring.kafka.consumer.value-deserializer=...JsonDeserializer
# use.type.headers left true (default) — interested in headers
spring.kafka.consumer.properties.spring.json.type.mapping=\
  com.eda.producer.model.Order:com.eda.consumer.model.Order,\
  com.eda.producer.model.Payment:com.eda.consumer.model.Payment
spring.kafka.consumer.properties.spring.json.value.default.type=com.eda.consumer.model.Order
```

```java
@KafkaListener(topics = {"order-events", "payment-events"})
public void consume(ConsumerRecord<String, Object> record) {
    if ("order-events".equals(record.topic())) {
        Order order = (Order) record.value();  // already deserialized
    } else if ("payment-events".equals(record.topic())) {
        Payment payment = (Payment) record.value();
    }
}
```

- Value type is **`Object`** (or similar) because topics carry different types.
- With mapping present, trusted packages not required for those entries.
- Default type still configured (JsonDeserializer requirement) but mapping path usually hits first.

**Demo:** switch listener to auto-mapping; JsonDeserializer + mapping; publish order-2 / payment-2 → casts succeed.

Timestamp: [[38:18](https://www.youtube.com/watch?v=b8MI-P_GClc&t=2298s)] · [[38:48](https://www.youtube.com/watch?v=b8MI-P_GClc&t=2328s)] · [[39:20](https://www.youtube.com/watch?v=b8MI-P_GClc&t=2360s)] · [[39:50](https://www.youtube.com/watch?v=b8MI-P_GClc&t=2390s)] · [[40:20](https://www.youtube.com/watch?v=b8MI-P_GClc&t=2420s)] · [[40:51](https://www.youtube.com/watch?v=b8MI-P_GClc&t=2451s)] · [[41:21](https://www.youtube.com/watch?v=b8MI-P_GClc&t=2481s)] · [[41:52](https://www.youtube.com/watch?v=b8MI-P_GClc&t=2512s)] · [[42:22](https://www.youtube.com/watch?v=b8MI-P_GClc&t=2542s)] · [[42:52](https://www.youtube.com/watch?v=b8MI-P_GClc&t=2572s)] · [[43:22](https://www.youtube.com/watch?v=b8MI-P_GClc&t=2602s)] · [[43:53](https://www.youtube.com/watch?v=b8MI-P_GClc&t=2633s)] · [[44:27](https://www.youtube.com/watch?v=b8MI-P_GClc&t=2667s)] · [[44:58](https://www.youtube.com/watch?v=b8MI-P_GClc&t=2698s)]

---

### Pattern B: Multiple consumers, different topics `[44:58]`

**Approach 1:** two separate Spring apps (each with Part-1 basic setup) — simple, horizontal.

**Approach 2:** one app, **two `@KafkaListener`s** ⇒ two `KafkaConsumer`s in the same group, each subscribed to one topic.

#### B1 — TypeId + mapping (recommended)

```java
@KafkaListener(topics = "order-events")
public void consumeOrder(Order order) { ... }

@KafkaListener(topics = "payment-events")
public void consumePayment(Payment payment) { ... }
```

Same JsonDeserializer + `type.mapping` as above. Works cleanly — **recommended**.

Timestamp: [[44:58](https://www.youtube.com/watch?v=b8MI-P_GClc&t=2698s)] · [[45:29](https://www.youtube.com/watch?v=b8MI-P_GClc&t=2729s)] · [[46:03](https://www.youtube.com/watch?v=b8MI-P_GClc&t=2763s)] · [[46:34](https://www.youtube.com/watch?v=b8MI-P_GClc&t=2794s)] · [[47:06](https://www.youtube.com/watch?v=b8MI-P_GClc&t=2826s)]

---

#### B2 — `use.type.headers=false` and why a single default type breaks `[47:36]`

```properties
spring.kafka.consumer.properties.spring.json.use.type.headers=false
spring.kafka.consumer.properties.spring.json.value.default.type=com.eda.consumer.model.Order
```

Two listeners (Order + Payment). Path: ignore headers → **always** `default.type` = Order.

- Order events: deserialize OK.
- Payment events: try to force Payment JSON into **Order** → **fails**.

**Root cause:** one auto-config `ConsumerFactory` baked from properties (one `default.type`). Both containers create consumers from that **same** factory → both get Order as default.

**Fix:** separate factories / container factories per event type, override default type per factory:

```java
@Configuration
public class ConsumerConfig {

    @Bean
    public ConsumerFactory<String, Order> orderConsumerFactory(KafkaProperties props) {
        Map<String, Object> config = props.buildConsumerProperties();
        config.put(JsonDeserializer.VALUE_DEFAULT_TYPE, Order.class.getName());
        return new DefaultKafkaConsumerFactory<>(config);
    }

    @Bean
    public ConsumerFactory<String, Payment> paymentConsumerFactory(KafkaProperties props) {
        Map<String, Object> config = props.buildConsumerProperties();
        config.put(JsonDeserializer.VALUE_DEFAULT_TYPE, Payment.class.getName());
        return new DefaultKafkaConsumerFactory<>(config);
    }

    @Bean
    public ConcurrentKafkaListenerContainerFactory<String, Order> orderKafkaListenerFactory(
            ConsumerFactory<String, Order> orderConsumerFactory) {
        ConcurrentKafkaListenerContainerFactory<String, Order> f =
                new ConcurrentKafkaListenerContainerFactory<>();
        f.setConsumerFactory(orderConsumerFactory);
        return f;
    }

    @Bean
    public ConcurrentKafkaListenerContainerFactory<String, Payment> paymentKafkaListenerFactory(
            ConsumerFactory<String, Payment> paymentConsumerFactory) {
        ConcurrentKafkaListenerContainerFactory<String, Payment> f =
                new ConcurrentKafkaListenerContainerFactory<>();
        f.setConsumerFactory(paymentConsumerFactory);
        return f;
    }
}
```

```java
@KafkaListener(topics = "order-events", containerFactory = "orderKafkaListenerFactory")
public void consumeOrder(Order order) { ... }

@KafkaListener(topics = "payment-events", containerFactory = "paymentKafkaListenerFactory")
public void consumePayment(Payment payment) { ... }
```

Useful when producers **don’t** send TypeId. Demo: `use.type.headers=false` + dual factories → order and payment both consume successfully.

Timestamp: [[47:36](https://www.youtube.com/watch?v=b8MI-P_GClc&t=2856s)] · [[48:06](https://www.youtube.com/watch?v=b8MI-P_GClc&t=2886s)] · [[48:36](https://www.youtube.com/watch?v=b8MI-P_GClc&t=2916s)] · [[49:06](https://www.youtube.com/watch?v=b8MI-P_GClc&t=2946s)] · [[49:36](https://www.youtube.com/watch?v=b8MI-P_GClc&t=2976s)] · [[50:06](https://www.youtube.com/watch?v=b8MI-P_GClc&t=3006s)] · [[50:37](https://www.youtube.com/watch?v=b8MI-P_GClc&t=3037s)] · [[51:08](https://www.youtube.com/watch?v=b8MI-P_GClc&t=3068s)] · [[51:42](https://www.youtube.com/watch?v=b8MI-P_GClc&t=3102s)] · [[52:12](https://www.youtube.com/watch?v=b8MI-P_GClc&t=3132s)] · [[52:42](https://www.youtube.com/watch?v=b8MI-P_GClc&t=3162s)] · [[53:12](https://www.youtube.com/watch?v=b8MI-P_GClc&t=3192s)] · [[53:44](https://www.youtube.com/watch?v=b8MI-P_GClc&t=3224s)] · [[54:16](https://www.youtube.com/watch?v=b8MI-P_GClc&t=3256s)] · [[54:48](https://www.youtube.com/watch?v=b8MI-P_GClc&t=3288s)] · [[55:20](https://www.youtube.com/watch?v=b8MI-P_GClc&t=3320s)] · [[55:51](https://www.youtube.com/watch?v=b8MI-P_GClc&t=3351s)] · [[56:21](https://www.youtube.com/watch?v=b8MI-P_GClc&t=3381s)] · [[56:52](https://www.youtube.com/watch?v=b8MI-P_GClc&t=3412s)] · [[57:24](https://www.youtube.com/watch?v=b8MI-P_GClc&t=3444s)]

---

### Pattern C: Multiple consumers, same topic `[57:24]`

With **subscribe**, you declare topics only — partition assignment is the group coordinator’s job. (**Assign** = pick partitions yourself; he rarely uses it; Spring Kafka abstractions use subscribe.)

One `@KafkaListener` alone ⇒ one consumer. For parallelism on one topic:

```properties
spring.kafka.listener.concurrency=3
```

That concurrency is applied on `ConcurrentKafkaListenerContainerFactory`. For **one** `@KafkaListener`, the factory creates **N containers / N `KafkaConsumer`s** all subscribed to the same topic; coordinator splits partitions (e.g. 3 partitions → one each if concurrency=3).

```text
concurrency=3 on ConcurrentKafkaListenerContainerFactory
  → 3 KafkaMessageListenerContainers
  → 3 KafkaConsumers in same group, same topic
```

Also achievable by running **multiple application instances** with the same `group-id`.

> Note: concurrency cannot exceed useful parallelism beyond partition count — extra consumers sit idle.

Timestamp: [[57:24](https://www.youtube.com/watch?v=b8MI-P_GClc&t=3444s)] · [[57:55](https://www.youtube.com/watch?v=b8MI-P_GClc&t=3475s)] · [[58:25](https://www.youtube.com/watch?v=b8MI-P_GClc&t=3505s)] · [[58:56](https://www.youtube.com/watch?v=b8MI-P_GClc&t=3536s)] · [[59:27](https://www.youtube.com/watch?v=b8MI-P_GClc&t=3567s)] · [[59:57](https://www.youtube.com/watch?v=b8MI-P_GClc&t=3597s)] · [[60:28](https://www.youtube.com/watch?v=b8MI-P_GClc&t=3628s)] · [[60:59](https://www.youtube.com/watch?v=b8MI-P_GClc&t=3659s)] · [[61:29](https://www.youtube.com/watch?v=b8MI-P_GClc&t=3689s)] · [[61:59](https://www.youtube.com/watch?v=b8MI-P_GClc&t=3719s)]

---

### What’s next (teaser) `[61:59]`

- **Part 3:** walk consumer read-flow steps again with edge doubts (broker slow/fail during fetch, assignors, etc.)
- **Part 4:** exception handling so the consumer is “foolproof”

He intentionally went slow — this JSON/header/mapping area is where teams burn time.

Timestamp: [[61:59](https://www.youtube.com/watch?v=b8MI-P_GClc&t=3719s)] · [[62:30](https://www.youtube.com/watch?v=b8MI-P_GClc&t=3750s)] · [[63:00](https://www.youtube.com/watch?v=b8MI-P_GClc&t=3780s)] · [[63:31](https://www.youtube.com/watch?v=b8MI-P_GClc&t=3811s)]

---

### Interview questions / gotchas he highlights
- One fetch request **per broker**, not per partition; responses merged into `ConsumerRecords`.
- One `@KafkaListener` = one consumer; topic list on one listener = multi-topic single consumer.
- `__TypeId__` is **not** guaranteed just because `add.type.headers=true` — verify (template type matters in his demos).
- Draw the JsonDeserializer tree: use.type.headers → TypeId → mapping → trusted packages → classpath.
- Mapping vs trusted packages: mapping preferred across producer/consumer package split; trusted packages are a security boundary.
- `use.type.headers=false` + one `default.type` + two typed listeners → second type fails; fix with **per-type ConsumerFactory** + `containerFactory`.
- Same-topic scale: `listener.concurrency` or multiple instances; subscribe vs assign.
- Producer without TypeId → dual factories / default types or manual String mapping.

---

### Quick revision
- Three patterns: 1→N topics, N→different topics, N→same topic.
- Poll: one FetchRequest per leader broker; merge; iterate.
- Manual multi-topic: StringDeserializer + ObjectMapper + topic `if`.
- Auto multi-topic: JsonDeserializer + TypeId + type.mapping; cast `record.value()`.
- Producer `KafkaTemplate<String,Object>` more reliably adds `__TypeId__` than `<String,Order>` (verify!).
- `use.type.headers=false` uses only `default.type`.
- Two listeners + headers false need two factories/containers.
- TypeId + mapping path recommended when headers exist.
- `spring.kafka.listener.concurrency=N` → N consumers for one listener.
- Exception handling / DLT and advanced poll configs come next.



---

<a id="lec-13"></a>

## 13. Kafka Consumer Exception Handling & Dead Letter Topic (DLT) | Complete Guide with Retries


[↑ Index](#index) · [Parts](#parts)


> **Video:** [Kafka Consumer Exception Handling & Dead Letter Topic (DLT) | Complete Guide with Retries](https://www.youtube.com/watch?v=b61vljmLVLY)

### What this lecture covers
- Two failure sites: **deserialization** vs **listener / business processing**
- **Poison pill**: one bad record → infinite poll loop (offset never advances)
- Demo reproducing deserialization poison pill; lag stuck; restart still loops
- Fix: `ErrorHandlingDeserializer` wrappers + `DefaultErrorHandler` (log + commit by default)
- Custom `DefaultErrorHandler`: **FixedBackOff** / **ExponentialBackOff** retries
- **Recoverer**: `DeadLetterPublishingRecoverer` → DLT; or lambda → DB / alert
- Internals: wrapper builds `DeserializationException` + `ConsumerRecord` (null field + raw bytes in headers) → retries → `accept(record, ex)` → publish to `{topic}-dlt`
- DLT key/value **serializer mismatch** when key vs value fails differently; override `createProducerRecord` to always publish **bytes**
- Processing-time exceptions: container already has default error handler (no deser wrapper needed); same retry + DLT pattern applies

Demo code reference: `code/EventDrivenArchitecture/kafka-consumer-service` (`ErrorHandlingDeserializer`, DLT topic bean, custom `DeadLetterPublishingRecoverer`, `DefaultErrorHandler`).

---

### Why this topic is interview-heavy `[0:00]`

Using Spring’s error handling is easy; understanding **internals** is hard because so much is abstracted. Goal: consumer never stuck forever, and failed events are retained for action.

**Two places exceptions happen:**

1. **During deserialization** (bytes → objects)
2. **While processing** the record in `@KafkaListener` (business logic)

High-level happy path (from slides):

```text
poll()
  → deserialize() each record     ← 1st place: key or value deser fails
  → invoke listener / process     ← 2nd place: business logic fails (e.g. NPE)
  → commit offset
```

```mermaid
flowchart TD
  P[poll] --> D[deserialize each record]
  D -->|OK| L[invoke @KafkaListener]
  D -->|fail| E1[DeserializationException path]
  L -->|OK| C[commit offset]
  L -->|fail| E2[Processing exception path]
```

Either of the middle steps can throw. Unhandled deserialization is especially dangerous (**poison pill**).

Timestamp: [[0:00](https://www.youtube.com/watch?v=b61vljmLVLY&t=0s)] · [[0:30](https://www.youtube.com/watch?v=b61vljmLVLY&t=30s)] · [[1:01](https://www.youtube.com/watch?v=b61vljmLVLY&t=61s)] · [[1:31](https://www.youtube.com/watch?v=b61vljmLVLY&t=91s)] · [[2:01](https://www.youtube.com/watch?v=b61vljmLVLY&t=121s)]

---

### Poison pill / infinite loop on deserialization failure `[2:32]`

**Poison pill** (interview term) = one **bad message** that can stall a consumer forever.

Scenario:

```text
Producer value = plain String "hello"
Consumer value deserializer = JsonDeserializer (expects JSON object)
→ deserialization exception
→ default behavior: log stack trace, poll again
→ same offset still "next to read" (never committed)
→ same bad record forever
→ stop & restart consumer → still polls same offset → still loops
```

Offset pointer never advances past the bad record because a successful process+commit never happens.

```mermaid
flowchart LR
  P[Poll offset N] --> D[Deserialize fails]
  D --> L[Log error]
  L --> P
```

Slide diagram (poison pill):

```text
Producer value=String ──► Broker (offset 2 = buggy)
                              ▲
Consumer expects JSON ── poll() fetches offset 2
         │
         ▼
DeserializationException → print stack → poll() again → Infinite Loop

Even stop+restart → still starts at offset 2 → same loop
```

Broker view: offsets 0–1 are valid JSON; offset 2 is a plain String. Consumer-group UI: next offset = 2, lag = 1 (yet to read).

Same framework error-handling approach is used for both deser and processing failures; only the **entry point** differs (wrapper around deserializer vs container catching listener exceptions).

Timestamp: [[2:32](https://www.youtube.com/watch?v=b61vljmLVLY&t=152s)] · [[3:04](https://www.youtube.com/watch?v=b61vljmLVLY&t=184s)] · [[3:34](https://www.youtube.com/watch?v=b61vljmLVLY&t=214s)] · [[4:04](https://www.youtube.com/watch?v=b61vljmLVLY&t=244s)] · [[4:34](https://www.youtube.com/watch?v=b61vljmLVLY&t=274s)] · [[5:07](https://www.youtube.com/watch?v=b61vljmLVLY&t=307s)]

---

### Demo: happy path then poison pill `[5:38]`

1. Producer: String key + JSON Order; consumer: String + JsonDeserializer; start both; publish order `01` → consumed.
2. Check `order-consumer-group`: one consumer owns all partitions; for P0, current offset advanced (e.g. next = 1 after consuming offset 0); log end offset matches.
3. Stop both. Change producer to send **String value** (not JSON). Restart. Publish `02` → consumer **spams** deserialization stack traces; consumer-group shows **lag=1** on that partition (e.g. P2); nothing committed.
4. Stop consumer, start again → **immediate** infinite loop again (next offset still the bad one). Log dump shows non-JSON payload.

Timestamp: [[5:38](https://www.youtube.com/watch?v=b61vljmLVLY&t=338s)] · [[6:08](https://www.youtube.com/watch?v=b61vljmLVLY&t=368s)] · [[6:39](https://www.youtube.com/watch?v=b61vljmLVLY&t=399s)] · [[7:09](https://www.youtube.com/watch?v=b61vljmLVLY&t=429s)] · [[7:40](https://www.youtube.com/watch?v=b61vljmLVLY&t=460s)] · [[8:12](https://www.youtube.com/watch?v=b61vljmLVLY&t=492s)] · [[8:42](https://www.youtube.com/watch?v=b61vljmLVLY&t=522s)] · [[9:12](https://www.youtube.com/watch?v=b61vljmLVLY&t=552s)] · [[9:43](https://www.youtube.com/watch?v=b61vljmLVLY&t=583s)] · [[10:13](https://www.youtube.com/watch?v=b61vljmLVLY&t=613s)] · [[10:44](https://www.youtube.com/watch?v=b61vljmLVLY&t=644s)] · [[11:16](https://www.youtube.com/watch?v=b61vljmLVLY&t=676s)] · [[11:47](https://www.youtube.com/watch?v=b61vljmLVLY&t=707s)]

---

### First fix: `ErrorHandlingDeserializer` wrapper + default error handler `[12:17]`

Put a **wrapper** around deserialization. On exception the wrapper catches and hands off to **`DefaultErrorHandler`**.

**Default** `DefaultErrorHandler` behavior (out of the box after wrapping) — slides call this out explicitly:

| Setting | Default |
|---|---|
| Retry | **0** (`FixedBackOff` maxAttempts = 0) — deser is treated as fatal; retrying the same bytes won’t help |
| DLT | **No** failure event stored |
| Action | Error **logging** only |
| Offset | **Commit** (skip the bad record) |

```text
deserialize → exception?
  No  → invoke listener → process
  Yes → ErrorHandler (0 retry, no DLT, log) → Commit offset
```

Configure in properties:

```properties
spring.kafka.consumer.key-deserializer=org.springframework.kafka.support.serializer.ErrorHandlingDeserializer
spring.kafka.consumer.value-deserializer=org.springframework.kafka.support.serializer.ErrorHandlingDeserializer

spring.kafka.consumer.properties.spring.deserializer.key.delegate.class=org.apache.kafka.common.serialization.StringDeserializer
spring.kafka.consumer.properties.spring.deserializer.value.delegate.class=org.springframework.kafka.support.serializer.JsonDeserializer
```

`ErrorHandlingDeserializer` is the wrapper; **delegate** classes are the real deserializers.

**Demo:** with lagged poison pill still in the topic, start consumer with wrappers → **no infinite loop**; stack logged once; lag goes to **0** (offset committed / skipped).

**Production caution:** log-and-skip alone **loses** the failed event from the main topic’s processing path. A customer/support case later may find nothing. Prefer: **DLT**, DB store, and/or alerts — don’t only skip.

Retries rarely help pure deserialization failures (payload shape wrong); more useful for transient errors (timeouts). Still he shows how to configure retries + recoverers next.

Timestamp: [[12:17](https://www.youtube.com/watch?v=b61vljmLVLY&t=737s)] · [[12:47](https://www.youtube.com/watch?v=b61vljmLVLY&t=767s)] · [[13:21](https://www.youtube.com/watch?v=b61vljmLVLY&t=801s)] · [[13:51](https://www.youtube.com/watch?v=b61vljmLVLY&t=831s)] · [[14:24](https://www.youtube.com/watch?v=b61vljmLVLY&t=864s)] · [[14:56](https://www.youtube.com/watch?v=b61vljmLVLY&t=896s)] · [[15:31](https://www.youtube.com/watch?v=b61vljmLVLY&t=931s)] · [[16:02](https://www.youtube.com/watch?v=b61vljmLVLY&t=962s)] · [[16:32](https://www.youtube.com/watch?v=b61vljmLVLY&t=992s)] · [[17:02](https://www.youtube.com/watch?v=b61vljmLVLY&t=1022s)] · [[17:34](https://www.youtube.com/watch?v=b61vljmLVLY&t=1054s)] · [[18:04](https://www.youtube.com/watch?v=b61vljmLVLY&t=1084s)] · [[18:35](https://www.youtube.com/watch?v=b61vljmLVLY&t=1115s)] · [[19:07](https://www.youtube.com/watch?v=b61vljmLVLY&t=1147s)] · [[19:40](https://www.youtube.com/watch?v=b61vljmLVLY&t=1180s)] · [[20:12](https://www.youtube.com/watch?v=b61vljmLVLY&t=1212s)]

---

### Custom `DefaultErrorHandler` + backoff / retries `[20:43]`

Default handler logs something like FixedBackOff with interval 0 and max attempts 0 (no retry).

Define your own `@Bean` of type `DefaultErrorHandler`:

**Fixed backoff** (wait fixed delay between retries):

```java
@Bean
public DefaultErrorHandler errorHandler() {
    // wait 1000 ms between attempts; max 2 retries
    return new DefaultErrorHandler(new FixedBackOff(1000L, 2));
}
```

Slide attempt sequence:

```text
Attempt1 (original): fail
  wait 1s
Attempt2 (Retry-1): fail
  wait 1s
Attempt3 (Retry-2): fail
  → give up → recoverer / commit depending on config
```

**Exponential backoff with max retries** (slides use Spring Kafka’s `ExponentialBackOffWithMaxRetries`):

```java
@Bean
public DefaultErrorHandler errorHandler() {
    ExponentialBackOffWithMaxRetries backOff = new ExponentialBackOffWithMaxRetries(5);
    backOff.setInitialInterval(1000L);
    backOff.setMultiplier(2.0);
    backOff.setMaxInterval(10000L);
    return new DefaultErrorHandler(backOff);
}
```

| Retry # | Wait |
|---|---|
| 1 | 1s |
| 2 | 2s |
| 3 | 4s |
| 4 | 8s |
| 5 | would be 16s → **capped at 10s** (`maxInterval`) |

Max retries = 5. After all retries exhausted, without a recoverer you still typically **log + commit** (skip). Next: attach a **recoverer**.

Timestamp: [[20:43](https://www.youtube.com/watch?v=b61vljmLVLY&t=1243s)] · [[21:13](https://www.youtube.com/watch?v=b61vljmLVLY&t=1273s)] · [[21:45](https://www.youtube.com/watch?v=b61vljmLVLY&t=1305s)] · [[22:16](https://www.youtube.com/watch?v=b61vljmLVLY&t=1336s)] · [[22:47](https://www.youtube.com/watch?v=b61vljmLVLY&t=1367s)] · [[23:18](https://www.youtube.com/watch?v=b61vljmLVLY&t=1398s)] · [[23:48](https://www.youtube.com/watch?v=b61vljmLVLY&t=1428s)] · [[24:18](https://www.youtube.com/watch?v=b61vljmLVLY&t=1458s)]

---

### Recoverer API: functional interface → DLT / DB / alert `[24:48]`

Hierarchy he walks:

```text
ConsumerRecordRecoverer  (functional: accept(...))
    ↑
ConsumerAwareRecordRecoverer  (record + exception)
    ↑
DeadLetterPublishingRecoverer  (framework impl → publish to DLT)
```

Because it’s a **functional interface**, you can pass a **lambda** for custom recover (DB insert, pager alert, etc.). Framework ships **DeadLetterPublishingRecoverer** for DLT.

Wire into error handler constructor that takes `(recoverer, backOff)`:

```java
@Bean
public DefaultErrorHandler errorHandler(DeadLetterPublishingRecoverer recoverer) {
    return new DefaultErrorHandler(recoverer, new FixedBackOff(1000L, 2L));
}
```

Timestamp: [[24:48](https://www.youtube.com/watch?v=b61vljmLVLY&t=1488s)] · [[25:19](https://www.youtube.com/watch?v=b61vljmLVLY&t=1519s)] · [[25:49](https://www.youtube.com/watch?v=b61vljmLVLY&t=1549s)] · [[26:20](https://www.youtube.com/watch?v=b61vljmLVLY&t=1580s)] · [[26:50](https://www.youtube.com/watch?v=b61vljmLVLY&t=1610s)] · [[27:22](https://www.youtube.com/watch?v=b61vljmLVLY&t=1642s)] · [[27:52](https://www.youtube.com/watch?v=b61vljmLVLY&t=1672s)] · [[28:25](https://www.youtube.com/watch?v=b61vljmLVLY&t=1705s)]

---

### DLT setup: topic naming + `DeadLetterPublishingRecoverer` bean `[28:55]`

1. **Create DLT topic ahead of time** (same pattern as producer topic beans):

```java
@Bean
public NewTopic orderDltEventsTopic() {
    return TopicBuilder.name("order-events-dlt").build();
}
```

**Naming convention:** failed record from topic `order-events` goes to **`order-events-dlt`** (`{originalTopic}-dlt`). `DeadLetterPublishingRecoverer` appends `-dlt` to the source topic name — that topic must exist.

2. Bean for recoverer — needs a **`KafkaTemplate`** to publish:

```java
@Bean
public DeadLetterPublishingRecoverer deadLetterPublishingRecoverer(
        KafkaTemplate<Object, Object> template) {
    return new DeadLetterPublishingRecoverer(template);
}
```

3. Hook recoverer + backoff into `DefaultErrorHandler` (as above).

Config surface from the app: ErrorHandlingDeserializer wrappers + these beans. Framework does the rest.

Timestamp: [[28:55](https://www.youtube.com/watch?v=b61vljmLVLY&t=1735s)] · [[29:25](https://www.youtube.com/watch?v=b61vljmLVLY&t=1765s)] · [[29:59](https://www.youtube.com/watch?v=b61vljmLVLY&t=1799s)] · [[30:31](https://www.youtube.com/watch?v=b61vljmLVLY&t=1831s)] · [[31:03](https://www.youtube.com/watch?v=b61vljmLVLY&t=1863s)] · [[31:33](https://www.youtube.com/watch?v=b61vljmLVLY&t=1893s)] · [[32:04](https://www.youtube.com/watch?v=b61vljmLVLY&t=1924s)] · [[32:37](https://www.youtube.com/watch?v=b61vljmLVLY&t=1957s)] · [[33:09](https://www.youtube.com/watch?v=b61vljmLVLY&t=1989s)]

---

### Deep dive: what the wrapper builds before recover `[33:40]`

On poll you have topic/partition + **raw key/value bytes**. Deserialization fails → wrapper:

1. Builds a **`DeserializationException`** (details / stack).
2. Builds a **`ConsumerRecord`** for recoverer:

| Failure | `record.key()` | `record.value()` | Headers (slide names) |
|---|---|---|---|
| Value deser fails | OK (e.g. `"O-111"`) | **null** | `springDeserializerExceptionValue` ← raw value bytes |
| Key deser fails | **null** | OK (Order object) | `springDeserializerExceptionKey` ← raw key bytes |
| Both fail | null | null | both headers with raw bytes |

> Note: Slides label headers `springDeserializerExceptionKey` / `springDeserializerExceptionValue`. In Spring Kafka source these are constants on `ErrorHandlingDeserializer` (often seen as `springDeserializerException.*` / related). Whichever of key/value/both failed, its **raw bytes** go in the matching header.

Then wrapper passes `(consumerRecord, exception)` into the error handler → retries → recoverer’s **`accept`**.

For DLT, `DeadLetterPublishingRecoverer.accept` eventually builds a **`ProducerRecord`**. Conceptual slide version:

```java
public void accept(ConsumerRecord<?, ?> record, Exception exception) {
    // raw bytes come from deser headers / DeserializationException
    byte[] rawKeyBytes   = /* springDeserializerExceptionKey */;
    byte[] rawValueBytes = /* springDeserializerExceptionValue */;

    ProducerRecord<Object, Object> dltRecord = new ProducerRecord<>(
        record.topic() + "-dlt",
        record.key()   != null ? record.key()   : rawKeyBytes,
        record.value() != null ? record.value() : rawValueBytes
    );
    kafkaTemplate.send(dltRecord);
}
```

- **Topic:** `consumerRecord.topic() + "-dlt"`
- **Key / value:** if the field is non-null use the object; else pull **raw bytes from the header**

He simplifies a large framework method into that mental model.

Timestamp: [[33:40](https://www.youtube.com/watch?v=b61vljmLVLY&t=2020s)] · [[34:11](https://www.youtube.com/watch?v=b61vljmLVLY&t=2051s)] · [[34:42](https://www.youtube.com/watch?v=b61vljmLVLY&t=2082s)] · [[35:14](https://www.youtube.com/watch?v=b61vljmLVLY&t=2114s)] · [[35:44](https://www.youtube.com/watch?v=b61vljmLVLY&t=2144s)] · [[36:17](https://www.youtube.com/watch?v=b61vljmLVLY&t=2177s)] · [[36:47](https://www.youtube.com/watch?v=b61vljmLVLY&t=2207s)] · [[37:17](https://www.youtube.com/watch?v=b61vljmLVLY&t=2237s)] · [[37:47](https://www.youtube.com/watch?v=b61vljmLVLY&t=2267s)] · [[38:18](https://www.youtube.com/watch?v=b61vljmLVLY&t=2298s)] · [[38:49](https://www.youtube.com/watch?v=b61vljmLVLY&t=2329s)] · [[39:21](https://www.youtube.com/watch?v=b61vljmLVLY&t=2361s)] · [[39:51](https://www.youtube.com/watch?v=b61vljmLVLY&t=2391s)] · [[40:22](https://www.youtube.com/watch?v=b61vljmLVLY&t=2422s)] · [[40:54](https://www.youtube.com/watch?v=b61vljmLVLY&t=2454s)] · [[41:24](https://www.youtube.com/watch?v=b61vljmLVLY&t=2484s)] · [[41:54](https://www.youtube.com/watch?v=b61vljmLVLY&t=2514s)] · [[42:25](https://www.youtube.com/watch?v=b61vljmLVLY&t=2545s)]

---

### Hidden gap: which **serializers** does DLT publish need? `[42:55]`

Publishing to DLT still needs key/value **serializers** on the producer side of the recoverer.

Problem: after a failure, key/value on the rebuilt record may be **either** a Java object **or** raw **bytes**, depending on which side failed.

| Use case | ProducerRecord key | ProducerRecord value | Serializers that work |
|---|---|---|---|
| Value deser failed | String (OK) | bytes from header | StringSerializer + **ByteArraySerializer** |
| Key deser failed | bytes from header | Order object | **ByteArraySerializer** + JsonSerializer |
| Both failed | bytes | bytes | ByteArray + ByteArray |

You cannot flip serializers per record with a static `application.properties` pair.

**Pragmatic architecture:**

- If keys are always **strings** → key deser failures are rare; value-failure case dominates → String + ByteArray for DLT producer often enough (first demo).
- If keys can be **objects** too → safest: **always publish key and value as bytes** to DLT.

**Override** `DeadLetterPublishingRecoverer.createProducerRecord` so non-null objects are converted to bytes (e.g. via `ObjectMapper`), and already-byte payloads pass through. Then configure:

```properties
spring.kafka.producer.key-serializer=org.apache.kafka.common.serialization.ByteArraySerializer
spring.kafka.producer.value-serializer=org.apache.kafka.common.serialization.ByteArraySerializer
```

Conceptual override (matches demo repo idea):

```java
@Bean
public DeadLetterPublishingRecoverer deadLetterPublishingRecoverer(
        KafkaTemplate<Object, Object> template, ObjectMapper objectMapper) {

    return new DeadLetterPublishingRecoverer(template) {
        @Override
        protected ProducerRecord<Object, Object> createProducerRecord(
                ConsumerRecord<?, ?> record, TopicPartition tp, Headers headers,
                byte[] key, byte[] value) {

            Object finalKey = (key != null) ? key : toBytes(record.key(), objectMapper);
            Object finalValue = (value != null) ? value : toBytes(record.value(), objectMapper);
            return new ProducerRecord<>(tp.topic(), tp.partition(), finalKey, finalValue, headers);
        }
    };
}
```

He notes interviewers rarely go this deep; teams that run Kafka hard hit it.

**Demo (value failure, String+ByteArray):** wrappers on; DLT topic present; publish buggy string → consumer doesn’t loop; record appears in `order-events-dlt` with payload + many headers (not only the two deser headers).

Timestamp: [[42:55](https://www.youtube.com/watch?v=b61vljmLVLY&t=2575s)] · [[43:26](https://www.youtube.com/watch?v=b61vljmLVLY&t=2606s)] · [[43:57](https://www.youtube.com/watch?v=b61vljmLVLY&t=2637s)] · [[44:27](https://www.youtube.com/watch?v=b61vljmLVLY&t=2667s)] · [[44:57](https://www.youtube.com/watch?v=b61vljmLVLY&t=2697s)] · [[45:27](https://www.youtube.com/watch?v=b61vljmLVLY&t=2727s)] · [[45:59](https://www.youtube.com/watch?v=b61vljmLVLY&t=2759s)] · [[46:31](https://www.youtube.com/watch?v=b61vljmLVLY&t=2791s)] · [[47:03](https://www.youtube.com/watch?v=b61vljmLVLY&t=2823s)] · [[47:36](https://www.youtube.com/watch?v=b61vljmLVLY&t=2856s)] · [[48:06](https://www.youtube.com/watch?v=b61vljmLVLY&t=2886s)] · [[48:36](https://www.youtube.com/watch?v=b61vljmLVLY&t=2916s)] · [[49:08](https://www.youtube.com/watch?v=b61vljmLVLY&t=2948s)] · [[49:39](https://www.youtube.com/watch?v=b61vljmLVLY&t=2979s)] · [[50:09](https://www.youtube.com/watch?v=b61vljmLVLY&t=3009s)] · [[50:42](https://www.youtube.com/watch?v=b61vljmLVLY&t=3042s)] · [[51:14](https://www.youtube.com/watch?v=b61vljmLVLY&t=3074s)] · [[51:46](https://www.youtube.com/watch?v=b61vljmLVLY&t=3106s)] · [[52:16](https://www.youtube.com/watch?v=b61vljmLVLY&t=3136s)] · [[52:48](https://www.youtube.com/watch?v=b61vljmLVLY&t=3168s)] · [[53:19](https://www.youtube.com/watch?v=b61vljmLVLY&t=3199s)] · [[53:49](https://www.youtube.com/watch?v=b61vljmLVLY&t=3229s)] · [[54:22](https://www.youtube.com/watch?v=b61vljmLVLY&t=3262s)]

---

### Custom recoverer: DB or alert (lambda) `[54:53]`

Only built-in recoverer impl is DLT-oriented. For DB/alert, implement via lambda on the functional interface:

```java
@Bean
public DefaultErrorHandler errorHandler() {
    ConsumerRecordRecoverer recoverer = (record, exception) -> {
        // save to DB, send alert, etc.
        System.out.println("Failed record: " + record);
        // exception details available
    };
    return new DefaultErrorHandler(recoverer, new FixedBackOff(1000L, 2L));
}
```

Same `(record, exception)` that DLT recoverer receives.

Timestamp: [[54:53](https://www.youtube.com/watch?v=b61vljmLVLY&t=3293s)] · [[55:23](https://www.youtube.com/watch?v=b61vljmLVLY&t=3323s)] · [[55:54](https://www.youtube.com/watch?v=b61vljmLVLY&t=3354s)]

---

### Exception during processing (`@KafkaListener`) `[56:24]`

After successful deserialization, business code may throw (e.g. NPE).

Unlike deserialization, you **do not** need `ErrorHandlingDeserializer` for this path — the **listener container already has a default error handler** that catches listener exceptions, **logs**, and **commits** (skip). So you **do not** get the poison-pill infinite loop by default for processing failures.

```text
Producer → Broker → poll() → deserialize OK → process record → NPE
                                              ↓
                         DefaultErrorHandler: log + commit offset
```

Slide note:
- Deser failures → you **must** wrap with `ErrorHandlingDeserializer` so the container’s error handler sees them
- Processing failures → default error handler is already wired

Downside: default still **skips** without DLT. Solution is the **same** as deser: custom `DefaultErrorHandler` bean with retries + `DeadLetterPublishingRecoverer` (or custom recoverer). One error-handler setup covers **both** failure sites when deser wrappers are also in place.

```text
Deserialization path: need ErrorHandlingDeserializer so failures become container-visible
Processing path:      DefaultErrorHandler already present
Both:                 customize DefaultErrorHandler (backoff + recoverer)
```

He closes: try it; ask in comments if stuck.

Timestamp: [[56:24](https://www.youtube.com/watch?v=b61vljmLVLY&t=3384s)] · [[56:54](https://www.youtube.com/watch?v=b61vljmLVLY&t=3414s)] · [[57:24](https://www.youtube.com/watch?v=b61vljmLVLY&t=3444s)] · [[57:54](https://www.youtube.com/watch?v=b61vljmLVLY&t=3474s)] · [[58:24](https://www.youtube.com/watch?v=b61vljmLVLY&t=3504s)]

---

### Interview questions / gotchas he highlights
- Define **poison pill** and why offset never advances without handling.
- Two exception sites: deser vs processing; only deser needs `ErrorHandlingDeserializer` wrapper to avoid silent stuck loops.
- Default error handler after wrap: **0 retries, no DLT, log + commit** — bad for production alone.
- Always retain failed events (DLT / DB / alert), not only skip.
- DLT topic name: `{source}-dlt`; create topic first; recoverer needs `KafkaTemplate`.
- Internals: failed field null + raw bytes in headers; recoverer rebuilds `ProducerRecord`.
- Serializer mismatch for DLT when key vs value failure differ; prefer always-bytes publish if keys aren’t simple strings.
- Processing exceptions don’t infinite-loop by default; still customize handler for DLT/retries.
- Retries help transient errors more than bad JSON shape.

---

### Quick revision
- Poison pill = bad record → poll forever without commit.
- Wrap key/value with `ErrorHandlingDeserializer` + delegate classes.
- Customize `DefaultErrorHandler` with Fixed/Exponential backoff.
- Attach `DeadLetterPublishingRecoverer` or a lambda recoverer.
- Pre-create `{topic}-dlt`; pass `KafkaTemplate` into recoverer.
- Wrapper builds exception + ConsumerRecord (null + header bytes) for recover.
- DLT publish serializers: plan for bytes vs objects; override to always bytes if needed.
- Processing failures: default handler already skips; same bean for DLT/retries.
- Don’t rely on log-and-skip in production.
- Demo repo already wires ErrorHandlingDeserializer + DLT + FixedBackOff(1000, 2).



---

<a id="lec-14"></a>

## 14. Kafka Consumer Advanced Configurations and Properties (Edge Cases) | Part-3


[↑ Index](#index) · [Parts](#parts)


> **Video:** [Kafka Consumer Advanced Configurations and Properties (Edge Cases) | Part-3](https://www.youtube.com/watch?v=Jwgh9h44h7s)

### What this lecture covers
- Walk of the **consumer read-flow steps** with interview doubts and configs at each step
- Can a consumer join **more than one group**? (No)
- Metadata refresh: **periodic** (`metadata.max.age.ms`) vs **on-demand** (not-leader)
- Partition assignors: **Range** (default), **RoundRobin**, **Sticky**, **CooperativeSticky** (eager vs cooperative rebalance)
- No committed offset → `auto.offset.reset`: **latest** / **earliest** / **none**
- Fetch / poll sizing: `poll-timeout`, `max.partition.fetch.bytes`, `fetch.max.bytes`, `fetch.min.bytes`, `fetch.max.wait.ms`, `max.poll.records`, consumer **buffer**, `idle-between-polls`
- Liveness: `heartbeat.interval.ms` + `session.timeout.ms`; stuck processing: `max.poll.interval.ms`
- Offset commit: auto-commit vs ack-modes (**BATCH**, RECORD, TIME, COUNT, MANUAL, MANUAL_IMMEDIATE)
- Closes the Kafka **consumer** chapter; next series topic: **transactions**

---

### Framing: last consumer video — step-by-step doubts `[0:00]`

Last video of the Kafka **consumer** track (after cluster + producer + consumer). He re-walks the ~12–13 step consumer read flow, pausing on each step for configs and interview Qs. He moves fast on steps already covered in Parts 1–2; focus is **doubts**.

Timestamp: [[0:00](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=0s)] · [[0:31](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=31s)]

---

### Step 1 — Join group: can one consumer join multiple groups? `[0:31]`

**Q:** Can a consumer join more than one group?
**A:** **No.** One consumer joins **exactly one** group (`group.id`).

Timestamp: [[0:31](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=31s)] · [[1:02](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=62s)]

---

### Step 2 — Find `__consumer_offsets` partition `[1:02]`

Hash group id → partition of `__consumer_offsets` (e.g. `hash(groupId) % 50 = 23`). That partition stores this group’s offset/commit info. No special interview twist he adds here beyond the architecture already taught.

Timestamp: [[1:02](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=62s)] · [[1:32](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=92s)]

---

### Step 3 — Metadata: how often refreshed? `[1:32]`

Consumer needs to know which broker leads `__consumer_offsets` partition 23 (and data partitions). First time: bootstrap servers → metadata.

**Q:** How frequently is metadata refreshed?

Two mechanisms:

| Mode | Behavior | Config |
|---|---|---|
| **Periodic** | Refresh on a timer | `spring.kafka.consumer.properties.metadata.max.age.ms` — default **300000** (5 minutes) |
| **On-demand** | Immediate refresh when metadata is wrong | e.g. Fetch to a broker that replies “I’m **not the leader**” for that partition |

```properties
spring.kafka.consumer.properties.metadata.max.age.ms=300000
```

Lower if you need fresher topology after frequent leadership changes (tradeoff: more metadata traffic).

Timestamp: [[1:32](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=92s)] · [[2:03](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=123s)] · [[2:34](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=154s)] · [[3:04](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=184s)] · [[3:34](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=214s)]

---

### Step 4 — Group coordinator JoinGroup `[3:34]`

From metadata: leader of `__consumer_offsets` P23 = **group coordinator**. Consumer: “join this group; I subscribe to these topics.”

Doubts about multi-topic / multi-consumer membership were covered in **Part 2** — he points there rather than re-deriving.

Timestamp: [[3:34](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=214s)] · [[4:05](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=245s)] · [[4:36](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=276s)]

---

### Step 5 — Partition assignment strategies `[4:36]`

Coordinator assigns topic partitions to consumers in the group.

```properties
spring.kafka.consumer.properties.partition.assignment.strategy=...
```

Four important assignors:

#### Range (default)

Sort consumers (e.g. alphabetically) and partitions (numeric). Give each consumer a **contiguous range**.

Example: C1,C2,C3 and P0–P5 → `6/3=2` each:

| Consumer | Partitions |
|---|---|
| C1 | P0, P1 |
| C2 | P2, P3 |
| C3 | P4, P5 |

#### Round robin

Walk partitions; hand one to each consumer in turn: P0→C1, P1→C2, P2→C3, P3→C1, …

#### Sticky (important on rebalance)

Initial assignment similar to round robin:

```text
C1: P0, P3
C2: P1, P4
C3: P2, P5
```

On rebalance (member join/leave), **minimize movement**: keep existing consumer↔partition bindings where possible; only redistribute partitions of the failed/new member. Still aims for even distribution.

Contrast with Range/RoundRobin on C3 crash:

```text
Eager Range/RR:
  Every survivor DROPS all partitions (stop reading)
  Full recalculation from scratch
  e.g. C1: P0,P2,P4  C2: P1,P3,P5
  Problem: earlier C1 had P0,P3 → now loses P3, gains P2,P4
  → cache clear for P3 + rebuild offset/state for P2,P4

Sticky after C3 crash:
  C1: P0,P3 (+ maybe one of C3’s)   keep stickiness
  C2: P1,P4 (+ rest of C3’s)
  Only C3’s partitions redistributed
```

**Range / RoundRobin / Sticky** are all **eager** rebalancers: on rebalance, consumers **stop reading** until new assignment lands.

#### Cooperative sticky (recommended in his words)

Like sticky on **stickiness**, but uses **cooperative** rebalance protocol vs **eager**.

| | Eager (Range, RR, Sticky) | Cooperative sticky |
|---|---|---|
| During rebalance | Consumers **stop reading** all partitions until reassignment completes | Step 1: algorithm decides which old partitions still stick → consumers **keep reading** those |
| Moving partitions | Everything paused | Only partitions being **revoked/reassigned** pause; Step 2 updates those |
| Lag impact | More stop-the-world | Less lag during rebalance |

Example C3 crash with P0–P5: C1 keeps reading sticky partitions; only revoked/reassigned partitions pause.

**Recommendation he states:** Cooperative sticky preferred; Range remains default.

> Note: In modern Kafka clients, `CooperativeStickyAssignor` is commonly recommended; exact default can depend on client version — verify for your Spring Kafka / kafka-clients version.

Class names typically:

```text
org.apache.kafka.clients.consumer.RangeAssignor
org.apache.kafka.clients.consumer.RoundRobinAssignor
org.apache.kafka.clients.consumer.StickyAssignor
org.apache.kafka.clients.consumer.CooperativeStickyAssignor
```

Timestamp: [[4:36](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=276s)] · [[5:06](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=306s)] · [[5:36](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=336s)] · [[6:06](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=366s)] · [[6:38](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=398s)] · [[7:11](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=431s)] · [[7:42](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=462s)] · [[8:12](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=492s)] · [[8:42](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=522s)] · [[9:12](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=552s)] · [[9:43](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=583s)] · [[10:15](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=615s)] · [[10:46](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=646s)] · [[11:17](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=677s)] · [[11:48](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=708s)] · [[12:20](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=740s)] · [[12:50](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=770s)] · [[13:20](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=800s)] · [[13:53](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=833s)]

---

### Steps 6–7 — Committed offset missing: `auto.offset.reset` `[14:25]`

After assignment (e.g. `order-events` P0), consumer asks coordinator for the last committed offset.

```text
Offset present in __consumer_offsets?
  Yes → return it (e.g. start at 23)
  No  → follow auto.offset.reset
```

```properties
spring.kafka.consumer.auto-offset-reset=latest   # default
# earliest | none
```

| Value | Meaning when no committed offset |
|---|---|
| **latest** (default) | Read only **new** records after assignment; skip existing log data (e.g. ignore 500 already-written offsets) |
| **earliest** | Start from earliest **still available** offset in the log (**after cleanup** / retention — not necessarily absolute historic zero forever) |
| **none** | Throw if no offset info present |

Choose based on business need (don’t silently skip backlog vs don’t replay old noise vs fail fast).

Timestamp: [[14:25](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=865s)] · [[14:57](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=897s)] · [[15:29](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=929s)] · [[16:00](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=960s)] · [[16:32](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=992s)] · [[17:03](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=1023s)] · [[17:34](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=1054s)]

---

### Steps 8–9 — Fetch: wait time, batch size, buffer `[17:34]`

Consumer is effectively **single-threaded** for processing records one-by-one in the classic model. Poll sends **one FetchRequest per broker** covering all assigned partitions that broker leads (Part 2).

#### How long does the client wait on poll?

```properties
spring.kafka.listener.poll-timeout=5000
```

After timeout, proceed with whatever records arrived (e.g. if one broker was slow). Consumer is **single-threaded** in the classic loop — process records one by one.

Slide poll loop + per-broker fetch:

```text
while (true) {
  ConsumerRecords records = consumer.poll(timeout);  // one FetchRequest PER broker
  for (ConsumerRecord record : records) { /* business */ }
}

C1 ──FetchRequest(P0,P2)──► Broker1 ──FetchResponse──► merge
  └──FetchRequest(P1)────► Broker2 ──FetchResponse──► into ConsumerRecords
```

FetchRequest shape (multi-topic ok in one request):

```text
Topic: order-events
  ○ Partition P0 · Offset X
  ○ Partition P2 · Offset Y
```

#### How much data in one fetch?

Network thinks in **bytes**, not “number of events.”

| Property | Role | Default he quotes |
|---|---|---|
| `max.partition.fetch.bytes` | Max bytes **per partition** in a fetch | **1048576** (~1 MB) |
| `fetch.max.bytes` | Max bytes in the **combined** response from one broker | **52428800** (~52 MB) |
| `fetch.min.bytes` | Broker waits until at least this much data (or wait expires) | **1** (send ASAP) |
| `fetch.max.wait.ms` | Max broker wait to accumulate min bytes | **500** ms |

```text
FetchRequest: Topic A P0+P1, Topic B P1
  each partition ≤ max.partition.fetch.bytes (1 MB)
  combined total ≤ fetch.max.bytes (52 MB)

Broker responds when:
  Condition1: accumulated data ≥ fetch.min.bytes  → send
  Condition2: fetch.max.wait.ms (500ms) elapsed   → send whatever you have
```

If `fetch.min.bytes=30` but only 5 bytes available → wait up to `fetch.max.wait.ms` then send anyway.

#### `max.poll.records` + internal buffer

Broker might return a large byte payload containing e.g. **2000** records (~50 MB). Client does **not** hand all to the listener at once:

```properties
spring.kafka.consumer.max-poll-records=500
```

- Excess records sit in the consumer’s **internal buffer**.
- Each `poll()` returns up to `max.poll.records` from the buffer first.
- Next poll prefers buffer — **no new network fetch** until buffer drained.

```text
Broker returns 2000 records → buffer
poll → take 500 → process → commit
poll → take next 500 from buffer (no broker call)
...
```

#### Idle between polls

```properties
spring.kafka.listener.idle-between-polls=0
```

Default **0**: as soon as work + commit finish, poll again. Non-zero adds delay (ms) between polls — only if business needs it; watch **lag**.

Timestamp: [[17:34](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=1054s)] · [[18:05](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=1085s)] · [[18:36](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=1116s)] · [[19:07](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=1147s)] · [[19:38](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=1178s)] · [[20:09](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=1209s)] · [[20:39](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=1239s)] · [[21:10](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=1270s)] · [[21:41](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=1301s)] · [[22:11](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=1331s)] · [[22:42](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=1362s)] · [[23:13](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=1393s)] · [[23:43](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=1423s)] · [[24:13](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=1453s)] · [[24:44](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=1484s)] · [[25:14](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=1514s)] · [[25:46](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=1546s)] · [[26:17](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=1577s)] · [[26:47](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=1607s)] · [[27:17](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=1637s)]

---

### Liveness vs stuck processing `[27:48]`

**Q:** How does the broker/coordinator know the consumer is alive vs crashed vs stuck in processing?

#### Heartbeat pair (used together)

| Property | Who | Meaning | Example he uses |
|---|---|---|---|
| `heartbeat.interval.ms` | Consumer background thread | Send “I’m alive” to group coordinator | every **3 s** |
| `session.timeout.ms` | Group coordinator | How long to wait without heartbeat before declaring dead | **45 s** (must be **>** heartbeat interval) |

```properties
spring.kafka.consumer.properties.heartbeat.interval.ms=3000
spring.kafka.consumer.properties.session.timeout.ms=45000
spring.kafka.consumer.properties.max.poll.interval.ms=300000
```

Missed pulses can be transient — hence session timeout higher than interval. After session timeout with no heartbeat → assume crash → **rebalance**.

#### Max poll interval (stuck while processing)

Heartbeats can still succeed while the app thread is stuck in a long/infinite process and **never polls again**.

```properties
spring.kafka.consumer.properties.max.poll.interval.ms=300000
```

Default he cites: coordinator expects a **poll at least every 5 minutes**. If no poll within that window → treat as stuck → **rebalance** (even if heartbeats were OK).

```text
Heartbeat OK  ≠  making progress
Need both: session/heartbeat for process liveness, max.poll.interval for poll progress
```

Timestamp: [[27:48](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=1668s)] · [[28:19](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=1699s)] · [[28:50](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=1730s)] · [[29:21](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=1761s)] · [[29:51](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=1791s)] · [[30:22](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=1822s)]

---

### Step 10 — Processing exceptions `[30:22]`

Deserialization / processing exceptions → covered in the **exception handling / DLT** lecture. He only points back.

Timestamp: [[30:22](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=1822s)] · [[30:52](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=1852s)]

---

### Step 11 — Offset commit strategies `[30:52]`

#### Auto-commit

```properties
spring.kafka.consumer.enable-auto-commit=true
spring.kafka.consumer.auto-commit-interval=5000
# maps to auto.commit.interval.ms
```

On poll path: if auto-commit enabled and interval elapsed → commit offsets for fetched positions (risk if processing not finished — Part 1).

#### Manual / container ack modes

Disable auto-commit; control via Spring:

```properties
spring.kafka.consumer.enable-auto-commit=false
spring.kafka.listener.ack-mode=BATCH
```

| `ack-mode` | Behavior | Slide caveat |
|---|---|---|
| **BATCH** (default when managing commits this way) | After **all records from one poll** processed → one commit | If the **last** record in the batch fails, the **entire batch** may be retried |
| **RECORD** | Commit after **each** record | More commit overhead |
| **TIME** | Commit every `ack-time` ms (e.g. 5000) | — |
| **COUNT** | Commit every `ack-count` records (e.g. 10) | — |
| **COUNT_TIME** | Whichever of count/time hits first | — |
| **MANUAL** | Listener calls `Acknowledgment.acknowledge()` | Internally still waits until the **poll batch finishes** → one commit request (not 500 network commits for 500 acks) |
| **MANUAL_IMMEDIATE** | Same API | Each `acknowledge()` sends a commit request **immediately** |

Manual listener shape:

```java
@KafkaListener(topics = "order-events")
public void consume(Order order, Acknowledgment ack) {
    // business logic
    ack.acknowledge();
}
```

His practical advice: unless you have a **specific** reason, don’t over-tinker — **BATCH** (plus sensible `max.poll.records`, e.g. 50–100) is usually enough. Project-dependent.

Related props (from Part 1 slides / this talk): `spring.kafka.listener.ack-count`, `spring.kafka.listener.ack-time` (default often 5000 ms).

Timestamp: [[30:52](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=1852s)] · [[31:22](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=1882s)] · [[31:52](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=1912s)] · [[32:23](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=1943s)] · [[32:53](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=1973s)] · [[33:23](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=2003s)] · [[33:54](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=2034s)] · [[34:24](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=2064s)] · [[34:55](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=2095s)] · [[35:26](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=2126s)]

---

### Closing — consumer chapter done; next = transactions `[35:26]`

With cluster, producer, and consumer (setup + multi patterns + exceptions + advanced configs) complete, next topic is **Kafka transactions** (producer/consumer EOS path in later playlist videos).

Timestamp: [[35:26](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=2126s)] · [[35:58](https://www.youtube.com/watch?v=Jwgh9h44h7s&t=2158s)]

---

### Config cheat sheet (as taught)

```properties
# metadata
spring.kafka.consumer.properties.metadata.max.age.ms=300000

# assignor
spring.kafka.consumer.properties.partition.assignment.strategy=\
  org.apache.kafka.clients.consumer.CooperativeStickyAssignor

# first offset when none committed
spring.kafka.consumer.auto-offset-reset=latest

# poll / fetch
spring.kafka.listener.poll-timeout=5000
spring.kafka.consumer.properties.max.partition.fetch.bytes=1048576
spring.kafka.consumer.properties.fetch.max.bytes=52428800
spring.kafka.consumer.properties.fetch.min.bytes=1
spring.kafka.consumer.properties.fetch.max.wait.ms=500
spring.kafka.consumer.max-poll-records=500
spring.kafka.listener.idle-between-polls=0

# liveness / stuck
spring.kafka.consumer.properties.heartbeat.interval.ms=3000
spring.kafka.consumer.properties.session.timeout.ms=45000
spring.kafka.consumer.properties.max.poll.interval.ms=300000

# commits
spring.kafka.consumer.enable-auto-commit=false
spring.kafka.listener.ack-mode=BATCH
```

(Exact Spring Boot property aliases vary slightly — prefer Boot docs for your version; Kafka client names above match what he teaches.)

---

### Interview questions / gotchas he highlights
- One consumer ↔ one group only.
- Metadata: 5 min max age + on-demand refresh when not-leader.
- Compare Range / RoundRobin / Sticky / CooperativeSticky; eager vs cooperative rebalance; why sticky reduces thrash.
- `auto.offset.reset` latest vs earliest (after cleanup) vs none.
- Fetch is byte-oriented: per-partition max, response max, min bytes + max wait.
- `max.poll.records` slices an internal buffer; subsequent polls may skip the network.
- Heartbeat ≠ poll progress; explain `session.timeout` vs `max.poll.interval`.
- Ack modes: BATCH vs RECORD vs MANUAL vs MANUAL_IMMEDIATE; prefer BATCH unless needed.
- Auto-commit interval risk (ties back to Part 1).

---

### Quick revision
- Consumer chapter closes with per-step configs on the read flow.
- No multi-group membership for one consumer.
- Refresh metadata periodically or when leadership info is wrong.
- Prefer CooperativeSticky for less rebalance lag; Range is default.
- Sticky keeps partitions attached; Range/RR drop-all then full recalculate.
- No offset → latest/earliest/none.
- Cap fetch per partition and per broker response; broker waits on min bytes/max wait.
- Buffer + `max.poll.records`; idle-between-polls default 0.
- Heartbeat/session for crash; max.poll.interval for stuck processing.
- Disable auto-commit; BATCH ack-mode is the usual sweet spot; transactions next.



<a id="part-d"></a>

# Part D — Transactions, Schema Registry & Outbox

[↑ Index](#index) · [Parts](#parts)

---

<a id="lec-15"></a>

## 15. Kafka Producer Transaction Handling | Coordinator, Epoch, PID, Zombie Fencing & 2PC


[↑ Index](#index) · [Parts](#parts)


> **Video:** [Kafka Producer Transaction Handling | Coordinator, Epoch, PID, Zombie Fencing & 2PC](https://www.youtube.com/watch?v=3IR7JSag5JY)

### What this lecture covers
- Three problems transactions solve: **idempotency restart gap**, **partial writes**, **read–process–write duplicates**
- Stable **`transactional.id`** / `transaction-id-prefix` (per instance; never random UUID)
- **Transaction coordinator** via internal topic `__transaction_state` (50 partitions)
- **InitProducerId**: PID + **epoch**, state machine, partitions-involved, timeout
- **Zombie fencing** with PID + epoch and `ProducerFencedException`
- **Begin / AddPartitionsToTxn / produce** then **2PC**: PREPARE_COMMIT → COMMIT (and abort path)
- Spring: `executeInTransaction` + **`.join()`** on every send; demo of commit vs abort control records

---

### Why this lecture matters `[0:00]`

Kafka transactions are a high-frequency interview topic and a critical production feature. He frames the lecture as covering the full producer-side path end-to-end (consumer side is the next video).

Timestamp: [[0:00](https://www.youtube.com/watch?v=3IR7JSag5JY&t=0s)]

---

### Problem 1: Idempotency does not survive producer restart `[0:31]`

From the idempotency lecture: **PID + sequence numbers** prevent duplicates and preserve per-partition order *within a producer session*.

Gap:
- On restart the producer asks again for a unique PID
- Under plain idempotency, the **controller does not persist** a producer ↔ PID mapping
- A **new PID** is issued → retries of previously written batches look like new writes → **duplicates possible** after crash/missed ACK

Transactions fix this by persisting the mapping under a stable **transaction id** (covered below).

Timestamp: [[0:31](https://www.youtube.com/watch?v=3IR7JSag5JY&t=31s)] · [[1:01](https://www.youtube.com/watch?v=3IR7JSag5JY&t=61s)] · [[1:32](https://www.youtube.com/watch?v=3IR7JSag5JY&t=92s)]

---

### Problem 2: Partial writes across topics `[1:32]`

When several related events must be atomic (order + payment + inventory), separate `send` calls can partially succeed:

```java
kafkaTemplate.send("order-events", order);      // success
kafkaTemplate.send("payment-events", payment);  // success
kafkaTemplate.send("inventory-events", stock);  // fails (broker/network)
```

Outcome:
- Order and payment exist in Kafka
- Inventory event missing
- Downstream sees **inconsistent state** (e.g. payment made, stock not reserved)

This is a **producer-side** atomicity problem across partitions/topics.

Timestamp: [[1:32](https://www.youtube.com/watch?v=3IR7JSag5JY&t=92s)] · [[2:03](https://www.youtube.com/watch?v=3IR7JSag5JY&t=123s)] · [[2:34](https://www.youtube.com/watch?v=3IR7JSag5JY&t=154s)] · [[3:05](https://www.youtube.com/watch?v=3IR7JSag5JY&t=185s)]

---

### Problem 3: Duplicate processing (read–process–write) — consumer side `[3:05]`

Classic consume-transform-produce failure:

```mermaid
sequenceDiagram
  participant C as Consumer
  participant B as Broker
  C->>B: poll()
  B-->>C: record offset 50
  C->>C: process
  C->>B: produce to another topic
  C-xB: offset commit FAILS
  C->>B: poll() again
  B-->>C: same offset 50
  Note over C: duplicate process + duplicate publish
```

Write to another topic and offset commit are **separate steps**. If commit is lost, the same record is processed and published again. Transactions (consumer + producer together — next lecture / EOS) address the Kafka-internal half of this.

Timestamp: [[3:05](https://www.youtube.com/watch?v=3IR7JSag5JY&t=185s)] · [[3:37](https://www.youtube.com/watch?v=3IR7JSag5JY&t=217s)] · [[4:08](https://www.youtube.com/watch?v=3IR7JSag5JY&t=248s)] · [[4:39](https://www.youtube.com/watch?v=3IR7JSag5JY&t=279s)]

---

### Solution overview: Kafka transactions `[5:10]`

Transactions address the three problems above. He stresses internals matter in industry interviews and production debugging.

**Producer-side steps in this lecture:**
1. Assign **transaction id**
2. Find **transaction coordinator**
3. Get **PID + epoch** (InitProducerId)
4. Begin transaction and send events
5. Two-phase **commit / abort**

Timestamp: [[5:10](https://www.youtube.com/watch?v=3IR7JSag5JY&t=310s)]

---

### Step 1: Transaction ID — unique, stable, per instance `[5:10]`

Rules:
1. Each producer assigns itself a **unique transactional id**
2. If the app has **multiple instances**, each instance needs a **different** id
3. The id must be **stable across restarts** (must not change when the process restarts)

Why different per instance? Deferred explanation: **zombie fencing** (later in the lecture).

Spring Boot:

```properties
# Single instance — Spring appends a suffix (often 0)
spring.kafka.producer.transaction-id-prefix=order-serv-

# Multi-instance: Kubernetes HOSTNAME is stable per pod
spring.kafka.producer.transaction-id-prefix=order-serv-${HOSTNAME}-

# Or distinct ports per instance
spring.kafka.producer.transaction-id-prefix=order-serv-${server.port}-

# NEVER do this — new id every restart breaks guarantees
# spring.kafka.producer.transaction-id-prefix=order-serv-${random.uuid}-
```

If the transactional id changes on restart, previous mappings in `__transaction_state` are orphaned — you reintroduce the same class of problem as “new PID on every restart.”

Timestamp: [[5:10](https://www.youtube.com/watch?v=3IR7JSag5JY&t=310s)] · [[5:43](https://www.youtube.com/watch?v=3IR7JSag5JY&t=343s)] · [[6:16](https://www.youtube.com/watch?v=3IR7JSag5JY&t=376s)] · [[7:19](https://www.youtube.com/watch?v=3IR7JSag5JY&t=439s)] · [[7:49](https://www.youtube.com/watch?v=3IR7JSag5JY&t=469s)] · [[8:21](https://www.youtube.com/watch?v=3IR7JSag5JY&t=501s)] · [[8:52](https://www.youtube.com/watch?v=3IR7JSag5JY&t=532s)] · [[9:22](https://www.youtube.com/watch?v=3IR7JSag5JY&t=562s)] · [[10:24](https://www.youtube.com/watch?v=3IR7JSag5JY&t=624s)]

---

### Step 2: Find the transaction coordinator `[10:55]`

Analogy: similar idea to a **consumer group coordinator**, but for transactions.

Internal topic: **`__transaction_state`**
- Holds all transaction-related metadata — “brain of transactions”
- Default **50 partitions**, leaders spread across brokers
- A given producer’s txn metadata always lands in **one** partition:
  `hash(transactional.id) % 50`

Example:
- Txn id = `order-serv-0`
- `hash("order-serv-0") % 50 = 23`
- Leader of `__transaction_state` partition 23 = Broker-2
  → **Broker-2 is that producer’s transaction coordinator**

Discovery (once):
1. Producer sends **FindCoordinator** (type = transaction, key = txn id) to **any** broker
2. That broker computes partition, looks up leader
3. Returns coordinator address to the producer

```mermaid
sequenceDiagram
  participant P as Producer txn-id order-serv-0
  participant B as Any broker
  participant TC as Txn coordinator Broker-2
  P->>B: FindCoordinator(Type=Transaction, Key=order-serv-0)
  B->>B: hash % 50 = 23; leader of P23 = Broker-2
  B-->>P: Coordinator = Broker-2
  Note over P,TC: Later txn RPCs go to Broker-2
```

Different producers can have different coordinators (different hash → different partition leaders).

Timestamp: [[10:55](https://www.youtube.com/watch?v=3IR7JSag5JY&t=655s)] · [[11:26](https://www.youtube.com/watch?v=3IR7JSag5JY&t=686s)] · [[11:57](https://www.youtube.com/watch?v=3IR7JSag5JY&t=717s)] · [[12:27](https://www.youtube.com/watch?v=3IR7JSag5JY&t=747s)] · [[12:57](https://www.youtube.com/watch?v=3IR7JSag5JY&t=777s)] · [[13:27](https://www.youtube.com/watch?v=3IR7JSag5JY&t=807s)] · [[14:28](https://www.youtube.com/watch?v=3IR7JSag5JY&t=868s)] · [[15:30](https://www.youtube.com/watch?v=3IR7JSag5JY&t=930s)] · [[17:33](https://www.youtube.com/watch?v=3IR7JSag5JY&t=1053s)] · [[18:03](https://www.youtube.com/watch?v=3IR7JSag5JY&t=1083s)]

> Note: Partition count of `__transaction_state` is configurable via `transaction.state.log.num.partitions` (default 50). KRaft clusters still use this topic; there is no separate “ZooKeeper txn store.”

---

### Step 3: Get Producer ID and epoch (InitProducerId) `[19:03]`

Enabling transactions **also enables idempotency** — you do not need a separate `enable.idempotence=true` for the idempotent path to turn on (though he shows setting it explicitly later for clarity). Idempotency still needs a **PID**; transactions need safe retries without duplicates.

**InitProducerId** (once per producer lifetime / after restart):
1. Producer → transaction coordinator: InitProducerId with transactional id
2. Coordinator writes into its `__transaction_state` partition:

| Field | Meaning |
|---|---|
| Transaction id | Stable id from the app |
| **PID** | Unique producer id |
| **Epoch** | Version / generation (0, 1, 2, …) |
| **State** | EMPTY → ONGOING → PREPARE_* → COMMIT/ABORT |
| **Partitions involved** | Topic-partitions touched in current txn |
| **Timeout** | Max time allowed in ONGOING before coordinator aborts |

3. Returns `(PID, Epoch)` to the producer

**Vs plain idempotency:** PID is now stored against transactional id → same transactional id after restart gets the **same PID**, with an **incremented epoch**.

State machine:

```text
EMPTY → ONGOING → PREPARE_COMMIT → COMMIT
                 ↘ PREPARE_ABORT  → ABORT
```

Critical rule (same spirit as DB 2PC): once **PREPARE_COMMIT** or **PREPARE_ABORT** is written, there is **no rollback to ONGOING** — the txn must finish that decision even if brokers/coordinator bounce.

Timeout: txn cannot stay ONGOING forever; after timeout the coordinator aborts it.

Advantages of this stored record:
1. Same transactional id → same PID across restarts (idempotency restart gap fixed)
2. PID + epoch enable **zombie fencing**

Timestamp: [[19:03](https://www.youtube.com/watch?v=3IR7JSag5JY&t=1143s)] · [[19:35](https://www.youtube.com/watch?v=3IR7JSag5JY&t=1175s)] · [[20:06](https://www.youtube.com/watch?v=3IR7JSag5JY&t=1206s)] · [[20:37](https://www.youtube.com/watch?v=3IR7JSag5JY&t=1237s)] · [[21:37](https://www.youtube.com/watch?v=3IR7JSag5JY&t=1297s)] · [[22:08](https://www.youtube.com/watch?v=3IR7JSag5JY&t=1328s)] · [[22:38](https://www.youtube.com/watch?v=3IR7JSag5JY&t=1358s)] · [[23:08](https://www.youtube.com/watch?v=3IR7JSag5JY&t=1388s)] · [[23:40](https://www.youtube.com/watch?v=3IR7JSag5JY&t=1420s)] · [[25:41](https://www.youtube.com/watch?v=3IR7JSag5JY&t=1541s)] · [[26:11](https://www.youtube.com/watch?v=3IR7JSag5JY&t=1571s)] · [[26:43](https://www.youtube.com/watch?v=3IR7JSag5JY&t=1603s)] · [[27:13](https://www.youtube.com/watch?v=3IR7JSag5JY&t=1633s)] · [[27:43](https://www.youtube.com/watch?v=3IR7JSag5JY&t=1663s)] · [[28:14](https://www.youtube.com/watch?v=3IR7JSag5JY&t=1694s)] · [[29:16](https://www.youtube.com/watch?v=3IR7JSag5JY&t=1756s)]

---

### Zombie fencing `[29:46]`

Scenario:
1. Producer-1 with txn id `T1` gets `PID=5, epoch=0`, begins a txn, touches partitions (state ONGOING)
2. Network pause / pod considered dead; a **new** instance with the **same** txn id `T1` starts
3. New instance InitProducerId(`T1`):
   - Coordinator **aborts** any ONGOING txn for `T1`
   - **Increments epoch** (0 → 1)
   - Resets state to EMPTY, clears partitions-involved
   - Returns `PID=5, epoch=1`
4. Old Producer-1 later tries to **commit** with `PID=5, epoch=0`
5. Coordinator sees current epoch is **1** → treats caller as a **zombie** → **`ProducerFencedException`**

```mermaid
sequenceDiagram
  participant P1 as Producer-1 (zombie)
  participant TC as Txn coordinator
  participant P2 as Producer-2 (new)
  P1->>TC: InitProducerId(T1)
  TC-->>P1: PID=5 Epoch=0
  P1->>TC: begin + sends (ONGOING)
  Note over P1: network pause
  P2->>TC: InitProducerId(T1)
  TC->>TC: abort ONGOING; epoch++
  TC-->>P2: PID=5 Epoch=1
  P1->>TC: commit (Epoch=0)
  TC-->>P1: ProducerFencedException
```

Why unique txn id **per instance** (not one shared id for all replicas): two live instances sharing one transactional id would fence each other continuously. Each instance needs its own stable id (HOSTNAME / port / etc.).

Timestamp: [[29:46](https://www.youtube.com/watch?v=3IR7JSag5JY&t=1786s)] · [[30:17](https://www.youtube.com/watch?v=3IR7JSag5JY&t=1817s)] · [[30:47](https://www.youtube.com/watch?v=3IR7JSag5JY&t=1847s)] · [[31:17](https://www.youtube.com/watch?v=3IR7JSag5JY&t=1877s)] · [[31:47](https://www.youtube.com/watch?v=3IR7JSag5JY&t=1907s)] · [[32:18](https://www.youtube.com/watch?v=3IR7JSag5JY&t=1938s)] · [[32:48](https://www.youtube.com/watch?v=3IR7JSag5JY&t=1968s)] · [[33:18](https://www.youtube.com/watch?v=3IR7JSag5JY&t=1998s)] · [[33:49](https://www.youtube.com/watch?v=3IR7JSag5JY&t=2029s)] · [[34:21](https://www.youtube.com/watch?v=3IR7JSag5JY&t=2061s)]

---

### Step 4: Begin transaction and send events `[34:51]`

Flow for each `send` inside an open txn:
1. Before producing to the partition leader, an **AddPartitionsToTxn**-style request goes to the coordinator (txn id, PID, epoch, topic-partition)
2. Coordinator verifies epoch, moves EMPTY → **ONGOING** (first send), appends partition to **partitions involved**
3. Actual produce goes to the partition leader
4. Record headers include **PID**, **epoch**, **`isTransactional=true`**

Second send to another topic repeats: coordinator updates partitions-involved list, then produce to that partition’s leader.

Transactions for a given transactional id are **single-threaded**: while one txn is ONGOING, you cannot start another for the same id. After commit/abort, a new txn begins again from step 4.

Timestamp: [[34:51](https://www.youtube.com/watch?v=3IR7JSag5JY&t=2091s)] · [[35:22](https://www.youtube.com/watch?v=3IR7JSag5JY&t=2122s)] · [[35:53](https://www.youtube.com/watch?v=3IR7JSag5JY&t=2153s)] · [[36:23](https://www.youtube.com/watch?v=3IR7JSag5JY&t=2183s)] · [[36:53](https://www.youtube.com/watch?v=3IR7JSag5JY&t=2213s)] · [[37:23](https://www.youtube.com/watch?v=3IR7JSag5JY&t=2243s)] · [[43:35](https://www.youtube.com/watch?v=3IR7JSag5JY&t=2615s)] · [[44:05](https://www.youtube.com/watch?v=3IR7JSag5JY&t=2645s)]

---

### Step 5: Two-phase commit / abort `[37:53]`

#### Commit path
1. Producer asks coordinator to commit (txn id, PID, epoch)
2. Coordinator first writes **PREPARE_COMMIT** to `__transaction_state` — **point of no return**
3. Coordinator sends **COMMIT control records** to every partition in partitions-involved
4. Each partition **appends** a control record (`isControl=true`, endTxnMarker=COMMIT) — Kafka logs are append-only
5. When all partitions acknowledge, coordinator finalizes state to **COMMIT** and returns success

#### Abort path
Same structure: **PREPARE_ABORT** → ABORT control records on each involved partition → **ABORT** completed.

```mermaid
flowchart LR
  ONGOING --> PREPARE_COMMIT --> COMMIT
  ONGOING --> PREPARE_ABORT --> ABORT
```

After completion, next work starts again at begin-transaction (step 4).

Timestamp: [[37:53](https://www.youtube.com/watch?v=3IR7JSag5JY&t=2273s)] · [[38:23](https://www.youtube.com/watch?v=3IR7JSag5JY&t=2303s)] · [[38:56](https://www.youtube.com/watch?v=3IR7JSag5JY&t=2336s)] · [[39:27](https://www.youtube.com/watch?v=3IR7JSag5JY&t=2367s)] · [[39:57](https://www.youtube.com/watch?v=3IR7JSag5JY&t=2397s)] · [[40:27](https://www.youtube.com/watch?v=3IR7JSag5JY&t=2427s)] · [[40:57](https://www.youtube.com/watch?v=3IR7JSag5JY&t=2457s)] · [[41:30](https://www.youtube.com/watch?v=3IR7JSag5JY&t=2490s)] · [[42:00](https://www.youtube.com/watch?v=3IR7JSag5JY&t=2520s)] · [[42:32](https://www.youtube.com/watch?v=3IR7JSag5JY&t=2552s)] · [[43:04](https://www.youtube.com/watch?v=3IR7JSag5JY&t=2584s)]

---

### Spring implementation `[45:05]`

Properties:

```properties
spring.kafka.producer.transaction-id-prefix=order-serv-
# Optional; default transaction timeout is often 60s
spring.kafka.producer.properties.transaction.timeout.ms=60000
```

Pattern:

```java
return kafkaTemplate.executeInTransaction(ops -> {
    // join() waits for broker ack — required inside a txn
    ops.send("order-events", order.getOrderId(), order).join();
    ops.send("payment-events", payment.getPaymentId(), payment).join();
    return "COMMITTED";
});
```

What `executeInTransaction` does conceptually:

```java
producer.beginTransaction();
try {
    T result = callback.doInOperations(...);
    producer.commitTransaction();
    return result;
} catch (Exception ex) {
    producer.abortTransaction();
    throw ex;
}
```

#### Why `.join()` on every send `[48:37]`

Without transactions, the app thread often only fills the record accumulator; a sender thread flushes asynchronously (`CompletableFuture`).

Inside a transaction you must know if each send **succeeded or failed** before commit. If you fire-and-forget and later discover failure after the txn already committed/aborted, you cannot fix it safely. **`join()`** blocks until the produce is acknowledged (or fails) so an exception triggers abort.

Timestamp: [[45:05](https://www.youtube.com/watch?v=3IR7JSag5JY&t=2705s)] · [[45:36](https://www.youtube.com/watch?v=3IR7JSag5JY&t=2736s)] · [[46:06](https://www.youtube.com/watch?v=3IR7JSag5JY&t=2766s)] · [[46:36](https://www.youtube.com/watch?v=3IR7JSag5JY&t=2796s)] · [[47:06](https://www.youtube.com/watch?v=3IR7JSag5JY&t=2826s)] · [[47:36](https://www.youtube.com/watch?v=3IR7JSag5JY&t=2856s)] · [[48:07](https://www.youtube.com/watch?v=3IR7JSag5JY&t=2887s)] · [[48:37](https://www.youtube.com/watch?v=3IR7JSag5JY&t=2917s)] · [[49:07](https://www.youtube.com/watch?v=3IR7JSag5JY&t=2947s)] · [[49:37](https://www.youtube.com/watch?v=3IR7JSag5JY&t=2977s)] · [[50:07](https://www.youtube.com/watch?v=3IR7JSag5JY&t=3007s)] · [[50:39](https://www.youtube.com/watch?v=3IR7JSag5JY&t=3039s)] · [[51:09](https://www.youtube.com/watch?v=3IR7JSag5JY&t=3069s)]

---

### Demo: commit and abort in the log `[51:41]`

Cluster: 2 controllers, 3 brokers. Producer creates `order-events` / `payment-events` on startup.

**Commit demo:** hit `/txn-commit`
- Data record: `isTransactional=true`, PID, epoch, payload
- Next offset: control record `isControl=true`, endTxnMarker=**COMMIT** (same on each involved partition)

**Abort demo:** send then throw `RuntimeException`
- Data record written first
- Control record with endTxnMarker=**ABORT**

Also dumps `__transaction_state`: 50 partitions, typically RF=3.

Consumer interpretation of these markers is **lecture 16**.

Timestamp: [[51:41](https://www.youtube.com/watch?v=3IR7JSag5JY&t=3101s)] · [[52:11](https://www.youtube.com/watch?v=3IR7JSag5JY&t=3131s)] · [[54:12](https://www.youtube.com/watch?v=3IR7JSag5JY&t=3252s)] · [[54:43](https://www.youtube.com/watch?v=3IR7JSag5JY&t=3283s)] · [[55:47](https://www.youtube.com/watch?v=3IR7JSag5JY&t=3347s)] · [[56:21](https://www.youtube.com/watch?v=3IR7JSag5JY&t=3381s)] · [[57:22](https://www.youtube.com/watch?v=3IR7JSag5JY&t=3442s)] · [[57:53](https://www.youtube.com/watch?v=3IR7JSag5JY&t=3473s)] · [[58:23](https://www.youtube.com/watch?v=3IR7JSag5JY&t=3503s)] · [[58:53](https://www.youtube.com/watch?v=3IR7JSag5JY&t=3533s)] · [[59:56](https://www.youtube.com/watch?v=3IR7JSag5JY&t=3596s)] · [[60:26](https://www.youtube.com/watch?v=3IR7JSag5JY&t=3626s)] · [[61:26](https://www.youtube.com/watch?v=3IR7JSag5JY&t=3686s)]

---

### Interview questions / gotchas he highlights
- Transactions are a top interview topic; know coordinator, PID, epoch, fencing, 2PC
- Idempotency alone does **not** survive producer restart (no durable PID mapping)
- Partial multi-topic publishes without a txn → inconsistent business state
- Transactional id must be **stable** and **unique per instance** — never `random.uuid`
- Shared txn id across live instances → mutual fencing (zombie fencing storm)
- PREPARE_* is point of no return (must complete commit or abort)
- One open txn at a time per transactional id (single-threaded)
- Always **`.join()`** (or equivalent wait) on sends inside `executeInTransaction`
- Control records (`COMMIT`/`ABORT`) are appended in the **same partition log** as data

---

### Quick revision
- Three problems: restart duplicates (idempotency gap), partial multi-topic writes, read–process–write duplicates
- Stable `transaction-id-prefix` per instance (HOSTNAME/port); never random UUID
- Coordinator = leader of `hash(txnId) % 50` on `__transaction_state`
- InitProducerId stores PID, epoch, state, partitions, timeout against txn id
- Same txn id after restart → same PID, higher epoch
- Zombie: old epoch commit → `ProducerFencedException`
- Sends register partitions with coordinator, then produce with txn headers
- Commit/abort: PREPARE_* then control records on every involved partition
- Spring: `executeInTransaction` + `.join()` per send; abort on exception



---

<a id="lec-16"></a>

## 16. Kafka Consumer Transaction Handling | EOS, LSO, Read Committed & Abort Handling


[↑ Index](#index) · [Parts](#parts)


> **Video:** [Kafka Consumer Transaction Handling | EOS, LSO, Read Committed & Abort Handling](https://www.youtube.com/watch?v=QqKzDe5NB5E)

### What this lecture covers
- How broker logs look for **ONGOING / COMMIT / ABORT** (data + control records)
- Why **PID + epoch** uniquely identify a txn (producer txns are single-threaded)
- **LSO (Last Stable Offset)** and why `read_committed` stops there
- Isolation levels: **`read_uncommitted`** (default) vs **`read_committed`**
- How aborted ranges are skipped via **`.txnindex`** (consumer-side filter; broker still returns aborted data)
- Demo: committed visible, aborted skipped
- **EOS** for read–process–write: `read_committed` + transactional produce + `sendOffsetsToTransaction`

---

### Recap from producer transactions `[0:00]`

Producer-side already covered: transactional sends, PID/epoch headers, COMMIT/ABORT control records. This lecture is how **consumers** interpret those records.

A transactional record on the broker is in one of three statuses:
1. **ONGOING / open** — data present (`isTransactional=true`, `isControl=false`), **no** endTxn control record yet
2. **COMMIT** — data record(s) + later control record with `endTxnMarker=COMMIT` (same PID+epoch)
3. **ABORT** — data record(s) + later control record with `endTxnMarker=ABORT`

Timestamp: [[0:00](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=0s)] · [[0:31](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=31s)] · [[1:03](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=63s)]

---

### PID + epoch identify a transaction `[1:33]`

Producer transactions are **single-threaded** for a given transactional id: while txn A is open, another txn cannot start. Therefore **PID + epoch** is enough to identify the current txn’s records until its control marker.

Within one txn you may `send` many records to the same partition; after the control record (commit or abort), a **new** txn can reuse the same PID+epoch for later records (next begin → next control).

Important later: same PID+epoch can appear in **multiple** completed txns over time (abort one, then commit another). Filtering must use **offset ranges**, not PID+epoch alone.

Timestamp: [[1:33](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=93s)] · [[2:03](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=123s)] · [[2:33](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=153s)] · [[3:03](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=183s)] · [[3:33](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=213s)]

---

### LSO — Last Stable Offset `[4:03]`

**LSO** = offset of the **first message that belongs to an open (ongoing) transaction** in that partition.

- Maintained by the broker (also kept in memory)
- A **`read_committed`** consumer **must not read past LSO**, even if later offsets are already committed or non-transactional

Example partition log (simplified from slides):

| Offset | Content | Status |
|---|---|---|
| 0 | PID=5 epoch=0 data | part of txn-1 |
| 1 | PID=5 epoch=0 data | part of txn-1 |
| 2 | PID=8 epoch=1 data | **open** txn-2 |
| 3 | PID=5 epoch=0 control COMMIT | commits txn-1 |
| 4 | PID=9 epoch=0 data | txn-3 |
| 5 | PID=9 epoch=0 control COMMIT | commits txn-3 |

Here **LSO = 2** (first open transactional record).

```text
offsets:  0   1   2   3      4   5
          |---|---|---|------|---|
                  ↑
                 LSO (first open txn)
```

Timestamp: [[4:03](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=243s)] · [[4:33](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=273s)] · [[5:03](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=303s)] · [[5:33](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=333s)] · [[6:04](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=364s)] · [[8:36](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=516s)] · [[9:06](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=546s)] · [[9:36](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=576s)]

---

### Isolation level config `[10:07]`

```properties
# Default if omitted: read_uncommitted
spring.kafka.consumer.properties.isolation.level=read_committed
# or
spring.kafka.consumer.properties.isolation.level=read_uncommitted
```

Broker **never returns control records** (`isControl=true`) to consumers — filtered at the broker.

Timestamp: [[10:07](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=607s)] · [[10:38](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=638s)]

---

### `read_uncommitted` (default) `[10:38]`

Reads **everything except control records**:
- Ongoing transactional data
- Committed transactional data
- **Aborted** transactional data
- Non-transactional records

For the example above, consumer sees offsets **0, 1, 2, 4** (skips 3 and 5 as controls). Open and aborted data are visible.

Timestamp: [[10:38](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=638s)] · [[11:09](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=669s)]

---

### `read_committed` `[11:40]`

Visible:
- Committed transactional records
- Non-transactional records

Not visible:
- Aborted transactional records
- Open / ongoing transactional records
- Control records (broker already omits them)

**Stops at LSO.**

In the example with LSO=2:
- Reads **0 and 1** (committed txn-1)
- Does **not** read offset 2 (open)
- Does **not** read offset 4 yet, even though txn-3 is committed — it is **beyond LSO**

Why not skip the open txn and jump to 4?
- Partition delivery is **in order**
- The open txn might later **commit**; if you had skipped ahead to 4, ordering would break when 2 becomes visible
- Blocking at LSO preserves **ordering + atomicity**: you never see “partial” open work interleaved incorrectly with later commits

Rule of thumb while discussing open vs commit only: read every offset **strictly less than LSO**; stop when you reach LSO.

Timestamp: [[11:40](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=700s)] · [[12:11](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=731s)] · [[12:42](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=762s)] · [[13:13](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=793s)] · [[13:44](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=824s)] · [[14:14](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=854s)] · [[14:45](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=885s)] · [[15:16](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=916s)] · [[15:48](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=948s)] · [[16:18](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=978s)]

| Isolation | Ongoing | Committed | Aborted | Past LSO committed | Controls |
|---|---|---|---|---|---|
| `read_uncommitted` | yes | yes | yes | yes | no (broker) |
| `read_committed` | no (blocked at LSO) | yes (if &lt; LSO) | no | no until LSO moves | no (broker) |

---

### Skipping aborted records: `.txnindex` `[16:48]`

LSO alone is not enough: below LSO there may be **aborted** data. Blindly reading `offset < LSO` would deliver aborted records.

**Division of labor:**
- Broker filters **control records** only
- Broker **does return** aborted data records to the client
- **Consumer** (with `read_committed`) filters aborted ranges using abort metadata the broker maintains

When a txn aborts, the broker writes an entry into a per-segment **transaction index** (e.g. `00000000000000000000.txnindex`):

```text
{
  PID: 8,
  Epoch: 1,
  First offset: 2,          // first data of that aborted txn
  Control record offset: 6  // ABORT marker
}
```

Meaning: for PID=8 epoch=1, offsets in **[2, 6]** (data side of that aborted txn) must be skipped. A **later** committed txn with the **same** PID+epoch at offset 7 is **not** in that range → must be delivered.

Walkthrough (LSO already past these records):

| Offset | Action for `read_committed` |
|---|---|
| 0, 1 | PID=5 — not in abort index → deliver |
| 2 | PID=8 epoch=1, offset in [2,6] → **skip** |
| 4 | PID=9 — deliver |
| 7 | PID=8 epoch=1 but offset **after** abort range → **deliver** (new txn after abort) |

```mermaid
flowchart TD
  A[Poll batch from broker] --> B{offset less than LSO?}
  B -->|no| C[Stop / wait]
  B -->|yes| D{In aborted txnindex range?}
  D -->|yes| E[Skip]
  D -->|no| F[Deliver to application]
```

Demo dump he shows: producer id, version (epoch), first offset, last offset (control) in the txn index file next to the partition log.

Timestamp: [[16:48](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=1008s)] · [[17:19](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=1039s)] · [[17:49](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=1069s)] · [[18:19](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=1099s)] · [[18:50](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=1130s)] · [[19:23](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=1163s)] · [[20:24](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=1224s)] · [[20:54](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=1254s)] · [[21:25](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=1285s)] · [[21:56](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=1316s)] · [[22:28](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=1348s)] · [[22:58](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=1378s)] · [[23:29](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=1409s)] · [[24:00](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=1440s)] · [[24:30](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=1470s)] · [[25:00](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=1500s)] · [[25:31](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=1531s)] · [[26:01](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=1561s)]

> Note: In the Java client, aborted-txn filtering for `read_committed` is implemented inside the consumer fetch path using abort markers / aborted transaction lists returned with fetch responses (backed by the broker’s txn index). The mental model he teaches — “consumer uses the abort file ranges” — matches the observable behaviour.

---

### Demo: committed vs aborted visibility `[26:31]`

Consumer `application.properties`: `isolation.level=read_committed`.

1. Commit path (e.g. order O-3): data + COMMIT control in log → consumer **receives** the order
2. Abort path (e.g. O-4): data + ABORT control → consumer **does not** receive O-4
3. On that partition, `.txnindex` shows PID/epoch, first offset = aborted data, last offset = ABORT control

Summary of the two mechanisms:
- **LSO** → skip / wait on **open** txns
- **Txn index** → skip **aborted** ranges below LSO

Timestamp: [[26:31](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=1591s)] · [[27:01](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=1621s)] · [[27:31](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=1651s)] · [[28:36](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=1716s)] · [[29:06](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=1746s)] · [[30:07](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=1807s)] · [[31:08](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=1868s)] · [[31:39](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=1899s)] · [[32:09](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=1929s)] · [[32:40](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=1960s)]

---

### Read–process–write problem again → EOS `[33:11]`

Same failure mode as lecture 15:
1. Poll offset 50
2. Process
3. Produce to another topic
4. Offset commit **fails**
5. Next poll returns 50 again → **duplicate produce**

#### What transactions cannot fix
If “process” is an **external side effect** (send email, charge card) with no Kafka write, Kafka transactions **cannot undo** that side effect. Duplicates there need **application idempotency**.

#### What EOS does fix
When read, write-to-Kafka, and offset commit are all **inside Kafka**, you can make **produce + offset commit atomic**.

**EOS (Exactly-Once Semantics)** here means: no duplicate Kafka writes from this consume-transform-produce loop when offset commit fails mid-way.

Formula he gives:

> **EOS = `read_committed` consumer + idempotency + transactions**

(On the consumer app that also produces: isolation `read_committed`, and a transactional/idempotent producer. Enabling transactions implies idempotence/`acks=all`.)

Mechanically: **write** and **commit offset** are one atomic transaction.

Timestamp: [[33:11](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=1991s)] · [[33:41](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=2021s)] · [[34:12](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=2052s)] · [[34:42](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=2082s)] · [[35:12](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=2112s)] · [[35:43](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=2143s)] · [[36:14](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=2174s)] · [[36:46](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=2206s)] · [[37:18](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=2238s)] · [[37:49](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=2269s)] · [[38:21](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=2301s)]

---

### EOS Spring implementation `[38:53]`

```properties
spring.kafka.consumer.properties.isolation.level=read_committed
spring.kafka.consumer.enable-auto-commit=false

spring.kafka.producer.transaction-id-prefix=order-serv-
# Explicit; usually implied when transactions are enabled:
spring.kafka.producer.acks=all
spring.kafka.producer.enable-idempotence=true
```

Listener pattern:

```java
@KafkaListener(topics = "order-events")
public void process(ConsumerRecord<String, Object> record) {
    kafkaTemplate.executeInTransaction(ops -> {
        // 1. READ already happened (this method was invoked)
        // 2. PROCESS (optional business logic)
        Object result = /* ... */;

        // 3. WRITE
        ops.send("payment-events", record.key(), result);

        // 4. Buffer offsets into the same txn (NOT an immediate commit)
        Map<TopicPartition, OffsetAndMetadata> offsets = new HashMap<>();
        offsets.put(
            new TopicPartition(record.topic(), record.partition()),
            new OffsetAndMetadata(record.offset() + 1)  // next offset to consume
        );
        ops.sendOffsetsToTransaction(offsets, "order-group");
        return null;
    });
}
```

`sendOffsetsToTransaction`:
- Does **not** immediately call the broker to commit offsets
- **Buffers** “when this txn commits, also commit these consumer offsets”
- On **commit**: produce + offset update happen together
- On **abort**: neither the produce nor the offset update is applied

```mermaid
flowchart LR
  R[Read] --> P[Process]
  P --> T[executeInTransaction]
  T --> W[send to output topic]
  T --> O[sendOffsetsToTransaction]
  T --> C{commit or abort}
  C -->|commit| OK[write + offsets durable]
  C -->|abort| NO[neither applied]
```

Timestamp: [[38:53](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=2333s)] · [[39:24](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=2364s)] · [[39:54](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=2394s)] · [[40:25](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=2425s)] · [[40:56](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=2456s)] · [[41:27](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=2487s)] · [[41:57](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=2517s)] · [[42:27](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=2547s)] · [[42:59](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=2579s)] · [[43:29](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=2609s)] · [[44:00](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=2640s)] · [[44:32](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=2672s)] · [[45:02](https://www.youtube.com/watch?v=QqKzDe5NB5E&t=2702s)]

> Note: Prefer `sendOffsetsToTransaction(offsets, ConsumerGroupMetadata)` over the older `String groupId` overload in modern clients. Spring Kafka’s transactional listener containers can also wire this pattern for you when configured for EOS; his demo shows the explicit form for learning.

---

### Interview questions / gotchas he highlights
- Name the three txn outcomes consumers care about: ongoing, commit, abort
- Define **LSO** and why `read_committed` cannot skip past it (ordering)
- Default isolation is **`read_uncommitted`** — sees aborted and open data
- Control records filtered by **broker**; aborted **data** filtered by **consumer** using txn index ranges
- Same PID+epoch can have aborted then later committed txns — use **offset ranges**, not PID alone
- EOS interview answer: atomic **produce + offset commit**; formula `read_committed` + idempotent/txn producer
- Kafka EOS does **not** make external side effects exactly-once (email etc.)
- `sendOffsetsToTransaction` buffers; actual offset commit rides the txn commit

---

### Quick revision
- Open = data without control; commit/abort = matching control marker
- LSO = first open transactional offset; `read_committed` stops there
- `read_uncommitted` sees aborted + open (minus controls)
- `.txnindex` gives [firstOffset, abortControlOffset] ranges to skip
- Demo: commit visible, abort invisible under `read_committed`
- EOS targets consume → process → produce → offset-commit duplicates
- Config: `read_committed`, auto-commit off, transactional producer
- Code: `executeInTransaction` + `send` + `sendOffsetsToTransaction(offset+1)`



---

<a id="lec-17"></a>

## 17. Kafka Schema Registry with Avro | Complete Guide with Demo


[↑ Index](#index) · [Parts](#parts)


> **Video:** [Kafka Schema Registry with Avro | Complete Guide with Demo](https://www.youtube.com/watch?v=Sdcpne8833U)

### What this lecture covers
- Why raw JSON SerDes break in production (5 schema-evolution failure modes)
- What a **schema** vs **Schema Registry** is; why **Avro** is common with Kafka
- Confluent Schema Registry setup (`schema-registry.properties`, `_schemas` topic)
- Producer: `.avsc` → generated SpecificRecord, Avro serializer, first-register vs cache hit
- Wire format: **magic byte + schema id + value-only payload**
- Incompatible change demo (int → string quantity rejected under backward)
- Consumer: Avro deserializer, cache by schema id, `specific.avro.reader=true`
- Compatibility modes: backward / forward / full (+ transitive variants) and how to configure them

Demo code under `code/EventDrivenArchitecture/schema-registry-producer` and `schema-registry-consumer`.

---

### Why Schema Registry shows up in interviews `[0:00]`

After producers, consumers, cluster, idempotency, and transactions, Schema Registry is the topic that often separates “used Kafka in production” from tutorial-only experience. He frames JSON-only setups as insufficient for real systems.

Timestamp: [[0:00](https://www.youtube.com/watch?v=Sdcpne8833U&t=0s)]

---

### Baseline without Schema Registry `[0:30]`

Current mental model so far:

```text
Producer POJO → JSON serializer → bytes → Kafka
Kafka → JSON deserializer → Consumer POJO
```

Fine for demos; fragile in production when schemas evolve independently.

Timestamp: [[0:30](https://www.youtube.com/watch?v=Sdcpne8833U&t=30s)] · [[1:00](https://www.youtube.com/watch?v=Sdcpne8833U&t=60s)] · [[1:30](https://www.youtube.com/watch?v=Sdcpne8833U&t=90s)]

---

### Five production pain cases `[1:30]`

Producer and consumer may pin **different versions** of the shared model even if they “share a repo” conceptually (rolling deploys).

| # | Change | What goes wrong with JSON |
|---|---|---|
| 1 | **Add field** (e.g. `shippingAddress` on producer v2; consumer still v1) | Jackson may ignore unknown fields, or throw if `FAIL_ON_UNKNOWN_PROPERTIES` |
| 2 | **Remove field** (producer drops `totalAmount`; consumer still expects it) | Primitive → default `0`, object → `null` — **silent wrong business values** |
| 3 | **Rename** (`totalAmount` → `amount`) | Silent data loss; old field defaults |
| 4 | **Type change** (`quantity` int → string) | `JsonMappingException` at deserialize |
| 5 | **Many consumers, different expectations** | No contract; producer changes for one consumer break others; no compatibility gate |

Core issue: **no validation / compatibility check** before publish — raw JSON is not a contract.

Timestamp: [[1:30](https://www.youtube.com/watch?v=Sdcpne8833U&t=90s)] · [[2:01](https://www.youtube.com/watch?v=Sdcpne8833U&t=121s)] · [[2:33](https://www.youtube.com/watch?v=Sdcpne8833U&t=153s)] · [[3:03](https://www.youtube.com/watch?v=Sdcpne8833U&t=183s)] · [[3:33](https://www.youtube.com/watch?v=Sdcpne8833U&t=213s)] · [[4:03](https://www.youtube.com/watch?v=Sdcpne8833U&t=243s)] · [[4:33](https://www.youtube.com/watch?v=Sdcpne8833U&t=273s)] · [[5:04](https://www.youtube.com/watch?v=Sdcpne8833U&t=304s)] · [[5:35](https://www.youtube.com/watch?v=Sdcpne8833U&t=335s)] · [[6:06](https://www.youtube.com/watch?v=Sdcpne8833U&t=366s)] · [[6:37](https://www.youtube.com/watch?v=Sdcpne8833U&t=397s)] · [[7:07](https://www.youtube.com/watch?v=Sdcpne8833U&t=427s)] · [[7:37](https://www.youtube.com/watch?v=Sdcpne8833U&t=457s)]

---

### Schema and Schema Registry (high level) `[8:08]`

**Schema** = formal definition of structure (fields + types). Formats: **Avro**, Protobuf, JSON Schema. With Kafka, **Avro is the most common** choice he highlights.

**Schema Registry** = service that:
- Stores schemas and **versions**
- Runs **compatibility checks** on new versions
- Gives serializers/deserializers a shared source of truth

One-line purpose: **validation before the producer publishes**, so consumers are not broken by incompatible changes.

Producer no longer uses JSON serializer; uses Avro (or Protobuf) serializer that talks to the registry.

Timestamp: [[8:08](https://www.youtube.com/watch?v=Sdcpne8833U&t=488s)] · [[8:40](https://www.youtube.com/watch?v=Sdcpne8833U&t=520s)] · [[9:10](https://www.youtube.com/watch?v=Sdcpne8833U&t=550s)] · [[9:40](https://www.youtube.com/watch?v=Sdcpne8833U&t=580s)] · [[10:10](https://www.youtube.com/watch?v=Sdcpne8833U&t=610s)] · [[10:40](https://www.youtube.com/watch?v=Sdcpne8833U&t=640s)] · [[11:10](https://www.youtube.com/watch?v=Sdcpne8833U&t=670s)] · [[11:41](https://www.youtube.com/watch?v=Sdcpne8833U&t=701s)]

Open questions he queues for deeper dive: do we HTTP-call the registry on every send? Latency? Exact versioning flow?

---

### Step 1: Install and run Confluent Schema Registry `[12:42]`

Providers mentioned: Confluent (most popular), AWS Glue Schema Registry, Azure Schema Registry. Demo uses **Confluent community** (e.g. 8.2.0), manual install (not Docker in this video).

Config file: `etc/schema-registry/schema-registry.properties`

```properties
# schema registry port (8085 if 8081 is taken)
listeners=

# brokers the registry talks to
kafkastore.bootstrap.servers=PLAINTEXT://localhost:9092,PLAINTEXT://localhost:9192

# topic for schema storage (default — keep unless you have a reason)
kafkastore.topic=_schemas
```

Why registry talks to Kafka: it **persists schemas in the `_schemas` topic** (versioned history).

Start:

```bash
# after Controllers + Brokers
bin/schema-registry-start etc/schema-registry/schema-registry.properties

# health: empty list at start is fine
curl    # → []
```

Download example from slides: Confluent Community **8.2.0** (`confluent-community-8.2.0.tar.gz`).

Timestamp: [[12:42](https://www.youtube.com/watch?v=Sdcpne8833U&t=762s)] · [[13:12](https://www.youtube.com/watch?v=Sdcpne8833U&t=792s)] · [[13:42](https://www.youtube.com/watch?v=Sdcpne8833U&t=822s)] · [[14:13](https://www.youtube.com/watch?v=Sdcpne8833U&t=853s)] · [[14:44](https://www.youtube.com/watch?v=Sdcpne8833U&t=884s)] · [[15:15](https://www.youtube.com/watch?v=Sdcpne8833U&t=915s)] · [[15:45](https://www.youtube.com/watch?v=Sdcpne8833U&t=945s)] · [[16:16](https://www.youtube.com/watch?v=Sdcpne8833U&t=976s)] · [[17:16](https://www.youtube.com/watch?v=Sdcpne8833U&t=1036s)] · [[17:52](https://www.youtube.com/watch?v=Sdcpne8833U&t=1072s)] · [[18:24](https://www.youtube.com/watch?v=Sdcpne8833U&t=1104s)]

---

### Step 2: Producer defines the contract (`.avsc`) `[18:55]`

First publish creates the subject/schema. Producer owns the contract.

Example `order.avsc` (matches demo repo):

```json
{
  "type": "record",
  "name": "Order",
  "namespace": "com.eda.schema",
  "fields": [
    { "name": "orderId", "type": "string" },
    { "name": "customerId", "type": "string" },
    { "name": "productId", "type": "string" },
    { "name": "quantity", "type": "int" },
    { "name": "totalAmount", "type": "double" }
  ]
}
```

Meaning:
- `type: record` ≈ object
- `name` + `namespace` → generated Java class `com.eda.schema.Order`
- Not a plain POJO: extends Avro **SpecificRecord** with `getSchema()`, serialization helpers, builder API

Dependencies / plugin (from slides):

```xml
<!-- Confluent: REST to Schema Registry + Avro SerDes -->
<dependency>
  <groupId>io.confluent</groupId>
  <artifactId>kafka-avro-serializer</artifactId>
  <version>${confluent.version}</version>
</dependency>
<!-- Parse .avsc -->
<dependency>
  <groupId>org.apache.avro</groupId>
  <artifactId>avro</artifactId>
  <version>${avro.version}</version>
</dependency>

<plugin>
  <groupId>org.apache.avro</groupId>
  <artifactId>avro-maven-plugin</artifactId>
  <version>${avro.version}</version>
  <executions>
    <execution>
      <phase>generate-sources</phase>
      <goals><goal>schema</goal></goals>
      <configuration>
        <sourceDirectory>${project.basedir}/src/main/avro</sourceDirectory>
        <outputDirectory>${project.build.directory}/generated-sources/avro</outputDirectory>
      </configuration>
    </execution>
  </executions>
</plugin>
```

`mvn clean compile` runs the plugin so `Order` exists before the app starts.

Timestamp: [[18:55](https://www.youtube.com/watch?v=Sdcpne8833U&t=1135s)] · [[19:25](https://www.youtube.com/watch?v=Sdcpne8833U&t=1165s)] · [[19:56](https://www.youtube.com/watch?v=Sdcpne8833U&t=1196s)] · [[20:26](https://www.youtube.com/watch?v=Sdcpne8833U&t=1226s)] · [[20:58](https://www.youtube.com/watch?v=Sdcpne8833U&t=1258s)] · [[21:28](https://www.youtube.com/watch?v=Sdcpne8833U&t=1288s)] · [[21:58](https://www.youtube.com/watch?v=Sdcpne8833U&t=1318s)] · [[22:28](https://www.youtube.com/watch?v=Sdcpne8833U&t=1348s)] · [[23:00](https://www.youtube.com/watch?v=Sdcpne8833U&t=1380s)] · [[23:30](https://www.youtube.com/watch?v=Sdcpne8833U&t=1410s)] · [[24:00](https://www.youtube.com/watch?v=Sdcpne8833U&t=1440s)] · [[24:31](https://www.youtube.com/watch?v=Sdcpne8833U&t=1471s)] · [[25:02](https://www.youtube.com/watch?v=Sdcpne8833U&t=1502s)]

---

### First send: register schema, cache, wire format `[25:32]`

Producer config (from demo):

```properties
spring.kafka.producer.key-serializer=org.apache.kafka.common.serialization.StringSerializer
spring.kafka.producer.value-serializer=io.confluent.kafka.serializers.KafkaAvroSerializer
spring.kafka.producer.properties.schema.registry.url=
```

Key can stay string; value is Avro `Order` from `.avsc`. (Key can also be Avro with `topic-key` subject + its own `.avsc`.)

#### Serializer flow (first time)
1. `order.getSchema()` → full Avro schema
2. Hash the schema (**field order matters**)
3. Cache miss for that hash → HTTP register to registry
4. **Subject** naming: `{topic}-value` or `{topic}-key`
   e.g. `order-events-value`
5. Registry: new subject → write to `_schemas` with version 1, schema id (e.g. 1001), default compatibility **BACKWARD**
6. Return schema id → serializer caches `schemaHash → schemaId`
7. Serialize wire bytes:

```text
[ magic byte = 0 ][ 4-byte schema id ][ Avro binary payload: VALUES ONLY ]

Conceptual: [0][1001][O-1  C-1  5  55.0]
```

- Magic byte = Confluent wire protocol version (currently 0 → next 4 bytes are schema id)
- Payload has **no field names** — only values in schema field order; with schema id, consumer knows field order/types
- `_schemas` row example: Schema ID 1001, Subject `order-events-value`, Version 1, Compatibility **BACKWARD**

```mermaid
sequenceDiagram
  participant P as Producer / AvroSerializer
  participant SR as Schema Registry
  participant K as Kafka (_schemas + business topic)
  P->>P: getSchema + hash
  P->>SR: register subject order-events-value + schema
  SR->>K: append to _schemas
  SR-->>P: schemaId
  P->>P: cache hash→id; encode magic|id|values
  P->>K: produce to order-events
```

Later sends with the **same** schema: cache hit → **no** registry HTTP call (answers the latency concern for the steady state).

Demo: `POST /api/avro/orders` → dump binary on `order-events`; `_schemas` holds subject/version/fields.

Timestamp: [[25:32](https://www.youtube.com/watch?v=Sdcpne8833U&t=1532s)] · [[26:02](https://www.youtube.com/watch?v=Sdcpne8833U&t=1562s)] · [[26:35](https://www.youtube.com/watch?v=Sdcpne8833U&t=1595s)] · [[27:05](https://www.youtube.com/watch?v=Sdcpne8833U&t=1625s)] · [[27:35](https://www.youtube.com/watch?v=Sdcpne8833U&t=1655s)] · [[28:05](https://www.youtube.com/watch?v=Sdcpne8833U&t=1685s)] · [[28:35](https://www.youtube.com/watch?v=Sdcpne8833U&t=1715s)] · [[29:06](https://www.youtube.com/watch?v=Sdcpne8833U&t=1746s)] · [[29:38](https://www.youtube.com/watch?v=Sdcpne8833U&t=1778s)] · [[30:09](https://www.youtube.com/watch?v=Sdcpne8833U&t=1809s)] · [[30:39](https://www.youtube.com/watch?v=Sdcpne8833U&t=1839s)] · [[31:11](https://www.youtube.com/watch?v=Sdcpne8833U&t=1871s)] · [[31:41](https://www.youtube.com/watch?v=Sdcpne8833U&t=1901s)] · [[32:12](https://www.youtube.com/watch?v=Sdcpne8833U&t=1932s)] · [[32:43](https://www.youtube.com/watch?v=Sdcpne8833U&t=1963s)] · [[33:13](https://www.youtube.com/watch?v=Sdcpne8833U&t=1993s)] · [[33:43](https://www.youtube.com/watch?v=Sdcpne8833U&t=2023s)] · [[34:14](https://www.youtube.com/watch?v=Sdcpne8833U&t=2054s)] · [[34:45](https://www.youtube.com/watch?v=Sdcpne8833U&t=2085s)] · [[36:47](https://www.youtube.com/watch?v=Sdcpne8833U&t=2207s)] · [[39:22](https://www.youtube.com/watch?v=Sdcpne8833U&t=2362s)] · [[40:24](https://www.youtube.com/watch?v=Sdcpne8833U&t=2424s)] · [[42:27](https://www.youtube.com/watch?v=Sdcpne8833U&t=2547s)] · [[45:00](https://www.youtube.com/watch?v=Sdcpne8833U&t=2700s)]

---

### Second send with incompatible schema change `[46:01]`

He changes `quantity` from `int` to `string` in `.avsc`, recompiles, publishes → **registry rejects**:

> type mismatch — string not compatible with writer type int (under **backward**)

Flow:
1. New schema → new hash → cache miss → register attempt
2. Subject already exists (v1, backward)
3. Compatibility check **fails** → exception; **no** Kafka produce with the bad schema

Compatibility rule details deferred to the end of the lecture; point here: **every schema change is gated**.

Timestamp: [[46:01](https://www.youtube.com/watch?v=Sdcpne8833U&t=2761s)] · [[46:32](https://www.youtube.com/watch?v=Sdcpne8833U&t=2792s)] · [[49:11](https://www.youtube.com/watch?v=Sdcpne8833U&t=2951s)] · [[49:43](https://www.youtube.com/watch?v=Sdcpne8833U&t=2983s)] · [[50:14](https://www.youtube.com/watch?v=Sdcpne8833U&t=3014s)] · [[51:16](https://www.youtube.com/watch?v=Sdcpne8833U&t=3076s)] · [[51:46](https://www.youtube.com/watch?v=Sdcpne8833U&t=3106s)] · [[52:19](https://www.youtube.com/watch?v=Sdcpne8833U&t=3139s)] · [[53:50](https://www.youtube.com/watch?v=Sdcpne8833U&t=3230s)] · [[54:21](https://www.youtube.com/watch?v=Sdcpne8833U&t=3261s)]

---

### Consumer deserialize path `[55:25]`

Consumer config (demo):

```properties
spring.kafka.consumer.key-deserializer=org.apache.kafka.common.serialization.StringDeserializer
spring.kafka.consumer.value-deserializer=io.confluent.kafka.serializers.KafkaAvroDeserializer
spring.kafka.consumer.properties.schema.registry.url=
spring.kafka.consumer.properties.specific.avro.reader=true
```

#### Avro deserializer
1. Read magic byte → know layout (0 ⇒ next 4 bytes = schema id)
2. Lookup `schemaId → schema` in **local cache**
3. On miss: HTTP GET schema by id from registry → cache
4. Decode value-only payload using **writer schema from registry** (field order/types)
5. Default result: **GenericRecord** (`record.get("orderId")`, …)

#### Specific Avro reader
With `specific.avro.reader=true` and a local `.avsc` / generated `Order` in the same `name` + `namespace`:
- Map GenericRecord → `com.eda.schema.Order`
- If class missing → fall back to GenericRecord

Industry preference he states: work with typed objects, not GenericRecord (stronger typing than `get` + casts).

Consumer also needs avro dependency + Maven plugin if generating SpecificRecord. `kafka-avro-serializer` already brings SerDes classes.

Listener shape (slides):

```java
@KafkaListener(topics = "order-events")
public void consumeOrder(ConsumerRecord<String, Order> record) {
    Order order = record.value();
    System.out.println("orderId:" + order.getOrderId());
}
```

Demo: revert quantity to int, start consumer, publish → listener prints typed `Order`.

Timestamp: [[55:25](https://www.youtube.com/watch?v=Sdcpne8833U&t=3325s)] · [[55:55](https://www.youtube.com/watch?v=Sdcpne8833U&t=3355s)] · [[56:26](https://www.youtube.com/watch?v=Sdcpne8833U&t=3386s)] · [[56:57](https://www.youtube.com/watch?v=Sdcpne8833U&t=3417s)] · [[57:27](https://www.youtube.com/watch?v=Sdcpne8833U&t=3447s)] · [[57:57](https://www.youtube.com/watch?v=Sdcpne8833U&t=3477s)] · [[58:27](https://www.youtube.com/watch?v=Sdcpne8833U&t=3507s)] · [[58:57](https://www.youtube.com/watch?v=Sdcpne8833U&t=3537s)] · [[59:27](https://www.youtube.com/watch?v=Sdcpne8833U&t=3567s)] · [[59:59](https://www.youtube.com/watch?v=Sdcpne8833U&t=3599s)] · [[60:29](https://www.youtube.com/watch?v=Sdcpne8833U&t=3629s)] · [[61:00](https://www.youtube.com/watch?v=Sdcpne8833U&t=3660s)] · [[61:31](https://www.youtube.com/watch?v=Sdcpne8833U&t=3691s)] · [[62:04](https://www.youtube.com/watch?v=Sdcpne8833U&t=3724s)] · [[63:06](https://www.youtube.com/watch?v=Sdcpne8833U&t=3786s)] · [[64:09](https://www.youtube.com/watch?v=Sdcpne8833U&t=3849s)] · [[64:41](https://www.youtube.com/watch?v=Sdcpne8833U&t=3881s)] · [[65:11](https://www.youtube.com/watch?v=Sdcpne8833U&t=3911s)] · [[66:11](https://www.youtube.com/watch?v=Sdcpne8833U&t=3971s)] · [[68:12](https://www.youtube.com/watch?v=Sdcpne8833U&t=4092s)]

---

### Compatibility levels `[68:44]`

Modes: **BACKWARD**, **FORWARD**, **FULL**, and **BACKWARD_TRANSITIVE**, **FORWARD_TRANSITIVE**, **FULL_TRANSITIVE**. Default he uses: **BACKWARD**.

Mental model — registry protects **consumers** when producers change schemas. Interesting cases are mixed versions:

| Kafka message schema | Consumer schema | Concern |
|---|---|---|
| V1 | V1 | fine |
| V2 | V2 | fine |
| V1 (old msg) | V2 (new consumer) | **backward** check |
| V2 (new msg) | V1 (old consumer) | **forward** check |

#### Backward (default)
Assume consumer is on **new** schema; can it read **old** messages?

| Change | Allowed? | Why |
|---|---|---|
| Add field **with** `"default"` | ✅ | Old msg missing field → use default |
| Add field **without** default | ❌ | Old msg has no value and no default → crash risk |
| Remove field | ✅ | Old msg has extra field → ignored |
| Type change int→string | ❌ | Demo failure: reader STRING not compatible with writer INT |

#### Forward
Assume consumer is on **old** schema; can it read **new** messages?

| Change | Allowed? | Why |
|---|---|---|
| Add field | ✅ | New field is extra → old consumer ignores |
| Remove field that had a **default** | ✅ | Missing in new msg → old consumer uses default |
| Remove field **without** default | ❌ | Old consumer expects field; no default → crash |

#### Full
Must pass **both** backward and forward rules.

#### Transitive variants
| Mode | Compare new schema against |
|---|---|
| BACKWARD / FORWARD / FULL | Mainly the **latest** prior version |
| `*_TRANSITIVE` | **All** previous versions (V4 vs V1, V2, V3…) |

```mermaid
flowchart TB
  subgraph backward [Backward]
    C2[Consumer V2] -->|reads| M1[Message V1]
  end
  subgraph forward [Forward]
    C1[Consumer V1] -->|reads| M2[Message V2]
  end
```

Timestamp: [[68:44](https://www.youtube.com/watch?v=Sdcpne8833U&t=4124s)] · [[69:14](https://www.youtube.com/watch?v=Sdcpne8833U&t=4154s)] · [[69:44](https://www.youtube.com/watch?v=Sdcpne8833U&t=4184s)] · [[70:15](https://www.youtube.com/watch?v=Sdcpne8833U&t=4215s)] · [[71:16](https://www.youtube.com/watch?v=Sdcpne8833U&t=4276s)] · [[71:49](https://www.youtube.com/watch?v=Sdcpne8833U&t=4309s)] · [[72:20](https://www.youtube.com/watch?v=Sdcpne8833U&t=4340s)] · [[72:50](https://www.youtube.com/watch?v=Sdcpne8833U&t=4370s)] · [[73:20](https://www.youtube.com/watch?v=Sdcpne8833U&t=4400s)] · [[74:23](https://www.youtube.com/watch?v=Sdcpne8833U&t=4463s)] · [[75:27](https://www.youtube.com/watch?v=Sdcpne8833U&t=4527s)] · [[76:29](https://www.youtube.com/watch?v=Sdcpne8833U&t=4589s)] · [[77:30](https://www.youtube.com/watch?v=Sdcpne8833U&t=4650s)] · [[78:32](https://www.youtube.com/watch?v=Sdcpne8833U&t=4712s)] · [[79:35](https://www.youtube.com/watch?v=Sdcpne8833U&t=4775s)] · [[80:36](https://www.youtube.com/watch?v=Sdcpne8833U&t=4836s)] · [[81:06](https://www.youtube.com/watch?v=Sdcpne8833U&t=4866s)] · [[81:37](https://www.youtube.com/watch?v=Sdcpne8833U&t=4897s)] · [[82:07](https://www.youtube.com/watch?v=Sdcpne8833U&t=4927s)] · [[82:37](https://www.youtube.com/watch?v=Sdcpne8833U&t=4957s)]

---

### Configuring compatibility `[83:08]`

Global (all subjects) in `schema-registry.properties`:

```properties
compatibility.level=BACKWARD
# or FORWARD, FULL, *_TRANSITIVE
```

Per-subject override via REST (slides example uses FULL):

```http
PUT /config/order-events-value
Content-Type: application/json

{"compatibility": "FULL"}
```

Subject examples: `order-events-value`, `order-events-key`, `payment-events-value`. Global `compatibility.level` is the **fallback** when a subject has no override.

Timestamp: [[83:08](https://www.youtube.com/watch?v=Sdcpne8833U&t=4988s)] · [[83:38](https://www.youtube.com/watch?v=Sdcpne8833U&t=5018s)] · [[84:13](https://www.youtube.com/watch?v=Sdcpne8833U&t=5053s)]

---

### Interview questions / gotchas he highlights
- Why Schema Registry in production (five JSON failure modes)
- Subject = `{topic}-value` / `{topic}-key`
- Wire format: magic + schema id + value-only Avro bytes; field order matters
- Steady-state sends use **client cache** — not HTTP every message
- Default compatibility **BACKWARD**; int→string fails under that lens
- Backward = new consumer + old message; Forward = old consumer + new message
- Transitive = check against **all** prior versions, not only latest
- `specific.avro.reader=true` needs matching name/namespace generated class

---

### Quick revision
- Schema Registry = contract + versioning + compatibility gate before produce
- Avro `.avsc` → SpecificRecord; Confluent Avro SerDes + registry URL
- First send registers subject into `_schemas`; later sends use schema-id cache
- Payload stores values only; names come from schema id
- Consumer fetches schema by id (cached); optional SpecificRecord mapping
- BACKWARD / FORWARD / FULL (+ transitive); configure global or per subject
- Demo code: `schema-registry-producer` / `schema-registry-consumer` in the course repo



---

<a id="lec-18"></a>

## 18. Kafka: Outbox Pattern (Part1) - Polling Strategy


[↑ Index](#index) · [Parts](#parts)


> **Video:** [Kafka: Outbox Pattern (Part1) - Polling Strategy](https://www.youtube.com/watch?v=sgWmFGzHpdU)

### What this lecture covers
- Interview setup: save to DB **and** publish to Kafka in one request
- **Dual-write problem** (DB ok / Kafka fail, and Kafka ok / DB fail)
- Why naive `@Transactional` + catch/throw and **cross-system 2PC** get overruled
- **Outbox pattern** idea: same DB txn writes business row + outbox row; relay later
- Outbox table schema (id, aggregate type/id, event type, payload, published flags)
- **Polling** relay with `@Scheduled` (demo under `code/EventDrivenArchitecture/pollingDemo`)
- Disadvantages of polling (multi-instance, lag, DB load, cleanup, duplicates) → tees up CDC

---

### Interview framing `[0:00]`

Outbox is a very common EDA / microservices interview question. Engineers often propose solutions that **look** correct but have gaps interviewers reject. He walks through those wrong answers, then the industry pattern.

Timestamp: [[0:00](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=0s)]

---

### The problem statement `[0:32]`

Typical `createOrder` flow:

```java
public void createOrder(Order order) {
    orderRepository.save(order);           // write DB
    kafkaTemplate.send("order-events", ...); // publish event
}
```

Extremely common: persist state **and** notify others via Kafka.

**Flaw:** two **independent** systems (DB and Kafka). No shared transaction across both.

Timestamp: [[0:32](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=32s)] · [[1:05](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=65s)] · [[1:36](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=96s)]

---

### Dual-write failure modes `[1:36]`

| Case | What happened | Business impact |
|---|---|---|
| DB success, Kafka fail | Order in DB; no event | Payment / inventory never react → inconsistency |
| Kafka success, DB fail | Event published; order not in DB | Downstream updates for an order that **does not exist** — worse |

This class of bug is the **dual-write problem**. Interviewer: “What’s wrong?” → name dual write and these two cases. Next: “How do you fix it?”

Timestamp: [[1:36](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=96s)] · [[2:06](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=126s)] · [[2:36](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=156s)]

---

### Wrong answer 1: `@Transactional` + throw on Kafka failure `[3:06]`

```java
@Transactional
public void createOrder(Order order) {
    orderRepository.save(order);
    try {
        kafkaTemplate.send(...).get();
    } catch (Exception e) {
        throw new RuntimeException(e); // roll back DB
    }
}
```

Looks good:
- Both succeed → OK
- Kafka fails → exception → DB rolls back

**Gap:** Kafka may have **already appended** the message while the **ACK is lost** (network). Slide timeline:

```text
10:00 DB write → success
10:05 kafkaTemplate.send() → message sent to broker
10:06 Broker writes to partition
10:07 Broker sends ACK
10:08 NETWORK ISSUE → ACK lost
10:09 App: "never got ACK → must have failed"
10:10 throw → @Transactional rolls back DB

Result: DB has no order · Kafka still has the event
```

Hence interviewers overrule this.

Timestamp: [[3:06](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=186s)] · [[3:38](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=218s)] · [[4:08](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=248s)] · [[4:38](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=278s)] · [[5:09](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=309s)]

---

### Wrong answer 2: Two-phase commit across DB and Kafka `[5:40]`

Propose a coordinator with prepare/commit phases where **DB and Kafka** are participants:

```text
Coordinator
  Phase1 PREPARE → DB: ready?   Kafka: ready?
  Phase2 COMMIT  → DB: commit   Kafka: commit
```

**Gap:** For 2PC to work, **all** participants must understand PREPARE/COMMIT. Kafka does **not** support acting as a classic XA/2PC participant for your DB transaction. Kafka’s own internal txn 2PC (lectures 15–16) is **among Kafka partitions**, not between Kafka and Postgres/MySQL.

So this answer is overruled without debating 2PC pros/cons.

Timestamp: [[5:40](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=340s)] · [[6:10](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=370s)] · [[6:41](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=401s)]

> Note: Kafka transactions give atomicity across **Kafka topics/partitions** (and consumer offsets). They do **not** enlist an external RDBMS. Outbox (or similar) remains the usual pattern for DB + Kafka atomicity.

---

### Correct pattern: Outbox `[6:41]`

Idea:
1. **Do not** write to Kafka in the request path
2. In **one DB transaction**, write the business table **and** an **outbox** table row (event payload)
3. A **separate process** later reads the outbox and publishes to Kafka

```mermaid
flowchart LR
  API[createOrder] --> TXN["@Transactional DB"]
  TXN --> O[orders table]
  TXN --> X[outbox_events table]
  X --> RELAY[Poller or CDC]
  RELAY --> K[Kafka]
```

If either DB write fails → full rollback; Kafka never saw a phantom event from this path. Kafka is not in the request transaction at all.

Two relay strategies:
1. **Polling** (this lecture)
2. **CDC** (next lecture)

Timestamp: [[6:41](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=401s)] · [[7:11](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=431s)] · [[7:43](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=463s)] · [[8:13](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=493s)] · [[8:43](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=523s)]

---

### Outbox table schema `[8:43]`

Regular DB table; customize columns to need. Slide sample:

| id | aggregate_type | event_type | aggregate_id | payload | created_at | is_published |
|---|---|---|---|---|---|---|
| 101 | Order | ORDER_CREATED | ORD-1 | `{…}` | … | false |

| Column | Role |
|---|---|
| **id** | Unique event id — also useful for **consumer idempotency** if the same event is published more than once |
| **aggregate_type** | e.g. `Order` / `Payment` — derive **topic** (`order-events`) |
| **event_type** | e.g. `ORDER_CREATED` / `ORDER_CANCELLED` — headers or business context |
| **aggregate_id** | Kafka **key** (ordering: same key → same partition) |
| **payload** | Event body (JSON string in the demo) |
| **created_at** | Ordering for poller (`ORDER BY created_at`) |
| **is_published** / **published_at** | Optional; used by **polling**; **not** needed for CDC |

Why **aggregate_id as key** matters: `ORDER_CREATED` then `ORDER_CANCELLED` for the same order must share a key so they land on one partition and keep order.

Outbox is consumed in **two** ways:
1. **Polling** → `is_published` required
2. **CDC** → `is_published` not required

Timestamp: [[8:43](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=523s)] · [[9:14](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=554s)] · [[9:44](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=584s)] · [[10:14](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=614s)] · [[10:45](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=645s)] · [[11:16](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=676s)] · [[11:46](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=706s)]

---

### Application write path (demo) `[12:17]`

`pollingDemo` structure matches the lecture:
- Controller → `OrderService`
- `@Transactional` on `createOrder`
- Save `Order` entity + `OutboxEvent` in the same txn
- Entities/repos via JPA (same ideas as his Spring Boot JPA playlist)

```java
@Transactional
public Order createOrder(Order order) {
    Order saved = orderRepository.save(order);

    OutboxEvent event = new OutboxEvent();
    event.setAggregateType("Order");
    event.setAggregateId(saved.getOrderId());
    event.setEventType("ORDER_CREATED");
    event.setPayload(/* JSON of order fields */);
    outboxRepository.save(event);

    return saved;
}
```

Slide `application.properties` shape (Postgres + Kafka + poller knobs):

```properties
server.port=8085
spring.application.name=outbox-polling-demo

spring.datasource.url=jdbc:postgresql://localhost:5432/orderdb
spring.datasource.username=postgres
spring.datasource.password=postgres
spring.jpa.hibernate.ddl-auto=update

spring.kafka.bootstrap-servers=localhost:9092
spring.kafka.producer.key-serializer=org.apache.kafka.common.serialization.StringSerializer
spring.kafka.producer.value-serializer=org.apache.kafka.common.serialization.StringSerializer
spring.kafka.producer.acks=all

# custom poller config
outbox.polling.interval-ms=2000
outbox.polling.batch-size=10
```

No Kafka publish in the request path — only DB tables that share one transaction.

Timestamp: [[12:17](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=737s)] · [[12:47](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=767s)] · [[13:18](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=798s)] · [[13:49](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=829s)]

---

### Poller implementation `[13:49]`

Separate scheduled job (not in the request thread):

```java
@Scheduled(fixedRateString = "${outbox.polling.interval-ms}") // e.g. 2000
@Transactional
public void pollAndPublish() {
    List<OutboxEvent> events = outboxRepository.findUnpublishedEvents(batchSize);
    for (OutboxEvent event : events) {
        try {
            String topic = event.getAggregateType().toLowerCase() + "-events";
            kafkaTemplate.send(topic, event.getAggregateId(), event.getPayload()).get();
            event.setPublished(true);
            event.setPublishedAt(Instant.now());
            outboxRepository.save(event);
        } catch (Exception e) {
            break; // preserve ordering — do not skip ahead
        }
    }
}
```

Query idea:

```sql
SELECT * FROM outbox_events
WHERE published = false
ORDER BY created_at ASC
LIMIT :batchSize;
```

**Why `break` on failure:** if events 1,2,3 share ordering needs and #1 fails, continuing with #2/#3 breaks order. Stop and retry later.

Timestamp: [[13:49](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=829s)] · [[14:21](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=861s)] · [[14:52](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=892s)] · [[15:22](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=922s)] · [[15:52](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=952s)]

---

### Disadvantages of polling (interview follow-up) `[16:22]`

Interviewers often accept outbox, then ask: “Why not something better than polling?”

| Issue | Detail |
|---|---|
| **Multi-instance** | N app instances ⇒ N pollers. Risks: (1) **duplicate** row processing → use `SELECT … FOR UPDATE SKIP LOCKED`; (2) **ordering** if two pollers pick different rows of the same key → need **ShedLock**-style single-runner coordination |
| **Polling gap / lag** | Event at 10:00:00, poll at 10:00:02 → always at least interval delay |
| **Constant DB load** | Empty outbox still queried forever (CPU + IO) |
| **Table growth / cleanup** | Published rows must be purged or the table balloons |
| **Duplicates** | Publish succeeds but `published=true` update fails → next poll republishes; **consumers must be idempotent** |

Poller can live in the same app (`@Scheduled`) or a **separate** service that only reads outbox + publishes — same idea.

These gaps motivate **CDC / Debezium** in part 2.

Timestamp: [[16:22](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=982s)] · [[16:53](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=1013s)] · [[17:24](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=1044s)] · [[17:56](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=1076s)] · [[18:28](https://www.youtube.com/watch?v=sgWmFGzHpdU&t=1108s)]

---

### Interview questions / gotchas he highlights
- Name **dual-write**; give both failure directions
- Why `@Transactional` + Kafka throw is insufficient (lost ACK)
- Why DB+Kafka 2PC is invalid (Kafka not an XA participant for your DB)
- Outbox = same DB txn for business + outbox; relay is separate
- `aggregate_id` as key for partition ordering
- `published` flag is for polling, not CDC
- Poller must `break` on failure to keep order
- Polling pain: multi-instance, lag, load, cleanup, at-least-once duplicates

---

### Quick revision
- Dual write: DB and Kafka are independent → inconsistency either way
- Reject: transactional rollback on Kafka error; reject: cross-system 2PC
- Outbox: atomic DB writes; async publish from outbox table
- Schema: type → topic, id → key, payload → value; published for pollers
- Demo: `@Transactional` save order+outbox; `@Scheduled` poll unpublished
- Polling cons push you toward CDC (lecture 19)



---

<a id="lec-19"></a>

## 19. Kafka: Outbox Pattern (Part2) - CDC(Debezium) Strategy


[↑ Index](#index) · [Parts](#parts)


> **Video:** [Kafka: Outbox Pattern (Part2) - CDC(Debezium) Strategy](https://www.youtube.com/watch?v=OQRv228F9Dc)

### What this lecture covers
- CDC vs polling: **“don’t ask the DB — the DB tells you”**
- WAL (Postgres) / binlog (MySQL) and how CDC reuses **replication**
- Postgres prep: `wal_level=logical`, tables, **publication** (filter which tables stream)
- Why CDC outbox rows omit `published` / `published_at`
- Kafka Connect + **Debezium** Postgres connector plugin
- Connector properties: filters, slot, `pgoutput`, snapshot, Outbox **EventRouter** transforms
- Demo: insert into outbox → event appears on Kafka with **no application poller**

App write path stays the same as part 1 (`order` + `outbox` in one DB txn); only the **relay** changes.

---

### Recap and CDC idea `[0:00]`

Polling (part 1): scheduler hits `outbox_events` every N seconds — lag, load, multi-instance pain.

**Change Data Capture (CDC):** technique where the database **pushes change notifications** (insert/update/delete) instead of apps polling.

**Debezium:** popular **tool/implementation** of CDC, typically run via **Kafka Connect**.

One-liner: *Don’t ask the database for changes. The database will tell you.*

Timestamp: [[0:00](https://www.youtube.com/watch?v=OQRv228F9Dc&t=0s)] · [[0:30](https://www.youtube.com/watch?v=OQRv228F9Dc&t=30s)] · [[1:02](https://www.youtube.com/watch?v=OQRv228F9Dc&t=62s)] · [[1:32](https://www.youtube.com/watch?v=OQRv228F9Dc&t=92s)]

---

### Focus of this lecture `[1:32]`

Request-path outbox write (order + outbox in one txn) is unchanged from polling. This video focuses on **after** the outbox row lands: how changes reach a process that publishes to Kafka **without a scheduler**.

Timestamp: [[1:32](https://www.youtube.com/watch?v=OQRv228F9Dc&t=92s)] · [[2:02](https://www.youtube.com/watch?v=OQRv228F9Dc&t=122s)] · [[2:32](https://www.youtube.com/watch?v=OQRv228F9Dc&t=152s)]

---

### WAL / binlog and replication `[2:32]`

| DB | Change log |
|---|---|
| Postgres | **WAL** (write-ahead log) |
| MySQL | **binlog** |

Postgres behaviour he describes:
1. Insert/update/delete first appends to **WAL**
2. Then table pages are updated
3. WAL is source of truth for crash recovery
4. Physical replication (primary → replica) ships WAL-style change stream

**CDC reuses replication:** your CDC process registers as another **replication consumer** / follower so the primary also sends the change stream to Debezium (not only to DB replicas).

```mermaid
flowchart LR
  App[App txn] --> DB[(Postgres)]
  DB --> WAL[WAL]
  WAL --> Replica[DB replica]
  WAL --> DBZ[Debezium via Connect]
  DBZ --> K[Kafka topic]
```

Timestamp: [[2:32](https://www.youtube.com/watch?v=OQRv228F9Dc&t=152s)] · [[3:02](https://www.youtube.com/watch?v=OQRv228F9Dc&t=182s)] · [[3:32](https://www.youtube.com/watch?v=OQRv228F9Dc&t=212s)] · [[4:03](https://www.youtube.com/watch?v=OQRv228F9Dc&t=243s)] · [[4:33](https://www.youtube.com/watch?v=OQRv228F9Dc&t=273s)] · [[5:04](https://www.youtube.com/watch?v=OQRv228F9Dc&t=304s)]

---

### Postgres install (if needed) `[5:35]`

Download from postgresql.org for your OS; includes **pgAdmin**. Connect: localhost, port **5432**, user/password set at install. Skip if Postgres already installed.

Timestamp: [[5:35](https://www.youtube.com/watch?v=OQRv228F9Dc&t=335s)] · [[6:06](https://www.youtube.com/watch?v=OQRv228F9Dc&t=366s)] · [[6:38](https://www.youtube.com/watch?v=OQRv228F9Dc&t=398s)]

---

### Critical: `wal_level = logical` `[6:38]`

CDC needs a WAL that carries **logical** row-level metadata (table, columns, before/after), not only physical page offsets.

```sql
SHOW wal_level;
-- if replica:
ALTER SYSTEM SET wal_level = 'logical';
-- restart Postgres
```

| Level | Content (his framing) | Usable for Debezium? |
|---|---|---|
| **replica** (default-ish for physical repl) | Still binary; e.g. “page 5, offset 120 → X→Y” | **No** — CDC can’t map that to table/column |
| **logical** | Binary **+** metadata: table, row id, column, before/after values | **Yes** |

Without logical WAL, CDC setup fails. Same idea for MySQL: enable appropriate binlog format for row-based CDC.

Timestamp: [[6:38](https://www.youtube.com/watch?v=OQRv228F9Dc&t=398s)] · [[7:08](https://www.youtube.com/watch?v=OQRv228F9Dc&t=428s)] · [[7:40](https://www.youtube.com/watch?v=OQRv228F9Dc&t=460s)] · [[8:10](https://www.youtube.com/watch?v=OQRv228F9Dc&t=490s)] · [[8:41](https://www.youtube.com/watch?v=OQRv228F9Dc&t=521s)] · [[9:12](https://www.youtube.com/watch?v=OQRv228F9Dc&t=552s)]

---

### Tables and dropping `published` `[9:12]`

Optional: create DB/tables via SQL or JPA entities (same as polling demo). Slide SQL:

```sql
CREATE DATABASE outbox_cdc;

CREATE TABLE orders (
  id SERIAL PRIMARY KEY,
  order_id VARCHAR(255) UNIQUE NOT NULL,
  quantity INT NOT NULL,
  total_amount DOUBLE PRECISION NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE outbox_events (
  id VARCHAR(36) PRIMARY KEY,
  aggregate_type VARCHAR(255) NOT NULL,
  aggregate_id VARCHAR(255) NOT NULL,
  event_type VARCHAR(255) NOT NULL,
  payload TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
  -- no published / published_at
);
```

CDC outbox columns: id, aggregate_type, aggregate_id, event_type, payload, created_at.
**No** `published` / `published_at` — as soon as the row is inserted, WAL → Debezium → Kafka; no poller flag needed.

Timestamp: [[9:12](https://www.youtube.com/watch?v=OQRv228F9Dc&t=552s)] · [[9:43](https://www.youtube.com/watch?v=OQRv228F9Dc&t=583s)] · [[10:14](https://www.youtube.com/watch?v=OQRv228F9Dc&t=614s)] · [[10:49](https://www.youtube.com/watch?v=OQRv228F9Dc&t=649s)]

---

### Publication = Postgres-side table filter `[10:49]`

A DB may have many tables; you do not want every change streamed.

```sql
CREATE PUBLICATION cdc_publication
  FOR TABLE public.outbox_events;
```

Effect (slides):

```text
INSERT into orders        → NOT in publication → skip
INSERT into outbox_events → IN publication     → stream
UPDATE users             → NOT in publication → skip
```

- In Postgres, user tables live under schema **`public`**
- Publication is a **named filter**: only listed tables’ changes are offered to subscribers
- You can create many publications; each consumer chooses which one to use
- At this point the publication exists even if **nobody** is subscribed yet

Mental model: first-level filter **inside Postgres**.

Timestamp: [[10:49](https://www.youtube.com/watch?v=OQRv228F9Dc&t=649s)] · [[11:19](https://www.youtube.com/watch?v=OQRv228F9Dc&t=679s)] · [[11:51](https://www.youtube.com/watch?v=OQRv228F9Dc&t=711s)] · [[12:24](https://www.youtube.com/watch?v=OQRv228F9Dc&t=744s)] · [[12:55](https://www.youtube.com/watch?v=OQRv228F9Dc&t=775s)] · [[13:27](https://www.youtube.com/watch?v=OQRv228F9Dc&t=807s)] · [[13:59](https://www.youtube.com/watch?v=OQRv228F9Dc&t=839s)] · [[14:30](https://www.youtube.com/watch?v=OQRv228F9Dc&t=870s)]

**Postgres checklist so far:**
1. `wal_level=logical`
2. DB + outbox (and order) tables
3. Publication limited to outbox table

---

### Kafka Connect + Debezium plugin `[14:30]`

Kafka distribution includes **Kafka Connect** (standalone or distributed). Connect:
- Loads **plugins/connectors**
- Can act as a **producer** into Kafka topics

For Postgres outbox → use **Debezium PostgreSQL connector** plugin (MySQL DB → Debezium MySQL plugin).

Setup steps he demos:
1. Download Debezium Postgres connector (e.g. 3.5.0)
2. Under Kafka install dir, create `plugins/` and extract connector there (`debezium-connector-postgres`)
3. In `config/connect-standalone.properties`, set:

```properties
plugin.path=/path/to/kafka/plugins
```

Now Connect knows where to load Debezium from.

Timestamp: [[14:30](https://www.youtube.com/watch?v=OQRv228F9Dc&t=870s)] · [[15:00](https://www.youtube.com/watch?v=OQRv228F9Dc&t=900s)] · [[15:31](https://www.youtube.com/watch?v=OQRv228F9Dc&t=931s)] · [[16:01](https://www.youtube.com/watch?v=OQRv228F9Dc&t=961s)] · [[16:32](https://www.youtube.com/watch?v=OQRv228F9Dc&t=992s)] · [[17:02](https://www.youtube.com/watch?v=OQRv228F9Dc&t=1022s)] · [[17:32](https://www.youtube.com/watch?v=OQRv228F9Dc&t=1052s)] · [[18:02](https://www.youtube.com/watch?v=OQRv228F9Dc&t=1082s)]

---

### Connector properties file `[18:02]`

Create `kafka/config/debezium-postgres-connector.properties` (from slides):

```properties
name=outbox-connector
connector.class=io.debezium.connector.postgresql.PostgresConnector

database.hostname=localhost
database.port=5432
database.user=postgres
database.password=cdctest
database.dbname=outbox_cdc

topic.prefix=cdc
table.include.list=public.outbox_events   # 2nd-level filter (Connect side)

slot.name=debezium_slot
plugin.name=pgoutput                      # decode WAL before send to Debezium
snapshot.mode=initial                     # snapshot existing rows, then stream

publication.autocreate.mode=disabled      # we already created it in Postgres
publication.name=cdc_publication

# Outbox EventRouter SMT (see next section)
transforms=outbox
transforms.outbox.type=io.debezium.transforms.outbox.EventRouter
transforms.outbox.table.field.event.id=id
transforms.outbox.table.field.event.key=aggregate_id
transforms.outbox.table.field.event.payload=payload
transforms.outbox.route.by.field=aggregate_type
transforms.outbox.route.topic.replacement=${routedByValue}-events
```

| Property | Purpose |
|---|---|
| `name` / `connector.class` | Connector identity + Postgres plugin class |
| DB host/port/user/password/dbname | Connection |
| `table.include.list` | e.g. `public.outbox_events` — **second-level filter** |
| `slot.name` | Replication slot Postgres creates/uses |
| `plugin.name=pgoutput` | Decode binary WAL into Debezium-friendly logical events |
| `snapshot.mode=initial` | Snapshot existing rows once, then stream |
| `publication.autocreate.mode=disabled` | Use the publication you already created |
| `publication.name` | Must match Postgres (`cdc_publication`) |

Two filter layers:
1. **Publication** (Postgres): which tables enter the logical stream
2. **`table.include.list`** (connector): belt-and-suspenders if more tables somehow appear

`snapshot.mode=initial`: if outbox already has 100 rows when CDC starts, emit those first, then stream row 101+.

Timestamp: [[18:02](https://www.youtube.com/watch?v=OQRv228F9Dc&t=1082s)] · [[18:33](https://www.youtube.com/watch?v=OQRv228F9Dc&t=1113s)] · [[19:04](https://www.youtube.com/watch?v=OQRv228F9Dc&t=1144s)] · [[19:35](https://www.youtube.com/watch?v=OQRv228F9Dc&t=1175s)] · [[20:06](https://www.youtube.com/watch?v=OQRv228F9Dc&t=1206s)] · [[20:38](https://www.youtube.com/watch?v=OQRv228F9Dc&t=1238s)] · [[21:09](https://www.youtube.com/watch?v=OQRv228F9Dc&t=1269s)] · [[21:40](https://www.youtube.com/watch?v=OQRv228F9Dc&t=1300s)]

---

### Outbox EventRouter transform `[22:10]`

Raw Debezium events are change envelopes. For outbox you want a clean Kafka message: **topic, key, payload**.

| SMT property | Outbox column / effect |
|---|---|
| `table.field.event.id` | `id` — unique Kafka message id |
| `table.field.event.key` | `aggregate_id` — Kafka key |
| `table.field.event.payload` | `payload` — Kafka value |
| `route.by.field` | `aggregate_type` |
| `route.topic.replacement` | `${routedByValue}-events` → e.g. `Order` → **`order-events`** (case depends on stored value; slides use aggregate type + `-events`) |

Type: `io.debezium.transforms.outbox.EventRouter`.

On Connect start, Debezium registers as a **replication follower** using the publication name / slot; wrong publication name → errors.

Start command (slides):

```bash
bin/connect-standalone.sh \
  config/connect-standalone.properties \
  config/debezium-postgres-connector.properties
```

Timestamp: [[22:10](https://www.youtube.com/watch?v=OQRv228F9Dc&t=1330s)] · [[22:41](https://www.youtube.com/watch?v=OQRv228F9Dc&t=1361s)] · [[23:12](https://www.youtube.com/watch?v=OQRv228F9Dc&t=1392s)] · [[23:44](https://www.youtube.com/watch?v=OQRv228F9Dc&t=1424s)] · [[24:17](https://www.youtube.com/watch?v=OQRv228F9Dc&t=1457s)]

```mermaid
sequenceDiagram
  participant App
  participant PG as Postgres
  participant DBZ as Debezium Connect
  participant K as Kafka
  App->>PG: INSERT outbox_events (same txn as order)
  PG->>PG: WAL logical
  PG->>DBZ: replication stream (publication)
  DBZ->>DBZ: EventRouter map columns
  DBZ->>K: produce order-events key=aggregateId value=payload
```

---

### Demo `[24:49]`

1. Controllers + brokers running
2. Start Kafka Connect with the Debezium connector config
3. `INSERT` into `outbox_events` (e.g. aggregate_type `Order`, id/payload for order 200)
4. No poller code — check `order-events` partition log → payload appears
5. Insert another row (300) → another message

App side if using Spring: still `outboxRepository.save` inside `@Transactional` with the order — **no** `@Scheduled` OutboxPoller. Infrastructure (Connect + Debezium) does the publish.

He stresses: Kafka Connect ships with Kafka; you mainly add the Debezium plugin and wire DB ↔ connector properties. Scaling/ops follow Connect’s model rather than home-grown multi-instance pollers.

Timestamp: [[24:49](https://www.youtube.com/watch?v=OQRv228F9Dc&t=1489s)] · [[25:19](https://www.youtube.com/watch?v=OQRv228F9Dc&t=1519s)] · [[25:49](https://www.youtube.com/watch?v=OQRv228F9Dc&t=1549s)] · [[26:20](https://www.youtube.com/watch?v=OQRv228F9Dc&t=1580s)] · [[26:53](https://www.youtube.com/watch?v=OQRv228F9Dc&t=1613s)] · [[27:23](https://www.youtube.com/watch?v=OQRv228F9Dc&t=1643s)] · [[27:54](https://www.youtube.com/watch?v=OQRv228F9Dc&t=1674s)] · [[28:26](https://www.youtube.com/watch?v=OQRv228F9Dc&t=1706s)] · [[28:56](https://www.youtube.com/watch?v=OQRv228F9Dc&t=1736s)]

---

### Polling vs CDC (comparison)

| | Polling | CDC (Debezium) |
|---|---|---|
| Relay | App `@Scheduled` | Kafka Connect + plugin |
| Latency | Poll interval | Near real-time via WAL |
| Empty load | Constant SELECT | Event-driven |
| Multi-instance | You own locking | Connect/connector scaling model |
| `published` column | Required | Not required |
| Ops complexity | Simpler code, harder at scale | More infra (logical WAL, publication, slot) |

---

### Interview questions / gotchas he highlights
- CDC definition vs Debezium as an implementation
- Why `wal_level=logical` (need table/column metadata)
- Publication filters tables at Postgres; `table.include.list` filters again at connector
- Replication slot + `pgoutput` decode path
- `snapshot.mode=initial` for existing rows
- Outbox EventRouter: map columns → topic/key/payload
- App still uses outbox **write** pattern; poller replaced by infrastructure
- No `published` flag when using CDC

---

### Quick revision
- CDC: DB notifies changes; Debezium implements it on Kafka Connect
- Postgres: logical WAL, publication on `outbox_events`, replication slot
- Install Debezium Postgres plugin; set Connect `plugin.path`
- Connector: DB creds, include list, publication name, pgoutput, initial snapshot
- EventRouter turns outbox columns into Kafka topic/key/value
- Insert outbox row → automatic Kafka produce; no scheduler
- Same dual-write fix as part 1; better relay than polling



<a id="part-e"></a>

# Part E — Kafka Streams Foundations

[↑ Index](#index) · [Parts](#parts)

---

<a id="lec-20"></a>

## 20. Kafka Streams Introduction: Problems It Solves in Real Systems


[↑ Index](#index) · [Parts](#parts)


> **Video:** [Kafka Streams Introduction: Problems It Solves in Real Systems](https://www.youtube.com/watch?v=vFXn0RBmxsQ)

### What this lecture covers
- Series position: producer, cluster, consumer/groups done → Streams next
- **Stateless** vs **stateful** processing (interview framing)
- Why plain `@KafkaListener` consumers are a poor fit for stateful work
- Real use cases: real-time aggregation, leaderboards, windowing, joins/enrichment
- Failure modes of DIY state: in-memory maps, MySQL per-event updates, multi-instance partial state
- Punchline: solving those manually reinvents a stream framework — Kafka Streams already provides it
- Prerequisite for later lectures: deep Kafka **consumer** understanding

---

### Where we are in the series `[0:00](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=0s)`

So far: producer setup, cluster, consumer + consumer groups, and internals of how Kafka works.

**Next big topic: Kafka Streams** — he calls it very important.

Mental model of what we have built (also on slides: producer → topic/partition → consumer → process):

```text
Producer ──publish──► Topic / Partition ──read──► Consumer
                                              └── process (e.g. send notification)
```

Slides also sketch the familiar cluster picture: brokers with leaders/followers for `order-events` partitions, heartbeats, active/stand-by controllers — same foundation Streams sits on later.

Before Streams syntax/architecture, this short video only answers: **when is Kafka Streams useful?**

Timestamp: [[0:00](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=0s)] · [[0:30](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=30s)] · [[1:01](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=61s)]

---

### Stateless processing (what we have done so far) `[1:01](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=61s)`

From the plain-consumer flow, slides/notes highlight:

- Each event is processed **independently**
- No memory of previous messages is required
- Output depends on the **current** event only

Example: 10 events → consume one → send notification → next event → same again.

He names this **stateless processing** — what the series has done until now.

Timestamp: [[1:01](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=61s)] · [[1:32](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=92s)]

---

### Stateful processing (what interviews / real systems need) `[2:02](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=122s)`

**Stateful processing:**

- Output depends on the **current event + previous events**
- Must **remember / maintain state** across messages

Plain Kafka consumers are designed around **stateless** independent processing. That design does not naturally cover stateful needs — slides say this will **break** the consumer API for those use cases (you can still bolt state on, but you own all the hard parts).

Interview / day-to-day framing: many real scenarios need state.

Timestamp: [[2:02](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=122s)] · [[2:32](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=152s)] · [[3:03](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=183s)]

---

### Use case 1 — real-time aggregation `[3:03](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=183s)`

**Example:** total revenue **per customer** in real time.

Events arrive over time:

| Event | Effect |
|-------|--------|
| Customer 1 buys ₹50 / $50 | need running total for C1 |
| Customer 2 buys ₹30 / $30 | need running total for C2 |
| Customer 1 buys ₹70 / $70 | C1 total becomes previous + 70 |

Slides target live aggregates like “Customer1: $100, Customer2: $150” as events stream in.

Related: **real-time leaderboard** (user scores/points as problems are solved). He notes Redis sorted sets are a common alternative, but Kafka Streams can do this too.

Examples: User C → 50 points, User A → 35 points (2 problems), User B → 15 points (1 problem).

Timestamp: [[3:03](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=183s)] · [[3:35](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=215s)] · [[4:06](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=246s)]

---

### DIY approach A — in-memory map on a plain consumer `[4:37](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=277s)`

Pattern people try with `@KafkaListener` (aligned with OneNote slide code):

```java
@Component
public class RevenueConsumer {

    private final Map<String, Double> revenueMap = new ConcurrentHashMap<>();

    @KafkaListener(topics = "order-events")
    public void consume(OrderEvent event) {
        revenueMap.merge(
            event.getCustomerId(),
            event.getAmount(),
            Double::sum);
    }
}
```

Flow he describes:

1. Customer1 total $10 → put in map
2. Customer1 another $20 → update map to $30
3. State lives only in the JVM heap

#### Problem 1: application crash `[5:37](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=337s)`

After ~1 lakh events the map holds C1…C100 totals. Crash → **memory gone**.

On restart / reassignment to another node you must **replay from offset 0** to rebuild the map — millions of messages; expensive and slow.

#### Problem 2: multiple instances `[6:09](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=369s)`

`order-events` with 2 partitions, 2 consumers (one partition each):

```text
Consumer-1 (P0) ── own in-memory map (users 1–2)
Consumer-2 (P1) ── own in-memory map (users 3–4)
```

Each instance has **partial** data. There is no built-in shared state. You would need a distributed sharing mechanism yourself.

Timestamp: [[4:37](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=277s)] · [[5:07](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=307s)] · [[5:37](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=337s)] · [[6:09](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=369s)] · [[6:39](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=399s)] · [[7:11](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=431s)]

---

### DIY approach B — store state in MySQL `[7:11](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=431s)`

Instead of memory: for each event, find current total → add amount → save (slide shape):

```java
@KafkaListener(topics = "order-events")
public void consume(OrderEvent event) {
    CustomerRevenue revenue = repository.findById(event.getCustomerId());
    revenue.setAmount(revenue.getAmount() + event.getAmount());
    repository.save(revenue);
}
```

```text
per Kafka event ≈ 1 SELECT + 1 UPDATE (network I/O)
```

At **1 lakh events/sec** → ~1 lakh selects + 1 lakh updates/sec → **DB becomes the bottleneck**.

So persistence “fixes” crash recovery but kills throughput for hot aggregations.

Timestamp: [[7:11](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=431s)] · [[7:42](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=462s)] · [[8:12](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=492s)]

---

### Use case 2 — window operations `[8:44](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=524s)`

Aggregation was only one problem. Interviewer stretch: “total revenue in the **last 5 minutes** only.”

With a plain consumer you must:

1. Track timestamps yourself
2. Expire old entries yourself
3. Keep only the rolling 5-minute window

With multiple instances / partitions again: each consumer sees only a **partial** window (P0 vs P1). You still need distributed state sharing.

Timestamp: [[8:44](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=524s)] · [[9:14](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=554s)] · [[9:44](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=584s)]

---

### Use case 3 — joining / enriching topics `[9:44](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=584s)`

Classic enrichment:

1. From **order** event, take `customerId`
2. Join with **customer-profile** topic to attach customer name

```text
order-events ──join──► customer-profile ──► enriched order
```

#### DIY join with plain consumers `[10:14](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=614s)`

Maintain an in-memory map of customer profiles as profile events arrive; look up on each order.

Same failure modes return:

| Issue | Effect |
|-------|--------|
| App crash | Map lost → rebuild by replaying profiles from offset 0 |
| Multiple consumers | Each holds only profiles from its partition(s) |

#### Co-partitioning / missing key example `[11:46](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=706s)`

Both topics have P0 and P1 (slide naming):

```text
Consumer-A → P0 of order-events + P0 of customer-profile  (profiles C1, C2)
Consumer-B → P1 of order-events + P1 of customer-profile  (profiles C3, C4)
```

Order on A’s P0 needs a **customer entry maintained by B** → that profile lives on B’s map. **No local lookup.** You must build **distributed state sharing** yourself.

Timestamp: [[9:44](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=584s)] · [[10:14](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=614s)] · [[10:44](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=644s)] · [[11:14](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=674s)] · [[11:46](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=706s)] · [[12:17](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=737s)] · [[12:49](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=769s)]

---

### Punchline — you would reinvent a stream framework `[12:49](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=769s)`

Manually solving all of this means building:

- State management
- Windowing
- Joins
- Crash recovery (rebuild state)
- Scaling (partitions divided among worker nodes)

→ You end up creating a **stream processing framework**.

**Kafka Streams already provides these capabilities.**

Be clear **which scenarios** Streams helps with: real-time aggregation, windowing, joins (and more).

Next lecture: **Kafka Streams architecture**.

Timestamp: [[12:49](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=769s)] · [[13:19](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=799s)] · [[13:49](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=829s)]

---

### Prerequisite he stresses `[13:49](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=829s)`

Strongly recommends solid Kafka **consumer** internals first — Streams reuses the same consumer infrastructure. Connecting those dots makes Streams easier.

Timestamp: [[13:49](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=829s)] · [[14:19](https://www.youtube.com/watch?v=vFXn0RBmxsQ&t=859s)]

---

### Interview questions / gotchas he highlights
- Distinguish **stateless** (current event only) vs **stateful** (current + history)
- Why in-memory maps fail: crash → replay from zero; multi-instance → partial maps
- Why MySQL-per-event fails at high QPS: DB becomes network bottleneck
- Windowing + joins amplify the same state / sharing problems
- DIY endgame = inventing a stream framework; Streams is that framework as a client library
- Leaderboards: Redis ZSET is common, but Streams can also solve it
- Join across co-assigned partitions still fails without shared state when the needed key lives on another instance

### Quick revision
- Plain consumers excel at **independent, one-event-at-a-time** work
- Stateful needs: aggregates, windows, joins, leaderboards
- In-memory state dies on crash; rebuild needs full replay
- Multi-partition consumers hold **partial** state unless you share it
- External DB updates per event do not scale for hot paths
- Kafka Streams exists so you do not hand-roll state, windows, joins, recovery, scale
- Next: Streams **architecture** (topology, tasks, etc.)
- Prerequisite: consumer architecture deeply understood



---

<a id="lec-21"></a>

## 21. Kafka Streams Architecture Explained | Topology, Sub-Topology, Tasks etc


[↑ Index](#index) · [Parts](#parts)


> **Video:** [Kafka Streams Architecture Explained | Topology, Sub-Topology, Tasks etc](https://www.youtube.com/watch?v=es1tHLQhgTE)

### What this lecture covers
- Prerequisites: consumer setup + Streams intro (why Streams)
- What a **stream** / stream processing is vs batch
- Kafka Streams as a **client JAR**, not a separate cluster
- **Topology** as a DAG (source → processors → sink)
- Stateless vs stateful topology (RocksDB + changelog)
- Topology shapes: linear, branching, multi-source join
- **Task** = unit of parallelism; events within a task are sequential
- Why “each task has the complete topology” is **incomplete** → **sub-topology** + **repartition**
- Product-wise count example forcing repartition
- How tasks are named / counted per sub-topology × partitions
- RocksDB per task + **changelog** for crash recovery
- Startup flow vs plain consumer (group coordinator, StreamsPartitionAssignor, restore, process, commit)

> Note: The same OneNote PDF also contains the **Setup** walkthrough used in lecture 22 (deps, properties, topology code, live validation). Architecture concepts live here; hands-on setup is the next video.

---

### Prerequisites `[0:00](https://www.youtube.com/watch?v=es1tHLQhgTE&t=0s)`

1. Kafka **consumer** setup / flow — Streams reuses consumer architecture
2. Streams **introduction** — why you need Streams (stateful problems)

Kafka Streams reuses much of Kafka’s consumer architecture and underlying framework. If you’re comfortable with consumers, Streams becomes much easier.

Architecture first; creating streams / processors comes later.

Timestamp: [[0:00](https://www.youtube.com/watch?v=es1tHLQhgTE&t=0s)] · [[0:32](https://www.youtube.com/watch?v=es1tHLQhgTE&t=32s)] · [[1:03](https://www.youtube.com/watch?v=es1tHLQhgTE&t=63s)]

---

### What is a stream? Stream processing? `[1:03](https://www.youtube.com/watch?v=es1tHLQhgTE&t=63s)`

- A **stream** has no start and no end; events keep arriving
  `order-events: [Order1] → [Order2] → [Order3] → … → [never ends]`
- **Stream processing** = process events **as they arrive**, continuously, in real time — not a batch job at 3 PM

Timestamp: [[1:03](https://www.youtube.com/watch?v=es1tHLQhgTE&t=63s)] · [[1:33](https://www.youtube.com/watch?v=es1tHLQhgTE&t=93s)]

---

### What is Kafka Streams? `[1:33](https://www.youtube.com/watch?v=es1tHLQhgTE&t=93s)`

**Kafka Streams is a client library** for building stream-processing applications on top of Kafka.

Critical interview point:

- It is **not** a separate cluster / infra product you deploy beside Kafka
- It is a **JAR** you add to your application; the framework comes with that dependency

> Note: You still need a Kafka cluster for topics, but Streams apps are ordinary clients (like producers/consumers), not “Kafka Streams brokers.”

Timestamp: [[1:33](https://www.youtube.com/watch?v=es1tHLQhgTE&t=93s)] · [[2:03](https://www.youtube.com/watch?v=es1tHLQhgTE&t=123s)]

---

### Topology — heart of Streams `[2:34](https://www.youtube.com/watch?v=es1tHLQhgTE&t=154s)`

He urges: **do not skip topology** — without it, later syntax/processors will not click.

**Topology** = logical flow of how data moves and is processed from **source topic(s)** to **sink topic(s)**.

- Shape: **DAG** (directed acyclic graph)
- Data flows one direction — **no loops / cycles**
- Defined **once** at application startup; after that Streams executes it forever

#### Factory assembly-line analogy `[3:34](https://www.youtube.com/watch?v=es1tHLQhgTE&t=214s)`

```text
raw material → cut → paint → package → ship
   SOURCE        PROCESSORS (steps)      SINK
```

Why a **graph** (not only a line)? Multiple sources, multiple sinks, joins, branches — still acyclic.

Timestamp: [[2:34](https://www.youtube.com/watch?v=es1tHLQhgTE&t=154s)] · [[3:04](https://www.youtube.com/watch?v=es1tHLQhgTE&t=184s)] · [[3:34](https://www.youtube.com/watch?v=es1tHLQhgTE&t=214s)] · [[4:05](https://www.youtube.com/watch?v=es1tHLQhgTE&t=245s)] · [[4:36](https://www.youtube.com/watch?v=es1tHLQhgTE&t=276s)]

---

### Source, processors, sink `[4:36](https://www.youtube.com/watch?v=es1tHLQhgTE&t=276s)`

| Piece | Role (from slides) |
|-------|---------------------|
| **Source** | Entry point; reads from one or more Kafka topics; **no parent**; deserializes bytes → key/value; forwards to child processors |
| **Processors** | Business logic / transformations (filter, map, group, …); receive from parent, process, forward to children |
| **Sink** | Exit point; **no child**; serializes key/value → bytes; writes records to a Kafka topic |

Data moves step1 → step2 → step3 → sink.

#### Stateless vs stateful topology `[6:10](https://www.youtube.com/watch?v=es1tHLQhgTE&t=370s)`

- **Stateless:** transform and forward; no lasting local state
- **Stateful:** some processor steps store state — Kafka Streams stores data **locally in RocksDB** and keeps it fault-tolerant through **changelog topics** (covered more later)

```text
Stateless:  Source → Processors → Sink
Stateful:   Source → Processors (+ State Store in RocksDB) → Sink
```

Timestamp: [[4:36](https://www.youtube.com/watch?v=es1tHLQhgTE&t=276s)] · [[5:09](https://www.youtube.com/watch?v=es1tHLQhgTE&t=309s)] · [[5:40](https://www.youtube.com/watch?v=es1tHLQhgTE&t=340s)] · [[6:10](https://www.youtube.com/watch?v=es1tHLQhgTE&t=370s)] · [[6:41](https://www.youtube.com/watch?v=es1tHLQhgTE&t=401s)] · [[7:12](https://www.youtube.com/watch?v=es1tHLQhgTE&t=432s)]

---

### Topology is fixed at startup `[7:12](https://www.youtube.com/watch?v=es1tHLQhgTE&t=432s)`

- Define topology in configuration / code
- On application start, Streams **reads** that topology
- After Streams is running, topology is **not changed** — it runs forever with that definition

Timestamp: [[7:12](https://www.youtube.com/watch?v=es1tHLQhgTE&t=432s)] · [[7:43](https://www.youtube.com/watch?v=es1tHLQhgTE&t=463s)]

---

### Topology shape examples `[7:43](https://www.youtube.com/watch?v=es1tHLQhgTE&t=463s)`

**1. Linear**

```text
SOURCE(order-events) → FILTER → MAP → SINK(filtered-orders)
```

**2. Branching**

```text
SOURCE(order-events) ─┬─ FILTER (>=1000) → SINK(high-value-orders)
                      └─ FILTER (<1000)  → SINK(low-value-orders)
```

**3. Multi-source join**

```text
SOURCE(order-events) ─┐
                      ├─ JOIN → SINK(enriched-orders)
SOURCE(payment-events)┘
```

Agenda for this video: architecture only — do **not** get stuck on how to create sources, filter/map syntax, or sink wiring yet. Those come in later lectures.

Timestamp: [[7:43](https://www.youtube.com/watch?v=es1tHLQhgTE&t=463s)] · [[8:13](https://www.youtube.com/watch?v=es1tHLQhgTE&t=493s)] · [[8:44](https://www.youtube.com/watch?v=es1tHLQhgTE&t=524s)] · [[9:16](https://www.youtube.com/watch?v=es1tHLQhgTE&t=556s)] · [[9:46](https://www.youtube.com/watch?v=es1tHLQhgTE&t=586s)] · [[10:17](https://www.youtube.com/watch?v=es1tHLQhgTE&t=617s)]

---

### Task — unit of parallelism `[10:17](https://www.youtube.com/watch?v=es1tHLQhgTE&t=617s)`

**Task** = smallest unit of parallelism in Kafka Streams.

- Parallelism = many tasks running in parallel
- **Within one task**, processing is **not** parallel — events are processed **one by one**

Early (simplified) slide statement he later corrects:

1. Each task has the **complete** topology
2. Number of tasks ≈ number of partitions of the source
3. Each task runs **one** partition

Example: `order-events` with P0, P1 → max **2 tasks**, each with source/processors/sink (and its **own RocksDB** if stateful).

```text
Task1: order-events P0 → processors → RocksDB₁ → sink
Task2: order-events P1 → processors → RocksDB₂ → sink
```

Timestamp: [[10:17](https://www.youtube.com/watch?v=es1tHLQhgTE&t=617s)] · [[10:48](https://www.youtube.com/watch?v=es1tHLQhgTE&t=648s)] · [[11:20](https://www.youtube.com/watch?v=es1tHLQhgTE&t=680s)] · [[11:50](https://www.youtube.com/watch?v=es1tHLQhgTE&t=710s)] · [[12:20](https://www.youtube.com/watch?v=es1tHLQhgTE&t=740s)] · [[12:50](https://www.youtube.com/watch?v=es1tHLQhgTE&t=770s)]

---

### Correction — “complete topology per task” is not fully true `[13:22](https://www.youtube.com/watch?v=es1tHLQhgTE&t=802s)`

Experienced Streams users will object. He agrees: that line is **wrong / incomplete**.

Enter **sub-topology** — easy to miss; many engineers skip it.

When **repartition** is required, one big topology is **internally split** into multiple **sub-topologies**.

Timestamp: [[13:22](https://www.youtube.com/watch?v=es1tHLQhgTE&t=802s)] · [[13:53](https://www.youtube.com/watch?v=es1tHLQhgTE&t=833s)] · [[14:26](https://www.youtube.com/watch?v=es1tHLQhgTE&t=866s)]

---

### Motivating example — product-wise order count `[14:26](https://www.youtube.com/watch?v=es1tHLQhgTE&t=866s)`

Goal: counts by **product ID** (P1 → 50 orders, P2 → 100, …).

Source events are keyed by **order ID**, not product ID. Product ID is only inside the value JSON:

```json
{ "orderId": "O-1", "customerId": "C-1", "productId": "P-1" }
```

#### Problem without repartition `[15:26](https://www.youtube.com/watch?v=es1tHLQhgTE&t=926s)`

Product `P-1` orders can sit on **both** partitions of `order-events`:

| Partition | Example | P-1 orders seen locally |
|-----------|---------|-------------------------|
| P0 | O-1, O-3 (both P-1) | 2 |
| P1 | O-2 (P-1) | 1 |

Topology (simplified):

```text
source(order-events) → selectKey(productId) → groupByKey → count → sink
```

If each task owns one partition and “holds the full topology”:

- Task1 (P0) thinks P-1 count = 2
- Task2 (P1) thinks P-1 count = 1

**Neither has the global truth** — aggregation count is distributed across tasks and wrong.

You need repartition so **all orders for the same product ID** land on the **same partition → same task**.

Timestamp: [[14:26](https://www.youtube.com/watch?v=es1tHLQhgTE&t=866s)] · [[14:56](https://www.youtube.com/watch?v=es1tHLQhgTE&t=896s)] · [[15:26](https://www.youtube.com/watch?v=es1tHLQhgTE&t=926s)] · [[15:56](https://www.youtube.com/watch?v=es1tHLQhgTE&t=956s)] · [[16:26](https://www.youtube.com/watch?v=es1tHLQhgTE&t=986s)] · [[16:56](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1016s)] · [[17:26](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1046s)] · [[17:56](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1076s)] · [[18:28](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1108s)] · [[18:59](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1139s)]

---

### How repartition fixes it `[19:29](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1169s)`

Insert a **repartition** step (`selectKey` by product ID):

```text
source(order-events)
  → selectKey(productId)   ← repartition boundary
  → groupByKey → count → sink(product-order-counts)
```

#### Internally: sub-topology 0 `[19:29](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1169s)`

```text
Sub-topology 0:
  source: order-events          (key=orderId, value=order)
  processor: selectKey(productId)
  sink: <internal-repartition-topic>   (key=productId, value=order)
```

Framework creates an **internal repartition topic**. Configuration (partition count, ISR, etc.) matches the **source** topic (here P0, P1).

Producer originally used key = **order ID**. After repartition, key = **product ID**, same value. Same keys hash to the **same** partition → all P-1 events land together.

#### Internally: sub-topology 1 `[23:33](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1413s)`

```text
Sub-topology 1:
  source: <repartition-topic>
  processors: groupByKey → count
  sink: product-order-counts
```

You only declare the **topology**; **sub-topologies** are an **internal** concept — engineers miss them because they never write them explicitly. When a processor requires repartition, the framework auto-creates the repartition topic and splits the topology.

Timestamp: [[19:29](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1169s)] · [[20:00](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1200s)] · [[20:31](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1231s)] · [[21:01](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1261s)] · [[21:31](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1291s)] · [[22:01](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1321s)] · [[22:32](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1352s)] · [[23:03](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1383s)] · [[23:33](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1413s)] · [[24:03](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1443s)] · [[24:35](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1475s)] · [[25:06](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1506s)]

---

### Walkthrough after repartition `[25:06](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1506s)`

- Before: order-ID keys → P-1 events split across partitions
- After: product-ID keys → all P-1 events in one repartition partition
- Downstream task reading that partition sees count = 3 (not 2+1)

```mermaid
flowchart LR
  OE[order-events keyed by orderId] --> ST0[Sub-topology 0 selectKey]
  ST0 --> RT[repartition topic keyed by productId]
  RT --> ST1[Sub-topology 1 groupByKey count]
  ST1 --> OUT[product-order-counts]
```

Timestamp: [[25:06](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1506s)] · [[25:36](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1536s)] · [[26:06](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1566s)] · [[26:36](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1596s)] · [[27:06](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1626s)]

---

### Reframed task definition `[27:06](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1626s)`

> **Each task has a complete sub-topology for a specific partition.**

- #tasks = for each partition of a source topic in a sub-topology, **1 task** is created

Pause exercise he sets: given cluster + topology with repartition, draw sub-topologies and count tasks.

#### Worked example `[27:38](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1658s)`

Cluster: `order-events` with P0, P1.

Topology:

```text
source(order-events)
  → repartition by productId
  → groupByKey → count
  → sink(product-order-counts)
```

| Sub-topology | Source | Steps | Sink |
|--------------|--------|-------|------|
| 0 | order-events | selectKey(productId) | internal repartition topic (also 2 partitions) |
| 1 | repartition topic | groupByKey, count | product-order-counts |

#### Tasks created `[29:41](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1781s)`

| Task id | Meaning | Reads |
|---------|---------|-------|
| 0_0 / Task00 | sub-topology 0, partition 0 | order-events P0 |
| 0_1 / Task01 | sub-topology 0, partition 1 | order-events P1 |
| 1_0 / Task10 | sub-topology 1, partition 0 | repartition P0 |
| 1_1 / Task11 | sub-topology 1, partition 1 | repartition P1 |

**Rule:** for each sub-topology, #tasks = #partitions of **that sub-topology’s source topic**.

Four tasks are then **distributed** across Streams application instances / stream threads (e.g. Spring Boot app with `num.stream.threads=2`):

```text
Thread-1: Task00 + Task10   (each with own RocksDB)
Thread-2: Task01 + Task11
```

Timestamp: [[27:06](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1626s)] · [[27:38](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1658s)] · [[28:08](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1688s)] · [[28:39](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1719s)] · [[29:11](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1751s)] · [[29:41](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1781s)] · [[30:11](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1811s)] · [[30:42](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1842s)] · [[31:12](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1872s)] · [[31:42](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1902s)] · [[32:12](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1932s)] · [[32:43](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1963s)] · [[33:14](https://www.youtube.com/watch?v=es1tHLQhgTE&t=1994s)] · [[33:46](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2026s)]

---

### RocksDB per task + changelog recovery `[33:46](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2026s)`

- RocksDB = key-value file/database store **on disk**
- Each task that needs state keeps **its own RocksDB**
- 4 tasks → 4 RocksDB stores

Example from slides: Task00’s order-store holds state for partition P0 of order-events; Task10’s count-store holds state for partition P0 of the repartition topic.

#### Crash problem `[34:50](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2090s)`

RocksDB is on **local disk**. If the machine dies or rebalance moves the task, the new instance does **not** have those local files.

#### Answer: changelog topics `[36:21](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2181s)`

On every RocksDB write, Streams also publishes to a **changelog** topic (internally created by the framework).

When a task moves, Streams creates a new RocksDB and **replays the changelog** to restore state.

```mermaid
flowchart LR
  Task -->|"update state"| RocksDB
  Task -->|"mirror change"| ChangelogTopic
  NewHost -->|"restore"| ChangelogTopic
  NewHost -->|"rebuild"| RocksDB2[RocksDB on new disk]
```

#### Naming / partitioning of changelogs `[39:56](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2396s)`

| Store name | Changelog topic | Partitions |
|------------|-----------------|------------|
| `order-store` (sub-topology 0) | `order-store-changelog` | same as that store’s source (# = source partitions) |
| `count-store` (sub-topology 1) | `count-store-changelog` | same as repartition source partitions |

Task `0_0` writes changelog partition P0; task `0_1` writes P1 — aligned with the partition the task processes.

Agenda: high-level picture — repartition, topology, sub-topology, RocksDB, changelog — not every edge case yet.

Timestamp: [[33:46](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2026s)] · [[34:19](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2059s)] · [[34:50](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2090s)] · [[35:20](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2120s)] · [[35:50](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2150s)] · [[36:21](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2181s)] · [[36:51](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2211s)] · [[37:23](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2243s)] · [[37:54](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2274s)] · [[38:24](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2304s)] · [[38:55](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2335s)] · [[39:25](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2365s)] · [[39:56](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2396s)] · [[40:27](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2427s)] · [[40:59](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2459s)] · [[41:29](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2489s)] · [[42:01](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2521s)] · [[42:32](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2552s)] · [[43:03](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2583s)]

---

### End-to-end startup / processing flow `[43:03](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2583s)`

Mostly the **same** as Kafka consumer; differences called out below.

Example `application.id` / group: `stream-analytics`.

#### Steps (aligned with OneNote numbered flow)

1. **Stream starts** wanting to join group `stream-analytics`
2. **Find group coordinator** via `__consumer_offsets` — `hash(groupId) % 50` → partition → leader broker (same as consumers)
3. Request metadata (broker ↔ partition leaders) as needed
4. **Join group** with that coordinator
5. Coordinator waits for members (`group.initial.rebalance.delay.ms`), picks a **group leader** instance; leader runs **StreamsPartitionAssignor**
6. Fetch last committed offset for the task’s source partition
7. Coordinator looks up offsets in `__consumer_offsets`
8. **Restore RocksDB** from matching changelog partition (new / after rebalance)
9. Check metadata and talk to leader of the source partition
10. Fetch records from leaders
11. Process through the task’s sub-topology
12. Commit offsets
13. Coordinator writes new offsets to `__consumer_offsets`
14. Continuous poll loop → back to fetch/process

#### Streams-specific: StreamsPartitionAssignor `[45:06](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2706s)`

Consumers: assign **topic partitions** to consumer instances.

Streams: assign **tasks** to stream instances.

What the assignor does (from slides):

1. Discover topology
2. Create sub-topologies
3. Create tasks
4. Auto-create internal topics (repartition, changelogs)
5. Distribute tasks to stream instances
6. Group leader sends assignment to coordinator
7. Coordinator distributes to all members

Example (1 sub-topology, 3 partitions, 2 stream threads):

```text
S1 StreamThread-1: Task0_0(P0), Task0_1(P1)
S2 StreamThread-2: Task0_2(P2)
```

**Core difference vs consumer:** partition assignment → **task** assignment; plus **changelog restore** before processing.

Timestamp: [[43:03](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2583s)] · [[43:34](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2614s)] · [[44:05](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2645s)] · [[44:35](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2675s)] · [[45:06](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2706s)] · [[45:36](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2736s)] · [[46:08](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2768s)] · [[46:39](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2799s)] · [[47:09](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2829s)] · [[47:40](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2860s)] · [[48:10](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2890s)] · [[48:40](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2920s)] · [[49:11](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2951s)] · [[49:41](https://www.youtube.com/watch?v=es1tHLQhgTE&t=2981s)] · [[50:12](https://www.youtube.com/watch?v=es1tHLQhgTE&t=3012s)]

---

### Closing advice `[50:12](https://www.youtube.com/watch?v=es1tHLQhgTE&t=3012s)`

Rewatch for sub-topology + changelog. Mental model:

> You only write a **topology**. Internally Streams splits into **sub-topologies**, creates tasks, repartition/changelog topics, and runs them.

Next lecture: **setup**. After that: processors (filter, group, count, …).

Timestamp: [[50:12](https://www.youtube.com/watch?v=es1tHLQhgTE&t=3012s)] · [[50:43](https://www.youtube.com/watch?v=es1tHLQhgTE&t=3043s)] · [[51:14](https://www.youtube.com/watch?v=es1tHLQhgTE&t=3074s)]

---

### Interview questions / gotchas he highlights
- Streams = **client library / JAR**, not a Streams “cluster”
- Topology = DAG from sources to sinks; defined once at startup
- Task = unit of parallelism; within a task, sequential processing
- “One task = full topology” is wrong once **repartition** creates **sub-topologies**
- You declare topology only; sub-topology is internal
- Tasks are created **per sub-topology × source partitions**, then assigned to stream threads
- RocksDB is local; durability/recovery via **changelog** topics
- Consumer group join is the same; assignment unit is **task**, not bare partition
- After assign: restore state from changelog, then fetch/process/commit
- StreamsPartitionAssignor creates internal topics and distributes tasks

### Quick revision
- Stream = unbounded events; process as they arrive
- Topology = source → processors → sink (DAG)
- Task = smallest parallel unit; one partition of one sub-topology’s source
- Repartition when aggregation key ≠ current key
- Sub-topology 0 ends at repartition topic; sub-topology 1 starts from it
- Changelog backs RocksDB across rebalance/crash
- `application.id` ≈ consumer group id for Streams
- Next: hands-on setup validating this architecture



---

<a id="lec-22"></a>

## 22. Kafka Streams Setup


[↑ Index](#index) · [Parts](#parts)


> **Video:** [Kafka Streams Setup](https://www.youtube.com/watch?v=PBeE2k5LEBs)

### What this lecture covers
- Minimal Spring Boot Streams setup: dependency, properties, `@EnableKafkaStreams`, topology bean
- Agenda: **validate architecture** (topology / sub-topology / tasks / repartition / changelog) — not processor syntax yet
- Demo topology: filter → repartition by productId → groupByKey → count → sink
- Mental exercise: predict sub-topologies, topics, and task count before running
- Live cluster + producer + Streams app; inspect topics, group assignment, RocksDB dirs, changelog, output
- Naming: task `0_0` = sub-topology 0, partition 0

Demo code (repo): `code/EventDrivenArchitecture/kafka-streams-demo/`
Key files: `OrderStreamTopology.java`, `application.properties`, `KafkaStreamsDemoApplication.java`

---

### Agenda and mindset `[0:00](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=0s)`

Previous lecture covered architecture. This lecture:

1. Set up Kafka Streams
2. **Double-check** that runtime matches topology / sub-topology / task / repartition / changelog understanding

Do **not** obsess over processor API details yet.

Timestamp: [[0:00](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=0s)] · [[0:30](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=30s)]

---

### 1) Dependency — Streams is a JAR `[0:30](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=30s)`

Add Kafka Streams (plus Spring Kafka if using Spring Boot). Streams is “just a JAR” on top of Kafka clients.

From the OneNote setup / demo `pom.xml`:

```xml
<dependency>
  <groupId>org.springframework.kafka</groupId>
  <artifactId>spring-kafka</artifactId>
</dependency>
<dependency>
  <groupId>org.apache.kafka</groupId>
  <artifactId>kafka-streams</artifactId>
</dependency>
```

Timestamp: [[0:30](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=30s)]

---

### 2) `application.properties` `[1:02](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=62s)`

Streams sits on consumer infrastructure — config looks familiar.

| Property | Role |
|----------|------|
| Server port / app name | Ordinary Spring Boot |
| `spring.kafka.streams.application-id` | Like a **consumer group id** (demo: `order-analytics`) |
| `bootstrap-servers` | Connect for metadata / produce-consume |
| `num.stream.threads` | How many stream threads (processing instances) in **this** JVM (demo: `2`) — tasks are shared across them |
| `state.dir` | Local disk path for RocksDB files (demo: `/tmp/kafka-streams`) |

Demo / OneNote file:

```properties
server.port=8090
spring.application.name=kafka-streams-demo
spring.kafka.streams.application-id=order-analytics
spring.kafka.streams.bootstrap-servers=localhost:9092
spring.kafka.streams.properties[num.stream.threads]=2
spring.kafka.streams.properties[state.dir]=/tmp/kafka-streams
```

> Note: He may say `/temp/kafka-streams` verbally; the repo and OneNote use `/tmp/kafka-streams` (usual Unix temp). Same idea.

Timestamp: [[1:02](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=62s)] · [[1:34](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=94s)] · [[2:05](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=125s)]

---

### 3) `@EnableKafkaStreams` `[2:05](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=125s)`

On the Spring Boot main class — loads Streams-related beans (`StreamsBuilder`, etc.).

```java
@SpringBootApplication
@EnableKafkaStreams
public class KafkaStreamsDemoApplication {
  public static void main(String[] args) {
    SpringApplication.run(KafkaStreamsDemoApplication.class, args);
  }
}
```

Timestamp: [[2:05](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=125s)]

---

### 4) Define the topology only `[2:36](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=156s)`

All **you** write is the topology. Framework handles changelog, repartition topics, sub-topologies.

#### Topology under test `[3:06](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=186s)`

```text
order-events (source)
  → filter (totalAmount > 100)
  → repartition by productId
  → groupByKey → count   (RocksDB: product-count-store)
  → product-counts (sink)
```

Aligned with OneNote / repo `OrderStreamTopology` (bean may be commented `@Bean` in the repo while other demos are active — enable it for this lecture’s topology):

```java
@Configuration
public class OrderStreamTopology {

  private static final ObjectMapper objectMapper = new ObjectMapper();

  @Bean
  public KStream<String, String> orderCountTopology(StreamsBuilder builder) {
    KStream<String, String> orderStream = builder.stream(
        "order-events", Consumed.with(Serdes.String(), Serdes.String()));

    KStream<String, String> highValueOrders = orderStream.filter((key, value) -> {
      try {
        Order order = objectMapper.readValue(value, Order.class);
        return order.getTotalAmount() != null && order.getTotalAmount() > 100;
      } catch (Exception e) {
        return false;
      }
    });

    // Re-key by productId → triggers REPARTITION topic
    KStream<String, String> productKeyedOrders =
        highValueOrders.selectKey((oldKey, value) -> {
          try {
            return objectMapper.readValue(value, Order.class).getProductId();
          } catch (Exception e) {
            return "UNKNOWN";
          }
        });

    KTable<String, Long> productCounts = productKeyedOrders
        .groupByKey(Grouped.with(Serdes.String(), Serdes.String()))
        .count(Materialized.as("product-count-store"));

    productCounts.toStream()
        .mapValues(String::valueOf)
        .to("product-counts", Produced.with(Serdes.String(), Serdes.String()));

    return orderStream;
  }
}
```

`Order` POJO fields (from slides): `orderId`, `customerId`, `productId`, `quantity`, `totalAmount`, `status`.

Cluster starting point: `order-events` with **3 partitions** (P0–P2). Producers write into that topic.

> Note: OneNote shows `public void orderCountTopology(...)`; Spring Kafka Streams typically expects a non-void return (`KStream`/`KTable`) for the topology bean — the repo returns `orderStream`. Prefer the repo shape.

Timestamp: [[2:36](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=156s)] · [[3:06](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=186s)] · [[3:36](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=216s)] · [[4:07](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=247s)] · [[4:38](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=278s)] · [[5:10](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=310s)] · [[5:42](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=342s)]

---

### Predict before running `[6:13](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=373s)`

He asks you to pause and derive sub-topologies + topics from the topology (OneNote “Expectation” diagram).

#### Sub-topology 0

```text
source: order-events
  → filter > 100
  → selectKey(productId)   // repartition boundary
sink: internal repartition topic  (3 partitions — same as source)
```

#### Sub-topology 1

```text
source: repartition topic
  → groupByKey → count  (store: product-count-store)
sink: product-counts
```

#### Extra Kafka topics

| Topic | Why |
|-------|-----|
| Repartition topic | Created for `selectKey` / group boundary |
| `…-product-count-store-changelog` | Backs RocksDB; **3** partitions (matches store’s source) |
| `product-counts` | Output sink — partition count is **independent** (you create it; can be 2, 3, 6, …) |

Internal names are prefixed with **application id** `order-analytics`:

- `order-analytics-product-count-store-repartition`
- `order-analytics-product-count-store-changelog`

#### Task count `[8:47](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=527s)`

| Sub-topology | Source partitions | Tasks |
|--------------|-------------------|-------|
| 0 | order-events × 3 | `0_0`, `0_1`, `0_2` |
| 1 | repartition × 3 | `1_0`, `1_1`, `1_2` |

**Total = 6 tasks**, assigned across **2 stream threads**.

Timestamp: [[6:13](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=373s)] · [[6:44](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=404s)] · [[7:16](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=436s)] · [[7:46](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=466s)] · [[8:16](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=496s)] · [[8:47](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=527s)] · [[9:19](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=559s)] · [[9:49](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=589s)]

---

### Live demo — clean cluster and start infra `[10:19](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=619s)`

Steps he runs (OneNote “Lets Test”):

1. Clean old broker/controller logs so state is fresh
2. New cluster UUID; wire into controller/broker properties
3. Start Kafka cluster (2 brokers in the slide checklist; earlier playlist used 2 controllers + 2 brokers in KRaft)
4. Start the **producer** app → creates `order-events` with **3** partitions

```bash
bin/kafka-topics.sh --bootstrap-server localhost:9092 --describe --topic order-events
```

Example leadership (his numbering): broker id=3 → partitions 0 and 2; broker id=4 → partition 1.

```bash
bin/kafka-topics.sh --bootstrap-server localhost:9092 --list
```

At this point: essentially **`order-events`** (+ `__consumer_offsets` may already exist) — **no Streams internals yet**.

Timestamp: [[10:19](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=619s)] · [[10:49](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=649s)] · [[11:22](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=682s)] · [[12:43](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=763s)] · [[13:14](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=794s)] · [[13:47](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=827s)] · [[14:17](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=857s)] · [[14:48](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=888s)] · [[15:18](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=918s)] · [[15:48](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=948s)] · [[16:18](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=978s)] · [[16:49](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1009s)]

---

### Start Streams — internal topics appear `[17:21](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1041s)`

After Streams app starts, `--list` shows (OneNote):

- `__consumer_offsets`
- `order-events`
- `order-analytics-product-count-store-changelog`
- `order-analytics-product-count-store-repartition`

Matches the architecture prediction.

Timestamp: [[17:21](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1041s)] · [[17:52](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1072s)] · [[18:22](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1102s)] · [[18:52](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1132s)]

---

### Validate task ↔ thread assignment `[19:22](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1162s)`

```bash
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --group order-analytics --describe
```

Example assignment from OneNote:

| Thread | Owns |
|--------|------|
| Thread1 | order-events P0, P2; repartition P0 |
| Thread2 | order-events P1; repartition P1, P2 |

Six work units (3× `order-events` + 3× repartition) across **2 stream threads** — confirms 6 tasks / 2 threads.

Timestamp: [[19:22](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1162s)] · [[19:52](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1192s)] · [[20:22](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1222s)] · [[20:55](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1255s)] · [[21:25](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1285s)] · [[21:55](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1315s)] · [[22:28](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1348s)] · [[22:58](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1378s)]

---

### Publish an event and follow the path `[23:29](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1409s)`

1. Producer publishes order-created → lands on e.g. `order-events` **P0** with key **`order-1`** (order id)
2. Sub-topology 0 task for P0: filter → repartition → write to repartition topic
3. After repartition, **key becomes product id**; which repartition partition is chosen by that new key (check all three if unsure)
4. In his demo, data appeared on repartition **P0** with key = product id, same payload

Inspect with log dump (slide commands):

```bash
bin/kafka-dump-log.sh --deep-iteration --print-data-log \
  --files /tmp/broker1-logs/order-events-0/00000000000000000000.log
```

Small detail he stresses: **key change is the whole point of repartition**.

Timestamp: [[23:29](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1409s)] · [[24:00](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1440s)] · [[24:33](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1473s)] · [[25:04](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1504s)] · [[25:36](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1536s)] · [[26:07](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1567s)] · [[26:37](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1597s)] · [[27:07](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1627s)] · [[27:40](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1660s)]

---

### Inspect local RocksDB layout `[27:40](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1660s)`

Under `state.dir` / application id, e.g. `/tmp/kafka-streams/order-analytics/`:

Directories / task folders for:

```text
0_0, 0_1, 0_2   // sub-topology 0 → order-events P0–P2
1_0, 1_1, 1_2   // sub-topology 1 → repartition P0–P2
```

Each task has its own store files (binary key-value; not human-readable). Count store holds productId → count.

Changelog mirrors updates (repartition P0 activity → changelog P0, etc.):

```bash
bin/kafka-dump-log.sh --deep-iteration --print-data-log \
  --files /tmp/broker1-logs/order-analytics-product-count-store-changelog-0/00000000000000000000.log
```

Sink `product-counts` also receives output (check the broker that leads that partition):

```bash
bin/kafka-dump-log.sh --deep-iteration --print-data-log \
  --files /tmp/broker2-logs/product-counts-0/00000000000000000000.log
```

Timestamp: [[27:40](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1660s)] · [[28:11](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1691s)] · [[28:43](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1723s)] · [[29:15](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1755s)] · [[29:47](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1787s)] · [[30:20](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1820s)] · [[30:50](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1850s)]

---

### Takeaway `[30:50](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1850s)`

You only authored the topology (source, filter, selectKey, group/count, sink). Internally:

- Sub-topologies
- Repartition + changelog topics
- Six tasks named `subtopology_partition`
- Assignment across stream threads
- Local RocksDB per task

Efficiency as a Streams engineer comes from understanding that internal story, not only the DSL.

Syntax of each operator is deferred to later lectures; this setup validates architecture.

Timestamp: [[30:50](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1850s)] · [[31:21](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1881s)] · [[31:53](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1913s)] · [[32:23](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1943s)] · [[32:53](https://www.youtube.com/watch?v=PBeE2k5LEBs&t=1973s)]

---

### Interview questions / gotchas he highlights
- `application-id` ≈ group id for Streams
- `num.stream.threads` = threads in this process; tasks are shared among them
- `state.dir` = RocksDB on local disk
- You write topology; framework creates repartition/changelog/sub-topologies
- Sink topic partition count need **not** match source
- Task name `X_Y` → sub-topology X, partition Y
- After `selectKey`, **key** in the repartition topic is the new key (product id), not order id
- Internal topic names include application id + store name
- Agenda of setup video ≠ mastering DSL — it is architecture verification

### Quick revision
- Dep: `kafka-streams` (+ Spring Kafka)
- `@EnableKafkaStreams` + `StreamsBuilder` topology bean
- Filter → repartition → count store → sink
- 3-partition source + repartition boundary ⇒ 2 sub-topologies × 3 = **6 tasks**
- Internal topics appear only after Streams starts
- Inspect group describe, `/tmp/kafka-streams`, changelog, output topic
- Next: KStream vs KTable vs GlobalKTable (source types)



---

<a id="lec-23"></a>

## 23. Kafka Streams | KStream vs KTable vs GlobalKTable


[↑ Index](#index) · [Parts](#parts)


> **Video:** [Kafka Streams | KStream vs KTable vs GlobalKTable](https://www.youtube.com/watch?v=rWGwCu7P4-g)

### What this lecture covers
- Topology’s **source** side: three ways to read topics
- **KStream** — every record is an independent event (no latest-per-key state at source)
- **KTable** — latest value per key in RocksDB + still forwards each update through the pipeline
- Why keep state: **joins / lookups** and **interactive queries**
- No priority of KTable over KStream on cold start; join can be null if order arrives first
- Fresh startup vs rebalance/restore (changelog rebuild ≠ “read KTable first”)
- **Co-partitioning** required for KStream–KTable joins
- **GlobalKTable** — full topic on every app instance; no changelog; for small reference data; **read-first**
- When to pick each; SerDes deferred to next lecture

Demo code: `code/EventDrivenArchitecture/kafka-streams-demo/.../sourcetypes/SourceTypesTopology.java`

---

### Context — focusing on the source `[0:00](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=0s)`

Prerequisite: if architecture is clear, the major part of Streams is writing a **topology**; the rest is framework-managed.

Topology has **3 parts**: Source → Processors → Sink.

This lecture: **source only** — how records enter the pipeline.

Source roles (recap from slides): entry point; reads one or more topics; no parent; deserializes bytes → key/value; forwards to children.

Three source types:

| Type | API | Interview weight |
|------|-----|------------------|
| **KStream** | `builder.stream(...)` | Very high vs KTable |
| **KTable** | `builder.table(...)` | Very high vs KStream |
| **GlobalKTable** | `builder.globalTable(...)` | Common in production for reference data |

All three can feed the same kind of topology downstream; difference is how the source treats records / state.

Timestamp: [[0:00](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=0s)] · [[0:30](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=30s)] · [[1:00](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=60s)]

---

### KStream — independent events `[1:30](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=90s)`

**Definition:** each record from the source topic (partition) is treated as an **independent event**.

Example — same order id, three status updates on one partition:

| Offset | Key | Status |
|--------|-----|--------|
| 0 | 001 | CREATED |
| 1 | 001 | SHIPPED |
| 2 | 001 | DELIVERED |

KStream:

- Does **not** remember that 001 was seen before
- Sees **three separate** events
- Forwards each into the pipeline

**Use KStream when each record matters** (every change is a first-class event; no “latest only” semantics at the source).

Timestamp: [[1:30](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=90s)] · [[2:00](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=120s)] · [[2:32](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=152s)] · [[3:03](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=183s)]

---

### KStream code shape `[3:34](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=214s)`

`StreamsBuilder` is injected by the framework after `@EnableKafkaStreams` (no manual `new`). `.stream()` creates a KStream.

```java
@Configuration
public class SourceTypesTopology {

  @Bean
  public KStream<String, String> kstreamDemo(StreamsBuilder builder) {
    KStream<String, String> orders = builder.stream(
        "order-events",
        Consumed.with(Serdes.String(), Serdes.String()));

    orders.peek((k, v) -> System.out.println("[KStream] key=" + k + " value=" + v));

    orders.to("order-events-output",
        Produced.with(Serdes.String(), Serdes.String()));

    return orders; // Spring Kafka Streams bean should not be void
  }
}
```

Points he / slides make:

- Kafka stores **bytes**; `Consumed.with` / SerDes tell how to interpret key & value when reading
- `Produced.with` does the reverse for the sink
- Multi-topic:
  `builder.stream(List.of("order-events", "payment-events"), Consumed.with(...))`
- SerDes get a dedicated later video — for now treat as “string key / string value”
- Processor/sink (`peek`, `to`) are only for demo; focus remains on source

Demo: start producer + Streams → event printed; output topic `order-events-output` appears.

Timestamp: [[3:34](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=214s)] · [[4:04](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=244s)] · [[4:34](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=274s)] · [[5:05](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=305s)] · [[5:36](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=336s)] · [[6:09](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=369s)] · [[6:39](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=399s)] · [[7:10](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=430s)] · [[7:41](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=461s)] · [[8:12](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=492s)] · [[8:42](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=522s)] · [[9:12](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=552s)] · [[9:46](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=586s)] · [[10:17](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=617s)] · [[10:49](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=649s)] · [[11:19](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=679s)]

---

### KTable — latest state per key `[11:50](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=710s)`

**Definition:** represents the **latest state of each key**. Topic is materialized into **RocksDB** and updated continuously per key.

Same three events for order 001:

| Event | RocksDB after update | Also |
|-------|----------------------|------|
| CREATED | 001 → CREATED | forward through processors → sink |
| SHIPPED | 001 → SHIPPED | forward again |
| DELIVERED | 001 → DELIVERED | forward again |

**Do not mix these up:**

1. Each update still flows through the **full topology** (like KStream)
2. **Additionally**, the source keeps latest-per-key state in RocksDB

So KTable ≠ “only emit final state once.” Changelog-style updates still propagate; the table is the **materialized latest view**.

Timestamp: [[11:50](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=710s)] · [[12:21](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=741s)] · [[12:52](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=772s)] · [[13:22](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=802s)] · [[13:53](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=833s)] · [[14:23](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=863s)] · [[14:54](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=894s)]

---

### KTable code shape `[14:54](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=894s)`

`.table()` parameters (slides): source topic, key/value SerDes, **Materialized** (store name + key/value Serdes because RocksDB also stores bytes).

```java
@Bean
public KTable<String, String> ktableDemo(StreamsBuilder builder) {
  KTable<String, String> orders = builder.table(
      "order-events",
      Consumed.with(Serdes.String(), Serdes.String()),
      Materialized.<String, String, KeyValueStore<Bytes, byte[]>>as("order-events-store")
          .withKeySerde(Serdes.String())
          .withValueSerde(Serdes.String()));

  orders.toStream()
      .peek((k, v) -> System.out.println("[KTable] key=" + k + " value=" + v))
      .to("order-events-output", Produced.with(Serdes.String(), Serdes.String()));

  return orders;
}
```

Details:

- `Materialized.as("order-events-store")` names the RocksDB / state store
- RocksDB also stores **bytes** → SerDes for store key/value
- `KeyValueStore` flavor now; **window stores** later (e.g. last 5 minutes)
- KTable has no direct `to()` / `peek()` → `toStream()` then sink

Demo observations after start + one publish:

- Topic `order-analytics-order-events-store-changelog` (app id + store name)
- Local RocksDB under `/tmp/kafka-streams/order-analytics/.../order-events-store`

Matches architecture lecture: every named store gets a changelog.

Timestamp: [[14:54](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=894s)] · [[15:25](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=925s)] · [[15:56](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=956s)] · [[16:27](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=987s)] · [[16:57](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1017s)] · [[17:27](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1047s)] · [[17:57](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1077s)] · [[18:28](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1108s)] · [[18:59](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1139s)] · [[19:29](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1169s)] · [[20:00](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1200s)] · [[20:34](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1234s)] · [[21:05](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1265s)] · [[21:35](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1295s)]

---

### Why maintain RocksDB if every event still flows? `[21:35](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1295s)`

Doubt: KTable still sends every update through the topology like KStream — so why store latest state?

#### Advantage 1 — lookups / joins in the pipeline `[23:06](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1386s)`

Without a table, both sides as KStreams:

```text
T1: customer SJ → Delhi     (processed, forgotten)
T2: customer SJ → Bangalore (processed, forgotten)
T3: order SJ + laptop       — need city → nothing left to look up
```

With **order = KStream**, **customer = KTable**:

```text
T1: customer → RocksDB SJ=Delhi (+ pipeline)
T2: customer → RocksDB SJ=Bangalore (+ pipeline)
T3: order joins local customer store → Bangalore
```

At T3 the join needs SJ’s **current** city. Without RocksDB the customer records already flowed past — gone. With RocksDB, look up Bangalore and enrich the order.

#### Advantage 2 — interactive queries `[25:40](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1540s)`

Expose REST endpoints that query the **local state store** for latest key values — no external DB. (Deep dive later with RocksDB.)

Timestamp: [[21:35](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1295s)] · [[22:06](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1326s)] · [[22:36](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1356s)] · [[23:06](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1386s)] · [[23:37](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1417s)] · [[24:07](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1447s)] · [[24:38](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1478s)] · [[25:09](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1509s)] · [[25:40](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1540s)] · [[26:10](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1570s)] · [[26:41](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1601s)]

---

### Gotcha — does KTable get priority over KStream? `[26:41](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1601s)`

Scenario: order KStream joins customer KTable. Does Streams load **all** customer data first so joins never miss?

**No** — but distinguish two situations (OneNote table):

| Situation | Behaviour |
|-----------|-----------|
| **Fresh startup** (no changelog yet) | KStream and KTable records arrive **in parallel** → processed in arrival order → **NO priority** for KTable → early order → **null** join |
| **Restoration / rebalance** (RocksDB gone, changelog present) | Before any new source records: task **reads changelog** (not “KTable source first”) → rebuilds RocksDB → **then** processes new records |

**Exception — rebalance / restore:** when a task is assigned, Streams **restores RocksDB from changelog first** (architecture lecture). That is recovery, **not** “KTable always wins over KStream” on live traffic.

Timestamp: [[26:41](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1601s)] · [[27:11](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1631s)] · [[27:41](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1661s)] · [[28:11](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1691s)] · [[28:41](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1721s)] · [[29:12](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1752s)] · [[29:43](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1783s)] · [[30:14](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1814s)]

---

### Gotcha — co-partitioning for KStream–KTable join `[30:14](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1814s)`

Setup:

- Order topic + customer topic, each **2 partitions**
- `num.stream.threads=2` → tasks split

Typical assignment:

```text
StreamThread-1 Task1: Order P0 + Customer P0  → local RocksDB slice A
StreamThread-2 Task2: Order P1 + Customer P1  → local RocksDB slice B
```

If order key `SJ` lands on task1 but customer `SJ` lives only on task2’s store → **join fails** (tasks cannot read each other’s RocksDB).

#### Co-partitioning requirements `[33:45](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2025s)`

KStream and KTable work seamlessly only when:

1. **Same partition count** on both topics
2. **Same key / partition strategy** — e.g. both keyed by customer id

Then `SJ` on orders and `SJ` on customers always hash to the **same partition number** → same task’s local store.

Worked example (slides):

```text
orders (2 partitions, key=customerId):
  P0: SJ → laptop, SJ → phone
  P1: RJ → tablet, RJ → mouse

customers (2 partitions, key=customerId):
  P0: SJ → Delhi
  P1: RJ → Bangalore

Task1: Order P0 + Customer P0 → SJ join works
Task2: Order P1 + Customer P1 → RJ join works
```

If co-partitioning is impossible → use **GlobalKTable** (next).

Timestamp: [[30:14](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1814s)] · [[30:44](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1844s)] · [[31:14](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1874s)] · [[31:44](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1904s)] · [[32:14](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1934s)] · [[32:44](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1964s)] · [[33:14](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=1994s)] · [[33:45](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2025s)] · [[34:15](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2055s)] · [[34:46](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2086s)] · [[35:17](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2117s)] · [[35:49](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2149s)] · [[36:23](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2183s)]

---

### GlobalKTable — when co-partitioning fails `[36:23](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2183s)`

Same problem restated with **countries** (IN→India, US→United States) joined to orders:

- Task1 has countries P0 (maybe only IN)
- Task2 has countries P1 (US)
- Order needing US on task1 → local miss → join fails

Often reference topics **cannot** share partitioning with the stream.

#### What GlobalKTable does `[38:55](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2335s)`

- Each **Kafka Streams application instance** loads **all partitions** of the global table topic into a **shared global RocksDB**
- Extra **global stream thread** reads all partitions
- **All tasks / stream threads in that instance** can query that shared store
- Another app instance does the same independently (its own full copy)

```text
App instance 1 (num.stream.threads=2)
  ├── StreamThread-1 Task1: Order P0
  ├── StreamThread-2 Task2: Order P1
  └── Global Stream Thread → Countries P0+P1 → shared RocksDB
       (all tasks in this instance can query it)

App instance 2
  └── its own full Global RocksDB copy of countries
```

#### When to use `[41:31](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2491s)`

Use GlobalKTable for **small, relatively static reference** data — every instance keeps a **complete local copy**:

- Countries
- Currency codes
- Configuration / lookup tables

Do **not** use for large, high-churn topics.

#### Read-first behavior `[42:02](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2522s)`

On startup, for GlobalKTable only:

```text
Application Start
  → Restore / create GlobalKTable first (all partitions)
  → THEN start StreamThreads
```

1. Global stream thread reads **ALL** partitions of the global topic
2. Builds the global RocksDB
3. **No changelog** for the global store (small dataset → full re-read of source topic is OK)
4. **Only after** this completes do stream threads start

This “read first” behaviour is **only for GlobalKTable**, not for regular KTable.

Timestamp: [[36:23](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2183s)] · [[36:53](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2213s)] · [[37:24](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2244s)] · [[37:54](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2274s)] · [[38:24](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2304s)] · [[38:55](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2335s)] · [[39:26](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2366s)] · [[39:57](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2397s)] · [[40:28](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2428s)] · [[40:58](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2458s)] · [[41:31](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2491s)] · [[42:02](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2522s)] · [[42:32](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2552s)] · [[43:04](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2584s)]

---

### GlobalKTable code + no changelog `[43:04](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2584s)`

`.globalTable()` parameters mirror `.table()`: topic, SerDes, Materialized (store name + Serdes).

```java
@Bean
public KStream<String, String> globalKTableDemo(StreamsBuilder builder) {
  GlobalKTable<String, String> countries = builder.globalTable(
      "countries",
      Consumed.with(Serdes.String(), Serdes.String()),
      Materialized.<String, String, KeyValueStore<Bytes, byte[]>>as("countries-store")
          .withKeySerde(Serdes.String())
          .withValueSerde(Serdes.String()));

  KStream<String, String> orders = builder.stream(
      "order-events", Consumed.with(Serdes.String(), Serdes.String()));

  // key mapper extracts join key from order → look up in global table
  KStream<String, String> enriched = orders.join(
      countries,
      (orderId, orderJson) -> /* countryCode from JSON */,
      (orderJson, countryName) -> orderJson + " | country=" + countryName);

  enriched.to("order-enriched-with-country",
      Produced.with(Serdes.String(), Serdes.String()));

  return enriched;
}
```

Join details are processor-topic for later; demo extracts `countryCode` from JSON via `ObjectMapper` / `JsonNode`.

Demo check:

- Local RocksDB `countries-store` exists
- **`countries-store-changelog` is NOT created**

#### Why no changelog? `[45:49](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2749s)`

1. On every start / instance, Streams **re-reads all partitions** of the original topic (`countries`) to rebuild the global store anyway
2. Global tables are meant for **small** datasets — full re-read is acceptable
3. A changelog that also held all keys would duplicate work without the “restore only my partition” benefit that partitioned KTable stores get

> Note: This matches Kafka’s design: GlobalKTable state is restored from the **source topic**, not a changelog; regular KTable stores use changelogs for partition-scoped restore.

Timestamp: [[43:04](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2584s)] · [[43:36](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2616s)] · [[44:08](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2648s)] · [[44:49](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2689s)] · [[45:19](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2719s)] · [[45:49](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2749s)] · [[46:19](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2779s)] · [[46:49](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2809s)] · [[47:21](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2841s)] · [[47:51](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2871s)] · [[48:21](https://www.youtube.com/watch?v=rWGwCu7P4-g&t=2901s)]

---

### Comparison table (revision aid)

| | KStream | KTable | GlobalKTable |
|--|---------|--------|--------------|
| API | `stream()` | `table()` | `globalTable()` |
| Semantics | Independent events | Latest value per key | Full latest table, broadcast |
| Local state at source | No | Partitioned RocksDB | Full RocksDB per **app instance** |
| Changelog topic | N/A | Yes | **No** |
| Startup priority | Parallel with others | Parallel with KStream | **Loads first**, then stream threads |
| Join with stream | Needs co-partitioning if other side is KTable | Needs co-partitioning with stream | No co-partitioning needed |
| Best for | Event logs, every change | Updatable entities, joinable dimension (same keying) | Small reference / lookup data |

---

### Interview questions / gotchas he highlights
- KStream vs KTable is a frequent interview question
- KTable still forwards **every** update; RocksDB is the latest-per-key **view**
- Why state: joins + interactive queries
- No live-traffic priority for KTable over KStream; early order → null join
- Rebalance restore from changelog ≠ “read KTable source first”
- Co-partitioning: same partition count + same key for KStream–KTable joins
- Tasks cannot share each other’s RocksDB
- GlobalKTable: full copy per instance; small static data only (countries, currency, config)
- GlobalKTable: no changelog; read-first on startup
- SerDes deep dive is the next lecture

### Quick revision
- Source types: stream / table / globalTable
- KStream = every record independent
- KTable = latest per key in RocksDB + changelog + still emits updates
- Co-partition for stream–table joins
- GlobalKTable when keys/partitions cannot align
- Global = small reference data; full reload from source topic
- Next: SerDes (serialization / deserialization) in depth



<a id="part-f"></a>

# Part F — Streams SerDes, Processors & Windowing

[↑ Index](#index) · [Parts](#parts)

---

<a id="lec-24"></a>

## 24. Kafka Streams SerDes Deep Dive | Serialization, Deserialization & Error Handling


[↑ Index](#index) · [Parts](#parts)


> **Video:** [Kafka Streams SerDes Deep Dive | Serialization, Deserialization & Error Handling](https://www.youtube.com/watch?v=8I7O6oFWy9g)

### What this lecture covers
- What a **Serde** is (serializer + deserializer in one object) and why Streams needs it
- Five places in a topology that cross a bytes boundary (topic read/write, repartition, RocksDB read/write)
- Built-in Serdes (`String`, `Long`, `Integer`, …)
- Serde **priority**: default (application.properties) vs explicit (`Consumed` / `Produced` / `Materialized`)
- Why defaults are rarely enough in Streams pipelines (types change mid-topology)
- Custom JSON Serde: Serializer → Deserializer → Serde wrapper; usage with `Consumed` / `Produced`
- Deserialization failure modes and three handlers: log-and-fail, log-and-continue, custom
- Serialization / production failure modes and default vs custom production exception handlers

---

### Recap and agenda `[0:00]`

Previous lectures covered **sources**: `builder.stream(...)`, `builder.table(...)`, `builder.globalTable(...)`, and when to use each. This lecture goes one level deeper into **Serdes** — the object you pass whenever Streams must convert between Java types and bytes.

Slide recap of source syntax (explicit Serdes everywhere):

```java
// KStream — deserialize from topic
KStream<String, String> orders = builder.stream(
    "source-topic-name",
    Consumed.with(Serdes.String(), Serdes.String()));

// KTable — topic + RocksDB materialization Serdes
KTable<String, String> ordersTable = builder.table(
    "source-topic-name",
    Consumed.with(Serdes.String(), Serdes.String()),
    Materialized.<String, String, KeyValueStore<Bytes, byte[]>>as("RocksDB-store-name")
        .withKeySerde(Serdes.String())
        .withValueSerde(Serdes.String()));

// GlobalKTable — same idea; full copy of the topic into local state
GlobalKTable<String, String> countries = builder.globalTable(
    "source-topic-name",
    Consumed.with(Serdes.String(), Serdes.String()),
    Materialized.<String, String, KeyValueStore<Bytes, byte[]>>as("RocksDB-store-name")
        .withKeySerde(Serdes.String())
        .withValueSerde(Serdes.String()));
```

Timestamp: [[0:00](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=0s)]

---

### What is a Serde? `[0:31]`

**Serde** = **Ser**ializer + **De**serializer in one package.

| Piece | Direction | Role |
|---|---|---|
| **Serializer** | Java object → `byte[]` | Used when writing |
| **Deserializer** | `byte[]` → Java object | Used when reading |
| **Serde** | Both | Holds both objects; Streams picks the right one |

Same concepts as plain Kafka producers/consumers — Streams just needs them in more places because state and internal topics are also byte stores.

Timestamp: [[0:31](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=31s)]

---

### Why Streams needs Serdes — five byte boundaries `[1:03]`

Kafka topics and **RocksDB** both store **bytes**. Topology shape:

```
Source → Processor nodes → Sink
```

Whenever you **read or write** a Kafka topic or RocksDB, you need Serdes.

| # | Place | Direction | Need |
|---|---|---|---|
| 1 | **Source** (read input topic) | bytes → object | Deserializer |
| 2 | **Sink** (write output topic) | object → bytes | Serializer |
| 3 | **Repartition** (internal topic between sub-topologies) | object → bytes (write) / bytes → object (read) | Both |
| 4 | **RocksDB write** (KTable / GlobalKTable / aggregations like `count`) | object → bytes | Serializer |
| 5 | **RocksDB read** (e.g. join lookup) | bytes → object | Deserializer |

```mermaid
flowchart TB
  T[Kafka topic bytes] -->|deserialize| S[Source]
  S --> P[Processors]
  P -->|serialize| SK[Sink topic bytes]
  P -->|serialize| R[Repartition topic]
  R -->|deserialize| P2[Downstream sub-topology]
  P -->|serialize| DB[(RocksDB)]
  DB -->|deserialize| J[Join / stateful ops]
```

Rule of thumb from the lecture: **any read/write of topic or RocksDB ⇒ Serde required.**

Timestamp: [[1:03](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=63s)] · [[1:36](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=96s)] · [[2:06](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=126s)] · [[2:37](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=157s)] · [[3:07](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=187s)]

---

### Built-in Serdes `[3:07]`

Kafka Streams ships ready-made Serdes, including:

| Serde | Java type |
|---|---|
| `Serdes.String()` | `String` |
| `Serdes.Long()` | `Long` |
| `Serdes.Integer()` | `Integer` |
| `Serdes.Double()` | `Double` |
| `Serdes.Float()` | `Float` |
| `Serdes.Short()` | `Short` |
| `Serdes.Boolean()` | `Boolean` |
| `Serdes.ByteArray()` | `byte[]` |
| `Serdes.Bytes()` | `org.apache.kafka.common.utils.Bytes` |
| `Serdes.UUID()` | `UUID` |

Internally each Serde exposes `.serializer()` and `.deserializer()` — write uses serializer, read uses deserializer.

Timestamp: [[3:07](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=187s)] · [[3:38](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=218s)]

---

### Serde priority: default vs explicit `[4:09]`

Everything in Kafka is a **key–value** pair → you need Serdes for **both** key and value.

#### Low priority — default Serdes in `application.properties`

```properties
# Slide / Spring Boot style (inner class uses $)
spring.kafka.streams.properties.default.key.serde=org.apache.kafka.common.serialization.Serdes$StringSerde
spring.kafka.streams.properties.default.value.serde=org.apache.kafka.common.serialization.Serdes$StringSerde
```

**Advantage:** minimal source code — `builder.stream("topic")` without `Consumed.with(...)`.

**Without defaults**, every boundary needs explicit key/value Serdes (source, RocksDB `Materialized`, sink, etc.).

```java
// With defaults configured — minimal (slide contrast)
KStream<String, String> orders = builder.stream("source-topic-name");

KTable<String, String> ordersTable = builder.table(
    "source-topic-name",
    Materialized.<String, String, KeyValueStore<Bytes, byte[]>>as("RocksDB-store-name"));

GlobalKTable<String, String> countries = builder.globalTable(
    "source-topic-name",
    Materialized.<String, String, KeyValueStore<Bytes, byte[]>>as("RocksDB-store-name"));

// Without defaults — must be explicit every time
KStream<String, String> ordersExplicit = builder.stream(
    "orders",
    Consumed.with(Serdes.String(), Serdes.String()));
```

Timestamp: [[4:09](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=249s)] · [[4:40](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=280s)] · [[5:10](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=310s)] · [[5:40](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=340s)] · [[6:10](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=370s)]

#### Why defaults are rarely used in Streams `[6:41]`

A Streams pipeline often **changes types** between source and sink:

```
Source:  key=String, value=String (Order JSON)
         ↓  processors (count, mapValues, …)
Sink:    key=String, value=Long   (order count)
```

One global default cannot cover every boundary when key/value types diverge mid-topology.

His recommendation: **prefer explicit Serdes everywhere**; treat defaults as rare (only when every boundary truly shares the same key/value types).

#### High priority — explicit Serdes `[8:13]`

Explicit always wins over defaults:

```java
KStream<String, String> orders = builder.stream(
    "orders",
    Consumed.with(Serdes.String(), Serdes.String()));

orders.to(
    "orders-out",
    Produced.with(Serdes.String(), Serdes.String()));

// RocksDB / KTable materialization
Materialized.<String, String, KeyValueStore<Bytes, byte[]>>as("store")
    .withKeySerde(Serdes.String())
    .withValueSerde(Serdes.String());
```

| Priority | Mechanism | When it applies |
|---|---|---|
| **High** | Explicit `Consumed` / `Produced` / `Materialized` / `Grouped` | That specific boundary |
| **Low** | `default.key.serde` / `default.value.serde` | Only if nothing explicit is set |

Timestamp: [[6:41](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=401s)] · [[7:12](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=432s)] · [[7:43](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=463s)] · [[8:13](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=493s)] · [[8:43](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=523s)] · [[9:13](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=553s)]

---

### Custom objects — JSON Serde `[9:13]`

Built-ins cover primitives/strings. For `Order`, `Customer`, etc. use a **JSON Serde**.

Framework already provides one (e.g. Spring Kafka `JsonSerde`). He still walks through building your own to show the three pieces.

#### Step 1 — Serializer `[9:43]`

```java
public class JsonSerializer<T> implements Serializer<T> {
    private final ObjectMapper mapper = new ObjectMapper();

    @Override
    public byte[] serialize(String topic, T data) {
        if (data == null) return null;
        try {
            return mapper.writeValueAsBytes(data); // object → bytes
        } catch (Exception e) {
            throw new SerializationException(e);
        }
    }
}
```

Serializer already receives the typed object — no target `Class` needed.

Timestamp: [[9:43](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=583s)] · [[10:15](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=615s)] · [[10:45](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=645s)]

#### Step 2 — Deserializer `[10:45]`

Deserializer needs an extra piece: **which target class** to build from bytes.

```java
public class JsonDeserializer<T> implements Deserializer<T> {
    private final ObjectMapper mapper = new ObjectMapper();
    private final Class<T> targetType;

    public JsonDeserializer(Class<T> targetType) {
        this.targetType = targetType;
    }

    @Override
    public T deserialize(String topic, byte[] data) {
        if (data == null) return null;
        try {
            return mapper.readValue(data, targetType); // bytes → T
        } catch (Exception e) {
            throw new SerializationException(e);
        }
    }
}
```

| Direction | Needs target `Class`? | Why |
|---|---|---|
| Serialize | No | Object is already typed |
| Deserialize | **Yes** | Bytes alone do not say “Order vs Payment” |

Timestamp: [[10:45](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=645s)] · [[11:15](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=675s)] · [[11:45](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=705s)] · [[12:15](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=735s)]

#### Step 3 — Combine into a Serde `[12:46]`

```java
public class JsonSerde<T> implements Serde<T> {
    private final JsonSerializer<T> serializer = new JsonSerializer<>();
    private final JsonDeserializer<T> deserializer;

    public JsonSerde(Class<T> type) {
        this.deserializer = new JsonDeserializer<>(type);
    }

    @Override public Serializer<T> serializer() { return serializer; }
    @Override public Deserializer<T> deserializer() { return deserializer; }
}
```

The Serde itself is just a holder. Real work lives in serialize/deserialize.

> Note: Prefer Spring’s `org.springframework.kafka.support.serializer.JsonSerde` (or Confluent Avro Serdes with Schema Registry) in production rather than hand-rolling Jackson Serdes, unless you need custom logic.

Timestamp: [[12:46](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=766s)] · [[13:16](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=796s)] · [[13:47](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=827s)]

#### Using the custom Serde `[13:47]`

```java
Serde<Order> orderSerde = new JsonSerde<>(Order.class);

KStream<String, Order> orders = builder.stream(
    "order-events",
    Consumed.with(Serdes.String(), orderSerde)); // consume → deserializer

// Slide demo: filter then sink with same custom Serde
orders.filter((key, order) -> order.getTotalAmount() > 100)
      .to("order-events-output",
          Produced.with(Serdes.String(), orderSerde)); // produce → serializer
```

`Consumed.with` → framework calls Serde’s **deserializer**.
`Produced.with` → framework calls Serde’s **serializer**.

> Note: Framework already ships a JSON Serde (e.g. Spring Kafka `JsonSerde`). Hand-rolling is for understanding / custom logic only.

Timestamp: [[13:47](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=827s)] · [[14:17](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=857s)] · [[14:48](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=888s)] · [[15:19](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=919s)] · [[15:49](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=949s)]

---

### Deserialization failures `[15:49]`

#### When deserialization fails `[16:21]`

Examples:

1. **Wrong type** — topic holds JSON Order, you deserialize as `Long` (tries to read JSON as 8-byte long).
2. **Corrupted / invalid payload** — garbage bytes, truncated JSON, schema mismatch.

```mermaid
flowchart LR
  T[Topic bytes] --> D[Deserializer]
  D -->|OK| R[Record continues]
  D -->|Exception| H[DeserializationExceptionHandler]
  H -->|FAIL| X[Stream thread dies]
  H -->|CONTINUE| S[Skip record]
```

Timestamp: [[15:49](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=949s)] · [[16:21](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=981s)] · [[16:51](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=1011s)]

#### Three handling strategies `[17:21]`

Internally, record deserialization catches the exception and delegates to a **DeserializationExceptionHandler**.

| Strategy | Class / approach | Behaviour | Trade-off |
|---|---|---|---|
| **1. Log and fail** (default) | `LogAndFailExceptionHandler` | Log, throw → **stream thread dies**; if all threads die → app dies | Safe; stops poison-pill silently advancing |
| **2. Log and continue** | `LogAndContinueExceptionHandler` | Log, **skip** bad record, process next | Bad record **lost forever** — he does not recommend casually |
| **3. Custom** | Implement `DeserializationExceptionHandler` | Your logic: fail, continue, DLT then continue, threshold, etc. | Full control |

```properties
# Default (even if omitted):
spring.kafka.streams.properties[default.deserialization.exception.handler]=\
  org.apache.kafka.streams.errors.LogAndFailExceptionHandler

# Skip forever (use carefully):
spring.kafka.streams.properties[default.deserialization.exception.handler]=\
  org.apache.kafka.streams.errors.LogAndContinueExceptionHandler
```

With `num.stream.threads=2`: one bad deserialize can kill one thread; when both die, the application is down.

Timestamp: [[17:21](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=1041s)] · [[17:51](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=1071s)] · [[18:22](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=1102s)] · [[18:53](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=1133s)]

#### Custom deserialization handler `[19:25]`

Demo pattern: count errors; **CONTINUE** until a max, then **FAIL**.

```java
public class CustomDeserializationHandler implements DeserializationExceptionHandler {
    private long maxErrors;
    private static final AtomicLong errorCount = new AtomicLong(0);

    @Override
    public DeserializationHandlerResponse handle(
            ProcessorContext context,
            ConsumerRecord<byte[], byte[]> record,
            Exception exception) {

        if (errorCount.incrementAndGet() > maxErrors) {
            return DeserializationHandlerResponse.FAIL;     // kill thread
        }
        return DeserializationHandlerResponse.CONTINUE;     // drop & proceed
    }

    @Override
    public void configure(Map<String, ?> configs) {
        Object v = configs.get("stream.max.deserialization.errors");
        maxErrors = (v != null) ? Long.parseLong(v.toString()) : 100L;
    }
}
```

Handler inputs:

| Argument | Meaning |
|---|---|
| `ConsumerRecord` | Raw key/value bytes + topic/partition/offset |
| `Exception` | Why deserialize failed |
| `ProcessorContext` | Extra: thread, application id, task, etc. |

Return values the framework understands:

| Response | Effect |
|---|---|
| `FAIL` | Throw → stream thread dies |
| `CONTINUE` | Drop record, keep going |

`configure(...)` can read custom configs (e.g. max errors). Often empty if you hard-code behaviour.

Register:

```properties
spring.kafka.streams.properties[default.deserialization.exception.handler]=\
  com.eda.streams.errorhandling.CustomDeserializationHandler
spring.kafka.streams.properties[stream.max.deserialization.errors]=100
```

> Note: In newer Kafka Streams APIs, `handle` takes `ErrorHandlerContext` instead of the older `ProcessorContext`. Same idea — FAIL vs CONTINUE.

You can also write the bad record to a **DLT** then return `CONTINUE` — that decision is yours in the custom handler.

Timestamp: [[19:25](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=1165s)] · [[19:55](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=1195s)] · [[20:26](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=1226s)] · [[20:57](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=1257s)] · [[21:27](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=1287s)] · [[21:57](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=1317s)]

---

### Serialization / production failures `[21:57]`

Serialization = Java object → bytes when **writing** (sink, repartition, changelog).

#### How it fails `[22:27]`

| Cause | Example |
|---|---|
| Wrong output Serde | Value is `Long`, produce with `String` Serde → `ClassCastException` |
| Unserializable object | Circular references → Jackson mapping exception |
| Broker / produce issues | Record too large, etc. (handled by production handler too) |

#### Two handling approaches `[22:57]`

| Strategy | Behaviour |
|---|---|
| **DefaultProductionExceptionHandler** (default) | Always **FAIL** → stream thread dies; all threads dead ⇒ app down |
| **Custom** `ProductionExceptionHandler` | Choose FAIL / CONTINUE (and optionally side-effects like logging / DLT) |

```properties
# Default if omitted:
spring.kafka.streams.properties[default.production.exception.handler]=\
  org.apache.kafka.streams.errors.DefaultProductionExceptionHandler
```

Default handler conceptually always returns `ProductionExceptionHandlerResponse.FAIL`.

Timestamp: [[21:57](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=1317s)] · [[22:27](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=1347s)] · [[22:57](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=1377s)] · [[23:30](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=1410s)]

#### Custom production handler `[24:00]`

Implement `ProductionExceptionHandler`, override `handle(ProducerRecord, Exception)`.

His advice: **write your own** so you decide per failure type. Example:

- `RecordTooLargeException` → **CONTINUE** (retry will not help)
- Unexpected serialization bug → **FAIL** (stop; fix code)

```java
public class CustomProductionHandler implements ProductionExceptionHandler {
    @Override
    public ProductionExceptionHandlerResponse handle(
            ProducerRecord<byte[], byte[]> record,
            Exception exception) {

        if (exception.getClass().getSimpleName().contains("RecordTooLarge")) {
            return ProductionExceptionHandlerResponse.CONTINUE;
        }
        return ProductionExceptionHandlerResponse.FAIL;
    }

    @Override
    public void configure(Map<String, ?> configs) { /* often empty */ }
}
```

Only two outcomes: **FAIL** or **CONTINUE** (plus whatever side effects you add before returning).

```properties
spring.kafka.streams.properties[default.production.exception.handler]=\
  com.eda.streams.errorhandling.CustomProductionHandler
```

Timestamp: [[24:00](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=1440s)] · [[24:30](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=1470s)] · [[25:01](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=1501s)] · [[25:32](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=1532s)] · [[26:04](https://www.youtube.com/watch?v=8I7O6oFWy9g&t=1564s)]

---

### Deserialization vs serialization handlers — comparison

| | Deserialization | Serialization / production |
|---|---|---|
| When | Reading topic / state | Writing topic / state |
| Default | Log and **fail** | Always **fail** |
| Built-in alternative | Log and **continue** | (custom only in his framing) |
| Response enum | `FAIL` / `CONTINUE` | `FAIL` / `CONTINUE` |
| Config key | `default.deserialization.exception.handler` | `default.production.exception.handler` |

---

### Interview questions / gotchas he highlights
- Serde = serializer + deserializer; Streams needs both because topics **and** RocksDB are byte stores
- Five boundaries: source, sink, repartition, RocksDB write, RocksDB read
- Default Serdes are low priority and often a bad fit — types change mid-pipeline; prefer explicit
- Custom JSON: serializer does not need `Class`; deserializer does
- Log-and-continue **loses** bad records forever — avoid as a casual default
- Custom handlers can threshold-fail, DLT, or skip selectively
- Production failures: default always fails the thread; customize for “skip oversized, fail bugs”
- Wrong Serde type or corrupted JSON are typical deserialize failures

---

### Quick revision
- Serde packages serialize + deserialize for one type
- Topics and RocksDB store bytes → Serdes at every read/write boundary
- Explicit Serdes beat `default.key/value.serde`
- Avoid relying on defaults when processors change key/value types
- Build custom Serde: Serializer → Deserializer(target Class) → Serde wrapper
- Prefer framework `JsonSerde` unless you need custom logic
- Deserialize fail: log-and-fail (default), log-and-continue, or custom
- Serialize/produce fail: default always fails; custom can CONTINUE selectively
- Handlers return only FAIL or CONTINUE
- Next lecture: processor nodes (stateless, then stateful)



---

<a id="lec-25"></a>

## 25. Kafka Streams STATELESS Processing Nodes


[↑ Index](#index) · [Parts](#parts)


> **Video:** [Kafka Streams STATELESS Processing Nodes](https://www.youtube.com/watch?v=sxZvrhQfJ5w)

### What this lecture covers
- Topology reminder: **source → processors → sink**; processors are **stateless** or **stateful**
- Mental model: a `KStream` is a **stage / point** in the pipeline, **not** a bag of records
- Stateless ops process each record **independently** (no memory of prior records)
- Core ops: **filter**, **map**, **mapValues**, **selectKey**, **split/branch**, **merge**
- How to read Kafka Streams method signatures (predicates, mappers, generics)
- Key change ⇒ **eligible for repartition**; when repartition actually starts (`groupByKey` / `join`)
- Filter fan-out vs split/branch (all predicates vs if/else-if chain)

---

### Prerequisite — topology mindset `[0:00]`

Streams becomes hard without the architecture lecture. All you write is a **topology**:

```
Source  →  Processor nodes  →  Sink
```

Slide factory analogy (helps lock the three parts):

| Part | Analogy | Role |
|---|---|---|
| **Source** | Raw material | Entry point; read 1+ Kafka topics; **no parent**; deserialize bytes → key/value; forward to child processors |
| **Processors** | Cut / paint / package | Business logic; receive from parent; transform; forward to children |
| **Sink** | Shipping finished goods | Exit point; **no child**; serialize key/value → bytes; write to output topic |

Sources (`KStream` / `KTable` / `GlobalKTable`) were covered earlier. This lecture is **processors**, starting with **stateless**.

Timestamp: [[0:00](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=0s)] · [[0:31](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=31s)]

---

### Stateless vs stateful (preview) `[1:04]`

| | Stateless | Stateful (next lecture) |
|---|---|---|
| Memory of prior records? | **No** | **Yes** (RocksDB) |
| Each record | Processed independently | Needs prior state for correct output |
| Examples | filter, map, selectKey, split, merge | count, aggregate, join, windowed aggregations |

**Stateless node:** when record 2 runs through the pipeline, the topology has **no information** about record 1.

Common stateless operations he covers (slides list these for deep dive):

1. `filter`
2. `map`
3. `mapValues`
4. `selectKey`
5. `split` / `branch`
6. `merge`

Generally, **stateless ops return a `KStream`** (same pipeline continues as stream stages).

Timestamp: [[1:04](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=64s)] · [[1:34](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=94s)] · [[2:06](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=126s)]

---

### Critical mental model: KStream = stage, not data `[2:37]`

Everything in a topology is a **node**:

- Source nodes (read topic)
- Processing nodes (stateless / stateful)
- Sink nodes (write topic)

Engineers often confuse chained returns:

```java
KStream<...> orders = builder.stream(...);           // stage A
KStream<...> high   = orders.filter(...);            // stage B
KStream<...> low    = orders.filter(...);            // stage C
```

**Wrong intuition:** “Each `KStream` holds a copy of the records.”
**Right intuition:** Each `KStream` is a **named stage / reference point** in one pipeline tree. Records flow through at runtime; the object lets you **attach more nodes** from that stage.

```
                    ┌── filter >= 1000 ──► highOrders (stage)
 topic ──► source ──┤
                    └── filter < 1000  ──► lowOrders  (stage)
                              │
                              └── another filter ──► yetAnother (stage)
```

```mermaid
flowchart TB
  T[Topic] --> SRC[Source node]
  SRC --> KS0["KStream orders<br/>(stage reference)"]
  KS0 --> F1["filter amount > 1000"]
  KS0 --> F2["filter amount <= 1000"]
  F1 --> KS1["KStream highOrders"]
  F2 --> KS2["KStream lowOrders"]
  KS1 --> F3["another filter..."]
  F3 --> KS3["KStream further"]
```

Takeaways he stresses:

1. Topology is a **tree** / DAG of stages — branch from any stage reference
2. Multiple `KStream` variables ≠ multiple copies of data
3. A record walks the **whole pipeline** connected from that path
4. `KStream` does **not contain** the data; it represents a **processing stage**

> “`KStream` represents a stage in the processing pipeline. It does not contain data. Multiple `KStream` objects let you continue building the topology from different stages of the same pipeline.”

Timestamp: [[2:37](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=157s)] · [[3:10](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=190s)] · [[3:42](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=222s)] · [[4:15](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=255s)] · [[4:46](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=286s)] · [[5:16](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=316s)] · [[5:47](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=347s)] · [[6:20](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=380s)] · [[6:51](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=411s)] · [[7:23](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=443s)] · [[7:53](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=473s)]

---

### Hands-on context `[8:23]`

Setup / source / sink end-to-end were already done. Focus now: reading processor APIs so signatures stop looking scary.

Timestamp: [[8:23](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=503s)]

---

### `filter` — keep or drop `[8:55]`

**Definition:** keep records where the predicate returns `true`; drop when `false`. Dropped records never continue downstream on that path.

```
record amount=200  →  filter(amount > 1000)?  →  false  →  DROPPED
record amount=1500 →  filter(amount > 1000)?  →  true   →  continues
```

#### Reading the API

```java
KStream<String, Order> orders = builder.stream(...);

KStream<String, Order> highValue = orders.filter(
    (key, order) -> order.getTotalAmount() > 1000
);
```

| Piece | Meaning |
|---|---|
| Input | Same stage’s `KStream<K, V>` |
| Parameter | `Predicate<K, V>` — functional interface |
| Predicate args | `(key, value)` |
| Predicate return | `boolean` |
| Output | Same `KStream<K, V>` (types unchanged) |

Returned `KStream` is a **new stage** pointing at the filter node. Build further from `highValue`, or branch again from `orders`.

```
orders (source stage)
   │
   └── filter(amount > 1000) ──► highValue (filter stage)
         │
         └── … more nodes from here
```

Timestamp: [[8:55](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=535s)] · [[9:26](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=566s)] · [[9:57](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=597s)] · [[10:28](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=628s)] · [[10:58](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=658s)] · [[11:29](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=689s)] · [[11:59](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=719s)] · [[12:29](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=749s)] · [[12:59](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=779s)] · [[13:31](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=811s)] · [[14:01](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=841s)]

---

### `map` — change key, value, or both `[14:01]`

**Definition:** transform one record into another (new key and/or new value).

```java
KStream<String, Order> remapped = orders.map(
    (key, order) -> KeyValue.pair("ORDER-" + key, order)
);
// Input ("101", Order) → after map ("ORDER-101", Order); value unchanged
```

#### Reading `KeyValueMapper`

| Mapper piece | Role |
|---|---|
| Input `K`, `V` | Old key, old value |
| Return `KeyValue<KR, VR>` | **New** key + **new** value pair |
| Output stream | `KStream<KR, VR>` |

You may change only key, only value, or both — as long as you return a full `KeyValue`.

Timestamp: [[14:01](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=841s)] · [[14:32](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=872s)] · [[15:04](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=904s)] · [[15:36](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=936s)] · [[16:08](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=968s)] · [[16:38](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=998s)] · [[17:08](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=1028s)] · [[17:40](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=1060s)] · [[18:11](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=1091s)]

---

### `mapValues` — value only `[18:11]`

Key is **never** changed. Only value is transformed.

```java
// Slide example: Order → OrderAlert (key unchanged)
KStream<String, OrderAlert> alerts = orders.mapValues(
    order -> new OrderAlert(order.getOrderId(), order.getAmount())
);
// Input:  key=order-1, value=Order
// Output: key=order-1, value=OrderAlert
```

| | `map` | `mapValues` |
|---|---|---|
| Can change key? | Yes | **No** |
| Can change value? | Yes | Yes |
| Mapper sees | key + value | **value only** |
| Repartition eligible? | If key changes | **Never** (key unchanged) |

Timestamp: [[18:11](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=1091s)] · [[18:43](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=1123s)] · [[19:14](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=1154s)]

---

### `selectKey` — key only `[19:44]`

Value unchanged; only key is recomputed.

```java
KStream<String, Order> ordersByUser = orders.selectKey(
    (orderId, order) -> order.getUserId()
);
// Input:  key=order-1, value={ userId: "u1", amount: 500 }
// Output: key=u1,      value={ userId: "u1", amount: 500 }
```

Mapper: `(K, V) → KR` (new key only).

| Method | Can change key | Can change value | May require repartition later |
|---|---|---|---|
| `map()` | Yes | Yes | Yes (if key changed) |
| `mapValues()` | No | Yes | No |
| `selectKey()` | Yes | No | Yes |

Timestamp: [[19:44](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=1184s)] · [[20:14](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=1214s)] · [[20:44](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=1244s)]

---

### Key change and repartition `[20:44]`

From the architecture lecture: same key must land in the **same partition** for correct grouping/joins. Changing the key can scatter same logical keys across partitions.

| Operation | Key changed? | Eligible for repartition? |
|---|---|---|
| `map` (new key) | Yes | **Yes** |
| `selectKey` | Yes | **Yes** |
| `mapValues` | No | **No** |
| `filter` | No | **No** |

**Critical nuance he emphasizes:**

> Changing the key does **not** start repartition **immediately**. The stream becomes **eligible**. Repartition is **initiated** when a **downstream** op needs records partitioned by the new key — typically **`groupByKey` / `groupBy`** or **`join`**.

```
selectKey(userId)     ← eligible only (no internal topic yet)
      │
      ▼
groupByKey() / join   ← repartition topic created if key was marked dirty
```

```mermaid
flowchart LR
  A[selectKey / map<br/>key changed] -->|marks eligible| B[Same sub-topology continues]
  B -->|groupByKey or join| C[Repartition topic]
  C --> D[New sub-topology<br/>keyed by new key]
```

If unclear, rewatch the architecture lecture’s **sub-topology / repartition** section.

Timestamp: [[20:44](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=1244s)] · [[21:15](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=1275s)] · [[21:47](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=1307s)] · [[22:19](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=1339s)] · [[22:51](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=1371s)]

---

### Two filters from one stage — the fan-out problem `[22:51]`

```java
KStream<String, Order> high = orders.filter((k, o) -> o.getTotalAmount() > 1000);
KStream<String, Order> low  = orders.filter((k, o) -> o.getTotalAmount() <= 1000);
```

Both filters are attached to the **same** stage. For **every** record, **both** predicates run:

```
amount=200:
  filter > 1000?  → false (drop on high path)
  filter <= 1000? → true  (continue on low path)

Overlapping predicates (employee AND vice-principal both true):
  record can flow down **both** branches
```

| When dual filters are OK | When they are wasteful |
|---|---|
| Record **should** be allowed on multiple paths | Exclusive routing (if / else-if / else) |
| Overlapping categories by design | You only want one branch per record |

Exclusive routing ⇒ use **`split` / `branch`** instead of parallel filters.

Timestamp: [[22:51](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=1371s)] · [[23:21](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=1401s)] · [[23:51](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=1431s)] · [[24:24](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=1464s)] · [[24:54](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=1494s)] · [[25:24](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=1524s)] · [[25:55](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=1555s)]

---

### `split` + `branch` — if / else-if / else `[25:55]`

Like chained `if` / `else if` / `else`: **first matching branch wins**; later branches are **not** evaluated for that record.

```java
// Slide-style (Branched.as names; map keys match those names)
Map<String, KStream<String, Order>> branches = orders.split()
    .branch((k, o) -> o.getTotalAmount() > 2000, Branched.as("premium"))
    .branch((k, o) -> o.getTotalAmount() > 1000, Branched.as("high"))
    .defaultBranch(Branched.as("low"));

KStream<String, Order> premiumOrders = branches.get("premium");
KStream<String, Order> highOrders    = branches.get("high");
KStream<String, Order> lowOrders     = branches.get("low");
```

> Note: Newer APIs often use `split(Named.as("order-"))` so map keys become `"order-premium"` etc. Idea is the same: named branches → get stages by name. First match wins (if / else-if / else).

```
orders ── split ──► premium? ──yes──► premium stream
                └──no──► high? ──yes──► high stream
                     └──no──► low (default)
```

Each named branch yields a `KStream` stage for further building (`high.filter(...)`, etc.).

| | Parallel `filter`s | `split` / `branch` |
|---|---|---|
| Evaluation | **All** predicates | **First match** only |
| Multi-path same record | Possible | No (exclusive) |
| Analogy | Independent gates | if / else-if / else |

Timestamp: [[25:55](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=1555s)] · [[26:25](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=1585s)] · [[26:57](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=1617s)] · [[27:28](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=1648s)] · [[28:00](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=1680s)]

---

### `merge` — many streams → one `[28:00]`

Opposite of split: combine multiple streams into one.

```java
KStream<String, Order> combined =
    premium.merge(high).merge(low);
```

**Constraint (slide):** key and value types must be the same for all streams being merged.

```java
KStream<String, Order> allOrders = premiumOrders
    .merge(highOrders)
    .merge(lowOrders);
```

```
premium ──┐
high    ──┼── merge ──► one KStream
low     ──┘
```

Timestamp: [[28:00](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=1680s)] · [[28:31](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=1711s)] · [[29:02](https://www.youtube.com/watch?v=sxZvrhQfJ5w&t=1742s)]

---

### Stateless ops cheat sheet

| Op | Changes | Output types | Repartition eligible? | Notes |
|---|---|---|---|---|
| `filter` | Drops records | Same `K,V` | No | Predicate `(K,V)→boolean` |
| `map` | Key and/or value | `KR, VR` | If key changes | Returns `KeyValue` |
| `mapValues` | Value only | `K, VR` | No | Safer when key must stay |
| `selectKey` | Key only | `KR, V` | Yes | Prep for group/join |
| `split`/`branch` | Routing | Same per branch | No | Exclusive if/else-if |
| `merge` | Union | Same `K,V` required | No | Inverse of split |

---

### Interview questions / gotchas he highlights
- `KStream` is a **pipeline stage reference**, not a collection of records
- Stateless = no memory of previous records; each record independent
- Parallel filters from one stage evaluate **all** predicates — record can take multiple paths
- Use `split`/`branch` for exclusive routing (avoids useless extra predicate work)
- Key change ⇒ **eligible** for repartition, not immediate repartition
- Repartition kicks in when downstream needs co-partitioning (`groupByKey`, `join`)
- `mapValues` never triggers repartition eligibility (key unchanged)
- `merge` requires matching key and value types
- Learn to read functional interfaces + generics in Streams APIs

---

### Quick revision
- Topology = source + processors + sink; start with architecture clarity
- Stateless ops forget prior records
- Treat each `KStream` as a stage pointer for further branching
- `filter` keeps true, drops false
- `map` can change both; `mapValues` value-only; `selectKey` key-only
- Key change = repartition-eligible; `groupBy`/`join` often trigger it
- Dual filters = AND-of-paths possible; split = if/else-if exclusive
- `merge` reunites same-typed streams
- Practice reading Predicate / KeyValueMapper / ValueMapper signatures
- Next: stateful processors (groupBy, count, aggregate, join), then windowing



---

<a id="lec-26"></a>

## 26. Kafka Streams STATEFUL Processing Nodes


[↑ Index](#index) · [Parts](#parts)


> **Video:** [Kafka Streams STATEFUL Processing Nodes](https://www.youtube.com/watch?v=T7jbYISbGk4)

### What this lecture covers
- What **stateful** processing means and why **RocksDB** (per task) holds intermediate state
- **`groupByKey` / `groupBy`** as the **entry point** to aggregations (not the aggregation itself)
- Two jobs of group-by: tell downstream **which key to use**, and **repartition if needed**
- **`count`** — actual per-key grouping into a `KTable`
- **`aggregate`** — custom aggregation (initializer + aggregator)
- **Joins**: `KStream`–`KTable` enrich, `KTable`–`KTable`; why `KTable`–`KStream` does not make sense
- Keys must match for joins; re-key with `selectKey` / `groupBy` when needed

---

### What is a stateful processing node? `[0:00]`

A **stateful** node must **remember information from previous records** to produce correct output. Intermediate state lives in **RocksDB**.

Common examples:

- Count records per key
- Sum amount per user

Prerequisite: architecture lecture — **each task owns its own RocksDB** for the partitions assigned to that task.

```
Records:  user1, user2, user1, user3
Need:     count by user1  →  must store running count in RocksDB
```

```
RocksDB after processing:
  user1 → 2
  user2 → 1
  user3 → 1
```

Important ops in this lecture (slide list):

1. `groupByKey`
2. `groupBy`
3. `count`
4. `aggregate`
5. `KStream`–`KTable` join

Slide callout: **`groupByKey` / `groupBy` are not themselves stateful** (they do not store intermediate state). They are the **entry point** into stateful processing — convert to `KGroupedStream` and repartition if needed. Actual state lives in `count` / `aggregate` / joins via RocksDB.

Any doubt about where RocksDB fits → rewatch the architecture lecture (each task owns its RocksDB).

Timestamp: [[0:00](https://www.youtube.com/watch?v=T7jbYISbGk4&t=0s)] · [[0:32](https://www.youtube.com/watch?v=T7jbYISbGk4&t=32s)] · [[1:04](https://www.youtube.com/watch?v=T7jbYISbGk4&t=64s)] · [[1:34](https://www.youtube.com/watch?v=T7jbYISbGk4&t=94s)] · [[2:05](https://www.youtube.com/watch?v=T7jbYISbGk4&t=125s)]

---

### `groupByKey` / `groupBy` — entry point, not SQL GROUP BY `[2:05]`

People confuse these with SQL `GROUP BY`. In Streams they mainly:

1. Convert `KStream` → **`KGroupedStream`**
2. Carry **metadata** for downstream stateful ops
3. Trigger **repartition** when the grouping key differs from the current partition key

They do **not** themselves maintain the count/sum in RocksDB — **`count` / `aggregate`** do.

#### Responsibility 1 — which key to group on `[2:40]`

| API | Key used for aggregation |
|---|---|
| `groupByKey()` | **Existing** stream key — do not change |
| `groupBy(...)` | **New** key you compute from `(key, value)` |

```java
// Keep current key (e.g. already userId)
KGroupedStream<String, Order> grouped = orders.groupByKey();

// Choose a new key
KGroupedStream<String, Order> byUser = orders.groupBy(
    (key, order) -> order.getUserId()
);
```

#### Responsibility 2 — repartition if required `[3:42]`

If keys were changed earlier (`selectKey` / `map`) or you use `groupBy` with a new key, same logical keys may be on **different partitions**. Aggregation needs them co-partitioned → Streams creates a **repartition topic** and a new sub-topology.

Example from lecture:

```
Topic partitioned by orderId:
  partition-1: orderId=1,  userId=U1
  partition-2: orderId=100, userId=U1   ← same user, different partitions

After re-key to userId and group:
  all U1 records must go to the SAME partition → repartition
```

```mermaid
flowchart TB
  S[Source keyed by orderId] --> SK[selectKey → userId]
  SK -->|eligible only| G[groupByKey]
  G -->|key dirty → repartition topic| C[count / aggregate]
  C --> DB[(RocksDB KTable)]
```

Timestamp: [[2:05](https://www.youtube.com/watch?v=T7jbYISbGk4&t=125s)] · [[2:40](https://www.youtube.com/watch?v=T7jbYISbGk4&t=160s)] · [[3:11](https://www.youtube.com/watch?v=T7jbYISbGk4&t=191s)] · [[3:42](https://www.youtube.com/watch?v=T7jbYISbGk4&t=222s)] · [[4:13](https://www.youtube.com/watch?v=T7jbYISbGk4&t=253s)] · [[4:45](https://www.youtube.com/watch?v=T7jbYISbGk4&t=285s)] · [[5:15](https://www.youtube.com/watch?v=T7jbYISbGk4&t=315s)] · [[5:45](https://www.youtube.com/watch?v=T7jbYISbGk4&t=345s)] · [[6:15](https://www.youtube.com/watch?v=T7jbYISbGk4&t=375s)]

---

### `groupByKey` in detail `[6:15]`

Tells downstream: **use the current key** for aggregation.

Typical pattern after re-key:

```java
KStream<String, Order> byUser = orders.selectKey((k, o) -> o.getUserId());
// eligible for repartition, not yet done

KTable<String, Long> counts = byUser
    .groupByKey()   // sees key changed vs original → initiates repartition
    .count();
```

| Situation | Repartition? |
|---|---|
| `orders.groupByKey()` and key never changed | **No** |
| `selectKey` / `map` changed key, then `groupByKey()` | **Yes** |
| `orders.groupBy((k,v) → newKey)` and new key ≠ old | **Yes** |

`groupByKey` does **not** take a key function — if you need a new key, either:

- `selectKey` / `map` **before** `groupByKey`, or
- use **`groupBy`** directly

Timestamp: [[6:15](https://www.youtube.com/watch?v=T7jbYISbGk4&t=375s)] · [[6:47](https://www.youtube.com/watch?v=T7jbYISbGk4&t=407s)] · [[7:18](https://www.youtube.com/watch?v=T7jbYISbGk4&t=438s)] · [[7:49](https://www.youtube.com/watch?v=T7jbYISbGk4&t=469s)] · [[8:20](https://www.youtube.com/watch?v=T7jbYISbGk4&t=500s)]

---

### `groupBy` in detail `[8:52]`

“I will tell you the **new** key (possibly different type).”

```java
KGroupedStream<String, Order> byUser = orders.groupBy(
    (key, order) -> order.getUserId()
);
// → KGroupedStream<NewKey, V>
```

| | `groupByKey` | `groupBy` |
|---|---|---|
| Change key in this call? | No | **Yes** |
| Need prior `selectKey` to re-key? | Often yes if you need new key | Not required |
| Repartition if key differs | Yes (if marked dirty earlier) | Yes when new key ≠ old |
| Output | `KGroupedStream<K, V>` | `KGroupedStream<KR, V>` |

If you are happy with the existing key: prefer **`groupByKey`** (no unnecessary repartition).

Timestamp: [[8:52](https://www.youtube.com/watch?v=T7jbYISbGk4&t=532s)] · [[9:22](https://www.youtube.com/watch?v=T7jbYISbGk4&t=562s)] · [[9:53](https://www.youtube.com/watch?v=T7jbYISbGk4&t=593s)] · [[10:24](https://www.youtube.com/watch?v=T7jbYISbGk4&t=624s)]

---

### Naming trap: who actually “groups”? `[10:54]`

> `groupBy` / `groupByKey` only **guide** downstream which key to use (metadata).
> The operator that **does** the grouping into state is **`count` / `aggregate` / …**.

Do not think of Streams `groupBy` as SQL `GROUP BY` that computes the aggregate.

Timestamp: [[10:54](https://www.youtube.com/watch?v=T7jbYISbGk4&t=654s)] · [[11:25](https://www.youtube.com/watch?v=T7jbYISbGk4&t=685s)]

---

### `count` — records per key → `KTable` `[11:25]`

```java
KTable<String, Long> counts = orders
    .groupByKey()
    .count();

// Optional: name the RocksDB store + Serdes
KTable<String, Long> counts = orders
    .groupByKey()
    .count(
        Materialized.<String, Long, KeyValueStore<Bytes, byte[]>>as("order-count-store")
            .withKeySerde(Serdes.String())
            .withValueSerde(Serdes.Long())
    );
```

- Result is a **`KTable`** (latest count per key in RocksDB)
- `Materialized.as("…")` names the state store (useful later for interactive queries)
- Writing to RocksDB needs Serdes (covered in SerDes lecture)

#### Topology shapes (slide side-by-side)

**No repartition** (key already correct):

```
Source topic
   → (KStream) Orders
   → groupByKey → (KGroupedStream)
   → count()  → read RocksDB / update count / write RocksDB → KTable
```

`count` reads the previous node and uses metadata from `KGroupedStream` (which key to aggregate on).

**With repartition** (after `selectKey` or `groupBy` new key):

```
Source topic
   → selectKey() → (KStream)
   → [Repartition topic]
   → groupByKey() → (KGroupedStream)
   → count() → read RocksDB / update / write → KTable
```

You do not manage repartition yourself — Streams handles it (architecture lecture).

#### Example with `groupBy`

```java
// Input keys were orderIds; aggregate by userId
KTable<String, Long> orderCountByUser = orders
    .groupBy((orderId, order) -> order.getUserId())
    .count();
```

| Event | Order ID | User ID |
|---|---|---|
| 1 | o1 | u1 |
| 2 | o2 | u1 |
| 3 | o3 | u2 |
| 4 | o4 | u1 |

State store after processing:

| User ID | Count |
|---|---|
| u1 | 3 |
| u2 | 1 |

Timestamp: [[11:25](https://www.youtube.com/watch?v=T7jbYISbGk4&t=685s)] · [[11:56](https://www.youtube.com/watch?v=T7jbYISbGk4&t=716s)] · [[12:26](https://www.youtube.com/watch?v=T7jbYISbGk4&t=746s)] · [[12:58](https://www.youtube.com/watch?v=T7jbYISbGk4&t=778s)] · [[13:31](https://www.youtube.com/watch?v=T7jbYISbGk4&t=811s)] · [[14:01](https://www.youtube.com/watch?v=T7jbYISbGk4&t=841s)] · [[14:33](https://www.youtube.com/watch?v=T7jbYISbGk4&t=873s)] · [[15:05](https://www.youtube.com/watch?v=T7jbYISbGk4&t=905s)] · [[15:37](https://www.youtube.com/watch?v=T7jbYISbGk4&t=937s)] · [[16:08](https://www.youtube.com/watch?v=T7jbYISbGk4&t=968s)]

---

### `aggregate` — custom aggregation logic `[16:08]`

Use when `count` / `reduce` are not enough (e.g. **sum of amounts** per user).

#### Method shape

```java
KGroupedStream<String, Order> groupedOrders = orders.groupByKey();

KTable<String, Double> totalAmount = groupedOrders.aggregate(
    () -> 0.0,                                                      // 1) Initializer
    (key, order, totalFromRocksDB) -> totalFromRocksDB + order.getAmount()  // 2) Aggregator
);
```

| Parameter | Role |
|---|---|
| **Initializer** | First time this key is seen — seed RocksDB value (`0`, `""`, empty object, …) |
| **Aggregator** | `(key, newValue, currentAgg) → newAgg` — update using previous RocksDB value |

Generics link:

- Initializer return type = `VR` = value stored in RocksDB / `KTable`
- Aggregator’s third arg and return type = same `VR`
- Output: `KTable<K, VR>`

#### Walk-through: Alice / Bob order sums `[19:16]`

Desired:

| Key | Orders | Sum |
|---|---|---|
| Alice | 100, 150, 50 | **300** |
| Bob | 200, 300 | **500** |

```
Alice first (100):
  RocksDB miss → initializer → 0
  aggregator: 0 + 100 → store 100

Alice second (150):
  lookup finds 100 → skip initializer
  aggregator: 100 + 150 → store 250

Alice third (50):
  aggregator: 250 + 50 → store 300
```

```mermaid
flowchart TD
  R[New record for key] --> L{Key in RocksDB?}
  L -->|No| I[Initializer → seed]
  L -->|Yes| A[Read current agg]
  I --> A2[Aggregator key,value,seed]
  A --> A2
  A2 --> W[Write new agg to RocksDB / KTable]
```

`count` would give Alice → `3`; `aggregate` gives Alice → `300` when you sum amounts.

Timestamp: [[16:08](https://www.youtube.com/watch?v=T7jbYISbGk4&t=968s)] · [[16:41](https://www.youtube.com/watch?v=T7jbYISbGk4&t=1001s)] · [[17:12](https://www.youtube.com/watch?v=T7jbYISbGk4&t=1032s)] · [[17:42](https://www.youtube.com/watch?v=T7jbYISbGk4&t=1062s)] · [[18:13](https://www.youtube.com/watch?v=T7jbYISbGk4&t=1093s)] · [[18:46](https://www.youtube.com/watch?v=T7jbYISbGk4&t=1126s)] · [[19:16](https://www.youtube.com/watch?v=T7jbYISbGk4&t=1156s)] · [[19:46](https://www.youtube.com/watch?v=T7jbYISbGk4&t=1186s)] · [[20:16](https://www.youtube.com/watch?v=T7jbYISbGk4&t=1216s)] · [[20:46](https://www.youtube.com/watch?v=T7jbYISbGk4&t=1246s)] · [[21:16](https://www.youtube.com/watch?v=T7jbYISbGk4&t=1276s)] · [[21:46](https://www.youtube.com/watch?v=T7jbYISbGk4&t=1306s)] · [[22:17](https://www.youtube.com/watch?v=T7jbYISbGk4&t=1337s)] · [[22:50](https://www.youtube.com/watch?v=T7jbYISbGk4&t=1370s)]

---

### Joins `[22:50]`

#### Stream vs table reminder

| | `KStream` | `KTable` |
|---|---|---|
| Nature | Unbounded event sequence | Latest value **per key** |
| Start / end | Unknown | Keyspace of current state |
| Typical use | Orders flowing in | User profile / address lookup |

#### `KStream`–`KTable` join — enrich stream events `[23:50]`

Enrich each stream event with the **latest** table value for the same key.

Example: orders stream + users table (address) → enriched order.

```java
KStream<String, Order> ordersByUser = orders
    .selectKey((orderId, order) -> order.getUserId());  // must match table key

KTable<String, UserProfile> users = builder.table(
    "users",
    Consumed.with(Serdes.String(), userProfileSerde),
    Materialized.<String, UserProfile, KeyValueStore<Bytes, byte[]>>as("users-store")
        .withKeySerde(Serdes.String())
        .withValueSerde(userProfileSerde));

KStream<String, EnrichedOrder> enrichedOrders = ordersByUser.join(
    users,                                                 // 1) KTable
    (order, user) -> new EnrichedOrder(order, user)        // 2) ValueJoiner
);
```

Slide walk-through:

| | Key | Value |
|---|---|---|
| User table | u1 | `{ name: "Asha", city: "Delhi" }` |
| User table | u2 | `{ name: "Ravi", city: "Pune" }` |
| Order stream | u1 | `{ orderId: "o1", userId: "u1", amount: 500 }` |
| **Enriched out** | u1 | `{ orderId: "o1", …, name: "Asha", city: "Delhi" }` |

#### Reading `ValueJoiner` `[24:50]`

| Arg | Meaning |
|---|---|
| `V1` | Value from the **KStream** record |
| `V2` | Latest value from the **KTable** for that key |
| Return `VR` | New stream value (enriched object) |

**Join is on keys.** Stream key and table key must be the **same type and same logical key** (e.g. both `userId`). If stream is keyed by `orderId`, `selectKey` to `userId` first (may imply repartition).

```
KStream key=U100, value=Order(...)
KTable  key=U100, value=User(address=...)
        └─ join on U100 ─► ValueJoiner(order, user) → EnrichedOrder
```

```mermaid
flowchart LR
  OS[KStream orders<br/>key=userId] -->|join| J[ValueJoiner]
  KT[KTable users<br/>key=userId] -->|latest lookup| J
  J --> EN[KStream enriched]
```

You may mutate/copy the order object, fill null fields, or build a brand-new type — return whatever `VR` you need. Downstream builds on the enriched `KStream`.

Timestamp: [[22:50](https://www.youtube.com/watch?v=T7jbYISbGk4&t=1370s)] · [[23:20](https://www.youtube.com/watch?v=T7jbYISbGk4&t=1400s)] · [[23:50](https://www.youtube.com/watch?v=T7jbYISbGk4&t=1430s)] · [[24:20](https://www.youtube.com/watch?v=T7jbYISbGk4&t=1460s)] · [[24:50](https://www.youtube.com/watch?v=T7jbYISbGk4&t=1490s)] · [[25:21](https://www.youtube.com/watch?v=T7jbYISbGk4&t=1521s)] · [[25:51](https://www.youtube.com/watch?v=T7jbYISbGk4&t=1551s)] · [[26:22](https://www.youtube.com/watch?v=T7jbYISbGk4&t=1582s)] · [[26:53](https://www.youtube.com/watch?v=T7jbYISbGk4&t=1613s)] · [[27:24](https://www.youtube.com/watch?v=T7jbYISbGk4&t=1644s)] · [[27:55](https://www.youtube.com/watch?v=T7jbYISbGk4&t=1675s)] · [[28:27](https://www.youtube.com/watch?v=T7jbYISbGk4&t=1707s)] · [[28:58](https://www.youtube.com/watch?v=T7jbYISbGk4&t=1738s)]

---

### `KTable`–`KTable` join `[29:29]`

Same idea; output is a **`KTable`**.

```java
KTable<String, UserProfile> profiles = builder.table("user-profiles");
KTable<String, UserPreference> preferences = builder.table("user-preferences");

KTable<String, CompleteUser> completeUsers = profiles.join(
    preferences,
    (profile, preference) -> new CompleteUser(profile, preference)
);
```

| Join | Input | Output | Typical purpose |
|---|---|---|---|
| Stream–Table | `KStream` + `KTable` | `KStream` | Enrich events with lookup state |
| Table–Table | `KTable` + `KTable` | `KTable` | Combine two changelog states |
| **KTable–KStream** | — | **Not possible** (slide) | Cannot randomly look up into an unbounded stream |

#### Why not Table → Stream lookup? `[30:00]`

Slide: **KTable–KStream is not possible.** A `KStream` is an unbounded sequence of events — no start/end — so you cannot randomly look up “the” stream value for a key the way you look up a table. Table is keyed state; stream is an infinite sequence.

Timestamp: [[29:29](https://www.youtube.com/watch?v=T7jbYISbGk4&t=1769s)] · [[30:00](https://www.youtube.com/watch?v=T7jbYISbGk4&t=1800s)] · [[30:32](https://www.youtube.com/watch?v=T7jbYISbGk4&t=1832s)]

> Note: Kafka Streams also supports stream–stream joins (windowed) and other join variants (`leftJoin`, `outerJoin`). This lecture focuses on the main enrich patterns he uses day-to-day.

---

### Stateful ops comparison

| Op | Needs prior group? | State store | Output | Custom logic? |
|---|---|---|---|---|
| `groupByKey` / `groupBy` | — | No (metadata + maybe repartition) | `KGroupedStream` | Key selector only |
| `count` | Yes | RocksDB key→`Long` | `KTable` | No |
| `aggregate` | Yes | RocksDB key→`VR` | `KTable` | Initializer + aggregator |
| Stream–Table `join` | Keys aligned | Table’s RocksDB for lookup | `KStream` | `ValueJoiner` |
| Table–Table `join` | Keys aligned | Both tables | `KTable` | `ValueJoiner` |

---

### Interview questions / gotchas he highlights
- Stateful = must remember previous records; state in **per-task RocksDB**
- `groupBy` / `groupByKey` are **not** the aggregation — they set grouping key metadata and may repartition
- SQL mental model misleads: Streams “group by” ≠ compute the aggregate
- Key change earlier + `groupByKey` ⇒ repartition; unchanged key ⇒ no repartition
- Prefer `groupByKey` when key is already correct; use `groupBy` to pick a new key in one step
- `count` maintains `KTable<K, Long>`; name store via `Materialized`
- `aggregate`: initializer on first sight of key; aggregator gets `(key, value, currentAgg)`
- Joins are **key-based** — re-key stream to match table before joining
- Stream–table enriches stream; table–table yields table; looking up into a raw stream from a table does not fit the model
- Next (and last Streams topic in the series): **windowing**

---

### Quick revision
- Stateful nodes use RocksDB to remember prior records
- `groupByKey` = use current key; `groupBy` = supply new key
- Both may trigger repartition when keys must be co-located
- Actual aggregation happens in `count` / `aggregate` / … into a `KTable`
- `Materialized.as` names the state store and can set Serdes
- `aggregate` = initializer + aggregator over RocksDB value
- Stream–table join enriches events with latest table row for same key
- Table–table join merges two tables into a new table
- Keys on both sides of a join must match
- Windowing is the remaining Streams topic after this lecture



---

<a id="lec-27"></a>

## 27. Kafka Streams Windowing Explained (Tumbling, Hopping & Session Windows)


[↑ Index](#index) · [Parts](#parts)


> **Video:** [Kafka Streams Windowing Explained (Tumbling, Hopping & Session Windows)](https://www.youtube.com/watch?v=SbDUUX0s_zk)

### What this lecture covers
- Why plain `groupByKey().count()` cannot answer “orders in the last hour / between 10–11”
- Window = **time-based boundary** slicing an infinite stream into finite chunks
- Three times engineers confuse: **event time**, **record timestamp**, **stream time**
- Custom **TimestampExtractor** to window on payload event time
- **Tumbling**, **hopping**, **session** windows — behaviour, use cases, APIs
- **Grace period** and when windows close (`streamTime > windowEnd [+ grace]`)
- Late events: accepted vs discarded; session **merge** via late “bridge” records
- `windowedBy` + `count`; `Windowed<K>` keys and windowed Serdes for sinks

---

### The problem windows solve `[0:00]`

Kafka Streams are **infinite** — no start, no end; events keep arriving.

Business question: *“How many orders in the last 1 hour?”* or *“Between 10 and 11?”*

With only stateful `groupByKey().count()` you get a `KTable` of **lifetime totals per key** (“how many have I ever seen for this key?”) — **not** totals for a time range.

**Window** = a **time-based boundary** that groups records from an infinite stream into **finite chunks**.

Slide example — same key `Ord-1`, events at 10:00, 10:10, 10:30, 11:15, 11:25:

```
Without window (.groupByKey().count()):
  State store:  Ord-1 → 5     ← “seen so far”; no time memory

With window (.groupByKey().windowedBy(...).count()):
  Ord-1 | [10:00, 11:00) → 3
  Ord-1 | [11:00, 12:00) → 2
```

Window start is **inclusive**, end is **exclusive**. Lookup key + window start/end answers “orders between 10 and 11?”

```
Without windows (KTable):
  user1 → 47   (all time)

With windows (per key + time range):
  user1 | 10:00–11:00 → 12
  user1 | 11:00–12:00 →  9
```

He mentions **interactive queries** on RocksDB (query by store name, key, and for windows also from/to) but does not deep-dive syntax — focus is concepts.

Timestamp: [[0:00](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=0s)] · [[0:31](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=31s)] · [[1:04](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=64s)] · [[1:35](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=95s)] · [[2:07](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=127s)] · [[2:37](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=157s)]

---

### Three time concepts `[2:37]`

Many engineers mix these up.

#### 1. Event time `[3:07]`

When the event **actually happened in the real world** — usually a field inside the payload (`createdAt`, `orderPlacedAt`).

Not “when Kafka received it” or “when Streams processed it.”

Example: order payload says created at **10:01** → event time = 10:01.

#### 2. Record timestamp `[3:38]`

Timestamp attached to the Kafka record (metadata **outside** the value). Two sources:

| Mode | Who sets it | Meaning |
|---|---|---|
| **CreateTime** (default) | **Producer** before send | Time producer assigned |
| **LogAppendTime** | **Broker** when appending to log | Time written to partition log |

Configure broker/topic for log-append if you want broker time instead of producer time.

```
┌─────────────────────────────────────┐
│ Kafka record                        │
│  key | value{createdAt: 10:01} ← event time (payload)
│       timestamp: 10:02         ← record timestamp (metadata)
└─────────────────────────────────────┘
```

**By default, windowing uses record timestamp**, not payload event time.

#### 3. Stream time `[6:44]`

**Highest record timestamp observed so far** for the task — **monotonic** (never goes backwards).

```
Events by record timestamp:  10:00 → 10:10 → 11:00 → (late) 10:30 → 11:40

Stream time progression:
  after 10:00 → 10:00
  after 10:10 → 10:10
  after 11:00 → 11:00
  after 10:30 → still 11:00   (late; do not rewind)
  after 11:40 → 11:40
```

Kafka Streams does **not** drive windows off wall-clock (“system says 10:30”). It drives off **how far record timestamps have advanced**. Late data does not pull stream time backward.

```mermaid
flowchart LR
  ET[Event time<br/>payload createdAt] -.->|optional via TimestampExtractor| W[Window assignment]
  RT[Record timestamp<br/>CreateTime or LogAppendTime] -->|default| W
  ST[Stream time<br/>max RT seen] -->|close decision| C[Window close?]
```

Timestamp: [[2:37](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=157s)] · [[3:07](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=187s)] · [[3:38](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=218s)] · [[4:09](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=249s)] · [[4:41](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=281s)] · [[5:13](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=313s)] · [[5:43](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=343s)] · [[6:13](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=373s)] · [[6:44](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=404s)] · [[7:14](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=434s)] · [[7:44](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=464s)] · [[8:15](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=495s)] · [[8:45](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=525s)] · [[9:16](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=556s)]

---

### Using event time instead of record timestamp `[9:16]`

Implement `TimestampExtractor` and register it.

```java
public class OrderTimestampExtractor implements TimestampExtractor {
    @Override
    public long extract(ConsumerRecord<Object, Object> record, long partitionTime) {
        Order order = (Order) record.value();
        return order.getCreatedAt(); // millis — event time from payload
    }
}
```

```properties
spring.kafka.streams.properties[default.timestamp.extractor]=\
  com.example.OrderTimestampExtractor
```

| If you… | Windowing uses… |
|---|---|
| Do nothing | Record timestamp (CreateTime or LogAppendTime) |
| Register custom extractor | Your payload field (event time) |

Stream time still tracks the **extracted** timestamps Streams sees (highest so far).

Timestamp: [[9:16](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=556s)] · [[9:46](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=586s)] · [[10:16](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=616s)] · [[10:48](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=648s)] · [[11:18](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=678s)] · [[11:48](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=708s)]

---

### Window types overview `[11:48]`

Three types cover most reporting needs:

| Type | Fixed size? | Overlap? | Record belongs to… |
|---|---|---|---|
| **Tumbling** | Yes | No | **Exactly one** window |
| **Hopping** | Yes | Yes (advance &lt; size) | **One or more** windows |
| **Session** | No — grows with activity | N/A | Sessions by inactivity gap |

Timestamp: [[11:48](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=708s)] · [[12:19](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=739s)]

---

### Tumbling windows `[12:19]`

**Fixed size**, non-overlapping, aligned ranges. Each record falls in **exactly one** window.

Example size = 10 minutes:

```
[00:00, 00:10)  [00:10, 00:20)  [00:20, 00:30)  …
Record at 00:07 → only first window
```

**Inclusive start, exclusive end** (`[start, end)`).

#### How state is stored (mental model) `[13:20]`

Not just `key → count`. Windowed store is closer to:

```
key + windowStart + windowEnd → aggregate
```

Example 5-minute tumbling for key-1:

```
key1 | 10:00–10:05 → 1    (event at 10:02)
key1 | 10:10–10:15 → 1    (event at 10:13)
# no entry for 10:05–10:10 — empty windows are NOT pre-created with 0
```

Misconception: Streams does **not** materialize every empty window. Windows appear when a record needs them.

Use cases: orders per 5 minutes, revenue per hour, API requests per minute.

Timestamp: [[12:19](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=739s)] · [[12:50](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=770s)] · [[13:20](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=800s)] · [[13:50](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=830s)] · [[14:20](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=860s)] · [[14:51](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=891s)] · [[15:21](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=921s)]

---

### Grace period and window closing `[15:53]`

Central question: **does a window stay open forever for late updates?**

Answer depends on **grace** and **stream time**.

#### Close condition

| Mode | Close when |
|---|---|
| **No grace** | `streamTime > windowEnd` |
| **With grace** | `streamTime > windowEnd + grace` |

Grace only affects **when the window closes** (late-arrival tolerance), not how windows are sized.

#### Tumbling walk-through — without grace `[17:25]`

Window size = 5 min. Same key. Events: **10:31, 10:32, 10:41, (late) 10:33**.

| Step | Event | Stream time | Window action |
|---|---|---|---|
| 1 | 10:31 | 10:31 | Create `[10:30, 10:35)`, count=1 |
| 2 | 10:32 | 10:32 | Same window, count=2 |
| 3 | 10:41 | 10:41 | Create `[10:40, 10:45)`, count=1; **close** `[10:30,10:35)` because 10:41 > 10:35 |
| 4 | 10:33 late | stays 10:41 | Belongs to closed `[10:30,10:35)` → **discarded** |

```
Without grace:
  [10:30 ──── 10:35) count=2   CLOSED after streamTime=10:41
  [10:40 ──── 10:45) count=1   OPEN
  late 10:33 → dropped
```

#### Tumbling walk-through — with grace = 10 min `[21:35]`

Same events. Window `[10:30, 10:35)` stays open until stream time passes **10:35 + 10 = 10:45**.

| Step | Event | Effect |
|---|---|---|
| 1–2 | 10:31, 10:32 | Same as above, count=2 |
| 3 | 10:41 | New window `[10:40,10:45)`; previous still **open** (10:41 &lt; 10:45) |
| 4 | 10:33 late | Updates old window → count=**3** |

```
With grace 10m:
  open until windowEnd + grace
  [10:30 ──── 10:35) open until 10:45  → late 10:33 accepted
```

Timestamp: [[15:53](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=953s)] · [[16:24](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=984s)] · [[16:55](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=1015s)] · [[17:25](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=1045s)] · [[17:55](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=1075s)] · [[18:26](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=1106s)] · [[18:56](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=1136s)] · [[19:28](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=1168s)] · [[20:00](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=1200s)] · [[20:33](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=1233s)] · [[21:04](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=1264s)] · [[21:35](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=1295s)] · [[22:07](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=1327s)] · [[22:38](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=1358s)] · [[23:09](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=1389s)] · [[23:40](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=1420s)] · [[24:10](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=1450s)]

---

### Tumbling API `[24:10]`

```java
KStream<String, Order> orders = builder.stream(
    "orders",
    Consumed.with(Serdes.String(), orderSerde));

KTable<Windowed<String>, Long> counts = orders
    .selectKey((orderId, order) -> order.getUserId())
    .groupByKey()
    .windowedBy(TimeWindows.ofSizeAndGrace(
        Duration.ofMinutes(5), Duration.ofMinutes(1)))
    .count(
        Materialized.<String, Long, WindowStore<Bytes, byte[]>>as("order-count-store")
            .withKeySerde(Serdes.String())
            .withValueSerde(Serdes.Long())
    );
// Or simply: .count(Materialized.as("order-count-store"));
// windowedBy already tells Streams to use a WindowStore — Materialized typing is optional

// No grace flavor:
// TimeWindows.ofSizeWithNoGrace(Duration.ofMinutes(5))
```

| Piece | Meaning |
|---|---|
| `windowedBy(TimeWindows…)` | Attach tumbling window definition |
| `ofSizeAndGrace(size, grace)` | Size + late tolerance |
| `ofSizeWithNoGrace(size)` | Close as soon as stream time passes end |
| `count` / `aggregate` | Same as stateful lecture, but store is a **window store** |

`Materialized` for windowed aggregations uses a **window store**, not a plain key-value store. If you already called `windowedBy`, Streams knows to create a window store — naming is optional but useful for IQ.

#### Return type: `Windowed<K>` `[26:14]`

```java
KTable<Windowed<String>, Long> counts;
// Windowed wraps: key + window start + window end
```

Conceptual RocksDB record:

```
(key=O-1, start=..., end=...) → count
```

#### Demo sink with windowed Serde `[27:47]`

```java
counts.toStream()
    .peek((wk, count) -> System.out.println(
        "Key=" + wk.key()
        + ", Start=" + Instant.ofEpochMilli(wk.window().start())
        + ", End=" + Instant.ofEpochMilli(wk.window().end())
        + ", Count=" + count))
    .to("order-count-topic",
        Produced.with(
            WindowedSerdes.timeWindowedSerdeFrom(String.class),
            Serdes.Long()));
```

Key is no longer a plain `String` — need **windowed** key Serde. Internally it can store start (and derive end from window size for tumbling).

Demo: hit producer twice → console shows one window with **count=2** for that 5-minute range; same goes to output topic.

Timestamp: [[24:10](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=1450s)] · [[24:41](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=1481s)] · [[25:11](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=1511s)] · [[25:43](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=1543s)] · [[26:14](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=1574s)] · [[26:46](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=1606s)] · [[27:17](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=1637s)] · [[27:47](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=1667s)] · [[28:18](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=1698s)] · [[28:50](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=1730s)] · [[29:20](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=1760s)] · [[29:50](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=1790s)] · [[30:22](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=1822s)] · [[30:53](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=1853s)] · [[31:23](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=1883s)] · [[31:57](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=1917s)] · [[32:27](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=1947s)] · [[32:58](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=1978s)]

---

### Hopping windows `[32:58]`

Fixed **size**, advances by a fixed **hop** (advance interval). Because hop &lt; size, windows **overlap** → one record can belong to **multiple** windows.

Example: size = 10 min, advance = 5 min:

```
W1: [10:00, 10:10)
W2: [10:05, 10:15)
W3: [10:10, 10:20)
…

Record at 10:07 → W1 and W2
```

```
Timeline:  10:00    10:05    10:10    10:15    10:20
W1:        [──────────────)
W2:              [──────────────)
W3:                     [──────────────)
           ^10:07 hits W1 and W2
```

**Use case:** “Orders in the last 10 minutes, but **update me every 5 minutes**” (rolling / sliding-style reporting with fixed cadence).

Timestamp: [[32:58](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=1978s)] · [[33:30](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=2010s)] · [[34:02](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=2042s)] · [[34:33](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=2073s)]

#### Hopping without grace `[35:05]`

Size 10, advance 5. Events: **10:27, 10:28, 10:41, (late) 10:29**.

Logical windows of interest:

```
[20,30) [25,35) [30,40) [35,45) [40,50) …
```

| Event | Stream time | Updates | Closes |
|---|---|---|---|
| 10:27 | 10:27 | `[20,30)` and `[25,35)` → 1 each | — |
| 10:28 | 10:28 | same two → 2 each | — |
| 10:41 | 10:41 | create/update `[35,45)` and `[40,50)` | close `[20,30)` and `[25,35)` (ends 30, 35 &lt; 41) |
| 10:29 late | 10:41 | would hit closed windows → **discarded** | — |

#### Hopping with grace = 10 min `[38:10]`

Close when `streamTime > windowEnd + grace`.

After 10:41:

- `[20,30)` closes at 30+10=**40** → 10:41 > 40 → **closed**
- `[25,35)` closes at 35+10=**45** → 10:41 &lt; 45 → **still open**

Late **10:29**:

- `[20,30)` closed → no update
- `[25,35)` open → **accepted** (count increases)

```
Grace lets some overlapping windows accept late data longer than others
(depending on each window's end + grace).
```

Timestamp: [[35:05](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=2105s)] · [[35:37](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=2137s)] · [[36:07](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=2167s)] · [[36:38](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=2198s)] · [[37:08](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=2228s)] · [[37:39](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=2259s)] · [[38:10](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=2290s)] · [[38:40](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=2320s)] · [[39:14](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=2354s)] · [[39:45](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=2385s)]

#### Hopping API `[40:17]`

```java
// No grace
.windowedBy(
    TimeWindows.ofSizeWithNoGrace(Duration.ofMinutes(10))
        .advanceBy(Duration.ofMinutes(5)))

// With grace (slide demo: size 5m, grace 1m, advance 1m)
KTable<Windowed<String>, Long> hoppingCounts = orders
    .selectKey((orderId, order) -> order.getUserId())
    .groupByKey()
    .windowedBy(
        TimeWindows.ofSizeAndGrace(Duration.ofMinutes(5), Duration.ofMinutes(1))
            .advanceBy(Duration.ofMinutes(1)))
    .count(Materialized.as("order-count-store"));
```

Only extra vs tumbling: **`.advanceBy(...)`**.

> Note: In older APIs this was `TimeWindows.of(size).advanceBy(hop).grace(…)`. Prefer `ofSizeAndGrace` / `ofSizeWithNoGrace` on current Kafka.

Timestamp: [[40:17](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=2417s)] · [[40:47](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=2447s)]

---

### Session windows `[40:47]`

**Data-driven**, not fixed calendar slices.

**Use case:** average user session length on a site — how long did they browse before going idle?

Idea:

- Group events that occur **close together in time**
- Window **grows** as activity continues
- Close after an **inactivity gap** with no events

```
Activity ……… 10:10     (gap)      10:30
             └ session A closes if inactivity > gap
                              └ new session B starts
```

No fixed “every 10 minutes.” Size = span from first to last event in the session.

#### Session without grace — walk-through `[42:50]`

Inactivity gap = **5 minutes**. Events: **10:27, 10:29, 10:41, (late) 10:32**.

| Event | Stream time | Session behaviour |
|---|---|---|
| 10:27 | 10:27 | New session `[27,27]`, count=1 |
| 10:29 | 10:29 | Gap 2m &lt; 5m → extend to `[27,29]`, count=2 |
| 10:41 | 10:41 | Gap 12m &gt; 5m → **new** session `[41,41]`; old closes (`41 > 29`) |
| 10:32 late | 10:41 | Near old session (3m) but **closed** → not part of new (9m &gt; 5) → **discarded** |

```
Without grace:
  Session1 [27──29] CLOSED
  Session2 [41──41]
  late 32 dropped
```

#### Session with grace = 14 min `[45:22]`

Close when `streamTime > sessionEnd + grace`.

After 10:41: old session end 10:29 + 14 = **10:43**; stream time 10:41 &lt; 10:43 → **still open**.

Late **10:32**:

- Gap to 10:29 is 3m &lt; 5m → can join session 1 → extend to `[27,32]`, count=3; close deadline moves to 32+14=**10:46**
- Gap to session 2 start 10:41 is 9m &gt; 5m → does **not** join session 2

#### Session merge (interesting case) `[47:56]`

Change middle event to **10:36** (instead of 10:41), inactivity 5m, grace 14m.

1. 10:27, 10:29 → session `[27,29]`
2. 10:36 → gap from 29 is 7m &gt; 5 → **new** session `[36,36]`; old still open (grace)
3. Late **10:32**:
   - 32↔29: 3m &lt; 5 → belongs to first session
   - 32↔36: 4m &lt; 5 → also belongs to second session
   → **10:32 is a bridge** → merge into **one** session `[27,36]`, update count and close deadline

```
Before late 32:   [27──29]     [36──36]
After late 32:    [27──────────36]   (merged)
                      ↑ bridge
```

Think **from records**, not from fixed clock buckets.

Timestamp: [[40:47](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=2447s)] · [[41:19](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=2479s)] · [[41:50](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=2510s)] · [[42:20](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=2540s)] · [[42:50](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=2570s)] · [[43:21](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=2601s)] · [[43:52](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=2632s)] · [[44:22](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=2662s)] · [[44:52](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=2692s)] · [[45:22](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=2722s)] · [[45:52](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=2752s)] · [[46:23](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=2783s)] · [[46:53](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=2813s)] · [[47:25](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=2845s)] · [[47:56](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=2876s)] · [[48:26](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=2906s)] · [[48:57](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=2937s)] · [[49:28](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=2968s)] · [[49:58](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=2998s)] · [[50:30](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=3030s)]

#### Session API `[51:02]`

```java
KTable<Windowed<String>, Long> session = orders
    .selectKey((orderId, order) -> order.getUserId())
    .groupByKey()
    .windowedBy(SessionWindows.ofInactivityGapAndGrace(
        Duration.ofMinutes(10),  // inactivity gap
        Duration.ofMinutes(2)))  // grace
    .count(Materialized.as("store-name"));

// or SessionWindows.ofInactivityGapWithNoGrace(Duration.ofMinutes(5))
```

Same overall pattern: `groupByKey` → `windowedBy` → `count` / `aggregate` → optionally `to` output topic for reports. Use case from slides: login / browse sessions and average session duration.

Timestamp: [[51:02](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=3062s)] · [[51:33](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=3093s)]

---

### Choosing a window — comparison

| | Tumbling | Hopping | Session |
|---|---|---|---|
| Size | Fixed | Fixed | Variable (activity span) |
| Advance | = size (no overlap) | `advanceBy` &lt; size | Inactivity gap |
| Record ∈ | Exactly 1 window | ≥ 1 windows | 1 session (or merge) |
| Best for | Per-bucket metrics | Rolling updates every N | User sessions / burst activity |
| Close rule | streamTime &gt; end[+grace] | same | same on session end[+grace] |
| Late / merge | Update if still open | Update open overlapping wins | Can **merge** sessions via bridge |

```mermaid
flowchart TB
  Q{Reporting need?}
  Q -->|Fixed buckets, no overlap| T[Tumbling]
  Q -->|Fixed window, frequent refresh| H[Hopping]
  Q -->|Activity bursts / idle gap| S[Session]
```

---

### End-to-end mental model `[51:33]`

Stateful path without windows:

```
stream → groupByKey → count → KTable<K, Long>
```

With windows — only add window definition; key becomes windowed:

```
stream → groupByKey → windowedBy(...) → count → KTable<Windowed<K>, Long>
```

State conceptually: **key + start + end → aggregate**. Publish to a topic (windowed Serde) or query via interactive queries.

With this lecture, the Streams portion of the playlist (through windowing) is complete.

Timestamp: [[51:33](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=3093s)] · [[52:03](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=3123s)] · [[52:33](https://www.youtube.com/watch?v=SbDUUX0s_zk&t=3153s)]

---

### Interview questions / gotchas he highlights
- Lifetime `count` ≠ “count in last hour” — need windows
- Event time (payload) ≠ record timestamp (metadata) ≠ stream time (max seen)
- Default windowing uses **record timestamp**; override with `TimestampExtractor` for event time
- Stream time never moves backward — late events do not rewind it
- Window close: `streamTime > windowEnd` (+ grace if configured)
- Empty tumbling/hopping windows are **not** pre-materialized as zeros
- Window start inclusive, end exclusive
- Hopping: one record can update **multiple** windows
- Session: no fixed size; inactivity gap; late events can **merge** sessions
- Output key type is `Windowed<K>` — use windowed Serdes when producing
- Prefer understanding close/grace/stream-time over memorizing only API names

---

### Quick revision
- Windows carve infinite streams into finite time (or session) chunks
- Three times: event / record timestamp / stream time (monotonic max)
- Custom `TimestampExtractor` to window on payload time
- Tumbling: fixed, non-overlap, one window per record
- Hopping: fixed size + advance; overlaps; multi-window membership
- Session: inactivity gap; grows with activity; can merge on late bridges
- Grace delays closing so late data can still update
- Close when stream time passes end (+ grace)
- API: `groupByKey().windowedBy(...).count(...)` → `KTable<Windowed<K>, V>`
- Kafka Streams playlist topics through windowing are done


