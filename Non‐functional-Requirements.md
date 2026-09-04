# QR1: Scalability

<div align="center">

|  | Requirement | Target |
| :--- | :---: | :---: |
| QR 1.1 | Continuous data ingestion & storage growth | Exponential disk consumption prevented |
| QR 1.2 | Compression mechanism | Utilize a chunk compression algorithm |

</div>

### How our architecture supports this.

The database architecture leverages TimescaleDB hypertables to automatically chunk incoming time-series data by time intervals. Rather than storing all records in a single growing table, historical chunks are compressed in the background through columnar compression algorithms natively supported by TimescaleDB. This keeps active, recent chunks uncompressed for fast writes while shrinking stale historical data by up to 90%, preventing continuous data ingestion from inflating disk consumption exponentially. We also have a AWS Load Balancer(ALB) which will duplicate the backend container if it fails a health check due to load.

### Noted and addressed.

What can be stated with absolute confidence is QR 1.2. The chunk compression runs as an automated background policy within the database engine itself, requiring zero application logic or manual intervention. As ingestion volume grows, older data is compressed transparently without impacting active write performance. Bounding disk growth past initial storage limits is managed simply by configuring chunk intervals and retention policies, rather than altering the core architecture. 

**Test:**
Before compression enabled: TimescaleDB reports size on disk as 154 MB for approx. 800 000 entries
After compression enabled: TimescaleDB reports size on disk as 23 MB for approx. 800 000 entries
Compression ratio achieved: ~85%

# QR2: Performance

<div align="center">

|  | Requirement | Target |
| :--- | :---: | :---: |
| QR 2.1 | Minimal latency for users under expected load  | Under 2 seconds for 90% of requests |
| QR 2.2 | Concurrent user activity supported | At minimum 50 |

</div>

### How our architecture supports this.

**Backend and database services are on the same server instance:** Due to the database's design and structure both the backend systems and database systems run on the same Amazon EC2 instance. This allows the backend to talk to the database with near 0 latency helping keep responses in the sub 2000ms range.

**Stateless JWT authentication:** JWT is used to verify if a user is logged in by checking its signature. The backend services don't need to look up a session record to identify each request, hence zero resources are wasted on database calls.

**Continuous aggregates automated time-series calculations:** TimescaleDB enables continuous aggregates for time-series data. Historical data and other heavy metrics are automatically pre-calculated and are held ready in memory or in a table, avoiding expensive ad-hoc recalculations during peak concurrent reads.

### Noted and addressed.

We are aware that Amazon offers RDS (Amazon's managed database service), but due to the nature of the data we are storing and the limitations imposed by basic cloud database offerings, we cannot use a standard RDS instance as it does not permit the installation of engine extensions. Because the crux of our performance gains comes from TimescaleDB's automated continuous chuck compression and time-series calculations, we opted for an attached storage instance that would allow us to install our engine extension. This design choice greatly helps when it comes to supporting 50 concurrent users.

**Test:**
k6 were done on the k6 testing branch but the results were unable to be uploaded in time. They will feature in the presentation.

# QR3: Maintainability

<div align="center">

|  | Requirement | Target |
| :--- | :---: | :---: |
| QR 3.1 | Backend test coverage enforced in CI  | 80% or higher |
| QR 3.2 | Frontend test coverage enforced in CI  | 80% or higher |

</div>

### How our architecture supports this.

**Automated CI/CD quality gates:** Automated testing pipelines are configured via GitHub Actions for all pull requests and pushes to core branches such as dev and main. The CI pipeline automatically executes the test suites on every pull request using **pytest-cov** for backend services and **Jest --coverage** for frontend components, preventing code with insufficient test coverage from being merged.

**Isolated unit & integration testing strategy:** The codebase strictly decouples business logic from external infrastructure. Backend service methods and validation logic are tested in isolation using mocks, while integration tests utilize FastAPI's TestClient alongside a dedicated test database environment. This separation ensures tests remain fast, deterministic, and easy to maintain as new features are added.

**Enforced coverage thresholds as blocking checks:** both pytest-cov and Jest are configured with strict coverage rules. If a pull request introduces new features without corresponding tests, or if overall coverage drops below the 80% threshold, the CI pipeline fails and the build won't merge, ensuring maintainability standards are enforced programmatically rather than manually.

### Noted and addressed.

We are aware that relying entirely on code coverage metrics does not guarantee the complete absence of bugs. However, high unit and integration coverage serves as our primary defense against regressions, ensuring that future features or refactors don't break existing core app logic.

**Tests:**
Code Coverage: 65% as of 4 September 2026

Additionally, SonarQube report:
Maintainability: A
Duplications: 1.1%


# QR4: Security

<div align="center">

|  | Requirement | Target |
| :--- | :---: | :---: |
| QR 4.1 | All endpoints except register and login and health require a valid token  | 100% |
| QR 4.2 | Missing or invalid tokens  | HTTP 401 |
| QR 4.3 | Passwords are hashed before storage  | Bcrypt |
| QR 4.4 | Encryption of infrastructure critical secrets  | AES encryption |

</div>

### How our architecture supports this.

**Centralized Token Authentication Middleware:** The API enforces JWT-based authentication at the routing layer. Every incoming HTTP request passes through dependency injection middleware that intercepts the request headers and validates the JWT signature and expiration. If a request lacks a valid token and targets any endpoint (other than /register, /login or /health), the middleware immediately aborts execution and returns an HTTP 401 Unauthorized status before the request hits business logic.

**Data-at-Rest Protection and Password Hashing:** User credentials and sensitive records are strictly protected prior to persistence. Passwords are never stored in plaintext; instead, they are hashed using Bcrypt before reaching the database layer. This ensures that even in the event of an unauthorized database dump, password hashes cannot be reverse-engineered.

**Infrastructure Secrets & Cryptographic Management:** Critical operational variables are encrypted using AES encryption. System secrets are injected at runtime via isolated environment configurations rather than hardcoded in source control, preventing secret leakage across development environments.

### Noted and addressed.

We are aware that relying solely on endpoint-level authorization does not protect against all network-level vectors of attack. Consequently, token-based request validation is used to authenticate a request. Furthermore, JWT tokens are designed with short expiration windows to mitigate risks associated with token theft or replay attacks without introducing unnecessary database authentication overhead.

**Tests:**
SonarQube Security Rating: A with 0 issues

# QR5: Usability

<div align="center">

|  | Requirement | Target |
| :--- | :---: | :---: |
| QR 5.1 | Intuitive onboarding and stream-lined dashboard navigation  | Seamless virtual portfolio setup & trade execution |
| QR 2.2 | Minimum System Usability Scale (SUS) score during UAT  | 70% or higher |

</div>

### How our architecture supports this.

**Component-Based Modular Dashboard Architecture:** The frontend is structured around modular, re-usable component hierarchies (built with Next.js/React). Important user journeys—such as viewing active portfolio holdings, tracking real-time stock prices, and executing buy/sell trades—are consolidated onto a central, single-page dashboard layout. This minimizes navigational depth and reduces cognitive load for first-time users.

**Guided Workflows and Contextual Feedback:** Simulated trading flows incorporate client-side validation and guided interface feedback (such as modal confirmation screens, real-time input error checks, and execution status toasts). This prevents accidental order submissions and provides clear, immediate system responses during simulated market operations.

**Standardized UI Systems for Accessibility and Usability:** To maintain a low barrier to entry, the UI utilizes standardized color contrast ratios, clear typographical hierarchies, and responsive layout primitives. This ensures consistent rendering across various device viewports while meeting WCAG 2.2 AA accessibility baselines.

**Tests:**
**Accessibility Audit Summary – Lighthouse Report**

**Overview**  
Eight pages were evaluated for accessibility. Scores represent the weighted Lighthouse accessibility metric.

**Page Scores**  

| Page | Score |
|------|-------|
| / (Home) | 1.00 |
| /login | 0.99 |
| /signup | 0.99 |
| /dashboard | 0.92 |
| /portfolio | 0.90 |
| /assets/AAPL | 0.89 |
| /help | 0.89 |
| /learning | 0.88 |

**Aggregate Metrics**  
- Mean score: 0.93 (93%)  
- Median score: 0.895 (89.5%)  
- Range: 0.88 – 1.00  
- Pages below 0.90: 3 (assets/AAPL, help, learning)  

### Noted and addressed.

We are aware that intuitive UI design alone does not guarantee high user satisfaction without empirical validation. Consequently, user interface iterations are evaluated using standardized System Usability Scale (SUS) surveys during User Acceptance Testing (UAT) sessions. Feedback from these tests directly informs UI refinement, ensuring the platform consistently meets or exceeds the target 70% usability benchmark prior to final release.

| NFR ID | Requirement Description & Type | Priority| NFR-01<br>(Data Ingestion) | NFR-02<br>(Storage Compression) | NFR-03<br>(Latency) | NFR-04<br>(User Capacity) | NFR-05<br>(Backend Test Coverage) | NFR-06<br>(Frontend Test Coverage) | NFR-07<br>(Auth Protection) | NFR-08<br>(Unauthorized Tokens) | NFR-09<br>(Password Hashing) | NFR-10<br>(Secrets & TLS) | NFR-11<br>(UI Onboarding) | NFR-12<br>(SUS Score) | Verification Strategy<br>(e.g., Test Type / Tool) | Target / Indicator |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **QR 1.1** | Continuous Data Ingestion & Storage Growth | 1 | x | | | | | | | | | | | | Load & Volume Testing / Ingestion Benchmarks | Decoupled write pipelines & partitioned time-series storage |
| **QR 1.2** | Chunk Compression Mechanism | 2 | x | x | | | | | | | | | | | Database Migration Verification / Storage Audit | Automated columnar background compression on stale chunks |
| **QR 2.1** | Minimal Request Latency | 1 | | | x | | | | | | | | | | Load & Performance Testing (k6) | p90 response time < 2.0s under baseline operational load |
| **QR 2.2** | Concurrent User Capacity | 1 | | | x | x | | | | | | | | | Stress Testing (k6 / JMeter) | Support minimum 50 active concurrent users |
| **QR 3.1** | Backend Test Coverage | 2 | | | | | x | | | | | | | | CI Pipeline Coverage Gate (Pytest / Codecov) | Minimum 80% line/branch coverage enforcement |
| **QR 3.2** | Frontend Test Coverage | 2 | | | | | | x | | | | | | | CI Pipeline Coverage Gate (Jest / RTL) | Minimum 80% line/branch coverage enforcement |
| **QR 4.1** | Endpoint Authentication Protection | 1 | | | | | | | x | | | | | | Security Audit & Automated Integration Tests | 100% private endpoints protected via valid JWT auth guard |
| **QR 4.2** | Unauthorized Token Handling | 1 | | | | | | | x | x | | | | | Security Inspection / API Suite | Uniform HTTP 401 Unauthorized for invalid/missing tokens |
| **QR 4.3** | Password Storage Security | 1 | | | | | | | | | x | | | | Code Review & Database Schema Inspection | One-way salted bcrypt password hashing prior to storage |
| **QR 4.4** | Secrets & Infrastructure Security | 1 | | | | | | | | | | x | | | Automated Static Analysis / Deployment Checks | TLS 1.2+ in transit; zero plain-text secrets in images/repo |
| **QR 5.1** | Intuitive Onboarding & Navigation | 2 | | | | | | | | | | | x | | Usability Inspection & Component Unit Tests | Standardized feedback controls & async error hooks |
| **QR 5.2** | System Usability Scale (SUS) Score | 2 | | | | | | | | | | | x | x | User Acceptance Testing (UAT) Survey Protocol | Minimum System Usability Scale (SUS) score of 70% |
| **NFR Priority** | | | **1** | **2** | **1** | **1** | **2** | **2** | **1** | **1** | **1** | **1** | **2** | **2** | | |

## Priority legend

1) High Priority: This must be finished as soon as humanly possible it is critical to hitting desired NFR requirements must be submitted in well under 3-5 days.
2) Medium Priority: Must be finished with in a timely manner depending on whats being implemented must be submitted within a week.

Last Updated: 4 September 2026