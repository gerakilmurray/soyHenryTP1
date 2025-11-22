# iaReserve: Sistema de Reservación de Habitaciones

## 📋 Introducción

**iaReserve** es una plataforma integral de reservación de habitaciones hoteleras que implementa una arquitectura moderna basada en microservicios. El sistema permite a los usuarios descubrir, comparar y reservar habitaciones de manera eficiente, mientras proporciona a los administradores herramientas robustas para la gestión de inventario y reservas.

### Propuesta de Valor

El sistema está diseñado para resolver los desafíos comunes en la industria hotelera:

- **Para usuarios finales:** Experiencia de reserva fluida y transparente con confirmación instantánea
- **Para operadores hoteleros:** Gestión centralizada de inventario con sincronización en tiempo real
- **Para el negocio:** Escalabilidad horizontal que permite crecer sin límites de infraestructura

### Objetivos del Sistema

1. **Disponibilidad y Rendimiento:** Garantizar 99.9% de uptime con tiempos de respuesta < 200ms
2. **Escalabilidad:** Arquitectura que soporta crecimiento horizontal independiente por servicio
3. **Consistencia de Datos:** Transacciones ACID para operaciones críticas y eventual consistency para operaciones no críticas
4. **Experiencia de Usuario:** Interfaz responsive y accesible en múltiples dispositivos
5. **Integrabilidad:** APIs bien documentadas para integraciones con terceros (OTAs, sistemas de pago, CRM)
6. **Observabilidad:** Monitoreo completo de métricas de negocio y técnicas en tiempo real

---

## 🏗️ Arquitectura de Software

La arquitectura de iaReserve sigue los principios de Domain-Driven Design (DDD) y está organizada en cinco microservicios independientes que se comunican mediante API REST sincrónica y mensajería asíncrona. Cada servicio es autónomo con su propia base de datos, siguiendo el patrón Database-per-Service.

### Diagrama de Arquitectura

```mermaid
graph TB
    subgraph "Capa de Presentación"
        WEB[Web App<br/>React + Redux]
        MOBILE[Mobile App<br/>React Native]
    end
    
    subgraph "Capa de Gateway"
        GW[API Gateway<br/>Kong/AWS API Gateway]
        LB[Load Balancer]
    end
    
    subgraph "Capa de Servicios"
        AUTH[Auth Service<br/>FastAPI + JWT]
        ROOM[Room Service<br/>FastAPI + Cache]
        BOOKING[Booking Service<br/>FastAPI + Saga]
        PAYMENT[Payment Service<br/>FastAPI + Stripe]
        NOTIF[Notification Service<br/>FastAPI + Templates]
    end
    
    subgraph "Capa de Datos"
        DB1[(Users DB<br/>PostgreSQL)]
        DB2[(Rooms DB<br/>PostgreSQL)]
        DB3[(Bookings DB<br/>PostgreSQL)]
        CACHE[(Redis Cache<br/>Disponibilidad)]
    end
    
    subgraph "Capa de Mensajería"
        MQ[RabbitMQ<br/>Event Bus]
    end
    
    subgraph "Observabilidad"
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

### Principios Arquitectónicos

1. **Separación de Responsabilidades:** Cada microservicio gestiona un dominio específico
2. **Autonomía:** Servicios desplegables independientemente con sus propias bases de datos
3. **Resiliencia:** Circuit breakers, timeouts y retry policies en todas las comunicaciones
4. **Idempotencia:** Operaciones críticas diseñadas para ser idempotentes
5. **Event-Driven:** Comunicación asíncrona para operaciones no críticas

---

## 🧩 Diagrama UML de Componentes

Este diagrama detalla la estructura interna de cada capa y cómo se relacionan los componentes. Cada servicio implementa el patrón Clean Architecture con capas claramente definidas.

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

### Patrones Implementados

- **Repository Pattern:** Abstracción de acceso a datos
- **Service Layer:** Lógica de negocio separada de controladores
- **Saga Pattern:** Transacciones distribuidas con compensación
- **Adapter Pattern:** Integración con servicios externos (Stripe, SendGrid, Twilio)
- **Event Sourcing:** Registro de eventos de dominio para auditoría

---

## 🔄 Diagrama de Secuencia - Proceso de Reserva

Este diagrama ilustra el flujo completo de una reserva exitosa, mostrando la interacción entre todos los servicios y cómo se gestionan los estados de la reserva (del diagrama de estados).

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
    
    Note over User,Cache: FASE 1: Búsqueda de Habitaciones
    
    User->>Web: Busca habitaciones<br/>(fechas, huéspedes)
    Web->>Gateway: GET /api/rooms/search
    Gateway->>Auth: Valida JWT token
    Auth-->>Gateway: Token válido + User ID
    
    Gateway->>Room: GET /availability?dates=...
    Room->>Cache: Consulta cache
    
    alt Cache Hit
        Cache-->>Room: Datos en cache
    else Cache Miss
        Room->>Room: Query Database
        Room->>Cache: Actualiza cache (TTL: 5min)
    end
    
    Room-->>Gateway: Lista habitaciones disponibles
    Gateway-->>Web: 200 OK + Rooms[]
    Web->>User: Muestra resultados
    
    Note over User,Cache: FASE 2: Creación de Reserva (Estado: Pendiente)
    
    User->>Web: Selecciona habitación<br/>y confirma datos
    Web->>Gateway: POST /api/bookings
    Gateway->>Auth: Valida token
    Auth-->>Gateway: Usuario autenticado
    
    Gateway->>Booking: POST /bookings<br/>{roomId, dates, guests}
    
    Note over Booking: Estado: PENDIENTE → EN_PROCESO
    
    Booking->>Room: POST /rooms/{id}/check-and-lock
    
    alt Habitación Disponible
        Room->>Room: Lock pessimistic<br/>(15 min TTL)
        Room->>Cache: Invalida cache
        Room-->>Booking: 200 OK - Room Locked
        
        Note over Booking: Estado: EN_PROCESO → PAGO_PENDIENTE
        
        Booking->>Booking: Crea registro reserva<br/>(Status: PAGO_PENDIENTE)
        Booking-->>Gateway: 201 Created<br/>{bookingId, paymentUrl}
        Gateway-->>Web: Reserva creada
        
        Note over User,Cache: FASE 3: Procesamiento de Pago
        
        Web->>User: Redirige a pago
        User->>Payment: Completa pago Stripe
        Payment->>Payment: Procesa transacción
        
        alt Pago Exitoso
            Payment->>Payment: Guarda transaction_id
            Payment->>Queue: Publica:<br/>payment.succeeded
            
            Queue->>Booking: Consume:<br/>payment.succeeded
            
            Note over Booking: Estado: PAGO_PENDIENTE → CONFIRMADA
            
            Booking->>Room: POST /rooms/{id}/confirm-booking
            Room->>Room: Actualiza disponibilidad
            Room->>Cache: Invalida cache
            Room-->>Booking: Confirmed
            
            Booking->>Queue: Publica:<br/>booking.confirmed
            Queue->>Notif: Consume:<br/>booking.confirmed
            
            Notif->>Notif: Renderiza template
            Notif->>User: Email confirmación
            Notif->>User: SMS confirmación
            
            Booking-->>Payment: Booking confirmed
            Payment-->>Web: Payment successful
            Web->>User: Muestra confirmación
            
        else Pago Fallido
            Payment->>Queue: Publica:<br/>payment.failed
            Queue->>Booking: Consume:<br/>payment.failed
            
            Note over Booking: Estado: PAGO_PENDIENTE → CANCELADA
            
            Booking->>Room: DELETE /rooms/{id}/unlock
            Room->>Room: Libera lock
            Room->>Cache: Invalida cache
            Room-->>Booking: Unlocked
            
            Booking-->>Payment: Booking cancelled
            Payment-->>Web: Payment failed
            Web->>User: Mensaje de error
        end
        
    else Habitación No Disponible
        Room-->>Booking: 409 Conflict
        
        Note over Booking: Estado: EN_PROCESO → CANCELADA
        
        Booking-->>Gateway: 409 Not Available
        Gateway-->>Web: Habitación no disponible
        Web->>User: Mensaje: No disponible
    end
    
    Note over User,Cache: Estados finales: CONFIRMADA, CANCELADA o EXPIRADA (timeout 15min)
```

### Consideraciones de Diseño

1. **Locks Optimistas vs Pesimistas:** Se usa lock pesimista con TTL para evitar overbooking
2. **Caché Strategy:** Write-through cache con invalidación en cambios de disponibilidad
3. **Idempotencia:** El `bookingId` se genera en el cliente para soportar retries
4. **Compensación:** Si falla el pago, se ejecuta compensación liberando la habitación
5. **Timeout Management:** Reservas sin pago expiran automáticamente a los 15 minutos

---

## 🔀 Diagrama de Estados - Ciclo de Vida de una Reserva

Este diagrama muestra todos los estados posibles de una reserva y sus transiciones. Se integra con el diagrama de secuencia para mostrar qué operaciones causan cada transición.

```mermaid
stateDiagram-v2
    [*] --> Pendiente: Usuario inicia reserva<br/>(POST /bookings)
    
    Pendiente --> EnProceso: Valida disponibilidad<br/>(Saga inicia)
    
    EnProceso --> PagoPendiente: Habitación bloqueada<br/>(Room locked + Booking created)
    EnProceso --> Cancelada: Habitación no disponible<br/>(409 Conflict)
    
    PagoPendiente --> Confirmada: Pago exitoso<br/>(payment.succeeded event)
    PagoPendiente --> Cancelada: Pago fallido<br/>(payment.failed event)
    PagoPendiente --> Expirada: Timeout 15 min<br/>(TTL expired + cron job)
    
    Confirmada --> Activa: Check-in realizado<br/>(fecha inicio alcanzada)
    Confirmada --> Cancelada: Usuario cancela<br/>(DELETE /bookings/{id})
    
    Activa --> Completada: Check-out realizado<br/>(POST /bookings/{id}/checkout)
    Activa --> NoShow: Cliente no se presentó<br/>(+24h sin check-in)
    
    Completada --> [*]: Reserva archivada
    Cancelada --> [*]: Reserva archivada
    Expirada --> [*]: Reserva archivada
    NoShow --> [*]: Reserva archivada
    
    note right of Pendiente
        Reserva iniciada
        No hay bloqueo aún
        Duración: < 5 segundos
    end note
    
    note right of EnProceso
        Validando disponibilidad
        Saga en progreso
        Duración: < 10 segundos
    end note
    
    note right of PagoPendiente
        Habitación bloqueada
        Usuario en proceso de pago
        TTL: 15 minutos
        Se envía link de pago
    end note
    
    note right of Confirmada
        Pago completado
        Email/SMS confirmación enviado
        Habitación reservada
        Se puede cancelar con política
    end note
    
    note right of Activa
        Cliente en la habitación
        No se puede cancelar
        Se pueden agregar servicios
    end note
    
    note right of Cancelada
        Reserva cancelada
        Habitación liberada
        Reembolso según política:
        - >48h: 100%
        - 24-48h: 50%
        - <24h: 0%
    end note
    
    note right of Expirada
        Pago no completado a tiempo
        Lock automáticamente liberado
        Habitación disponible nuevamente
        Se notifica al usuario
    end note
    
    note right of Completada
        Check-out exitoso
        Se solicita review
        Factura generada
        Puntos de fidelidad otorgados
    end note
    
    note right of NoShow
        No se presentó
        Cargo según política
        Habitación liberada
        Impacta historial usuario
    end note
```

### Políticas de Transición

| Transición | Trigger | Acción Compensatoria | Notificación |
|------------|---------|----------------------|--------------|
| Pendiente → EnProceso | Request validado | N/A | N/A |
| EnProceso → PagoPendiente | Lock exitoso | Liberar lock si falla | Email con link de pago |
| PagoPendiente → Confirmada | Pago exitoso | Reembolso si falla confirmación | Email + SMS confirmación |
| PagoPendiente → Cancelada | Pago fallido | Liberar lock | Email pago fallido |
| PagoPendiente → Expirada | 15 min timeout | Liberar lock automático | Email sesión expirada |
| Confirmada → Cancelada | Usuario cancela | Reembolso según política | Email confirmación cancelación |
| Activa → Completada | Check-out | N/A | Email factura + solicitud review |
| Activa → NoShow | +24h sin check-in | Cargo según política | Email + SMS no show |

---

## 🎨 Prototipos de Interfaz de Usuario

### Pantallas Diseñadas en Uizard

Las siguientes pantallas fueron generadas utilizando IA en Uizard, siguiendo principios de diseño responsive y accesibilidad WCAG 2.1 AA.

#### 1. Login / Registro
![Login Screen](./Login_Register.png)

**Características:**
- Autenticación dual: email/contraseña y OAuth (Google, Facebook)
- Validación en tiempo real de campos
- Opción "Recordarme" con persistent login
- Recuperación de contraseña con email verification
- Diseño split-screen adaptable a móvil

#### 2. Búsqueda y Listado de Habitaciones
![Room Search](./Room_Search.png)

**Características:**
- Filtros avanzados: precio, capacidad, amenidades, tipo de habitación
- Vista de tarjetas con lazy loading
- Ordenamiento: precio, popularidad, valoración
- Mapa interactivo con clustering
- Precios dinámicos según disponibilidad

#### 3. Detalle de Habitación + Formulario de Reserva
![Room Detail](./Room_Detail.png)

**Características:**
- Galería de imágenes con lightbox y zoom
- Calendario de disponibilidad integrado
- Cálculo de precio en tiempo real
- Lista detallada de amenidades con iconos
- Reviews y ratings de huéspedes anteriores
- Políticas de cancelación claramente visibles
- Sticky booking card para fácil acceso

#### 4. Confirmación de Reserva
![Booking Confirmation](./Booking_Confirmation.png)

**Características:**
- Número de confirmación prominente
- Resumen completo de la reserva
- Desglose de costos (habitación, impuestos, fees)
- Opciones: descargar PDF, agregar a calendario, compartir
- Información de contacto del hotel
- Mapa con direcciones de llegada
- Acciones rápidas: modificar reserva, contactar hotel

### Principios de Diseño Aplicados

1. **Mobile-First:** Diseño inicial para móvil, escalado a desktop
2. **Atomic Design:** Componentes reutilizables y consistentes
3. **Accesibilidad:** Contraste AA, navegación por teclado, ARIA labels
4. **Performance:** Imágenes optimizadas, lazy loading, skeleton screens
5. **Feedback Visual:** Estados de carga, éxito y error claros

---

## 🛠️ Stack Tecnológico y Justificaciones

### Backend Services

#### FastAPI (Python 3.13+)
**Rol:** Framework principal para todos los microservicios

**Justificaciones:**
- ⚡ **Alto Rendimiento:** Basado en Starlette y Pydantic, comparable a Node.js y Go
- 📝 **Validación Automática:** Type hints de Python + Pydantic para validación de datos
- 📚 **OpenAPI Nativo:** Documentación Swagger generada automáticamente
- 🔄 **Async/Await:** Soporte nativo para operaciones asíncronas
- 🧪 **Testing:** Excelente integración con pytest y fixtures
- 👥 **Comunidad:** Crecimiento exponencial y soporte activo
- 🔌 **Integraciones:** Amplio ecosistema de librerías (SQLAlchemy, Alembic, etc.)

**Alternativas consideradas:**
- Flask: Más maduro pero menos performante y sin soporte async nativo
- Django: Demasiado monolítico para arquitectura de microservicios
- Node.js/Express: Buena opción pero Python ofrece mejor ecosistema de data science para futuras features (recomendaciones, pricing dinámico)

#### PostgreSQL 18
**Rol:** Base de datos principal para datos transaccionales

**Justificaciones:**
- 🔒 **ACID Compliance:** Garantías de consistencia críticas para reservas y pagos
- 🔍 **JSONB Support:** Flexibilidad para datos semi-estructurados (amenidades, configuraciones)
- 📊 **Full-Text Search:** Búsqueda de habitaciones sin necesidad de ElasticSearch
- 🎯 **Índices Avanzados:** GiST, GIN, B-tree para optimización de queries
- 🔐 **Row-Level Security:** Seguridad granular a nivel de datos
- 📈 **Escalabilidad:** Replicación, particionamiento, sharding
- 💰 **Costo:** Open source con soporte empresarial disponible

**Schema por Servicio:**
- **auth_db:** users, roles, permissions, sessions
- **rooms_db:** rooms, amenities, availability_calendar, pricing
- **bookings_db:** bookings, booking_items, saga_state, compensation_log

#### Redis 8
**Rol:** Caché distribuido y session store

**Justificaciones:**
- 🚀 **Performance:** Latencia sub-milisegundo para lookups
- 💾 **Estructuras de Datos:** Lists, Sets, Sorted Sets para casos de uso complejos
- ⏰ **TTL Automático:** Expiración de locks y sesiones sin cron jobs
- 🔄 **Pub/Sub:** Alternativa ligera para eventos en tiempo real
- 📊 **Persistence:** RDB + AOF para durabilidad configurable
- 🎯 **Use Cases en iaReserve:**
  - Cache de disponibilidad (TTL: 5 min)
  - Session storage (JWT blacklist)
  - Rate limiting (sliding window)
  - Locks distribuidos (reservas)

#### RabbitMQ
**Rol:** Message broker para comunicación asíncrona

**Justificaciones:**
- 📬 **Confiabilidad:** Acknowledgments, persistencia, dead letter queues
- 🔀 **Routing Flexible:** Exchange types (direct, topic, fanout, headers)
- 🔄 **Retry Logic:** Políticas de retry con exponential backoff
- 📊 **Management UI:** Dashboard para monitoreo y debugging
- 🎯 **Patrones Soportados:**
  - Pub/Sub para eventos de dominio
  - Work queues para procesamiento de notificaciones
  - RPC para llamadas síncronas con timeout

**Eventos Clave:**
- `booking.created`, `booking.confirmed`, `booking.cancelled`
- `payment.succeeded`, `payment.failed`, `payment.refunded`
- `room.availability.changed`, `room.prices.updated`

**Alternativas consideradas:**
- Kafka: Overkill para el volumen inicial, más complejo de operar
- AWS SQS/SNS: Vendor lock-in, costo en escala

### Frontend

#### React 19.2
**Rol:** Librería principal para UI

**Justificaciones:**
- ⚛️ **Concurrent Features:** Suspense, Transitions para UX fluida
- 🎣 **Hooks Ecosystem:** Custom hooks para lógica reutilizable
- 🔄 **Server Components:** Mejor SEO y performance (Next.js)
- 👥 **Comunidad:** Mayor ecosistema y disponibilidad de talento
- 📦 **Component Libraries:** Material-UI, Ant Design, Chakra UI

#### Redux Toolkit
**Rol:** State management

**Justificaciones:**
- 🎯 **Predecibilidad:** Single source of truth, debugging simplificado
- 🔧 **DevTools:** Time-travel debugging, state inspection
- 🔄 **RTK Query:** Data fetching y caching integrado
- 📦 **Slice Pattern:** Código más organizado y mantenible

**Estado Global:**
```javascript
{
  auth: { user, token, permissions },
  rooms: { list, filters, selectedRoom },
  booking: { currentBooking, paymentStatus },
  ui: { modals, notifications, loading }
}
```

#### Material-UI v7
**Rol:** Component library

**Justificaciones:**
- 🎨 **Theming System:** Customización completa de design tokens
- ♿ **Accesibilidad:** ARIA labels, keyboard navigation out of the box
- 📱 **Responsive:** Breakpoints y grid system integrados
- 🌙 **Dark Mode:** Soporte nativo con theme switching
- 📦 **Tree-Shaking:** Bundle size optimizado

### Infraestructura

#### Docker & Docker Compose
**Rol:** Containerización

**Justificaciones:**
- 🔧 **Desarrollo Local:** Entorno reproducible entre developers
- 📦 **Dependency Isolation:** Cada servicio con sus dependencias
- 🚀 **Deploy Simplificado:** Imagen única para todos los ambientes
- 🔄 **CI/CD Integration:** Build y test automatizados

**Servicios Containerizados:**
- Cada microservicio (auth, room, booking, payment, notification)
- PostgreSQL (desarrollo local)
- Redis (desarrollo local)
- RabbitMQ (desarrollo local)

#### Kubernetes (Producción)
**Rol:** Orquestación de contenedores

**Justificaciones:**
- 📈 **Auto-Scaling:** HPA basado en CPU/memoria o custom metrics
- 🔄 **Self-Healing:** Restart automático de pods fallidos
- 🚀 **Rolling Updates:** Zero-downtime deployments
- 🎯 **Service Discovery:** DNS interno para comunicación entre servicios
- 🔐 **Secrets Management:** ConfigMaps y Secrets para configuración

**Arquitectura K8s:**
```yaml
Namespaces:
  - production
  - staging
  - development

Deployments por servicio:
  - replicas: 3 (min), 10 (max)
  - resource limits: CPU 500m, Memory 512Mi
  - health checks: liveness + readiness probes
```

#### Kong API Gateway
**Rol:** Punto de entrada único

**Justificaciones:**
- 🔐 **Autenticación:** JWT validation, OAuth2, API keys
- 🚦 **Rate Limiting:** Protección contra abuso (1000 req/min por usuario)
- 🔄 **Load Balancing:** Round-robin, least connections
- 📊 **Analytics:** Métricas de uso por endpoint
- 🔌 **Plugins:** Extensibilidad (CORS, logging, transformations)

**Rutas Configuradas:**
```
/api/auth/* → Auth Service
/api/rooms/* → Room Service
/api/bookings/* → Booking Service
/api/payments/* → Payment Service
```

### Observabilidad

#### Prometheus + Grafana
**Rol:** Métricas y visualización

**Métricas Clave:**
- **Negocio:** bookings/hour, conversion rate, revenue/day, average booking value
- **Técnicas:** request rate, error rate, latency (RED method), saturation
- **Infraestructura:** CPU, memoria, disk I/O, network

**Dashboards:**
1. Business Overview
2. Service Health (por microservicio)
3. Infrastructure Monitoring
4. Database Performance

#### ELK Stack (Elasticsearch, Logstash, Kibana)
**Rol:** Logging centralizado

**Estructura de Logs:**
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
**Rol:** Distributed tracing

**Justificaciones:**
- 🔍 **Request Tracing:** Seguimiento completo de requests entre servicios
- ⏱️ **Performance Analysis:** Identificación de cuellos de botella
- 🐛 **Debugging:** Reproducción de errores en producción

### Integraciones Externas

#### Stripe
**Rol:** Procesamiento de pagos

**Justificaciones:**
- 💳 **Soporte Global:** Múltiples métodos de pago y monedas
- 🔐 **PCI Compliance:** Seguridad manejada por Stripe
- 📊 **Dashboard:** Reporting y analytics de pagos
- 🔄 **Webhooks:** Notificaciones de eventos en tiempo real
- 💰 **Fees:** 2.9% + $0.30 por transacción (competitivo)

#### SendGrid
**Rol:** Transactional emails

**Justificaciones:**
- 📧 **Deliverability:** 99% inbox placement rate
- 📊 **Analytics:** Open rate, click rate, bounce rate
- 🎨 **Templates:** Email designer visual
- 🔄 **Webhooks:** Eventos de entrega y engagement
- 💰 **Free Tier:** 100 emails/día (suficiente para MVP)

#### Twilio
**Rol:** SMS notifications

**Justificaciones:**
- 🌍 **Cobertura Global:** 180+ países
- 📱 **Programmable SMS:** API simple y confiable
- 💰 **Pricing:** $0.0075 por SMS (variable por país)

---

## 📊 Estimaciones y Consideraciones de Escala

### Capacidad Estimada

**Fase 1 (MVP - 6 meses):**
- 10,000 usuarios registrados
- 1,000 reservas/mes
- 100 requests/segundo (peak)
- Infraestructura: 3 instancias por servicio

**Fase 2 (Growth - 12 meses):**
- 100,000 usuarios registrados
- 10,000 reservas/mes
- 500 requests/segundo (peak)
- Infraestructura: Auto-scaling 5-15 instancias

**Fase 3 (Scale - 24 meses):**
- 1M+ usuarios registrados
- 100,000+ reservas/mes
- 2,000 requests/segundo (peak)
- Infraestructura: Multi-región, CDN global

### Costos Mensuales Estimados (AWS - Fase 1)

| Servicio | Costo Mensual |
|----------|---------------|
| EC2 (t3.medium x9) | $250 |
| RDS PostgreSQL (db.t3.medium) | $70 |
| ElastiCache Redis | $50 |
| Load Balancer | $25 |
| S3 (imágenes) | $10 |
| CloudWatch | $20 |
| **Total Infraestructura** | **$425/mes** |
| Stripe (3% x $50k GMV) | $1,500 |
| SendGrid | $15 |
| Twilio SMS | $10 |
| **Total Operacional** | **$1,950/mes** |

---

## 📝 Roadmap de Implementación

### Fase 1: Fundamentos ✅ (Completado)
- [x] Diseño de arquitectura y diagramas
- [x] Definición de stack tecnológico
- [x] Prototipado de UI en Uizard
- [x] Documentación técnica

### Fase 2: Setup e Infraestructura (2 semanas)
- [ ] Setup de repositorio monorepo con turborepo
- [ ] Configuración de Docker Compose para desarrollo
- [ ] Setup de bases de datos y migraciones iniciales
- [ ] Configuración de RabbitMQ exchanges y queues
- [ ] Setup de Redis con configuración de cache
- [ ] Implementación de CI/CD pipeline (GitHub Actions)

### Fase 3: Auth Service (1 semana)
- [ ] Implementar registro de usuarios con validaciones
- [ ] Implementar login con JWT
- [ ] Implementar refresh token flow
- [ ] Implementar recuperación de contraseña
- [ ] Tests unitarios y de integración (coverage > 80%)

### Fase 4: Room Service (2 semanas)
- [ ] CRUD de habitaciones
- [ ] Sistema de disponibilidad con calendario
- [ ] Lógica de precios dinámicos
- [ ] Sistema de bloqueo de habitaciones
- [ ] Integración con Redis cache
- [ ] Tests y documentación

### Fase 5: Booking Service (2 semanas)
- [ ] Implementar Saga pattern para reservas
- [ ] Lógica de creación de reservas
- [ ] Sistema de expiración (15 min TTL)
- [ ] Lógica de cancelación y reembolsos
- [ ] Publicación de eventos a RabbitMQ
- [ ] Tests de escenarios de compensación

### Fase 6: Payment Service (1 semana)
- [ ] Integración con Stripe API
- [ ] Webhooks de Stripe
- [ ] Lógica de reembolsos
- [ ] Registro de transacciones
- [ ] Tests con Stripe test mode

### Fase 7: Notification Service (1 semana)
- [ ] Integración SendGrid para emails
- [ ] Integración Twilio para SMS
- [ ] Sistema de templates
- [ ] Consumer de eventos de RabbitMQ
- [ ] Queue de retry para notificaciones fallidas

### Fase 8: API Gateway (1 semana)
- [ ] Configuración de Kong Gateway
- [ ] Rutas y upstreams
- [ ] Rate limiting policies
- [ ] JWT validation plugin
- [ ] CORS configuration
- [ ] Request/response logging

### Fase 9: Frontend (3 semanas)
- [ ] Setup de React + Redux Toolkit
- [ ] Implementación de páginas de UI de Uizard
- [ ] Integración con API Gateway
- [ ] Manejo de estados de reserva
- [ ] Responsive design y accesibilidad
- [ ] Tests con React Testing Library

### Fase 10: Observabilidad (1 semana)
- [ ] Setup de Prometheus exporters
- [ ] Configuración de Grafana dashboards
- [ ] Setup de ELK stack
- [ ] Integración de Jaeger tracing
- [ ] Configuración de alertas

### Fase 11: Testing & QA (2 semanas)
- [ ] Tests end-to-end con Cypress
- [ ] Load testing con k6
- [ ] Security testing (OWASP Top 10)
- [ ] Performance optimization
- [ ] Bug fixing

### Fase 12: Deployment (1 semana)
- [ ] Setup de Kubernetes cluster
- [ ] Deployment de staging environment
- [ ] Smoke tests en staging
- [ ] Deployment de producción
- [ ] Monitoreo post-deployment

**Total estimado: 18 semanas (~4.5 meses)**

---

## 🔒 Consideraciones de Seguridad

### Autenticación y Autorización
- JWT con RS256 (llaves asimétricas)
- Refresh token rotation
- Rate limiting por IP y usuario
- RBAC (Role-Based Access Control)

### Datos Sensibles
- Encriptación en tránsito (TLS 1.3)
- Encriptación en reposo (AWS KMS)
- PCI compliance para datos de pago (delegado a Stripe)
- Enmascaramiento de logs (no logear passwords, tokens, PII)

### Resiliencia
- Circuit breakers en todas las comunicaciones
- Timeouts configurables
- Retry policies con exponential backoff
- Bulkheads para aislamiento de fallos

### Compliance
- GDPR: Right to erasure, data portability
- CCPA: Disclosure of data collection
- PCI-DSS: Handled by Stripe

---

## 🚀 Próximos Pasos Inmediatos

1. **Setup del entorno de desarrollo**
   - Clonar repositorio y configurar pre-commit hooks
   - Levantar servicios con `docker-compose up`
   - Verificar conectividad entre servicios

2. **Implementación del Auth Service**
   - Comenzar con el servicio más independiente
   - Establecer patrones de código para otros servicios

3. **Primeras migraciones de base de datos**
   - Crear schemas iniciales con Alembic
   - Seed data para desarrollo

4. **Documentación de APIs**
   - Publicar primera versión de OpenAPI specs
   - Setup de Postman collections

---

## 📚 Referencias y Recursos

### Libros
- "Building Microservices" - Sam Newman
- "Designing Data-Intensive Applications" - Martin Kleppmann
- "Domain-Driven Design" - Eric Evans

### Patrones
- [Microservices Patterns](https://microservices.io/patterns/index.html)
- [Enterprise Integration Patterns](https://www.enterpriseintegrationpatterns.com/)
- [Cloud Design Patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/)

### Documentación Técnica
- [FastAPI Docs](https://fastapi.tiangolo.com/)
- [PostgreSQL Manual](https://www.postgresql.org/docs/)
- [Redis Documentation](https://redis.io/docs/)
- [RabbitMQ Tutorials](https://www.rabbitmq.com/getstarted.html)

---

## 📄 Licencia

Este proyecto es parte de un trabajo práctico educativo para el programa de Inteligencia Artificial de SoyHenry.

---

## 👥 Equipo

**Desarrollador Principal:** Gerardo Luis Kilmurray  
**Mentor Técnico:** SoyHenry Staff  
**Programa:** IA con GitHub Copilot

---

**Última actualización:** 22 de noviembre de 2025  
**Versión del documento:** 1.4  
**Estado del proyecto:** En Diseño → Próxima Fase: Implementación