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

1) High Priority: This must be finished as soon as humanly possible it is critical to hitting desired NFR requirements must be sumbmited in well under 3-5 days.
2) Medium Priority: Must be finished with in a timely manner depending on whats being implemented must be submited within a week.