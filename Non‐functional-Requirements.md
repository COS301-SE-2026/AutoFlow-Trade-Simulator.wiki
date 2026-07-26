# Scalability
* **Data compression and storage efficiency:** The data should utilize compression to ensure that continuous data ingestion and long-term storage growth does not exponentially increase disk consumption. This will be done through the systems time series tables that utilize hyper table chunk compression (via TimescaleDB).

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