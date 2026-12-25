# AftabParast

**Bilingual, local-first privacy controls for Chromium-based browsers.**

Version **0.2.0 (experimental)**. AftabParast provides optional JavaScript-level controls for selected Canvas 2D and WebGL fingerprint readout APIs. The popup supports English and Persian (RTL).

## Current capabilities
- Canvas 2D readout/export perturbation module.
- WebGL `readPixels` perturbation for supported unsigned-byte buffers.
- Per-module enable/disable controls.
- English/Persian interface with RTL layout.
- Local-only settings; no analytics, telemetry, remote code, or external network requests.
- Optional website permissions requested only when the user enables protection.

## Security and privacy model
AftabParast does not claim anonymity, undetectability, or protection against browser-engine-level fingerprinting. Page-world JavaScript patches are detectable, can be bypassed, and may conflict with sites. Do not use this extension as a substitute for browser updates, isolation, or a hardened browser configuration.

The extension stores only its own preferences in `chrome.storage.local`. Canvas/WebGL data is processed in memory by the page-world guard and is not transmitted or persisted by this extension.

## Install
1. Extract the release archive.
2. Open `chrome://extensions`.
3. Enable Developer mode.
4. Select **Load unpacked** and choose the folder containing `manifest.json`.
5. Select English or فارسی in the popup.
6. Enable protection only after reviewing the optional all-sites permission prompt. Reload existing tabs.

Compatibility depends on the exact Helium/Chromium build and must be tested. The extension requires Manifest V3 dynamic content-script registration with `world: MAIN`.

## Validation
```sh
node --check src/service-worker.js
node --check src/popup.js
node --check src/options.js
node --check scripts/canvas-guard.js
node --check scripts/webgl-guard.js
node --test tests/*.test.mjs
```

## Roadmap (not yet implemented)
- Per-site allow/deny rules with narrow optional host permissions.
- Permission and protection diagnostics.
- Audio fingerprint surface research and isolated opt-in prototype.
- Browser compatibility matrix and real-browser regression tests.
- Independent security/privacy review before stable release.

## Project principles
Least privilege, local-first processing, explicit controls, reproducible tests, and no unsupported privacy claims.

MIT License.
