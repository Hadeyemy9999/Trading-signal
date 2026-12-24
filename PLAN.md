# Trading Signal Intelligence App --- Development Plan

**Document:** `PLAN.md`\
**Status:** Initial product and engineering blueprint\
**Product type:** Personal-use web application for market monitoring,
strategy research, signal generation, and notifications\
**Execution model:** Signal-only; the user makes all trading decisions
and places trades manually

------------------------------------------------------------------------

## 1. Product Overview

Build a web application that monitors selected financial markets,
evaluates price data against configurable trading strategies, validates
potential signals, and sends alerts to the user through Telegram and
SMS.

The application is an automated market-monitoring and notification tool.
It must **not place trades, manage broker accounts, or execute orders**.

### Primary objectives

1.  Monitor selected markets without requiring the user to watch charts
    continuously.
2.  Ingest market data from supported and permitted data providers.
3.  Evaluate market data using deterministic, configurable strategy
    rules.
4.  Generate timestamped CALL/UP or PUT/DOWN candidate signals only when
    all required conditions are satisfied.
5.  Validate signals for freshness, data quality, duplicates, and
    configured risk filters.
6.  Deliver alerts through Telegram and, later, SMS.
7.  Record every signal and its eventual observed outcome.
8.  Provide a dashboard for monitoring, strategy configuration, history,
    and performance analysis.
9.  Support additional providers, markets, timeframes, and strategies
    through modular adapters rather than major rewrites.

### Non-goals for the initial release

-   Automated trade execution or broker order placement.
-   Copy trading, account management, or custody of funds.
-   Claims that any strategy is profitable.
-   A public multi-tenant SaaS product.
-   Supporting every broker or market at launch.
-   AI-generated live trading decisions without deterministic, testable
    rules.

------------------------------------------------------------------------

## 2. Product Principles

-   **Signal-only:** The application never places a trade.
-   **Human in control:** Every alert is informational; the user decides
    whether to act.
-   **Data integrity first:** Never generate a signal from stale,
    incomplete, misaligned, or invalid data.
-   **Deterministic strategies:** A strategy must have explicit rules
    and reproducible outputs.
-   **Test before live alerts:** Strategies must pass historical testing
    and paper-trading stages.
-   **Provider independence:** Normalize market data behind adapters.
-   **Traceability:** Every signal must be traceable to its strategy
    version, data source, timestamp, and validation decisions.
-   **Fail safely:** If data, a worker, or a notification integration
    fails, clearly report the problem and do not silently continue as if
    the system were healthy.
-   **Security by default:** Keep credentials out of source code and
    logs.

------------------------------------------------------------------------

## 3. Initial Scope and Expansion Strategy

The long-term product may support multiple platforms and market
categories. The first release should not attempt to integrate all of
them.

### Recommended MVP scope

1.  One market-data provider with documented, permitted API access.
2.  One market category selected by the product owner.
3.  One or two timeframes.
4.  One explicitly documented strategy, initially in research/backtest
    mode.
5.  Signal generation and signal history.
6.  Telegram notifications.
7.  Basic dashboard and system-health indicators.
8.  Paper-trading outcome tracking.
9.  SMS added after Telegram delivery and signal lifecycle are stable.

### Later expansion

-   Additional market-data providers and broker-specific data adapters.
-   Forex, synthetic indices, cryptocurrency, stocks, and commodities
    where supported by suitable data sources.
-   More strategies and configurable strategy versions.
-   More timeframes and market sessions.
-   SMS through a provider such as Termii, subject to current API terms
    and pricing.
-   Multiple users and subscription functionality only if explicitly
    approved as a later product direction.

**Important:** A broker's trading interface does not necessarily provide
a supported public market-data API. Verify API availability,
permissions, rate limits, data licensing, and terms of service before
implementing any provider. Do not scrape private interfaces,
reverse-engineer undocumented endpoints, or bypass access controls.

------------------------------------------------------------------------

## 4. Users and Core Workflows

### Primary user

A single user who wants the application to monitor markets and send
actionable, time-sensitive signal notifications while the user is
occupied with work.

### Main workflow

1.  User configures a supported data provider and selects instruments.
2.  User selects a strategy version and timeframe.
3.  User starts a monitoring session.
4.  The market-data adapter retrieves or streams price data.
5.  The normalizer converts provider data into the application's common
    format.
6.  The strategy engine evaluates completed candles and any explicitly
    permitted intrabar conditions.
7.  The signal validator checks data freshness, signal timing, duplicate
    rules, and configured filters.
8.  The signal manager records a valid signal.
9.  The notification service sends the signal through enabled channels.
10. The application tracks the signal's expiry and outcome using a
    documented evaluation method.
11. The dashboard displays signal history and performance statistics.

### Signal lifecycle

`candidate → validated → notified → expired → outcome_pending → win/loss/neutral/unresolved`

A signal may also be marked `rejected`, `cancelled`, or
`notification_failed`. Do not silently delete rejected or failed
signals; retain an audit record.

------------------------------------------------------------------------

## 5. Functional Requirements

### 5.1 Dashboard

Provide the following pages:

-   **Overview:** System status, monitoring status, selected markets,
    recent signals, and high-level statistics.
-   **Live Signals:** Newly generated signals, validation status,
    timestamps, expiry, and notification status.
-   **Markets:** Configured instruments, provider, timeframe, latest
    data timestamp, and feed health.
-   **Strategies:** Strategy list, parameters, versions,
    enabled/disabled state, and testing status.
-   **Signal History:** Searchable and filterable list of all signals
    and outcomes.
-   **Analytics:** Signal counts, win/loss/neutral counts,
    payout-adjusted expectancy where applicable, performance by
    market/timeframe/strategy, and drawdown-style loss-streak analysis.
-   **Settings:** Provider configuration, Telegram, SMS, notification
    preferences, timezone, and system controls.

### 5.2 Market monitoring

-   Support multiple instruments in the data model, even if the MVP
    enables only one.
-   Support configurable timeframes.
-   Display provider connection state and last successful data
    timestamp.
-   Detect stale feeds, missing candles, duplicate candles, out-of-order
    data, and suspicious price gaps.
-   Reconnect safely after transient disconnections.
-   Apply provider rate limits and backoff.
-   Store raw provider payloads only when useful and permitted;
    otherwise store normalized candles and diagnostic metadata.

### 5.3 Strategy configuration

Each strategy should define:

-   Unique strategy identifier and name.
-   Version number.
-   Description and hypothesis.
-   Supported market categories and instruments.
-   Supported timeframes.
-   Required input data and indicators.
-   Exact entry conditions.
-   Direction mapping (CALL/UP or PUT/DOWN).
-   Expiry or evaluation horizon, if relevant.
-   Confirmation rules.
-   No-trade filters.
-   Maximum signal frequency or cooldown.
-   Parameters and their allowed ranges.
-   Strategy status: draft, testing, paper, approved-for-alerting,
    disabled, archived.

Strategy rules must be explicit. Avoid subjective instructions such as
"strong trend" unless translated into measurable conditions.

### 5.4 Signal validation

Before a signal is published, validate:

-   Required candles and indicators are available.
-   Data is sufficiently fresh.
-   Candle timestamps are aligned and timezone-aware.
-   The strategy is enabled and approved for the current testing stage.
-   The signal has not already been emitted for the same instrument,
    strategy version, timeframe, and candle/event.
-   The proposed expiry is still actionable.
-   Configured market/session filters pass.
-   No system-wide pause or data-quality lockout is active.

A failed validation must produce a reason code for audit and debugging.

### 5.5 Notifications

**Telegram first:**

-   Use the official Telegram Bot API.
-   Support a private chat or private channel configured by the owner.
-   Store bot tokens securely as secrets.
-   Support test-message functionality.
-   Record delivery attempts, response identifiers, errors, and
    timestamps.
-   Retry transient failures with bounded exponential backoff.
-   Avoid sending duplicate messages on retries.

**SMS later:**

-   Implement through a provider with an official API, such as Termii,
    after verifying current documentation, availability, pricing, and
    Nigerian sender-ID requirements.
-   Keep SMS behind the same notification interface as Telegram.
-   Allow the user to enable/disable each channel.
-   Record delivery status where the provider exposes it.
-   Do not expose phone numbers in application logs.

### 5.6 Signal outcome tracking

-   Define the outcome evaluation method before reporting performance.
-   Use the same data source or a documented reference source for
    outcome evaluation.
-   Store entry/reference price, evaluation price, evaluation timestamp,
    expiry/horizon, and outcome.
-   Distinguish `win`, `loss`, `neutral`, `unresolved`, and `void`.
-   Do not assume a signal was traded simply because it was generated.
-   Keep signal performance separate from the user's actual account P&L.
-   If binary-option payout is analyzed, make payout assumptions
    explicit and configurable. A win rate alone is not sufficient to
    establish positive expectancy.

------------------------------------------------------------------------

## 6. Strategy Research and Validation

The product owner has not yet selected a final strategy. Strategy
development is therefore a research workstream, not a coding assumption.

### Candidate research families

1.  **Trend following:** Moving-average direction, trend filters, and
    momentum confirmation.
2.  **Momentum:** RSI or other momentum measures combined with explicit
    candle/price confirmation.
3.  **Price action:** Support/resistance, breakout, retest, and
    candle-structure rules.

These are hypotheses to test, not proven profitable strategies.

### Strategy specification template

For every strategy, document:

-   Strategy name and version.
-   Market(s) and instrument(s).
-   Timeframe.
-   Data requirements.
-   Indicator formulas and parameters.
-   Exact CALL/UP conditions.
-   Exact PUT/DOWN conditions.
-   No-trade conditions.
-   Signal timestamp convention.
-   Entry/reference-price convention.
-   Expiry/evaluation horizon.
-   Cooldown and maximum signal frequency.
-   Expected payout assumptions, if relevant.
-   Known limitations and market conditions where it may fail.

### Required testing stages

1.  **Unit tests:** Verify indicator calculations and every rule
    boundary.
2.  **Historical backtest:** Use correctly timestamped historical data.
3.  **Look-ahead-bias checks:** Ensure a signal only uses information
    available at its generation time.
4.  **Out-of-sample testing:** Reserve data not used during rule
    development.
5.  **Walk-forward or rolling validation:** Check whether performance
    persists across different periods.
6.  **Paper trading:** Generate live signals without risking money.
7.  **Operational validation:** Measure feed reliability, alert latency,
    duplicates, and missed signals.

Record sample size, win rate, loss rate, neutral rate, payout
assumptions, expected value, maximum losing streak, and results by
instrument/timeframe/session. Include transaction/execution limitations
where relevant. Do not optimize solely for historical win rate.

For a binary payout ratio `r` (net profit per unit stake on a win), the
simplified break-even win rate is `1 / (1 + r)`, before fees, execution
differences, and other costs. For example, if `r = 0.80`, the simplified
break-even rate is about 55.56%. This is a mathematical reference, not a
claim about any strategy.

------------------------------------------------------------------------

## 7. Technical Architecture

### 7.1 Recommended stack

  -----------------------------------------------------------------------
  Layer                               Recommendation
  ----------------------------------- -----------------------------------
  Frontend                            Next.js + TypeScript

  UI                                  Tailwind CSS + shadcn/ui

  Backend API                         Python FastAPI

  Strategy and indicators             Python

  Database                            PostgreSQL

  Background jobs                     Redis + Celery

  Scheduling                          Celery Beat or a simple scheduler
                                      for the earliest prototype

  Real-time dashboard updates         WebSockets or Server-Sent Events

  Charts                              TradingView Lightweight Charts

  Notifications                       Telegram Bot API; SMS provider
                                      later

  Packaging                           Docker and Docker Compose

  Deployment                          VPS or suitable cloud host

  Error monitoring                    Sentry or equivalent

  Metrics/logs                        Structured application logs and
                                      health metrics
  -----------------------------------------------------------------------

Use a **modular monolith** for the MVP. Keep clear module boundaries,
but do not introduce microservices until real scale or operational needs
justify them.

### 7.2 High-level component flow

`Market Data Provider(s) → Provider Adapters → Data Normalizer → Candle Store/Feed → Strategy Engine → Signal Validator → Signal Manager → Notification Queue → Telegram/SMS`

The dashboard reads from the backend API and receives live status
updates. Backtesting uses historical data and must not share unsafe
state with live monitoring.

### 7.3 Suggested backend modules

-   `providers/`: provider interfaces and individual adapters.
-   `market_data/`: normalization, candle validation, storage, and feed
    health.
-   `indicators/`: deterministic indicator implementations.
-   `strategies/`: strategy interface, implementations, parameters, and
    versions.
-   `backtesting/`: historical simulation and performance metrics.
-   `signals/`: candidate generation, validation, lifecycle, and
    deduplication.
-   `outcomes/`: expiry evaluation and result calculation.
-   `notifications/`: channel interface, Telegram, SMS, retry handling.
-   `monitoring/`: sessions, worker health, alerts, and diagnostics.
-   `api/`: REST endpoints and WebSocket/SSE routes.
-   `auth/`: authentication and authorization, even if the first
    deployment has one user.
-   `audit/`: immutable or append-only event records for important
    actions.

### 7.4 Provider adapter contract

Every provider adapter should implement a common interface, such as:

``` python
class MarketDataProvider:
    async def get_supported_instruments(self):
        ...

    async def get_historical_candles(self, instrument, timeframe, start, end):
        ...

    async def subscribe_to_updates(self, instrument, timeframe):
        ...

    async def health_check(self):
        ...
```

Only implement methods that the provider officially supports. If a
provider does not support streaming, use documented polling with rate
limits and appropriate latency expectations.

### 7.5 Normalized candle model

Use a canonical internal structure:

``` json
{
  "provider": "provider_id",
  "instrument": "EURUSD",
  "market_category": "forex",
  "timeframe": "5m",
  "timestamp": "2026-01-01T10:35:00Z",
  "open": 1.1000,
  "high": 1.1020,
  "low": 1.0990,
  "close": 1.1015,
  "volume": null,
  "is_complete": true
}
```

Use UTC internally. Store provider timezone/metadata when needed. Do not
assume all markets share identical session calendars, candle boundaries,
or price conventions.

------------------------------------------------------------------------

## 8. Data Model

Create migrations for at least the following entities:

  -----------------------------------------------------------------------
  Entity                              Purpose / key fields
  ----------------------------------- -----------------------------------
  `users`                             User identity, preferences,
                                      timezone

  `providers`                         Provider name, type, configuration
                                      reference, enabled status

  `instruments`                       Symbol, market category, display
                                      name, provider mapping

  `timeframes`                        Supported timeframe definitions

  `candles`                           Provider, instrument, timeframe,
                                      timestamp, OHLCV, completeness

  `strategies`                        Strategy identity, description,
                                      status

  `strategy_versions`                 Version, parameters, rule
                                      specification, approval state

  `monitoring_sessions`               Start/end time, selected
                                      instruments, status

  `signals`                           Strategy version, instrument,
                                      timeframe, direction, generated
                                      time, reference price, expiry,
                                      validation status

  `signal_events`                     Append-only lifecycle events and
                                      reason codes

  `signal_results`                    Evaluation price/time, result,
                                      calculation method

  `notification_channels`             Channel type, destination
                                      reference, enabled state

  `notification_attempts`             Signal, channel, attempt number,
                                      status, provider response metadata

  `backtest_runs`                     Strategy version, dataset, period,
                                      parameters, status

  `backtest_metrics`                  Sample size, win/loss/neutral
                                      counts, expectancy, drawdown/loss
                                      streak metrics

  `audit_logs`                        Important user/system actions
  -----------------------------------------------------------------------

### Database rules

-   Use stable UUIDs or equivalent identifiers.
-   Add unique constraints for candle identity and signal deduplication.
-   Store timestamps as timezone-aware UTC values.
-   Index candles by provider/instrument/timeframe/timestamp.
-   Index signals by generated time, instrument, strategy version, and
    status.
-   Keep strategy version and configuration snapshots on each signal.
-   Avoid storing API secrets directly in ordinary database columns.
    Store secret references or use a secure secret mechanism.
-   Define retention and cleanup policies before storing high-volume
    tick data.

------------------------------------------------------------------------

## 9. API Outline

The exact endpoint names may change during implementation, but the
backend should provide equivalent capabilities.

### Dashboard and settings

-   `GET /api/health`
-   `GET /api/dashboard/summary`
-   `GET /api/settings`
-   `PATCH /api/settings`
-   `GET /api/providers`
-   `POST /api/providers`
-   `POST /api/providers/{id}/test`

### Instruments and monitoring

-   `GET /api/instruments`
-   `POST /api/instruments`
-   `GET /api/monitoring/sessions`
-   `POST /api/monitoring/start`
-   `POST /api/monitoring/stop`
-   `GET /api/monitoring/status`

### Strategies and testing

-   `GET /api/strategies`
-   `POST /api/strategies`
-   `GET /api/strategies/{id}`
-   `POST /api/strategies/{id}/versions`
-   `POST /api/strategies/{id}/backtests`
-   `GET /api/backtests/{id}`

### Signals and outcomes

-   `GET /api/signals`
-   `GET /api/signals/{id}`
-   `GET /api/signals/{id}/events`
-   `GET /api/analytics/summary`
-   `GET /api/analytics/by-market`
-   `GET /api/analytics/by-strategy`

### Notifications

-   `GET /api/notifications/channels`
-   `POST /api/notifications/telegram/test`
-   `POST /api/notifications/sms/test`
-   `PATCH /api/notifications/channels/{id}`

Protect all state-changing endpoints with authentication and
authorization. Add pagination, filtering, validation, and rate limiting.

------------------------------------------------------------------------

## 10. Notification Message Specification

Example Telegram/SMS message:

``` text
MARKET SIGNAL — CALL / UP

Instrument: EUR/USD
Market: Forex
Provider: [Provider]
Timeframe: 5 minutes
Generated: 10:35:00 UTC
Reference price: [Price]
Expiry/evaluation: 5 minutes
Strategy: Trend Momentum
Version: 1.0
Signal ID: [Unique ID]

Data status: Valid
Manual decision required.
This is an informational signal, not a guarantee of outcome.
```

Requirements:

-   Include a unique signal ID.
-   Include the exact generation timestamp and timezone.
-   Include provider and instrument so the user can verify the matching
    market.
-   Include the signal's valid-until time or expiry.
-   Mark delayed or expired alerts as non-actionable.
-   Do not describe a signal as guaranteed, certain, or risk-free.
-   Keep SMS concise and avoid sensitive account information.

------------------------------------------------------------------------

## 11. Reliability and Safety Controls

Implement these controls before enabling live notifications:

-   Stale-data threshold per provider/timeframe.
-   Missing-candle detection.
-   Duplicate-signal prevention using an idempotency key.
-   Clock synchronization and UTC timestamps.
-   Bounded retries with exponential backoff.
-   Provider rate-limit handling.
-   Worker heartbeat and automatic restart.
-   Monitoring pause when data integrity fails.
-   Notification-delivery audit trail.
-   Clear system status: healthy, degraded, disconnected, paused.
-   Manual global kill switch to stop signal generation and
    notifications.
-   Configurable quiet hours.
-   Alert expiry and stale-notification suppression.
-   Backups and recovery procedure.

Never convert a provider outage into a false "no signal" result. Show
that monitoring is degraded or unavailable.

------------------------------------------------------------------------

## 12. Security Requirements

-   Keep provider credentials, Telegram bot tokens, SMS keys, and
    database credentials in environment secrets or a secrets manager.
-   Never commit `.env` files or credentials to source control.
-   Redact secrets, phone numbers, and sensitive provider payloads from
    logs.
-   Use HTTPS in production.
-   Require authentication for dashboard access.
-   Apply secure session handling and CSRF protections where applicable.
-   Validate and sanitize all inputs.
-   Use least-privilege database credentials.
-   Keep dependencies updated and scan for known vulnerabilities.
-   Restrict administrative controls to the owner.
-   Do not request or store broker passwords, withdrawal credentials, or
    unnecessary account access.
-   Do not store payment credentials or handle user funds.

------------------------------------------------------------------------

## 13. Deployment Architecture

For the MVP, deploy the modular application on a VPS using Docker
Compose.

Suggested containers:

1.  `frontend` --- Next.js web application.
2.  `api` --- FastAPI backend.
3.  `worker` --- Celery background worker for market monitoring and
    signal processing.
4.  `scheduler` --- Scheduled tasks, if separated from the worker.
5.  `redis` --- Queue and transient coordination.
6.  `postgres` --- Persistent application database.
7.  Optional reverse proxy --- HTTPS termination and routing.

Use persistent volumes for PostgreSQL. Configure automated backups,
restart policies, health checks, log rotation, and resource monitoring.

The system must continue monitoring if the user's phone or laptop is
offline. The user should be able to view the dashboard from a mobile
browser.

------------------------------------------------------------------------

## 14. Development Roadmap

These are planning estimates, not guarantees. Provider approval, API
limitations, data quality, and strategy research may change the
schedule.

### Phase 0 --- Product and strategy specification (2--4 days)

-   Confirm initial platform/data provider.
-   Select the first market category and instruments.
-   Select initial timeframes.
-   Write exact strategy rules or define research hypotheses.
-   Define signal expiry and outcome calculation.
-   Confirm notification destination and requirements.

**Deliverable:** Approved MVP specification and strategy research brief.

### Phase 1 --- Project foundation (3--5 days)

-   Create repository and project structure.
-   Set up Next.js and FastAPI.
-   Set up PostgreSQL and migrations.
-   Set up Redis and background worker.
-   Add authentication and environment configuration.
-   Build dashboard shell and health endpoint.

**Deliverable:** Running application foundation.

### Phase 2 --- Market-data integration (3--6 days)

-   Implement first official provider adapter.
-   Fetch historical candles.
-   Implement live subscription or documented polling.
-   Normalize provider data.
-   Validate timestamps, candle completeness, and duplicates.
-   Add provider health monitoring.

**Deliverable:** Reliable normalized data feed for the selected MVP
instrument(s).

### Phase 3 --- Strategy research and backtesting (5--10 days or longer)

-   Implement indicator library.
-   Implement a strategy interface.
-   Implement one documented candidate strategy.
-   Add unit tests for indicators and rule boundaries.
-   Build historical backtesting.
-   Add out-of-sample testing and look-ahead-bias checks.
-   Record performance metrics and assumptions.

**Deliverable:** Reproducible strategy test results. No strategy is
considered approved merely because it has been coded.

### Phase 4 --- Signal lifecycle (3--5 days)

-   Generate candidate signals.
-   Implement validation and rejection reason codes.
-   Implement deduplication and idempotency.
-   Store strategy-version snapshots.
-   Implement signal expiry and outcome evaluation.
-   Build signal history.

**Deliverable:** Auditable signal engine.

### Phase 5 --- Telegram notifications (1--3 days)

-   Create/configure Telegram bot.
-   Securely configure token and destination.
-   Add test-message flow.
-   Add templates, retries, and delivery logs.
-   Test duplicate and failed-delivery scenarios.

**Deliverable:** Reliable Telegram alerts.

### Phase 6 --- Dashboard and analytics (3--6 days)

-   Complete overview and live signals pages.
-   Add market/provider health page.
-   Add strategy configuration and version history.
-   Add signal history and filters.
-   Add analytics and charts.
-   Add monitoring controls and global pause.

**Deliverable:** Usable monitoring dashboard.

### Phase 7 --- SMS integration (1--3 days)

-   Verify SMS provider documentation, pricing, and local requirements.
-   Implement provider adapter.
-   Add opt-in settings and test-message flow.
-   Add delivery status and failure handling.

**Deliverable:** Optional SMS notifications.

### Phase 8 --- Deployment and paper trading (5--14 days initially, then ongoing)

-   Deploy with Docker.
-   Configure HTTPS, backups, health checks, and monitoring.
-   Run continuously in paper mode.
-   Compare signal timestamps with data-provider timestamps.
-   Measure alert latency and delivery reliability.
-   Review outcomes and investigate discrepancies.
-   Fix operational issues before considering any use with real funds.

**Deliverable:** Deployed, monitored paper-trading system with
documented operational results.

------------------------------------------------------------------------

## 15. Testing and Acceptance Criteria

The MVP is not complete just because the interface loads or a Telegram
message is sent.

### Data acceptance

-   Provider adapter uses documented and permitted access.
-   Candle timestamps are UTC and correctly aligned.
-   Missing, duplicate, stale, and out-of-order data are detected.
-   A provider outage changes system health to degraded/disconnected.
-   The strategy engine does not generate signals from invalid data.

### Strategy acceptance

-   Indicator calculations have unit tests.
-   Strategy rules are deterministic and documented.
-   Historical tests avoid look-ahead bias.
-   Strategy version is recorded for every signal.
-   Backtest assumptions and sample size are visible.
-   No profitability claim is made without adequate validation.

### Signal acceptance

-   Each signal has a unique ID.
-   Duplicate conditions do not create duplicate signals.
-   Signal generation time, reference price, provider, strategy version,
    and expiry are recorded.
-   Rejected signals have reason codes.
-   Expired alerts are not presented as actionable.

### Notification acceptance

-   Telegram test message works.
-   A valid signal is sent once per configured channel.
-   Retry logic does not create duplicate user alerts.
-   Failures are recorded and visible.
-   Secrets are not exposed in logs.
-   SMS is optional and independently configurable.

### Operational acceptance

-   Monitoring runs while the user's device is offline.
-   Worker failures are visible and recoverable.
-   The global pause stops signal generation.
-   Database backups can be restored.
-   Dashboard shows the last successful market-data timestamp.

------------------------------------------------------------------------

## 16. Suggested Repository Structure

``` text
trading-signal-app/
├── apps/
│   └── web/                    # Next.js frontend
├── services/
│   └── api/                    # FastAPI application
├── workers/
│   ├── market_monitor/
│   ├── signal_processor/
│   └── notification_worker/
├── packages/
│   └── shared-types/
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── strategy/
│   └── backtesting/
├── docs/
│   ├── PRD.md
│   ├── ARCHITECTURE.md
│   ├── DATABASE.md
│   ├── STRATEGY_SPEC.md
│   ├── API_SPEC.md
│   └── TESTING.md
├── infra/
│   ├── docker/
│   └── deployment/
├── scripts/
├── .env.example
├── .gitignore
├── docker-compose.yml
└── README.md
```

The coding agent may adjust this structure if it explains why and
preserves the module boundaries.

------------------------------------------------------------------------

## 17. Instructions for the AI Coding Agent

Use this document as the initial product and engineering specification.

### Working rules

1.  Do not attempt to build the entire product in one pass.
2.  First inspect the repository and report its current state.
3.  Produce a short implementation plan for the next phase before
    editing files.
4.  Implement one phase at a time.
5.  Do not invent provider API endpoints or assume unsupported
    integrations exist. Verify official provider documentation and
    clearly report blockers.
6.  Do not use unofficial scraping, private endpoints, or access-control
    workarounds.
7.  Do not add automated trade execution.
8.  Do not hardcode strategy rules before the product owner approves the
    strategy specification.
9.  Do not claim a strategy is profitable based on a small or in-sample
    backtest.
10. Add unit and integration tests with each relevant module.
11. Run tests, linting, and type checks before marking a task complete.
12. Update documentation and `.env.example` whenever configuration
    changes.
13. Keep secrets out of source control and logs.
14. Preserve UTC timestamps and data provenance throughout the system.
15. Use database migrations for schema changes.
16. Report completed work, files changed, tests run, test results, and
    known limitations at the end of each phase.

### First task for the coding agent

**Do not start implementing the full application yet.**

First:

1.  Read this `PLAN.md`.
2.  Ask for or identify the missing MVP decisions:
    -   First market-data provider/platform.
    -   First market category and instrument(s).
    -   Initial timeframe(s).
    -   Strategy rules or strategy research brief.
    -   Telegram destination setup.
    -   Deployment budget and hosting preference.
3.  Verify official API/data access for the proposed first provider.
4.  Produce:
    -   `PRD.md`
    -   `ARCHITECTURE.md`
    -   `DATABASE.md`
    -   `STRATEGY_SPEC.md` template
    -   `DEVELOPMENT_PLAN.md` with ordered tasks
5.  Present the proposed design and any blockers for approval before
    implementing Phase 1.

------------------------------------------------------------------------

## 18. Decisions Still Required from the Product Owner

The following are intentionally unresolved and must not be guessed by
the coding agent:

  -----------------------------------------------------------------------
  Decision                            Current status
  ----------------------------------- -----------------------------------
  Long-term markets                   Forex, synthetic indices, crypto,
                                      stocks, and/or commodities ---
                                      confirm priorities

  Initial market                      Not selected

  Initial data provider/platform      Not selected

  Initial instrument(s)               Not selected

  Initial timeframe(s)                Candidate: 1 minute and 5 minutes;
                                      confirm

  Trading strategy                    Requires research and approval

  Notification channels               Telegram first; SMS later

  User scope                          Personal use for MVP; confirm

  Hosting                             Cloud VPS recommended; confirm
                                      budget/provider

  Timezone display                    User preference to be confirmed;
                                      store all timestamps in UTC

  Signal outcome method               Must be defined per market and
                                      contract type
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 19. Definition of MVP Success

The MVP is successful when:

-   It reliably retrieves permitted market data for the selected initial
    market.
-   It detects data-feed problems and pauses signal generation when data
    is unreliable.
-   It evaluates one approved, deterministic strategy.
-   It records every candidate, accepted, and rejected signal with
    traceable reasons.
-   It sends timely Telegram alerts without duplicates.
-   It records signal expiry and outcomes using a documented method.
-   It displays monitoring health, signal history, and paper-trading
    statistics.
-   It runs on a hosted server without the user's device remaining
    online.
-   It does not execute trades or require broker trading credentials.

**Final product principle:** Build a reliable, measurable
signal-monitoring system first. Expand into more markets, providers,
strategies, and notification channels only after the first end-to-end
workflow is proven operational.
