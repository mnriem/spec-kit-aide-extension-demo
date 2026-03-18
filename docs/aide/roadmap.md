# Roadmap: FamilyTrade — Personal & Family Trading Platform

This roadmap breaks the FamilyTrade vision into six incremental stages. Each stage produces a demonstrable, deployable version of the platform that builds on the previous stage.

---

## Stage 1: Project Foundation & Authentication

### Goals

Establish the full technology stack, build infrastructure, and implement secure multi-user authentication. By the end of this stage, the application runs via `docker compose up` with a working login system and admin-controlled user management.

### Deliverables

- **Spring Boot 4 project scaffold** — Maven-based project with JDK 25, Spring Web, Spring Data JPA, Spring Security, and Actuator dependencies
- **Docker Compose setup** — Single `docker-compose.yml` with Spring Boot app service and PostgreSQL 17 service; PostgreSQL data persisted via Docker volume; environment-based configuration via `.env` file
- **React 19 frontend scaffold** — React app bootstrapped in a `frontend/` directory with Material UI (MUI) 6; built via `frontend-maven-plugin` during Maven build phase; output served as static resources from Spring Boot
- **Database schema for users** — `users` table with columns: `id`, `username`, `email`, `password_hash`, `role` (ADMIN/MEMBER), `failed_login_attempts`, `locked_until`, `created_at`, `updated_at`
- **Seeded admin account** — On first startup, create a default admin account (credentials configurable via environment variables)
- **JWT-based authentication** — Login endpoint (`POST /api/auth/login`) returns a JWT; all `/api/**` endpoints secured; JWT validated on each request via a Spring Security filter
- **Login UI** — React login page with username/password form; JWT stored in memory (not localStorage for security); redirect to dashboard shell on success
- **User management API and UI** — Admin-only endpoints to create, list, and deactivate member accounts (`POST /api/users`, `GET /api/users`, `PUT /api/users/{id}/status`); admin UI page listing members with a "Create Member" form
- **Role-based access control** — `ADMIN` role has full access; `MEMBER` role restricted to own data; Spring Security method-level authorization on controllers
- **Account lockout** — Lock account for 15 minutes after 5 consecutive failed login attempts
- **Health check** — Spring Boot Actuator `/actuator/health` endpoint exposed for Docker health monitoring
- **Navigation shell** — React app shell with a top navigation bar (desktop) and placeholder routes for Dashboard, Portfolios, Trades, Watchlist, and Profile

### Dependencies

- None (this is the foundational stage)

### Acceptance Criteria

1. Running `docker compose up` starts both the Spring Boot app and PostgreSQL; the React UI is accessible at `http://localhost:8080`
2. The seeded admin can log in via the UI and receives a valid JWT
3. The admin can create a new member account via the UI
4. The new member can log in and sees the navigation shell
5. A member cannot access admin-only endpoints (returns 403)
6. After 5 failed login attempts, the account is locked and login returns an appropriate error
7. The Actuator health endpoint returns `UP` when the app and database are healthy

---

## Stage 2: Portfolio & Trade Management

### Goals

Implement the core data model and CRUD operations for portfolios and trades. Users can create multiple portfolios, log trades, view holdings, and track cash balances. This stage delivers the primary transactional functionality of the platform.

### Deliverables

- **Portfolio database schema** — `portfolios` table with columns: `id`, `user_id` (FK), `name`, `description`, `created_at`, `updated_at`
- **Portfolio CRUD API** — REST endpoints: `POST /api/portfolios`, `GET /api/portfolios`, `GET /api/portfolios/{id}`, `PUT /api/portfolios/{id}`, `DELETE /api/portfolios/{id}`; scoped to the authenticated user
- **Portfolio UI** — Portfolio list page showing cards with portfolio name and creation date; create portfolio form (name, description); portfolio detail page shell
- **Trade database schema** — `trades` table with columns: `id`, `portfolio_id` (FK), `ticker`, `type` (BUY/SELL/DIVIDEND/SPLIT), `quantity`, `price`, `fees`, `trade_date`, `notes`, `created_at`, `updated_at`
- **Trade logging API** — `POST /api/portfolios/{id}/trades` to log a trade; validation for required fields, positive quantities, valid trade types
- **Trade logging form** — React form within a portfolio detail page: select type, enter ticker, quantity, price, date, fees, notes; form validation with user-friendly error messages
- **Trade history API and UI** — `GET /api/portfolios/{id}/trades` with query parameters for filtering (ticker, type, date range) and sorting (date, ticker, amount); paginated API response; trade history table in the portfolio detail page with column sorting and a filter bar
- **Trade detail view** — Expandable row or modal showing full trade metadata when clicking a trade row
- **Trade edit and delete** — `PUT /api/portfolios/{pid}/trades/{tid}` and `DELETE /api/portfolios/{pid}/trades/{tid}`; audit columns (`edited_at`, `original_values` stored as JSON in an `audit_log` table) for edit/delete actions
- **Holdings calculation** — Service that computes current holdings per portfolio by aggregating trades: net shares per ticker, average cost basis (FIFO method), total invested, current book value
- **Holdings API** — `GET /api/portfolios/{id}/holdings` returns computed holdings list
- **Cash tracking** — `cash_transactions` table for deposits and withdrawals; `POST /api/portfolios/{id}/cash` and `GET /api/portfolios/{id}/cash`; cash balance displayed on portfolio detail page; trade fees and buy amounts deducted from cash automatically
- **FIFO cost basis engine** — Service implementing FIFO lot tracking: each BUY creates a lot; each SELL depletes lots in FIFO order; realized gain/loss calculated per SELL trade

### Dependencies

- Stage 1 (authentication, user model, navigation shell)

### Acceptance Criteria

1. A member can create multiple portfolios and see them listed on the Portfolios page
2. A member can log a BUY trade in a portfolio and see it appear in the trade history
3. A member can log a SELL trade and the holdings for that ticker are reduced accordingly
4. Trade history can be filtered by ticker and date range, and sorted by any column
5. Editing a trade updates the record and creates an audit log entry
6. Deleting a trade removes it from the history and recalculates holdings
7. Cash deposits increase the available balance; BUY trades reduce it; SELL trades increase it
8. FIFO cost basis correctly tracks lots — selling shares depletes the oldest lots first and computes the correct realized gain/loss
9. A user cannot view or modify another user's portfolios or trades (returns 403)

---

## Stage 3: Dashboard & Data Visualization

### Goals

Build the dashboard as the primary landing page, providing a visual overview of portfolio performance. This stage introduces charting and data visualization components using Recharts, turning raw trade data into actionable visual summaries.

### Deliverables

- **Dashboard API** — `GET /api/dashboard` returns aggregated data for the authenticated user: total portfolio value, daily change (absolute and percentage), total cash, number of holdings, top movers, and recent trades
- **Portfolio summary cards** — Row of cards at the top of the dashboard showing: total portfolio value, daily gain/loss amount, daily gain/loss percentage, total cash balance across all portfolios
- **Holdings table** — Sortable, filterable table showing all holdings across all portfolios: ticker, company name, shares, average cost, current book value (note: current market price will be added in Stage 4), gain/loss vs. cost basis; column sorting and a search/filter input
- **Performance chart** — Interactive line chart (Recharts) showing total portfolio book value over time; time range selector: 1W, 1M, 3M, 6M, 1Y, All; data points calculated from trade history (daily portfolio snapshots stored in a `portfolio_snapshots` table, populated by a scheduled task or on-demand calculation)
- **Portfolio snapshots service** — Background service (Spring `@Scheduled`) that calculates and stores daily portfolio book value snapshots; `GET /api/portfolios/{id}/performance?range=1M` endpoint for chart data
- **Asset allocation pie chart** — Pie chart (Recharts) showing portfolio allocation by sector or ticker; sector data is manually assigned per ticker initially (stored in a `ticker_metadata` table that can be enriched in Stage 4)
- **Top movers cards** — Cards showing the holdings with the biggest daily gain/loss by percentage (based on book value changes; market-price-driven movers will be enhanced in Stage 4)
- **Recent activity feed** — List of the last 10 trades across all portfolios with trade type icon, ticker, quantity, price, and date
- **Dashboard as default route** — After login, users land on the dashboard; the navigation shell highlights the Dashboard link
- **Responsive dashboard layout** — CSS Grid / MUI Grid layout that stacks cards vertically on mobile and arranges them in a multi-column grid on desktop

### Dependencies

- Stage 2 (portfolios, trades, holdings data)

### Acceptance Criteria

1. After logging in, the user sees the dashboard with portfolio summary cards showing correct totals
2. The holdings table lists all holdings across portfolios with accurate share counts and cost basis
3. The performance chart renders and responds to time range selection (1W, 1M, 3M, 6M, 1Y, All)
4. The asset allocation pie chart renders and accurately reflects portfolio composition
5. Top movers cards display the correct holdings based on book value changes
6. Recent activity feed shows the last 10 trades in reverse chronological order
7. The dashboard layout is responsive: stacks vertically on mobile (< 768px), multi-column on desktop

---

## Stage 4: Market Data Integration & Watchlist

### Goals

Connect to an external market data API for delayed quotes and historical prices. Enrich the existing dashboard and holdings with live market prices. Implement the watchlist feature for tracking potential investments.

### Deliverables

- **Market data service** — Spring service that fetches data from Alpha Vantage (or Finnhub as fallback); API key configured via environment variable; rate-limit-aware client with caching (in-memory or Redis-free simple cache with TTL)
- **Quote API** — `GET /api/market/quote/{ticker}` returns delayed quote: current price, daily change, daily change percentage, volume, 52-week high/low
- **Batch quote refresh** — Scheduled task that fetches quotes for all tickers held across all user portfolios periodically (e.g., every 15 minutes during market hours); results cached in a `quotes` table
- **Historical price API** — `GET /api/market/history/{ticker}?range=1Y` returns end-of-day historical prices for charting
- **Company info API** — `GET /api/market/company/{ticker}` returns company name, sector, market cap, description; results stored in `ticker_metadata` table and refreshed weekly
- **Dashboard enhancements** — Portfolio summary cards now show market-value-based totals (shares × current price); holdings table adds current market price, market value, and unrealized gain/loss columns; top movers cards use market price changes instead of book value
- **Performance chart enhancement** — Portfolio value over time now uses market prices (for dates with cached EOD prices) blended with book value for earlier dates
- **Market overview widget** — Dashboard widget showing key index values (S&P 500, NASDAQ, DOW) with daily change; fetched from market data API
- **Watchlist database schema** — `watchlists` table: `id`, `user_id` (FK), `name`; `watchlist_items` table: `id`, `watchlist_id` (FK), `ticker`, `notes`, `added_at`
- **Watchlist CRUD API** — `POST /api/watchlists`, `GET /api/watchlists`, `POST /api/watchlists/{id}/items`, `DELETE /api/watchlists/{wid}/items/{iid}`
- **Watchlist UI** — Watchlist page showing cards per item: ticker, current price (from market API), daily change, 52-week range, user notes; "Add to Watchlist" form with ticker lookup; "Quick Trade" button per item that navigates to the trade form pre-filled with the ticker
- **Error handling for market data** — Graceful degradation when the market API is unavailable or rate-limited; UI shows "Market data unavailable" rather than crashing; holdings fall back to book value display

### Dependencies

- Stage 3 (dashboard, charts, holdings display)

### Acceptance Criteria

1. Holdings table shows current market prices alongside cost basis, with correct unrealized gain/loss
2. Portfolio summary cards reflect market-value-based totals
3. The performance chart incorporates market price data for recent dates
4. Market overview widget displays current S&P 500, NASDAQ, and DOW values
5. A user can create a watchlist, add tickers, and see current quotes for each item
6. "Quick Trade" from a watchlist item navigates to the trade form with the ticker pre-filled
7. When the market data API is unavailable, the UI degrades gracefully — displays cached or book values with a "data unavailable" indicator
8. Market data API key is not exposed to the frontend; all market requests are proxied through the backend

---

## Stage 5: Analytics & Insights

### Goals

Add analytical depth to the platform with performance metrics, benchmark comparisons, dividend tracking, and tax-relevant gain/loss reporting. This stage transforms raw data into the actionable insights described in the vision.

### Deliverables

- **Analytics API** — `GET /api/portfolios/{id}/analytics` returns computed metrics: total return, annualized return, Sharpe ratio (using risk-free rate configurable in settings), max drawdown
- **Analytics dashboard page** — New "Analytics" page accessible from the navigation; portfolio selector at the top; metrics displayed as summary cards
- **Benchmark comparison chart** — Line chart comparing portfolio performance against S&P 500 and NASDAQ over the same time period; uses historical market data from Stage 4; normalized to a common starting point (percentage-based)
- **Sector exposure chart** — Bar chart and pie chart showing portfolio concentration by sector; sector data sourced from `ticker_metadata` (populated in Stage 4); warning indicator when a single sector exceeds a configurable threshold (default 40%)
- **Dividend tracker** — `GET /api/portfolios/{id}/dividends` returns dividend income history; table showing each dividend trade with ticker, amount, date; summary cards: total dividends received (YTD, all-time), projected annual dividend income (based on trailing 12-month dividend data)
- **Gain/loss report** — `GET /api/portfolios/{id}/gains?year=2026` returns realized and unrealized gains; realized gains use FIFO lot data from Stage 2; unrealized gains computed from current holdings vs. current market price; report table with columns: ticker, acquisition date, sale date, shares, cost basis, proceeds, gain/loss; filter by year for tax reporting
- **Win/loss ratio** — Metric card showing percentage of sell trades that were profitable vs. unprofitable; displayed on the analytics page
- **Bulk CSV trade import** — `POST /api/portfolios/{id}/trades/import` accepts a CSV file; expected columns: date, type, ticker, quantity, price, fees, notes; validates each row and returns import results (success count, error rows with reasons); UI: file upload button on the trade history page with a preview/confirm step before importing
- **Export analytics** — "Export as CSV" button on the gain/loss report for tax preparation

### Dependencies

- Stage 4 (market data for benchmark comparisons and market-price-based gain/loss)

### Acceptance Criteria

1. The analytics page displays total return, annualized return, Sharpe ratio, and max drawdown for a selected portfolio
2. The benchmark comparison chart correctly normalizes portfolio performance against S&P 500 and shows both lines on the same chart
3. Sector exposure chart accurately reflects the portfolio's sector composition based on current holdings
4. Dividend tracker shows all dividend transactions and calculates correct YTD and all-time totals
5. Gain/loss report shows correct realized gains using FIFO lot data, filterable by year
6. Win/loss ratio accurately reflects the proportion of profitable sell trades
7. CSV import accepts a well-formatted file, creates trades, and reports errors for invalid rows
8. Gain/loss report can be exported as CSV

---

## Stage 6: Alerts, Recommendations & Mobile Polish

### Goals

Add proactive alerts and recommendations to make the platform genuinely useful beyond record-keeping. Polish the mobile experience with native-like interactions. Complete remaining features like password reset to deliver the full vision.

### Deliverables

- **Notification system** — `notifications` table: `id`, `user_id`, `type`, `title`, `message`, `read`, `created_at`; `GET /api/notifications` returns unread notifications; `PUT /api/notifications/{id}/read` marks as read; notification bell icon in the navigation bar with unread count badge
- **Rebalancing suggestions** — Scheduled analysis that compares sector allocation against user-configurable target percentages; when deviation exceeds threshold, generates a notification suggesting rebalancing actions with specific buy/sell amounts
- **Concentration warnings** — When any single position exceeds a configurable percentage of total portfolio value (default 25%), generate a warning notification
- **Price alerts** — `POST /api/alerts/price` to set a target price (above or below) for a ticker; `GET /api/alerts` to list active alerts; scheduled task checks current prices against alert targets; triggers notification and marks alert as triggered when target is hit
- **Performance alerts** — Configurable threshold (default ±5%); when daily portfolio value change exceeds threshold, generate a notification
- **Dividend calendar** — `GET /api/portfolios/{id}/dividends/calendar` returns upcoming ex-dividend and payment dates for current holdings (data sourced from market data API if available, or manually entered); calendar view or list view in the UI
- **Password reset** — `POST /api/auth/reset-request` sends a reset token via email (using Spring Mail with configurable SMTP); `POST /api/auth/reset` accepts token and new password; admin can also reset a member's password directly
- **Mobile-first responsive refinement** — Audit and fix all pages for mobile responsiveness; bottom navigation bar on screens < 768px (Dashboard, Portfolios, Trade, Watchlist, Profile); hide top navigation on mobile
- **Swipe gestures** — On trade history rows (mobile), swipe left to delete, swipe right to edit; using a lightweight gesture library (e.g., react-swipeable)
- **Touch-optimized controls** — Ensure all tap targets are at least 44×44px; increase spacing between interactive elements on mobile; replace hover-dependent tooltips with tap-to-reveal
- **Offline indicator** — Banner at the top of the app when network connectivity is lost (using `navigator.onLine` and event listeners); disable data-submitting actions while offline
- **Final UI polish** — Consistent loading states (skeleton screens), error states, and empty states across all pages; smooth page transitions

### Dependencies

- Stage 5 (analytics metrics for alert thresholds, dividend data for calendar)

### Acceptance Criteria

1. Notification bell shows unread count; clicking it reveals a dropdown with recent notifications; notifications can be marked as read
2. When a single position exceeds 25% of portfolio value, a concentration warning notification is generated
3. A price alert triggers a notification when the target price is reached
4. Performance alerts fire when daily portfolio change exceeds the configured threshold
5. Rebalancing suggestions generate actionable notifications with specific trade recommendations
6. Password reset flow works end-to-end: request reset → receive email → set new password → log in with new password
7. On mobile (< 768px), the bottom navigation bar is visible and functional; the top navigation is hidden
8. Swipe gestures work on trade history rows on touch devices
9. The offline indicator appears when network connectivity is lost and disappears when restored
10. All pages display appropriate loading, error, and empty states

---

## Summary

| Stage | Name | Key Outcome |
|-------|------|-------------|
| 1 | Project Foundation & Authentication | Running Dockerized app with secure login and user management |
| 2 | Portfolio & Trade Management | Users can create portfolios, log trades, and track holdings |
| 3 | Dashboard & Data Visualization | Visual dashboard with charts, cards, and performance graphs |
| 4 | Market Data Integration & Watchlist | Live market prices, enriched holdings, and watchlist tracking |
| 5 | Analytics & Insights | Performance metrics, benchmarks, dividends, and tax reporting |
| 6 | Alerts, Recommendations & Mobile Polish | Proactive alerts, rebalancing, and polished mobile UX |
