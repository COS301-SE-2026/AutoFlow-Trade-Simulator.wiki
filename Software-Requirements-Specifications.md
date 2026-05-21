## **4.1 Requirements Specifications**

#### 4.1.1 Introduction
#### 4.1.1 Introduction

AutoFlow Trade Simulator is a safe, realistic sandbox for students, instructors, researchers, and developers to practice portfolio management, simulated trading, and reporting without financial risk. The system covers user authentication, portfolios, international accounts, transactions, periodic reports, market-data integration, and a Next.js frontend backed by a FastAPI REST API.

Primary goals:

- Support repeatable trade and holdings simulation.
- Generate clear daily and weekly performance reports.
- Provide secure per-user isolation across all data.
- Allow mock or live market-data adapters where permitted.

Primary user:

- Trader: a student or individual learner who creates portfolios, places trades, and reviews holdings and reports.

Key constraints:

- Price and market-data updates must respect provider caching and rate limits.
- Free-tier hosting may impose memory and cold-start limits.
- Any AI features must rely on local or on-premise models.

#### 4.1.2 Domain Model (UML)

Refer to the UML class diagram below. Key elements implemented in `backend/app/models` include:

- `User`: identity and credentials.
- `Portfolio`: owned by `User`; contains `InternationalAccount` entries and a cash balance.
- `InternationalAccount`: currency-denominated account linked to a `Portfolio`.
- `Currency`: code and name for denominations.
- `Asset` / `StockAsset`: tradable instruments; `StockAsset` specializes `Asset`.
- `Transaction`: trade records (direction, quantity, price, timestamp) associated with an `InternationalAccount`.
- `Report`: metadata record for generated reports (`user_id`, `period`, `generated_at`).
- `ReportSection`: one row per ticker in a `Report` holding open/close/high/low/pct_change metrics.

Enumerations:

- `Direction`: BUY / SELL.
- `Period`: daily / weekly.

### Domain Model Diagram

<img width="830" height="1315" alt="DomainModel" src="https://github.com/user-attachments/assets/e4b5df76-9e44-49c7-876e-d03d184ea447" />

***

## **4.2 Design Specifications**

### **4.2.1 Brand Style:**

#### **Color Palette:**
A defined set of primary, secondary, and accent colours, including their
HEX or RGB values. These colours should be selected with accessibility in mind, ensuring
sufficient contrast for readability

In terms of accessibility, We should try to not rely solely on red/green differentiation. Patters, icons and text labls can be used to help with differentiation instead.
Orange and seafoam (or teal) are both distict enough from the other colors to be considered the best colors to be used alongside the navy blue primary color.

- Primary colors:
    - #262262 - rgb(38, 34, 98) -> (Navy Blue)
    - #414042 - rgb(65, 64, 66) -> (Grey)
- Secondary colors:
    - #6950a1 - rgb(105, 80, 161) -> (Purple)
    - #1c75bc - rgb(28, 117, 188) -> (Blue)
    - #00a79d - rgb(0, 167, 157) -> (Seafoam)
    - #009444 - rgb(0, 148, 68) -> (Green)
    - #8dc63f - rgb(141, 198, 63) -> (Green Light)
    - #fff200 - rgb(255, 242, 0) -> (Yellow)
    - #f7941d - rgb(247, 148, 29) -> (Orange)
    - #ed1c24 - rgb(237, 28, 36) -> (Red)

#### **Typography:**
Standardised font families, sizes, and weights for headings, body text, and
other UI elements. This ensures readability and a clear visual hierarchy.
- **Font Families:**
  - **apple-system, BlinkMacSystemFont**: This is the apple family of fonts, native on iOS, meaning faster loading and familiarity for iOS users.
  - **Segoe UI and Roboto:** these are our cross-platform fallbacks, font families of Windows and Android respectively. 
  - There are a few different native font families for Linux Distros, so we have some of those covered for extra fallback.
  - **sans-serif:** clean and modern font style, the final fallback still having high legibility for financial data.
- **Sizes, weights:**

| Text | Size | Weight |
|---|:------:|:-------:|
|h1|clamp(2.4rem, 5vw, 4.8rem)|Default|
|eyebrow|12px|700|
|body/lead|1.05rem|Default|


#### **Logo and Inconography:**
Still in progress. will be at least 44x44px for accessibility.

#### **Design Principles:**
- **Dark First:** The interface is designed with for dark environments. Because of the nature of 
- **Glassmorphism:** Key UI surfaces use a blurry, semi-transparent background, providing visual contrast that isn't harsh, and creates depth. This is done using backdrop-filter: blur(12px).
- **Accessibility over aesthetics:** Color choices have guidelines that will help developers create and choose colors that are colorblind-accessible. 
In addition to that, UI statuses and such should be accompanied by intuitive icons instead of solely depending on color.
- **Responsiveness:** Layout uses a check of <= 720px, which is when it collapses the grid into a column.
- **Consistency:** Shared component classes (.card, .button, .badge, .status) ensures a consistent and uniform border-radius, spacing and usage of color accross all views

#### **UI Componenent Styling:**

#### **Accessibility:**
Guidelines are in place for the usage of colors to accomodate colorblind users. Additionally we will be using icons and patterns to indicate statuses instead of depending solely on colors. For example, instead of the 'traditional' red/green.

### **4.2.2 Wireframes**

#### **Screen Layouts:**

#### **Navigation Flow:**

#### **Component Placement:**

#### **User Interaction Points:**

#### **Annotations:**

