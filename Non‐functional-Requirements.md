# QR1: Scalability

<div align="center">

|  | Requirement | Target |
| :--- | :---: | :---: |
| QR 1.1 | Continuous data ingestion & storage growth | Exponential disk consumption prevented |
| QR 1.2 | Compression mechanism | Utilize a chunk compression algorithm |

</div>

### Noted and addressed.

The database architecture leverages TimescaleDB hypertables to automatically chunk incoming time-series data by time intervals. Rather than storing all records in a single growing table, historical chunks are compressed in the background through columnar compression algorithms natively supported by TimescaleDB. This keeps active, recent chunks uncompressed for fast writes while shrinking stale historical data by up to 90%, preventing continuous data ingestion from inflating disk consumption exponentially.

### Possible Alternatives.

What can be stated with absolute confidence is QR 1.2. The chunk compression runs as an automated background policy within the database engine itself, requiring zero application logic or manual intervention. As ingestion volume grows, older data is compressed transparently without impacting active write performance. Bounding disk growth past initial storage limits is managed simply by configuring chunk intervals and retention policies, rather than altering the core architecture. 

# Performance
* **Response Latency**: All API endpoints must fulfill and response to inbound HTTP requests within 200 milliseconds under a standard concurrent load of up to 500 active users

# Maintainability
* **Test coverage**: The backend and frontend codebase must maintain a minimum of 80% automated unit and integration test coverage as well as a A grade in maintainability from SonarQube. 

# Security
* **Data at Rest Encryption:** All sensitive fields (such as user passwords and confidential account details) are hashed/encrypted at rest using bycrypt before persistence.

* **Request Authorization and Identity:** The API enforces authentication mechanisms (JWT tokens) to validate account authenticity and authorize incoming client requests prior to executions

# Usability

* **Onboarding and navigation:**  The interface presents an intuitive dashboard layout allowing first-time users to navigate to their virtual/simulated portfolios and execute simulated trades with system guidance.

* **User Satisfaction Target:** The platform should have a minimum average System Usability Scale or feedback rating equivalent to 70% during user acceptance testing.