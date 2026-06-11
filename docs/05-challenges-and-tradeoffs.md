# 5. Challenges & Trade-offs

---

## 5.1 Distributed Transactions

### The Problem

In a monolith, placing an order is a single ACID transaction:

```sql
BEGIN;
  INSERT INTO orders ...;
  UPDATE inventory SET quantity = quantity - 1 ...;
  INSERT INTO payments ...;
COMMIT;  -- all or nothing
```

In microservices, these operations span three independent databases. There is no global transaction manager.

### Our Solution: Choreography-based Saga

Each service performs its local transaction and publishes an event. Downstream services react and either succeed or publish a compensating event.

```
OrderCreated
  → InventoryReserved      (Inventory Service)
  → PaymentCompleted       (Payment Service)
  → ShipmentCreated        (Shipping Service)

If PaymentFailed:
  → OrderCancelled         (Order Service)
  → InventoryReleased      (Inventory Service — compensation)
```

**Trade-off:** Eventual consistency means there is a window (milliseconds to seconds) where different services hold conflicting state. The order might be PENDING while inventory is already reserved. The UI must handle this gracefully (show "processing" rather than a hard state).

**Alternative considered — Orchestration Saga (rejected):** A central saga orchestrator (e.g., Temporal) would have removed choreography complexity, but introduced a single point of failure and tight coupling to one more service.

---

## 5.2 Data Consistency & Eventual Consistency

### Trade-off table

| Scenario | Consistency model | Acceptable? |
|----------|------------------|-------------|
| User balance / payment record | Strong (ACID within service) | Yes |
| Inventory stock displayed to shopper | Eventual (Redis cache, ~1s lag) | Yes — overselling handled by reservation |
| Order status visible to customer | Eventual (~2s end-to-end) | Yes |
| Product price change visible | Eventual (ES index refresh ~5s) | Yes |

### Overselling Prevention

Even with eventual consistency on the display layer, the **Inventory Service** enforces a hard constraint via a PostgreSQL `CHECK (quantity_on_hand >= quantity_reserved)` and a Redis atomic `DECR`. The two-phase reserve → commit pattern ensures stock is never over-allocated.

---

## 5.3 Service Discovery & Network Latency

### Discovery

Services are discovered via **Kubernetes DNS** (`order-service.ecommerce.svc.cluster.local`). No external service registry (Consul/Eureka) is needed within the cluster.

### Latency Budget

A user-facing request through the API gateway may fan out through multiple services. A typical order-placement adds:

| Hop | P99 latency |
|-----|-------------|
| API Gateway → Order Service | 5ms |
| Order Service → PostgreSQL | 8ms |
| Order Service → Kafka (async, non-blocking) | 3ms |
| Total client-visible | ~20ms |

Downstream async work (inventory, payment, notifications) happens out of band and does not affect the user-facing response time.

**Trade-off:** The async model means the client receives a `201 PENDING` immediately. The order isn't confirmed until payment completes (~2-3s later). Clients must poll `GET /orders/{id}` or use WebSockets/SSE for real-time status updates.

---

## 5.4 Testing Complexity

| Test type | Challenge | Strategy |
|-----------|-----------|---------|
| Unit tests | Easy per service | Standard Jest/PyTest mocks |
| Integration tests | Each service needs its own DB + Kafka | Testcontainers — spin up real dependencies per test run |
| Contract tests | Consumer/provider API drift | Pact — publish consumer-driven contracts to Pact Broker |
| End-to-end tests | Full stack needed | Staging environment + Playwright/Cypress against real cluster |
| Chaos tests | Unknown failure modes | Chaos Monkey / Litmus Chaos on staging |

**Trade-off:** The test pyramid is inverted compared to a monolith. Integration and contract tests carry more weight and require more infrastructure. Build times increase as a result.

---

## 5.5 Operational Overhead

### What gets harder

| Concern | Monolith | Microservices |
|---------|----------|--------------|
| Deployment | 1 artifact | 7 services × own pipelines |
| Log tracing | grep one log file | Requires traceId correlation across ELK |
| Local development | `npm start` | docker-compose with 7 containers |
| Schema migrations | 1 migration tool | Per-service, must be backwards-compatible |
| On-call debugging | Single codebase | Must know which service to look at first |

### Mitigations

- **Developer experience:** A single `docker-compose up` file spins up all services locally with seeded data
- **Contract testing:** Pact prevents integration breakage without needing the full stack running
- **Runbooks:** Each service has a dedicated runbook covering common failure modes and escalation paths
- **Observability platform:** Grafana dashboards and Jaeger traces reduce MTTR significantly

---

## 5.6 Schema Evolution & API Versioning

### Kafka Schema Evolution

Avro schemas are registered in **Confluent Schema Registry**. Only backwards-compatible changes are allowed without a major version bump:
- Adding optional fields: allowed
- Removing required fields: forbidden (must version the topic)
- Renaming fields: forbidden

### REST API Versioning

APIs are versioned via URL prefix (`/v1/orders`, `/v2/orders`). Breaking changes require a new version. Old versions are deprecated with a sunset header:

```
Sunset: Sat, 01 Mar 2025 00:00:00 GMT
Deprecation: true
Link: <https://api.example.com/v2/orders>; rel="successor-version"
```

---

## 5.7 Summary of Key Trade-offs

| Trade-off | Decision | Cost |
|-----------|----------|------|
| Autonomy over consistency | Each service owns its DB | Eventual consistency, complex sagas |
| Async over sync | Kafka for state changes | Complex debugging, no immediate feedback |
| Database-per-service | No shared schema | Data duplication (e.g., username stored in multiple services) |
| Choreography over orchestration | No central saga brain | Harder to visualise the overall flow |
| k8s over managed PaaS | Full control, portability | Higher operational overhead |
| REST + Kafka over GraphQL | Simpler caching, pub/sub | No single-request graph queries |
