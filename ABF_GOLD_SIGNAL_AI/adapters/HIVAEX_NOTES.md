# HivaEx chart adapter — discovery notes

Target website supplied by project owner: https://hivaex.ir/

## Current findings
- The public homepage could be opened by a web fetch, but returned no readable page lines or chart markup. This does not establish whether the authenticated dashboard exposes a chart or a data feed.
- Public third-party descriptions and social posts indicate HivaEx has offered gold-related instruments/markets, including a gold-ounce market and bullion quotation. These sources do not establish the exact current chart symbol, price units, contract specification, timeframe controls, or permitted programmatic access.
- Do not assume the displayed instrument is spot XAUUSD. It may be a platform-specific gold-ounce or bullion quote. Confirm symbol, unit, quote currency, and contract multiplier from the authenticated chart UI.

## Required owner-provided evidence
1. Direct URL of the chart page after login (remove personal/session tokens and query secrets before sharing).
2. Screenshot showing the full chart, visible instrument name, timeframe, price axis and latest quote.
3. If possible, one screenshot with the timeframe menu open and one with instrument details/contract specification.
4. Confirm whether the owner authorizes local screenshot capture from their own logged-in browser.

## Adapter implementation gates
- Inspect browser DOM/canvas and network activity only in the owner's browser session and only for data the site makes available to that user. Do not bypass authentication, access controls, or anti-bot protections.
- Prefer an officially documented/exportable OHLC feed or a permitted visible-page data source.
- If only pixels are available, calibrate vertical price axis from multiple labels and validate candle geometry. Reject low-confidence frames.
- Map platform-specific gold quote to a canonical internal instrument only after unit/contract verification. Keep the platform-native symbol in all signal records.
- Never label a HivaEx-specific gold quotation as XAUUSD unless the contract specification confirms equivalence.

## Initial status
Adapter status: BLOCKED pending authenticated chart URL and representative screenshot.
No HivaEx credentials, cookies, account data, or session tokens should be sent to the project team or committed to GitHub.


## Owner-provided chart screenshot — 2026-12-24
The project owner supplied a mobile-browser screenshot of the authenticated chart page.

Observed directly in the screenshot:
- Page path: `/ounce/` (browser address shows `hivaex.ir/ounce/`).
- Chart title: `انس (XAU)` (gold ounce / XAU label).
- Selected timeframe: `1m`.
- Chart style: candlesticks, with the price scale on the right.
- Visible quote at capture time: `3,649.26`.
- Visible chart high/low markers: `3,649.26` and `3,636.14`.
- A separate horizontal green level is marked at `3,632.98`.
- The screenshot shows a live-candle countdown near the quote, but it does not establish a stable feed/API.

Interpretation and constraints:
- This confirms a user-visible gold-ounce chart and gives the first adapter calibration sample.
- It does **not** establish quote currency, unit precision, contract multiplier, whether the quote is globally equivalent to spot XAUUSD, or whether OHLC data is programmatically accessible.
- Treat `HIVAEX:OUNCE:XAU` as a provisional platform-native instrument identifier. Do not normalize to `XAUUSD` until instrument specifications are verified.
- A single screenshot is insufficient to validate OCR/candle extraction or generate a tradable signal. Capture additional screenshots at different timeframes and chart positions, and compare extracted candles/prices against the visible UI.

## Updated status
Chart discovery is no longer blocked on the first screenshot. The next gate is to inspect the chart's timeframe/instrument menus and determine whether the owner's browser exposes permitted OHLC data; otherwise implement screenshot-based extraction with confidence checks.
