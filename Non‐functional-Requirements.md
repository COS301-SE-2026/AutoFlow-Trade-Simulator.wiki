# Scalability
  * **Data compression and storage efficiency:** The data should utilize compression to ensure that continuous data ingestion and long-term storage growth does not exponentially increase disk consumption. This will be done through the systems time series tables that utilize hyper table chunk compression (via TimescaleDB).

# Performance
   * **Response Latency**: All API endpoints must fulfill and response to inbound HTTP requests within 200 milliseconds under a standard concurrent load of up to 500 active users

# Maintainability

# Security

# Usability