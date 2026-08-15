# Notifications & Reminders

BlueDive can send local notifications so you never miss an important date. Everything is controlled from the **Notifications** section in Settings, which starts with a master switch and reveals the individual reminder types once it is turned on.

## Turning notifications on

1. Open **Settings** and find the **Notifications** section.
2. Turn on the **Notifications** toggle ("Enable reminders and notifications").
3. The first time you enable it, your device asks for permission to send notifications. Allow it to continue.

Once the master toggle is on, three additional reminder types appear, each with its own switch.

## Reminder types

### Equipment maintenance
Labeled **Equipment maintenance** ("Maintenance reminders"). This reminds you when a piece of gear is due for servicing, based on the service due dates you track in [Gear Service & Maintenance](Gear-Service-and-Maintenance).

- A reminder is scheduled only for gear that has a next-service date set.
- The reminder fires 30 days before the service date, at 9:00 AM.
- If a service date is already less than 30 days away or has passed, no reminder is scheduled for that item.

### Certification expiration
Labeled **Certification expiration** ("Renewal reminders"). This reminds you before a certification lapses, based on the expiration dates you track in [Certifications](Certifications).

- A reminder fires 30 days before a certification's expiration date, at 9:00 AM.
- Certifications without an expiration date do not generate a reminder.

### Milestones reached
Labeled **Milestones reached** ("Celebrate your achievements"). This congratulates you when your total dive count reaches a milestone.

- Milestones follow a tier-based schedule: every **25 dives** up to 100 (at 25, 50, 75, and 100), then every **100 dives** from 100 to 500 (at 200, 300, 400, and 500), then every **250 dives** from 500 to 1,000 (at 750 and 1,000), then every **500 dives** from 1,000 onward (at 1,500, 2,000, 2,500, 3,000, and so on).
- Each milestone is celebrated only once. If you import a batch of dives that skips past several milestones at once, only the highest one you reached is celebrated.
- Milestones are based on dive count only. Reaching a new number of countries visited or any other profile statistic does not trigger a milestone notification.
- The individual **Milestones reached** switch controls whether the milestone type is shown in Settings; milestone celebrations are tied to your dive count reaching a new threshold rather than to a per-reminder reschedule like the maintenance and certification reminders.

## Interacting with a notification

Maintenance and certification reminders include action buttons you can use directly from the notification, without fully opening the app.

**Equipment maintenance reminders offer:**
- **Open** — jumps straight to that piece of gear so you can log the service.
- **Remind in 1 Day**, **Remind in 1 Week**, or **Remind in 1 Month** — reschedules the reminder for later. When it fires again, the message is updated to reflect how many days remain until the service date.
- **Dismiss** — clears the reminder.

**Certification expiration reminders offer:**
- **Renew** — jumps straight to that certification so you can record the renewal.
- **Remind in 1 Day**, **Remind in 1 Week**, or **Remind in 1 Month** — reschedules the reminder for later, with the message updated to show the days remaining before expiration.
- **Dismiss** — clears the reminder.

Tapping the body of a maintenance or certification reminder does the same thing as its main button, opening BlueDive directly to the relevant gear or certification.

## Automatic updates

Once notifications are enabled, reminders are recalculated automatically whenever your data changes. After editing a service date or a certification's expiry, there is nothing to reschedule by hand. Settings itself displays a confirmation of this: "Reminders are automatically updated when your data changes."

## App icon badge

BlueDive keeps the number on its app icon in sync with your delivered notifications. As reminders arrive the badge count goes up, and as you handle or clear them it comes back down. Erasing all data clears the badge along with every pending and delivered notification.

## Turning individual reminders off

- Turning off **Equipment maintenance** removes all pending maintenance reminders.
- Turning off **Certification expiration** removes all pending certification reminders.
- Turning off the master **Notifications** switch cancels every pending reminder at once.

## If notifications are blocked by your device

BlueDive detects when notifications have been turned off at the system level and shows a warning in the Notifications section:

- **iOS**: "Notifications are disabled in iOS. Enable them in Settings → BlueDive → Notifications."
- **macOS**: "Notifications are disabled. Enable them in System Preferences → Notifications → BlueDive." A button is provided to open System Preferences directly.

## Related pages

- [Gear Service & Maintenance](Gear-Service-and-Maintenance)
- [Certifications](Certifications)
- [Diver Profile](Diver-Profile)
