# AutoFlow — Wireframes

- **System Name:** AutoFlow Trade Simulator
- **Team:** CDT
- **Client/Project Context:** EPI-USE | COS 301 Capstone 2026  

---

## Document Overview

This document provides a detailed layout and behavioral specification for the **AutoFlow Trade Simulator** user interface. It outlines component placements, interactive elements, validation rules, and system navigation flows across all primary screens.

---

## 1. Wireframe Specifications

---

### 1.1 Public Splash Page

<img width="1195" height="1857" alt="Splash" src="https://github.com/user-attachments/assets/f7283567-4987-48e4-986d-367bfa096eaf" />

#### Component Placement
* **Top Navigation Bar:** Positioned at the top of the screen. Features the AutoFlow monogram and wordmark on the far left, navigation anchors (*Features*, *Markets*, *Learning Hub*, *Pricing*) in the center, and dual CTA buttons (*Log In*, *Get Started*) on the far right.
* **Hero Section:** Positioned immediately below the navbar. Contains a prominent headline ("Master the markets with Confidence"), a concise value proposition subheading, and dual primary CTA buttons (*Start Trading Free*, *View Interactive Demo*).
* **Platform Feature Grid:** A 6-card grid below the hero section highlighting key system capabilities (Real-Time Data, Backtesting, Risk Analytics, Strategy Automation, Portfolio Tracking, Community Insights).
* **Platform Statistics Banner:** A high-contrast metric band displaying quantitative achievements (*50K+ Active Traders*, *20+ Global Markets*, *10+ Technical Indicators*, *98% Simulation Accuracy*).
* **Call-to-Action (CTA) Footer Banner:** A full-width highlighted card featuring a secondary registration push ("Ready to Start Your Trading Journey?") with a direct "Create Free Account" button.
* **Footer:** Contains system copyright notices, privacy policy links, API documentation links, and social channels.

#### User Interaction Points
* **"Get Started" / "Start Trading Free" Buttons:** Redirect to the Registration screen.
* **"Log In" Button:** Redirects to the Login screen.
* **"View Interactive Demo" Button:** Scrolls smooth-frame to an embedded interactive preview module.
* **Feature Cards:** Hovering elevates card surfaces and highlights border strokes in Trading Emerald (`#3dbf79`).

#### Technical Annotations
* Page uses responsive breakpoint grid rules (12-column down to single-column mobile view).
* All images and graphics utilize lazy-loading with skeleton loader states during slow connections.

---

### 1.2 Authentication: Login Page

<img width="1195" height="826" alt="Log in" src="https://github.com/user-attachments/assets/3388e118-318e-4217-9d54-993669212280" />

#### Component Placement
* **Layout:** Centered card interface set against the dark canvas background.
* **Header:** AutoFlow monogram mark centered above the title "Welcome back".
* **Form Layout:** Vertically stacked form elements:
  1. Email label and text input field.
  2. Password label and masked input field.
  3. Row with "Remember Me" checkbox on the left and "Forgot Password?" link on the right.
  4. Primary "Log In" button spanning full form width.
* **Footer Redirect:** Divider bar followed by a secondary "Create an account" hyperlink.

#### User Interaction Points
* **Email Input Field:** Text entry with real-time email format validation.
* **Password Input Field:** Masked character entry with a toggleable eye icon to show/hide text.
* **Remember Me Checkbox:** Persists user authentication tokens locally across browser restarts.
* **Forgot Password Link:** Redirects to the password recovery workflow.
* **Log In Button (Primary):** Validates credentials against the auth API and routes to the main Portfolio Dashboard.
* **Sign Up Link:** Navigates to the Registration screen.

#### Technical Annotations
* The "Log In" button remains disabled until valid syntax is detected in both input fields.
* Authentication failures display an inline, non-specific error banner (*"Invalid email or password"*) to prevent user enumeration attacks.
* Form supports standard keyboard submission (`Enter` key trigger).

---

### 1.3 Authentication: Registration Page

<img width="1195" height="826" alt="AutoFlow-Register" src="https://github.com/user-attachments/assets/376103b1-2783-464c-8d99-3a397b7827be" />

#### Component Placement
* **Layout:** Centered dark card mirroring the Login screen layout for brand continuity.
* **Header:** AutoFlow mark with headline "Create your account".
* **Form Layout:** Vertically stacked form elements:
  1. Full Name input field.
  2. Email Address input field.
  3. Password input field (with dynamic strength meter).
  4. Confirm Password input field.
  5. Terms of Service & Privacy Policy acceptance checkbox.
  6. Primary "Create Account" button.
* **Footer Redirect:** "Already have an account? Log In" hyperlink.

#### User Interaction Points
* **Full Name & Email Inputs:** Form field entry with client-side validation on blur.
* **Password Field:** Evaluates complexity live (length, symbols, numbers) and updates the strength bar indicator.
* **Confirm Password Field:** Validates match against the primary password field in real time.
* **Terms Checkbox:** Explicit toggle required to enable registration.
* **Create Account Button:** Submits registration request and sends a verification email.

#### Technical Annotations
* Inline error messages appear instantly under any field failing validation rules (e.g., *"Passwords do not match"*).
* Upon successful account creation, the user receives a success toast notification and is automatically redirected to the Login page.

---

### 1.4 Dashboard

<img width="1194" height="826" alt="Dashboard" src="https://github.com/user-attachments/assets/81ad479e-4b77-4076-be43-6b2092257e28" />

#### Component Placement
* **Sidebar Navigation (Fixed Left):** Houses the AutoFlow logo lockup at the top, primary section tabs (*Dashboard*, *Markets*, *Trade Terminal*, *Flow AI*, *Learning Hub*, *Settings*) in the middle, and user profile avatar/status at the bottom.
* **Header Bar (Top):** Displays overall account equity balance (`$17,890.00`), daily P&L summary badge (`+$342.10 / +1.95%`), buying power, and a quick trade button.
* **Portfolio Valuation Chart (Top Main):** Large interactive line/area chart tracking account value over configurable timeframes (1D, 1W, 1M, 1Y, ALL).
* **Holdings & Asset Summary Grid (Bottom Main):** Split layout featuring an active positions table on the left (Symbol, Shares, Avg Price, Current Price, P&L) and a quick market watch list on the right.

#### User Interaction Points
* **Sidebar Menu Items:** Switch primary application views without requiring full page reloads.
* **Timeframe Selector Pills (1D, 1W, 1M, etc.):** Re-renders the valuation chart dataset dynamically.
* **Holdings Table Rows:** Clicking any row highlights that ticker and provides direct shortcut actions (*Buy More*, *Sell/Close*).
* **Profile Footer:** Clicking opens user preferences and log-out toggles.

#### Technical Annotations
* Tickers, monetary values, and quantities are rendered using `JetBrains Mono` for numeric alignment.
* Real-time WebSocket connection dynamically updates asset values; positive gains flash subtle green highlights, losses flash subtle red highlights.

---

### 1.5 Asset Detail & Market Trade Form

<img width="1194" height="948" alt="Market" src="https://github.com/user-attachments/assets/d407424d-4b6f-4f11-8692-61e7dd42b178" />

#### Component Placement
* **Left Panel (Market Search & Watchlist):** Search bar for ticker symbols (`AAPL`, `TSLA`, `MSFT`) and a list of tracked assets with live mini-sparkline charts.
* **Center Panel (Interactive Chart & Depth):** Dominates the view with a candlestick/line price chart, volume histogram, timeframe controls, and technical indicator overlays (MA, RSI, MACD).
* **Right Panel (Order Execution Card):**
  * Ticker header with current market price (`$178.50`).
  * Order Direction Tabs (*Buy / Long* vs *Sell / Short*).
  * Order Type Selectors (*Market*, *Limit*, *Stop-Loss*).
  * Amount / Quantity input with percentage preset pills (25%, 50%, 75%, 100% of available capital).
  * Estimated transaction cost & margin requirements summary.
  * Primary Execution Button (*Execute Buy Order* / *Execute Sell Order*).

#### User Interaction Points
* **Ticker Search Input:** Filters global assets in real time as the user types.
* **Buy/Sell Tabs:** Toggles button styling between Emerald Green (Buy) and Crimson Red (Sell).
* **Percentage Preset Pills:** Automatically calculates target share quantities based on current available paper capital.
* **Execute Order Button:** Opens an order confirmation modal prior to committing the paper trade.

#### Technical Annotations
* Input validation prevents submission if requested order cost exceeds available paper capital or if input quantity is $\le 0$.
* Limits and Stop-Loss prices validate against current asset price (e.g., Limit Buy price must be below current market price).

---

### 1.6 AI Assistant

<img width="1194" height="2305" alt="AI Chat Window" src="https://github.com/user-attachments/assets/094b38c4-293f-4755-b816-4513eb8eea65" />

#### Component Placement
* **Sidebar Navigation:** Retained on the left for consistent system context.
* **Main Chat Interface:**
  * Top bar displaying system status ("Flow AI Strategy Engine — Active") and model parameters.
  * Scrollable conversational transcript area displaying backtest reports, risk assessments, and code generation cards.
  * Prompts suggestion bar above the input zone featuring one-click query chips (*"Analyze my portfolio risk"*, *"Backtest MACD on AAPL"*, *"Suggest hedging options"*).
  * Bottom fixed query input bar with text field, attachment button, and send action button.

#### User Interaction Points
* **Query Chips:** Clicking populates and automatically submits standard backtest/analysis commands to the assistant.
* **Text Input Area:** Multi-line expansion field supporting rich text and keyboard execution (`Shift + Enter` for new line, `Enter` to send).
* **Interactive Response Cards:** AI-generated strategy cards include embedded "Apply to Portfolio" or "Run Backtest" action buttons.

#### Technical Annotations
* Responses stream live via Server-Sent Events (SSE) with typing loading indicators.
* Code/Strategy blocks rendered within chat responses feature a one-click "Copy Code" action button.

---

### 1.7 Learning Hub

---

#### 1.7.1 Learning Hub's Strategies Tab

<img width="1194" height="1034" alt="Learning Page Strategies" src="https://github.com/user-attachments/assets/eb8f14c3-9350-492d-a640-ecebe1e3a89c" />

##### Component Placement
* **Header & Subnavigation:** Top area displays the page title ("Learning Center") alongside a descriptive subtitle ("Master strategies, understand the Greeks, and replay real market history"). Positioned directly below is the primary subnavigation tab bar (*Strategies*, *Options Greeks*, *Historical Events*).
* **Difficulty Filter Bar:** Located below the tab bar, featuring filter pills (*All*, *Beginner*, *Intermediate*, *Advanced*) on the left and a total strategy counter ("6 strategies") on the right.
* **Strategy Cards Grid:** A vertically stacked list of strategy cards displaying:
  * Difficulty level badge (*Beginner*, *Intermediate*, *Advanced*) and category tag (*Investing*, *Options*, *Technical*, *Quantitative*).
  * Strategy Title (e.g., *Dollar-Cost Averaging*, *Covered Call*, *Iron Condor*, *Momentum Trading*, *Pairs Trading*, *Protective Put*).
  * Concise summary description explaining core mechanics, target market conditions, and risk profiles.

##### User Interaction Points
* **Tab Switcher:** Switches between *Strategies*, *Options Greeks*, and *Historical Events* views without causing a full page refresh.
* **Filter Pills:** Clicking a difficulty pill filters the card list dynamically (e.g., selecting *Beginner* hides intermediate and advanced strategies).
* **Strategy Cards:** Hovering highlights card borders; clicking a card opens an expanded modal with detailed trading setup rules, equations, and interactive visual examples.

##### Technical Annotations
* Strategy cards use client-side array filtering based on active filter state tags.
* Badge colors map dynamically to difficulty levels (Emerald green for *Beginner*, Amber for *Intermediate*, Purple/Violet for *Advanced*).

---

#### 1.7.2 Learning Hub's Greeks Tab

<img width="1195" height="826" alt="Learning Page Greeks" src="https://github.com/user-attachments/assets/723a1964-3a73-4205-ad0a-be1339b80852" />

##### Component Placement
* **Header Bar:** Retains the top Learning Center header and active tab indicator on *Options Greeks*.
* **Section Title & Subtext:** Title ("Options Greeks Reference") with an interaction hint ("Click any row to expand with charts and examples").
* **Greeks Reference Data Table:** A structured 6-column matrix detailing key options sensitivity parameters:
  * **GREEK:** Symbol and name ($\Delta$ Delta, $\Gamma$ Gamma, $\Theta$ Theta, $\nu$ Vega, $\rho$ Rho).
  * **RANGE:** Valid numerical bounds (e.g., $0 \to 1$ for Calls, $-1 \to 0$ for Puts).
  * **ATM BEHAVIOUR:** Sensitivity behavior at-the-money (e.g., Decay fastest ATM).
  * **WHAT IT MEASURES:** Concise mathematical definition of price change per unit shift.
  * **LONG OPTIONS:** Profit conditions and risk profiles for long positions (highlighted in Green text).
  * **SHORT OPTIONS:** Risk factors, obligations, and yield conditions for short positions (highlighted in Amber text).

##### User Interaction Points
* **Table Row Click:** Clicking any Greek row expands an inline panel displaying real-time parameter charts and sensitivity calculators.
* **Hover Rows:** Table rows exhibit subtle background highlights on cursor hover to ensure visual readability.

##### Technical Annotations
* Standard options pricing Greek math definitions use rendering for Greek symbols ($\Delta, \Gamma, \Theta, \nu, \rho$).
* Text colors within table cells enforce fixed contrast ratios against the dark background (`#3dbf79` green for long options; `#d97706` amber for short option risks).

---

#### 1.7.3 Historical Events

##### 1.7.3.1 Learning Hub's Historical Events Tab

<img width="1194" height="920" alt="AutoFlow-LearningPage-HistoricalEvents" src="https://github.com/user-attachments/assets/d00405e3-bbbd-44a2-81dd-827381e8d6b0" />

##### Component Placement
* **Instructional Banner:** Top notification container explaining event simulation mechanics ("Replay real market history — Each event replays real market data one day at a time...").
* **Scenario Card Grid:** A two-column responsive grid featuring historical market scenarios:
  * **COVID-19 Market Crash** (`SPY` — Broad Market, Feb – Aug 2020)
  * **NVIDIA AI Surge** (`NVDA` — Semiconductors, Jan – Jul 2023)
  * **SVB Banking Crisis** (`KRE` — Banking, Jan – Jul 2023)
  * **GameStop Short Squeeze** (`GME` — Retail, Sep 2020 – Mar 2021)
  * **Dot-com Bubble Peak** (`QQQ` — Technology, Jan – Jul 2000)
* **Card Anatomy:** Each scenario card displays ticker badge, market sector tag, title, historical date range, scenario summary, and a blue direct action link ("Start simulation >").

##### User Interaction Points
* **"Start simulation >" Link:** Launches the interactive day-by-day replay engine (**1.7.3.2**) loaded with the scenario's historical price dataset.

##### Technical Annotations
* Scenario grid utilizes CSS grid layout (2 columns on desktop, 1 column on mobile viewports).
* Scenario cards fetch bound timestamp intervals ($t_{\text{start}}$ to $t_{\text{end}}$) from historical market data endpoints.

---

##### 1.7.3.2 Learning Hub's Historical Events Simulator

<img width="1195" height="826" alt="AutoFlow-LearningPage-EventSim" src="https://github.com/user-attachments/assets/a95adb57-bf28-4788-8a3a-62db8f1ffe54" />

##### Component Placement
* **Control & Navigation Header:**
  * Top left: Navigation anchor ("← Back"), active ticker and title badge (`NVDA NVIDIA AI Surge`), and difficulty badge (`Medium`).
  * Top right: Playback speed controls (`1x`, `2x`, `4x`), Pause/Play toggle button, and Step-Forward control.
* **Main Interactive Chart (Left Panel):**
  * Top bar displaying current simulated date (`Jan 30`), asset price (`R178.47`), and percentage return relative to scenario start (`+24.8%`).
  * Smooth line chart displaying historical price action up to the current simulated day with dynamic buy/sell markers overlaid on price points.
  * Bottom progress bar displaying current timeline progression (`Day 20 of 130`) and date range bounds (`Jan – Jul 2023`).
* **Simulation Management Panel (Right Panel):**
  * **Portfolio Summary Card:** Real-time track of available cash (`R10,000.00`), shares held (`0 sh`), current market value (`R0.00`), total equity value (`R10,000.00`), and net P&L (`+R0 (+0.0%)`).
  * **Order Execution Card:** Current execution price display (`TRADE AT R178.47`), quantity input selector, transaction cost calculation, and primary action buttons (**BUY** / **SELL**).
  * **Order History Card:** Bottom log recording executed trades during the simulation session.

##### User Interaction Points
* **Playback Speed Selectors (`1x`, `2x`, `4x`):** Adjusts ticker progression interval frequency.
* **Pause / Play Button:** Pauses or resumes auto-advancing time steps.
* **Buy / Sell Action Buttons:** Executes paper trades at the currently displayed simulated day price, instantly updating the portfolio summary card.
* **"← Back" Button:** Exits the active simulation and returns to the Historical Events tab.

##### Technical Annotations
* Simulation engine uses an asynchronous step timer that increments day index $t \to t+1$ based on selected playback speed.
* Portfolio equity calculations update deterministically using historical closing prices for day $t$.

---

### 1.8 Help Page (Tutorials and FAQ)

<img width="1194" height="2039" alt="AutoFlow-Help" src="https://github.com/user-attachments/assets/f1757898-5669-4c4c-b552-ff89c37f5e42" />

#### Component Placement
* **Top Navigation Bar:** Persistent global header featuring AutoFlow logo, primary view navigation tabs (*Dashboard*, *Portfolio*, *Markets*, *AI Assistant*, *Learning*, *Help*), account switcher dropdown (`AutoFlow Account R847 320,50`), "+ Add account" CTA button, and "Log out" button.
* **Help Center Header:** Displays title ("Help Center") alongside page description ("Tutorials and frequently asked questions").
* **Tutorial Section:**
  * Centered section header ("Tutorial").
  * Sequentially numbered step cards (e.g., "1. How to create an account", "2. Choose a currency and set a starting amount").
  * Each card contains clear instructional copy and embedded UI wireframe previews highlighting relevant navigation elements (e.g., highlighting "+ Add account" button or currency balance cards).
* **FAQ Section:**
  * Centered section header ("FAQ").
  * Stacked list of accordion components displaying common user questions in bold and concise explanatory answers underneath:
    1. *Is my money real?* (Explains paper trading nature of simulator funds).
    2. *How do I make more money?* (Guides user on asset performance or creating new accounts).
    3. *What is stop loss?* (Defines automated stop-loss order risk mitigation).
    4. *Is the data real?* (Confirms real-time and historical market data integration).

#### User Interaction Points
* **Navigation Links:** Header tabs redirect users across primary application modules.
* **"+ Add account" Button:** Direct action in navbar allowing users to immediately execute account creation steps described in the tutorial.
* **FAQ Accordion Items:** Clicking on any question header expands or collapses the corresponding answer text.

#### Technical Annotations
* FAQ item headers utilize accessible ARIA attributes (`aria-expanded="true/false"`, `aria-controls`).
* Tutorial screenshots feature UI wireframe overlays matching system layout structure for visual alignment.

---

## 2. System Navigation Flow

The diagrams and sequence summaries below outline user navigation paths across the AutoFlow application.

### 2.1 Authentication & Onboarding Flow

<img width="1258" height="1032" alt="Auth navigation flow downsize" src="https://github.com/user-attachments/assets/8ed6396c-4b46-4668-812c-3dd98d56be0e" />

1. **Entry:** Visitors arrive at the **Splash Page**. Clicking "Log In" leads to the **Login Page**; clicking "Get Started" leads to the **Registration Page**.
2. **Registration:** Users complete form validation. Upon successful registration, they receive a confirmation toast and are routed to the **Dashboard Page**.
3. **Authentication:** Entering valid credentials authenticates the session and routes the user directly to the **Portfolio Dashboard**.

---

2.2 Learning Page Navigation Flow

<img width="979" height="500" alt="Learning Navigation Flow downsized again" src="https://github.com/user-attachments/assets/1737c14d-5c2b-4dcc-a110-4a9cfb892f38" />

1. **Entry Point:** Accessing the Learning Hub from the **Dashboard** (or top global navigation bar) lands the user directly on the **Strategies Tab** as the default landing view.
2. **Sub-Tab Navigation:** Users can freely toggle between the **Strategies Tab**, **Greeks Tab**, and **Historical Events Tab** in any direction using the top sub-navigation tab bar without triggering a full page reload.
3. **Simulation Lifecycle:** 
   * Launching a scenario from the **Historical Events Tab** opens the **Historical Events Simulator** interface with the selected historical timeline dataset.
   * Clicking the **"← Back"** button within the simulator exits the active replay mode and returns the user back to the **Historical Events Tab**.

---

2.3 Core Application Navigation Flow

<img width="1280" height="573" alt="Core App Navigation Flow downsize" src="https://github.com/user-attachments/assets/eff836f0-8785-489d-b84b-eb3717600bc9" />

1. **Entry Point:** Accessing the Learning Hub from the **Dashboard** (or top global navigation bar) lands the user directly on the **Strategies Tab** as the default landing view.
2. **Sub-Tab Navigation:** Users can freely toggle between the **Strategies Tab**, **Greeks Tab**, and **Historical Events Tab** in any direction using the top sub-navigation tab bar without triggering a full page reload.
3. **Simulation Lifecycle:** 
   * Launching a scenario from the **Historical Events Tab** opens the **Historical Events Simulator** interface with the selected historical timeline dataset.
   * Clicking the **"← Back"** button within the simulator exits the active replay mode and returns the user back to the **Historical Events Tab**.