# Progress: FamilyTrade — Personal & Family Trading Platform

> Tracks completion status of all features and deliverables from the roadmap.
> Updated: 2026-03-18

## Status Legend

| Icon | Status |
|------|--------|
| 📋 | Planned |
| 🚧 | In Progress |
| ✅ | Complete |
| ⏸️ | Deferred |
| ❌ | Excluded |

---

## Stage 1: Project Foundation & Authentication

| # | Deliverable | Status |
|---|-------------|--------|
| 1.1 | Spring Boot 4 project scaffold (Maven, JDK 25, Spring Web/Data JPA/Security/Actuator) | ✅ |
| 1.2 | Docker Compose setup (Spring Boot + PostgreSQL 17, volume, `.env` config) | ✅ |
| 1.3 | React 19 frontend scaffold (MUI 6, `frontend-maven-plugin`, static resources) | ✅ |
| 1.4 | Database schema for users (`users` table with role, lockout columns) | 📋 |
| 1.5 | Seeded admin account (configurable via environment variables) | 📋 |
| 1.6 | JWT-based authentication (login endpoint, security filter, stateless sessions) | 📋 |
| 1.7 | Login UI (username/password form, JWT in memory, redirect on success) | 📋 |
| 1.8 | User management API and UI (admin-only CRUD for member accounts) | 📋 |
| 1.9 | Role-based access control (ADMIN full access, MEMBER restricted to own data) | 📋 |
| 1.10 | Account lockout (lock after 5 failed attempts for 15 minutes) | 📋 |
| 1.11 | Health check (Actuator `/actuator/health` endpoint) | 📋 |
| 1.12 | Navigation shell (top nav bar, placeholder routes for all pages) | 📋 |

### Acceptance Criteria — Stage 1

- [ ] `docker compose up` starts app + PostgreSQL; React UI accessible at `http://localhost:8080`
- [ ] Seeded admin can log in via UI and receives a valid JWT
- [ ] Admin can create a new member account via UI
- [ ] New member can log in and sees the navigation shell
- [ ] Member cannot access admin-only endpoints (returns 403)
- [ ] Account locks after 5 failed login attempts with appropriate error
- [ ] Actuator health endpoint returns `UP` when app and database are healthy

---

## Stage 2: Portfolio & Trade Management

| # | Deliverable | Status |
|---|-------------|--------|
| 2.1 | Portfolio database schema (`portfolios` table with user FK) | 📋 |
| 2.2 | Portfolio CRUD API (create, list, get, update, delete — scoped to user) | 📋 |
| 2.3 | Portfolio UI (list page with cards, create form, detail page shell) | 📋 |
| 2.4 | Trade database schema (`trades` table with portfolio FK, type, ticker, etc.) | 📋 |
| 2.5 | Trade logging API (`POST /api/portfolios/{id}/trades` with validation) | 📋 |
| 2.6 | Trade logging form (type, ticker, quantity, price, date, fees, notes) | 📋 |
| 2.7 | Trade history API and UI (filtering, sorting, pagination, table view) | 📋 |
| 2.8 | Trade detail view (expandable row or modal with full metadata) | 📋 |
| 2.9 | Trade edit and delete (with audit log table for change tracking) | 📋 |
| 2.10 | Holdings calculation service (net shares, FIFO cost basis, book value) | 📋 |
| 2.11 | Holdings API (`GET /api/portfolios/{id}/holdings`) | 📋 |
| 2.12 | Cash tracking (deposits/withdrawals table, auto-deduction on trades) | 📋 |
| 2.13 | FIFO cost basis engine (lot tracking, realized gain/loss on sells) | 📋 |

### Acceptance Criteria — Stage 2

- [ ] Member can create multiple portfolios and see them listed
- [ ] Member can log a BUY trade and see it in trade history
- [ ] Member can log a SELL trade and holdings are reduced accordingly
- [ ] Trade history can be filtered by ticker/date range and sorted by any column
- [ ] Editing a trade updates the record and creates an audit log entry
- [ ] Deleting a trade removes it and recalculates holdings
- [ ] Cash deposits increase balance; BUY reduces it; SELL increases it
- [ ] FIFO cost basis correctly depletes oldest lots first with correct realized gain/loss
- [ ] User cannot view or modify another user's portfolios/trades (returns 403)

---

## Stage 3: Dashboard & Data Visualization

| # | Deliverable | Status |
|---|-------------|--------|
| 3.1 | Dashboard API (`GET /api/dashboard` — aggregated user data) | 📋 |
| 3.2 | Portfolio summary cards (total value, daily change, cash balance) | 📋 |
| 3.3 | Holdings table (sortable/filterable, all holdings across portfolios) | 📋 |
| 3.4 | Performance chart (Recharts line chart, time range selector) | 📋 |
| 3.5 | Portfolio snapshots service (`@Scheduled` daily snapshots, performance API) | 📋 |
| 3.6 | Asset allocation pie chart (by sector/ticker, Recharts) | 📋 |
| 3.7 | Top movers cards (biggest daily gain/loss by book value) | 📋 |
| 3.8 | Recent activity feed (last 10 trades across all portfolios) | 📋 |
| 3.9 | Dashboard as default route (post-login landing page) | 📋 |
| 3.10 | Responsive dashboard layout (mobile stacked, desktop multi-column) | 📋 |

### Acceptance Criteria — Stage 3

- [ ] User sees dashboard with correct portfolio summary cards after login
- [ ] Holdings table lists all holdings with accurate share counts and cost basis
- [ ] Performance chart renders and responds to time range selection
- [ ] Asset allocation pie chart accurately reflects portfolio composition
- [ ] Top movers cards display correct holdings based on book value changes
- [ ] Recent activity feed shows last 10 trades in reverse chronological order
- [ ] Dashboard layout is responsive: stacked on mobile, multi-column on desktop

---

## Stage 4: Market Data Integration & Watchlist

| # | Deliverable | Status |
|---|-------------|--------|
| 4.1 | Market data service (Alpha Vantage/Finnhub, rate-limit-aware, caching) | 📋 |
| 4.2 | Quote API (`GET /api/market/quote/{ticker}` — delayed quote) | 📋 |
| 4.3 | Batch quote refresh (scheduled task, `quotes` table cache) | 📋 |
| 4.4 | Historical price API (`GET /api/market/history/{ticker}`) | 📋 |
| 4.5 | Company info API (`GET /api/market/company/{ticker}`, `ticker_metadata` table) | 📋 |
| 4.6 | Dashboard enhancements (market-value totals, market price columns, movers) | 📋 |
| 4.7 | Performance chart enhancement (market prices blended with book value) | 📋 |
| 4.8 | Market overview widget (S&P 500, NASDAQ, DOW indices) | 📋 |
| 4.9 | Watchlist database schema (`watchlists` + `watchlist_items` tables) | 📋 |
| 4.10 | Watchlist CRUD API (create list, add/remove items) | 📋 |
| 4.11 | Watchlist UI (cards with quotes, add form, Quick Trade button) | 📋 |
| 4.12 | Error handling for market data (graceful degradation, fallback to book value) | 📋 |

### Acceptance Criteria — Stage 4

- [ ] Holdings table shows market prices alongside cost basis with correct unrealized gain/loss
- [ ] Portfolio summary cards reflect market-value-based totals
- [ ] Performance chart incorporates market price data for recent dates
- [ ] Market overview widget displays S&P 500, NASDAQ, and DOW values
- [ ] User can create a watchlist, add tickers, and see current quotes
- [ ] Quick Trade from watchlist navigates to trade form with ticker pre-filled
- [ ] UI degrades gracefully when market API is unavailable
- [ ] Market data API key is not exposed to the frontend

---

## Stage 5: Analytics & Insights

| # | Deliverable | Status |
|---|-------------|--------|
| 5.1 | Analytics API (`GET /api/portfolios/{id}/analytics` — metrics) | 📋 |
| 5.2 | Analytics dashboard page (portfolio selector, metric cards) | 📋 |
| 5.3 | Benchmark comparison chart (portfolio vs. S&P 500/NASDAQ, normalized) | 📋 |
| 5.4 | Sector exposure chart (bar/pie, concentration warning indicator) | 📋 |
| 5.5 | Dividend tracker (dividend history table, YTD/all-time totals, projected income) | 📋 |
| 5.6 | Gain/loss report (realized/unrealized, FIFO lot detail, year filter) | 📋 |
| 5.7 | Win/loss ratio (metric card on analytics page) | 📋 |
| 5.8 | Bulk CSV trade import (upload, validate, preview/confirm, import) | 📋 |
| 5.9 | Export analytics (CSV export for gain/loss report) | 📋 |

### Acceptance Criteria — Stage 5

- [ ] Analytics page displays total return, annualized return, Sharpe ratio, max drawdown
- [ ] Benchmark chart normalizes portfolio performance against S&P 500
- [ ] Sector exposure chart reflects portfolio composition with sector data
- [ ] Dividend tracker shows all dividend transactions with correct totals
- [ ] Gain/loss report shows correct realized gains using FIFO data, filterable by year
- [ ] Win/loss ratio accurately reflects proportion of profitable sell trades
- [ ] CSV import creates trades from valid file and reports errors for invalid rows
- [ ] Gain/loss report can be exported as CSV

---

## Stage 6: Alerts, Recommendations & Mobile Polish

| # | Deliverable | Status |
|---|-------------|--------|
| 6.1 | Notification system (`notifications` table, API, bell icon with badge) | 📋 |
| 6.2 | Rebalancing suggestions (scheduled analysis, target allocation, notifications) | 📋 |
| 6.3 | Concentration warnings (single position > 25% threshold) | 📋 |
| 6.4 | Price alerts (set target price, scheduled check, triggered notifications) | 📋 |
| 6.5 | Performance alerts (daily change exceeds ±5% threshold) | 📋 |
| 6.6 | Dividend calendar (upcoming ex-dividend/payment dates, calendar/list view) | 📋 |
| 6.7 | Password reset (email-based flow with Spring Mail, admin reset option) | 📋 |
| 6.8 | Mobile-first responsive refinement (bottom nav bar on < 768px) | 📋 |
| 6.9 | Swipe gestures (swipe to edit/delete on trade history rows) | 📋 |
| 6.10 | Touch-optimized controls (44×44px targets, spacing, tap-to-reveal) | 📋 |
| 6.11 | Offline indicator (banner on connectivity loss, disable submissions) | 📋 |
| 6.12 | Final UI polish (skeleton screens, error/empty states, page transitions) | 📋 |

### Acceptance Criteria — Stage 6

- [ ] Notification bell shows unread count; dropdown reveals notifications; can mark as read
- [ ] Concentration warning fires when single position exceeds 25% of portfolio
- [ ] Price alert triggers notification when target price is reached
- [ ] Performance alerts fire when daily change exceeds configured threshold
- [ ] Rebalancing suggestions generate actionable notifications with trade recommendations
- [ ] Password reset works end-to-end: request → email → new password → login
- [ ] Bottom navigation bar visible and functional on mobile (< 768px); top nav hidden
- [ ] Swipe gestures work on trade history rows on touch devices
- [ ] Offline indicator appears on connectivity loss and disappears on restore
- [ ] All pages display appropriate loading, error, and empty states

---

## Overall Progress

| Stage | Deliverables | Completed | Progress |
|-------|-------------|-----------|----------|
| 1 — Foundation & Auth | 12 | 0 | 0% |
| 2 — Portfolio & Trades | 13 | 0 | 0% |
| 3 — Dashboard & Visualization | 10 | 0 | 0% |
| 4 — Market Data & Watchlist | 12 | 0 | 0% |
| 5 — Analytics & Insights | 9 | 0 | 0% |
| 6 — Alerts & Mobile Polish | 12 | 0 | 0% |
| **Total** | **68** | **0** | **0%** |
