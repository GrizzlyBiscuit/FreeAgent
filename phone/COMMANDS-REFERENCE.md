# Phone commands reference

<!-- TEMPLATE. Enumerate the commands your paired phone actually advertises, with their argument schemas and behavior notes. The exact set varies by phone and app version — run the device describe command and record what it returns. Do not copy another agent's enumeration. -->

## How to enumerate

Run the device describe command for your paired phone and record: the device (model, OS, online state), the app version, the setup actions available, and every command grouped by area. Note any discrepancy between the count the device reports and the commands actually returned.

## Commands by group (fill in from your own device)

- **Alarms:** [e.g., `alarm.set`, `alarm.list`, `alarm.update`, `alarm.dismiss`, `alarm.dismiss_all`]
- **Reminders:** [e.g., `reminder.set`, `reminder.list`, `reminder.update`, `reminder.dismiss`, `reminder.dismiss_all`, `reminder.snooze`]
- **Calendar:** [e.g., `calendar.search`, `calendar.events.create`, `calendar.events.delete`, `calendar.events.update`, `calendar.reminders.list`, `calendar.reminders.remove`, `calendar.reminders.set`]
- **Contacts:** [e.g., `contacts.search`, `contacts.create`, `contacts.update`, `contacts.delete`]
- **Messages:** [e.g., `message.search`, `message.send`, `message.attachment.get`]
- **Calls:** [e.g., `phone.dial`, `call_log.search`]
- **Location / geofences:** [e.g., `location.get`, `geofence.set`, `geofence.list`, `geofence.remove`]
- **Notifications:** [e.g., `notifications.get`, `notifications.action`]
- **Health:** [e.g., `health.backfill`]
- **App:** [e.g., `app.info`, `app.update.check`, `app.update.start`, `assistant.set_default`, `background.session`, `invite.upsell`, `shortcut.add_home`, `subscriptions.upgrade`]
- **Device state:** [e.g., `battery.get`, `network.state`]

## Behavior notes (fill in from your own device)

- Which permissions are granted and which are not.
- Which data sources exist and their sync state.
- Any command the documentation mentions that your device does NOT advertise (treat it as unavailable unless a live describe proves otherwise).
- Any count discrepancy between what the device reports and what describe returns.
