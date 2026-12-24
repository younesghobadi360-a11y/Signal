# ABF Gold Signal AI — architecture scaffold

## Product scope
- Instrument: XAUUSD only.
- Direction: BUY and SELL alerts.
- Clients: Windows browser extension/desktop capture and Android capture app.
- Output: Telegram messages only; no broker execution in this phase.
- Capture: user-authorized screenshot capture from an arbitrary chart website.
- Analysis priority: structured OHLC from an approved site adapter when available; chart vision is a fallback and must include confidence checks.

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

## Open integration detail
The target chart website has not yet been provided. A generic screenshot can be ingested, but reliable automatic interpretation requires a website-specific adapter and sample screenshots at known symbol/timeframe/zoom settings.
