# Injection Tracker v1.1 — installation and upgrade

Two independent parts: `frontend/` for GitHub Pages and `worker/` for Cloudflare. Do not upload the Worker folder, keys, installation code or backups into the public web directory. No changes to your domain or DNS are needed.

## Upgrade an existing v1.0 installation first

1. Export a JSON backup from each installed phone. Do not delete the Home Screen app, clear browser data, rotate the VAPID keys or change the setup code.
2. Extract this ZIP into a separate local directory. In the new `worker/` directory run `npx wrangler deploy --keep-vars`. The configuration retains `keep_vars`, disables preview URLs, and enables `fetch_redirect_error` (the tested runtime fix). No D1 migration or schema execution is necessary: the existing `devices` and `reminders` tables are sufficient. Verify the same Worker and database, cron every minute, and all three variables/secrets. `curl -s https://injection-tracker.nelson-b4d.workers.dev/` should report version 1.1 and `configured: true`.
3. In the **private** `injection-tracker-private` repository update all project files, preserving the folder layout. In the **public** `injection-tracker` repository replace the frontend files at the repository root. Publish the Worker first, then the frontend. Keep keys and backups out of both repositories. Remove the superseded v1.0 HTML file from the active public release if desired (Git history retains it). Do not change the app URL or manifest ID/scope.
4. Close and reopen the installed Home Screen app with an internet connection; an extra reopen may be needed for the service worker update. Confirm the footer shows v1.1 and verify synchronization and a test push. Existing local data and device registration use the same storage key and schema; no reinstall should be required.
5. Edit a dummy medication and enable **Repeat reminders until acknowledged**. Set the interval to 2 minutes for testing, with an initial alert a few minutes in the future. Save, lock the phone, confirm two separate alerts, open the app, and tap **Acknowledge reminder**. Confirm no additional alerts during at least two repeat intervals. Test recording an injection during a separate reminder cycle, JSON export/restore with dummy data, and the next recurrence. Remove dummy schedules when done. Use only verified prescribed schedules for real medication.

Existing medications keep their original single-reminder behavior until repeats are enabled per medication. The interval defaults to 10 minutes when enabled. Repeats end at acknowledgment, 24 hours after the first scheduled alert, or the start of the next recurrence's reminder window, whichever occurs first. Opening or dismissing a notification is not acknowledgment. The app queues acknowledgments locally when offline; until Cloudflare receives them, reminders may continue. An already dispatched notification may still arrive after acknowledgment. No actual alarm sound or guaranteed delivery is provided by iOS Web Push.

The following sections are for a new installation or reference; existing users do not need to recreate infrastructure.

## 1. Add a private installation code

On your Linux terminal run `openssl rand -hex 24`. Save the resulting code in your password manager alongside the VAPID keys. In Cloudflare → Workers & Pages → injection-tracker → Settings → Variables and Secrets, add a **Secret** named `SETUP_CODE`, paste that code and deploy/save. Do not send the code to anyone or commit it to GitHub. The app asks for this only during first registration (or if registration must be recreated). Existing registered devices use a randomly generated device credential. A backup includes this credential so it can transfer the existing subscription; treat the backup as sensitive.

Your existing `VAPID_PUBLIC_KEY` (Text), `VAPID_PRIVATE_KEY` (Secret), `DB` binding and every-minute Cron Trigger remain in place.

## 2. Deploy the Worker using Wrangler

Extract this ZIP to a local directory. Open a terminal in the extracted `injection-tracker-v1.1/worker` directory (not the public GitHub repository).

```sh
npx wrangler@4 login
npx wrangler@4 d1 execute injection-tracker-db --remote --file=./schema.sql
npx wrangler@4 deploy --keep-vars
```

Approve npm installation if prompted. Browser login should select the Cloudflare account in which the existing Worker and D1 database were created. The SQL only creates tables if absent. The Wrangler configuration contains the existing database ID, binding and one-minute cron schedule. `--keep-vars` preserves your dashboard text variables; secrets are kept by Wrangler. Confirm the Worker is the existing `injection-tracker`, not a new service. Verify the three runtime variables and DB binding after deployment. Never put private keys or installation codes in Wrangler configuration.

The existing Hello World Worker may log scheduled handler errors until this deployment completes. After deployment, open:

- https://injection-tracker.nelson-b4d.workers.dev/ — should show `configured: true` and version 1.1.
- https://injection-tracker.nelson-b4d.workers.dev/public-key — should return the public key only.

If `configured` is false, verify the three exact variable names and that they exist in Production. Check Worker logs for errors, without posting private values. Cron changes may take up to 15 minutes to propagate.

## 3. Publish the frontend

Copy **the contents of `frontend/`** to the root of the public `ardea-apps/injection-tracker` GitHub Pages repository, keeping all filenames and structure. Commit and push. The two HTML files are byte-identical. No keys need to be embedded; the app fetches the public key from the Worker. Verify https://apps.garcez.net/injection-tracker/ loads. Do not add this app to your public app index unless desired. The URL is public but records are not hosted there.

## 4. Install and test on iPhone

Use Safari to open the app. Share → Add to Home Screen (enable Open as Web App if offered). Open the new icon. Add a test medication schedule. Open Settings & backup, enter the installation code, tap Enable / reconnect reminders, and allow notifications. Send a test notification. Confirm actual delivery (including while locked; allow notifications in iPhone settings and check Focus). Test an actual scheduled alert by selecting a first date/time at least a few minutes in the future and a reminder lead that leaves its alert in the future. Close app, lock phone and verify delivery. Edit reminder lead and verify the next alert changes. Test export and restore with dummy data before entering real medication information. Remove the dummy schedule and turn off reminders on the test phone when done. Set up the wife's phone separately using the same installation code.

## Operational limits and security

- The Worker stores only device subscription, opaque schedule ID, recurrence, time zone, reminder lead, and technical delivery state; not medication names, dose, sites or history. Timing itself is private information. Generic lock-screen messages do not identify the medication.
- The setup code is a high-entropy shared registration secret. Registered devices use a random 256-bit bearer token (hash stored in D1). A restored backup with that token can replace a subscription; keep backups private. Do not reconnect the old phone after transferring. A lost phone with local credentials should be removed/revoked administratively if needed. No user accounts or remote wipe are implemented.
- New/edited schedules arm only future reminders. If the alert time already passed, the next recurrence is armed; no immediate catch-up alert. Recording a new injection with the matching scheduled date can acknowledge the active or upcoming occurrence; it does not alter the prescribed recurrence. No medical dosing decisions are made by this app.
- The selected time zone remains fixed until edited and observes DST. Monthly dates clamp to the last day when necessary. A nonexistent DST local time shifts forward by the gap; ambiguous fall-back time uses the earlier instance. Actual injection history is displayed in the phone's current time zone. 
- Web Push requires network access, OS permission and an active subscription. Acceptance by the push provider is not proof of display or delivery. iOS and Cloudflare may delay or miss notifications. Do not rely on this as the sole medication safeguard. An unsynchronized offline schedule change leaves the previous server schedule active until the app is online and synchronizes.
- Cron claims due rows and retries temporary failures with a lease; stable tags/topics reduce duplicate displays, but exactly-once delivery is not guaranteed. Expired or rejected subscriptions require reconnecting. The app only reports server acceptance, not confirmed display. 
- Cloudflare Free cron CPU limit is 10 ms; this version is designed for small personal usage, but actual Cloudflare CPU usage and iPhone delivery must be measured. A paid Workers plan may be needed if crypto or schedule processing exceeds the limit. See https://developers.cloudflare.com/workers/platform/limits/ .
- Local storage is not permanent: clearing Safari/app data or uninstalling can remove records. Export after changes. JSON is not encrypted by the app. Store securely in a protected location. The app does not automatically copy records to the cloud.
- GitHub Pages hosts only static code. Do not modify the app origin or folder without updating the backend CORS allowlist and testing the service-worker scope. On version upgrades, change the service-worker cache name.

## Validation performed

`node test/test.mjs` (Node 22.13+ with node:sqlite) tests recurrence, DST, monthly dates, reminder lead, Web Push encryption/decryption and VAPID signature, device authentication, sync, dispatch and duplicate guard using in-memory SQLite and mocked push. The v1.1 tests also exercise repeat dispatch, cycle expiry, backward-compatible sync, authenticated occurrence-specific acknowledgment, and idempotence with the unchanged v1.0 database schema. Browser smoke testing was blocked by the local browser policy, and v1.1 has not been deployed or tested on an iPhone. Run from the extracted root. Cloudflare documentation: https://developers.cloudflare.com/workers/wrangler/configuration/ and https://developers.cloudflare.com/workers/configuration/cron-triggers/ . Encryption standards: RFC 8291 and RFC 8292.
