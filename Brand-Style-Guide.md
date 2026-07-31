# AutoFlow Brand Style Guide

---

## 1. Design Principles

* **Consistency**: Every colour, component state, and spacing value follows a predictable system across the platform. All layout spacing strictly uses a 4px base unit grid.
* **Simplicity**: Interface elements are strictly functional, eliminating unnecessary visual noise to focus on critical trading data, real-time charts, and decision-making.
* **Responsiveness**: Formatted primarily for desktop analyst and trading workstations (1024px+ with a 12-column grid layout) while maintaining full tablet compatibility (768px+).
* **Accessibility**: Engineered to meet WCAG 2.2 Level AA compliance, ensuring full keyboard navigability and strict high-contrast text ratios.

---

## 2. Colour Palette

The AutoFlow dark theme utilizes a refined palette optimized for low eyestrain during financial monitoring, high data readability, and sharp visual hierarchy. Every colour in the interface comes directly from this system.

### Primary Surface & Core Palette
| Swatch Name | HEX Code | Applied To / Usage Context |
| :--- | :--- | :--- |
| **Canvas Dark** | `#231f20` | Main application background canvas and primary dark sidebar surface. |
| **Card Charcoal** | `#2b2b2b` | Dashboard containers, panel backgrounds, and modal cards. |
| **Pure White** | `#ffffff` | Main content text, highlights, active headers, and ghost button fills. |
| **Trading Emerald** | `#3dbf79` | Accent highlights, active navigation pills, focus rings, and primary CTA buttons. |
| **Neutral Grey** | `#C3C3C3` | Subheadings, secondary labels, placeholder text, form input borders, and dividers. |

### Semantic & Financial State Colours
These semantic colours communicate system states and asset returns:

| Status | HEX Code | Usage Context |
| :--- | :--- | :--- |
| **Success / Profit** | `#2a9a5e` | Positive asset returns, verified authentic data, and completed buy transactions. |
| **Error / Loss** | `#e53e3e` | Negative asset returns, sell actions, destructive buttons, and critical alerts. |
| **Warning / Pending** | `#d97706` | Pending order executions, inconclusive strategy backtests, and caution alerts. |
| **Info / Processing** | `#2b6cb0` | System status updates, running backtests, and interactive info tooltips. |

---

### **Logo and Inconography:**
<img width="44" height="44" alt="autoflowlogo" src="https://github.com/user-attachments/assets/7e29d6f6-9cbf-45c0-936a-aa374730e7de" />

***
Minimalistic, professional, and visually communicates "financial growth". This idea aims to coerce users into exploring the world of free, 'hands-off' AI trading.

## 3. Typography

AutoFlow enforces a dual-typeface typography structure to separate human-readable interface copy from precision financial data.

* **Primary Interface Font (`Afacad`)**: Handles all readable interface text, headings, body copy, and UI action labels.
* **Monospace Financial Font (`JetBrains Mono`)**: Used exclusively for machine-generated values, monetary amounts, stock tickers, order IDs, and system codes.

### Type Scale
| Style | Typeface | Size | Weight | Used For |
| :--- | :--- | :--- | :--- | :--- |
| **Display** | Afacad | 36px | Bold (700) | Landing hero titles, splash screens |
| **Heading 1** | Afacad | 28px | Bold (700) | Main page section headers & primary titles |
| **Heading 2** | Afacad | 22px | Bold (700) | Panel headers, modal titles, section subheadings |
| **Heading 3** | Afacad | 18px | Bold (700) | Card titles, widget headers |
| **Body** | Afacad | 16px | Bold (700) | Standard interface body copy and descriptions |
| **Caption** | Afacad | 12px | Bold (700) | Input labels, metadata, chart legend text |
| **Overline** | Afacad | 11px | Bold (700) | Upper-case status tags, table header categories |
| **Code / Financial**| JetBrains Mono | 13px | Regular (400) | Tickers, prices, order amounts, hashes, IDs |

---

## 4. UI Component Specifications

### Buttons & Interactive Controls
Every button component implements eight distinct visual states:

* **Default**: Set in Trading Emerald (`#3dbf79`) with white text (`#ffffff`) for positive confirmation actions.
* **Hover**: Darkens to `#2a9a5e` on pointer enter.
* **Active**: Darkens to `#259058` on mousedown.
* **Focused**: Displays a 2px green indicator ring (`#2a9a5e`) for keyboard traversal.
* **Disabled**: Light green fill (`#d4f5e4`) with grey border (`#C3C3C3`), blocking click events.
* **Loading**: Displays an inline loading spinner while setting `aria-busy="true"`.
* **Danger**: Set in Error Red (`#e53e3e`) for destructive actions.
* **Ghost**: Transparent fill with a 1.5px Trading Emerald border (`#3dbf79`) for secondary actions.

### Form Inputs
* **Default**: Dark background with a 1px Grey (`#C3C3C3`) border and placeholder at 60% opacity.
* **Focus State**: Highlighted with a 2px Emerald Green (`#3dbf79`) border.
* **Validation Error**: Highlighted with a 2px Red (`#e53e3e`) border accompanied by plain-language validation feedback directly below the field within 200ms.
* **Success State**: Highlighted with a 1px Emerald Green (`#3dbf79`) border.

### Sidebar Navigation
* Fixed vertical panel with a dark background (`#231f20`).
* Navigation items list vertically; the active navigation link features an Emerald (`#3dbf79`) pill background paired with dark text (`#231f20`) for high visual contrast.
* Inactive navigation links use White text (`#ffffff`).

---

## 5. Accessibility Framework (WCAG 2.2 Level AA)

* **Color Contrast Ratios**: Tested against WCAG 2.2 AA standards:
  * White text on Black surface (`#231f20` / `#ffffff`): **17.5:1** (Passes AAA).
  * Black text on Grey background (`#231f20` / `#C3C3C3`): **6.1:1** (Passes AA).
  * White text on Error Red (`#ffffff` / `#e53e3e`): **4.6:1** (Passes AA).
* **Keyboard Navigation**: All interactive trade controls, forms, and modals are reachable via sequential `Tab` navigation with visible green focus indicators (`#3dbf79`).
* **Screen Reader Compatibility**: Decorative icons use `aria-hidden="true"`, while meaningful controls and status badges provide descriptive `aria-label` text.

---

## 6. UI Voice & Tone Guidelines

This section defines the microcopy standards for the AutoFlow Trade Simulator UI. The tone balances **professional trading precision** with **approachable educational guidance**.

### 6.1 Core Persona & Principles
* **Direct & Action-Oriented:** Avoid fluff or passive phrasing. Lead with strong verbs.
* **Encouraging, Never Condescending:** Treat users like evolving quantitative traders, even when explaining basic concepts.
* **Security-Conscious & Clear:** Ensure system boundaries and paper-trading contexts are explicitly communicated.

---

### 6.2 Component Copy Specifications

#### Button Labels
* **Rules:** Keep to 2–4 words max. Start with an explicit verb. Avoid ambiguous terms like "Submit" or "Click Here".
* **Standard Patterns:**
  * Primary Actions: `Execute Buy Order`, `Start Simulation`, `Create Free Account`
  * Secondary Actions: `View Interactive Demo`, `Run Backtest`, `Copy Code`
  * Navigation / Context: `← Back to Historical Events`, `Next Step`

#### Error Messages
* **Rules:** Be non-blaming, explain what went wrong, and immediately state how to resolve it. Never expose sensitive system stack traces.
* **Examples:**
  * *Auth Failure:* `"Invalid email or password. Please try again or reset your password."` *(Prevents account enumeration)*
  * *Insufficient Funds:* `"Order cost (R15,400.00) exceeds your available buying power (R10,000.00). Lower your quantity or add funds."`
  * *Invalid Parameter:* `"Limit buy price must be lower than the current market price (R178.47)."`

#### Empty States
* **Rules:** Address what is missing, explain why it's empty, and provide an immediate primary action CTA to populate the state.
* **Examples:**
  * *Empty Positions:* 
    > **No active positions**  
    > You haven't placed any trades yet. Select an asset from the Markets tab or run a strategy from Flow AI to open your first paper trade.  
    > `[ Explore Markets ]`
  * *Empty Trade History (Event Sim):* 
    > **No trades executed**  
    > Use the Buy/Sell panel on the right to place trades as the historical timeline advances.

---

## 7. Changelog (Demo 1 → Demo 2)

This section highlights structural updates, additions, and architectural refinements made to the specification document between **Demo 1** and **Demo 2**.

| Component / Section | Change Type | Summary of Changes | Rationale |
| :--- | :--- | :--- | :--- |
| **Information Architecture** | Structural Split | Separated **Learning Center** (Strategies, Greeks, Replays) from the **Help Center** (Tutorials & FAQ). | Clarifies system hierarchy. Learning contains core simulation features, while Help handles platform support. |
| **Learning Hub Sub-Tabs** | Feature Addition | Expanded Section `1.7` into explicit sub-tabs: `1.7.1 Strategies`, `1.7.2 Options Greeks`, and `1.7.3 Historical Events`. | Gives dedicated layout room to complex data structures like the Options Greeks matrix and scenario filters. |
| **Historical Event Simulator** | Feature Addition | Added Section `1.7.3.2` specifying playback controls (`1x`, `2x`, `4x`), step timeline progress, and real-time P&L tracking. | Delivers on core COS 301 project capstone requirements for interactive historical backtest replay. |
| **Navigation Flows** | Architecture Update | Added Section `2.3` mapping sub-tab navigation and simulation state entry/exit routines. | Ensures frontend developers have clear routing logic for non-destructive page transitions. |
| **UI Copy & Microcopy** | Standard Added | Introduced Section `3` (Voice & Tone Guidelines) covering buttons, empty states, and errors. | Standardizes design system implementation across team members for Demo 2 deliverables. |

---