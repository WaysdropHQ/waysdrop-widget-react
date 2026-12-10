# Changelog

## 0.2.0 (2026-12-10)

- `onError` option: the widget's `error` event now reaches React (`on("error")` is typed as a string).
- `WaysdropPayment` gains optional `checkoutSessionId` and `pollAfterMs` (sent by `/widget/payment/status`).
- Fix: a widget whose effect was cleaned up while `widget.js` was still loading (React StrictMode, fast prop changes) no longer boots and leaks; it is destroyed.
- The embed now posts events only to the embedding page's origin (waysdrop-web #164). Embeds that load `widget.js` are unaffected.

## 0.1.0

- First release.
