---
name: pr-review
description: PR review checklist for Loggd (Manifest V3 browser extension for Letterboxd/IMDb/TMDB/RT/Metacritic).
---

# PR Review Checklist — Loggd

Review the PR against the entire extension codebase (it is small enough to read in full):

1. **Manifest V3 & Permissions**
   - Verify `manifest.json` is valid MV3 and requests the minimum permissions needed (`storage`, `activeTab`, `scripting`).
   - Check that all referenced icons, popup files, and scripts exist and comply with MV3 CSP (no inline scripts or `eval`).

2. **Content Script & Popup Correctness**
   - Trace `detect.js` and `popup.js` across supported movie/streaming sites and non-movie tabs (including `chrome://` or restricted pages where `chrome.scripting.executeScript` throws).
   - Check DOM scraping selectors, URL construction, and async race conditions when switching tabs or searching rapidly.
   - Verify graceful handling when `keys.js` is missing, TMDB returns an error/rate-limit, or no streaming providers exist.

3. **Security & Secrets**
   - `keys.js` and real API keys must NEVER be committed (only `keys.example.js` with empty key).
   - No unsafe `innerHTML` with untrusted API/page strings (prevent XSS in `popup.html`).

4. **UX & Cross-Browser Hygiene**
   - Check popup layout, keyboard/focus usability, and Chrome/Safari WebExtension API compatibility.
