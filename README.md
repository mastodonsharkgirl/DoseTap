# DoseTap

**Android & Wear OS · Product design and engineering · 2.0 beta**

I built DoseTap around one question people ask after a reminder disappears. *Did I log this already?* A home-screen widget shows the last check-in time beside the next open slot. One tap records a morning or evening medication check-in without opening the app.

![DoseTap beta with a morning check-in at 08:12, an editable history, a two-button Android widget and the Wear OS companion](preview.png)

*Beta test renders with sample data. A check-in records what someone reported. An empty slot means the app has no confirmation.*

## When the watch goes offline

I wanted the watch to stay useful away from the phone. After the first sync, it can issue local reminders and queue check-ins. The difficult part is what happens when the two devices disagree.

Imagine a watch records an evening check-in offline. Before it reconnects, someone marks that slot as skipped on the phone. Letting the last arriving message win would silently erase a deliberate edit. DoseTap keeps the phone entry and flags the watch entry for review. The trade-off is an extra decision when records conflict.

## Three cases I designed tests around

| Scenario | Expected result |
| --- | --- |
| A check-in is tapped twice | The day still shows one entry for that slot. |
| A 9 pm entry is corrected to 12:15 am the next day | The entry stays with the intended evening and shows a 195-minute delay. |
| The same watch event arrives again | The phone acknowledges it without adding another entry or raising a false conflict. |

## What I built

- **Android and Wear OS** share Java logic for scheduling and check-ins. The phone adds an editable calendar and a seven-day view. The watch uses the Wear OS Data Layer.
- **Health Connect** can read selected records with permission. The daily summary distinguishes missing readings from measured zeros.
- **Google Sheets** is an optional backup. An Apps Script receiver keeps corrections in a revision history. I used synthetic records to test retries and stale updates.

The beta uses simulated device tests. Testing reminder delivery and reconnection on physical devices is still part of release validation.

---

© 2026 DoseTap contributors. All rights reserved. This portfolio contains a project overview and preview only. The application source and installable builds are private.
