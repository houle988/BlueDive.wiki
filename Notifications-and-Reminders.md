# Notifications & Reminders

BlueDive can send local notifications so you never miss an important date. Everything is controlled from the **Notifications** section in Settings, which starts with a master switch and reveals the individual reminder types once it is turned on.

## Turning notifications on

1. Open **Settings** and find the **Notifications** section.
2. Turn on the **Notifications** toggle. It's off by default.
3. The first time you enable it, your device asks for permission to send notifications. Allow it to continue.

Once the master toggle is on, four additional reminder types appear, each with its own switch.

## Reminder types

### Equipment maintenance
Labelled **Equipment maintenance**, on by default once notifications are enabled. This reminds you when a piece of gear is due for servicing, based on the service due dates you track in [Gear Service & Maintenance](Gear-Service-and-Maintenance).

- A reminder is scheduled only for gear that has a next-service date set.
- The reminder fires 30 days before the service date, at 9:00 AM.
- If a service date is already less than 30 days away or has passed, a catch-up reminder is scheduled for the next 9:00 AM instead of the usual 30-day-out one (see [Late additions and overdue items](#late-additions-and-overdue-items) below).

### Certification expiration
Labelled **Certification expiration**, on by default once notifications are enabled. This reminds you before a certification lapses, based on the expiration dates you track in [Certifications](Certifications).

- A reminder fires 30 days before a certification's expiration date, at 9:00 AM.
- Certifications without an expiration date do not generate a reminder.

### Insurance expiration
Labelled **Insurance expiration**, on by default once notifications are enabled. This reminds you before a dive insurance policy lapses, based on the end dates you track in [Diving Insurance](Diving-Insurance). It works just like the certification reminder.

- A reminder fires 30 days before a policy's end date, at 9:00 AM.
- Every policy has an end date (it defaults to one year from today when you first add it), so every policy that hasn't already expired gets a reminder.

### Milestones reached
Labelled **Milestones reached**, off by default (unlike the other three reminder types). This congratulates you when your total dive count reaches a milestone. A note beneath the switch calls out that milestones count dives for all divers combined, so it isn't recommended when several divers share the app.

- Milestones follow a tier-based schedule: every **25 dives** up to 100 (at 25, 50, 75, and 100), then every **100 dives** from 100 to 500 (at 200, 300, 400, and 500), then every **250 dives** from 500 to 1,000 (at 750 and 1,000), then every **500 dives** from 1,000 onward (at 1,500, 2,000, 2,500, 3,000, and so on).
- Each milestone is celebrated only once. If you import a batch of dives that skips past several milestones at once, only the highest one you reached is celebrated.
- Milestones are based on dive count only. Reaching a new number of countries visited or any other profile statistic does not trigger a milestone notification.
- Milestone notifications fire after importing dives (from a file or via Bluetooth sync). Adding a dive manually does not check for a newly-reached milestone.

## Interacting with a notification

Maintenance, certification, and insurance reminders all include action buttons you can use directly from the notification, without fully opening the app.

**Equipment maintenance reminders offer:**
- **Open** — jumps straight to that piece of gear so you can log the service.
- **Remind in 1 Day**, **Remind in 1 Week**, or **Remind in 1 Month** — reschedules the reminder for later. When it fires again, the message is updated to reflect how many days remain until the service date.
- **Dismiss** — clears the reminder.

**Certification expiration reminders offer:**
- **Renew** — jumps straight to that certification so you can record the renewal.
- **Remind in 1 Day**, **Remind in 1 Week**, or **Remind in 1 Month** — reschedules the reminder for later, with the message updated to show the days remaining before expiration.
- **Dismiss** — clears the reminder.

**Insurance expiration reminders offer:**
- **Renew** — jumps straight to that insurance policy so you can record the renewal.
- **Remind in 1 Day**, **Remind in 1 Week**, or **Remind in 1 Month** — reschedules the reminder for later, with the message updated to show the days remaining before expiration.
- **Dismiss** — clears the reminder.

Tapping the body of a maintenance, certification, or insurance reminder does the same thing as its main button, opening BlueDive directly to the relevant gear, certification, or policy.

## Automatic updates

Once notifications are enabled, reminders are recalculated automatically whenever your data changes. After editing a service date or a certification's expiry, there is nothing to reschedule by hand. Settings itself displays a confirmation of this: "Reminders are automatically updated when your data changes."

Changes that arrive through iCloud from your other devices also update the reminders on this device.

### Changing the app language

Reminder messages and their action buttons are written in BlueDive's language when they are scheduled. When you change the language in [Settings → Appearance & Language](Appearance-and-Language), BlueDive reschedules every pending reminder and updates the action buttons (**Open**, **Renew**, **Remind in 1 Day**, **Remind in 1 Week**, **Remind in 1 Month**, **Dismiss**) in the new language right away, without restarting the app. Notifications you have already received keep the language they arrived in.

## Late additions and overdue items

The normal reminder fires 30 days before a due date, which can't happen if the date is already close. So if you add a certification or insurance policy that is already due within 30 days — or you have equipment that is already overdue for service — BlueDive schedules a catch-up reminder for the next 9:00 AM instead (later the same day if it's still before 9:00 AM, otherwise the following morning), so the item isn't missed entirely.

## Snoozing, and one reminder per item

- Snoozing a reminder never pushes it past the item's actual due date. If a snooze would land after the due date, you instead get one final reminder at 9:00 AM on the day itself — unless you snooze after 9:00 AM has already passed on that same due date, in which case there's no later moment left to reschedule it into, and no further reminder fires.
- You only ever get one reminder per item. When you delete a certification, insurance policy, or piece of gear — or erase all your data — its reminders are cleaned up automatically, and that cleanup carries across to your other devices.

## App icon badge

The number on BlueDive's app icon shows how many of its notifications are waiting for you. Opening BlueDive clears the badge and removes BlueDive's delivered notifications from your lock screen and Notification Centre. When you interact with a notification without opening the app (act on one of its buttons, or dismiss it), the badge is updated to match the notifications still delivered. Erasing all data clears the badge and cancels every pending reminder.

## Turning individual reminders off

- Turning off **Equipment maintenance** removes all pending maintenance reminders.
- Turning off **Certification expiration** removes all pending certification reminders.
- Turning off **Insurance expiration** removes all pending insurance reminders.
- Turning off the master **Notifications** switch cancels every pending reminder at once.

## If notifications are blocked by your device

BlueDive detects when notifications have been turned off at the system level and shows a warning in the Notifications section, with instructions to re-enable them in Settings → BlueDive → Notifications on iPhone and iPad.

**On Mac:** the warning points to System Settings → Notifications → BlueDive, and includes an **Open** button that takes you straight to the Notifications pane of System Settings. Reminders appear in macOS Notification Centre, with the same action buttons. See [BlueDive on Mac](BlueDive-on-Mac).

This warning is what you'll see if you had the master **Notifications** toggle on and then blocked notifications at the system level afterward. If you instead try to turn the toggle on for the first time while system permission is already denied, there's no warning at all — the toggle just silently switches back off.

## Related pages

- [Settings Overview](Settings-Overview)
- [Gear Service & Maintenance](Gear-Service-and-Maintenance)
- [Certifications](Certifications)
- [Diving Insurance](Diving-Insurance)
- [Diver Profile](Diver-Profile)
