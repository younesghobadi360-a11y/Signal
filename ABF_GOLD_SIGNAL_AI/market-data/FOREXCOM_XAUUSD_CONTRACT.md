# FOREXCOM:XAUUSD live data adapter contract

Status: implementation contract; no live feed is connected yet.

## Source identity
- Provider listing selected by owner: TradingView `FOREXCOM:XAUUSD`.
- Internal instrument key: `XAUUSD`.
- Always retain `source_symbol=FOREXCOM:XAUUSD` and `source_provider` on every record.
- Never substitute HivaEx `انس (XAU)`, OANDA, FX_IDC, COMEX futures, or another broker feed without an explicit configuration change.

## Important TradingView limitation
TradingView's public support documentation says it does not currently provide a general API for retrieving market data or indicator values. The chart widget/library is not a market-data feed. Do not scrape undocumented/private chart websocket endpoints, reuse browser session cookies, or bypass account controls.

The production adapter must connect to a documented, authorized market-data API/feed that explicitly supports the FOREX.com XAUUSD listing and states whether quotes are real-time or delayed. A TradingView alert/webhook can be an auxiliary event channel, but it is not a replacement for a complete OHLC stream unless the user configures and validates alert logic for every required event.

## Normalized candle schema
```json
{
  "source_provider": "authorized_provider_name",
  "source_symbol": "FOREXCOM:XAUUSD",
  "instrument": "XAUUSD",
  "timeframe": "1m",
  "timestamp": "2026-12-24T17:00:00Z",
  "received_at": "2026-12-24T17:00:01Z",
  "open": "3648.90",
  "high": "3649.40",
  "low": "3648.70",
  "close": "3649.26",
  "volume": null,
  "is_closed": false,
  "is_realtime": true
}
```

Prices are decimal strings at the ingestion boundary to avoid binary floating-point serialization errors. Convert to Decimal internally.

## Required validation
1. Reject unknown source symbols and unsupported timeframes.
2. Reject invalid OHLC geometry and non-monotonic timestamps.
3. Deduplicate by (source, symbol, timeframe, candle timestamp).
4. Track exchange/provider timestamp separately from server receive timestamp.
5. Mark feed stale when the latest update exceeds a configurable threshold; never issue a live signal from stale data.
6. Do not analyze an open candle for final confirmation by default. A provisional preview may be shown separately.
7. Compare a sample of provider bars against the selected TradingView chart manually before paper-alert pilot; record timezone, session, spread/quote convention and delay status.
8. Keep bid/ask or spread separately if the provider supplies them; do not assume candle close is an executable fill.

## Initial intervals
`1m`, `5m`, `15m`, `1h`, `4h`.

## Fail-closed behavior
If an authorized real-time feed for the exact selected listing is not configured, service status is `DATA_UNAVAILABLE`. No silent fallback to another gold symbol or to HivaEx is permitted.

## Credentials
Provider API keys belong in server-side environment/secret storage only. Never commit credentials or request the user's TradingView password, cookies, or session tokens.
