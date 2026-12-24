# ABF Gold Signal AI — architecture scaffold

## Product scope
- Instrument selection: TradingView listing `FOREXCOM:XAUUSD` (user-selected). Preserve this exact source ticker in every bar and signal; do not silently substitute another broker's XAUUSD feed.
- Direction: BUY and SELL alerts.
- Clients: Windows browser extension/desktop capture and Android capture app.
- Output: Telegram messages only; no broker execution in this phase.
- Capture: user-authorized screenshot capture from an arbitrary chart website.
- Market data: live OHLC/tick ingestion for the selected `FOREXCOM:XAUUSD` listing is the primary path, subject to a permitted provider connection and verified real-time status. TradingView chart display is not itself a general-purpose data API; use an authorized feed/API or a user-authorized TradingView alert/webhook workflow where applicable. Chart vision remains fallback only.

## System components
1. Capture clients
   - Windows: Chromium extension with active-tab capture and site adapter interface.
   - Android: native foreground capture using Android MediaProjection, with a persistent user-visible notification and explicit consent.
2. Ingestion API
   - HTTPS, API key/JWT authentication, size/type validation, rate limiting, capture metadata.
3. Chart vision and adapters
   - Per-site adapter identifies symbol, timeframe, price scale, chart viewport and candle geometry.
   - OCR reads axis labels; image processing detects candle bodies and wicks.
   - Reject frame when symbol/timeframe/price scale is uncertain, chart is occluded, or confidence is below threshold.
   - Prefer a site's permitted OHLC stream/export over reconstructing prices from pixels.
4. Analysis engine
   - XAUUSD allowlist.
   - Timeframe-specific strategy configuration.
   - Confirmations: liquidity sweep, BOS, CHOCH, FVG, IFVG, order block, supply/demand, Fibonacci, EMA, RSI divergence.
   - Configurable minimum confirmations; signals require closed-candle confirmation by default.
5. Signal service
   - Idempotency key (symbol + timeframe + setup + candle time).
   - Explicit states: candidate, confirmed, expired, invalidated, sent.
   - Entry reference, invalidation/stop, targets, RR and risk notes.
6. Telegram delivery
   - Bot token in server-side secret storage only.
   - Allowlist destination chat IDs.
   - Retry with backoff and delivery audit.
7. Operations
   - Backtesting, paper-alert mode, signal journal, monitoring and health checks.

## Safety and reliability gates
- Do not infer a price from a screenshot unless axis calibration and symbol metadata are validated.
- Never send an alert when screenshot/OHLC data is stale, incomplete or ambiguous.
- Do not claim a target/stop is guaranteed. Alerts are informational, not investment advice.
- Keep trading execution disabled; no broker credentials or order endpoints in this phase.
- Validate strategy out-of-sample and paper-trade before enabling live alerts.

## Delivery phases
- Phase 0: identify target chart website and assess allowed access methods.
- Phase 1: repository integration, API contract, Telegram delivery and signal journal.
- Phase 2: Windows capture extension and site-specific chart adapter.
- Phase 3: Android MediaProjection client.
- Phase 4: complete SMC/technical strategy modules and backtest.
- Phase 5: controlled paper-alert pilot and monitoring.

## Market-data integration — selected listing
- User selected TradingView symbol: `FOREXCOM:XAUUSD`.
- Canonical internal key: `XAUUSD`; source identity: `FOREXCOM:XAUUSD`.
- Required intervals initially: 1m, 5m, 15m, 1h, 4h; expand only after feed validation.
- Normalize incoming records to UTC timestamps and decimal prices; validate monotonic timestamps, OHLC invariants (`high >= max(open, close)`, `low <= min(open, close)`), duplicate bars, gaps, and stale-feed age.
- Build higher timeframes from the validated 1m stream only when the provider does not supply them; compare aggregation against provider bars during validation.
- Store raw provider payload, normalized candles, source timestamp, receive timestamp, feed status/delay flag, and symbol mapping for audit.
- Do not scrape private TradingView websocket/session endpoints or reverse-engineer undocumented endpoints. TradingView states it does not currently offer a general API for retrieving market data/indicator values. Confirm the specific FOREX.com listing is real-time in the user's TradingView account and obtain data through an authorized provider integration.
- Fail closed: if the selected listing cannot be accessed through a permitted real-time feed, mark the system `DATA_UNAVAILABLE`; do not silently fall back to HivaEx or a different XAUUSD source.

## Open integration detail
The selected listing is known, but a production OHLC stream/API credential or provider contract has not yet been connected. Confirm real-time entitlement/status and the permitted delivery mechanism before enabling live alerts. HivaEx screenshot capture remains a separate optional comparison source, not the primary signal feed.
