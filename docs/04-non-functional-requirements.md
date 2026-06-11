# 4. Non-Functional Requirements

---

## 4.1 Scalability

### Horizontal Scaling

Every service is **stateless** — session state lives in JWTs or Redis. This allows any number of replicas to serve requests without coordination.

```mermaid
graph LR
    LB["Load Balancer\n(k8s Service)"]
    R1["order-service\nPod 1"]
    R2["order-service\nPod 2"]
    R3["order-service\nPod 3"]

    LB --> R1 & R2 & R3
    R1 & R2 & R3 --> DB[("PostgreSQL\n(shared connection pool)")]
    R1 & R2 & R3 --> CACHE[("Redis\nCache")]
```

### Kubernetes Horizontal Pod Autoscaler (HPA)

| Service | Min replicas | Max replicas | Scale trigger |
|---------|:-----------:|:------------:|---------------|
| Product Catalog | 2 | 20 | CPU > 60% |
| Order Service | 2 | 10 | CPU > 70% |
| Payment Service | 2 | 6 | RPS > 500 |
| Inventory Service | 2 | 10 | CPU > 65% |
| Notification Service | 1 | 8 | Kafka lag > 1000 msgs |

### Database Scaling

| Concern | Strategy |
|---------|---------|
| Read-heavy (Products) | Read replicas + Elasticsearch |
| Write-heavy (Orders) | Connection pooling via PgBouncer |
| Cache (Inventory) | Redis with write-through policy |
| Search | Elasticsearch 3-node cluster |

### Kafka Partitioning

Topics are partitioned by `orderId` or `userId` so that related events are always processed in order by the same consumer thread.

```
order.events → 12 partitions (keyed by orderId)
payment.events → 6 partitions
inventory.events → 12 partitions
```

---

## 4.2 Fault Tolerance

### Circuit Breakers

Synchronous calls between services wrap the HTTP client with a circuit breaker (Resilience4j or `opossum` for Node.js).

```
State machine:
  CLOSED → (failure rate > 50%) → OPEN → (wait 30s) → HALF_OPEN → (success) → CLOSED
```

### Retry Policy

| Scenario | Retry strategy |
|---------|---------------|
| Kafka consumer failure | Exponential backoff (0s, 5s, 30s) → DLT |
| HTTP service-to-service | 3 retries with jitter (100ms, 500ms, 2s) |
| External payment provider | 2 retries, then mark FAILED + DLT |

### Health Checks

All services expose:
- `GET /health/live` — Kubernetes liveness probe (is the process running?)
- `GET /health/ready` — Kubernetes readiness probe (is the DB connection pool healthy?)

### Graceful Shutdown

On `SIGTERM`, services:
1. Stop accepting new requests
2. Drain in-flight requests (30s timeout)
3. Close DB connections and Kafka consumers
4. Exit

### Data Redundancy

| Component | Redundancy strategy |
|-----------|-------------------|
| PostgreSQL | Primary + 2 read replicas, automated failover (Patroni) |
| Kafka | 3 brokers, replication factor 3, min.insync.replicas=2 |
| Redis | Redis Sentinel or Redis Cluster |
| Elasticsearch | 3-node cluster, 1 replica shard per index |

---

## 4.3 Security

### Authentication & Authorization

```mermaid
sequenceDiagram
    actor Client
    participant GW as API Gateway (Kong)
    participant US as User Service
    participant OS as Order Service

    Client->>US: POST /users/login { credentials }
    US-->>Client: { accessToken (JWT, 15min), refreshToken (1d) }

    Client->>GW: GET /orders/123\nAuthorization: Bearer <JWT>
    GW->>GW: Validate JWT signature (RS256 public key)
    GW->>GW: Check scopes / roles
    GW->>OS: Forward request + X-User-Id, X-User-Role headers
    OS->>OS: Authorise (owner check)
    OS-->>Client: 200 { order }
```

| Layer | Mechanism |
|-------|-----------|
| External API | JWT (RS256), 15-minute access tokens |
| Token refresh | Opaque refresh tokens stored hashed in DB, 1-day TTL |
| Service-to-service | mTLS via Istio (mutual TLS, certificate rotation) |
| Admin endpoints | JWT with `role=admin` claim, checked by each service |

### Input Validation

- All request bodies validated against JSON Schema / Pydantic models before processing
- Parameterised SQL queries only (no string concatenation)
- File uploads scanned and stored in S3 (not served directly by services)

### Secrets Management

```
HashiCorp Vault
├── database credentials (dynamic secrets, rotated every 24h)
├── JWT signing keys (RS256 key pair, rotated quarterly)
├── Kafka SASL credentials
├── Payment provider API keys
└── SMTP / SMS provider credentials

Kubernetes integration: Vault Agent Injector sidecar
```

### Network Security

| Layer | Control |
|-------|---------|
| Ingress | TLS 1.3 only, HSTS, CSP headers |
| Service mesh | mTLS between all pods |
| Egress | Only whitelisted external domains (payment providers, carriers) |
| Network policies | k8s NetworkPolicy: services only talk to their own DB + Kafka |

### Rate Limiting (API Gateway)

| Endpoint | Limit |
|----------|-------|
| `POST /users/login` | 10 req / min per IP |
| `POST /users/register` | 5 req / min per IP |
| `POST /payments` | 20 req / min per user |
| `GET /products/search` | 100 req / min per user |

---

## 4.4 Monitoring & Observability

### Three Pillars

#### Metrics (Prometheus + Grafana)

Every service exposes a `/metrics` endpoint (Prometheus format). Key metrics:

| Metric | Type | Labels |
|--------|------|--------|
| `http_request_duration_seconds` | Histogram | service, method, path, status |
| `http_requests_total` | Counter | service, method, path, status |
| `kafka_consumer_lag` | Gauge | topic, partition, consumer_group |
| `db_query_duration_seconds` | Histogram | service, query_type |
| `circuit_breaker_state` | Gauge | service, dependency |

#### Distributed Tracing (Jaeger + OpenTelemetry)

Every request carries a `traceparent` header (W3C Trace Context). Spans are created for:
- HTTP handler entry/exit
- Database queries
- Kafka produce/consume
- External HTTP calls

This allows end-to-end request traces across services.

```
Trace: POST /orders
  [0ms]  API Gateway — route
  [2ms]  Order Service — handler
  [5ms]  Order Service — DB insert
  [7ms]  Order Service — Kafka produce (OrderCreated)
  [8ms]  → response 201
```

#### Centralised Logging (ELK Stack)

All services log JSON to stdout. Fluentd/Filebeat ships logs to Elasticsearch.

```json
{
  "timestamp": "2024-01-15T10:30:01.234Z",
  "level": "info",
  "service": "order-service",
  "traceId": "abc123",
  "spanId": "def456",
  "userId": "uuid",
  "message": "Order created",
  "orderId": "uuid",
  "totalAmount": 329.97
}
```

### Alerting Rules

| Alert | Threshold | Severity |
|-------|-----------|----------|
| Service error rate > 5% | 5 min window | P1 |
| Payment service error rate > 1% | 2 min window | P0 |
| Kafka consumer lag > 5000 msgs | 5 min | P2 |
| DLT receives any message | Immediate | P2 |
| DB replica lag > 10s | 2 min | P1 |
| Pod restart count > 5 in 10 min | 10 min | P2 |

---

## 4.5 Deployment

### CI/CD Pipeline

```mermaid
graph LR
    PR["Pull Request"] --> CI

    subgraph "CI (GitHub Actions)"
        CI["Lint\nUnit Tests\nIntegration Tests\nContainer Build\nTrivy Scan"]
    end

    CI -->|on merge to main| STAGING["Deploy to Staging\n(Helm upgrade)"]
    STAGING -->|smoke tests pass| PROD["Deploy to Production\nCanary 5% → 50% → 100%"]
```

### Helm Chart Structure

```
charts/
└── ecommerce/
    ├── Chart.yaml
    ├── values.yaml          # defaults
    ├── values.staging.yaml
    ├── values.production.yaml
    └── templates/
        ├── deployment.yaml
        ├── service.yaml
        ├── hpa.yaml
        ├── configmap.yaml
        └── ingress.yaml
```

### Canary Deployment Strategy

New versions are rolled out progressively. Traffic is split by Istio VirtualService weights:

```
v2 rollout:
  Step 1: 5%  traffic to v2  → monitor error rate for 10 min
  Step 2: 25% traffic to v2  → monitor for 10 min
  Step 3: 50% traffic to v2  → monitor for 20 min
  Step 4: 100% traffic to v2 → retire v1 pods
```

Automatic rollback triggers if error rate increases > 2% compared to baseline.

### Environment Strategy

| Environment | Purpose | Data |
|-------------|---------|------|
| Development | Local Docker Compose | Seeded test data |
| Staging | Full k8s cluster, ~10% size | Anonymised production copy |
| Production | Full k8s cluster, multi-AZ | Live data |
