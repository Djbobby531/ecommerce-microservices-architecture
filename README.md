# E-Commerce Microservices Architecture

A comprehensive system design document for a scalable, fault-tolerant microservices-based e-commerce platform. Covers service definitions, API contracts, communication patterns, non-functional requirements, and trade-off analysis.

---

## Table of Contents

| # | Document | Description |
|---|----------|-------------|
| 1 | [System Overview](docs/01-system-overview.md) | Architecture goals, tech stack, high-level diagram |
| 2 | [Service Definitions](docs/02-services.md) | 6 core services — responsibilities, APIs, data storage |
| 3 | [Communication Patterns](docs/03-communication-patterns.md) | Sync REST, async Kafka events, sequence diagrams |
| 4 | [Non-Functional Requirements](docs/04-non-functional-requirements.md) | Scalability, security, fault tolerance, monitoring, deployment |
| 5 | [Challenges & Trade-offs](docs/05-challenges-and-tradeoffs.md) | Distributed transactions, consistency, operational complexity |

---

## Architecture at a Glance

```mermaid
graph TB
    Client(["Client\nWeb / Mobile"])
    CDN["CDN\nStatic Assets"]
    AG["API Gateway\nAuth · Routing · Rate-limit"]

    subgraph Services
        US["User Service\n:8001"]
        PC["Product Catalog\n:8002"]
        OS["Order Service\n:8003"]
        PS["Payment Service\n:8004"]
        IS["Inventory Service\n:8005"]
        SS["Shipping Service\n:8006"]
        NS["Notification Service\n:8007"]
    end

    subgraph "Async Backbone"
        KB["Apache Kafka"]
    end

    subgraph "Data Stores"
        direction TB
        PG1[("PostgreSQL\nUsers")]
        PG2[("PostgreSQL\nProducts + ES")]
        PG3[("PostgreSQL\nOrders")]
        PG4[("PostgreSQL\nPayments")]
        PG5[("PostgreSQL + Redis\nInventory")]
        PG6[("PostgreSQL\nShipping")]
        MG[("MongoDB\nNotifications")]
    end

    Client -->|HTTPS| AG
    Client --> CDN
    AG --> US & PC & OS & PS & IS & SS

    US --> PG1
    PC --> PG2
    OS --> PG3
    PS --> PG4
    IS --> PG5
    SS --> PG6
    NS --> MG

    OS & PS & IS & SS & US -->|publish events| KB
    KB -->|consume events| OS & PS & IS & SS & NS
```

---

## Six Core Services

| Service | Primary Role | Database | Port |
|---------|-------------|----------|------|
| **User Service** | Registration, auth, JWT issuance | PostgreSQL | 8001 |
| **Product Catalog** | Products, categories, search | PostgreSQL + Elasticsearch | 8002 |
| **Order Service** | Cart, checkout, order lifecycle | PostgreSQL | 8003 |
| **Payment Service** | Payment processing, refunds | PostgreSQL | 8004 |
| **Inventory Service** | Stock levels, reservations | PostgreSQL + Redis | 8005 |
| **Shipping Service** | Rates, fulfillment, tracking | PostgreSQL | 8006 |
| **Notification Service** | Email, SMS, push | MongoDB | 8007 |

---

## Quick Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| API Gateway | Kong | Plugin ecosystem, JWT validation, rate limiting |
| Async messaging | Apache Kafka | High throughput, replay, durable event log |
| Container runtime | Docker + Kubernetes | Industry standard, horizontal scaling |
| Auth | JWT (HS256/RS256) | Stateless, works across service boundaries |
| Tracing | Jaeger | OpenTelemetry-compatible distributed tracing |
| Metrics | Prometheus + Grafana | De-facto standard for k8s observability |
| Log aggregation | ELK Stack | Centralized structured logging |
| Secrets | HashiCorp Vault | Dynamic secrets, rotation, audit trail |
