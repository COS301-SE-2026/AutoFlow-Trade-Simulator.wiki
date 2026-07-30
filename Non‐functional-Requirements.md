# QR1: Scalability

<div align="center">

|  | Requirement | Target |
| :--- | :---: | :---: |
| QR 1.1 | Continuous data ingestion & storage growth | Exponential disk consumption prevented |
| QR 1.2 | Compression mechanism | Utilize a chunk compression algorithm |

</div>

### How our architecture supports this.

The database architecture leverages TimescaleDB hypertables to automatically chunk incoming time-series data by time intervals. Rather than storing all records in a single growing table, historical chunks are compressed in the background through columnar compression algorithms natively supported by TimescaleDB. This keeps active, recent chunks uncompressed for fast writes while shrinking stale historical data by up to 90%, preventing continuous data ingestion from inflating disk consumption exponentially.

### Noted and addressed.

What can be stated with absolute confidence is QR 1.2. The chunk compression runs as an automated background policy within the database engine itself, requiring zero application logic or manual intervention. As ingestion volume grows, older data is compressed transparently without impacting active write performance. Bounding disk growth past initial storage limits is managed simply by configuring chunk intervals and retention policies, rather than altering the core architecture. 

# QR2: Performance

<div align="center">

|  | Requirement | Target |
| :--- | :---: | :---: |
| QR 2.1 | Minimal latency for users under expected load  | Under 2 seconds for 90% of requests |
| QR 2.2 | Concurrent user activity supported | At minimum 500 |

</div>

### How our architecture supports this.

**Backend and database services are on the same server instance:** Due to the database's unique design and structure both the backend systems and database systems run on the same Amazon EC2 instance. This allows the backend to talk to the database with near 0 latency helping keep responses in the sub 2000ms range.

**Stateless JWT authentication:** JWT is used to verify if a user is logged in by checking its signature. The backend services don't need to look up a session record to identify each request, hence zero resources are wasted on database calls.

**Continuous Aggregates automated time-series calculations:** TimescaleDB enables continuous aggregates for time-series data. Historical data and other heavy metrics are automatically pre-calculated and are held ready in memory or in a table, avoiding expensive ad-hoc recalculations during peak concurrent reads.

### Noted and addressed.

We are aware that Amazon offers RDS (Amazon's managed database service), but due to the nature of the data we are storing and the limitations imposed by basic cloud database offerings, we cannot use a standard RDS instance as it does not permit the installation of engine extensions. Because the crux of our performance gains comes from TimescaleDB's automated continuous chuck compression and time-series calculations, we opted for an attached storage instance that would allow us to install our engine extension. This design choice greatly helps when it comes to supporting 500 concurrent users.

# Maintainability
* **Test coverage**: The backend and frontend codebase must maintain a minimum of 80% automated unit and integration test coverage as well as a A grade in maintainability from SonarQube. 

# Security
* **Data at Rest Encryption:** All sensitive fields (such as user passwords and confidential account details) are hashed/encrypted at rest using bycrypt before persistence.

* **Request Authorization and Identity:** The API enforces authentication mechanisms (JWT tokens) to validate account authenticity and authorize incoming client requests prior to executions

# Usability

* **Onboarding and navigation:**  The interface presents an intuitive dashboard layout allowing first-time users to navigate to their virtual/simulated portfolios and execute simulated trades with system guidance.

* **User Satisfaction Target:** The platform should have a minimum average System Usability Scale or feedback rating equivalent to 70% during user acceptance testing.