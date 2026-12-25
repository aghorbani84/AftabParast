# AftabParast

**Local-first privacy controls for Chromium-based browsers · v0.3.0 (experimental)**

Bilingual English/Persian (RTL) Manifest V3 extension with opt-in page-world fingerprint-surface mitigations and browser-native network rules.

## Implemented in 0.3.0
- Canvas 2D selected readout/export perturbation.
- WebGL/WebGL2 readPixels perturbation for supported unsigned-byte arrays.
- Audio AnalyserNode output perturbation (frequency/time-domain byte and float methods); playback graph is not modified.
- Dynamic Declarative Net Request rules for a small built-in tracker endpoint list.
- Optional ETag and Last-Modified response-header removal where Chromium permissions/API support it.
- User-managed hostname exceptions for network rules.
- English/Persian options dashboard and local settings.
- No analytics, telemetry, remote code, or extension-initiated network requests.

## Explicit limitations
No User-Agent/Client Hints spoofing, font enumeration defense, ClientRects defense, WebRTC leak prevention, MediaDevices spoofing, timezone/screen spoofing, cookie isolation, WebSocket filtering, first-party isolation, or browser-engine fingerprint resistance. Audio protection does not cover OfflineAudioContext rendering. The tracker list is intentionally limited.

Page-world patches are detectable and bypassable and may break site functionality. DNR behavior and response-header access vary by Chromium build and permissions. Helium browser E2E compatibility has not been independently verified.

## Install
Download and extract the release ZIP. On Linux, run `bash install.sh` from the extracted project folder; then open `chrome://extensions`, enable Developer mode, choose **Load unpacked**, and select the installed directory printed by the installer. Alternatively, load the extracted folder directly. Review optional all-sites permission before enabling protection.

## Validate
```sh
node --check src/service-worker.js
node --check src/popup.js
node --check src/options.js
node --check scripts/canvas-guard.js
node --check scripts/webgl-guard.js
node --check scripts/audio-guard.js
node --test tests/*.test.mjs
```

MIT License. See `LICENSE`.
