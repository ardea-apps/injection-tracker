# Changelog

## v1.1 — 2026-12-03

- Optional per-medication repeated reminders, default interval 10 minutes, configurable from 1 to 1440 minutes.
- Occurrence-specific acknowledgment and acknowledgment when recording a matching new injection; offline acknowledgments queued until synchronization.
- Repeat cycle bounded to 24 hours or next recurrence, whichever occurs first.
- Existing v1.0 storage, device credentials, D1 schema and syringe icons retained.
- Cloudflare compatibility flag `fetch_redirect_error`, `preview_urls: false`, and `keep_vars: true` included.
- Updated PWA cache, versioned modules, identical HTML entry files and upgrade instructions.
- Local backend tests passed; Chromium UI smoke test blocked by environment policy; production v1.1 and iPhone delivery not yet tested.

## v1.0 — 2026-12-03

- Large white syringe on teal Home Screen and notification icons (180, 192 and 512 px).
- Initial frontend and Cloudflare Worker release.
- Multiple medications, persistent per-medication recurring schedules and reminder lead.
- Configurable injection sites, last-site display, history and correction.
- JSON backup and restoration, offline Home Screen PWA.
- Device-authenticated reminder synchronization, encrypted Web Push, test and status.
- D1 schema, Wrangler configuration, one-minute scheduler and local test suite.
- Production deployment and iPhone delivery testing remain pending.
