# Vision: FamilyTrade — Personal & Family Trading Platform

## Project Overview

**FamilyTrade** is a web-based trading platform designed for personal and family use. It provides a centralized dashboard for tracking investments, managing trades, and gaining actionable insights across multiple portfolios — all within a secure, mobile-friendly interface.

### Why Build This?

Commercial trading platforms are designed for professional traders or mass-market retail investors. They are either overly complex with features irrelevant to personal/family use, or too simplified to provide meaningful portfolio insights. FamilyTrade fills the gap: a private, self-hosted platform tailored for a family's specific trading needs — with full control over data, no subscription fees, and a UI designed for quick mobile access on the go.

### What Is It?

A Dockerized web application with a Spring Boot 4 backend (JDK 25), embedded React frontend, and PostgreSQL database. It supports multiple family member accounts, real-time portfolio views, trade logging, performance analytics, and AI-driven recommendations — all behind secure authentication.

---

## Goals & Objectives

| # | Goal | Measurable Outcome |
|---|------|--------------------|
| G1 | Centralized trade management | All family members can log, view, and manage trades from a single platform |
| G2 | Portfolio visibility | Real-time portfolio summaries with graphs, tables, and cards on a dashboard |
| G3 | Mobile-first usability | Fully responsive UI that works seamlessly on phones and tablets |
| G4 | Secure multi-user access | Each family member has their own authenticated account with role-based permissions |
| G5 | Self-hosted & private | Runs entirely in Docker with no external dependencies on third-party trading services for core functionality |
| G6 | Actionable insights | Recommendations, performance comparisons, and trend analysis to inform trading decisions |
| G7 | MVP delivery | A functional prototype prioritizing core features over exhaustive test coverage |

### Testing Philosophy

This is an MVP prototype. **Minimal testing only** — focus on working features, not comprehensive test coverage. Verification should be limited to confirming builds succeed and the application runs. Do not add unit tests, integration tests, or detailed validation checklists unless a feature involves complex logic where correctness is critical (e.g., FIFO cost basis calculations).

---

## Target Users

### Primary Users

- **Account Owner (Admin)** — The person who sets up and maintains the platform. Has full access to all portfolios, can manage user accounts, and configure system settings.
- **Family Members** — Individual users with their own login credentials. Each can manage their own portfolio, log trades, and view their personal dashboard. Cannot see other members' portfolios unless explicitly shared.

### Usage Patterns

- **Desktop (home)** — Full dashboard experience for detailed analysis, trade review, and portfolio management.
- **Mobile (on the go)** — Quick portfolio checks, trade logging, price alerts, and recommendation review. The primary mobile use case is monitoring positions and logging trades during market hours.

---

## Core Features

### 1. Authentication & User Management

- **Secure login** with username/password using Spring Security
- **User registration** controlled by the admin (no public sign-up — invitation-only for family members)
- **Role-based access control (RBAC):**
  - `ADMIN` — Full platform access, user management, system configuration
  - `MEMBER` — Personal portfolio management, trade logging, dashboard access
- **Session management** with JWT tokens for stateless API authentication
- **Password reset** flow via email or admin-initiated reset
- **Account lockout** after failed login attempts

**Reasoning:** A family platform must prevent unauthorized access. Invitation-only registration ensures only trusted family members can access the system. JWT-based auth enables clean mobile API access.

### 2. Dashboard

- **Portfolio summary cards** — Total value, daily gain/loss, percentage change, cash balance
- **Holdings table** — Sortable/filterable list of all current positions with ticker, shares, average cost, current price, gain/loss, and percentage change
- **Performance graph** — Interactive line chart showing portfolio value over time (1D, 1W, 1M, 3M, 6M, 1Y, All)
- **Asset allocation pie chart** — Breakdown by sector, asset type, or custom categories
- **Top movers cards** — Biggest gainers and losers in the portfolio today
- **Recent activity feed** — Last 10 trades with quick details
- **Market overview widget** — Key indices (S&P 500, NASDAQ, DOW) for context

**Reasoning:** The dashboard is the landing page and must provide an immediate, comprehensive snapshot of portfolio health. Cards and charts give quick visual insights; the table provides drill-down detail.

### 3. Trade Management

- **Log trades manually** — Buy, sell, dividend, split with fields: ticker, quantity, price, date, fees, notes
- **Trade history** — Full searchable/filterable history with sorting by date, ticker, type, and amount
- **Trade detail view** — Expanded view of a single trade with all metadata
- **Bulk import** — CSV upload for importing historical trades
- **Edit/delete trades** — Correct mistakes in trade records (with audit trail)

**Reasoning:** Manual trade logging is appropriate for an MVP. Broker API integration is complex and varies by provider — it's deferred to a future version.

### 4. Portfolio Management

- **Multiple portfolios** — Each user can have multiple portfolios (e.g., "Retirement", "Growth", "Kids' Fund")
- **Portfolio list view** — Cards showing each portfolio's name, total value, and daily change
- **Portfolio detail view** — Holdings table, performance graph, and trade history scoped to that portfolio
- **Cash tracking** — Track cash deposits, withdrawals, and available cash per portfolio
- **Cost basis calculation** — FIFO-based cost basis tracking for gain/loss reporting

**Reasoning:** Family members often have different investment goals. Multiple portfolios per user allows organizing investments by purpose without creating separate accounts.

### 5. Analytics & Insights

- **Performance metrics** — Total return, annualized return, Sharpe ratio, max drawdown
- **Comparison charts** — Compare portfolio performance against benchmarks (S&P 500, NASDAQ)
- **Sector exposure** — Bar/pie charts showing concentration by sector
- **Dividend tracker** — Table of dividend income received, projected annual dividend income
- **Gain/loss report** — Realized vs. unrealized gains, tax-lot level detail
- **Win/loss ratio** — Percentage of profitable trades vs. losing trades

**Reasoning:** Insights are what differentiate this from a simple spreadsheet. Visual analytics help identify patterns, concentration risks, and tax implications.

### 6. Recommendations & Alerts

- **Rebalancing suggestions** — When a sector exceeds a configurable threshold, suggest rebalancing
- **Concentration warnings** — Alert when a single position exceeds a percentage of the portfolio
- **Price alerts** — Set target prices for buy/sell notifications (in-app notifications)
- **Performance alerts** — Notify when daily portfolio change exceeds a threshold
- **Dividend calendar** — Upcoming ex-dividend and payment dates for current holdings

**Reasoning:** Proactive alerts and recommendations make the platform genuinely useful rather than just a record-keeping tool.

### 7. Watchlist

- **Create and manage watchlists** — Track tickers not yet in the portfolio
- **Watchlist cards** — Current price, daily change, 52-week range
- **Quick-trade action** — One-click to start a trade from a watchlist item
- **Notes per watchlist item** — Personal notes about why a stock is being watched

**Reasoning:** Watchlists are essential for tracking potential investments. Quick-trade integration reduces friction when deciding to act.

### 8. Market Data Integration

- **Real-time-ish quotes** — Delayed quotes (15–20 min) from a free market data API (e.g., Alpha Vantage, Finnhub, or Yahoo Finance unofficial API)
- **Historical prices** — End-of-day historical data for charts and performance calculations
- **Company info** — Basic company details (name, sector, market cap) displayed alongside holdings

**Reasoning:** Real-time data APIs are expensive. Delayed quotes are sufficient for a personal platform where trades are logged manually anyway.

### 9. Responsive Mobile UI

- **Mobile-first responsive design** — All views adapt to phone and tablet screen sizes
- **Bottom navigation bar** — Quick access to Dashboard, Portfolios, Trade, Watchlist, and Profile on mobile
- **Swipe gestures** — Swipe on trade history rows for quick edit/delete actions
- **Touch-optimized controls** — Large tap targets, appropriate spacing, no hover-dependent UI
- **Offline indicator** — Clear indication when network connectivity is lost

**Reasoning:** The user explicitly requires mobile access for on-the-go use. A responsive React app (not a separate mobile app) keeps the MVP scope manageable while delivering a native-like mobile experience.

---

## Technical Architecture

### Technology Stack

| Layer | Technology | Version | Reasoning |
|-------|-----------|---------|-----------|
| **Backend** | Spring Boot | 4.x | Mature, well-documented framework with excellent security, REST, and data access support |
| **Runtime** | JDK | 25 | As specified — latest JDK with modern language features (virtual threads, pattern matching, etc.) |
| **Frontend** | React | 19.x | Component-based UI ideal for dashboards with dynamic data. Embedded in the Spring Boot JAR as static resources |
| **UI Framework** | Material UI (MUI) | 6.x | Rich component library with built-in responsive design, charts-ready, mobile-friendly |
| **Charts** | Recharts or Nivo | Latest | React-native charting for line graphs, pie charts, bar charts |
| **Database** | PostgreSQL | 17.x | As specified — robust relational database for transactional trade data |
| **ORM** | Spring Data JPA / Hibernate | Latest | Standard JPA for entity management and repository pattern |
| **Security** | Spring Security | 7.x | JWT-based stateless authentication, RBAC, CSRF protection |
| **Containerization** | Docker / Docker Compose | Latest | As specified — single `docker compose up` to run the entire stack |
| **Build** | Maven | 3.9+ | Standard Java build tool, frontend-maven-plugin to build React within the Maven lifecycle |

### Architecture Diagram

```
┌─────────────────────────────────────────────────────────┐
│                    Docker Compose                       │
│                                                         │
│  ┌──────────────────────────────┐  ┌─────────────────-┐ │
│  │      Spring Boot App         │  │   PostgreSQL     │ │
│  │  ┌────────────────────────┐  │  │                  │ │
│  │  │   React Frontend       │  │  │  - Trade data    │ │
│  │  │   (Static Resources)   │  │  │  - User accounts │ │
│  │  │   /static/**           │  │  │  - Portfolios    │ │
│  │  └────────────────────────┘  │  │  - Watchlists    │ │
│  │  ┌────────────────────────┐  │  │                  │ │
│  │  │   REST API (/api/**)   │  │  │                  │ │
│  │  │   - Auth endpoints     │──┼──│                  │ │
│  │  │   - Trade endpoints    │  │  │                  │ │
│  │  │   - Portfolio endpoints│  │  │                  │ │
│  │  │   - Market data proxy  │  │  │                  │ │
│  │  └────────────────────────┘  │  │                  │ │
│  │  ┌────────────────────────┐  │  └───────────────-──┘ │
│  │  │   Spring Security      │  │                       │
│  │  │   JWT + RBAC           │  │                       │
│  │  └────────────────────────┘  │                       │
│  └──────────────────────────────┘                       │
│                                                         │
└─────────────────────────────────────────────────────────┘
         │
         ▼
   External Market Data API
   (Alpha Vantage / Finnhub)
```

### Build & Deployment

- **Single Docker Compose file** — `docker compose up` starts both the Spring Boot app and PostgreSQL
- **React build integrated into Maven** — `frontend-maven-plugin` runs `npm install` and `npm run build` during the Maven build phase; output is served as static resources
- **Environment-based config** — Database credentials, API keys, and other config via environment variables (`.env` file for Docker Compose)
- **Data persistence** — PostgreSQL data stored in a Docker volume for persistence across container restarts
- **Health checks** — Spring Boot Actuator health endpoint for container health monitoring

---

## Non-Functional Requirements

### Performance

- Dashboard initial load under 3 seconds on a home network
- API responses under 500ms for standard CRUD operations
- Portfolio calculations (gain/loss, metrics) computed on-demand with caching for repeated views
- Market data refreshed via background scheduled tasks (every 15–30 minutes during market hours)

### Security

- All API endpoints require authentication except login and health check
- Passwords hashed with bcrypt (work factor 12+)
- JWT tokens with short expiry (15 min access token, 7-day refresh token)
- HTTPS enforced in production (handled at reverse proxy level; out of scope for MVP Docker setup)
- Input validation on all API endpoints to prevent injection attacks
- CORS configured to allow only the embedded frontend origin
- Rate limiting on authentication endpoints to prevent brute-force attacks

### Scalability

- Not a primary concern for MVP — designed for single-family use (2–10 concurrent users)
- PostgreSQL connection pooling via HikariCP (default in Spring Boot)
- Stateless backend (JWT) allows horizontal scaling if ever needed

### Accessibility

- Semantic HTML in React components
- Color contrast ratios meeting WCAG 2.1 AA for readability
- Keyboard navigation support for all interactive elements
- Screen reader-friendly table and chart labels

### Data Integrity

- Database transactions for all multi-step operations (e.g., logging a trade and updating portfolio)
- Audit trail for trade edits and deletions (soft delete with history)
- Database migrations managed via Flyway for version-controlled schema changes

---

## Constraints & Assumptions

### Constraints

| Constraint | Detail |
|-----------|--------|
| **Tech stack is fixed** | Spring Boot 4, JDK 25, React, PostgreSQL, Docker — as specified by the user |
| **No broker integration** | Trades are logged manually; no automated trading or broker API connections |
| **Free market data only** | Using free-tier APIs with rate limits (typically 5–25 requests/minute); delayed quotes acceptable |
| **MVP scope** | Minimal testing — focus on working features over comprehensive test coverage |
| **Self-hosted** | Designed to run on a personal machine or home server; no cloud deployment in MVP |
| **Single instance** | No clustering, load balancing, or high availability in MVP |

### Assumptions

| Assumption | Detail |
|-----------|--------|
| **Small user base** | 2–10 family members; no need for large-scale user management |
| **Manual trade entry** | Users are willing to log trades manually for the MVP |
| **Docker available** | The target host machine has Docker and Docker Compose installed |
| **Internet access** | Required for market data fetching; core features (trade logging, portfolio viewing) work without it using cached data |
| **US markets focus** | Initially supports US stocks and ETFs; international markets and crypto deferred |
| **English only** | No internationalization in MVP |
| **Time zone** | All timestamps stored in UTC; displayed in the user's local time zone via the browser |

---

## Out of Scope

The following are explicitly **excluded** from the MVP and may be considered for future versions:

| Feature | Reason for Exclusion |
|---------|---------------------|
| **Broker API integration** | Complex, varies by broker, requires API keys and OAuth flows. Manual entry is sufficient for MVP. |
| **Automated trading / bots** | Significant complexity and risk. Not appropriate for an MVP. |
| **Real-time streaming quotes** | Requires WebSocket infrastructure and paid data feeds. Delayed quotes are sufficient. |
| **Options / futures / forex trading** | Adds significant data model complexity. Focus on stocks and ETFs for MVP. |
| **Cryptocurrency trading** | Different market hours, exchanges, and data sources. Defer to future version. |
| **Tax reporting / export** | Complex tax rules (wash sales, long/short term). Provide gain/loss data but not formal tax documents. |
| **Social features** | No sharing portfolios externally, no community features. This is a private family tool. |
| **Email / SMS notifications** | In-app notifications only for MVP. External notification channels deferred. |
| **Comprehensive test suite** | As specified — MVP prioritizes feature completeness over test coverage. Basic smoke tests only. |
| **CI/CD pipeline** | Manual Docker builds are sufficient for a personal project MVP. |
| **HTTPS setup** | Assumed to run on a private network or behind a reverse proxy. TLS configuration deferred. |
| **Internationalization (i18n)** | English only for MVP. |
| **Native mobile app** | Responsive web app covers mobile use; native apps deferred. |
| **Multi-currency support** | USD only for MVP. |

---

## Success Criteria

The MVP is considered successful when:

| # | Criterion | Validation |
|---|-----------|------------|
| S1 | `docker compose up` starts the full application | The entire stack (app + database) starts with a single command |
| S2 | Users can register (via admin) and log in | Admin can create accounts; family members can authenticate |
| S3 | Users can log buy/sell trades | Trade form captures all required fields and persists to the database |
| S4 | Dashboard displays portfolio summary | Cards, charts, and tables render correctly with trade data |
| S5 | Performance graphs render correctly | Line charts show portfolio value over selectable time ranges |
| S6 | Asset allocation chart works | Pie chart accurately reflects current holdings by sector |
| S7 | Trade history is searchable and filterable | Users can find specific trades using filters and search |
| S8 | Multiple portfolios per user | Users can create, switch between, and manage separate portfolios |
| S9 | Mobile UI is fully functional | All features accessible and usable on a phone-sized viewport |
| S10 | Market data displays for holdings | Current prices, daily changes shown for holdings via external API |
| S11 | Recommendations appear | At least rebalancing suggestions and concentration warnings are functional |
| S12 | Watchlist is operational | Users can add/remove tickers and see current prices |
| S13 | Application is secure | Authentication works, unauthorized access is blocked, passwords are hashed |

---

## Next Step

After reviewing this vision document, start a **new chat session** and run `/speckit.aide.create-roadmap` to generate a staged development roadmap.
