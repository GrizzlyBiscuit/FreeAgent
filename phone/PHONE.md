# Phone

How the agent works with the user's paired phone through the app: the commands it can run, the data it can read, and the rules that keep it honest.

## Template — fill this in for your own device

- **Device:** [Make and model, e.g., "Pixel 9 Pro"]
- **App version:** [The companion app version, if known]
- **Default assistant:** [Whether the app is the device's default digital assistant]
- **Background:** [Whether the app is allowed to run in the background]

## What the phone exposes

The companion app advertises a set of commands, grouped by area (alarms, reminders, calendar, contacts, messages, calls, location, notifications, health, app, device state). See `COMMANDS-REFERENCE.md` for the full enumeration with argument schemas — fill in the counts and the behavior notes for your own device, because the exact set varies by phone and app version.

## Data sources

The phone exposes data sources (alarms, calendar, call log, contacts, geofences, health, location, notifications, reminders, SMS). Note here which ones are granted on your device and which are not — the agent must not assume a source is available until it has seen it work.

## Rules

- Reminders are saved as calendar events with alerts; alarms ring through the system Clock app. If the user says "alarm" or "wake me," use the alarm command, including for relative times.
- A list command shows only items the app itself created, not the system app's full list; the OS does not let apps read the other app's items.
- A send command works directly only when the app is the default assistant.
- A "send unconfirmed" or timeout result means the message may still send; do not resend automatically.
- A dial command places a call from the user's own phone with the user speaking; it is not the agent's calling tool for businesses.
- Geofences accept a daemon-kept payload for location reminders; the phone does not see that payload.
- Never read or surface personal message content from people the user knows. Flag only unknown-sender spam, scam, fraud, or phishing-style texts, and advise the user not to reply.
