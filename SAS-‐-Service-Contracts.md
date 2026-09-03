
# 3.2.4 API Contracts

### Index

- [Conventions](#conventions)
- [3.2.4.1 Authentication Services](#3241-authentication-services)
  - [User Registration Service](#user-registration-service)
  - [User Login Service](#user-login-service)
  - [Google Login Service](#google-login-service)
- [3.2.4.2 International Account Services](#3242-international-account-services)
  - [Get All Accounts Service](#get-all-accounts-service)
  - [Get Account By ID Service](#get-account-by-id-service)
  - [Create Account Service](#create-account-service)
- [3.2.4.3 Trading Services](#3243-trading-services)
  - [Execute Trade Service](#execute-trade-service)
  - [Get Trade History Service](#get-trade-history-service)
  - [Get Holdings Service](#get-holdings-service)
  - [Get Portfolio History Service](#get-portfolio-history-service)
- [3.2.4.4 Market Data Services](#3244-market-data-services)
  - [Get Asset List Service](#get-asset-list-service)
  - [Get Asset Price History Service](#get-asset-price-history-service)
  - [Get Asset Summary Service](#get-asset-summary-service)
- [3.2.4.5 Chart Data Services](#3245-chart-data-services)
  - [Get Custom Range Chart Service](#get-custom-range-chart-service)
  - [Get Predefined Interval Chart Service](#get-predefined-interval-chart-service)
- [3.2.4.6 Real-Time Data Services](#3246-real-time-data-services)
  - [Get Real-Time Ticks Service](#get-real-time-ticks-service)
  - [Get Real-Time Symbol List Service](#get-real-time-symbol-list-service)
  - [Get Top Movers Service](#get-top-movers-service)
- [3.2.4.7 Greeks Services](#3247-greeks-services)
  - [Get Greeks By Symbol Service](#get-greeks-by-symbol-service)
  - [Get Greeks Price History Service](#get-greeks-price-history-service)
  - [Get Market Condition Service](#get-market-condition-service)
  - [Calculate Greeks Service](#calculate-greeks-service)
- [3.2.4.8 Simulation Services](#3248-simulation-services)
  - [Get Strategy List Service](#get-strategy-list-service)
  - [Get Strategy Detail Service](#get-strategy-detail-service)
  - [Create Practice Simulation Service](#create-practice-simulation-service)
  - [Append Simulation Actions Service](#append-simulation-actions-service)
  - [Finalise Practice Simulation Service](#finalise-practice-simulation-service)
- [3.2.4.9 Reporting Services](#3249-reporting-services)
  - [Generate Report Service](#generate-report-service)
  - [Get Report History Service](#get-report-history-service)
- [3.2.4.10 News Services](#32410-news-services)
  - [Create News Item Service](#create-news-item-service)
  - [Query News Service](#query-news-service)
- [3.2.4.11 System Services](#32411-system-services)
  - [Health Check Service](#health-check-service)
  - [Demo Service](#demo-service)
  - [Epic Status Service](#epic-status-service)

---

## Conventions

**Base URL:** all endpoints are served from the API root (for example `http://localhost:8000`).

**Authentication:** protected endpoints require a bearer token in the request header:

```
Authorization: Bearer <access_token>
```

The token is obtained from the registration, login, or Google login service. The authenticated user is resolved from the token's `sub` claim; the client never sends a user ID.

**Common error responses:**

| Status | Meaning |
|--------|---------|
| 400 Bad Request | The request references an entity that does not exist, or violates a business rule |
| 401 Unauthorized | The token is missing, malformed, expired, or the user no longer exists |
| 403 Forbidden | The requested resource belongs to a different user |
| 404 Not Found | No data exists for the requested symbol or identifier |
| 422 Unprocessable Entity | The request body or query parameters failed validation |
| 500 Internal Server Error | An unhandled server-side error. Currently returned by several Simulation endpoints in place of the 422/403/404 they are intended to return — see the note under [3.2.4.8](#3248-simulation-services) |

**Monetary values** are transmitted as decimal-precision values (18 digits, 4 decimal places) and should be parsed as fixed-point, not floating point, by clients.

---

## 3.2.4.1 Authentication Services

### User Registration Service

**Description:** Registers a new user account, creates the user's portfolio, and returns an authentication token.

**Endpoint:** POST /auth/register

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| email | string | A valid, unique email address |
| password | string | User's password, minimum 8 characters and must contain at least one punctuation/symbol character |
| full_name | string | User's full name |

**Outputs:**

| Name | Type | Description |
|------|------|-------------|
| access_token | string | JWT access token for authenticated requests |
| token_type | string | Token scheme, always `bearer` |

**Usage / Interaction Rules:**
- Send a POST request to /auth/register with email, password, and full_name in JSON format
- The password is hashed before storage; the plaintext password is never persisted
- The password must be at least 8 characters long **and** contain a symbol; either violation returns 400
- A portfolio named "{full_name}'s portfolio" is created for the user in the same transaction
- Returns 200 OK on success
- Returns 400 Bad Request if the password is shorter than 8 characters or does not contain a symbol
- Returns 409 Conflict if the email address is already registered
- Returns 422 Unprocessable Entity if the email address is not a valid format

---

### User Login Service

**Description:** Authenticates an existing user and returns an access token.

**Endpoint:** POST /auth/login

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| email | string | The registered email address |
| password | string | The user's password |

**Outputs:**

| Name | Type | Description |
|------|------|-------------|
| access_token | string | JWT access token for authenticated requests |
| token_type | string | Token scheme, always `bearer` |

**Usage / Interaction Rules:**
- Send a POST request to /auth/login with email and password in JSON format
- The token expires after the configured lifetime and must be reissued by logging in again
- Logout is performed client-side by discarding the stored token; no server call is required
- Returns 200 OK on success
- Returns 401 Unauthorized if the email is unknown or the password does not match

---

### Google Login Service

**Description:** Authenticates or registers a user via a Google-issued ID token, and returns an access token.

**Endpoint:** POST /auth/google

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| id_token | string | The ID token issued by Google Sign-In on the client |

**Outputs:**

| Name | Type | Description |
|------|------|-------------|
| access_token | string | JWT access token for authenticated requests |
| token_type | string | Token scheme, always `bearer` |

**Usage / Interaction Rules:**
- Send a POST request to /auth/google with id_token in JSON format
- If no account exists for the Google account's email, one is created automatically (with its own portfolio, as in registration); otherwise the existing account is logged in
- Returns 200 OK on success

---

## 3.2.4.2 International Account Services

### Get All Accounts Service

**Description:** Retrieves every trading account within the authenticated user's portfolio.

**Endpoint:** GET /accounts

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| user_id | integer | Extracted automatically from the JWT bearer token |

**Outputs:** a list of account objects under `accounts`.

| Name | Type | Description |
|------|------|-------------|
| id | integer | Unique account identifier |
| portfolio_id | integer | The portfolio the account belongs to |
| currency_id | integer | Identifier of the account's currency |
| currency_code | string | ISO currency code of the account (e.g. ZAR, USD) |
| balance | Decimal | Available cash balance of the account |
| created_at | datetime | When the account was created |

**Usage / Interaction Rules:**
- Send a GET request to /accounts - no request body required
- Caller must be authenticated; only accounts in the caller's own portfolio are returned
- Returns 200 OK with the list of accounts

---

### Get Account By ID Service

**Description:** Retrieves a single trading account by its unique identifier.

**Endpoint:** GET /accounts/{account_id}

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| account_id | integer | Path variable identifying the account |
| user_id | integer | Extracted automatically from the JWT bearer token |

**Outputs:**

| Name | Type | Description |
|------|------|-------------|
| id | integer | Unique account identifier |
| portfolio_id | integer | The portfolio the account belongs to |
| currency_id | integer | Identifier of the account's currency |
| currency_code | string | ISO currency code of the account |
| balance | Decimal | Available cash balance of the account |
| created_at | datetime | When the account was created |

**Usage / Interaction Rules:**
- Send a GET request to /accounts/{account_id}
- Returns 200 OK with the account object
- Returns 400 Bad Request if no account exists with the given ID
- Returns 403 Forbidden if the account belongs to another user

---

### Create Account Service

**Description:** Creates a new trading account denominated in a chosen currency within the authenticated user's portfolio.

**Endpoint:** POST /accounts

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| user_id | integer | Extracted automatically from the JWT bearer token |
| currency_code | string | ISO code of the currency for the account |
| initial_balance | Decimal | Starting cash balance for the account |

**Outputs:**

| Name | Type | Description |
|------|------|-------------|
| id | integer | Unique identifier of the created account |
| portfolio_id | integer | The portfolio the account belongs to |
| currency_id | integer | Identifier of the account's currency |
| currency_code | string | ISO currency code of the account |
| balance | Decimal | Cash balance of the account |
| created_at | datetime | When the account was created |

**Usage / Interaction Rules:**
- Send a POST request to /accounts with currency_code and initial_balance in JSON format
- The account is attached to the caller's portfolio automatically
- Returns 200 OK with the created account
- Returns 400 Bad Request if the currency code is not recognised

---

## 3.2.4.3 Trading Services

### Execute Trade Service

**Description:** Executes a buy or sell order against a trading account at the current market price and records the transaction.

**Endpoint:** POST /portfolio/accounts/{account_id}

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| account_id | integer | Path variable identifying the account to trade on |
| user_id | integer | Extracted automatically from the JWT bearer token |
| ticker | string | Symbol of the asset to trade |
| direction | Direction (enum) | `buy` or `sell` |
| quantity | float | Number of units to trade; must be positive |

**Outputs:**

| Name | Type | Description |
|------|------|-------------|
| transaction_id | integer | Unique identifier of the recorded transaction |
| account_id | integer | The account the trade was executed on |
| ticker | string | Symbol of the traded asset |
| direction | Direction (enum) | `buy` or `sell` |
| quantity | float | Number of units traded |
| price_at_execution | float | Market price used to execute the trade |
| total_cost | float | Total value of the trade |
| executed_at | datetime | When the trade was executed |
| new_cash_balance | float | The account's cash balance after the trade |
| new_position_quantity | float | The net quantity held of the asset after the trade |

**Usage / Interaction Rules:**
- Send a POST request to /portfolio/accounts/{account_id} with ticker, direction, and quantity in JSON format
- Orders execute at market: the price is taken from the asset's most recent recorded real-time tick, not from the request and **not** from the Market Data summary endpoint (the two services draw from independent price sources — see the note under [Get Asset Summary Service](#get-asset-summary-service))
- The balance update and the transaction record are committed together, so a failed trade leaves no partial state
- Returns 200 OK with the trade result
- Returns 400 Bad Request if the account does not exist, the ticker is unknown, no real-time tick has been recorded yet for the asset, the balance is insufficient for a buy, or the held quantity is insufficient for a sell
- Returns 403 Forbidden if the account belongs to another user

---

### Get Trade History Service

**Description:** Retrieves every transaction recorded against a trading account.

**Endpoint:** GET /portfolio/accounts/{account_id}/transactions

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| account_id | integer | Path variable identifying the account |
| user_id | integer | Extracted automatically from the JWT bearer token |

**Outputs:** a list of transaction objects under `transactions`.

| Name | Type | Description |
|------|------|-------------|
| account_id | integer | The account the transaction belongs to |
| account_currency_code | string | ISO currency code the transaction is denominated in |
| asset_id | integer | Identifier of the traded asset |
| asset_ticker | string | Symbol of the traded asset |
| direction | Direction (enum) | `buy` or `sell` |
| quantity | float | Number of units traded |
| price_at_execution | float | Price the trade executed at |
| executed_at | datetime | When the trade was executed |

**Usage / Interaction Rules:**
- Send a GET request to /portfolio/accounts/{account_id}/transactions
- All transactions for the account are returned; the caller applies any filtering or sorting
- Returns 200 OK with the transaction list
- Returns 400 Bad Request if the account does not exist
- Returns 403 Forbidden if the account belongs to another user

---

### Get Holdings Service

**Description:** Retrieves the current open positions for a trading account, derived from its transaction history.

**Endpoint:** GET /portfolio/accounts/{account_id}/holdings

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| account_id | integer | Path variable identifying the account |
| user_id | integer | Extracted automatically from the JWT bearer token |

**Outputs:** a list of holding objects under `holdings`.

| Name | Type | Description |
|------|------|-------------|
| asset_id | integer | Identifier of the held asset |
| ticker | string | Symbol of the held asset |
| net_quantity | float | Net units held, buys less sells |
| average_cost | float | Average price paid across all buy transactions |

**Usage / Interaction Rules:**
- Send a GET request to /portfolio/accounts/{account_id}/holdings
- Positions with a net quantity of zero are excluded from the response
- Returns 200 OK with the holdings list
- Returns 400 Bad Request if the account does not exist
- Returns 403 Forbidden if the account belongs to another user

---

### Get Portfolio History Service

**Description:** Retrieves a daily time series of an account's total value, reconstructed from its transaction history.

**Endpoint:** GET /portfolio/accounts/{account_id}/history

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| account_id | integer | Path variable identifying the account |
| user_id | integer | Extracted automatically from the JWT bearer token |

**Outputs:** a list of history points under `points`.

| Name | Type | Description |
|------|------|-------------|
| date | date | The date of the data point |
| total_value | Decimal | Total account value (cash plus holdings, valued at that date) on that date |

**Usage / Interaction Rules:**
- Send a GET request to /portfolio/accounts/{account_id}/history
- The series is reconstructed day-by-day from the account's transaction log, not stored separately
- Returns 200 OK with the history points
- Returns 400 Bad Request if the account does not exist
- Returns 403 Forbidden if the account belongs to another user

---

## 3.2.4.4 Market Data Services

### Get Asset List Service

**Description:** Retrieves the set of assets available to trade on the platform, with their latest bar.

**Endpoint:** GET /market-data/assets

**Inputs:** None

**Outputs:** a list of OHLCV bar objects.

| Name | Type | Description |
|------|------|-------------|
| timestamp | string | Timestamp of the bar |
| symbol | string | Ticker symbol of the asset |
| interval | string | Interval the bar covers |
| open | float | Opening price for the bar |
| high | float | Highest price during the bar |
| low | float | Lowest price during the bar |
| close | float | Closing price for the bar |
| volume | float | Volume traded during the bar |

**Usage / Interaction Rules:**
- Send a GET request to /market-data/assets - no authentication required
- Data is produced by a mock generator, not sourced from ingested market data
- Returns 200 OK with the asset list

---

### Get Asset Price History Service

**Description:** Retrieves a series of OHLCV bars for a given ticker.

**Endpoint:** GET /market-data/assets/{ticker}/prices

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| ticker | string | Path variable identifying the asset |
| interval | string | Query parameter for the bar interval; one of `1d`, `1w`, `1m` |
| start_date | datetime | Query parameter for the first bar in the series |
| count | integer | Query parameter for the number of bars to return |
| base_price | float | Query parameter seeding the generated series |

**Outputs:** a list of OHLCV bar objects.

| Name | Type | Description |
|------|------|-------------|
| timestamp | string | Timestamp of the bar |
| symbol | string | Ticker symbol of the asset |
| interval | string | Interval the bar covers |
| open | float | Opening price for the bar |
| high | float | Highest price during the bar |
| low | float | Lowest price during the bar |
| close | float | Closing price for the bar |
| volume | float | Volume traded during the bar |

**Usage / Interaction Rules:**
- Send a GET request to /market-data/assets/{ticker}/prices with the desired query parameters
- Tickers containing a slash are supported and must be URL-encoded by the caller
- The series is always produced by a deterministic mock generator; there is currently no code path that sources it from ingested/real market data, in any environment
- Returns 200 OK with the bar list
- Returns 404 Not Found if the ticker is not a recognised symbol
- Returns 422 Unprocessable Entity if interval is not one of `1d`, `1w`, `1m`

---

### Get Asset Summary Service

**Description:** Retrieves the latest daily aggregate for a ticker, as produced by the mock market data generator.

**Endpoint:** GET /market-data/assets/{ticker}/summary

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| ticker | string | Path variable identifying the asset |

**Outputs:**

| Name | Type | Description |
|------|------|-------------|
| ticker | string | Symbol of the asset |
| current_price | float | Latest mock-generated price |
| daily_high | float | Highest price so far in the current day |
| daily_low | float | Lowest price so far in the current day |
| timestamp | string | When the summary was produced |

**Usage / Interaction Rules:**
- Send a GET request to /market-data/assets/{ticker}/summary
- `current_price` here comes from the same mock generator as the price history endpoint, and is **not** the price used to execute trades — the Trading service prices orders from the most recent recorded real-time tick instead (see [Execute Trade Service](#execute-trade-service))
- Returns 200 OK with the summary object
- Returns 404 Not Found if the ticker is not a recognised symbol

---

## 3.2.4.5 Chart Data Services

### Get Custom Range Chart Service

**Description:** Retrieves a sampled OHLCV series for an asset over a caller-defined date range, down-sampled to a requested number of points.

**Endpoint:** GET /assets/{symbol}/chart_custom

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| symbol | string | Path variable identifying the asset by ticker symbol; resolved internally to the asset's identifier |
| start_date | datetime | Query parameter for the range start; defaults to 30 days ago |
| end_date | datetime | Query parameter for the range end; defaults to the current time |
| data_points | integer | Query parameter for the number of points to return; between 1 and 500, default 20 |
| user_id | integer | Extracted automatically from the JWT bearer token |

**Outputs:** a list of data point objects.

| Name | Type | Description |
|------|------|-------------|
| time | datetime | Timestamp of the data point |
| open | float | Opening price at the data point |
| high | float | Highest price at the data point |
| low | float | Lowest price at the data point |
| close | float | Closing price at the data point |
| volume | float | Volume at the data point |

**Usage / Interaction Rules:**
- Send a GET request to /assets/{symbol}/chart_custom with the desired range and resolution
- Caller must be authenticated
- Returns 200 OK with the sampled series
- Returns 422 Unprocessable Entity if data_points is outside the permitted range

---

### Get Predefined Interval Chart Service

**Description:** Retrieves an OHLCV series for an asset over a predefined interval.

**Endpoint:** GET /assets/{symbol}/chart_predef

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| symbol | string | Path variable identifying the asset by ticker symbol; resolved internally to the asset's identifier |
| interval | Interval (enum) | Query parameter, one of `1d`, `1w`, `1m`, `6m`, `1y`; default `1d` |
| user_id | integer | Extracted automatically from the JWT bearer token |

**Outputs:** a list of data point objects.

| Name | Type | Description |
|------|------|-------------|
| time | datetime | Timestamp of the data point |
| open | float | Opening price at the data point |
| high | float | Highest price at the data point |
| low | float | Lowest price at the data point |
| close | float | Closing price at the data point |
| volume | float | Volume at the data point |

**Usage / Interaction Rules:**
- Send a GET request to /assets/{symbol}/chart_predef?interval={interval}
- Caller must be authenticated
- Returns 200 OK with the series
- Returns 422 Unprocessable Entity if the interval is not one of the permitted values

---

## 3.2.4.6 Real-Time Data Services

### Get Real-Time Ticks Service

**Description:** Retrieves the recorded real-time tick series for a symbol.

**Endpoint:** GET /real_time/points/{symbol}

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| symbol | string | Path variable identifying the asset |

**Outputs:** a list of tick objects under `points`.

| Name | Type | Description |
|------|------|-------------|
| timestamp | datetime | When the tick was recorded |
| price | Decimal | Traded price at the tick |
| volume | Decimal | Volume at the tick |

**Usage / Interaction Rules:**
- Send a GET request to /real_time/points/{symbol}
- Ticks are written by a background polling service; clients poll this endpoint to refresh live views
- These are the ticks the Trading service reads from when pricing an order (see [Execute Trade Service](#execute-trade-service))
- Returns 200 OK with the tick series

---

### Get Real-Time Symbol List Service

**Description:** Retrieves the set of symbols currently tracked by the real-time polling service.

**Endpoint:** GET /real_time/list

**Inputs:** None

**Outputs:**

| Name | Type | Description |
|------|------|-------------|
| symbols | List\<string\> | Tickers currently tracked in real time |
| count | integer | Number of tracked symbols |

**Usage / Interaction Rules:**
- Send a GET request to /real_time/list - no authentication required
- Returns 200 OK with the symbol list

---

### Get Top Movers Service

**Description:** Retrieves the assets with the largest price movement, based on real-time market data.

**Endpoint:** GET /real_time/movers

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| limit | integer | Query parameter for the number of movers to return; default 10 |

**Outputs:** a list of mover objects under `movers`.

| Name | Type | Description |
|------|------|-------------|
| ticker | string | Symbol of the asset |
| current_price | float | Latest price |
| daily_high | float | Highest price so far in the current day |
| daily_low | float | Lowest price so far in the current day |
| pct_change | float | Percentage price change used to rank movers |
| timestamp | string | When the figures were produced |

**Usage / Interaction Rules:**
- Send a GET request to /real_time/movers?limit={limit} - no authentication required
- Returns 200 OK with the top movers, ranked by percentage change

---

## 3.2.4.7 Greeks Services

### Get Greeks By Symbol Service

**Description:** Retrieves the most recently calculated option Greeks for a symbol.

**Endpoint:** GET /greeks/{symbol}

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| symbol | string | Path variable identifying the asset; case-insensitive |
| user_id | integer | Extracted automatically from the JWT bearer token |

**Outputs:**

| Name | Type | Description |
|------|------|-------------|
| delta | float | Change in option price per 1 unit move in the underlying |
| gamma | float | Change in delta per 1 unit move in the underlying |
| theta | float | Change in option price per year of time decay |
| vega | float | Change in option price per 1.00 change in volatility |
| rho | float | Change in option price per 1.00 change in the risk-free rate |

**Usage / Interaction Rules:**
- Send a GET request to /greeks/{symbol}
- Caller must be authenticated
- Values are computed with the Black-Scholes model from the underlying price, strike price, time to expiry, risk-free rate, and volatility
- Theta is returned per year; divide by 365 for a per-day figure. Vega and rho are returned per 1.00 (100 percentage points); divide by 100 for a per-point figure
- The most recent stored record for the symbol is returned
- Returns 200 OK with the Greek values
- Returns 404 Not Found if no Greeks have been calculated for the symbol

---

### Get Greeks Price History Service

**Description:** Retrieves the historical price series underlying a symbol's Greeks over a chosen period.

**Endpoint:** GET /greeks/{symbol}/history

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| symbol | string | Path variable identifying the asset; case-insensitive |
| period | TimePeriod (enum) | Query parameter, one of `1d`, `1w`, `1m`, `3m`, `6m`, `1y`, `5y` |
| user_id | integer | Extracted automatically from the JWT bearer token |

**Outputs:** the symbol and a list of price records under `history`.

| Name | Type | Description |
|------|------|-------------|
| symbol | string | Symbol the history belongs to |
| asset_id | integer | Identifier of the asset |
| open_price | Decimal | Opening price for the record |
| high_price | Decimal | Highest price for the record |
| low_price | Decimal | Lowest price for the record |
| official_close | Decimal | Official closing price for the record |
| volume | Decimal | Volume for the record |
| timestamp | datetime | Timestamp of the record |

**Usage / Interaction Rules:**
- Send a GET request to /greeks/{symbol}/history?period={period}
- Caller must be authenticated
- Records are returned in ascending timestamp order
- Returns 200 OK with the history
- Returns 404 Not Found if the symbol exists but has no price history in the requested period
- **Known issue:** a symbol that does not correspond to any known asset currently causes an unhandled server error (500) instead of a 404

---

### Get Market Condition Service

**Description:** Retrieves the prevailing market condition, used to contextualise strategy performance.

**Endpoint:** GET /greeks/market-condition

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| user_id | integer | Extracted automatically from the JWT bearer token |

**Outputs:**

| Name | Type | Description |
|------|------|-------------|
| market_condition | string | One of `BULL`, `BEAR`, or `RANGING` |

**Usage / Interaction Rules:**
- Send a GET request to /greeks/market-condition - no request body required
- Caller must be authenticated
- The most recently stored classification is returned when one exists
- When no classification is stored, the condition is inferred from the average price change across all assets over the preceding 30 days: at or above +2% is `BULL`, at or below -2% is `BEAR`, otherwise `RANGING`. The inferred value is persisted for reuse
- Returns 200 OK with the market condition
- Returns 404 Not Found if there is insufficient price history to classify the market

---

### Calculate Greeks Service

**Description:** Computes option Greeks directly from caller-supplied inputs, without reading or writing any stored data.

**Endpoint:** POST /greeks/calculate

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| current_price | float | Current price of the underlying |
| strike_price | float | Strike price of the option |
| time_to_expire | float | Time to expiry, in years |
| interest_rate | float | Risk-free interest rate |
| sigma | float | Volatility of the underlying |
| option_type | string | `call` or `put` |
| user_id | integer | Extracted automatically from the JWT bearer token |

**Outputs:**

| Name | Type | Description |
|------|------|-------------|
| delta | float | Change in option price per 1 unit move in the underlying |
| gamma | float | Change in delta per 1 unit move in the underlying |
| theta | float | Change in option price per year of time decay |
| vega | float | Change in option price per 1.00 change in volatility |
| rho | float | Change in option price per 1.00 change in the risk-free rate |

**Usage / Interaction Rules:**
- Send a POST request to /greeks/calculate with the option parameters in JSON format
- Caller must be authenticated
- This is a stateless calculation, distinct from [Get Greeks By Symbol Service](#get-greeks-by-symbol-service), which reads previously stored, symbol-based results
- Returns 200 OK with the calculated Greek values

---

## 3.2.4.8 Simulation Services

> **Known issue affecting this section:** the API does not currently register a global handler for validation-style errors raised inside the simulation service. As a result, several cases documented below as 422 (or, for a missing simulation, as 403/404) are presently returned as an unhandled **500 Internal Server Error** instead. This affects [Create Practice Simulation Service](#create-practice-simulation-service), [Append Simulation Actions Service](#append-simulation-actions-service), and [Finalise Practice Simulation Service](#finalise-practice-simulation-service). The intended contract is documented below; clients should be defensive around 500 responses from these three endpoints until this is fixed.

### Get Strategy List Service

**Description:** Retrieves the catalogue of trading strategies available in the learning centre.

**Endpoint:** GET /simulation/strategies

**Inputs:** None

**Outputs:** a list of strategy summaries under `strategies`.

| Name | Type | Description |
|------|------|-------------|
| id | integer | Unique strategy identifier |
| name | string | Name of the strategy |
| level | string | Difficulty level of the strategy |
| category | string | Category the strategy belongs to |
| description | string | Short description of the strategy |

**Usage / Interaction Rules:**
- Send a GET request to /simulation/strategies - no authentication required
- Returns 200 OK with the strategy list

---

### Get Strategy Detail Service

**Description:** Retrieves the full detail of a single trading strategy, including how to execute it and its trade-offs.

**Endpoint:** GET /simulation/strategies/{strategy_id}

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| strategy_id | integer | Path variable identifying the strategy |
| user_id | integer | Extracted automatically from the JWT bearer token |

**Outputs:**

| Name | Type | Description |
|------|------|-------------|
| id | integer | Unique strategy identifier |
| name | string | Name of the strategy |
| level | string | Difficulty level of the strategy |
| category | string | Category the strategy belongs to |
| description | string | Description of the strategy |
| steps | List\<string\> | Ordered steps for executing the strategy |
| pros | List\<string\> | Advantages of the strategy |
| cons | List\<string\> | Disadvantages and risks of the strategy |

**Usage / Interaction Rules:**
- Send a GET request to /simulation/strategies/{strategy_id}
- Caller must be authenticated
- Returns 200 OK with the strategy detail
- Returns 404 Not Found if no strategy exists with the given ID

---

### Create Practice Simulation Service

**Description:** Starts a historical practice simulation over a chosen date range, seeding opening positions from the requested allocations.

**Endpoint:** POST /simulation/practice/simulate

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| user_id | integer | Extracted automatically from the JWT bearer token |
| symbols | List\<string\> | Symbols to include in the simulation; maximum 20 |
| allocations | Map\<string, Decimal\> | Optional fraction of the starting balance to allocate to each symbol; values must sum to between 0 and 1 |
| start_date | date | First date of the simulation period |
| end_date | date | Last date of the simulation period; at most 5 years after start_date |
| initial_balance | Decimal | Starting balance for the simulation; defaults to 10000 |

**Outputs:**

| Name | Type | Description |
|------|------|-------------|
| simulation_id | integer | Unique identifier of the created simulation |
| status | string | Lifecycle status of the simulation; `in_progress` on creation |
| positions | Map\<string, Decimal\> | Opening quantity held per symbol |
| nav | Decimal | Net asset value of the simulation at the start |
| bars | Map\<string, List\<OHLCVBar\>\> | Historical OHLCV bars used to seed the simulation, keyed by symbol |

**Usage / Interaction Rules:**
- Send a POST request to /simulation/practice/simulate with the simulation configuration in JSON format
- Caller must be authenticated
- Any allocation is converted into an opening position at the closing price of the first bar in the range; the remainder is held as cash
- Symbols with no historical data in the range open with a zero position rather than failing the request
- Simulation balances and positions are entirely separate from live practice accounts
- Returns 200 OK with the created simulation session
- Returns 401 Unauthorized if the caller is not authenticated
- Intended to return 422 Unprocessable Entity if the symbol count or date range exceeds the permitted limits, or the allocations do not sum to a valid fraction; currently returns 500 Internal Server Error instead (see the known-issue note above)

---

### Append Simulation Actions Service

**Description:** Records one or more buy or sell actions taken at a point in a running simulation and returns the updated session state.

**Endpoint:** POST /simulation/practice/simulate/actions

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| user_id | integer | Extracted automatically from the JWT bearer token |
| simulation_id | integer | Identifier of the simulation to append to |
| actions | List\<SimulationAction\> | The actions to record |

Each `SimulationAction` contains:

| Name | Type | Description |
|------|------|-------------|
| type | string | `buy` or `sell` |
| symbol | string | Symbol the action applies to |
| qty | Decimal | Quantity traded; must be greater than zero |
| price | Decimal | Optional explicit price; the historical price for the date is used when omitted |
| timestamp | datetime | Point in the simulation at which the action occurs |
| meta | Map\<string, any\> | Optional caller-supplied metadata attached to the action |

**Outputs:**

| Name | Type | Description |
|------|------|-------------|
| simulation_id | integer | Identifier of the simulation |
| status | string | Lifecycle status of the simulation |
| positions | Map\<string, Decimal\> | Updated quantity held per symbol |
| nav | Decimal | Net asset value after the actions were applied |

**Usage / Interaction Rules:**
- Send a POST request to /simulation/practice/simulate/actions with the simulation_id and the action list in JSON format
- Caller must be authenticated
- Actions are valued at the historical bar for the action's date, so a client cannot trade on a price it could not have seen at that point in the replay
- Actions are appended to the simulation's action log; the log is the record of the user's decisions
- Returns 200 OK with the updated session state
- Returns 401 Unauthorized if the caller is not authenticated
- Intended to return 403 Forbidden if the simulation belongs to another user; currently returns 403 correctly only when the simulation exists — a nonexistent simulation_id currently returns 500 Internal Server Error instead of 403/404 (see the known-issue note above)
- Intended to return 422 Unprocessable Entity if a quantity is not positive, a timestamp falls outside the simulation date range, or no historical bar exists for the action's date; currently returns 500 Internal Server Error instead (see the known-issue note above)

---

### Finalise Practice Simulation Service

**Description:** Closes a running simulation and returns its performance summary.

**Endpoint:** POST /simulation/practice/simulate/{simulation_id}/finish

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| simulation_id | integer | Path variable identifying the simulation to finalise |
| user_id | integer | Extracted automatically from the JWT bearer token |

**Outputs:**

| Name | Type | Description |
|------|------|-------------|
| simulation_id | integer | Identifier of the simulation |
| status | string | Lifecycle status after finalisation |
| start_date | date | First date of the simulation period |
| end_date | date | Last date of the simulation period |
| initial_balance | Decimal | Balance the simulation started with |
| summary | SimulationSummary | Performance summary of the simulation |
| errors | List\<string\> | Reserved for non-fatal problems encountered while finalising; not currently populated by the service and always empty/null |

The `summary` object contains:

| Name | Type | Description |
|------|------|-------------|
| final_balance | Decimal | Net asset value at the end of the simulation |
| returns_pct | Decimal | Percentage return over the simulation |
| max_drawdown | Decimal | Largest peak-to-trough decline, as a percentage |
| trades_count | integer | Number of actions recorded during the simulation |
| per_symbol_results | Map\<string, PerSymbolResult\> | Final value and percentage return per symbol |

**Usage / Interaction Rules:**
- Send a POST request to /simulation/practice/simulate/{simulation_id}/finish - no request body required
- Caller must be authenticated
- Finalisation marks the simulation complete and persists its summary; further actions should not be appended
- Returns 200 OK with the finalised simulation and its summary
- Returns 401 Unauthorized if the caller is not authenticated
- Intended to return 403 Forbidden if the simulation belongs to another user; currently returns 403 correctly only when the simulation exists — a nonexistent simulation_id currently returns 500 Internal Server Error instead (see the known-issue note above)

---

## 3.2.4.9 Reporting Services

### Generate Report Service

**Description:** Generates a new market performance report for the authenticated user over a daily or weekly period.

**Endpoint:** POST /reports/

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| user_id | integer | Extracted automatically from the JWT bearer token |
| period | string | `daily` or `weekly` |

**Outputs:**

| Name | Type | Description |
|------|------|-------------|
| id | integer | Unique identifier of the report section |
| report_id | integer | Identifier of the parent report |
| ticker | string | Symbol the section covers |
| open_price | Decimal | Opening price at the start of the period |
| close_price | Decimal | Closing price at the end of the period |
| pct_change | float | Percentage change over the period |
| period_high | Decimal | Highest price during the period |
| period_low | Decimal | Lowest price during the period |

**Usage / Interaction Rules:**
- Send a POST request to /reports/ with `{"period": "daily"}` or `{"period": "weekly"}` in JSON format
- There is no `ticker` input: the service scans all tracked assets and reports on the first one with sufficient historical data; the caller cannot choose which asset the report covers
- A daily report is built from the last 2 daily bars; a weekly report is built from the last 7
- The report row is created first, then its sections are computed from historical OHLCV data
- Returns 200 OK with the generated report section
- Returns 400 Bad Request if no valid market data is available for any tracked symbol
- Returns 401 Unauthorized if the caller is not authenticated
- Returns 422 Unprocessable Entity if the period is not `daily` or `weekly`

---

### Get Report History Service

**Description:** Retrieves every report section generated for the authenticated user.

**Endpoint:** GET /reports/

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| user_id | integer | Extracted automatically from the JWT bearer token |

**Outputs:** a list of report section objects.

| Name | Type | Description |
|------|------|-------------|
| id | integer | Unique identifier of the report section |
| report_id | integer | Identifier of the parent report |
| ticker | string | Symbol the section covers |
| open_price | Decimal | Opening price at the start of the period |
| close_price | Decimal | Closing price at the end of the period |
| pct_change | float | Percentage change over the period |
| period_high | Decimal | Highest price during the period |
| period_low | Decimal | Lowest price during the period |

**Usage / Interaction Rules:**
- Send a GET request to /reports/ - no request body required
- Sections are joined to their parent report and filtered to the caller's own reports
- Sections are grouped by their `report_id` by the caller for display
- Returns 200 OK with the report sections
- Returns 401 Unauthorized if the caller is not authenticated

---

## 3.2.4.10 News Services

### Create News Item Service

**Description:** Records a news item associated with a ticker.

**Endpoint:** POST /news/create

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| user_id | integer | Extracted automatically from the JWT bearer token |
| timestamp | datetime | When the news item occurred/was published |
| category | string | Category of the news item |
| description | string | Short description of the news item |
| source | string | Optional source of the news item |
| author | string | Optional author of the news item |
| full_story | string | Full text of the news item |
| ticker | string | Symbol the news item relates to |

**Outputs:** the created news item, echoing the input fields plus a generated identifier.

**Usage / Interaction Rules:**
- Send a POST request to /news/create with the news item in JSON format
- Caller must be authenticated
- Returns 200 OK with the created news item
- Returns 401 Unauthorized if the caller is not authenticated

---

### Query News Service

**Description:** Retrieves news items for a ticker within a date range.

**Endpoint:** POST /news

**Inputs:**

| Name | Type | Description |
|------|------|-------------|
| user_id | integer | Extracted automatically from the JWT bearer token |
| start_date | datetime | Start of the date range to query |
| end_date | datetime | End of the date range to query |
| ticker | string | Symbol to retrieve news for |

**Outputs:** a list of news items under `news_items`.

**Usage / Interaction Rules:**
- Send a POST request to /news with the query parameters in JSON format
- Caller must be authenticated
- Returns 200 OK with the matching news items
- Returns 401 Unauthorized if the caller is not authenticated

---

## 3.2.4.11 System Services

### Health Check Service

**Description:** Reports that the API is running and able to serve requests.

**Endpoint:** GET /health

**Inputs:** None

**Outputs:**

| Name | Type | Description |
|------|------|-------------|
| status | string | Health status of the API |

**Usage / Interaction Rules:**
- Send a GET request to /health - no authentication required
- Used by container orchestration and CI pipelines to determine readiness
- Returns 200 OK

---

### Demo Service

**Description:** Returns a mock demo payload used for showcasing the platform without live data.

**Endpoint:** GET /demo

**Inputs:** None

**Outputs:**

| Name | Type | Description |
|------|------|-------------|
| message | string | Demo message |
| active_users | integer | Mock count of active users |

**Usage / Interaction Rules:**
- Send a GET request to /demo - no authentication required
- Returns 200 OK with the demo payload

---

### Epic Status Service

**Description:** Reports the health of an individual service area. Each epic exposes its own status endpoint under its route prefix.

**Endpoints:**

| Endpoint | Epic |
|----------|------|
| GET /auth/status | Authorisation |
| GET /accounts/status | International Accounts |
| GET /portfolio/status | Portfolio |
| GET /market-data/status | Market Data |
| GET /assets/status | Charts |
| GET /real_time/status | Real Time Data |
| GET /greeks/status | Greeks |
| GET /simulation/status | Simulation |
| GET /news/status | News |
| GET /ui/status | UI |

**Inputs:** None

**Outputs:**

| Name | Type | Description |
|------|------|-------------|
| epic | string | Name of the service area |
| status | string | Health status of that service area |

**Usage / Interaction Rules:**
- Send a GET request to the relevant status endpoint - no authentication required
- Returns 200 OK with the epic's status
