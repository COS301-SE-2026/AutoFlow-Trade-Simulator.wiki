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

Intended Users:

- Primary User (Trader): novice or experienced individual who creates portfolios, places simulated trades, and requests reports to evaluate strategies.

Representative User Stories:

- As a Trader, I want to create a portfolio and execute simulated BUY/SELL orders so I can evaluate strategy performance.
- As a Trader, I want to view my holdings and transaction log so I can reconcile positions.
- As a Trader, I want to generate weekly and daily reports for my portfolio so I can compute performance metrics.
- As a Trader, I want to view report history and trigger new report generation so I can compare periods from the UI.
- As a Trader, I want price alerts and notifications so I can react to market movements.
- As a Trader, I want optional AI-assisted insights so I can improve decision-making.

#### 4.1.4 Use Cases

Actors:

- Trader (primary)
- System (background jobs)

High-level Use Cases:

- Authenticate / Authorize user (login, token refresh).
- Create / Manage Portfolio (create, rename, view).
- Manage International Accounts (create account in currency, deposit/withdraw simulated cash).
- Place Trade (submit BUY/SELL, record Transaction).
- View Holdings & Transaction Log (read endpoints + frontend views).
- Generate Report (user-triggered or scheduled background job; produces Report + ReportSection records).
- Seed / Reset Data (dev/instructor utility).
- Integrate Market Data (plug in mock or live data adapter).

Demo 1 use cases that can currently be shown with the repo:

- Register and log in a user.
- Create or view an authenticated account.
- Fetch market-data summary or price history for a ticker.
- Generate and review report history through the backend API.
- Open the dashboard to view holdings, transactions, and the report placeholder panel.
- Open the report view to list report rows and trigger report generation for daily or weekly periods.

<img width="342" height="615" alt="RT7DIW_1_dark" src="https://github.com/user-attachments/assets/0d7445ec-5077-4867-8211-c5580efdc74e" />

#### 4.1.5 Functional Requirements

Organized by subsystem:

- Auth (API):
	- FR-A1: Provide secure user registration, login, and JWT-based authentication.
	- FR-A2: Enforce per-user authorization for portfolios, accounts, and reports.

- Portfolio / Accounts (API & DB):
	- FR-P1: Create, read, update, and delete portfolios.
	- FR-P2: Create `InternationalAccount` with currency and track balances.
	- FR-P3: Validate and update balances atomically when processing transactions.

- Trading / Transactions (Core):
	- FR-T1: Accept trade requests and persist `Transaction` with direction, quantity, price, executed_at.
	- FR-T2: Update account balances and holdings in ACID transactions.

- Market Data (Service Layer):
	- FR-M1: Provide an adapter interface supporting mock and real market-data providers.
	- FR-M2: Expose historical OHLCV retrieval for a symbol and interval used by report generation.

- Reporting (Background Jobs & API):
	- FR-R1: Create `Report` and related `ReportSection` rows for a user for daily and weekly periods.
	- FR-R2: Provide API endpoints to trigger generation and to retrieve report history.

- Frontend:
	- FR-F1: Allow users to view holdings, place trades, view report history, generate reports, and review transaction logs via the web UI.

- Admin / Dev Tools:
	- FR-D1: Seed and reset environments; provide mock data generation utilities.

Each functional requirement must return appropriate HTTP status codes and validation messages.

## 4.1.6 Quality Requirements

### Availability and Reliability

1. The system shall achieve a minimum operational uptime availability of 99.9%, excluding scheduled or pre-announced maintenance windows.
2. The system shall execute simulated order transactions with very low latency execution and variance ("slippage") relative to the market feed to ensure precise synchronization with real-time or near-real-world market prices.

### Performance and Scalability

1. Backend infrastructure shall efficiently process simultaneous external data API requests and high-volume user transaction traffic without exceeding standard request-timeout thresholds.
2. Load balancing shall be employed in the backend with distribution mechanisms to support a high volume of concurrent transactions without performance degradation.

### Usability and Presentation

1. The User Interface shall prioritize user-centric design principles to provide an intuitive, minimal-learning curve navigation path optimized for novice traders and students.
2. The web application interface shall be fully responsive, dynamically rendering across mobile, tablet, and desktop viewport dimensions.

### Security and Data Integrity

1. The system shall implement encrypted, secure transaction protocols and a mocked payment gateway configured specifically for a completely safe virtual sandbox environment.
2. Personally Identifiable Information shall be encrypted at rest and in transit. All data shall reside in an isolated relational database that is strictly managed by a dedicated user authentication and authorization service.

### System Constraints and Compliance

1. The system’s automated data fetching loops and ingest routines shall implement dynamic rate-limiting mechanisms to stay within the maximum per-minute call quotas imposed by third-party data providers.
2. Data caching layers and persistence mechanisms shall strictly adhere to the legal and operational Terms of Use (ToU) defined by all third-party market data suppliers.

#### 4.1.7 API Service Contracts

This section summarizes the primary REST endpoints, expected request/response shapes, and common status codes.

- Auth
	- `POST /auth/register` — body: `{email, password, full_name}`; responses: `201 Created` (user), `400` validation.
	- `POST /auth/login` — body: `{email, password}`; responses: `200 OK` (`{access_token, token_type}`), `401` unauthorized.
	- `POST /auth/refresh` — body: `{refresh_token}`; responses: `200 OK`, `401`.

- Portfolios
	- `GET /portfolios` — responses: `200 OK` (list of portfolios for user).
	- `POST /portfolios` — body: `{name}`; responses: `201 Created` (portfolio), `422` validation.
	- `GET /portfolios/{id}` — responses: `200 OK`, `403` forbidden, `404` not found.

- International Accounts
	- `POST /portfolios/{id}/accounts` — body: `{currency_code, initial_balance}`; responses: `201 Created`.
	- `GET /portfolios/{id}/accounts` — responses: `200 OK`.

- Transactions / Trading
	- `POST /transactions` — body: `{account_id, asset_id, direction, quantity, price}`; responses: `201 Created`, `400/422` validation, `409` insufficient balance.
	- `GET /transactions?portfolio_id={id}` — responses: `200 OK`.

- Reports
	- `POST /reports` — body: `{period}` (daily|weekly); responses: `201 Created` (report section created) or `202 Accepted` if queued.
	- `GET /reports` — responses: `200 OK` (list of `ReportSection` entries for user).

Errors and Validation:

- Use standard HTTP status codes with error bodies: `{detail: string, code?: string}`. Validation errors return `422` with field-level messages; authentication returns `401`.

Security:

- All endpoints require `Authorization: Bearer <token>` except registration/login. Enforce per-user authorization checks on resource access.

API Details and Schemas

Auth

- `POST /auth/register`
	- Request JSON: {"email": "user@example.com", "password": "strongpass", "full_name": "Full Name"}
	- Success Response (201): {"id": 123, "email": "user@example.com", "full_name": "Full Name"}
	- Errors: 400 Bad Request, 422 Unprocessable Entity

- `POST /auth/login`
	- Request JSON: {"email": "user@example.com", "password": "strongpass"}
	- Success Response (200): {"access_token": "<jwt>", "token_type": "bearer", "expires_in": 3600}
	- Errors: 401 Unauthorized

Portfolios

- `GET /portfolios`
	- Success Response (200): [ {"id": 1, "name": "My Portfolio", "cash_balance": "10000.00"}, ... ]

- `POST /portfolios`
	- Request JSON: {"name": "Portfolio Name"}
	- Success Response (201): {"id": 2, "name": "Portfolio Name"}

International Accounts

- `POST /portfolios/{id}/accounts`
	- Request JSON: {"currency_code": "USD", "initial_balance": "1000.00"}
	- Success Response (201): {"id": 5, "portfolio_id": 2, "currency_code": "USD", "balance": "1000.00"}

Transactions

- `POST /transactions`
	- Request JSON: {"account_id": 5, "asset_id": 12, "direction": "BUY", "quantity": 10, "price": "125.50"}
	- Success Response (201): {"id": 42, "account_id": 5, "asset_id": 12, "direction": "BUY", "quantity": 10, "price": "125.50", "executed_at": "2026-05-21T12:34:56Z"}
	- Errors: 409 Conflict for insufficient balance, 422 for invalid payload

Reports

- `POST /reports`
	- Request JSON: {"period": "daily"}
	- Synchronous Success (201): returns created `ReportSection` object
	- Async/Queued Success (202): {"status": "queued", "message": "Report generation queued"}

- `GET /reports`
	- Success Response (200): [ {"report_id": 10, "ticker": "AAPL", "open_price": "150.00", "close_price": "152.50", "pct_change": 1.67, "period_high": "153.00", "period_low": "149.00"}, ... ]

Error format

- Standard error response: {"detail": "Human readable message", "code": "optional_machine_code"}

Security

- All endpoints require `Authorization: Bearer <token>` except registration and login. Authorization must verify that the authenticated user is permitted to access requested resources.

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

## **4.2 Design Specifications**

### **4.2.1 Brand Style:**

#### **Color Palette:**
A defined set of primary, secondary, and accent colours, including their
HEX or RGB values. These colours should be selected with accessibility in mind, ensuring
sufficient contrast for readability

In terms of accessibility, We should try to not rely solely on red/green differentiation. Patters, icons and text labls can be used to help with differentiation instead.
Orange and seafoam (or teal) are both distict enough from the other colors to be considered the best colors to be used alongside the navy blue primary color.

- Primary colors:
    - #262262 - rgb(38, 34, 98) -> (Navy Blue)
    - #414042 - rgb(65, 64, 66) -> (Grey)
- Secondary colors:
    - #6950a1 - rgb(105, 80, 161) -> (Purple)
    - #1c75bc - rgb(28, 117, 188) -> (Blue)
    - #00a79d - rgb(0, 167, 157) -> (Seafoam)
    - #009444 - rgb(0, 148, 68) -> (Green)
    - #8dc63f - rgb(141, 198, 63) -> (Green Light)
    - #fff200 - rgb(255, 242, 0) -> (Yellow)
    - #f7941d - rgb(247, 148, 29) -> (Orange)
    - #ed1c24 - rgb(237, 28, 36) -> (Red)

#### **Typography:**
Standardised font families, sizes, and weights for headings, body text, and
other UI elements. This ensures readability and a clear visual hierarchy.
- **Font Families:**
  - **apple-system, BlinkMacSystemFont**: This is the apple family of fonts, native on iOS, meaning faster loading and familiarity for iOS users.
  - **Segoe UI and Roboto:** these are our cross-platform fallbacks, font families of Windows and Android respectively. 
  - There are a few different native font families for Linux Distros, so we have some of those covered for extra fallback.
  - **sans-serif:** clean and modern font style, the final fallback still having high legibility for financial data.
- **Sizes, weights:**

| Text | Size | Weight |
|---|:------:|:-------:|
|h1|clamp(2.4rem, 5vw, 4.8rem)|Default|
|eyebrow|12px|700|
|body/lead|1.05rem|Default|


#### **Logo and Inconography:**
<img width="44" height="44" alt="autoflowlogo" src="https://github.com/user-attachments/assets/7e29d6f6-9cbf-45c0-936a-aa374730e7de" />

***
Minimalistic, professional, and visually communicates "financial growth". This idea aims to coerce users into exploring the world of free, 'hands-off' AI trading.

#### **Design Principles:**
- **Dark First:** The interface is designed with for dark environments. Because of the nature of 
- **Glassmorphism:** Key UI surfaces use a blurry, semi-transparent background, providing visual contrast that isn't harsh, and creates depth. This is done using backdrop-filter: blur(12px).
- **Accessibility over aesthetics:** Color choices have guidelines that will help developers create and choose colors that are colorblind-accessible. 
In addition to that, UI statuses and such should be accompanied by intuitive icons instead of solely depending on color.
- **Responsiveness:** Layout uses a check of <= 720px, which is when it collapses the grid into a column.
- **Consistency:** Shared component classes (.card, .button, .badge, .status) ensures a consistent and uniform border-radius, spacing and usage of color across all views

#### **UI Component Styling:**
|Component|Background/Color Configuration|Border & Radius Specs|Typography & Sizing|
|---|:---:|:---:|:---:|
| **Hero Panel (`.hero`)** | `var(--panel)` (40% opaque deep purple) with `backdrop-filter: blur(12px)` | `1px solid var(--border)` (8% white); Radius: `28px` | Padding: `32px` |
| **Data Card (`.card`)** | 60% opaque midnight charcoal (`rgba(20, 20, 32, 0.6)`) | `1px solid var(--border)`; Radius: `22px` | Padding: `22px`; Heading margin-bottom: `10px` |
| **Primary Button** | Background: `var(--accent)` (`#262262`); Text: `#ffffff` | Border: `1px solid transparent`; Radius: `12px` | Padding: `14px 18px`; Weight: `700`; Center-aligned |
| **Secondary Button** | Background: `rgba(255, 255, 255, 0.05)`; Text: `inherit` | Border: `1px solid var(--border)`; Radius: `12px` | Padding: `14px 18px`; Weight: `700` |
| **Badge (`.badge`)** | 20% opaque purple (`rgba(38, 34, 98, 0.2)`); Text: `var(--blue)` | Radius: `999px` (Capsule-shape) | Font-size: `0.85rem`; Weight: `700`; Gap: `8px` |
| **Status Pod (`.status`)** | 50% opaque dark background (`rgba(20, 20, 32, 0.5)`) | `1px solid var(--border)`; Radius: `14px` | Padding: `0.6rem 0.85rem`; Inline-flex |
| **Code Window (`.code`)** | Fixed background: `#0d0d15`; Text: `#e5e5e5` | Radius: `16px` | Font: `SFMono-Regular`, monospace; Sizing: `0.95rem` |

#### **Accessibility:**
Guidelines are in place for the usage of colors to accommodate colorblind users. Additionally we will be using icons and patterns to indicate statuses instead of depending solely on colors. For example, instead of the 'traditional' red/green, we can instead use the suggested orange and primary blue color.

### **4.2.2 Wireframes

#### **Screen Layouts:**
##### **Splash page:**
<img width="619" height="838" alt="image" src="https://github.com/user-attachments/assets/8cf93e56-2569-4daf-a56f-cfe8ea48434e" />

##### **Sign up page:**
<img width="843" height="591" alt="image" src="https://github.com/user-attachments/assets/b2af59b4-96e2-4246-8171-5b74f3a9735d" />

##### **Log in page:**
<img width="837" height="588" alt="image" src="https://github.com/user-attachments/assets/3b021a23-9b02-46b8-9a4f-805eef1ceccc" />

##### **Dashboard page:**
<img width="832" height="858" alt="image" src="https://github.com/user-attachments/assets/358ce1b2-5256-442c-98f1-c6654f2e2d18" />

##### **Portfolio page:**
<img width="836" height="781" alt="image" src="https://github.com/user-attachments/assets/bbf05d85-202b-4965-9ae3-2f9bf5e0d803" />

##### **Trade/markets page:**
<img width="847" height="671" alt="image" src="https://github.com/user-attachments/assets/ac39073e-3fa3-43da-a7fa-026752fff326" />

##### **Leaderboard page:**
<img width="739" height="786" alt="image" src="https://github.com/user-attachments/assets/7addbccb-8140-4ebf-bbe0-a7885db1d819" />

##### **AI Assistant page:**
<img width="1080" height="742" alt="image" src="https://github.com/user-attachments/assets/1d60d6c5-5b52-4e9b-b153-1a5b7d9ccf2a" />

#### **Navigation Flow:**
Find below an image attached that shows the navigation from page to page.
<img width="587" height="663" alt="image" src="https://github.com/user-attachments/assets/fb5fc10f-fc7e-47db-ab72-fc93abf06745" />

#### **Annotations:**
Outside of the typical, nowadays intuitive design choices of highlighting tabs we are currently on, or filters currently selected. Or you'll find in the portfolio section that there is a circle that would be filled in to give users an idea of what percentage of their portfolio consists of what asset.

