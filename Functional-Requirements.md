# AutoFlow Trade Simulator

## Functional Requirements

### R1: Registration and Login

- **R1.1** The system shall allow users to register for an account.
   - R1.1.1 Users shall be able to register with a full name, email address, and password.
   - R1.1.2 The system shall store user passwords in hashed form.
   - R1.1.3 The system shall reject registration with an email address that is already in use.
   - R1.1.4 The system shall create a portfolio for the user upon successful registration.
- **R1.2** The system shall allow users to log into their account.
   - R1.2.1 Users shall be able to log in with their email address and password.
   - R1.2.2 The system shall issue a JWT access token on successful login.
   - R1.2.3 The system shall authenticate subsequent requests using the issued token.
- **R1.3** The system shall enforce authorisation on user-owned resources.
   - R1.3.1 The system shall reject unauthenticated requests to protected resources.
   - R1.3.2 The system shall allow users to access only accounts belonging to their own portfolio.
   - R1.3.3 The system shall allow users to access only their own simulations and reports.
- **R1.4** The system shall allow users to log out of their account.
   - R1.4.1 The system shall discard the user's session token on logout.

---

### R2: Portfolio and Account Management

- **R2.1** The system shall assign each user a portfolio.
   - R2.1.1 The system shall create a single portfolio per user, named after the user.
- **R2.2** The system shall allow users to manage international accounts within their portfolio.
   - R2.2.1 Users shall be able to create an account with a specified currency.
   - R2.2.2 Users shall be able to view a list of all their accounts.
   - R2.2.3 Users shall be able to view an individual account and its balance.
   - R2.2.4 Users shall be able to switch the account they are currently trading on.
- **R2.3** The system shall allow users to view their holdings.
   - R2.3.1 Users shall be able to view the net quantity held per asset for an account.
   - R2.3.2 Users shall be able to view the average cost of each holding.
   - R2.3.3 The system shall exclude fully closed positions from the holdings view.
- **R2.4** The system shall allow users to view the value of their portfolio.
   - R2.4.1 Users shall be able to view their available cash balance.
   - R2.4.2 Users shall be able to view the amount currently invested in holdings.
   - R2.4.3 Users shall be able to view the total value of the account.
- **R2.5** The system shall maintain balance integrity.
   - R2.5.1 The system shall update the account balance and persist the transaction as a single committed operation.
   - R2.5.2 The system shall derive holdings from the recorded transaction history.

---

### R3: Trading and Transactions

- **R3.1** The system shall allow users to submit trade requests.
   - R3.1.1 Users shall be able to submit a buy order for a chosen ticker and quantity.
   - R3.1.2 Users shall be able to submit a sell order for a chosen ticker and quantity.
   - R3.1.3 The system shall execute orders at the current market price of the asset.
- **R3.2** The system shall validate trade requests before execution.
   - R3.2.1 The system shall reject a trade against an account that does not exist.
   - R3.2.2 The system shall reject a trade against an account that does not belong to the requesting user.
   - R3.2.3 The system shall reject a trade for a ticker that does not exist.
   - R3.2.4 The system shall reject a buy order whose total cost exceeds the account balance.
   - R3.2.5 The system shall reject a sell order whose quantity exceeds the quantity currently held.
- **R3.3** The system shall record executed trades.
   - R3.3.1 The system shall persist each trade with its asset, direction, quantity, execution price, and execution time.
   - R3.3.2 The system shall return the updated cash balance and position quantity after a trade.
- **R3.4** The system shall allow users to view their trade history.
   - R3.4.1 Users shall be able to view all transactions recorded against an account.
   - R3.4.2 Users shall be able to view the ticker, direction, quantity, execution price, and execution time of each transaction.
   - R3.4.3 The system shall display transaction values in the currency of the account.

---

### R4: Market Data

- **R4.1** The system shall source market data from a configured provider.
   - R4.1.1 The system shall generate mock market data for development and testing environments.
   - R4.1.2 The system shall ingest real market data through a scheduled polling service.
- **R4.2** The system shall provide price history for an asset.
   - R4.2.1 Users shall be able to retrieve OHLCV (open, high, low, close, volume) data for a chosen ticker.
   - R4.2.2 Users shall be able to request price history over a predefined interval.
   - R4.2.3 Users shall be able to request price history over a custom date range with a chosen number of data points.
- **R4.3** The system shall provide summary data for an asset.
   - R4.3.1 Users shall be able to view the latest daily aggregate for a ticker.
   - R4.3.2 Users shall be able to view the current price of a ticker.
- **R4.4** The system shall provide a list of tradable assets.
   - R4.4.1 Users shall be able to view the assets available on the platform.

---

### R5: Real-Time Market Conditions

- **R5.1** The system shall display live market data to users.
   - R5.1.1 The system shall record real-time price ticks with a timestamp, price, and volume.
   - R5.1.2 Users shall be able to retrieve the recent tick series for a chosen ticker.
   - R5.1.3 The system shall refresh displayed prices without requiring a page reload.
- **R5.2** The system shall present market movement to users.
   - R5.2.1 Users shall be able to view the daily change and percentage change for an asset.
   - R5.2.2 Users shall be able to view the top moving assets on the market.
- **R5.3** The system shall display price charts.
   - R5.3.1 Users shall be able to view a price chart for a chosen asset.
   - R5.3.2 Users shall be able to change the interval of the chart.
   - R5.3.3 Users shall be able to view the open, high, low, close, and volume for a point on the chart.
- **R5.4** The system shall classify the prevailing market condition.
   - R5.4.1 The system shall classify the market as bullish, bearish, or ranging.
   - R5.4.2 The system shall derive the market condition from recent price history when no classification is stored.
   - R5.4.3 Users shall be able to view the current market condition.

---

### R6: Options and the Greeks

- **R6.1** The system shall provide educational content on the Greeks.
   - R6.1.1 Users shall be able to view an explanation of Delta, Gamma, Theta, Vega, and Rho.
   - R6.1.2 Users shall be able to view the typical value range of each Greek.
   - R6.1.3 Users shall be able to view what each Greek means for a long position and for a short position.
   - R6.1.4 Users shall be able to view a worked example for each Greek.
   - R6.1.5 Users shall be able to view a chart illustrating how each Greek behaves as the underlying price or time to expiry changes.
- **R6.2** The system shall calculate the Greeks.
   - R6.2.1 The system shall calculate Delta, Gamma, Theta, Vega, and Rho using the Black-Scholes model.
   - R6.2.2 The system shall calculate the Greeks from the underlying price, strike price, time to expiry, risk-free rate, and volatility.
   - R6.2.3 The system shall calculate the Greeks for both call and put options.
- **R6.3** The system shall display calculated Greeks to users.
   - R6.3.1 Users shall be able to view the latest Greek values for a chosen symbol.
   - R6.3.2 Users shall be able to view the historical price series for that symbol over a selected time period.

---

### R7: Historical Market Simulation

- **R7.1** The system shall allow users to start a historical simulation.
   - R7.1.1 Users shall be able to select the symbols included in the simulation.
   - R7.1.2 Users shall be able to select a start date and end date for the simulation.
   - R7.1.3 Users shall be able to set the starting balance for the simulation.
   - R7.1.4 Users shall be able to set an initial allocation per symbol.
   - R7.1.5 The system shall reject simulations that exceed the permitted number of symbols or date range.
- **R7.2** The system shall provide curated historical scenarios.
   - R7.2.1 Users shall be able to select from a set of predefined historical market events.
   - R7.2.2 Users shall be able to view the narrative and market context of a scenario before starting it.
- **R7.3** The system shall replay historical market data within a simulation.
   - R7.3.1 The system shall advance the simulation through historical daily data in chronological order.
   - R7.3.2 Users shall be able to play, pause, and step forward through the replay.
   - R7.3.3 The system shall reject any action timestamped outside the simulation date range.
- **R7.4** The system shall allow users to trade within a historical simulation.
   - R7.4.1 Users shall be able to record buy and sell actions at the current point in the replay.
   - R7.4.2 The system shall value each action using the historical price for that date.
   - R7.4.3 The system shall reject actions with a non-positive quantity.
   - R7.4.4 The system shall keep simulation balances and positions separate from live practice accounts.
   - R7.4.5 Users shall be able to view their simulated positions and net asset value as the replay progresses.
- **R7.5** The system shall summarise a completed simulation.
   - R7.5.1 The system shall report the final balance and percentage return for the simulation.
   - R7.5.2 The system shall report the maximum drawdown over the simulation.
   - R7.5.3 The system shall report the total number of trades placed.
   - R7.5.4 The system shall report the final value and return for each symbol traded.

---

### R8: Strategy Learning

- **R8.1** The system shall provide a library of trading strategies.
   - R8.1.1 Users shall be able to browse a catalogue of strategies.
   - R8.1.2 Users shall be able to view the name, category, and difficulty level of each strategy.
   - R8.1.3 Users shall be able to view a description of each strategy.
- **R8.2** The system shall allow users to view the detail of a strategy.
   - R8.2.1 Users shall be able to view the steps required to execute the strategy.
   - R8.2.2 Users shall be able to view the advantages of the strategy.
   - R8.2.3 Users shall be able to view the disadvantages and risks of the strategy.
- **R8.3** The system shall relate strategies to market conditions.
   - R8.3.1 Users shall be able to view the current market condition alongside the strategy library.
   - R8.3.2 Users shall be able to apply a strategy while trading a historical simulation.

---

### R9: Reporting

- **R9.1** The system shall generate performance reports for users.
   - R9.1.1 Users shall be able to trigger generation of a new report.
   - R9.1.2 The system shall generate reports over a daily or weekly period.
   - R9.1.3 The system shall build reports from historical OHLCV data.
- **R9.2** The system shall record the contents of each report as sections.
   - R9.2.1 Each report section shall record the ticker it covers.
   - R9.2.2 Each report section shall record the opening and closing price for the period.
   - R9.2.3 Each report section shall record the high and low price for the period.
   - R9.2.4 Each report section shall record the percentage change over the period.
- **R9.3** The system shall allow users to access their reports.
   - R9.3.1 Users shall be able to view their report history.
   - R9.3.2 Users shall be able to view the sections within a generated report.

---

### R10: User Guidance

- **R10.1** The system shall provide in-application guidance to users.
   - R10.1.1 Users shall be able to access a help page explaining the platform's features.
   - R10.1.2 Users shall be able to access the learning content from a central learning centre.
- **R10.2** The system shall guide unauthenticated users toward trading.
   - R10.2.1 The system shall prompt unauthenticated users to log in when they attempt to trade.
   - R10.2.2 The system shall allow unauthenticated users to view market data and charts.
