# 2. Service Definitions

Each service is independently deployable, owns its own database, and communicates via REST (synchronous) or Kafka events (asynchronous).

---

## 2.1 User Service

### Responsibilities
- User registration and account management
- Password hashing and credential verification
- JWT issuance and refresh token management
- OAuth2 / social login integration
- Role and permission management (customer, admin, seller)

### Database Schema

```sql
-- PostgreSQL
CREATE TABLE users (
  id            UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
  email         TEXT        UNIQUE NOT NULL,
  username      TEXT        UNIQUE NOT NULL,
  hashed_password TEXT      NOT NULL,
  role          TEXT        NOT NULL DEFAULT 'customer', -- customer | seller | admin
  is_active     BOOLEAN     NOT NULL DEFAULT true,
  created_at    TIMESTAMPTZ DEFAULT now(),
  updated_at    TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE refresh_tokens (
  id         UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id    UUID        REFERENCES users(id) ON DELETE CASCADE,
  token_hash TEXT        NOT NULL,
  expires_at TIMESTAMPTZ NOT NULL,
  revoked_at TIMESTAMPTZ
);
```

### REST API

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `POST` | `/users/register` | No | Register a new user |
| `POST` | `/users/login` | No | Authenticate, return JWT + refresh token |
| `POST` | `/users/token/refresh` | Refresh token | Issue a new access JWT |
| `POST` | `/users/logout` | JWT | Revoke refresh token |
| `GET` | `/users/{id}` | JWT | Get user profile |
| `PUT` | `/users/{id}` | JWT (owner) | Update profile |
| `DELETE` | `/users/{id}` | JWT (admin) | Deactivate account |
| `GET` | `/users` | JWT (admin) | List users (paginated) |

**Example — Register request/response:**
```json
// POST /users/register
// Request
{ "email": "alice@example.com", "username": "alice", "password": "SecureP@ss1" }

// Response 201
{
  "user": { "id": "uuid", "email": "alice@example.com", "username": "alice", "role": "customer" },
  "token": "<JWT>",
  "refreshToken": "<opaque-token>"
}
```

### Events Published

| Event | Topic | Trigger |
|-------|-------|---------|
| `UserRegistered` | `user.events` | New account created |
| `UserDeleted` | `user.events` | Account deactivated |
| `PasswordChanged` | `user.events` | Password updated |

---

## 2.2 Product Catalog Service

### Responsibilities
- Product and category CRUD (admin)
- Product listing, filtering, and full-text search (via Elasticsearch)
- Product image metadata management
- Price and SKU management
- Read-model synchronisation to Elasticsearch on write

### Database Schema

```sql
-- PostgreSQL (write store)
CREATE TABLE categories (
  id          UUID  PRIMARY KEY DEFAULT gen_random_uuid(),
  name        TEXT  NOT NULL,
  parent_id   UUID  REFERENCES categories(id),
  slug        TEXT  UNIQUE NOT NULL
);

CREATE TABLE products (
  id           UUID    PRIMARY KEY DEFAULT gen_random_uuid(),
  sku          TEXT    UNIQUE NOT NULL,
  name         TEXT    NOT NULL,
  description  TEXT,
  price        NUMERIC(12,2) NOT NULL,
  currency     CHAR(3)       NOT NULL DEFAULT 'USD',
  category_id  UUID    REFERENCES categories(id),
  is_active    BOOLEAN NOT NULL DEFAULT true,
  created_at   TIMESTAMPTZ   DEFAULT now(),
  updated_at   TIMESTAMPTZ   DEFAULT now()
);

CREATE TABLE product_images (
  id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  product_id UUID REFERENCES products(id) ON DELETE CASCADE,
  url        TEXT NOT NULL,
  is_primary BOOLEAN DEFAULT false
);
```

```json
// Elasticsearch index: products
{
  "mappings": {
    "properties": {
      "id":          { "type": "keyword" },
      "name":        { "type": "text", "analyzer": "english" },
      "description": { "type": "text", "analyzer": "english" },
      "price":       { "type": "double" },
      "category":    { "type": "keyword" },
      "is_active":   { "type": "boolean" }
    }
  }
}
```

### REST API

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `GET` | `/products` | No | List products (pagination, filters) |
| `GET` | `/products/search?q=` | No | Full-text search via Elasticsearch |
| `GET` | `/products/{id}` | No | Get single product |
| `POST` | `/products` | JWT (admin/seller) | Create product |
| `PUT` | `/products/{id}` | JWT (admin/seller) | Update product |
| `DELETE` | `/products/{id}` | JWT (admin) | Soft-delete product |
| `GET` | `/categories` | No | List categories |
| `POST` | `/categories` | JWT (admin) | Create category |

**Example — Product search response:**
```json
// GET /products/search?q=wireless+headphones&category=electronics&minPrice=50&maxPrice=300&page=1&limit=20
// Response 200
{
  "total": 142,
  "page": 1,
  "limit": 20,
  "products": [
    {
      "id": "uuid",
      "sku": "WH-1000XM5",
      "name": "Sony WH-1000XM5 Headphones",
      "price": 279.99,
      "currency": "USD",
      "primaryImage": "https://cdn.example.com/wh1000xm5.jpg"
    }
  ]
}
```

### Events Published

| Event | Topic | Trigger |
|-------|-------|---------|
| `ProductCreated` | `product.events` | New product saved |
| `ProductUpdated` | `product.events` | Price or details change |
| `ProductDeleted` | `product.events` | Product deactivated |

---

## 2.3 Order Service

### Responsibilities
- Shopping cart management (server-side)
- Checkout orchestration (calls Inventory to reserve stock)
- Order lifecycle management: `PENDING → CONFIRMED → PROCESSING → SHIPPED → DELIVERED → CANCELLED`
- Order history and tracking

### Database Schema

```sql
-- PostgreSQL
CREATE TYPE order_status AS ENUM
  ('PENDING','CONFIRMED','PROCESSING','SHIPPED','DELIVERED','CANCELLED','REFUNDED');

CREATE TABLE orders (
  id             UUID         PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id        UUID         NOT NULL,
  status         order_status NOT NULL DEFAULT 'PENDING',
  total_amount   NUMERIC(12,2) NOT NULL,
  currency       CHAR(3)       NOT NULL DEFAULT 'USD',
  shipping_address JSONB       NOT NULL,
  created_at     TIMESTAMPTZ  DEFAULT now(),
  updated_at     TIMESTAMPTZ  DEFAULT now()
);

CREATE TABLE order_items (
  id          UUID    PRIMARY KEY DEFAULT gen_random_uuid(),
  order_id    UUID    REFERENCES orders(id) ON DELETE CASCADE,
  product_id  UUID    NOT NULL,
  sku         TEXT    NOT NULL,
  name        TEXT    NOT NULL,
  quantity    INT     NOT NULL CHECK (quantity > 0),
  unit_price  NUMERIC(12,2) NOT NULL
);
```

### REST API

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `POST` | `/orders` | JWT | Create order (checkout) |
| `GET` | `/orders/{id}` | JWT (owner/admin) | Get order details |
| `GET` | `/orders` | JWT (admin) | List all orders |
| `GET` | `/users/{userId}/orders` | JWT (owner/admin) | Get user's orders |
| `PUT` | `/orders/{id}/cancel` | JWT (owner/admin) | Cancel order |

**Example — Create order:**
```json
// POST /orders
// Request
{
  "items": [
    { "productId": "uuid-1", "quantity": 2 },
    { "productId": "uuid-2", "quantity": 1 }
  ],
  "shippingAddress": {
    "line1": "123 Main St", "city": "Austin", "state": "TX", "zip": "78701", "country": "US"
  }
}

// Response 201
{
  "orderId": "uuid",
  "status": "PENDING",
  "totalAmount": 329.97,
  "currency": "USD",
  "items": [...]
}
```

### Events Published & Consumed

| Direction | Event | Topic |
|-----------|-------|-------|
| Publishes | `OrderCreated` | `order.events` |
| Publishes | `OrderCancelled` | `order.events` |
| Publishes | `OrderCompleted` | `order.events` |
| Consumes | `PaymentCompleted` | `payment.events` → transitions to CONFIRMED |
| Consumes | `PaymentFailed` | `payment.events` → transitions to CANCELLED |
| Consumes | `InventoryReservationFailed` | `inventory.events` → transitions to CANCELLED |
| Consumes | `ShipmentDispatched` | `shipping.events` → transitions to SHIPPED |
| Consumes | `ShipmentDelivered` | `shipping.events` → transitions to DELIVERED |

---

## 2.4 Payment Service

### Responsibilities
- Initiate and process payments via Stripe / PayPal
- Idempotent payment processing (prevents duplicate charges)
- Refund processing
- Payment audit trail

### Database Schema

```sql
-- PostgreSQL
CREATE TYPE payment_status AS ENUM ('PENDING','COMPLETED','FAILED','REFUNDED');

CREATE TABLE payments (
  id                UUID           PRIMARY KEY DEFAULT gen_random_uuid(),
  order_id          UUID           UNIQUE NOT NULL,
  user_id           UUID           NOT NULL,
  amount            NUMERIC(12,2)  NOT NULL,
  currency          CHAR(3)        NOT NULL,
  status            payment_status NOT NULL DEFAULT 'PENDING',
  provider          TEXT           NOT NULL,  -- 'stripe' | 'paypal'
  provider_txn_id   TEXT,                     -- external transaction ref
  idempotency_key   TEXT           UNIQUE NOT NULL,
  created_at        TIMESTAMPTZ    DEFAULT now(),
  updated_at        TIMESTAMPTZ    DEFAULT now()
);

CREATE TABLE refunds (
  id          UUID           PRIMARY KEY DEFAULT gen_random_uuid(),
  payment_id  UUID           REFERENCES payments(id),
  amount      NUMERIC(12,2)  NOT NULL,
  reason      TEXT,
  status      TEXT           NOT NULL DEFAULT 'PENDING',
  created_at  TIMESTAMPTZ    DEFAULT now()
);
```

### REST API

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `POST` | `/payments` | JWT | Initiate payment for an order |
| `GET` | `/payments/{id}` | JWT (owner/admin) | Get payment status |
| `GET` | `/orders/{orderId}/payment` | JWT (owner/admin) | Get payment for an order |
| `POST` | `/payments/{id}/refund` | JWT (admin) | Issue a refund |
| `POST` | `/payments/webhook` | Hmac sig | Provider webhook (Stripe/PayPal) |

**Example — Initiate payment:**
```json
// POST /payments
// Request
{
  "orderId": "uuid",
  "paymentMethod": { "type": "card", "token": "tok_visa" },
  "idempotencyKey": "order-uuid-attempt-1"
}

// Response 200
{
  "paymentId": "uuid",
  "status": "COMPLETED",
  "providerTxnId": "ch_3abc123",
  "amount": 329.97,
  "currency": "USD"
}
```

### Events Published & Consumed

| Direction | Event | Topic |
|-----------|-------|-------|
| Publishes | `PaymentCompleted` | `payment.events` |
| Publishes | `PaymentFailed` | `payment.events` |
| Publishes | `RefundIssued` | `payment.events` |
| Consumes | `OrderCreated` | `order.events` → triggers payment flow |

---

## 2.5 Inventory Service

### Responsibilities
- Track real-time stock levels per product/SKU
- Reserve stock when an order is placed (two-phase commit alternative via Saga)
- Release reservations on order cancellation or payment failure
- Publish low-stock alerts for warehouse management

### Database Schema

```sql
-- PostgreSQL
CREATE TABLE inventory (
  product_id      UUID    PRIMARY KEY,
  sku             TEXT    UNIQUE NOT NULL,
  quantity_on_hand INT    NOT NULL DEFAULT 0 CHECK (quantity_on_hand >= 0),
  quantity_reserved INT   NOT NULL DEFAULT 0 CHECK (quantity_reserved >= 0),
  reorder_level   INT    NOT NULL DEFAULT 10,
  updated_at      TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE inventory_reservations (
  id          UUID  PRIMARY KEY DEFAULT gen_random_uuid(),
  order_id    UUID  NOT NULL,
  product_id  UUID  NOT NULL,
  quantity    INT   NOT NULL,
  status      TEXT  NOT NULL DEFAULT 'RESERVED', -- RESERVED | RELEASED | COMMITTED
  expires_at  TIMESTAMPTZ NOT NULL,
  created_at  TIMESTAMPTZ DEFAULT now()
);
```

```
Redis key pattern:
  stock:<productId>  →  integer (quantity_on_hand - quantity_reserved)
  TTL: 60s (refreshed on every write to PostgreSQL)
```

### REST API

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `GET` | `/inventory/{productId}` | Internal | Get stock level |
| `POST` | `/inventory/{productId}/reserve` | Internal | Reserve N units |
| `POST` | `/inventory/{productId}/release` | Internal | Release reservation |
| `PUT` | `/inventory/{productId}` | JWT (admin) | Update stock on-hand |
| `GET` | `/inventory/low-stock` | JWT (admin) | List below-reorder-level |

### Events Published & Consumed

| Direction | Event | Topic |
|-----------|-------|-------|
| Publishes | `InventoryReserved` | `inventory.events` |
| Publishes | `InventoryReservationFailed` | `inventory.events` |
| Publishes | `InventoryLow` | `inventory.events` |
| Publishes | `InventoryReleased` | `inventory.events` |
| Consumes | `OrderCreated` | `order.events` → reserve stock |
| Consumes | `OrderCancelled` | `order.events` → release stock |
| Consumes | `PaymentFailed` | `payment.events` → release stock |
| Consumes | `PaymentCompleted` | `payment.events` → commit reservation |

---

## 2.6 Shipping Service

### Responsibilities
- Calculate shipping rates from multiple carriers (FedEx, UPS, USPS)
- Create shipments and assign tracking numbers
- Webhook receiver for carrier status updates
- Expose tracking status to customers

### Database Schema

```sql
-- PostgreSQL
CREATE TYPE shipment_status AS ENUM
  ('CREATED','PICKED_UP','IN_TRANSIT','OUT_FOR_DELIVERY','DELIVERED','FAILED');

CREATE TABLE shipments (
  id              UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
  order_id        UUID            UNIQUE NOT NULL,
  carrier         TEXT            NOT NULL,
  tracking_number TEXT            UNIQUE NOT NULL,
  status          shipment_status NOT NULL DEFAULT 'CREATED',
  estimated_delivery DATE,
  shipping_address JSONB          NOT NULL,
  created_at      TIMESTAMPTZ     DEFAULT now(),
  updated_at      TIMESTAMPTZ     DEFAULT now()
);

CREATE TABLE shipment_events (
  id          UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
  shipment_id UUID        REFERENCES shipments(id) ON DELETE CASCADE,
  status      TEXT        NOT NULL,
  location    TEXT,
  occurred_at TIMESTAMPTZ NOT NULL,
  created_at  TIMESTAMPTZ DEFAULT now()
);
```

### REST API

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `GET` | `/shipping/rates` | JWT | Get shipping quotes for an address + items |
| `POST` | `/shipping/shipments` | Internal | Create a shipment (triggered by payment) |
| `GET` | `/shipping/shipments/{id}` | JWT (owner/admin) | Get shipment + tracking events |
| `GET` | `/orders/{orderId}/shipment` | JWT (owner/admin) | Get shipment for an order |
| `POST` | `/shipping/webhooks/{carrier}` | Carrier HMAC | Receive carrier status updates |

### Events Published & Consumed

| Direction | Event | Topic |
|-----------|-------|-------|
| Publishes | `ShipmentCreated` | `shipping.events` |
| Publishes | `ShipmentDispatched` | `shipping.events` |
| Publishes | `ShipmentDelivered` | `shipping.events` |
| Consumes | `PaymentCompleted` | `payment.events` → create shipment |

---

## 2.7 Notification Service

### Responsibilities
- Deliver transactional notifications (email, SMS, push) triggered by domain events
- Template management per notification type
- Notification history and delivery status tracking
- Retry on failure with exponential backoff

### Database Schema (MongoDB)

```js
// Collection: notification_templates
{
  "_id": ObjectId,
  "type": "ORDER_CONFIRMED",       // enum
  "channel": "email",              // email | sms | push
  "subject": "Your order is confirmed!",
  "bodyTemplate": "Hi {{username}}, order #{{orderId}} confirmed..."
}

// Collection: notifications
{
  "_id": ObjectId,
  "userId": "uuid",
  "type": "ORDER_CONFIRMED",
  "channel": "email",
  "recipient": "alice@example.com",
  "status": "DELIVERED",           // PENDING | SENT | DELIVERED | FAILED
  "sentAt": ISODate,
  "metadata": { "orderId": "uuid" }
}
```

### Events Consumed → Notifications Sent

| Consumed Event | Topic | Notification Sent |
|---------------|-------|-------------------|
| `UserRegistered` | `user.events` | Welcome email |
| `OrderCreated` | `order.events` | Order confirmation email + SMS |
| `PaymentCompleted` | `payment.events` | Payment receipt email |
| `PaymentFailed` | `payment.events` | Payment failure alert |
| `ShipmentDispatched` | `shipping.events` | Shipment dispatched + tracking link |
| `ShipmentDelivered` | `shipping.events` | Delivery confirmation |
| `InventoryLow` | `inventory.events` | Internal admin email to warehouse |

> The Notification Service has **no public REST API**. It is purely event-driven.
