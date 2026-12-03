# Injection Tracker — everyday use

## One-time setup (with help)

Open the app using its Home Screen icon. Tap Add medication, enter the name, optional dose, first scheduled date, time, repeat interval, and the sites approved by the prescriber. Choose when to receive the reminder (default: 60 minutes). Save. In Settings & backup, enter the installation code, enable reminders, allow notifications, and send a test. Confirm the notification actually appears. Keep your prescribed schedule independently.

## Record an injection

Open the app, tap Record injection under the medication, check the actual date/time, select the site used, and tap Save injection. The previous site is shown on the main screen. Optional scheduled date and notes help keep records. Use Injection history to review or correct a record. The app does not advise which site or dose to use.

## Change a reminder

Tap Edit beside the medication and change the number of minutes before the injection. Save. This setting applies to every future recurrence until changed again. Confirm Reminders synchronized; if not, open Settings & backup and reconnect. If the next alert time is already past, the first newly armed reminder is for the next recurrence. Changes do not alter past records.

## Repeat reminders (v1.1)

Edit the medication, enable **Repeat reminders until acknowledged**, and set the number of minutes between reminders (10 by default). Save and check synchronization. This is optional and remains set until changed. Repeats start at the first alert and stop after 24 hours or before the next cycle, if sooner. When an alert arrives, tap it to open the app. Tap **Acknowledge reminder** to stop repeats without recording an injection, or record the actual injection with its matching scheduled date. Acknowledgment does not mean the injection was taken. If the app says acknowledgment is pending, reconnect to the internet and synchronize; repeats may continue until the server confirms. Simply seeing or dismissing the notification does not stop repeats. An already sent notification might still arrive.

## Save a backup

Open Settings & backup → Export JSON backup. Save the JSON file to a secure location (e.g., protected iCloud Drive folder). Repeat after important changes or new records. The file contains medical history and potentially a device recovery credential; do not share it.

## Restore on another phone

Install the app from Safari using Add to Home Screen. Open Settings & backup → Restore JSON backup, choose the file, confirm replacement, then Enable / reconnect reminders and grant permission. If asked, use the original installation code. Send a test and confirm it arrives. Reconnecting replaces the prior phone's subscription for the same restored device credential. Do not reconnect the old phone afterward. If backup lacked a device credential, the old subscription may need to be disabled separately.
