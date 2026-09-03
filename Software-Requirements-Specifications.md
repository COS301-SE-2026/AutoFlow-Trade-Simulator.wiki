## **4.1 Requirements Specifications**

#### 4.1.1 Introduction

AutoFlow Trade Simulator is a safe, realistic sandbox for students, instructors, researchers, and developers to practice portfolio management, simulated trading, and reporting without financial risk. The system covers user authentication, portfolios, international accounts, transactions, periodic reports, market-data integration, and a Next.js frontend backed by a FastAPI REST API.

Primary goals:

- Support repeatable trade and holdings simulation.
- Generate clear daily and weekly performance reports.
- Provide secure per-user isolation across all data.
- Allow mock or live market-data adapters where permitted.

Primary user:

- Trader: a student or individual learner who creates portfolios, places trades, and reviews holdings and reports.

Key constraints:

- Price and market-data updates must respect provider caching and rate limits.
- Free-tier hosting may impose memory and cold-start limits.
- Any AI features must rely on local or on-premise models.

#### 4.1.2 Domain Model (UML)

Refer to the UML class diagram below. Key elements implemented in `backend/app/models` include:

- `User`: identity and credentials.
- `Portfolio`: owned by `User`; contains `InternationalAccount` entries and a cash balance.
- `InternationalAccount`: currency-denominated account linked to a `Portfolio`.
- `Currency`: code and name for denominations.
- `Asset` / `StockAsset`: tradable instruments; `StockAsset` specializes `Asset`.
- `Transaction`: trade records (direction, quantity, price, timestamp) associated with an `InternationalAccount`.
- `Report`: metadata record for generated reports (`user_id`, `period`, `generated_at`).
- `ReportSection`: one row per ticker in a `Report` holding open/close/high/low/pct_change metrics.

Enumerations:

- `Direction`: BUY / SELL.
- `Period`: daily / weekly.

### Domain Model Diagram

<img width="830" height="1315" alt="DomainModel" src="https://github.com/user-attachments/assets/e4b5df76-9e44-49c7-876e-d03d184ea447" />



#### 4.1.3 User Stories & User Characteristics

[[link to the new location]](https://github.com/COS301-SE-2026/AutoFlow-Trade-Simulator/wiki/User-Stories---User-Characteristics)

#### 4.1.4 Use Cases

[[link to the new location]](https://github.com/COS301-SE-2026/AutoFlow-Trade-Simulator/wiki/Use-Cases-and-Use-Case-Diagrams)

#### 4.1.5 Functional Requirements

[[link to the new location]](https://github.com/COS301-SE-2026/AutoFlow-Trade-Simulator/wiki/Functional-Requirements)

#### 4.1.6 Quality Requirements

##### Availability and Reliability

1. The system shall achieve a minimum operational uptime availability of 99.9%, excluding scheduled or pre-announced maintenance windows.
2. The system shall execute simulated order transactions with very low latency execution and variance ("slippage") relative to the market feed to ensure precise synchronization with real-time or near-real-world market prices.

##### Performance and Scalability

1. Backend infrastructure shall efficiently process simultaneous external data API requests and high-volume user transaction traffic without exceeding standard request-timeout thresholds.
2. Load balancing shall be employed in the backend with distribution mechanisms to support a high volume of concurrent transactions without performance degradation.

##### Usability and Presentation

1. The User Interface shall prioritize user-centric design principles to provide an intuitive, minimal-learning curve navigation path optimized for novice traders and students.
2. The web application interface shall be fully responsive, dynamically rendering across mobile, tablet, and desktop viewport dimensions.

##### Security and Data Integrity

1. The system shall implement encrypted, secure transaction protocols and a mocked payment gateway configured specifically for a completely safe virtual sandbox environment.
2. Personally Identifiable Information shall be encrypted at rest and in transit. All data shall reside in an isolated relational database that is strictly managed by a dedicated user authentication and authorization service.

##### System Constraints and Compliance

1. The system’s automated data fetching loops and ingest routines shall implement dynamic rate-limiting mechanisms to stay within the maximum per-minute call quotas imposed by third-party data providers.
2. Data caching layers and persistence mechanisms shall strictly adhere to the legal and operational Terms of Use (ToU) defined by all third-party market data suppliers.

#### 4.1.7 API Service Contracts

[[new location]](https://github.com/COS301-SE-2026/AutoFlow-Trade-Simulator/wiki/SAS-%E2%80%90-Service-Contracts)

#### 4.1.8 Architectural Patterns
```mermaid
graph LR
  subgraph browser["Browser · Docker container: nextjs"]
    AC["AuthContext\nJWT · sessionStorage"]
    ACC["AccountContext\naccounts · active state"]
    API["API client\nfetch · 401 handling"]
  end

  subgraph backend["FastAPI · Docker container: api"]
    MW["JWT middleware"]
    EP["REST endpoints\nauth · accounts · trading"]
    MK["Mock market data"]
    MW --> EP
  end

  subgraph db["Docker container: db"]
    PG["PostgreSQL\nusers · accounts · trades"]
    MG["Alembic migrations"]
  end

  AC -->|"Bearer token"| API
  ACC --> API
  API -->|"REST / JSON"| MW
  EP -->|"ORM"| PG
  MK --> EP
  backend -->|"response"| API
```

#### 4.1.9 Design Patterns

##### 1. Factory Pattern (Creational)

Member Role | Implementation
---|---
ConcreteFactory | SessionFactory (via get_session() function)
Product | Session (SQLModel database session)
ConcreteFactory | get_auth_service() function
Product | AuthService
ConcreteFactory | get_accounts_service() function
Product | AccountsService

---

##### 2. Singleton Pattern (Creational)

Member Role | Implementation
---|---
Singleton | Settings class
getInstance() | get_settings() function with @lru_cache decorator
Private Constructor | Settings.__init__() (implicit via Pydantic)
Static Instance | settings = get_settings()

---

##### 3. Adapter Pattern (Structural)

Member Role | Implementation
---|---
Target | FastAPI route handler function signature
Adapter | Depends() function from FastAPI
Adaptee | get_session(), get_auth_service(), get_current_user() functions
Client | AuthController, AccountsController

---

##### 4. Facade Pattern (Structural)

Member Role | Implementation
---|---
Facade | AuthService class
Subsystem Classes | User, Portfolio, SecurityManager, Session
Facade | AccountsService class
Subsystem Classes | Portfolio, InternationalAccount, Currency, User
Client | AuthController, AccountsController

---

##### 5. Strategy Pattern (Behavioral)

Member Role | Implementation
---|---
Strategy | create_password_hash() (Bcrypt hashing algorithm)
Strategy | verify_password_hash() (Bcrypt verification algorithm)
Strategy | create_access_token() (JWT token creation algorithm)
Strategy | decode_access_token() (JWT decoding algorithm)
Strategy | get_current_user() (OAuth2PasswordBearer authentication algorithm)
Context | AuthService, AccountsService

---

##### 6. Template Method Pattern (Behavioral)

Member Role | Implementation
---|---
AbstractClass | CRUDService (abstract service template)
TemplateMethod | create(), get_by_id(), get_all(), update(), delete() methods
ConcreteClass | AuthService
ConcreteClass | AccountsService
Client | AuthController, AccountsController

***
## [Brand Style Guide](https://github.com/COS301-SE-2026/AutoFlow-Trade-Simulator/wiki/Brand-Style-Guide)

#### A higher fidelity pdf version available here: