# AutoFlow Trade Simulator - Use Case Specification

Verified against the current repository implementation (backend controllers, DTOs, and models).

> Note: Actors are **Visitor** (unauthenticated user) and **Registered User** (authenticated, holds valid token).

## Acronyms
- **TUCBW** - This use case begins with
- **TUCEW** - This use case ends with

## Actors
- **Visitor** - an unauthenticated user of the platform
- **Registered User** - a user who has logged in and holds a valid access token

---

## 1. Authentication & Account Management

<img width="613" height="602" alt="authentication-and-account-management drawio" src="https://github.com/user-attachments/assets/b3c22fce-80ef-4ec3-b150-b6ab283263bc" />

### 1.1 Register
**TUCBW** the user navigates to the homepage and clicks "Sign Up." The user enters their full name, email address, and password, and confirms their password, then clicks "Create Account."

**TUCEW** the account is created with credentials stored securely. A portfolio is automatically created for the user at this point, named after the user. The user receives an access token and is directed to their dashboard, where they can create their first trading account.

### 1.2 Log In
**TUCBW** the user arrives at the login screen and enters their email and password, or selects "Log In with Google" to authenticate via Google.

**TUCEW** credentials are verified; on success, a JWT access token is issued and the user is redirected to their dashboard. On failure, an error message is displayed and the user is prompted to retry.

### 1.3 Sign Out
**TUCBW** the logged-in user opens the account menu and selects "Sign Out."

**TUCEW** the session token is discarded. The user is redirected to the login screen and can no longer reach protected features without logging in again.

---

## 2. Account & Portfolio Management

<img width="489" height="382" alt="account-and-portfolio-management drawio" src="https://github.com/user-attachments/assets/eb0d0a24-2457-461f-8edf-9386a67516d3" />

### 2.1 Create Trading Account
**TUCBW** the logged-in user opens their accounts view and clicks "Create New Account." The user selects a currency and specifies a starting balance.

**TUCEW** a new account is created under the user's portfolio with the specified currency and balance, and appears in their accounts list, ready for trading.

### 2.2 View All Trading Accounts
**TUCBW** the user navigates to their accounts section.

**TUCEW** all accounts under the user's portfolio are listed, each showing currency, balance, and creation date. Each account can be selected for further action.

### 2.3 View Account Details
**TUCBW** the user selects a specific account from their accounts list.

**TUCEW** the account view displays cash balance, amount currently invested in holdings, and total account value.

### 2.4 Generate Trading Report
**TUCBW** the logged-in user requests a report from their portfolio and selects a period: daily or weekly.

**TUCEW** the system generates a report section covering a single ticker's price movement for that period, including opening price, closing price, period high and low, and percentage change.

### 2.5 View Report History
**TUCBW** the user opens their reports view.

**TUCEW** all previously generated report sections for the user are listed.

---

## 3. Trading & Portfolio Management

<img width="539" height="402" alt="trading-and-portfolio-management drawio" src="https://github.com/user-attachments/assets/70b2ef6c-d79b-4efd-a1c4-74d565e7ee5c" />

### 3.1 View Holdings
**TUCBW** the user opens the Holdings view for an account. Positions are derived from the account's recorded transaction history.

**TUCEW** the user sees each held asset's ticker, net quantity, and average cost. Positions with a net quantity of zero are excluded from the view.

### 3.2 Execute Buy Trade
**TUCBW** the user selects an account, enters a ticker and quantity, and submits a buy order.

**TUCEW** the system validates that the account exists and belongs to the user, that the ticker exists, and that the total cost does not exceed the account balance. On success, a transaction is recorded with execution price and timestamp, the cash balance is decremented, and the user receives the transaction ID, quantity, execution price, and updated balance and position.

### 3.3 Execute Sell Trade
**TUCBW** the user selects a held asset and submits a sell order for a chosen quantity.

**TUCEW** the system validates that the quantity does not exceed what is currently held. On success, a transaction is recorded, the cash balance is incremented by the proceeds, and the updated balance and position are returned. A position reduced to zero no longer appears in the holdings view.

### 3.4 View Transaction History
**TUCBW** the user opens the Transactions view for an account.

**TUCEW** all transactions for that account are listed with ticker, direction, quantity, execution price, and timestamp, displayed in the account's currency.

---

## 4. Market Data & Information

<img width="573" height="382" alt="market-data-and-information drawio" src="https://github.com/user-attachments/assets/5a983e8c-7c1d-4460-9aa5-f95fc958a940" />

### 4.1 View Market Data
**TUCBW** the user, authenticated or not, navigates to the market data section.

**TUCEW** a list of tradable assets is displayed. Selecting an asset leads to its price history and summary. This view is accessible without logging in.

### 4.2 View Asset Price History
**TUCBW** the user selects an asset and a time interval or custom date range.

**TUCEW** OHLCV bars for that ticker and range are retrieved and rendered as a chart. The user can query custom date ranges or select predefined intervals (1 day, 1 week, 1 month, 3 months, 1 year).

### 4.3 View Asset Summary
**TUCBW** the user selects an asset and views its summary.

**TUCEW** the summary displays current price, daily high, daily low, and a timestamp.

### 4.4 Receive Real-Time Price Updates
**TUCBW** the user is viewing an account or watching specific assets.

**TUCEW** the system streams recent tick data, including timestamp, price, and volume, per symbol, so prices refresh without a page reload.

---

## 5. Simulation & Strategy Learning

<img width="573" height="662" alt="simulation-and-strategy-learning drawio" src="https://github.com/user-attachments/assets/745811ff-6c49-49ac-bd35-691a8ebe883d" />

### 5.1 View Available Trading Strategies
**TUCBW** the user navigates to the Learning Center's Strategies tab.

**TUCEW** a list of strategies is displayed, each with a name, category, difficulty level, and short description.

### 5.2 View Strategy Details
**TUCBW** the user selects a strategy from the list.

**TUCEW** the strategy detail view displays the full description, implementation steps, advantages, and disadvantages.

### 5.3 Append Trading Actions to Simulation
**TUCBW** the user, within an active practice simulation, submits a buy or sell action, specifying type, symbol, quantity, and optionally a custom price.

**TUCEW** the action is recorded, positions and cash balance are updated, and the current positions and net asset value are returned. Actions with a non-positive quantity or exceeding available cash or holdings are rejected.

### 5.4 View Performance Practice Simulation
**TUCBW** the user ends the simulation.

**TUCEW** the system replays all recorded actions against historical prices, calculates final balance, return percentage, maximum drawdown, trade count, and per-symbol results, and marks the simulation as completed.

### 5.5 Play Curated Historical Scenario with Market News
**TUCBW** the user opens the Learning Center's Historical Events tab and selects a predefined scenario. Each scenario has a title, narrative, and market context set at a specific historical date.

**TUCEW** the scenario replays day by day using a play/pause control with adjustable speed, advancing through historical price bars automatically. As the scenario plays, relevant news events are displayed (stored and associated with dates by the news endpoint). The user can buy or sell at any point as the replay progresses, using only prices already revealed up to the current day, and can review how their decisions would have played out against the historical outcome. News items are filtered by the ticker(s) in the scenario and displayed alongside price action.

### 5.6 Read Historical News
**TUCBW** the user is within a historical scenario or reviewing market data and plays the simulation.

**TUCEW** real historical news appears as the simulation progresses in four different categories: SENS (official announcement by the company), Article, Rumour, Ruling(legal or penal action by governing bodies, courts, etc.). News items include timestamp, category, description, source, author, and full story text.

### 5.7 View the Definitions of Financial Jargon
**TUCBW** the user is within a historical scenario or reviewing market data and plays the simulation. News appears containing financial jargon. The user clicks on or hovers over a highlighted word that is financial jargon such as EPS (Earnings per Share).

**TUCEW** the tooltip appears explaining the meaning of the jargon.

---

## 6. Options and the Greeks

<img width="479" height="242" alt="options-and-greeks drawio" src="https://github.com/user-attachments/assets/b4fd4582-2dbd-46a0-905d-4f735187f797" />

### 6.1 View Greeks for a Historical Simulation
**TUCBW** the user is playing a historical simulation.

**TUCEW** Delta, Gamma, Theta, Vega, and Rho are calculated and displayed for that company using available data.

### 6.2 View Greeks for Certain Popular Common Stocks
**TUCBW** the user views the current market condition, either from the market data area or alongside the strategy library.

**TUCEW** the greeks for the stock are displayed.

### 6.3 Calculate Greeks for a Strike Price
**TUCBW** the user is curious what the risk associated with posting an option at a certain strike price. They enter the strike price into the configurable strike price input.

**TUCEW** the system updates the greeks calculated with the new strike price.

---

## 7. Chart & Analytics

<img width="389" height="142" alt="chart-and-analyitcs drawio" src="https://github.com/user-attachments/assets/8080fb5e-2b07-4a96-a2c3-aca71dbc6a39" />

### 7.1 View Portfolio Performance Charts
**TUCBW** the logged-in user navigates to their account or portfolio dashboard and clicks on the "Charts," "Analytics," or "Performance" section.

**TUCEW** multiple interactive charts are displayed showing portfolio performance over time, including a Net Asset Value (NAV) chart showing total portfolio value progression, a holdings composition chart (pie or bar) showing allocation across assets, a performance attribution chart showing contribution by symbol, and a historical balance chart. The user can select different time periods (1 day, 1 week, 1 month, 1 year, custom range) and the charts update accordingly. Datapoints are sampled for efficient rendering and requested via custom or predefined interval parameters.

---