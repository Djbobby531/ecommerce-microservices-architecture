# 3. Communication Patterns

The platform uses two communication modes depending on latency requirements and coupling tolerances.

| Mode | Protocol | When to use |
|------|----------|-------------|
| **Synchronous** | REST / HTTP | Real-time reads; user-facing requests needing an immediate response |
| **Asynchronous** | Apache Kafka | State changes; multi-consumer fan-out; long-running workflows |

---

## 3.1 Synchronous Communication (REST)

External clients always talk through the **API Gateway**. Service-to-service synchronous calls are minimised and only used when a blocking response is required (e.g., an admin reading inventory levels directly).

```mermaid
sequenceDiagram
    actor Client
    participant GW as API Gateway
    participant US as User Service
    participant PC as Product Catalog
    participant OS as Order Service

    Client->>GW: POST /users/login
    GW->>US: forward request
    US-->>GW: 200 { token }
    GW-->>Client: 200 { token }

    Client->>GW: GET /products/search?q=headphones
    GW->>GW: validate JWT
    GW->>PC: forward request
    PC-->>GW: 200 { products[] }
    GW-->>Client: 200 { products[] }

    Client->>GW: POST /orders
    GW->>GW: validate JWT
    GW->>OS: forward request (with user context header)
    OS-->>GW: 201 { orderId, status: PENDING }
    GW-->>Client: 201 { orderId }
```

---

## 3.2 Asynchronous Communication (Kafka)

All domain state transitions are published as **immutable events** to Kafka topics. Services subscribe only to the topics they care about.

### Kafka Topic Map

| Topic | Producers | Consumers |
|-------|-----------|-----------|
| `user.events` | User Service | Notification Service |
| `product.events` | Product Catalog | Inventory Service (sync stock data) |
| `order.events` | Order Service | Payment, Inventory, Shipping, Notification |
| `payment.events` | Payment Service | Order Service, Inventory Service, Notification, Shipping |
| `inventory.events` | Inventory Service | Order Service, Notification Service |
| `shipping.events` | Shipping Service | Order Service, Notification Service |

### Event Schema Convention (Avro)

```json
{
  "eventId":   "uuid",
  "eventType": "OrderCreated",
  "topic":     "order.events",
  "version":   "1",
  "timestamp": "2024-01-15T10:30:00Z",
  "source":    "order-service",
  "payload":   { ... }
}
```

---

## 3.3 Order Placement — Full Event Flow

This is the most critical workflow. It spans 5 services and is implemented as a **Choreography-based Saga**.

```mermaid
sequenceDiagram
    actor Customer
    participant GW as API Gateway
    participant OS as Order Service
    participant IS as Inventory Service
    participant PS as Payment Service
    participant SS as Shipping Service
    participant NS as Notification Service

    Customer->>GW: POST /orders
    GW->>OS: Create order

    OS->>OS: Save order (status=PENDING)
    OS-->>Customer: 201 { orderId, status: PENDING }

    Note over OS: Publishes → order.events: OrderCreated

    IS->>IS: Consume OrderCreated
    IS->>IS: Reserve stock units
    IS-->>IS: Publish inventory.events: InventoryReserved

    PS->>PS: Consume OrderCreated
    PS->>PS: Charge customer via Stripe
    alt Payment success
        PS-->>PS: Publish payment.events: PaymentCompleted
        OS->>OS: Consume PaymentCompleted → status=CONFIRMED
        Note over OS: Publishes → order.events: OrderConfirmed
        NS->>NS: Consume PaymentCompleted → Send receipt email
        IS->>IS: Consume PaymentCompleted → Commit reservation
        SS->>SS: Consume PaymentCompleted → Create shipment
        SS-->>SS: Publish shipping.events: ShipmentDispatched
        OS->>OS: Consume ShipmentDispatched → status=SHIPPED
        NS->>NS: Consume ShipmentDispatched → Send tracking email
    else Payment failed
        PS-->>PS: Publish payment.events: PaymentFailed
        OS->>OS: Consume PaymentFailed → status=CANCELLED
        IS->>IS: Consume PaymentFailed → Release reservation
        NS->>NS: Consume PaymentFailed → Send failure notification
    end
```

---

## 3.4 Order Cancellation — Saga Compensation

If a customer cancels, compensating transactions reverse the previously completed steps.

```mermaid
sequenceDiagram
    actor Customer
    participant OS as Order Service
    participant IS as Inventory Service
    participant PS as Payment Service
    participant NS as Notification Service

    Customer->>OS: PUT /orders/{id}/cancel
    OS->>OS: Set status=CANCELLED
    Note over OS: Publishes order.events: OrderCancelled

    IS->>IS: Consume OrderCancelled → Release stock reservation
    IS-->>IS: Publish InventoryReleased

    PS->>PS: Consume OrderCancelled → Issue refund (if charged)
    PS-->>PS: Publish RefundIssued

    NS->>NS: Consume OrderCancelled → Send cancellation email
```

---

## 3.5 Service Interaction Overview

```mermaid
graph LR
    GW["API Gateway"]

    GW -->|REST| US["User Service"]
    GW -->|REST| PC["Product Catalog"]
    GW -->|REST| OS["Order Service"]
    GW -->|REST| PS["Payment Service"]
    GW -->|REST| IS["Inventory Service"]
    GW -->|REST| SS["Shipping Service"]

    OS -->|OrderCreated\nOrderCancelled| KB["Kafka"]
    PS -->|PaymentCompleted\nPaymentFailed\nRefundIssued| KB
    IS -->|InventoryReserved\nInventoryFailed\nInventoryLow| KB
    SS -->|ShipmentDispatched\nShipmentDelivered| KB
    US -->|UserRegistered| KB

    KB -->|PaymentCompleted\nPaymentFailed| OS
    KB -->|OrderCreated\nOrderCancelled\nPaymentFailed\nPaymentCompleted| IS
    KB -->|PaymentCompleted| SS
    KB -->|ALL events| NS["Notification Service"]
    KB -->|ShipmentDispatched\nShipmentDelivered| OS
```

---

## 3.6 Dead Letter Queue (DLQ) Strategy

Every consumer has a corresponding DLQ topic (`.DLT` suffix). Failed messages (after N retries) are routed there for manual inspection or replaying.

```
order.events          → normal consumption
order.events.DLT      → failed messages after 3 retries

Retry policy: exponential backoff
  Attempt 1: immediate
  Attempt 2: 5s
  Attempt 3: 30s
  → DLT
```

An **alerting rule** fires whenever a DLT receives a message, paging the on-call engineer.

---

## 3.7 Idempotency

All Kafka consumers are **idempotent** — processing the same event twice produces no additional side effects. This is enforced via:

- **Database unique constraints** on `order_id`, `idempotency_key`
- **Redis idempotency keys** for payment charges (`SET NX EX 86400`)
- **Event deduplication** using `eventId` stored in a processed-events table
