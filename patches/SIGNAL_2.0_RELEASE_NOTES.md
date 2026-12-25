# Signal 2.0.0 — UI Preview

## UI changes
- Added a Home dashboard as the startup page.
- Added five-item bottom navigation: Home, Signals, Chart, News, Performance.
- Added a right-side glass-style settings drawer.
- Grouped general preferences and Telegram credentials inside the drawer.
- Moved economic-news preferences and the news preview/send workflow to the dedicated News tab.
- Reduced visible theme choices to Gold, Midnight, and Light, with legacy theme-name migration.
- Added a persistent Compact mode preference.
- Added dashboard summary cards, recent-trade preview, Internet and Telegram configuration indicators.
- Added shared toast feedback and subtle transitions, with reduced-motion support.

## Compatibility
- Preserved existing trade records and their LocalStorage keys.
- Preserved the original signal construction, sending, chart, pip calculation, statistics, and Android bridge code paths.
- Existing saved themes are mapped to supported themes at startup.

## Validation and limitations
- JavaScript syntax checks: passed.
- Core tests: 7/7 passed.
- Chromium interaction smoke tests: passed for the new navigation and settings flow.
- Native Android APK build and live Telegram tests remain pending.
