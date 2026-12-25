# Signal 2.0 UI migration patch

The repository currently stores the Android source as `signal-app-test.zip`. To preserve the existing release workflow and avoid duplicating the full project tree, this branch contains a compressed patch for the source archive.

## Apply locally

1. Download `signal-app-test.zip` from the repository root and extract it to a clean directory.
2. Download `signal-v2-ui.patch.gz.b64` from this folder.
3. Decode and decompress it:
   ```sh
   base64 -d signal-v2-ui.patch.gz.b64 | gzip -d > signal-v2-ui.patch
   ```
4. From the extracted project root, apply:
   ```sh
   patch -p1 < signal-v2-ui.patch
   ```
5. Run the tests and build the Android debug APK before distributing.

The patch changes the UI asset `app/src/main/assets/index.html`; the original Android bridge, Java sources, core.js, and trade storage remain intact.

## Validation performed
- Inline JavaScript syntax checks passed.
- Core tests passed (7/7).
- Chromium UI smoke tests passed for Home, navigation, drawer, News settings relocation, calculator shortcut, and Compact mode.

A native Android build and live Telegram/news delivery tests are still required.
