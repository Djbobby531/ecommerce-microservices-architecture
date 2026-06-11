# 1. System Overview

## 1.1 Goals

| Goal | Description |
|------|-------------|
| **Scalability** | Each service scales independently based on load |
| **Team autonomy** | Separate repos, pipelines, and release cycles per service |
| **Fault isolation** | A failure in Payment does not bring down Product Catalog |
| **Technology flexibility** | Each service can evolve its tech stack independently |
| **Observability** | Full distributed tracing, metrics, and log correlation |

---

## 1.2 Architectural Style

The platform follows a **polyglot microservices** style with:

- **Database-per-service** — no shared databases; each service owns its schema
- **API Gateway pattern** — all external traffic enters through a single gateway
- **Event-driven backbone** — state changes propagate via Kafka events, not direct calls
- **CQRS-lite** — the Product Catalog maintains a read-optimised Elasticsearch index alongside its write store

---

## 1.3 System Layers

```
┌─────────────────────────────────────────────────────────────┐
│                         Clients                             │
│           Web SPA  ·  Mobile App  ·  3rd-party             │
└───────────────────────────┬─────────────────────────────────┘
                            │ HTTPS
┌───────────────────────────▼─────────────────────────────────┐
│                      Edge Layer                             │
│   CDN (static assets)   │   API Gateway (Kong)             │
│                         │   · JWT validation               │
│                         │   · Rate limiting                │
│                         │   · Request routing              │
└───────────────────────────┬─────────────────────────────────┘
                            │ HTTP/REST
┌───────────────────────────▼─────────────────────────────────┐
│                    Service Mesh (mTLS)                      │
│                                                             │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐      │
│  │   User   │ │ Product  │ │  Order   │ │ Payment  │      │
│  │ Service  │ │ Catalog  │ │ Service  │ │ Service  │      │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘      │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐                   │
│  │Inventory │ │Shipping  │ │Notif.    │                   │
│  │ Service  │ │ Service  │ │ Service  │                   │
│  └──────────┘ └──────────┘ └──────────┘                   │
└───────────────────────────┬─────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────┐
│               Async Event Backbone (Kafka)                  │
└─────────────────────────────────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────┐
│                      Data Layer                             │
│  PostgreSQL × 5  ·  MongoDB × 1  ·  Elasticsearch  ·  Redis│
└─────────────────────────────────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────┐
│                   Observability Platform                    │
│       Jaeger  ·  Prometheus  ·  Grafana  ·  ELK            │
└─────────────────────────────────────────────────────────────┘
```

---

## 1.4 Technology Stack

### Runtime & Frameworks
| Component | Technology | Notes |
|-----------|-----------|-------|
| Services | Node.js (Express) / Python (FastAPI) | Per-team choice |
| Container runtime | Docker | OCI-compliant images |
| Orchestration | Kubernetes (k8s) | GKE / EKS / AKS |
| Service mesh | Istio | mTLS, traffic management |
| API Gateway | Kong | Declarative config via KongIngress |

### Data Stores
| Store | Use case |
|-------|---------|
| PostgreSQL | Transactional data (users, orders, payments, inventory, shipping) |
| MongoDB | Semi-structured notification history and templates |
| Elasticsearch | Full-text product search, faceted filtering |
| Redis | Inventory cache, session cache, idempotency keys |

### Messaging
| Component | Technology |
|-----------|-----------|
| Message broker | Apache Kafka |
| Schema registry | Confluent Schema Registry (Avro) |
| Dead letter queues | Per-topic `.DLT` topics |

### Observability
| Concern | Tool |
|---------|------|
| Distributed tracing | Jaeger + OpenTelemetry |
| Metrics | Prometheus + Grafana |
| Log aggregation | Elasticsearch + Logstash + Kibana (ELK) |
| Alerting | Grafana Alerting / PagerDuty |

### Security
| Concern | Tool |
|---------|------|
| External auth | JWT (RS256) validated at API Gateway |
| Internal service auth | mTLS via Istio |
| Secrets management | HashiCorp Vault |
| Vulnerability scanning | Trivy (container images) |

---

## 1.5 Deployment Overview

```mermaid
graph TB
    subgraph "GitHub Actions CI/CD"
        CI["Build · Test · Lint · Scan"]
        PUSH["Push Docker Image\nto Registry"]
        DEPLOY["Helm upgrade\n→ Kubernetes"]
    end

    subgraph "Kubernetes Cluster"
        subgraph "namespace: ecommerce"
            SVC1["user-service\nDeployment × 3"]
            SVC2["product-catalog\nDeployment × 3"]
            SVC3["order-service\nDeployment × 3"]
            SVC4["payment-service\nDeployment × 2"]
            SVC5["inventory-service\nDeployment × 3"]
            SVC6["shipping-service\nDeployment × 2"]
            SVC7["notification-service\nDeployment × 2"]
        end
        subgraph "namespace: infra"
            KAFKA["Kafka\nStatefulSet × 3"]
            PG["PostgreSQL\n(per service)"]
            REDIS_K["Redis\nStatefulSet"]
            ES_K["Elasticsearch\nStatefulSet × 3"]
        end
    end

    CI --> PUSH --> DEPLOY --> SVC1
```
