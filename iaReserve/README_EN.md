# iaReserve: Hotel Room Reservation System

## 📋 Introduction

**iaReserve** is a comprehensive hotel room reservation platform that implements a modern microservices-based architecture. The system allows users to discover, compare, and book rooms efficiently, while providing administrators with robust tools for inventory and reservation management.

### Value Proposition

The system is designed to solve common challenges in the hotel industry:

- **For end users:** Smooth and transparent booking experience with instant confirmation
- **For hotel operators:** Centralized inventory management with real-time synchronization
- **For the business:** Horizontal scalability that allows growth without infrastructure limits

### System Objectives

1. **Availability and Performance:** Guarantee 99.9% uptime with response times < 200ms
2. **Scalability:** Architecture that supports independent horizontal growth per service
3. **Data Consistency:** ACID transactions for critical operations and eventual consistency for non-critical operations
4. **User Experience:** Responsive and accessible interface on multiple devices
5. **Integrability:** Well-documented APIs for third-party integrations (OTAs, payment systems, CRM)
6. **Observability:** Complete monitoring of business and technical metrics in real-time

---

## 🏗️ Software Architecture

The iaReserve architecture follows Domain-Driven Design (DDD) principles and is organized into five independent microservices that communicate via synchronous REST API and asynchronous messaging. Each service is autonomous with its own database, following the Database-per-Service pattern.

### Architecture Diagram

```mermaid
graph TB
    subgraph "Presentation Layer"
        WEB[Web App<br/>React + Redux]
        MOBILE[Mobile App<br/>React Native]
    end
    
    subgraph "Gateway Layer"
        GW[API Gateway<br/>Kong/AWS API Gateway]
        LB[Load Balancer]
    end
    
    subgraph "Services Layer"
        AUTH[Auth Service<br/>FastAPI + JWT]
        ROOM[Room Service<br/>FastAPI + Cache]
        BOOKING[Booking Service<br/>FastAPI + Saga]
        PAYMENT[Payment Service<br/>FastAPI + Stripe]
        NOTIF[Notification Service<br/>FastAPI + Templates]
    end
    
    subgraph "Data Layer"
        DB1[(Users DB<br/>PostgreSQL)]
        DB2[(Rooms DB<br/>PostgreSQL)]
        DB3[(Bookings DB<br/>PostgreSQL)]
        CACHE[(Redis Cache<br/>Availability)]
    end
    
    subgraph "Messaging Layer"
        MQ[RabbitMQ<br/>Event Bus]
    end
    
    subgraph "Observability"
        PROM[Prometheus]
        GRAF[Grafana]
        JAEGER[Jaeger]
        ELK[ELK Stack]
    end
    
    WEB --> LB
    MOBILE --> LB
    LB --> GW
    
    GW --> AUTH
    GW --> ROOM
    GW --> BOOKING
    GW --> PAYMENT
    
    AUTH --> DB1
    ROOM --> DB2
    ROOM --> CACHE
    BOOKING --> DB3
    BOOKING --> MQ
    PAYMENT --> MQ
    MQ --> NOTIF
    
    AUTH -.-> PROM
    ROOM -.-> PROM
    BOOKING -.-> PROM
    PAYMENT -.-> PROM
    NOTIF -.-> PROM
    
    PROM --> GRAF
    AUTH -.-> JAEGER
    ROOM -.-> JAEGER
    BOOKING -.-> JAEGER
    PAYMENT -.-> JAEGER
    
    AUTH -.-> ELK
    ROOM -.-> ELK
    BOOKING -.-> ELK
    PAYMENT -.-> ELK
    NOTIF -.-> ELK
```

### Architectural Principles

1. **Separation of Concerns:** Each microservice manages a specific domain
2. **Autonomy:** Independently deployable services with their own databases
3. **Resilience:** Circuit breakers, timeouts, and retry policies in all communications
4. **Idempotency:** Critical operations designed to be idempotent
5. **Event-Driven:** Asynchronous communication for non-critical operations

---

## 🧩 UML Component Diagram

This diagram details the internal structure of each layer and how components relate. Each service implements the Clean Architecture pattern with clearly defined layers.

```mermaid
graph TB
    subgraph "Frontend Layer"
        UI[UI Components<br/>Atomic Design]
        STATE[State Management<br/>Redux Toolkit]
        API_CLIENT[API Client<br/>Axios + Interceptors]
        ROUTER_FE[Router<br/>React Router]
    end
    
    subgraph "API Gateway Layer"
        ROUTER[Request Router]
        AUTH_MW[Auth Middleware<br/>JWT Validation]
        RATE_LIMIT[Rate Limiter<br/>Token Bucket]
        LOGGER[Request Logger]
        CORS[CORS Handler]
    end
    
    subgraph "Auth Service"
        AUTH_CTRL[Auth Controller]
        AUTH_SVC[Auth Service Logic]
        JWT_MGR[JWT Manager]
        USER_REPO[User Repository]
        PWD_HASH[Password Hasher]
    end
    
    subgraph "Room Service"
        ROOM_CTRL[Room Controller]
        ROOM_SVC[Room Service Logic]
        AVAIL_MGR[Availability Manager]
        ROOM_REPO[Room Repository]
        CACHE_MGR[Cache Manager]
    end
    
    subgraph "Booking Service"
        BOOKING_CTRL[Booking Controller]
        BOOKING_SVC[Booking Service Logic]
        SAGA_COORD[Saga Coordinator]
        BOOKING_REPO[Booking Repository]
        EVENT_PUB[Event Publisher]
    end
    
    subgraph "Payment Service"
        PAYMENT_CTRL[Payment Controller]
        PAYMENT_SVC[Payment Service Logic]
        STRIPE_ADPT[Stripe Adapter]
        PAYMENT_REPO[Payment Repository]
        REFUND_MGR[Refund Manager]
    end
    
    subgraph "Notification Service"
        NOTIF_CTRL[Notification Controller]
        EVENT_SUB[Event Subscriber]
        EMAIL_SVC[Email Service<br/>SendGrid]
        SMS_SVC[SMS Service<br/>Twilio]
        TEMPLATE_MGR[Template Manager]
    end
    
    UI --> STATE
    STATE --> API_CLIENT
    API_CLIENT --> ROUTER_FE
    ROUTER_FE --> ROUTER
    
    ROUTER --> LOGGER
    LOGGER --> CORS
    CORS --> AUTH_MW
    AUTH_MW --> RATE_LIMIT
    
    RATE_LIMIT --> AUTH_CTRL
    RATE_LIMIT --> ROOM_CTRL
    RATE_LIMIT --> BOOKING_CTRL
    RATE_LIMIT --> PAYMENT_CTRL
    
    AUTH_CTRL --> AUTH_SVC
    AUTH_SVC --> JWT_MGR
    AUTH_SVC --> USER_REPO
    AUTH_SVC --> PWD_HASH
    
    ROOM_CTRL --> ROOM_SVC
    ROOM_SVC --> AVAIL_MGR
    ROOM_SVC --> ROOM_REPO
    ROOM_SVC --> CACHE_MGR
    
    BOOKING_CTRL --> BOOKING_SVC
    BOOKING_SVC --> SAGA_COORD
    SAGA_COORD --> BOOKING_REPO
    SAGA_COORD --> EVENT_PUB
    
    PAYMENT_CTRL --> PAYMENT_SVC
    PAYMENT_SVC --> STRIPE_ADPT
    PAYMENT_SVC --> PAYMENT_REPO
    PAYMENT_SVC --> REFUND_MGR
    
    EVENT_PUB -.->|RabbitMQ| EVENT_SUB
    EVENT_SUB --> NOTIF_CTRL
    NOTIF_CTRL --> EMAIL_SVC
    NOTIF_CTRL --> SMS_SVC
    NOTIF_CTRL --> TEMPLATE_MGR
```

### Implemented Patterns

- **Repository Pattern:** Data access abstraction
- **Service Layer:** Business logic separated from controllers
- **Saga Pattern:** Distributed transactions with compensation
- **Adapter Pattern:** Integration with external services (Stripe, SendGrid, Twilio)
- **Event Sourcing:** Domain event logging for auditing

---

## 🔄 Sequence Diagram - Booking Process

This diagram illustrates the complete flow of a successful booking, showing the interaction between all services and how booking states are managed (from the state diagram).

```mermaid
sequenceDiagram
    actor User
    participant Web as Web/Mobile App
    participant Gateway as API Gateway
    participant Auth as Auth Service
    participant Room as Room Service
    participant Booking as Booking Service
    participant Payment as Payment Service
    participant Queue as RabbitMQ
    participant Notif as Notification Service
    participant Cache as Redis Cache
    
    Note over User,Cache: PHASE 1: Room Search
    
    User->>Web: Searches for rooms<br/>(dates, guests)
    Web->>Gateway: GET /api/rooms/search
    Gateway->>Auth: Validates JWT token
    Auth-->>Gateway: Valid token + User ID
    
    Gateway->>Room: GET /availability?dates=...
    Room->>Cache: Query cache
    
    alt Cache Hit
        Cache-->>Room: Data in cache
    else Cache Miss
        Room->>Room: Query Database
        Room->>Cache: Update cache (TTL: 5min)
    end
    
    Room-->>Gateway: Available rooms list
    Gateway-->>Web: 200 OK + Rooms[]
    Web->>User: Display results
    
    Note over User,Cache: PHASE 2: Booking Creation (State: Pending)
    
    User->>Web: Selects room<br/>and confirms details
    Web->>Gateway: POST /api/bookings
    Gateway->>Auth: Validates token
    Auth-->>Gateway: Authenticated user
    
    Gateway->>Booking: POST /bookings<br/>{roomId, dates, guests}
    
    Note over Booking: State: PENDING → IN_PROCESS
    
    Booking->>Room: POST /rooms/{id}/check-and-lock
    
    alt Room Available
        Room->>Room: Pessimistic lock<br/>(15 min TTL)
        Room->>Cache: Invalidate cache
        Room-->>Booking: 200 OK - Room Locked
        
        Note over Booking: State: IN_PROCESS → PAYMENT_PENDING
        
        Booking->>Booking: Create booking record<br/>(Status: PAYMENT_PENDING)
        Booking-->>Gateway: 201 Created<br/>{bookingId, paymentUrl}
        Gateway-->>Web: Booking created
        
        Note over User,Cache: PHASE 3: Payment Processing
        
        Web->>User: Redirect to payment
        User->>Payment: Complete Stripe payment
        Payment->>Payment: Process transaction
        
        alt Payment Successful
            Payment->>Payment: Save transaction_id
            Payment->>Queue: Publish:<br/>payment.succeeded
            
            Queue->>Booking: Consume:<br/>payment.succeeded
            
            Note over Booking: State: PAYMENT_PENDING → CONFIRMED
            
            Booking->>Room: POST /rooms/{id}/confirm-booking
            Room->>Room: Update availability
            Room->>Cache: Invalidate cache
            Room-->>Booking: Confirmed
            
            Booking->>Queue: Publish:<br/>booking.confirmed
            Queue->>Notif: Consume:<br/>booking.confirmed
            
            Notif->>Notif: Render template
            Notif->>User: Email confirmation
            Notif->>User: SMS confirmation
            
            Booking-->>Payment: Booking confirmed
            Payment-->>Web: Payment successful
            Web->>User: Display confirmation
            
        else Payment Failed
            Payment->>Queue: Publish:<br/>payment.failed
            Queue->>Booking: Consume:<br/>payment.failed
            
            Note over Booking: State: PAYMENT_PENDING → CANCELLED
            
            Booking->>Room: DELETE /rooms/{id}/unlock
            Room->>Room: Release lock
            Room->>Cache: Invalidate cache
            Room-->>Booking: Unlocked
            
            Booking-->>Payment: Booking cancelled
            Payment-->>Web: Payment failed
            Web->>User: Error message
        end
        
    else Room Not Available
        Room-->>Booking: 409 Conflict
        
        Note over Booking: State: IN_PROCESS → CANCELLED
        
        Booking-->>Gateway: 409 Not Available
        Gateway-->>Web: Room not available
        Web->>User: Message: Not available
    end
    
    Note over User,Cache: Final states: CONFIRMED, CANCELLED or EXPIRED (15min timeout)
```

### Design Considerations

1. **Optimistic vs Pessimistic Locks:** Pessimistic lock with TTL is used to prevent overbooking
2. **Cache Strategy:** Write-through cache with invalidation on availability changes
3. **Idempotency:** The `bookingId` is generated on the client to support retries
4. **Compensation:** If payment fails, compensation is executed by releasing the room
5. **Timeout Management:** Bookings without payment automatically expire after 15 minutes

---

## 🔀 State Diagram - Booking Lifecycle

This diagram shows all possible states of a booking and their transitions. It integrates with the sequence diagram to show which operations cause each transition.

```mermaid
stateDiagram-v2
    [*] --> Pending: User initiates booking<br/>(POST /bookings)
    
    Pending --> InProcess: Validate availability<br/>(Saga starts)
    
    InProcess --> PaymentPending: Room locked<br/>(Room locked + Booking created)
    InProcess --> Cancelled: Room not available<br/>(409 Conflict)
    
    PaymentPending --> Confirmed: Payment successful<br/>(payment.succeeded event)
    PaymentPending --> Cancelled: Payment failed<br/>(payment.failed event)
    PaymentPending --> Expired: 15 min timeout<br/>(TTL expired + cron job)
    
    Confirmed --> Active: Check-in completed<br/>(start date reached)
    Confirmed --> Cancelled: User cancels<br/>(DELETE /bookings/{id})
    
    Active --> Completed: Check-out completed<br/>(POST /bookings/{id}/checkout)
    Active --> NoShow: Guest didn't show up<br/>(+24h without check-in)
    
    Completed --> [*]: Booking archived
    Cancelled --> [*]: Booking archived
    Expired --> [*]: Booking archived
    NoShow --> [*]: Booking archived
    
    note right of Pending
        Booking initiated
        No lock yet
        Duration: < 5 seconds
    end note
    
    note right of InProcess
        Validating availability
        Saga in progress
        Duration: < 10 seconds
    end note
    
    note right of PaymentPending
        Room locked
        User in payment process
        TTL: 15 minutes
        Payment link sent
    end note
    
    note right of Confirmed
        Payment completed
        Email/SMS confirmation sent
        Room reserved
        Can be cancelled with policy
    end note
    
    note right of Active
        Guest in the room
        Cannot be cancelled
        Services can be added
    end note
    
    note right of Cancelled
        Booking cancelled
        Room released
        Refund per policy:
        - >48h: 100%
        - 24-48h: 50%
        - <24h: 0%
    end note
    
    note right of Expired
        Payment not completed in time
        Lock automatically released
        Room available again
        User notified
    end note
    
    note right of Completed
        Successful check-out
        Review requested
        Invoice generated
        Loyalty points awarded
    end note
    
    note right of NoShow
        Didn't show up
        Charge per policy
        Room released
        Impacts user history
    end note
```

### Transition Policies

| Transition | Trigger | Compensatory Action | Notification |
|------------|---------|---------------------|--------------|
| Pending → InProcess | Validated request | N/A | N/A |
| InProcess → PaymentPending | Successful lock | Release lock if fails | Email with payment link |
| PaymentPending → Confirmed | Successful payment | Refund if confirmation fails | Email + SMS confirmation |
| PaymentPending → Cancelled | Failed payment | Release lock | Payment failed email |
| PaymentPending → Expired | 15 min timeout | Auto release lock | Session expired email |
| Confirmed → Cancelled | User cancels | Refund per policy | Cancellation confirmation email |
| Active → Completed | Check-out | N/A | Invoice email + review request |
| Active → NoShow | +24h without check-in | Charge per policy | Email + SMS no show |

---

## 🎨 User Interface Prototypes

### Screens Designed in Uizard

The following screens were generated using AI in Uizard, following responsive design principles and WCAG 2.1 AA accessibility.

#### 1. Login / Register
![Login Screen](./Login_Register.png)

**Features:**
- Dual authentication: email/password and OAuth (Google, Facebook)
- Real-time field validation
- "Remember me" option with persistent login
- Password recovery with email verification
- Split-screen design adaptable to mobile

#### 2. Room Search and Listing
![Room Search](./Room_Search.png)

**Features:**
- Advanced filters: price, capacity, amenities, room type
- Card view with lazy loading
- Sorting: price, popularity, rating
- Interactive map with clustering
- Dynamic pricing based on availability

#### 3. Room Detail + Booking Form
![Room Detail](./Room_Detail.png)

**Features:**
- Image gallery with lightbox and zoom
- Integrated availability calendar
- Real-time price calculation
- Detailed amenities list with icons
- Reviews and ratings from previous guests
- Clearly visible cancellation policies
- Sticky booking card for easy access

#### 4. Booking Confirmation
![Booking Confirmation](./Booking_Confirmation.png)

**Features:**
- Prominent confirmation number
- Complete booking summary
- Cost breakdown (room, taxes, fees)
- Options: download PDF, add to calendar, share
- Hotel contact information
- Map with arrival directions
- Quick actions: modify booking, contact hotel

### Applied Design Principles

1. **Mobile-First:** Initial design for mobile, scaled to desktop
2. **Atomic Design:** Reusable and consistent components
3. **Accessibility:** AA contrast, keyboard navigation, ARIA labels
4. **Performance:** Optimized images, lazy loading, skeleton screens
5. **Visual Feedback:** Clear loading, success, and error states

---

## 🛠️ Technology Stack and Justifications

### Backend Services

#### FastAPI (Python 3.13+)
**Role:** Main framework for all microservices

**Justifications:**
- ⚡ **High Performance:** Based on Starlette and Pydantic, comparable to Node.js and Go
- 📝 **Automatic Validation:** Python type hints + Pydantic for data validation
- 📚 **Native OpenAPI:** Swagger documentation automatically generated
- 🔄 **Async/Await:** Native support for asynchronous operations
- 🧪 **Testing:** Excellent integration with pytest and fixtures
- 👥 **Community:** Exponential growth and active support
- 🔌 **Integrations:** Broad ecosystem of libraries (SQLAlchemy, Alembic, etc.)

**Alternatives considered:**
- Flask: More mature but less performant and without native async support
- Django: Too monolithic for microservices architecture
- Node.js/Express: Good option but Python offers better data science ecosystem for future features (recommendations, dynamic pricing)

#### PostgreSQL 18
**Role:** Main database for transactional data

**Justifications:**
- 🔒 **ACID Compliance:** Consistency guarantees critical for bookings and payments
- 🔍 **JSONB Support:** Flexibility for semi-structured data (amenities, configurations)
- 📊 **Full-Text Search:** Room search without needing ElasticSearch
- 🎯 **Advanced Indexes:** GiST, GIN, B-tree for query optimization
- 🔐 **Row-Level Security:** Granular data security
- 📈 **Scalability:** Replication, partitioning, sharding
- 💰 **Cost:** Open source with enterprise support available

**Schema per Service:**
- **auth_db:** users, roles, permissions, sessions
- **rooms_db:** rooms, amenities, availability_calendar, pricing
- **bookings_db:** bookings, booking_items, saga_state, compensation_log

#### Redis 8
**Role:** Distributed cache and session store

**Justifications:**
- 🚀 **Performance:** Sub-millisecond latency for lookups
- 💾 **Data Structures:** Lists, Sets, Sorted Sets for complex use cases
- ⏰ **Automatic TTL:** Lock and session expiration without cron jobs
- 🔄 **Pub/Sub:** Lightweight alternative for real-time events
- 📊 **Persistence:** RDB + AOF for configurable durability
- 🎯 **Use Cases in iaReserve:**
  - Availability cache (TTL: 5 min)
  - Session storage (JWT blacklist)
  - Rate limiting (sliding window)
  - Distributed locks (bookings)

#### RabbitMQ
**Role:** Message broker for asynchronous communication

**Justifications:**
- 📬 **Reliability:** Acknowledgments, persistence, dead letter queues
- 🔀 **Flexible Routing:** Exchange types (direct, topic, fanout, headers)
- 🔄 **Retry Logic:** Retry policies with exponential backoff
- 📊 **Management UI:** Dashboard for monitoring and debugging
- 🎯 **Supported Patterns:**
  - Pub/Sub for domain events
  - Work queues for notification processing
  - RPC for synchronous calls with timeout

**Key Events:**
- `booking.created`, `booking.confirmed`, `booking.cancelled`
- `payment.succeeded`, `payment.failed`, `payment.refunded`
- `room.availability.changed`, `room.prices.updated`

**Alternatives considered:**
- Kafka: Overkill for initial volume, more complex to operate
- AWS SQS/SNS: Vendor lock-in, cost at scale

### Frontend

#### React 19.2
**Role:** Main library for UI

**Justifications:**
- ⚛️ **Concurrent Features:** Suspense, Transitions for smooth UX
- 🎣 **Hooks Ecosystem:** Custom hooks for reusable logic
- 🔄 **Server Components:** Better SEO and performance (Next.js)
- 👥 **Community:** Largest ecosystem and talent availability
- 📦 **Component Libraries:** Material-UI, Ant Design, Chakra UI

#### Redux Toolkit
**Role:** State management

**Justifications:**
- 🎯 **Predictability:** Single source of truth, simplified debugging
- 🔧 **DevTools:** Time-travel debugging, state inspection
- 🔄 **RTK Query:** Integrated data fetching and caching
- 📦 **Slice Pattern:** More organized and maintainable code

**Global State:**
```javascript
{
  auth: { user, token, permissions },
  rooms: { list, filters, selectedRoom },
  booking: { currentBooking, paymentStatus },
  ui: { modals, notifications, loading }
}
```

#### Material-UI v7
**Role:** Component library

**Justifications:**
- 🎨 **Theming System:** Complete customization of design tokens
- ♿ **Accessibility:** ARIA labels, keyboard navigation out of the box
- 📱 **Responsive:** Integrated breakpoints and grid system
- 🌙 **Dark Mode:** Native support with theme switching
- 📦 **Tree-Shaking:** Optimized bundle size

### Infrastructure

#### Docker & Docker Compose
**Role:** Containerization

**Justifications:**
- 🔧 **Local Development:** Reproducible environment between developers
- 📦 **Dependency Isolation:** Each service with its dependencies
- 🚀 **Simplified Deploy:** Single image for all environments
- 🔄 **CI/CD Integration:** Automated build and test

**Containerized Services:**
- Each microservice (auth, room, booking, payment, notification)
- PostgreSQL (local development)
- Redis (local development)
- RabbitMQ (local development)

#### Kubernetes (Production)
**Role:** Container orchestration

**Justifications:**
- 📈 **Auto-Scaling:** HPA based on CPU/memory or custom metrics
- 🔄 **Self-Healing:** Automatic restart of failed pods
- 🚀 **Rolling Updates:** Zero-downtime deployments
- 🎯 **Service Discovery:** Internal DNS for service-to-service communication
- 🔐 **Secrets Management:** ConfigMaps and Secrets for configuration

**K8s Architecture:**
```yaml
Namespaces:
  - production
  - staging
  - development

Deployments per service:
  - replicas: 3 (min), 10 (max)
  - resource limits: CPU 500m, Memory 512Mi
  - health checks: liveness + readiness probes
```

#### Kong API Gateway
**Role:** Single entry point

**Justifications:**
- 🔐 **Authentication:** JWT validation, OAuth2, API keys
- 🚦 **Rate Limiting:** Abuse protection (1000 req/min per user)
- 🔄 **Load Balancing:** Round-robin, least connections
- 📊 **Analytics:** Usage metrics per endpoint
- 🔌 **Plugins:** Extensibility (CORS, logging, transformations)

**Configured Routes:**
```
/api/auth/* → Auth Service
/api/rooms/* → Room Service
/api/bookings/* → Booking Service
/api/payments/* → Payment Service
```

### Observability

#### Prometheus + Grafana
**Role:** Metrics and visualization

**Key Metrics:**
- **Business:** bookings/hour, conversion rate, revenue/day, average booking value
- **Technical:** request rate, error rate, latency (RED method), saturation
- **Infrastructure:** CPU, memory, disk I/O, network

**Dashboards:**
1. Business Overview
2. Service Health (per microservice)
3. Infrastructure Monitoring
4. Database Performance

#### ELK Stack (Elasticsearch, Logstash, Kibana)
**Role:** Centralized logging

**Log Structure:**
```json
{
  "timestamp": "2025-11-22T10:30:00Z",
  "service": "booking-service",
  "level": "INFO",
  "trace_id": "abc123",
  "user_id": "user456",
  "action": "create_booking",
  "duration_ms": 150,
  "status": "success"
}
```

#### Jaeger
**Role:** Distributed tracing

**Justifications:**
- 🔍 **Request Tracing:** Complete tracking of requests between services
- ⏱️ **Performance Analysis:** Bottleneck identification
- 🐛 **Debugging:** Error reproduction in production

### External Integrations

#### Stripe
**Role:** Payment processing

**Justifications:**
- 💳 **Global Support:** Multiple payment methods and currencies
- 🔐 **PCI Compliance:** Security handled by Stripe
- 📊 **Dashboard:** Payment reporting and analytics
- 🔄 **Webhooks:** Real-time event notifications
- 💰 **Fees:** 2.9% + $0.30 per transaction (competitive)

#### SendGrid
**Role:** Transactional emails

**Justifications:**
- 📧 **Deliverability:** 99% inbox placement rate
- 📊 **Analytics:** Open rate, click rate, bounce rate
- 🎨 **Templates:** Visual email designer
- 🔄 **Webhooks:** Delivery and engagement events
- 💰 **Free Tier:** 100 emails/day (sufficient for MVP)

#### Twilio
**Role:** SMS notifications

**Justifications:**
- 🌍 **Global Coverage:** 180+ countries
- 📱 **Programmable SMS:** Simple and reliable API
- 💰 **Pricing:** $0.0075 per SMS (varies by country)

---

## 📊 Estimates and Scale Considerations

### Estimated Capacity

**Phase 1 (MVP - 6 months):**
- 10,000 registered users
- 1,000 bookings/month
- 100 requests/second (peak)
- Infrastructure: 3 instances per service

**Phase 2 (Growth - 12 months):**
- 100,000 registered users
- 10,000 bookings/month
- 500 requests/second (peak)
- Infrastructure: Auto-scaling 5-15 instances

**Phase 3 (Scale - 24 months):**
- 1M+ registered users
- 100,000+ bookings/month
- 2,000 requests/second (peak)
- Infrastructure: Multi-region, global CDN

### Estimated Monthly Costs (AWS - Phase 1)

| Service | Monthly Cost |
|----------|---------------|
| EC2 (t3.medium x9) | $250 |
| RDS PostgreSQL (db.t3.medium) | $70 |
| ElastiCache Redis | $50 |
| Load Balancer | $25 |
| S3 (images) | $10 |
| CloudWatch | $20 |
| **Infrastructure Total** | **$425/month** |
| Stripe (3% x $50k GMV) | $1,500 |
| SendGrid | $15 |
| Twilio SMS | $10 |
| **Operational Total** | **$1,950/month** |

---

## 📝 Implementation Roadmap

### Phase 1: Fundamentals ✅ (Completed)
- [x] Architecture and diagram design
- [x] Technology stack definition
- [x] UI prototyping in Uizard
- [x] Technical documentation

### Phase 2: Setup and Infrastructure (2 weeks)
- [ ] Monorepo repository setup with turborepo
- [ ] Docker Compose configuration for development
- [ ] Database setup and initial migrations
- [ ] RabbitMQ exchanges and queues configuration
- [ ] Redis setup with cache configuration
- [ ] CI/CD pipeline implementation (GitHub Actions)

### Phase 3: Auth Service (1 week)
- [ ] Implement user registration with validations
- [ ] Implement login with JWT
- [ ] Implement refresh token flow
- [ ] Implement password recovery
- [ ] Unit and integration tests (coverage > 80%)

### Phase 4: Room Service (2 weeks)
- [ ] Room CRUD
- [ ] Availability system with calendar
- [ ] Dynamic pricing logic
- [ ] Room locking system
- [ ] Redis cache integration
- [ ] Tests and documentation

### Phase 5: Booking Service (2 weeks)
- [ ] Implement Saga pattern for bookings
- [ ] Booking creation logic
- [ ] Expiration system (15 min TTL)
- [ ] Cancellation and refund logic
- [ ] Event publishing to RabbitMQ
- [ ] Compensation scenario tests

### Phase 6: Payment Service (1 week)
- [ ] Stripe API integration
- [ ] Stripe webhooks
- [ ] Refund logic
- [ ] Transaction logging
- [ ] Tests with Stripe test mode

### Phase 7: Notification Service (1 week)
- [ ] SendGrid integration for emails
- [ ] Twilio integration for SMS
- [ ] Template system
- [ ] RabbitMQ event consumer
- [ ] Retry queue for failed notifications

### Phase 8: API Gateway (1 week)
- [ ] Kong Gateway configuration
- [ ] Routes and upstreams
- [ ] Rate limiting policies
- [ ] JWT validation plugin
- [ ] CORS configuration
- [ ] Request/response logging

### Phase 9: Frontend (3 weeks)
- [ ] React + Redux Toolkit setup
- [ ] Implementation of Uizard UI pages
- [ ] API Gateway integration
- [ ] Booking state management
- [ ] Responsive design and accessibility
- [ ] Tests with React Testing Library

### Phase 10: Observability (1 week)
- [ ] Prometheus exporters setup
- [ ] Grafana dashboards configuration
- [ ] ELK stack setup
- [ ] Jaeger tracing integration
- [ ] Alert configuration

### Phase 11: Testing & QA (2 weeks)
- [ ] End-to-end tests with Cypress
- [ ] Load testing with k6
- [ ] Security testing (OWASP Top 10)
- [ ] Performance optimization
- [ ] Bug fixing

### Phase 12: Deployment (1 week)
- [ ] Kubernetes cluster setup
- [ ] Staging environment deployment
- [ ] Smoke tests in staging
- [ ] Production deployment
- [ ] Post-deployment monitoring

**Total estimate: 18 weeks (~4.5 months)**

---

## 🔒 Security Considerations

### Authentication and Authorization
- JWT with RS256 (asymmetric keys)
- Refresh token rotation
- Rate limiting per IP and user
- RBAC (Role-Based Access Control)

### Sensitive Data
- Encryption in transit (TLS 1.3)
- Encryption at rest (AWS KMS)
- PCI compliance for payment data (delegated to Stripe)
- Log masking (no logging of passwords, tokens, PII)

### Resilience
- Circuit breakers in all communications
- Configurable timeouts
- Retry policies with exponential backoff
- Bulkheads for failure isolation

### Compliance
- GDPR: Right to erasure, data portability
- CCPA: Disclosure of data collection
- PCI-DSS: Handled by Stripe

---

## 🚀 Immediate Next Steps

1. **Development environment setup**
   - Clone repository and configure pre-commit hooks
   - Start services with `docker-compose up`
   - Verify connectivity between services

2. **Auth Service implementation**
   - Start with the most independent service
   - Establish code patterns for other services

3. **First database migrations**
   - Create initial schemas with Alembic
   - Seed data for development

4. **API documentation**
   - Publish first version of OpenAPI specs
   - Setup Postman collections

---

## 📚 References and Resources

### Books
- "Building Microservices" - Sam Newman
- "Designing Data-Intensive Applications" - Martin Kleppmann
- "Domain-Driven Design" - Eric Evans

### Patterns
- [Microservices Patterns](https://microservices.io/patterns/index.html)
- [Enterprise Integration Patterns](https://www.enterpriseintegrationpatterns.com/)
- [Cloud Design Patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/)

### Technical Documentation
- [FastAPI Docs](https://fastapi.tiangolo.com/)
- [PostgreSQL Manual](https://www.postgresql.org/docs/)
- [Redis Documentation](https://redis.io/docs/)
- [RabbitMQ Tutorials](https://www.rabbitmq.com/getstarted.html)

---

## 📄 License

This project is part of an educational practical work for the SoyHenry Artificial Intelligence program.

---

## 👥 Team

**Lead Developer:** Gerardo Luis Kilmurray  
**Technical Mentor:** SoyHenry Staff  
**Program:** AI with GitHub Copilot

---

**Last updated:** November 22, 2025  
**Document version:** 1.4  
**Project status:** In Design → Next Phase: Implementation