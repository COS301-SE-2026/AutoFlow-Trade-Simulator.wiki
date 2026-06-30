# Functional Requirements

## R1: User Authentication and Authorization

**R1.1: Registration**
- R1.1.1: The system shall allow users to register securely using an email address and password.

**R1.2: Login**
- R1.2.1: The system shall allow users to log in securely using their email and password.
- R1.2.2: The system shall allow users to remain authenticated across requests using a JWT issued at login.

**R1.3: Authorization**
- R1.3.1: The system shall allow users to access only their own portfolios, accounts, and reports.

## R2: Portfolio and Account Management

**R2.1: Portfolios**
- R2.1.1: The system shall allow users to create a portfolio.
- R2.1.2: The system shall allow users to view their portfolios.
- R2.1.3: The system shall allow users to update portfolio details.
- R2.1.4: The system shall allow users to delete a portfolio.

**R2.2: International Accounts**
- R2.2.1: The system shall allow users to create an account with a specified currency.
- R2.2.2: The system shall allow users to view their account balances.
- R2.2.3: The system shall allow users to view their portfolio holdings.

**R2.3: Balance Integrity**
- R2.3.1: The system shall ensure users' balances update accurately and atomically when a transaction is processed.

## R3: Trading and Transactions

- R3.1: The system shall allow users to submit a trade request specifying direction, quantity, and price.
- R3.2: The system shall allow users to view a persisted record of each trade, including direction, quantity, price, and execution time.
- R3.3: The system shall ensure users' account balances and holdings update consistently and reliably after a trade.

## R4: Market Data

- R4.1: The system shall allow users to view market data sourced from either a mock or real data provider, depending on environment.
- R4.2: The system shall allow users to retrieve historical OHLCV (open, high, low, close, volume) data for a chosen symbol and interval.
- R4.3: The system shall allow users' reports to incorporate historical OHLCV data automatically.

## R5: Reporting

- R5.1: The system shall allow users to receive automatically generated daily and weekly reports.
- R5.2: The system shall allow users to manually trigger generation of a new report.
- R5.3: The system shall allow users to view their report history.
- R5.4: The system shall allow users to view the individual sections within a generated report.